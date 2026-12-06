# NCCL 2.12.12 四种 Transport 的中转缓冲区与 GPU 接收

先看 [1. 四条路径共同使用的结构体](#connector-fields)，再按需要选 [2. P2P](#p2p)、[3. SHM](#shm)、[4. NET](#net)、[5. CollNet](#collnet)。这四节的顺序完全一样。源码旁的注释块会保留结构体成员及变量的完整声明。第一次碰到 `*` 或 `**` 可以先看[怎样读类型和指针](#read-types)。

| 每节读到哪一步 | 要弄清什么 |
| --- | --- |
| ① 认识结构体、成员和变量 | 谁保存用户地址，谁保存中转地址，谁保存读写进度 |
| ② 看函数怎样申请和注册 | 从源码里的常量和公式算出申请量，分清申请、映射与网络注册 |
| ③ 跟着地址赋值 | 看分配结果进入哪个字段，以及哪个连接被写到设备端 |
| ④ 跟着 GPU 接收 | 看 GPU 从哪里等进度，到哪里读，读完通知谁 |
| ⑤ 跑一遍数值例子 | 把开始值、地址计算、读写及最后进度连起来 |

本文对应 [NCCL 2.12.12](../../makefiles/version.mk)，源码行号以分析分支的 [6a44fae](https://github.com/maxiaoxuxu/nccl2.12.12.1/tree/6a44fae37dcdeca8ff27803bd0b0c6bf64166e10) 为准。最后有[按源码名字查字段的索引](#member-variable-index)。

<a name="connector-fields"></a>
## 1. 四条路径共同使用的结构体

**先区分两类地址。** CPU 上的建链和调度代码在下文叫 Host，GPU kernel 叫 device。 应用传入 `sendbuff/recvbuff`，NCCL 用它们找到这次的输入和输出。中转区是 NCCL 建链时准备的另一块内存。GPU 从连接描述取得中转区地址，可以跨多次应用操作复用它。

### 1.1 先认识 `ncclTransport`，再看连接表

`struct ncclTransport` 把一种传输方式的函数放在一起。`name` 是名称，`canConnect` 根据两端的拓扑、进程等信息回答能否建链，`send` 和 `recv` 分别是一张 `ncclTransportComm` 函数表。普通连接由 `selectTransport()` 选可用方式，CollNet 由专门的 `ncclTransportCollNetSetup()` 初始化网络端点。

| `ncclTransportComm` 成员 | 当前阶段拿它做什么 |
| --- | --- |
| `setup` | 准备连接。P2P 和 SHM 在这一步获得分配，NET 和 CollNet 会在后续 Proxy 连接阶段申请数据区 |
| `connect` | 根据已交换的信息打开对端映射，或者取回本机 Proxy 的内存图，最终填写设备要用的 `conn` |
| `free` | Host 连接释放资源时调用 |
| `proxySharedInit/proxySetup/proxyConnect/proxyFree/proxyProgress` | 各方式按需要填写。由 Proxy 管理共享区、调用后端接口、释放资源或持续推进网络任务。P2P 也会用 Proxy 申请显存，实际搬数据由 GPU 原语完成 |

源码：[两张回调结构](../../src/include/transport.h#L140) · [四个 transport](../../src/transport.cc#L43) · [CollNet 单独建链](../../src/transport.cc#L739)。

<a name="read-types"></a>
#### 先读声明里的类型、指针和单位

源码中的 `uint64_t head` 占 8 字节，里面直接放进度数字。例如值为 `3`，表示前三步已经消费。另一个结构里的 `uint64_t *head` 保存的是**这 8 字节所在的地址**。连接建立时执行 `conn.head = &sendMem->head`，原语执行 `*conn.head = 3` 才会更新进度。

同理，`void* ptrExchange` 是一个装地址的槽，`void** ptrExchange` 是这个槽的地址，读写 `*ptrExchange` 才会取到或改变槽中的指针。下面的源码注释保留类型、指针星号、数组长度、位宽和函数指针签名。查局部变量时也要认函数，同名的 `stepSize` 在 Host Proxy 可能按字节计，在 Simple 的 GPU 原语里按 `T` 元素计。

当你看到 `T* connEltsFifo` 和 `int *connOffsFifoPtr` 搭配使用时，前者是数据指针，后者指向一张用 **字节**计的偏移表。若一项偏移是 `1,048,576`，本次元素为 `float`，GPU 会先除以 `sizeof(float)=4`，再给 `float*` 加 `262,144` 个元素。

**`struct ncclTransport`**。一种传输方式对应一个这样的对象。Host 从这里找到建链函数。 [include/transport.h](../../src/include/transport.h#L233)

~~~cpp
struct ncclTransport {
  // 4 个字符的名称字段，用于识别当前方式和输出日志，如 "P2P"。
  const char name[4];
  // Host 调用的函数指针。传入拓扑和两端信息，函数通过第一个 int* 回填能否连通。
  ncclResult_t (*canConnect)(int*, struct ncclTopoSystem* topo, struct ncclTopoGraph* graph, struct ncclPeerInfo*, struct ncclPeerInfo*);
  // 发送方向的回调表。selectTransport() 为 send connector 保存这张表的地址。
  struct ncclTransportComm send;
  // 接收方向的回调表。selectTransport() 为 recv connector 保存这张表的地址。
  struct ncclTransportComm recv;
};
~~~

<details>
<summary>逐成员看回调表、Host 连接、对端信息和通道类型</summary>

**`struct ncclTransportComm`**。一张方向回调表。每个成员是函数指针，下面保留返回类型和完整参数列表。 [include/transport.h](../../src/include/transport.h#L140)

~~~cpp
struct ncclTransportComm {
  // 为这一端的 connector 准备资源，并把需要对端知道的内容写到 ncclConnect。
  ncclResult_t (*setup)(struct ncclComm* comm, struct ncclTopoGraph* graph, struct ncclPeerInfo*, struct ncclPeerInfo*, struct ncclConnect*, struct ncclConnector*, int channelId, int connIndex);
  // 使用已交换的 ncclConnect 和本地资源填好 connector->conn，供 GPU 使用。
  ncclResult_t (*connect)(struct ncclComm* comm, struct ncclConnect*, int nranks, int rank, struct ncclConnector*);
  // 释放 Host connector 持有的 transport 专用资源或映射。
  ncclResult_t (*free)(struct ncclConnector*);
  // 有需要的 transport 用它预先建共享资源，由 nChannels 决定要覆盖多少通道。
  ncclResult_t (*proxySharedInit)(struct ncclProxyConnection* connection, struct ncclComm* comm, int nChannels);
  // Proxy 收到 reqBuff 后准备资源，把结果写入 respBuff，完成时置 *done。
  ncclResult_t (*proxySetup)(struct ncclProxyConnection* connection, struct ncclComm* comm, void* reqBuff, int reqSize, void* respBuff, int respSize, int* done);
  // Proxy 进一步建立连接，例如 NET 调后端并注册缓冲，结果经 respBuff 返回。
  ncclResult_t (*proxyConnect)(struct ncclProxyConnection* connection, struct ncclComm* comm, void* reqBuff, int reqSize, void* respBuff, int respSize, int* done);
  // 由 Proxy 释放该 Proxy connection 拥有的分配、连接或注册。
  ncclResult_t (*proxyFree)(struct ncclProxyConnection* connection, struct ncclComm* comm);
  // Proxy 的数据传输推进入口。NET 和 CollNet 用 args 跟踪哪些步已发、已收或已完成。
  ncclResult_t (*proxyProgress)(struct ncclComm* comm, struct ncclProxyArgs*);
};
~~~

**`struct ncclConnect`**。两端建链时交换的固定长度记录。 [include/transport.h](../../src/include/transport.h#L119)

~~~cpp
struct ncclConnect {
  // 字节数组。setup 以 p2pConnectInfo 或 shmConnectInfo 等具体类型往记录里写，connect 用同一类型读出。
  char data[CONNECT_SIZE];
};
~~~

**`struct ncclConnector`**。某个通道、某个对端、某个方向上的一条连接记录。 [include/devcomm.h](../../src/include/devcomm.h#L397)

~~~cpp
struct ncclConnector {
  // Host connect 成功后置 1，后续建链遍历据此跳过已连项。
  int connected;
  // Host 找负责这一端的 Proxy 所用的定位信息，调用 ncclProxyCall() 时传它。
  struct ncclProxyConnector proxyConn;
  // 指向选中的 ncclTransportComm 表。Host 通过它调 setup、connect、free。
  struct ncclTransportComm* transportComm;
  // Host 持有的未定类型资源地址。由选中的 transport 转回真实类型，例如 p2pSendResources*。
  void* transportResources;
  // 内嵌设备收发描述。Host 先填地址，随后复制，GPU 原语从 devPeers 取这份 conn。
  struct ncclConnInfo conn;
  // 连接所属的 Host communicator，建链代码通过它取 buffSizes[] 等参数。
  struct ncclComm *comm;
};
~~~

**`struct ncclProxyConnector`**。Host connector 里定位 Proxy 用的小记录。 [include/devcomm.h](../../src/include/devcomm.h#L369)

~~~cpp
struct ncclProxyConnector {
  // 负责该任务的 Proxy 所在的 rank，可能与实际发起连接的 rank 不同。
  int rank;
  // 通信组中该 Proxy 对应的机内编号，用于索引本地 Proxy 通讯资源。
  int localRank;
  // Proxy 侧连接对象的指针值。Host 将它当作标识传回 Proxy，由 Proxy 找正确的资源。
  struct ncclProxyConnection* connection;
  // 从 Host 侧访问 Proxy 时需要的本地通信组上下文。
  struct ncclComm* comm;
};
~~~

**`struct ncclPeer`**。一个对端在一个 channel 上的两组连接。连接编号选数组项，step 选中转槽。 [include/devcomm.h](../../src/include/devcomm.h#L555)

~~~cpp
struct ncclPeer {
  // 本 rank 发往该 peer 的连接数组。常规例子用 send[0]，CollNet 网络端点可用 send[1]。
  struct ncclConnector send[NCCL_MAX_CONNS];
  // 本 rank 从该 peer 收的连接数组。常规例子和 CollNet 的网络接收都可看到 recv[0]。
  struct ncclConnector recv[NCCL_MAX_CONNS];
};
~~~

**`struct ncclPeerInfo`**。建链会交换各 rank 的这份端点信息，选 transport 时拿两端记录作比较。 [include/transport.h](../../src/include/transport.h#L67)

~~~cpp
struct ncclPeerInfo {
  // 该记录属于哪个 NCCL rank。建链还用它区别实际申请资源的 rank。
  int rank;
  // 该 rank 在自己进程中的 CUDA 设备号，和通信组的 rank 编号含义不同。
  int cudaDev;
  // 记录中的网络设备编号字段；NET setup 仍用拓扑函数为实际连接选网卡。
  int netDev;
  // 设备是否具备 GPUDirect RDMA 支持的标志，供拓扑和网络路径判断使用。
  int gdrSupport;
  // 主机标识。P2P、SHM 用它检查两端是否位于同台主机。
  uint64_t hostHash;
  // 进程标识。P2P 判断是否可直接使用进程内地址，NET 判断 Proxy 与客户端映射是否跨进程。
  uint64_t pidHash;
  // 共享内存所在设备的标识。SHM 要求双方看到相同的共享内存设备。
  dev_t shmDev;
  // PCI 总线设备标识，以 int64_t 保存，供拓扑查询和 CUDA 设备匹配。
  int64_t busId;
  // 该 rank 的 Host communicator 地址。同进程初始化可以用它找到同进程的其他通信组对象。
  struct ncclComm* comm;
  // GPU 的 CUDA 计算能力编码，参与平台和算法能力判断。
  int cudaCompCap;
};
~~~

**`struct ncclChannel`**。连接、算法拓扑和待执行工作都按通道组织。一份通道结构中的 peers 与 devPeers 指向不同的表。 [include/devcomm.h](../../src/include/devcomm.h#L880)

~~~cpp
struct ncclChannel {
  union {
    struct {
      // Ring 的前后相邻关系、rank 顺序和本 rank 的环内位置。
      struct ncclRing ring;
      // 普通树算法的父节点与子节点记录。
      struct ncclTree tree;
      // CollNet 的机内分发关系及到网络端点的编号。
      struct ncclDirect collTree;
      // 该通道的编号，建链时可将它转成连接掩码位。
      int id;
      // Host 管理的连接表首址，用 peer 下标和方向选 Host connector。
      struct ncclPeer* peers;
      // GPU 可访问的连接表首址。初始化把 Host 表中准备好的条目复制到对应位置。
      struct ncclPeer* devPeers;
      // Host 写待运行工作的队列，主要存 ncclWork 工作项。
      struct ncclWork* workFifo;
      // 本轮要提交的工作项数，由 Host 追加工作时维护。
      int workCount;
      // Host 累计该通道本轮待处理的数据量，用于安排工作。
      size_t totalSize;
      // Host 下一次写入工作队列的位置计数，按队列容量取模再取数组下标。
      uint64_t workFifoTail;
      // GPU 使用的工作队列读取位置，与数据中转缓冲的 step 分开。
      uint16_t index;
      // 启用 GDRCopy 后得到的 CPU 地址，用它把工作描述写进相应显存。
      struct ncclWork* workFifoGdr;
      // 设备实际访问的工作队列地址；不开 GDRCopy 时由初始化选择可用的工作队列视图。
      struct ncclWork* workFifoDev;
      // GDRCopy 工作队列的分配描述。写工作和释放相关分配会使用它。
      void* gdrMemDesc;
    };
    // 整个 union 的占位视图，用 0x80 个 int 固定通道结构的大小。
    int data[0x80];
  };
};
~~~

**本章用到的 Host ncclComm 成员**。通信组保存整套通道和协议大小。一个 connector 只保存其中一条连接。

| 源码声明（含类型） | 这句怎样读，值往哪里走 |
| --- | --- |
| `struct ncclChannel channels[MAXCHANNELS]` | Host 通道数组。先选 channelId，才去其中的 peers 找连接。 [源码](../../src/include/comm.h#L293) |
| `struct ncclPeerInfo* peerInfo` | 按 rank 索引的端点信息数组，提供建链所需的进程及拓扑身份。 [源码](../../src/include/comm.h#L298) |
| `struct ncclTopoSystem* topo` | Host 持有的拓扑描述。P2P 检查 GPU 可达，NET 通过相关拓扑接口选网卡或 Proxy。 [源码](../../src/include/comm.h#L302) |
| `int rank` | 本地 rank 编号，和 CUDA 设备序号分别保存。 [源码](../../src/include/comm.h#L325) |
| `int nRanks` | 整个通信组有多少 rank。分配连接表时额外为 CollNet 网络端点保留 peers[nRanks]。 [源码](../../src/include/comm.h#L329) |
| `int nChannels` | 用于集合算法的通道数。CollNet 共享池两半都按这个数分配空间。 [源码](../../src/include/comm.h#L441) |
| `int p2pnChannels` | Send/Recv 调度的通道数。NET 的共享池路径用这个量计算容量。 [源码](../../src/include/comm.h#L446) |
| `int buffSizes[NCCL_NUM_PROTOCOLS]` | Host 每个协议的数据区字节数。由 computeBuffSizes() 写，之后 P2P、SHM、NET、CollNet 按各自规则使用。 [源码](../../src/include/comm.h#L460) |
| `struct ncclDevComm *devComm` | 设备通信组对象的地址，启动 kernel 时用到。 [源码](../../src/include/comm.h#L506) |
| `struct ncclDevComm hostDevComm` | Host 上保存的设备描述副本。先在这里写 buffSizes 等，发布时复制到 GPU 可读的描述。 [源码](../../src/include/comm.h#L511) |
| `struct ncclProxyState proxyState` | Host 持有的 Proxy 状态，连接管理和后台收发进度都从它进入。 [源码](../../src/include/comm.h#L574) |

**从 Proxy 状态找到实际共享池**。下面几个成员说明 comm->proxyState.progressState 后面接的是哪一种资源。

| 源码声明（含类型） | 这句怎样读，值往哪里走 |
| --- | --- |
| `struct ncclProxyProgressState progressState` | Proxy 数据推进状态，保存活动任务和共享资源。 [源码](../../src/include/proxy.h#L583) |
| `struct ncclProxyPeer** localPeers` | 按本地 rank 保存的指针数组，NET 使用其中发送或接收的池。 [源码](../../src/include/proxy.h#L511) |
| `struct ncclProxySharedCollNet collNet` | CollNet 的共享状态，直接内嵌在 progressState 中。 [源码](../../src/include/proxy.h#L519) |
| `struct ncclProxyArgs* active` | 当前待推进的 Proxy 工作链表头。 [源码](../../src/include/proxy.h#L523) |

**selectTransport() 怎样选到某个 connector**。例如从 A 的 channel 0 发送到 B 对应的 peer。

| 源码声明（含类型） | 这句怎样读，值往哪里走 |
| --- | --- |
| `int type` | 函数模板参数，1 取发送，0 取接收。 [源码](../../src/transport.cc#L94) |
| `struct ncclComm* comm` | 当前 rank 的 Host 通信组，里面有各 channel 和 peerInfo。 [源码](../../src/transport.cc#L99) |
| `struct ncclTopoGraph* graph` | 这次为哪种拓扑图建链。NET 用它区分 graph 建链和可选共享池的 Send/Recv 路径。 [源码](../../src/transport.cc#L99) |
| `struct ncclConnect* connect` | 传给 setup 的交换记录地址，本端准备后发给对端。 [源码](../../src/transport.cc#L99) |
| `int channelId` | 通道编号。先用它从 channels 找当前通道，再改其中的 peer。 [源码](../../src/transport.cc#L99) |
| `int peer` | 对端 NCCL rank，当作 peers 与 peerInfo 的数组下标。 [源码](../../src/transport.cc#L99) |
| `int connIndex` | 这个方向的连接条目下标，例如 send[0]。运行时的中转槽由 step 另算。 [源码](../../src/transport.cc#L99) |
| `int* transportType` | 可选输出地址。成功时将所选 transport 的整数编号写给调用者。 [源码](../../src/transport.cc#L99) |
| `struct ncclPeerInfo* myInfo` | 指向本 rank 的端点信息，canConnect() 用它判断本端条件。 [源码](../../src/transport.cc#L104) |
| `struct ncclPeerInfo* peerInfo` | 指向对端端点信息，与本端一起传给 canConnect()。 [源码](../../src/transport.cc#L109) |
| `struct ncclConnector* connector` | 从 Host peers[peer].send 或 recv 找出的连接表项，后续把选中的回调和资源挂在这里。 [源码](../../src/transport.cc#L115) |
| `struct ncclTransport *transport` | 当前正在尝试的传输类型，遍历 ncclTransports[] 时会改变。 [源码](../../src/transport.cc#L126) |
| `struct ncclTransportComm* transportComm` | 当前方式指定方向的函数表，成功后保存到 connector->transportComm。 [源码](../../src/transport.cc#L131) |
| `int ret` | 先设 0，再由 canConnect(&ret, ...) 写可用性结果。非零才会调用这张表的 setup。 [源码](../../src/transport.cc#L136) |

</details>

#### Host、GPU 各看哪张表

| 结构体或成员 | 里面装什么 | 什么时候有用 |
| --- | --- | --- |
| `ncclInfo` | Host 侧本次 API 的参数。`sendbuff/recvbuff` 是应用指针，`count/datatype` 说明有多少个多宽的元素，`comm/stream` 说明在哪个通信组和 CUDA 流提交 | Host 据此生成工作。GPU 从 `ncclWorkElem` 读到必要的用户参数 |
| `ncclChannel.peers[peer]` 与 `devPeers[peer]` | 同一通道上的 Host 连接表和设备连接表。每个 `ncclPeer` 有 `send[]` 和 `recv[]`，再用 `connIndex` 找条目 | Host 填 `peers`，GPU 查询 `devPeers` |
| `ncclConnector.transportComm` | 当前方向用哪一组 `setup/connect/free`，类型是 `ncclTransportComm*` | `selectTransport()` 先选函数表，后续 Host 通过它调用对应的 transport |
| `ncclConnector.transportResources` | Host 保存分配记录、映射指针等。具体类型由 transport 和方向决定 | `connect()`、`free()` 用它恢复本连接的资源 |
| `ncclConnect` 与 `ncclConnector.conn` | 前者是 bootstrap 等建链步骤交换的记录。后者是类型为 `ncclConnInfo` 的字段，供设备端使用 | `setup()` 写交换信息，`connect()` 用这些信息建立映射和填 `conn` |
| `ncclSendMem`、`ncclRecvMem` | 控制区本身。`head` 在前者，`tail/sizesFifo[]/offsFifo[]` 在后者 | `ncclConnInfo` 中的同名指针指向实际需要访问的字段，读写这个地址才会改变共享进度 |

~~~mermaid
flowchart TD
  API["应用地址与元素数 · ncclInfo"] --> W["本次 GPU 工作 · ncclWorkElem"]
  H["Host 表项 · peers[peer].send/recv"] -->|"connect 填 conn"| C["ncclConnInfo · 中转地址与进度指针"]
  C -->|"随 connector 复制"| D["GPU 表项 · devPeers[peer].send/recv"]
  W -->|"用户源或目标"| P["GPU 原语给当前片确定两个地址"]
  D -->|"中转源或目标"| P
~~~

<a name="publication"></a>
### 1.2 GPU 等的数字，以及两个 FIFO

| 字段 | 怎么理解它 | 谁写，谁读 |
| --- | --- | --- |
| `conn.buffs[p]` | 整个协议区的起始地址。`p` 为源码中的协议编号：LL 为 0，LL128 为 1，Simple 为 2 | Host connect 写。GPU 拿这个地址再加本次槽偏移 |
| `conn.step` | 当前连接已经使用到哪一步。用 `step%NCCL_STEPS` 选槽 | GPU 原语从设备连接读出，结束时保存回去 |
| `conn.tail` | 这是一个指针。`*conn.tail` 的值表示已写好到哪里 | 生产数据的一方在写完后发布，消费数据的一方等这个值 |
| `conn.head` | 也是一个指针。`*conn.head` 表示已消费到哪里 | 消费方读完后更新，生产方看它来复用槽 |
| `conn.sizesFifo[slot]` | **这次要传多少字节** | NET 或 CollNet 对应发送路径的 GPU 写实际长度，CPU Proxy 读 |
| `conn.offsFifo[slot]` | **这次数据离共享池起点多远**，以字节记录 | NET 共享路径或 CollNet 的 CPU Proxy 写，GPU 读地址偏移 |
| `connStepPtr/connStepCache` | Simple 原语的临时变量。前者指向该线程要读或写的 `head/tail`，后者缓存读取到的进度值 | 等待或发布线程在 `loadSendConn()/loadRecvConn()` 绑定指针，再于 `waitPeer()/postPeer()` 使用 |
| `connEltsFifo`、`stepSize`、`srcs[]/dsts[]` | `connEltsFifo` 是这个协议区的 `T*`。`stepSize` 为以元素计的槽距离。后两项是本片要用的源、目标地址列表 | `waitPeer()` 先按连接字段算地址，真正搬数据的线程再读列表搬本片 |

**两个相似的编号。** `connIndex=0` 用来选 `send[0]` 或 `recv[0]` 连接。`step=2` 时 `step%8=2`，用来选当前连接的第 2 号数据槽。更换连接和更换槽是不同的操作。

源码：[Host/设备连接字段](../../src/include/devcomm.h#L314) · [两个控制区](../../src/include/comm.h#L92) · [通道两张表](../../src/channel.cc#L66) · [选择 transport 回调](../../src/transport.cc#L99) · [普通连接复制到 GPU](../../src/transport.cc#L511) · [Simple 使用连接](../../src/collectives/device/prims_simple.h#L318)

<a name="typed-conn-info"></a>
#### 逐行注释设备连接和两个控制区

**`struct ncclConnInfo`**。建链填好指针以后，GPU 用它定位数据和进度。它的 `head/tail` 是地址；控制区里的 `head/tail` 是数值。 [include/devcomm.h](../../src/include/devcomm.h#L314)

~~~cpp
struct ncclConnInfo {
  // 按协议编号保存 GPU 可访问的字节基址。Simple 将其中一项转成 T* 再加槽偏移。
  char *buffs[NCCL_NUM_PROTOCOLS];
  // 指向生产方写进度的 uint64_t。step=2 的普通 Simple 接收等 *tail >= 3 后才读槽。
  uint64_t *tail;
  // 指向消费方写进度的 uint64_t。发送等待线程按 head 和槽数判断旧槽能否覆盖。
  uint64_t *head;
  // 建链填的直达能力标志位。Simple 用它判断能否选直达读或直达写；它自身是整数。
  int direct;
  // 标记这条连接是否经共享池。NET setup 将 req.shared 同时写进这个字段。
  int shared;
  // 指向发送控制区中一个 void* 槽，所以本字段是 void**。直达路径通过 *ptrExchange 交换用户指针。
  void **ptrExchange;
  // 指向发送控制区中两个 uint64_t 槽的第 0 项；直达读取远端输入做归约时，从这里取得标量。
  uint64_t* redOpArgExchange;
  // 指向长度数组首项。对应发送路径中 GPU 写 sizesFifo[slot] 的字节数，Proxy 据此提交网络发送。
  int *sizesFifo;
  // 指向偏移数组首项。NET 共享或 CollNet 由 Proxy 写 offsFifo[slot]，GPU 从共享池基址加该字节偏移。
  int *offsFifo;
  // GPU 上保存这条连接用到了第几步。原语开始读取，结束时保存，后一次原语从这里接续。
  uint64_t step;
  // 这版结构保留的 LL 清理相关进度字段。§2.4 的 Simple 收发用 step 与 head/tail；本例不读写此字段。
  uint64_t llLastCleaning;
};
~~~

<details>
<summary>查看发送控制区和接收控制区的完整声明</summary>

**`struct ncclSendMem`**。发送侧控制区的内存布局。接收方可能通过对端地址写其中的 `head`，因此结构名表示布局归属。 [include/comm.h](../../src/include/comm.h#L92)

~~~cpp
struct ncclSendMem {
  union {
    struct {
      // 消费进度的实际 64 位数值。P2P Write 中 B 从槽读完后写 A 的这个位置。
      uint64_t head;
      // 填满 head 所在的缓存行，使后面的地址交换字段从下一行开始。
      char pad1[CACHE_LINE_SIZE-sizeof(uint64_t)];
      // 真正装指针的一个 void* 槽。建链存它的地址，运行时直达一方提供用户指针、另一方读取并清空。
      void* ptrExchange;
      // 两个实际存储槽。低、高 32 位分别装一半归约参数并附就绪位，读取两槽后可拼回原参数。
      uint64_t redOpArgExchange[2];
      // 补齐含指针和两个标量槽的缓存行；元素是 char，所以表达式给的是字节数。
      char pad2[CACHE_LINE_SIZE-sizeof(void*)-2*sizeof(uint64_t)];
      // 发送控制结构也预留了 8 个 int 偏移槽。NET/CollNet 当前建链实际将 conn.offsFifo 接到 recvMem 中的同名数组。
      int offsFifo[NCCL_STEPS];
    };
    // union 的整块占位成员。MEM_ALIGN=4096 给控制结构提供 4096 字节的布局空间。
    char pad3[MEM_ALIGN];
  };
};
~~~

**`struct ncclRecvMem`**。接收侧控制区的布局。网络发送 Proxy 也为其本地连接准备此结构，与发送 GPU 交接。 [include/comm.h](../../src/include/comm.h#L144)

~~~cpp
struct ncclRecvMem {
  union {
    struct {
      // 生产进度的实际 64 位数值。例如 NET 的接收 Proxy 等网络写入可见，再推进它通知 GPU。
      uint64_t tail;
      // 填满 tail 所在缓存行，让下面的小数组从下一行开始。
      char pad1[CACHE_LINE_SIZE-sizeof(uint64_t)];
      // 每槽一个 int 字节长度。网络发送时空槽常设为 -1，本步可发时写入实际长度。
      int sizesFifo[NCCL_STEPS];
      // 每槽一个 int 字节偏移，记录共享池中本片实际落点相对基址的距离。
      int offsFifo[NCCL_STEPS];
      // 为 GDRCopy flush 预留的 int 字段。本文网络快路径的实际 GDRCopy 读地址另由 resources->gdcFlush 保存。
      int flush;
    };
    // union 的 4096 字节占位成员。协议数据在 P2P Write、SHM 的接收分配中从这个控制头之后开始。
    char pad4[MEM_ALIGN];
  };
};
~~~

</details>

<details>
<summary>查看 Host 调用参数与 GPU 工作项的逐成员注释</summary>

**`struct ncclInfo`**。Host 上先放 API 参数、再写算法和分块结果的结构。它的同名字段可能和设备局部变量使用不同单位。 [include/info.h](../../src/include/info.h#L83)

~~~cpp
struct ncclInfo {
  // 操作类型，例如 ncclFuncBroadcast，参与选择设备函数。
  ncclFunc_t coll;
  // 指向操作名字符串，例如 Broadcast，给 TRACE 和日志标出具体 API。
  const char* opName;
  // 应用传入的输入基址。const 表明通过这个指针读取输入，Host 把它带入 work。
  const void* sendbuff;
  // 应用提供的输出基址。Host 把它带给 work，GPU 原语执行复制或归约后写此处。
  void* recvbuff;
  // 应用这次传几个元素。乘以 datatype 对应的元素字节数后才得到 nBytes。
  size_t count;
  // NCCL 的数据类型枚举，例如 ncclFloat32，用它取得元素字节数并选择设备模板类型。
  ncclDataType_t datatype;
  // API 给的归约操作，例如 ncclSum。Broadcast 的初始化也填它，但 Broadcast 原语执行复制。
  ncclRedOp_t op;
  // Broadcast 中是根 rank。Send/Recv 调度复用该字段来标记对端。
  int root;
  // 应用提交工作的通信组句柄，类型 ncclComm_t 是指向 ncclComm 的指针别名。
  ncclComm_t comm;
  // CUDA 流句柄。决定这次 NCCL 操作在哪条 CUDA 流上排队。
  cudaStream_t stream;
  // 一个 chunk 占几个传输步，最初来自对应集合操作常量，供调度计算。
  int chunkSteps;
  // 一片占几个传输步。Broadcast Simple 的例子用 1。
  int sliceSteps;
  // Host 把归约操作转换为设备侧归约种类和参数形式后保存在这里。
  ncclDevRedOpFull opFull;
  // Host 选择的算法编号，如 Ring。后续参与计算设备函数索引。
  int algorithm;
  // Host 选择的协议编号，例如 Simple，对应 comm->buffSizes[protocol]。
  int protocol;
  // 这次操作的通信形态；Host 据此选择哪些边需要 Proxy，以及每轮怎么推进。
  ncclPattern_t pattern;
  // 本次操作用多少通道。Host 填给工作项，GPU 用它分配用户数组的工作范围。
  int nChannels;
  // 本次操作用多少线程。转成 work header 的 warp 数，参与设备线程角色安排。
  int nThreads;
  // CPU 计算的有效载荷字节数；256 个 float 对应 1024。
  size_t nBytes;
  // 一个集合算法循环包含的传输步数，Host 用它计算 Proxy 需要推进几步。
  int nstepsPerLoop;
  // 一个循环覆盖几个 chunk，参与计算本操作 Proxy 步数。
  int nchunksPerLoop;
  // 这份 Host 描述中的字段，Send/Recv 调度计算其字节大小。Broadcast 设备端同名变量要按该函数自己的类型和单位读。
  int chunkSize;
  // Send/Recv 调度为当前分段选的通道编号，用于找到该通道的任务和连接。
  int channelId;
};
~~~

**`struct ncclWorkElemHeader`**。GPU 工作描述的头。GPU 先读这里决定工作类型和执行入口。 [include/devcomm.h](../../src/include/devcomm.h#L635)

~~~cpp
struct ncclWorkElemHeader {
  // 设备函数表编号，Host 由操作、归约、元素类型、算法和协议算出。
  uint16_t funcIndex;
  // 工作项类型枚举，用来解释后面的 union，辨认普通集合、Send/Recv 或注册缓冲的集合。
  enum ncclWorkElemType type;
  // 占 5 位的无符号字段，表示本工作用几个 warp。
  unsigned nWarps:5;
  // 占 1 位的无符号字段，提示 kernel 何时结束当前工作序列。
  unsigned isLast:1;
};
~~~

**`struct ncclWorkElem`**。普通集合操作的设备工作项，跟着每次工作发送给 kernel。 [include/devcomm.h](../../src/include/devcomm.h#L669)

~~~cpp
struct ncclWorkElem {
  // 执行入口和工作类型。设备先看 header，再按普通集合工作解析后续字段。
  struct ncclWorkElemHeader header;
  // 表示本工作是否携带已映射的对端用户缓冲；直达原语据此选工作项中的映射地址。
  uint8_t regUsed;
  // 本工作使用的直达传输标志，供相应集合算法的设备线程组使用。
  uint8_t direct;
  // 为真时 redOpArg 中的位模式代表地址，kernel 在执行归约前解引用。
  uint8_t redOpArgIsPtr;
  // 用户输入基址，从 ncclInfo.sendbuff 来。
  const void * sendbuff;
  // 用户输出基址，从 ncclInfo.recvbuff 来。
  void * recvbuff;
  // 本次操作的元素数。例子中 runRing() 读 256 后计算本片 nelem。
  size_t count;
  // Host 计算后交给对应算法的尾块或实际块大小参数，以元素为单位。
  size_t lastChunkSize;
  // 集合操作的 root 编号，Broadcast 按它判断根、末端和中间转发 rank。
  uint32_t root;
  // 当前通道在本工作内的逻辑分片编号，设备算法用它算用户数组的 offset。
  uint8_t bid;
  // 参加本工作的通道数，用来划分一次循环处理的数据范围。
  uint8_t nChannels;
  // 归约所需的 64 位参数槽。依 redOpArgIsPtr 的值，初始可能装标量位模式或地址。
  uint64_t redOpArg;
  // 布局补位，保持工作项布局满足源码的尺寸约束。
  uint64_t pad;
};
~~~

**`struct ncclDevRedOpFull`**。Host 将公开 API 的归约操作翻译后的设备侧信息。 [include/collectives.h](../../src/include/collectives.h#L51)

~~~cpp
struct ncclDevRedOpFull {
  // 设备归约操作枚举，Host 用它选对应 kernel 函数。
  ncclDevRedOp_t op;
  // 表明下面的 64 位值是标量本身，还是必须在设备上读取的标量地址。
  bool scalarArgIsPtr;
  // 实际参数或参数地址的 64 位存储，复制到 ncclWorkElem.redOpArg 后交给设备处理。
  uint64_t scalarArg;
};
~~~

</details>

<a name="sizes"></a>
### 1.3 读后面算式前，先记住这组输入

**源码定义** `NCCL_STEPS=8`、`MEM_ALIGN=4096`、`CUDA_IPC_MIN=2097152UL`。在本例使用的 64 位布局中，`sizeof(ncclSendMem)` 与 `sizeof(ncclRecvMem)` 都为 4,096 B，因为结构中各有一个 `MEM_ALIGN` 字节的 union 成员。后面的算例默认 x86-64、未覆盖环境变量。

| 数据区 | 源码提供什么 | 代入后得到的整区容量 |
| --- | --- | ---: |
| LL | 每 step 按 `NCCL_LL_LINES_PER_THREAD=8`、`NCCL_LL_MAX_NTHREADS=512`、每行 16 B；总计 8 step | `8×512×16×8 =` **524,288 B** |
| LL128 | 每 step 按 `NCCL_LL128_ELEMS_PER_THREAD=120`、`NCCL_LL128_MAX_NTHREADS=640`、每项 `uint64_t` 为 8 B；总计 8 step | `120×640×8×8 =` **4,915,200 B** |
| Simple | `DEFAULT_BUFFSIZE = 1 << 22` | **4,194,304 B** |

`computeBuffSizes()` 最终把这些大小写给 `comm->buffSizes[]` 和 Host 侧设备描述 `comm->hostDevComm.buffSizes[]`。按 8 槽均分独占 Simple 区得到 `524,288 B/槽`；设备的指针为 `float*` 时，`stepSize` 就是 `524,288/4=131,072` **个元素/槽**。本片实际写多少另看工作项的元素数。

![放大 Simple 区和第 2 槽，从 4 MiB 分到每槽大小和一片数据](transport-buffer-diagrams/02-simple-slots.svg)

三个协议区合计 `524,288 + 4,915,200 + 4,194,304 = 9,633,792 B`。这是后面多处反复出现的**推导值**。`NCCL_LL_BUFFSIZE`、`NCCL_LL128_BUFFSIZE`、`NCCL_BUFFSIZE` 可以分别覆盖默认容量，拓扑探测把 `cpuArch` 识别为 `NCCL_TOPO_CPU_ARCH_ARM` 时，Simple 默认改用 `DEFAULT_BUFFSIZE_ARM = 1 << 20 = 1,048,576 B`。出现这两种条件时，回到实际 `buffSizes[p]` 重新代入。

源码：[三个默认公式和环境变量覆盖](../../src/init.cc#L1053) · [步数与 LL 行格式](../../src/include/devcomm.h#L124) · [LL 与 LL128 的容量常量](../../src/include/devcomm.h#L198) · [对齐常量](../../src/include/comm.h#L55) · [设备 stepSize](../../src/collectives/device/prims_simple.h#L1245)

<details>
<summary>展开公共结构体、字段和连接复制顺序</summary>

`struct ncclTransport` 有 `name`、`canConnect`、`send` 和 `recv`。后两者是回调表 `ncclTransportComm`，分别定义分配、连接、释放和可选的 Proxy 回调。普通 rank 边由 `selectTransport()` 对当前方向选取可连接的 transport，表顺序为 P2P、SHM、NET、CollNet。一般的跨机连接会由 NET 接受。源码的 CollNet `canConnect()` 直接置 1，数组扫描也包含它。集合网络正常建链走独立的 `ncclTransportCollNetSetup()`，建立到 `nRanks` 号伪 peer 的连接。

建链和收发发生在不同时间。`setup()` 准备连接信息或让 Proxy 分配资源，`connect()` 得到可用地址并填入 Host 连接描述。Host 把描述交给 GPU，运行时 GPU 再按指针找到原来的缓冲。

| 阶段 | 数据赋给谁 | 源码 |
| --- | --- | --- |
| 建连接表 | `initChannel()` 分配 Host `channel->peers[nRanks+1]`、GPU `channel->devPeers[nRanks+1]`，为 CollNet 网络端点留出最后一个 peer | [channel.cc](../../src/channel.cc#L58) |
| `setup()` | 先给 `connector->transportComm` 赋回调表，再由回调填资源和小结构 `ncclConnect`。经 bootstrap 收发的是连接信息，例如文件名或句柄 | [transport.cc](../../src/transport.cc#L99) · [bootstrap 交换](../../src/transport.cc#L487) |
| `connect()` | 打开映射、建立后端连接，再填 Host `channel->peers[peer].send/recv[connIndex].conn` | [transport.cc](../../src/transport.cc#L512) |
| 把连接复制到 GPU | 普通连接各执行一次 `cudaMemcpyAsync(..., sizeof(ncclConnector), cudaMemcpyHostToDevice, transportSetupStream)`，最后同步该 stream；CollNet 把 connector 同步拷贝到 `channel->devPeers[nRanks]` 的相应方向槽位 | [普通连接复制](../../src/transport.cc#L512) · [CollNet 连接复制](../../src/transport.cc#L809) |
| 把表入口交给 kernel | `devCommSetup()` 分配 `ncclDevCommAndChannels`，复制 channel 和 `hostDevComm`。channel 中的 `devPeers` 指向此前分配的显存。`argsptrs[0]` 指向 Host 保存的 `comm->devComm` 参数值 | [devCommSetup](../../src/init.cc#L633) · [kernel 参数](../../src/init.cc#L539) · [发射处](../../src/enqueue.cc#L834) |
| 设备取地址 | `ncclKernel()` 按 `blockIdx.x` 取 channel，把 device comm 和 channel 描述符放入 CUDA shared memory `ncclShmem`。原语取 `ncclShmem.channel.devPeers[peer].recv[connIndex].conn` 等字段，实际数据仍从这些字段指向的内存读取 | [kernel](../../src/collectives/device/common.h#L528) · [Simple 原语构造](../../src/collectives/device/prims_simple.h#L1245) |

P2P 操作也可在预连接阶段补建 connector，直接更新设备 `devPeers` 表内的对应条目。`conn.buffs[]` 装的是 GPU 可用的地址值。Host 的 `transportComm`、`transportResources`、`proxyConn` 随整条 connector 复制，但 GPU 原语消费的是其中的 `conn` 子结构。用户张量地址另由工作项传入，`ncclShmem` 内也只有工作和连接描述等设备执行需要的元数据。

#### 公共结构体 · 先通过一个字段找到它实际指的内存

固定 `channelId=0`、`connIndex=0`、A 为 rank 0、B 为 rank 1。A 查 `channels[0].peers[1].send[0]`，B 查 `channels[0].peers[0].recv[0]`。`ncclPeer` 每个方向有 `NCCL_MAX_CONNS=2` 个 connector。`connIndex` 选的是这里的条目，和缓冲区内用 `step % NCCL_STEPS` 选出的槽号无关。

假设同一进程里 A 的发送块从 `0x10000000` 开始，B 的接收块从 `0x20000000` 开始。沿 P2P Write 建链和运行时依次读这几项。

| 源码里的表达式 | 本例中的值 | 从这个值能得到什么 |
| --- | --- | --- |
| A 的 `p2pSendResources.devMem` | `0x10000000`，类型是 `ncclSendMem*` | A 自己的发送控制结构起点 |
| A 的 `send->conn.buffs[NCCL_PROTO_SIMPLE]` | `0x20000000 + 0x531000 = 0x20531000` | B 接收块内 **整个 Simple 区**的 GPU 基址，来自 A 对 B 显存的映射 |
| A 的发送线程算出的目的地址 | `0x20531000 + 0x100000 = 0x20631000` | A 在槽 2 写本片的第一个字节。`0x100000` 就是 `2 × 524,288 B` |
| B 的 `recv->conn.buffs[NCCL_PROTO_SIMPLE]` | `0x20531000` | B 自己看到的 Simple 基址。本例选了同进程可直接使用地址的情况，跨进程两侧的虚拟地址可以不同 |
| A 的 `send->conn.head` / B 的 `recv->conn.head` | 都指向 A 发端的 `0x10000000` | `*head` 才是进度。前两步已消费时为 2，B 消费完本片后写 3 |
| A 的 `send->conn.tail` / B 的 `recv->conn.tail` | 都指向 B 收端的 `0x20000000` | `*tail` 才是进度。本片开始前该字段为 2，A 写完后把字段值更新到 3 |
| A 与 B 的 `conn.offsFifo` / `conn.sizesFifo` | 本例保持初始化的空指针 | 固定槽距 P2P 直接算地址，Simple 的进度由两端 GPU 通过 `head/tail` 协调 |

##### ncclConnInfo · GPU 原语用的连接描述

| 成员和类型 | 谁在什么时候写，存什么 | 谁读，有什么效果 |
| --- | --- | --- |
| `char* buffs[NCCL_NUM_PROTOCOLS]` | 各 Transport 的 `connect()` 填 GPU 可访问的协议区基址。四种路径的基址来源和物理位置分别见第 2–5 节 | `loadRecvConn()/loadSendConn()` 按协议编号取。如 Simple 转成 `T* connEltsFifo`，再用固定槽距或 `offsFifo` 找本片 |
| `uint64_t* head` | `connect()` 先绑定到发送侧控制字段或本地方向对应的同步字段 | Simple 的 `RoleWaitSend` 读 `*head`，检查可写额度。`RolePostRecv` 用 `*head=step` 发布消费进度。NET/CollNet 的相应一方是本地 Proxy |
| `uint64_t* tail` | `connect()` 绑定到接收控制字段，某些 NET/CollNet 路径改用 `gdcSync` 的 GPU 视图 | `RoleWaitRecv` 读 `*tail` 等待已发布的数据。`RolePostSend` 或接收 Proxy 在数据就绪后更新它 |
| `int direct` | Setup 写位标记，如 `NCCL_DIRECT_WRITE/READ`、`NCCL_IPC_WRITE/READ` 或 `NCCL_DIRECT_NIC` | Simple 装载连接时结合模板参数、工作项标记和连接号决定能否用用户缓冲直达。`DIRECT_NIC` 标记 NIC 数据路径的能力 |
| `int shared` | NET setup 把 `req.shared` 与 `conn.shared` 一起设置 | Host 用于该连接的共享模式处理。设备选择动态地址时检查 `conn.offsFifo` 是否为空 |
| `void** ptrExchange` | P2P connect 填 `&ncclSendMem.ptrExchange`，是指向一个地址槽的指针 | `setDataPtrs()` 的提供方写入地址编码，消费方取地址后清空。见 [用户缓冲直达](#p2p-exchange) |
| `uint64_t* redOpArgExchange` | P2P connect 填发送控制区两个标量槽的首地址 | Direct Read 提供者写带就绪位的高低两半，接收归约线程重组到 `ncclShmem.redOpArgs[1+index]` |
| `int* sizesFifo` | NET send/recv connect 及 CollNet send connect 绑定到相应接收控制结构的数组 | 发送 GPU 写槽的字节数，发送 Proxy 据此发请求。NET 发送侧 `-1` 表示待 GPU 填写 |
| `int* offsFifo` | 共享 NET 或 CollNet connect 绑定到相应接收控制结构的偏移数组 | Proxy 写相对池基址的字节偏移，Simple GPU 原语取 `offsFifo[step % 8]`。`T*` 加法需将偏移除以 `sizeof(T)` |
| `uint64_t step` | 已清零的连接从 0 起步，GPU 原语构造时读取，并按 chunk 的步数规则对齐。原语写回连接时保存下一次的进度 | 下一个设备操作继续同一连接的序号。NET 另有 Proxy 侧 `resources->step`，两方经共享控制区协调 |
| `uint64_t llLastCleaning` | 这一版本保留的连接成员。当前本文所追踪的原语没有通过这个成员推进清理 | LL 普通路径由 `sendStep/sendConnHead` 和 `NCCL_LL_CLEAN_MASK` 判断清理条件 |

源码：[连接描述](../../src/include/devcomm.h#L314) · [接收线程读 conn](../../src/collectives/device/prims_simple.h#L1000) · [发送线程读 conn](../../src/collectives/device/prims_simple.h#L1104) · [设备保存 step](../../src/collectives/device/prims_simple.h#L1343) · [LL 清理条件](../../src/collectives/device/prims_ll.h#L294)

##### ncclSendMem、ncclRecvMem · conn 里指针指向的实际字段

##### 展开两个控制结构的成员、偏移和 4,096 B 来源

两个结构都用了 union。按常见 64 位 ABI，`sizeof(uint64_t)=8`、`sizeof(void*)=8`、`sizeof(int)=4`。取 `CACHE_LINE_SIZE=128`、`NCCL_STEPS=8`、`MEM_ALIGN=4096`。同一 union 中的布局视图共享存储，`pad3/pad4` 的 4,096 B 决定最终 `sizeof`。

| 结构与成员 | 偏移与长度 | 运行时含义 |
| --- | --- | --- |
| `ncclSendMem.head` | 偏移 0，8 B | 消费进度或发送额度，连接的 `head` 指向这里时，读写双方通过这个值配合 |
| `ncclSendMem.pad1` | `128 - 8 = 120 B` | 填满第一段 128 B，让指针交换从偏移 128 B 开始 |
| `ncclSendMem.ptrExchange` | 128，8 B | 直达路径发布的地址槽。`conn.ptrExchange` 保存这个槽的地址 |
| `ncclSendMem.redOpArgExchange[2]` | 两槽分别从 136、144 开始，各 8 B | Direct Read 交换归约标量低半和高半，GPU 利用各槽的非零标记等待 |
| `ncclSendMem.pad2` | `128 - 8 - 2×8 = 104 B` | 填满第二段 128 B |
| `ncclSendMem.offsFifo[8]` | 256，32 B | 结构中保留此成员。当前 NET/CollNet 连接实际绑定的是 `ncclRecvMem.offsFifo[]` |
| `ncclSendMem.pad3` | union 偏移 0，4,096 B | 发送控制区的长度下限，覆盖了前面的 288 B 布局 |
| `ncclRecvMem.tail`、`pad1` | `tail` 在 0，8 B，补齐 120 B | 数据发布进度。可选 GDRCopy 时设备的 `conn.tail` 可以转用独立的同步区 |
| `ncclRecvMem.sizesFifo[8]` | 128，32 B | 发送侧本地 GPU 给发送 Proxy 写的每槽长度。发送 Proxy 使用它与 `tail` 判定并提交传输 |
| `ncclRecvMem.offsFifo[8]` | 160，32 B | Proxy 给 GPU 写的共享池偏移。可代入 [NET 槽 2 算例](#net-offset-example) |
| `ncclRecvMem.flush`、`pad4` | `flush` 在 192，4 B。`pad4` 从 0 覆盖 4,096 B | `flush` 是结构里保留的字段。本文追踪到的可选 GDRCopy flush 使用 Proxy 的 `gdcFlush` 指针。`pad4` 决定接收控制区长度下限 |

算出来的发送控制字段末尾为 `256 + 8 × 4 = 288 B`，接收控制字段末尾为 `192 + 4 = 196 B`。两边都小于各自 union 的 4,096 B 数组，因此本例 `sizeof(ncclSendMem) = sizeof(ncclRecvMem) = 4,096 B`。

源码：[发送结构](../../src/include/comm.h#L92) · [接收结构](../../src/include/comm.h#L144) · [NET 绑定 FIFO](../../src/transport/net.cc#L870) · [NET 单独设置 GDRCopy flush](../../src/transport/net.cc#L2007)


##### 从 communicator、channel 到工作项与连接回调

##### 展开对象层级，以及 ncclTransport、ncclConnector、ncclProxyConnector 和工作项各成员的职责

| 对象或成员 | 值从哪里来 | 这次追踪中怎么用 |
| --- | --- | --- |
| `ncclComm.rank/nRanks`、`channels[]` | communicator 初始化保存当前 rank 和总数，按拓扑初始化各 channel | 用 `channelId` 得到本 rank 的 channel，`nRanks` 同时用于给 CollNet 留伪 peer 索引 |
| `ncclComm.buffSizes[p]`、`hostDevComm.buffSizes[p]` | `computeBuffSizes()` 同时写两份。以 Simple 为例各存 4,194,304 B | Host 分配/注册按 `comm` 值计算，device 的 `ncclShmem.comm.buffSizes[p]` 按同一值算槽距 |
| `ncclChannel.id`、`ring/tree/collTree` | channel 初始化及拓扑连接填 channel 编号与各算法的邻接关系 | 算法决定这一步从哪一 rank 收、向哪一 rank 发。`collTree.out` 在 CollNet head 图中可指 `nRanks` |
| `ncclChannel.peers/devPeers`、`ncclPeer.send[]/recv[]` | `initChannel()` 分配 Host/设备 peer 表，各自 `nRanks+1` 项。每项有两个发送与两个接收条目 | 根据 `peer`、方向、`connIndex` 找 `ncclConnector`。初始化时先填 CPU 项，再拷到设备项 |
| `ncclChannel.workFifo/workFifoDev` | 初始化建立工作队列及设备可读视图。启用相应 GDRCopy 时另用 `workFifoGdr/gdrMemDesc` | 存的是工作描述。`workFifoTail` 由 CPU 入队推进，`index` 是 GPU 消费位置，`workCount` 与 `totalSize` 支持聚合分配和 launch |
| `ncclDevComm.rank/nRanks/buffSizes/abortFlag/channels` | `devCommSetup()` 将 Host 设备描述和 channel 复制到设备视图 | kernel 拿到 `ncclDevComm*`，可检查 abort 标志，并取得通道描述和协议容量 |
| `ncclWorkElem.sendbuff/recvbuff/count` | `computeColl()` 从 `ncclInfo` 保存用户指针和元素数 | 算法从这两个用户指针取或写数据。用户元素下标、连接槽字节偏移分别相加 |
| `ncclWorkElem.header.funcIndex/type/nWarps/isLast` | 入队及工作聚合代码填定设备函数索引、工作类型、参与 warp 数与队列结束标记 | GPU 据此选算法/协议函数、读取正确工作结构和处理队列 |
| `ncclWorkElem.lastChunkSize/bid/nChannels/root` | Host 按算法和协议计算并写入 | 设备据此推导当前通道的张量范围。例如 `lastChunkSize` 在相关集合工作项中按元素数传入，不能直接当作协议槽的字节数 |
| `ncclWorkElem.regUsed/direct/redOpArgIsPtr/redOpArg` | Host 根据注册路径、操作描述和参数来源填这些字段 | GPU 据此查注册的用户地址、选择直达能力，必要时先加载设备标量再传给归约原语 |
| `ncclWorkElemReg.elem/dnInputs/dnOutputs/upOutputs` | 注册路径中将普通工作项与已映射的邻居用户输入或输出地址一起保存 | `setDataPtrs()` 在 `regUsed` 时取得当前进程可访问的远端地址 |

| 回调对象或成员 | 赋值和使用 |
| --- | --- |
| `ncclTransport.name[4]/canConnect/send/recv` | 四种 transport 静态定义名字、可行性检查函数及两个方向的回调表。`selectTransport()` 选定某个方向的表 |
| `ncclTransportComm.setup/connect/free` | Host 依次准备或解释协商信息、生成运行时指针、最后释放或关闭映射。P2P、SHM、NET、CollNet 使用不同实现 |
| `ncclTransportComm.proxySharedInit/proxySetup/proxyConnect/proxyFree/proxyProgress` | Proxy 调用的可选函数指针，依次服务于共享资源预初始化、协商资源、完成连接、释放、推进每片数据。P2P 的 Proxy 回调可申请显存，运行时数据路径走 GPU 原语 |
| `ncclConnect.data[CONNECT_SIZE]` | 本版是 **128 B** 固定大小的协商载体。大多数路径把自己的 setup 信息写入，再由 bootstrap 交给对端 connect。例如 SHM 放文件名后缀、P2P 放资源拥有方和 CUDA IPC 信息 |
| `ncclConnector.connected/comm` | `initChannel()` 将 owner communicator 指针写入 Host 条目。普通 transport 建链成功将 `connected` 置 1。连接位图准备逻辑用它识别已建连接 |
| `ncclConnector.transportComm/transportResources/conn/proxyConn` | `transportComm` 保存选定的回调表。`transportResources` 保存此条目自己的 Host 资源指针，如 P2P 的 `p2pSendResources*`。`conn` 保存 GPU 运行字段，`proxyConn` 保存 Host 与本地某个 Proxy 的关联 |
| `ncclProxyConnector.rank/localRank/comm/connection` | `ncclProxyConnect()` 保存目标 Proxy 的 rank 及节点内索引，`comm` 是发起侧 communicator。`connection` 是 Proxy 返回的连接标识。在跨进程场景它作为值传回 Proxy，发起侧通过 socket 和它定位服务对象 |
| `ncclProxyConnection.transport/send/localRank/sock/tcomm` | Proxy 服务线程读取建链请求并保存 transport 编号、方向、节点内索引、套接字。`tcomm` 指向 `ncclTransports[transport]` 中该方向的回调 |
| `ncclProxyConnection.transportResources/shared/proxyAppend/proxyAppendPtr` | Proxy 的 Setup/Connect 填自己的资源对象、是否共享及后续 Proxy 工作的追加位置。与 Host connector 同名的 `transportResources` 各有独立用途 |

源码：[初始化 peer 表](../../src/channel.cc#L66) · [Host 与 device 的工作结构](../../src/include/devcomm.h#L635) · [Host 填工作项](../../src/enqueue.cc#L1519) · [Transport 与协商结构](../../src/include/transport.h#L114) · [Proxy 连接字段](../../src/include/proxy.h#L590) · [Host 连接 Proxy](../../src/proxy.cc#L2356) · [Proxy 绑定方向回调](../../src/proxy.cc#L2726)


<a name="work-input-fields"></a>
#### ncclInfo 在 P2P 算例里装了什么

`ncclBroadcast()` 一进来就把应用参数装进 `ncclInfo info`。这是 Host 的**本次操作参数**，CPU 根据它选算法、生成工作项。GPU 再读 `ncclWorkElem` 中复制好的部分成员。

| ncclInfo 的成员 | 主例的值或来源 | 下一步用来做什么 |
| --- | --- | --- |
| `coll`、`opName` | 入口写 `ncclFuncBroadcast` 和 `"Broadcast"` | `coll` 参与选择设备函数，`opName` 给日志等路径使用 |
| `sendbuff`、`recvbuff` | 应用传入的指针，已指到原数组的元素 1024 | `computeColl()` 复制到 `work->sendbuff/recvbuff`。GPU 从它们得到用户数组起点 |
| `count`、`datatype` | 256 个元素，`ncclFloat32` | CPU 用类型大小算 `nBytes=1,024`；GPU 使用对应的数据类型加载元素 |
| `op`、`opFull` | Broadcast 入口初始化 `op=ncclSum`。Host 后续转换为设备侧 `opFull` | `opFull` 参与设备函数索引和参数设置。这条 Broadcast 路径的原语执行复制 |
| `root` | 应用指定 rank 0（A） | 传进 `work->root`。Ring 路径按它区分发送、接收或中间转发的 rank |
| `comm`、`stream` | 应用给的 communicator 和 CUDA 流 | `comm` 找本 rank 的拓扑、连接表和资源，`stream` 决定本次工作进入哪条 CUDA 流 |
| `chunkSteps`、`sliceSteps` | Broadcast 的两个入口常量都为 1 | 这两个量按步计。Simple 原语模板用这些常量指定一块几片、一片推进几步 |
| `algorithm`、`protocol`、`pattern` | Host 按操作与拓扑选择。本文假定 Ring、Simple。Broadcast 使用流水形态 | 算法、协议进入 `work->header.funcIndex`；`pattern` 用于选择 Proxy 服务哪些连接 |
| `nChannels`、`nThreads` | Host 选择本项工作使用的通道数和线程数，本例假定 `nChannels=1` | 设备拿 `work->nChannels` 切本项工作，`work->header.nWarps` 给出工作使用的 warp 数 |
| `nstepsPerLoop`、`nchunksPerLoop` | Host 根据通信形态计算。Broadcast 流水形态的一轮为一步、一个 chunk | 参与计算 Proxy 的传输步数 |
| `chunkSize`、`channelId` | `ncclInfo` 也供 Send/Recv 调度复用，其中 `channelId` 标注当前分段的通道，`ncclProxyComputeP2p()` 将计算的大小写给 `info->chunkSize` | 本例 Broadcast kernel 的同名局部 `chunkSize` 来自 `Proto::calcBytePerStep()`。先看这个名字属于 `ncclInfo` 还是 `runRing()` |

本例 `ncclInfo.count=256 → work->count=256 → runRing() 的 size=256 → nelem=256`，整条链都按**元素数**计。乘上类型大小才得到 1,024 B。源码：[ncclInfo 定义](../../src/include/info.h#L83) · [Broadcast 填 info](../../src/collectives/broadcast.cc#L58) · [computeColl 填工作项](../../src/enqueue.cc#L1519) · [Send/Recv 的 info->chunkSize](../../src/proxy.cc#L1256)。

<a name="setup-argument-fields"></a>
#### 把 selectTransport() 的参数代入 P2P 算例

| 变量 | A 发送侧 | B 接收侧 | 函数用它做什么 |
| --- | --- | --- | --- |
| `comm->rank`、`myInfo` | rank 0，`&commA->peerInfo[0]` | rank 1，`&commB->peerInfo[1]` | 找本端拓扑与进程信息 |
| `peer`、`peerInfo` | 对端 rank 1，`&commA->peerInfo[1]` | 对端 rank 0，`&commB->peerInfo[0]` | 选对端表项，并送进 transport 可达性检查 |
| `channelId`、`type`、`connIndex` | 0、发送模板实例 1、0 | 0、接收模板实例 0、0 | 选通道、方向和该方向的连接条目。数据槽另由 `step%NCCL_STEPS` 选择 |
| `graph`、`ret` | Ring 建链传 Ring 图。可用时 `canConnect()` 写 `ret=1` | 同样 | `graph` 带建链的拓扑信息，`ret` 单独回答该 transport 是否可用 |
| `sendMask/recvMask`、`c` | `sendMask` 第 0 位有效时处理 `c=0` 的发送条目 | `recvMask` 第 0 位有效时处理 `c=0` 的接收条目 | 掩码挑出需要建链的通道。`sendData/recvData` 给每个通道的 `connect()` 递交对应的协商记录 |

源码：[挑选 connector 和 transport](../../src/transport.cc#L99) · [逐通道准备与交换连接描述](../../src/transport.cc#L441) · [解包并复制设备表项](../../src/transport.cc#L505)。

</details>

<a name="p2p"></a>
## 2. P2P：两张 GPU 访问同一块显存

<a name="p2p-member-reference"></a>
### 2.1 先认识 P2P 的结构体和变量

这条路径的应用数据在 GPU 显存里。A 和 B 各有一份本地资源记录，从对端收到的交换信息用来打开对端显存。

| 结构体、成员或变量 | 本例中保存什么 | 后续用途 |
| --- | --- | --- |
| `p2pSendResources.devMem` | A 的发送块基址，类型 `ncclSendMem*` | 给 `send->conn.head` 以及直达交换字段赋地址 |
| `p2pRecvResources.devMem` | B 的接收块基址，类型 `ncclRecvMem*` | 给 `recv->conn.tail` 赋地址。Write 模式下，控制区后面是三个协议区 |
| `p2pConnectInfo.rank/read/p2pBuff` | 原分配所在 rank、选 Read 或 Write、分配地址信息 | 对端用 `rank` 找正确的 GPU 和进程，按 `read` 确定 Simple 放在哪端 |
| `ncclP2pBuff.directPtr/devIpc` | 分配得到的地址和导出的 CUDA IPC 句柄 | 同进程的 `p2pMap()` 可使用 peer 可访问地址；跨进程打开 `devIpc` 得到本进程的映射地址 |
| `remDevMem`、`sendMemIpc/recvMemIpc` | `remDevMem` 是 connect 导入的对端块地址。后两项留存打开过的 IPC 映射首地址 | Connect 用对端块填 `conn`，释放时关闭各自打开的映射 |
| `sendSize/recvSize`、`buff` | 两个方向请求的分配长度，以及 connect 划协议区时的当前字节地址 | 前两个送 Proxy 申请。`buff` 每放好一个区，就增加该协议的容量 |
| `conn.ptrExchange/redOpArgExchange` | 指向发送控制区内的地址槽和标量槽 | 用户缓冲直达时，用来交接对端用户地址以及直接读取输入做归约时的标量。普通中转时走 `buffs[]` |

~~~mermaid
flowchart TD
  A["A · p2pSendResources.devMem"] --> SA["A 显存块 · head / 直达交换字段"]
  B["B · p2pRecvResources.devMem"] --> RB["B 显存块 · tail / Write 数据区"]
  SA -->|"B 连接后看见的 remDevMem"| BR["B 的 recv conn"]
  RB -->|"A 连接后看见的 remDevMem"| AS["A 的 send conn"]
~~~

源码：[P2P 记录和资源类型](../../src/transport/p2p.cc#L21) · [p2pMap](../../src/transport/p2p.cc#L430)

<details>
<summary>逐项查看 P2P 资源记录和 Proxy Setup 参数</summary>

<a name="p2p-object-fields"></a>
#### P2P 方向资源与 Proxy 参数

| 对象或成员 | 主例中装的值 | 哪条源码接着用 |
| --- | --- | --- |
| A 的 `p2pSendResources.devMem` | A 的显存控制头，类型 `ncclSendMem*` | `p2pSendConnect()` 将其中 `head` 和两个交换字段的地址填入 `conn` |
| B 的 `p2pRecvResources.devMem` | B 的显存控制头，类型 `ncclRecvMem*`，数据区紧接在它后面 | `p2pRecvConnect()` 绑定 `conn.tail`，从 `(char*)(devMem+1)` 后铺三个协议区 |
| `p2pConnectInfo.rank` | A 发出 0，B 发出 1。拓扑选择中间 rank 时，则填资源实际分配所在的 rank | Connect 用 `comm->peerInfo + info->rank` 找对应的进程和 GPU |
| `p2pConnectInfo.read` | 本例为 0，Read 时为真 | 控制 `sendSize/recvSize` 与 `buffs[SIMPLE]` 放在发送端还是接收端 |
| `p2pConnectInfo.p2pBuff.directPtr/devIpc` | Proxy 返回分配指针及导出的 CUDA IPC 句柄 | 同进程 `p2pMap()` 使用 `directPtr`。跨进程打开 `devIpc` 得到当前进程可访问的地址 |
| `sendMemIpc/recvMemIpc` | 记录本进程打开的发送块、接收块 IPC 映射首址。同进程记录为空 | 释放时关闭有记录的映射。原始分配指针由负责申请的 Proxy 持有 |
| `connectInfo/info/remDevMem` | 对端传来的记录、按 P2P 类型解释后的记录、导入后得到的对端地址 | Host 通过 `remDevMem` 计算对端字段地址，之后只把需要的地址保存到 `conn` |
| `reqBuff/reqSize/respBuff/respSize/done` | Proxy setup 输入一个 `int size`，输出一个 `ncclP2pBuff`。校验两边字节数后置 `*done=1` | Host 从响应取回分配记录。这里的 `done` 表示控制调用完成 |

源码：[P2P 描述类型](../../src/transport/p2p.cc#L21) · [发送 setup](../../src/transport/p2p.cc#L513) · [接收 setup](../../src/transport/p2p.cc#L637) · [Proxy 消费参数并回填](../../src/transport/p2p.cc#L961)。

</details>

<a name="typed-p2p-fields"></a>
#### 对照 P2P 结构体的真实声明

**`struct ncclP2pBuff`**。Proxy 申请显存后返回的一对地址信息。 [transport/p2p.cc](../../src/transport/p2p.cc#L21)

~~~cpp
struct ncclP2pBuff {
  // ncclCudaCalloc() 回填的显存分配起点。分配所在的 Proxy 在释放时继续持有它；同进程映射可以拿它直接访问。
  void* directPtr;
  // cudaIpcGetMemHandle() 导出的 CUDA IPC 句柄。别的进程用它打开这同一块分配并取得本进程的显存地址。
  cudaIpcMemHandle_t devIpc;
};
~~~

**`struct p2pConnectInfo`**。写入 ncclConnect 再发给对端的 P2P 建链记录。 [transport/p2p.cc](../../src/transport/p2p.cc#L36)

~~~cpp
struct p2pConnectInfo {
  // 显存实际由哪个 rank 的 Proxy 申请。会经过中转 rank 时，这里填实际分配者，connect 用它找分配者的 peerInfo。
  int rank;
  // 由拓扑与参数选择的整数标志。1 时 Simple 中转区放发送块，0 时放接收块。
  int read;
  // 内嵌显存返回记录，包含直接地址与 IPC 句柄，接收该记录后用 p2pMap() 恢复可访问地址。
  struct ncclP2pBuff p2pBuff;
};
~~~

**`struct p2pSendResources`**。挂在本方向 Host connector 的 transportResources 中，供 connect 和 free 取回。 [transport/p2p.cc](../../src/transport/p2p.cc#L56)

~~~cpp
struct p2pSendResources {
  // A 本端发送块（ncclSendMem）的可访问地址。Write 时块内逻辑上只有控制区；Read 时 Simple 区从 devMem+1 开始。
  struct ncclSendMem* devMem;
  // 如果本进程通过 CUDA IPC 打开过发送块，保存打开得到的映射首址，free 用它关闭该映射。
  void* sendMemIpc;
  // 如果本进程通过 CUDA IPC 打开过接收块，保存打开得到的映射首址，free 用它关闭该映射。
  void* recvMemIpc;
};
~~~

**`struct p2pRecvResources`**。挂在本方向 Host connector 的 transportResources 中，供 connect 和 free 取回。 [transport/p2p.cc](../../src/transport/p2p.cc#L75)

~~~cpp
struct p2pRecvResources {
  // B 本端接收块（ncclRecvMem）的可访问地址。Write 时 devMem+1 是 LL 区起点，之后是 LL128 和 Simple。
  struct ncclRecvMem* devMem;
  // 如果本进程通过 CUDA IPC 打开过发送块，保存打开得到的映射首址，free 用它关闭该映射。
  void* sendMemIpc;
  // 如果本进程通过 CUDA IPC 打开过接收块，保存打开得到的映射首址，free 用它关闭该映射。
  void* recvMemIpc;
};
~~~

<details>
<summary>逐变量看 P2P Setup、Connect 和 Proxy 参数</summary>

**P2P 申请、映射与回填用到的变量**。两个 Connect 都有 remDevMem，因通信方向不同，声明指向不同的结构。

| 源码声明（含类型） | 这句怎样读，值往哪里走 |
| --- | --- |
| `void** devMem` | p2pMap() 输出地址的位置。调用点传 &resources->devMem 或 &remDevMem，函数写 *devMem 回填可访问显存首址。 [源码](../../src/transport/p2p.cc#L430) |
| `void** ipcPtr` | p2pMap() 输出 IPC 映射记录的位置。跨进程时记录打开得到的首址，同进程时写 NULL。 [源码](../../src/transport/p2p.cc#L430) |
| `int useRead, intermediateRank` | 同一行声明两个 int。前者由 p2pGetInfo() 输出读写方向；后者为分配的中间 rank，-1 表示没有中间 rank。 [源码](../../src/transport/p2p.cc#L530) |
| `struct p2pConnectInfo* info` | Setup 把通用记录 connectInfo 按 P2P 布局解释，然后填 rank、read 和 p2pBuff。 [源码](../../src/transport/p2p.cc#L538) |
| `int sendSize` | 起值是发送控制头的字节数。Read 时加 Simple；对齐后发给 Proxy 作为显存申请参数。 [源码](../../src/transport/p2p.cc#L552) |
| `int recvSize` | 起值是接收控制头的字节数。按 read 选择保留哪些协议区，再对齐并发给 Proxy。 [源码](../../src/transport/p2p.cc#L671) |
| `struct ncclRecvMem* remDevMem` | A 的 Send Connect 中，p2pMap() 输出 B 接收块在 A 可访问的地址；A 由此取 B 的 tail 和数据区。 [源码](../../src/transport/p2p.cc#L744) |
| `struct ncclSendMem* remDevMem` | B 的 Recv Connect 中，p2pMap() 输出 A 发送块在 B 可访问的地址；B 由此取 A 的 head 与两个交换字段。 [源码](../../src/transport/p2p.cc#L824) |
| `char* buff` | A 从 B 接收头之后开始按字节走；每填写一项 conn.buffs[p]，就加上该协议分配的字节数。 [源码](../../src/transport/p2p.cc#L757) |
| `void* reqBuff` | Proxy Setup 的输入地址，这里实际指向一个 int 型的申请字节数。 [源码](../../src/transport/p2p.cc#L961) |
| `int reqSize` | 输入字节长度。必须与 sizeof(int) 一致，Proxy 才按 int 解出请求。 [源码](../../src/transport/p2p.cc#L961) |
| `void* respBuff` | Proxy Setup 的输出地址，实际按 ncclP2pBuff* 解释并写入分配地址和句柄。 [源码](../../src/transport/p2p.cc#L961) |
| `int respSize` | 输出区域的长度，用于校验能容纳一条完整的 ncclP2pBuff。 [源码](../../src/transport/p2p.cc#L961) |
| `int* done` | Proxy Setup 完成标志的地址，申请和句柄准备完成后执行 *done=1。 [源码](../../src/transport/p2p.cc#L961) |
| `int size` | 对 reqBuff 解引用得到对齐后的申请字节数，直接作为 ncclCudaCalloc() 的大小参数。 [源码](../../src/transport/p2p.cc#L967) |
| `struct ncclP2pBuff* p2pBuff` | respBuff 的具体类型，下一行让 allocator 回填 directPtr，随后导出 devIpc。 [源码](../../src/transport/p2p.cc#L973) |
| `cudaError_t res` | cudaIpcGetMemHandle() 返回的 CUDA 状态，失败时走清理和报错路径。 [源码](../../src/transport/p2p.cc#L980) |

</details>

<a name="p2p-size"></a>
### 2.2 函数怎样申请，A 和 B 各要多大

1. `p2pSendSetup()` 用 `sizeof(ncclSendMem)` 起算 `sendSize`。Read 时再加 Simple，因为这时 Simple 留在 A。
2. `p2pRecvSetup()` 用 `sizeof(ncclRecvMem)` 起算 `recvSize`，逐项加要留在 B 的协议区。Read 只把 Simple 移走，LL 和 LL128 仍留在 B。
3. 两边各执行一次 `ALIGN_SIZE(size, CUDA_IPC_MIN)`，即 `((size + align - 1) / align) * align`。除法取整数商。然后以 `ncclProxyMsgSetup` 把对齐后的值交给 `p2pProxySetup()`。Proxy 调 `ncclCudaCalloc(..., size)`，分配并清零显存，再导出 IPC 句柄。

| 默认 x86-64 算例 | A 的 `sendSize` | B 的 `recvSize` |
| --- | --- | --- |
| Write | `4,096 B` → 按 2 MiB 对齐为 **2 MiB** | `4,096+524,288+4,915,200+4,194,304=9,637,888 B` → 对齐为 **10 MiB** |
| Read | `4,096+4,194,304=4,198,400 B` → 对齐为 **6 MiB** | `4,096+524,288+4,915,200=5,443,584 B` → 对齐为 **6 MiB** |

Write 中 B 的原始长度超过 8 MiB，所以选择五个 2 MiB 单位。完整代入的整数商分别为 `(4,096+2,097,151)/2,097,152=1` 和 `(9,637,888+2,097,151)/2,097,152=5`，再各自乘 `2,097,152 B`。两端本方向的请求合计 `2,097,152+10,485,760=12,582,912 B`。三个协议区是 **B 那一块分配里的三个区间**，A 与 B 各申请一块。IPC 句柄用于打开这块 CUDA 分配。同进程的可访问 peer 指针则可以直接使用。

![P2P Write 分配图，标出 A 的控制头、B 的各协议区和 2 MiB 对齐余量](transport-buffer-diagrams/03-p2p-allocation.svg)

源码：[sendSize](../../src/transport/p2p.cc#L552) · [recvSize](../../src/transport/p2p.cc#L671) · [ALIGN_SIZE](../../src/include/align.h#L32) · [p2pProxySetup](../../src/transport/p2p.cc#L961)

### 2.3 申请后的地址怎样传，赋给谁

- Setup 先把本端分配的可用地址存进本端 `resources->devMem`。接着 bootstrap 交换含 `p2pBuff` 的 `p2pConnectInfo`。A 收到 B 的那条记录后，`p2pSendConnect()` 通过 `p2pMap()` 得到 B 接收块在 A 可用的 `remDevMem`。B 也导入 A 的发送块。
- Write 模式下，A 的 `buff=(char*)(remDevMem+1)` 跨过 B 的接收控制头，B 的 `buff=(char*)(resources->devMem+1)` 跨过自己的接收控制头。`buffs[p]=buff` 后把 `buff` 加 `buffSizes[p]` 继续铺下一个区。于是两侧的 `buffs[SIMPLE]` 都指向 B 的同一块 Simple。
- A 写 `send->conn.head=&resources->devMem->head`、`tail=&remDevMem->tail`。B 写 `recv->conn.head=&remDevMem->head`、`tail=&resources->devMem->tail`。读图时，始终回到 **A 的 head、B 的 tail** 两个真实字段。
- `ncclTransportP2pSetup()` 对两侧各自调用 `connect()`，再把 Host `ncclConnector` 复制到对应 `devPeers` 表项。GPU 用 `ncclConnector.conn` 查看地址，Host 仍用各自 `transportResources` 管理资源。

![分配地址怎样经 bootstrap、Host conn 和设备 devPeers 到 GPU](transport-buffer-diagrams/04-host-to-gpu.svg)

源码：[p2pSendConnect](../../src/transport/p2p.cc#L733) · [p2pRecvConnect](../../src/transport/p2p.cc#L813) · [设备表复制](../../src/transport.cc#L511)

<details>
<summary>查看 P2P Write 的 Host 赋值源码</summary>

#### P2P Write 的关键连接赋值

以下是主例实际走到的 Write 分支，省略读路径和校验。

~~~cpp
// A：p2pSendConnect
char* buff = (char*)(remDevMem+1);
for (int p=0; p<NCCL_NUM_PROTOCOLS; p++) {
  send->conn.buffs[p] = buff;
  buff += send->comm->buffSizes[p];
}
send->conn.tail = &remDevMem->tail;
send->conn.head = &resources->devMem->head;
~~~

~~~cpp
// B：p2pRecvConnect
char* buff = (char*)(resources->devMem+1);
for (int p=0; p<NCCL_NUM_PROTOCOLS; p++) {
  recv->conn.buffs[p] = buff;
  buff += recv->comm->buffSizes[p];
}
recv->conn.tail = &resources->devMem->tail;
recv->conn.head = &remDevMem->head;
~~~

| 填入的字段 | A 从哪得到它 | B 从哪得到它 | 最终两边访问的地方 |
| --- | --- | --- | --- |
| `buffs[SIMPLE]` | B 显存的对端视图 `remDevMem`，先过控制结构再跳过 LL 和 LL128 | B 显存的本地视图 `devMem`，用相同的布局 | **B 的 Simple 区起点**，还要加本次槽的距离 |
| `tail` | `&remDevMem->tail` | `&resources->devMem->tail` | **B 控制区的数值**，由 A 写完后更新，B 等这个值 |
| `head` | `&resources->devMem->head` | `&remDevMem->head` | **A 控制区的数值**，由 B 读完后更新，A 等这个值 |

`remDevMem+1` 此时还是结构体指针，跨过一个 `ncclRecvMem`。转成 `char* buff` 之后，`buff += buffSizes[p]` 每次走指定的字节数。这两种加法决定了 `buffs[SIMPLE]` 为什么正好落在 B 数据块里的 Simple 起点。源码见 [A 怎么填 conn](../../src/transport/p2p.cc#L733) 与 [B 怎么填 conn](../../src/transport/p2p.cc#L813)。

</details>

<a name="p2p-simple-code"></a>
<a name="device-object-fields"></a>
### 2.4 device 侧怎样找到、读出并归还一片

Simple 的 `loadSendConn()/loadRecvConn()` 从 `devPeers` 取连接描述。等待线程把 `buffs[SIMPLE]` 转成 `T* connEltsFifo`，然后由 `waitPeer()` 加 `(step%NCCL_STEPS)*stepSize` 找槽。在本例：

| 线程 | 临时 `connStepPtr` 绑定谁 | 做什么 |
| --- | --- | --- |
| A 等待发送 | `head` | `head+8` 达到 `step+1` 才把槽地址填到 `dsts[]` |
| A 发送完成 | `tail` | 负责搬数据的线程写完后，发布 `tail=step+1` |
| B 等待接收 | `tail` | `tail` 达到 `step+1`，把槽地址填进 `srcs[]` |
| B 接收完成 | `head` | 读取数据并写入本地输出后，发布 `head=step+1` |

`ncclShmemGroup.srcs[]/dsts[]` 是 block 内共享的**指针列表**。`loadRecvConn/loadSendConn()` 还在 `recvConns[]/sendConns[]` 保存选中的连接，原语结束时据此保存 `conn->step`。搬运线程只在两边都填好当前片的指针后，用 `ReduceOrCopyMulti()` 读源写目标。

~~~mermaid
sequenceDiagram
  participant A as GPU A
  participant M as B 显存槽与 tail
  participant B as GPU B
  A->>A: 读 A 的 head，确认槽可写
  A->>M: 对槽写数据
  A->>M: 数据完成后发布 tail
  B->>M: 等 tail 达标，再从同一槽读
  B->>A: 写 A 控制区的 head，允许回收
~~~

源码：[绑定两种方向的进度指针](../../src/collectives/device/prims_simple.h#L1000) · [waitPeer 选槽](../../src/collectives/device/prims_simple.h#L318) · [复制与发布](../../src/collectives/device/prims_simple.h#L620) · [保存 step](../../src/collectives/device/prims_simple.h#L1342)

#### 工作项、连接状态和片内共享指针

| 结构和成员 | 什么时候填入 | 给设备的哪一步使用 |
| --- | --- | --- |
| `ncclWork` 的 `header/elems[]/p2pElems[]/regElems[]/pad[]` | Host 按工作类型填 union 对应视图，kernel 从工作队列或首个内联工作项读 | 每次工作会变。`elems[]` 供普通集合，`p2pElems[]` 供 Send/Recv，`regElems[]` 供使用注册用户缓冲的工作；`header.type` 标明怎么读，`pad[]` 固定大小 |
| `ncclConnInfo` 的 `buffs/head/tail/step` | 建链填设备可用地址，最后由设备原语保存续传进度 `step` | 一条连接跨多次工作复用。用户下次换数组，仍可从已有中转区和进度接着搬 |
| `ncclShmemGroup.recvConns[]/sendConns[]` | `loadRecvConn/loadSendConn()` 把设备侧 `ncclConnInfo*` 存进 block 共享区 | 供同 block 线程取当前方向的连接，原语结束时能把进度写回正确的 `conn->step` |
| `ncclShmemGroup.srcs[]/dsts[]` | 负责取用户地址和等待进度的线程为当前片填地址 | 搬运线程越过 `subBarrier()` 后用这些地址。这些是片级临时记录 |
| `ncclShmemGroup.totalSendSize[]` | scatter/gather 路径逐片累计真正发出的元素数 | 发布线程用计数判断本片是否需要相应的内存顺序操作。前面的普通 Broadcast 用 `genericOp()` 的另一套发布逻辑 |
| `ncclShmemData.comm/channel/work` | kernel 将当前 communicator、通道与工作项复制进 block 共享区 | `channel.devPeers` 找连接，`work` 找本次用户操作，`comm.buffSizes[]` 给出协议区容量 |
| `ncclShmemData.groups/ll128warp`、`redOpArgs[]`、`pad` | Simple 用 `groups`，LL128 可用同一 union 里的 `ll128warp`，归约参数放 `redOpArgs[]`，`pad` 使工作项布局满足对齐条件 | 这些字段在 block 内为当前原语服务。设备连接里的 `head/tail` 仍指向传输控制区 |
| Simple 原语对象的 `tid/nthreads/nworkers`、`group/index/fan/flags` | 构造时记录线程、可搬运的线程数、共享区分组、对端序号、实际收发对端数及线程角色位 | `flags` 决定当前线程等待还是发布。`group/index` 定位本线程对应的共享指针。真正参与数据操作的线程由 `nworkers` 限定 |

源码：[工作项 union](../../src/include/devcomm.h#L832) · [共享结构](../../src/collectives/device/common.h#L319) · [构造原语与分配角色](../../src/collectives/device/prims_simple.h#L1245) · [scatter/gather 的 totalSendSize](../../src/collectives/device/prims_simple.h#L847)。

<a name="typed-simple-vars"></a>
#### 对照设备侧这些变量的真实类型

<details>
<summary>逐变量看 Simple 原语的指针、线程角色和步号</summary>

**Simple 原语对象的线程、指针和步号成员**。下面这些声明属于模板类。示例使用 float，因此 T* 在这个实例中就是 float*。

| 源码声明（含类型） | 这句怎样读，值往哪里走 |
| --- | --- |
| `const int tid` | 当前线程在原语使用的线程组内编号，构造后固定，决定它承担等待、发布或搬运角色。 [源码](../../src/collectives/device/prims_simple.h#L72) |
| `int nthreads` | 本原语实际使用的线程数。 [源码](../../src/collectives/device/prims_simple.h#L77) |
| `int nworkers` | 参加搬运的线程数，由 nthreads 和发送发布线程的保留安排计算。 [源码](../../src/collectives/device/prims_simple.h#L82) |
| `const int stepSize` | 以 T 元素计的每槽步长。Simple 默认 524288 字节的槽，对 float 等于 131072 个元素。 [源码](../../src/collectives/device/prims_simple.h#L87) |
| `Fan fan` | 模板参数 Fan 的实例，保存或给出原语实际有几个收发 peer。 [源码](../../src/collectives/device/prims_simple.h#L92) |
| `int index` | 本线程负责的 peer 顺序编号，用它索引 srcs/dsts 与连接指针。 [源码](../../src/collectives/device/prims_simple.h#L97) |
| `int flags` | 线程角色及功能位集合，例如等待接收、发布接收、启用 offsFifo。代码按位判断执行哪段逻辑。 [源码](../../src/collectives/device/prims_simple.h#L102) |
| `int group` | 该原语使用 ncclShmem.groups 中哪组临时指针，并参与选择块内同步编号。 [源码](../../src/collectives/device/prims_simple.h#L107) |
| `uint64_t step` | 当前绝对传输步号。load 阶段从设备 conn->step 取值，wait/post 推进，结束时保存。 [源码](../../src/collectives/device/prims_simple.h#L112) |
| `int *connOffsFifoPtr` | 取自 conn->offsFifo。Shared 路径从这里读一个 int 字节偏移，再除以 sizeof(T) 转成元素偏移。 [源码](../../src/collectives/device/prims_simple.h#L117) |
| `T *userBuff` | 用户输入或输出的元素指针，供输入或输出角色计算本片用户地址。 [源码](../../src/collectives/device/prims_simple.h#L128) |
| `T *connEltsFifo` | 普通中转路径的协议区起点，由 char* 转为 T*。从这个地址加每槽元素数或共享偏移。 [源码](../../src/collectives/device/prims_simple.h#L133) |
| `int volatile *connSizesFifoPtr` | 从 conn->sizesFifo 取得的长度槽地址。发送等待线程写入 nelts*sizeof(T)，Proxy 读它。 [源码](../../src/collectives/device/prims_simple.h#L145) |
| `T *directBuff` | 直达分支选择的用户缓冲元素指针。waitPeer() 以它为基址再加元素偏移。 [源码](../../src/collectives/device/prims_simple.h#L150) |
| `uint64_t volatile *connStepPtr` | 指向当前线程实际负责的 head 或 tail。指针指向的进度值由另一端线程并行更新。 [源码](../../src/collectives/device/prims_simple.h#L156) |
| `uint64_t connStepCache` | 等待线程最近一次从 *connStepPtr 读回的数值；while 循环用它比较目标步号。 [源码](../../src/collectives/device/prims_simple.h#L161) |
| `intptr_t dstIx` | 接收目标用户数组内的位置，按元素计，直达目标分支会使用。 [源码](../../src/collectives/device/prims_simple.h#L318) |
| `intptr_t remoteIx` | 从对端直接取或写用户缓冲时使用的元素索引。 [源码](../../src/collectives/device/prims_simple.h#L318) |
| `int offset` | 该原语在本次工作内部已经推进过的元素数，参与地址加法。 [源码](../../src/collectives/device/prims_simple.h#L318) |
| `int nelts` | 本次准备处理多少个元素，乘 sizeof(T) 后写入网络发送长度槽。 [源码](../../src/collectives/device/prims_simple.h#L318) |
| `void **ptrs` | 当前角色选择的指针列表；发送等待选 dsts，接收等待选 srcs，并把这一片的地址写入列表。 [源码](../../src/collectives/device/prims_simple.h#L363) |
| `int sliceSize` | 当前小片的元素数，先从每步容量与步数算初值，再按本次 nelem 调整和截断。 [源码](../../src/collectives/device/prims_simple.h#L577) |

**`struct ncclShmemGroup`**。一个 GPU block 内一组线程用来交接指针的共享结构。 [collectives/device/common.h](../../src/collectives/device/common.h#L319)

~~~cpp
struct ncclShmemGroup {
  // loadRecvConn() 存本组所选的设备 ncclConnInfo 地址，随后可更新这些连接的 step。
  ncclConnInfo *recvConns[NCCL_MAX_DIRECT_ARITY];
  // loadSendConn() 存对应发送连接地址，位置由本方向的 peer 序号决定。
  ncclConnInfo *sendConns[NCCL_MAX_DIRECT_ARITY];
  // 本片数据的源指针列表，可能包含中转槽、远端直接映射地址或本地输入。
  void* srcs[NCCL_MAX_DIRECT_ARITY+1];
  // 本片数据的目标指针列表，指向用户输出、远端输出或发送中转槽。
  void* dsts[NCCL_MAX_DIRECT_ARITY+1];
  // scatter/gather 逐片累计本轮发送元素数，发布时据实际有无数据执行必要的内存顺序操作。
  int totalSendSize[NCCL_MAX_SLICE_PER_CHUNK];
};
~~~

**`struct ncclShmemData`**。当前 GPU block 共用的工作记录。 [collectives/device/common.h](../../src/collectives/device/common.h#L352)

~~~cpp
struct ncclShmemData {
  union {
    // LL128 原语需要的按 warp 分组的临时数组，与下面的 groups 共享同一段存储。
    uint64_t ll128warp[NCCL_LL128_MAX_NTHREADS/WARP_SIZE][NCCL_LL128_SHMEM_ELEMS_PER_THREAD*WARP_SIZE];
    // Simple 原语按 group 取得各线程组的指针列表和连接记录。
    struct ncclShmemGroup groups[NCCL_MAX_GROUPS];
  };
  // 各输入使用的归约参数；本地参数在第 0 项，需要的远端参数按 peer 再向后放。
  uint64_t redOpArgs[NCCL_MAX_DIRECT_ARITY+1];
  // 当前 block 从设备通信组拷来的描述，查 buffSizes、rank 或退出标志时使用。
  struct ncclDevComm comm;
  // 当前 block 使用的 channel 描述，内部 devPeers 指向设备连接表。
  struct ncclChannel channel;
  // 尺寸补位，使后面的 work 满足 16 字节对齐检查。
  uint64_t pad;
  // 当前要执行的工作描述，从工作队列或内联工作复制到块内共享区。
  struct ncclWork work;
};
~~~

**`struct ncclDevComm`**。设备 kernel 使用的最小通信组描述。 [include/devcomm.h](../../src/include/devcomm.h#L972)

~~~cpp
struct ncclDevComm {
  // 本 rank 的编号。算法按它定位自己的角色和数据位置。
  int rank;
  // 通信组 rank 总数。CollNet 用这个值作为网络连接的附加 peer 下标。
  int nRanks;
  // 每个协议预留的整区字节数。Simple 用这里的容量除以 NCCL_STEPS 和元素宽度来算槽距离。
  int buffSizes[NCCL_NUM_PROTOCOLS];
  // GPU 与 Host 共享的退出标志地址，设备等待循环可检查它以停止等待。
  volatile uint32_t *abortFlag;
  // 设备通道数组。启动的 block 根据 blockIdx.x 选通道描述。
  struct ncclChannel* channels;
};
~~~

**`struct ncclWork`**。一份 GPU 工作槽。同一 union 的类型由 header.type 指示。 [include/devcomm.h](../../src/include/devcomm.h#L832)

~~~cpp
struct ncclWork {
  union {
    // 用 512 字节占位规定工作槽大小，便于按固定间距索引。
    char pad[NCCL_WORK_SIZE];
    // 各工作视图共同的头部，用它选函数和工作项类型。
    struct ncclWorkElemHeader header;
    // 普通集合操作视图，里面是 ncclWorkElem。
    struct ncclWorkElem elems[NCCL_MAX_WORK_ELEMENTS];
    // ncclSend/ncclRecv 工作视图，里面各项携带 peer、buff 等参数。
    struct ncclWorkElemP2p p2pElems[NCCL_MAX_WORK_ELEMENTS_P2P];
    // 使用导入用户缓冲的集合工作视图，带对端直接访问地址。
    struct ncclWorkElemReg regElems[NCCL_MAX_WORK_ELEMENTS_REG];
  };
};
~~~

**`struct ncclWorkElemReg`**。普通集合工作加上已映射到当前进程的对端缓冲指针。 [include/devcomm.h](../../src/include/devcomm.h#L781)

~~~cpp
struct ncclWorkElemReg {
  // 先是普通集合的工作字段，CUDA kernel 可照常读 count、rank 等信息。
  struct ncclWorkElem elem;
  // 下行端输入缓冲的可用映射地址，用于需要从这些输入直接读的归约路径。
  void* dnInputs[NCCL_MAX_DIRECT_ARITY+1];
  // 下行端输出缓冲地址，直达写可以直接写到对方输出。
  void* dnOutputs[NCCL_MAX_DIRECT_ARITY+1];
  // 上行端输出映射地址，直接拉取上游数据的路径可使用。
  void* upOutputs[NCCL_MAX_DIRECT_ARITY+1];
};
~~~

**`struct ncclRing`**。设备 Broadcast 用这个结构选择上一跳、下一跳和当前 rank 的角色。 [include/devcomm.h](../../src/include/devcomm.h#L441)

~~~cpp
struct ncclRing {
  // 环中上一跳的 rank，原语借它找 recv 的 peer。
  int prev;
  // 环中下一跳的 rank，原语借它找 send 的 peer。
  int next;
  // Host 侧环顺序数组，以本 rank 为起点，后面是沿环会遇到的 rank。
  int* userRanks;
  // 同一顺序的 GPU 数组地址。Broadcast 用 [0] 识别本 rank、[1] 识别下一跳。
  int* devUserRanks;
  // 本 rank 在环上的逻辑位置，例如用于需要按环顺序分块的算法。
  int index;
};
~~~

**`struct ncclTree`**。普通 Tree 算法按这份关系寻找父节点和子节点。 [include/devcomm.h](../../src/include/devcomm.h#L486)

~~~cpp
struct ncclTree {
  // 树路径深度的记录，可供拓扑与调度估算阶段使用。
  int depth;
  // 父节点 rank，设备集合原语使用它选上行边。
  int up;
  // 子节点 rank 数组，设备原语由此确定需收发的下行边。
  int down[NCCL_MAX_TREE_ARITY];
};
~~~

**`struct ncclWorkElemP2p`**。ncclSend/ncclRecv 的设备工作项。这里的 P2p 指操作类型，实际 transport 可为 P2P、SHM 或 NET。 [include/devcomm.h](../../src/include/devcomm.h#L737)

~~~cpp
struct ncclWorkElemP2p {
  // 工作种类和设备函数入口，kernel 看到类型后解释下方各成员。
  struct ncclWorkElemHeader header;
  // 这次 Send/Recv 的对端 rank，GPU 用于定位 peer 的 connector。
  int32_t peer;
  // 用户缓冲地址。发送时作为输入，接收时作为输出。
  void* buff;
  // 该 Send/Recv 工作项的数量。由入队代码按本项的数据分段填写，设备 SendRecv 将工作缓冲视为字节序列。
  size_t count;
  // 给 SendRecv 设备逻辑的分片大小，按字节使用。
  int chunkSize;
  // 同一工作里的线程组数。设备代码据此找本组的工作描述。
  uint8_t ngroups;
  // 当前组在 block 中的起始 warp 下标。
  uint8_t warpStart;
  // 当前组分到的 warp 数，据此确定其中有多少线程参与。
  uint8_t nWarps;
  // 标明当前项是 Send、Recv 或空项，设备代码据此挑分支。
  enum ncclWorkElemSubType subType;
};
~~~

</details>

<a name="slice-example"></a>
<a name="simple-piece-vars"></a>
### 2.5 代入 A→B，把 256 个 float 走完

选两 rank **Ring Broadcast + Simple + P2P Write**，A 是 root，假定使用通道 0、连接 0、当前 `step=2`。应用传入的指针已指到原数组元素 1024，`count=256`，所以 GPU 的用户偏移 `offset=0`，本次访问原数组 `[1024,1280)`。A 就地 Broadcast 调 `prims.send()`，B 是最后一跳，调 `prims.recv()`。每片推进一步。

1. **算出 B 的落点。** B 分配块从 4,096 B 控制区后铺 LL、LL128，Simple 的起点为 `4,096+524,288+4,915,200=5,443,584 B`。槽 2 再加 `2×524,288=1,048,576 B`，所以写入范围为分配块内 `[6,492,160,6,493,184)`，共 1,024 B。
2. **用进度交接。** 设前两步已完成，A 见 `head=2`，满足 `head+8>=3`。A 写 B 的槽 2，再写 `tail=3`。B 看见 3，读取 1,024 B 复制到输出后写 `head=3`。之后 A 到第 10 步复用槽 2，条件为 `3+8>=11`。
3. **换成 Read 时。** Simple 起点换成 A 分配块内的 4,096 B，从 A 块内偏移 `4,096+1,048,576=1,052,672 B` 开始取这片。B 的 LL、LL128 区布局仍按其实际保留的区间计算。

![同一片 1,024 B 经过 A 的用户输入、B 的中转槽和 B 的用户输出](transport-buffer-diagrams/01-simple-slice.svg)

源码：[Broadcast 输入](../../src/collectives/broadcast.cc#L43) · [设备端选实际的 send/recv](../../src/collectives/device/broadcast.h#L166)

**从这一次工作到这一片，逐项对照局部变量。**

| 变量和所在函数 | 来源、单位、本例值 | 后续读法 |
| --- | --- | --- |
| `ncclKernel()` 的 `bid` | `blockIdx.x`，设备通道下标，本例 0 | 选设备 `channels[bid]` 并写进 `ncclShmem.channel` |
| `runRing()` 的 `bid`、`nChannels` | `args->bid=0`，是本项工作的逻辑分片号。`args->nChannels=1`，是本项工作的通道数 | 计算本次工作由哪个通道处理哪一段用户数据 |
| `ncclRing.prev/next/userRanks/devUserRanks/index` | Ring 建立时计算相邻 rank、以当前 rank 为起点的环顺序及逻辑位置。`userRanks` 是 Host 数组，初始化再复制到 `devUserRanks` | `prev/next` 给原语找对端连接。`runRing()` 用 `devUserRanks[0/1]` 取得当前 rank 和下一个 rank。`index` 供需要按环位置切分数据的算法使用 |
| `size`、`chunkSize`、`loopSize` | `size=args->count=256` 个元素。默认 Simple 的 `chunkSize=524,288÷4×1=131,072` 个元素。本例 `loopSize=nChannels*chunkSize=131,072` 个元素 | 起点 `gridOffset` 每轮加 `loopSize`。本例只需要第一轮 |
| `gridOffset`、`realChunkSize` | 首轮 `gridOffset=0`。Simple 先按剩余长度与通道数取分片，再按线程布局对齐 `realChunkSize` | `offset=gridOffset+bid*realChunkSize`；本例 `bid=0`，所以 `offset=0` |
| `runRing()` 的 `offset`、`nelem` | `offset=0` 个元素，相对 API 传入指针。`nelem=min(realChunkSize,size-offset)=256` 个元素 | `prims.send(offset,nelem)` 或 `prims.recv(offset,nelem)` |
| `genericOp()` 的 `srcIx/dstIx/remoteIx` 和局部 `offset` | `srcIx/dstIx` 对应原语传入的用户数组偏移；`remoteIx` 供部分直达路径寻址；局部 `offset` 是本次原语内部已走过的元素数，一开始为 0 | 普通路径用 `userBuff + srcIx/dstIx + offset` 找用户片。固定中转槽另由 `step` 寻址 |
| `stepSize`、`SlicePerChunk`、`StepPerSlice`、`sliceSize` | 本例分别为 131,072 元素、1 片、1 步。`sliceSize` 先用 `stepSize*StepPerSlice` 与 `nelem` 算初值，随后截到剩余元素，得到 256 | 调 `waitPeer(...,sliceSize)` 时，形参 `nelts` 就是这次真正要搬的元素数。对 NET 发送，`nelts*sizeof(T)` 才变成 1,024 B |

源码：[kernel 的通道编号](../../src/collectives/device/common.h#L543) · [建立 Ring 顺序](../../src/init.cc#L805) · [runRing 的变量](../../src/collectives/device/broadcast.h#L96) · [genericOp 的分片变量](../../src/collectives/device/prims_simple.h#L542)。

<details>
<summary>看 Broadcast 算例的每一个变量是什么类型</summary>

**Ring Broadcast 把用户数组分成当前片时的局部变量**。下面的位置、长度以元素计。等拿到实际 nelem，才用 sizeof(T) 换算字节。

| 源码声明（含类型） | 这句怎样读，值往哪里走 |
| --- | --- |
| `const int tid` | CUDA 线程编号，由 threadIdx.x 初始化，交给原语构造。 [源码](../../src/collectives/device/broadcast.h#L86) |
| `const int nthreads` | 工作项 header 给的是 warp 数，这里乘 WARP_SIZE 得到线程个数。 [源码](../../src/collectives/device/broadcast.h#L91) |
| `const int bid` | 本通道在这项工作的逻辑分片编号。例子是 0，决定通道取哪个编号的切片。 [源码](../../src/collectives/device/broadcast.h#L96) |
| `const int nChannels` | 本项工作使用的通道数，算本轮总覆盖的元素数时使用。 [源码](../../src/collectives/device/broadcast.h#L101) |
| `const ssize_t chunkSize` | 协议容量经 sizeof(T) 转成元素，再结合每块步数得到。类型是有符号的 ssize_t。 [源码](../../src/collectives/device/broadcast.h#L112) |
| `const ssize_t minChunkSizeLL128` | LL128 分片的粒度下限，由线程数乘一个粒度可容纳的元素数得到。 [源码](../../src/collectives/device/broadcast.h#L117) |
| `const ssize_t loopSize` | 一次循环各通道覆盖的总元素数，即 nChannels*chunkSize。 [源码](../../src/collectives/device/broadcast.h#L122) |
| `const ssize_t size` | 从工作项 args->count 读入的本次总元素数。 [源码](../../src/collectives/device/broadcast.h#L127) |
| `ssize_t gridOffset` | 当前循环处理范围在用户数组中的起始元素，从 0 开始，每轮增加 loopSize。 [源码](../../src/collectives/device/broadcast.h#L166) |
| `ssize_t realChunkSize` | 当前循环实际给一个通道的分片跨度，由剩余数据量及协议对齐规则计算。 [源码](../../src/collectives/device/broadcast.h#L171) |
| `ssize_t offset` | 本通道这片在用户数组里的起点，等于 gridOffset 加 bid*realChunkSize。 [源码](../../src/collectives/device/broadcast.h#L186) |
| `int nelem` | 本片真正处理的元素个数，取分片跨度与剩余个数较小者，后续传给 send()/recv()。 [源码](../../src/collectives/device/broadcast.h#L191) |

</details>

<a name="p2p-exchange"></a>
**用户缓冲直达放到这里再对照。** `setDataPtrs()` 在允许直达的分支使用 `ptrExchange` 交接用户地址。直接写用户输出时由 B 发布输出地址，A 从对应字段读取。直接拉取 A 的输入做归约时，`redOpArgExchange` 还让 A 交给 B 对应的标量。

| 字段 | 建链时 A 和 B 各赋什么 | 直达运行时的值 |
| --- | --- | --- |
| `conn.ptrExchange` | A 取 `&resources->devMem->ptrExchange`，B 取 `&remDevMem->ptrExchange`，两者是发送块里同一个槽的两种视图 | 提供方把自己的用户指针编码后写进槽，读到地址的一方复用前把槽清为 `nullptr` |
| `conn.redOpArgExchange` | A 取 `resources->devMem->redOpArgExchange`，B 取 `remDevMem->redOpArgExchange`，都指向发送块里连续两个 64 位槽的起点 | 直接读输入做归约时，A 把标量拆成低、高 32 位分开写，每个槽再加一个就绪位。B 读两槽、还原标量、清零 |

上面的 P2P Read 数值例子仍走 **NCCL 中转区**。两种直达路径的交换图见下方展开区。[设备端交换逻辑](../../src/collectives/device/prims_simple.h#L1460)

<details>
<summary>看直达交换的指针类型与赋值</summary>

**Simple 直达交换时的临时指针**。这些指针用来找到交换槽。登记地址和运行时写入槽里的值是两层。

| 源码声明（含类型） | 这句怎样读，值往哪里走 |
| --- | --- |
| `void const *inputBuf` | 设备用户输入基址。从发送侧直接读输入的路径将它转换为 T* 后发布。 [源码](../../src/collectives/device/prims_simple.h#L1460) |
| `void *outputBuf` | 设备用户输出基址。接收侧提供直达写目标时将它用于设置 directBuff。 [源码](../../src/collectives/device/prims_simple.h#L1460) |
| `uint64_t redOpArg` | 本次要用或交换的归约参数位模式。交换时拆成低和高 32 位。 [源码](../../src/collectives/device/prims_simple.h#L1460) |
| `struct ncclWorkElemReg* e` | 带映射地址的设备工作项。若 regUsed 有效，从该对象选择已映射的对端地址。 [源码](../../src/collectives/device/prims_simple.h#L1460) |
| `bool recvProvider` | 直达写时本接收线程负责提供输出指针，写到 slot 所在的交换槽。 [源码](../../src/collectives/device/prims_simple.h#L1470) |
| `bool sendAcceptor` | 直达写时发送等待线程负责从 slot 取 B 的输出地址。 [源码](../../src/collectives/device/prims_simple.h#L1475) |
| `bool sendProvider` | 直达读时本发送线程负责提供被读取的地址，还可发布归约标量。 [源码](../../src/collectives/device/prims_simple.h#L1480) |
| `bool recvAcceptor` | 直达读时本接收线程负责取得对端可读的地址及需要的标量。 [源码](../../src/collectives/device/prims_simple.h#L1485) |
| `int regUsed` | 从带注册结果的工作项读出。非零时用映射后的地址数组获得当前进程能访问的实际地址。 [源码](../../src/collectives/device/prims_simple.h#L1490) |
| `void *volatile *slot` | 交换槽的地址。解一次引用得到一个会被另一端更新的 void* 值。 [源码](../../src/collectives/device/prims_simple.h#L1502) |
| `void *ptr` | 本线程从 *slot 读到的编码指针值，通过它或工作项内的映射计算 directBuff。 [源码](../../src/collectives/device/prims_simple.h#L1526) |
| `volatile uint64_t* argSlot0` | 直达读的第一槽地址，发送端写入带就绪位的标量低 32 位。 [源码](../../src/collectives/device/prims_simple.h#L1550) |
| `volatile uint64_t* argSlot1` | 第二槽地址，等于第一槽对应的基址加一个 uint64_t，存带就绪位的高 32 位。 [源码](../../src/collectives/device/prims_simple.h#L1555) |

</details>

<details>
<summary>展开 P2P 分配、映射、指针交换和字段</summary>

#### 用真实变量算槽 2 的地址

固定 `step=2`、`StepPerSlice=1`、`SlicePerChunk=1`，此片传 256 个 `float`，即 1,024 B。假设 B 已消费完前两步，A 的 `*head=2`，B 的 `*tail=2`。发送工作项的用户源地址假设为 `sendbuff + 1024` 个 `float`，接收工作项的目标地址假设为 `recvbuff + 1024` 个 `float`。这两个张量偏移由示例工作指定。

| 算到哪一步 | 表达式与结果 |
| --- | --- |
| 选协议区域 | P2P Write 的 Simple 基址为 B 分配块的起点加 `4,096 + 524,288 + 4,915,200 = 5,443,584 B` |
| 选循环槽 | `step % NCCL_STEPS = 2 % 8 = 2` |
| 算槽相对 Simple 的偏移 | `2 × (4,194,304 / 8) = 1,048,576 B` |
| 算数据区间 | `5,443,584 + 1,048,576 = 6,492,160 B`。本片只写 B 分配块的 `[6,492,160, 6,493,184)` |
| A 判定可写 | 发送端 `waitPeer()` 检查 `head + NCCL_STEPS >= step + StepPerSlice`。`2 + 8 >= 3`，A 可写 |
| B 判定可读 | 接收端 `waitPeer()` 检查 `tail >= step + StepPerSlice`。`tail=2` 时等，A 写完并发布 `tail=3` 后才读 |
| 归还槽位 | B 消费后写 `head=3`。当 A 到 `step=10` 时再次选槽 2，`3 + 8 >= 11`，所以前一轮的槽可复用 |

**按代码看 GPU 的接法。** 接收构造函数把 `recv[0].conn.buffs[SIMPLE]` 转成 `T* connEltsFifo`。`waitPeer()` 选出 `connEltsFifo + 2 * 131072`（单位是 `float` 元素），给 `ncclShmem.groups[group].srcs[]` 填源地址。`subBarrier()` 之后，`ReduceOrCopyMulti()` 才从该地址搬这一片。若改用 P2P Read 的协议缓冲，Simple 基址改为 A 分配块的 `4,096 B` 处，所以槽 2 从 A 分配块的 `1,052,672 B` 处开始。`head`、`tail` 的归属和发布者按前面的连接字段表理解。`conn.step` 在原语结束时保留给下次工作。

源码：[等待与地址选择](../../src/collectives/device/prims_simple.h#L347) · [写数据后的同步与发布](../../src/collectives/device/prims_simple.h#L620) · [接收端取连接项](../../src/collectives/device/prims_simple.h#L1000) · [保存设备进度](../../src/collectives/device/prims_simple.h#L1343)

#### P2P Write 与 P2P Read 的指针差别

下面以无中间 rank 且经过协议缓冲为例。`resources->devMem+1` 使用结构体指针运算，跨过 4 KiB 的控制区再转成字节指针。连续协议段按 LL、LL128、Simple 顺序摆放，Read 的接收块没有 Simple 段。

| 字段 | A 端 `send->conn` | B 端 `recv->conn` |
| --- | --- | --- |
| `buffs[LL/LL128]` | 对端 `remDevMem+1` 起按协议累加 | 本端 `resources->devMem+1` 起按协议累加 |
| `buffs[Simple]`，Write | B 的接收块中，在 LL 和 LL128 后面 | B 的同一个接收块 |
| `buffs[Simple]`，Read | A 的 `resources->devMem+1` | 对端发送块 `remDevMem+1` |
| `tail` | `&remDevMem->tail` | `&resources->devMem->tail` |
| `head / ptrExchange / redOpArgExchange` | 来自本端发送控制区 | 来自对端发送控制区的映射 |

~~~mermaid
flowchart LR
  A["GPU A · 发送原语"] -->|"P2P Write · 写入 B 显存"| W["B 的接收块 · LL / LL128 / Simple"]
  W -->|"同一缓冲 · 本地读"| B["GPU B · 接收原语"]
  A -->|"P2P Read · 本地写 Simple"| R["A 的发送块 · Simple"]
  R -->|"同一缓冲 · GPU B 发起 peer load"| B
~~~

源码：[Send Connect](../../src/transport/p2p.cc#L733) · [Recv Connect](../../src/transport/p2p.cc#L813)

#### P2P 初始化、映射和资源生命周期

##### 展开源码顺序 · setup、CUDA IPC、devMem、remDevMem 和释放

1. `p2pCanConnect()` 先检查 `hostHash`、`shmDev`，再查拓扑和 CUDA peer access。`p2pGetInfo()` 返回 `useRead` 与 `intermediateRank`。拓扑对 `PATH_NVL` 且两端 compute capability 均为 80 的路径默认选择 Read，`NCCL_P2P_READ_ENABLE` 可覆盖。`graph && connIndex == 1` 时，setup 两端将 `info->read` 设为 0。
2. `p2pSendSetup()` 把一份 `p2pSendResources` 挂在 `send->transportResources`。基础 `sendSize = sizeof(ncclSendMem)`，仅 Read 模式追加 `buffSizes[NCCL_PROTO_SIMPLE]`。`p2pRecvSetup()` 同样创建 `p2pRecvResources`，从 `sizeof(ncclRecvMem)` 起累加协议容量，Read 时排除 Simple。两端都用 `ALIGN_SIZE(size, CUDA_IPC_MIN)` 向上对齐到 **2 MiB**。
3. `info->rank` 为当前 connector 所在 rank，存在 `intermediateRank` 时改为中间 GPU 所在 rank。`ncclProxyConnect(..., TRANSPORT_P2P, 方向, info->rank, ...)` 把 Setup 请求和字节数交给相应 Proxy。`p2pProxySetup()` 调 `ncclCudaCalloc()`，内部分配 `cudaMalloc` 并清零；`p2pBuff.directPtr` 返回分配地址、`p2pBuff.devIpc` 保存 `cudaIpcGetMemHandle()` 的结果，Proxy 的 `connection->transportResources` 保存所有者地址以供释放。
4. `p2pMap()` 把 setup 得到的本端资源映射到 `resources->devMem`。`connect()` 再拿对端 `p2pConnectInfo`，将对端资源映射为本进程的 `remDevMem`。同进程时异卡先 `cudaDeviceEnablePeerAccess()`，随后使用 `directPtr`。跨进程时用 `cudaIpcOpenMemHandle(..., cudaIpcMemLazyEnablePeerAccess)`，得到当前进程有效的 device 指针及待关闭的 IPC 映射。间接 P2P 走同一个映射逻辑，分配位置由 `info->rank` 决定，可以在第三张卡上。P2P 回调表没有 `proxyProgress`，建链时由 Proxy 申请显存，数据阶段由 GPU 原语推进。

**这里的 P2P 是一种 transport。** 例如 Ring AllReduce 同机的一条边也可以使用它。用户调用 `ncclSend()/ncclRecv()` 时，这条边能否使用 P2P transport 仍由建链判断，也可能走 SHM 或 NET。

源码：[能力检查](../../src/transport/p2p.cc#L227) · [拓扑默认 Read 条件](../../src/graph/paths.cc#L1030) · [选择 Read 与地址映射](../../src/transport/p2p.cc#L370) · [Send Setup](../../src/transport/p2p.cc#L513) · [Recv Setup](../../src/transport/p2p.cc#L637) · [分配与 IPC 导出](../../src/transport/p2p.cc#L961) · [CUDA 分配助手](../../src/include/alloc.h#L212)

~~~mermaid
sequenceDiagram
  participant A as A Host
  participant PA as A Proxy
  participant PB as B Proxy
  participant B as B Host
  A->>PA: Setup 发送块字节数
  PA->>PA: cudaMalloc、清零、导出 IPC 句柄
  PA-->>A: p2pBuff.directPtr 和 devIpc
  B->>PB: Setup 接收块字节数
  PB->>PB: cudaMalloc、清零、导出 IPC 句柄
  PB-->>B: p2pBuff.directPtr 和 devIpc
  A->>A: p2pMap 填本端 send resources.devMem
  B->>B: p2pMap 填本端 recv resources.devMem
  A->>B: bootstrap 发送 A 的 p2pConnectInfo
  B->>A: bootstrap 发送 B 的 p2pConnectInfo
  A->>A: p2pSendConnect · 映射 B 的接收块
  B->>B: p2pRecvConnect · 映射 A 的发送块
~~~

| P2P 变量 | 这个值从哪里来 | 后面拿去做什么 |
| --- | --- | --- |
| `p2pConnectInfo.rank` | 本端 rank。有 `intermediateRank` 时保存实际分配所在的 rank | 选择分配 Proxy，映射时查资源拥有方的 `peerInfo` |
| `p2pConnectInfo.read` | `p2pGetInfo()` 给出的 Read 选择结果，再按 graph/连接槽规则处理 | 决定哪一侧为 Simple 留空间，也决定 connect 阶段给 `buffs[SIMPLE]` 赋哪个地址 |
| `p2pBuff.directPtr`、`p2pBuff.devIpc` | `p2pProxySetup()` 分别保存 `cudaMalloc` 返回的显存指针和从该指针取得的 IPC 句柄 | 同进程按可访问指针直接使用，跨进程由 CUDA 打开 IPC 句柄得到本进程可用的 GPU 指针 |
| `resources->devMem` | 本方向 Host 资源对象里，`p2pMap(..., &resources->devMem, ...)` 的输出。A 的类型是 `ncclSendMem*`，B 的类型是 `ncclRecvMem*` | A 取 `&resources->devMem->head` 等发送控制字段，B 取 `&resources->devMem->tail` 和接收块后的协议区 |
| `remDevMem` | `connect()` 内的局部指针，由**收到的对端** `p2pBuff` 映射而来。A 看见 B 的 `ncclRecvMem*`，B 看见 A 的 `ncclSendMem*` | 生成 GPU 使用的对端协议地址或同步字段地址。函数结束后，生成的地址保存在 `conn` 中 |
| `sendMemIpc / recvMemIpc` | `p2pMap()` 跨进程打开句柄时额外记下映射基址，同进程记录为空 | Host 释放 connector 时关闭相应的 IPC 映射 |

例如把 A 的发送块基址写成 `sendBaseOnA`，把 B 的同一块映射写成 `sendBaseSeenByB`。`p2pSendConnect()` 在 A 端赋 `conn.head = &resources->devMem->head`，`p2pRecvConnect()` 在 B 端赋 `conn.head = &remDevMem->head`。这两个视图来自同一发送块，跨进程时虚拟地址可以不同。B 写 `*conn.head`，A 能从自己的视图读到同一存储位置的值。

释放时 connector 的 `p2pSendFree/p2pRecvFree` 关闭其打开的 IPC 映射，`p2pProxyFree` 在分配侧释放原始显存。

源码：[Send Connect](../../src/transport/p2p.cc#L733) · [Recv Connect](../../src/transport/p2p.cc#L813) · [释放回调](../../src/transport/p2p.cc#L879) · [用户缓冲注册](../../src/enqueue.cc#L1774) · [Simple 的地址选择](../../src/collectives/device/prims_simple.h#L354)


#### 进阶 · 用户缓冲直达和标量交换

##### 展开 ptrExchange、redOpArgExchange 与 directBuff 的读写握手

在 [P2P 的中转例子](#p2p-simple-code)里，`buffs[SIMPLE]` 指向 NCCL 协议区。Simple 原语有些调用还可以选择 **直接读写用户缓冲**。建链时分配协议区的公式仍由 `info->read` 决定。运行时能否绕过这片协议区，再由原语模板 `Direct`、调用方是否请求 direct、`conn.direct`、`regUsed`、`connIndex` 等决定。`loadRecvConn()/loadSendConn()` 先设置 `DirectRead/DirectWrite` 角色标志，`setDataPtrs()` 处理交换，`waitPeer()` 再选择实际地址。带 `offsFifo` 的路径优先用共享池槽位。

| 字段 | 建链时赋给连接的值 | kernel 运行时，该位置里面放什么 |
| --- | --- | --- |
| `ncclSendMem.ptrExchange` 与 `ncclConnInfo.ptrExchange` | 前者是发送控制块里的一个 `void*` 槽，后者保存它的地址（`void**`）。A 指向自己的发送控制块，B 指向同一块的对端映射 | 空为 `nullptr`。提供地址的一方把用户缓冲指针与槽自身地址做 XOR 后写进去，消费方读取，再清为 `nullptr` |
| `ncclSendMem.redOpArgExchange[2]` 与 `ncclConnInfo.redOpArgExchange` | 前者是发送控制块内连着的两个 `uint64_t` 槽，后者指向 `[0]` | Direct Read 的发送方先发布 `redOpArg` 的低 32 位和高 32 位，每槽都附一个就绪位。需要远端标量的接收线程读两槽、重组数值，随后清零 |
| `directBuff` | Simple 原语对象里运行时设置的 `T*` | Direct Write 时选对端输出的视图，Direct Read 时选要读的输入或输出的视图，随后在 `waitPeer()` 加上元素偏移 |
| `redOpArg` 与 `ncclShmem.redOpArgs[]` | `ncclWorkElem.redOpArg` 来自操作参数。若原参数是指针，内核先取值。`setDataPtrs()` 将本地参数放在 `[0]`，接收 Direct Read 归约线程把还原的远端参数放进 `[1+index]` | `ReduceOrCopyMulti()` 按归约类型拿它处理输入。例如 PreMulSum 需要对各输入乘对应系数再求和 |

**控制区里槽的位置也可以直接数。** 以常用 64 位 ABI 为例，`ncclSendMem.head` 位于发送块起点，后面的填充使 `ptrExchange` 位于偏移 128 B，接下来的两个 `uint64_t` 参数槽位于偏移 136 B 和 144 B。`ncclCudaCalloc()` 把分配区清零，所以刚分配好时，交换位置是空的。若同进程的发送块基址为 `0x10000000`，两边 `conn.ptrExchange` 指向 `0x10000080`。在 Direct Write 握手中，如果 B 的 `outputBuf` 是 `0x40000000`，B 在该位置填 `0x50000080`（两个地址 XOR），A 读到它后 XOR 回 `0x40000000`。这些是假设地址，用来区分「指向槽的地址」与「当前发布在槽里的值」。

**Direct Write，看谁把目标地址告诉谁。** A 是数据发送者，B 是用户输出地址的提供者。B 在 `setDataPtrs()` 的 `recvProvider` 分支挂出 `outputBuf`。A 在 `sendAcceptor` 分支得到可用目标并清空指针槽。若本次发送原语请求直达写，A 用 `directBuff + remoteIx + offset` 做目的地址。若调用的接收原语已有同一个本地输出地址，可省去从中转槽复制到输出的步骤。

~~~mermaid
sequenceDiagram
  participant A as GPU A 发数据
  participant X as A 发送控制块的 ptrExchange
  participant B as GPU B 提供用户输出
  B->>X: 等待空槽，发布编码后的 outputBuf
  A->>X: 等非空，读取并清槽
  A->>A: 选择可访问的 B 输出地址作为 directBuff
  A->>B: 将本片写到用户输出的目标区间
  B->>B: 直达接收与本地输出同址时省去复制
~~~

**Direct Read，看谁提供源地址和标量。** A 是源地址提供者，`MaxRecv == 0` 时提供 `inputBuf`，否则提供 `outputBuf`。A 先等指针槽和两个参数槽都空，再写两个参数槽和指针槽。B 从对端映射取得源，归约组（`MaxSend != 0`）还会等两个标量槽都非零并重组。Gather 一侧只用数据地址，仍清空槽以便下次握手。设备在 Direct Read 调用中可让 A 做空发送并由 B 发起 load。

~~~mermaid
sequenceDiagram
  participant A as GPU A 提供源
  participant X as A 发送控制块的交换槽
  participant B as GPU B 拉取和处理
  A->>X: 等指针槽和两参数槽都空
  A->>X: 写带就绪位的 redOpArg 低半和高半
  A->>X: 发布编码后的 inputBuf 或 outputBuf
  B->>X: 看到非空指针并读取
  opt 接收归约组
    B->>X: 等参数两槽就绪并重组标量
    B->>B: 保存到 ncclShmem.redOpArgs 对应输入项
  end
  B->>X: 两参数槽写 0，指针槽写 nullptr
  B->>A: 用 directBuff 读取源 GPU 数据
~~~

例如演示一个 `redOpArg = 0x0000000040000000` 的 64 位参数，低 32 位可以表示 `float 2.0` 的位模式。A 写 `redOpArgExchange[0] = 0x0000000140000000`，`redOpArgExchange[1] = 0x0000000100000000`。第二槽虽然携带的 32 位数值是 0，仍然有 `1 << 32` 这一就绪位。B 检查两槽非零后，把各槽低 32 位取出，再拼回原来的 64 位参数。这里交换的是**处理张量用的标量**。读到的 256 个 `float` 数据仍来自源缓冲。

**同进程指针与已注册用户指针。** 同进程可用 `ptr ^ slotAddress` 解码。A 取得 B 的输出地址、B 取得 A 的源地址时，若 `regUsed` 生效，接收侧应使用工作项中已经映射到当前进程的地址。Direct Write 的 A 取 `dnOutputs[index]`，Direct Read 的 B 按归约或 Gather 取 `dnInputs[index]` 或 `upOutputs[index]`。这时交换槽仍用于配合握手。Host 的 `ncclRegBuffAndExchange()` 先交换用户缓冲 IPC handle 与相对分配基址的偏移，打开对端映射后加回偏移，再把有效地址放到 `ncclWorkElemReg`。本版入队处对这条用户缓冲注册路径有 CUDA Graph、CollNet、机内 P2P 条件和多进程等检查。

源码：[发送控制块布局](../../src/include/comm.h#L92) · [Direct 模式选择](../../src/collectives/device/prims_simple.h#L1017) · [运行时地址与参数交换](../../src/collectives/device/prims_simple.h#L1460) · [工作项标量取值](../../src/collectives/device/common.h#L418) · [用户缓冲 IPC](../../src/enqueue.cc#L1774) · [注册路径条件](../../src/enqueue.cc#L1960) · [工作项的远端地址赋值](../../src/enqueue.cc#L2718)


#### P2P 字段查阅 · 资格、资源归属和映射地址

##### 展开 ncclPeerInfo、p2pConnectInfo、ncclP2pBuff 和方向资源

| 字段 | 源码赋值与判断 | 用途 |
| --- | --- | --- |
| `ncclPeerInfo.rank/cudaDev/busId` | `fillInfo()` 填 communicator rank、当前 CUDA 设备序号与 GPU 的总线 ID | rank 定位 peer；设备序号用于本进程中的 peer access；`busId` 用于定位拓扑和把对端 GPU 转换成本地可见设备编号 |
| `ncclPeerInfo.hostHash/pidHash/shmDev` | 初始化写入节点哈希、进程哈希和 `stat("/dev/shm").st_dev` | P2P/SHM 用 `hostHash/shmDev` 过滤主机及共享目录设备，`p2pMap()` 用 `pidHash` 选择直接使用指针或打开 IPC 句柄 |
| `ncclPeerInfo.gdrSupport/cudaCompCap/comm` | `fillInfo()` 记录 GPU GDR 能力、计算能力及本地 communicator 指针 | GDR 能力供拓扑判断；计算能力用于架构判断；共享进程的初始化路径可使用已有的本地 communicator。这一记录中的 `netDev` 不是 NET setup 最终选中的 `setupReq.netDev` |
| `p2pGetInfo()` 的 `useRead/intermediateRank` | 拓扑提供默认读写方向和可选中间 rank。运行参数可覆盖 Read 选择。源码还会在 `graph && connIndex==1` 时令 `info->read=0` | 决定 Simple 放到哪一边，及由哪个 rank 的 Proxy 申请物理显存 |
| `p2pConnectInfo.rank/read/p2pBuff` | Source 或 destination 的 setup 分别准备本侧记录。`rank` 是实际分配资源的 rank，`read` 是协议缓冲布局所用的读写选择，`p2pBuff` 是分配结果 | bootstrap 交换后，对端 `connect()` 按记录恢复映射并按 `read` 接线 |
| `ncclP2pBuff.directPtr` | `p2pProxySetup()` 令 `ncclCudaCalloc` 将分配结果写在此处 | 同进程 `p2pMap()` 直接使用这个 GPU 地址；Proxy 也用原始基址管理分配生命周期 |
| `ncclP2pBuff.devIpc` | `cudaIpcGetMemHandle()` 从显存分配导出句柄 | 跨进程接收这个句柄，再通过 `cudaIpcOpenMemHandle()` 得到当前进程的 GPU 可用地址 |
| `p2pSendResources.devMem` | A 的 `setup()` 调 `p2pMap()` 得到发送块的本地视图，类型 `ncclSendMem*` | `p2pSendConnect()` 用它绑定 `head/ptrExchange/redOpArgExchange`。P2P Read 时 Simple 紧接它后面 |
| `p2pRecvResources.devMem` | B 的 `setup()` 得到接收块的本地视图，类型 `ncclRecvMem*` | `p2pRecvConnect()` 用它绑定本地 `tail`，从 `devMem+1` 起按各协议累加字节偏移 |
| `sendMemIpc / recvMemIpc` | 两种方向资源都分别记住打开的发送块与接收块的 IPC 映射地址，同进程直接映射的这些输出为空 | Host free 只关闭本连接打开过的 IPC 映射，分配侧真正的 `cudaFree` 在 `p2pProxyFree()` |
| `remDevMem` 与 `buff` | connect 的局部变量。`remDevMem` 指对端控制块的本地映射，`buff` 是按协议遍历时的当前 `char*` 段首 | 管理起点与游标。`buff += comm->buffSizes[p]` 每次加字节，结果保存到 `conn.buffs[p]` |

例子里的 `p2pBuff.directPtr`、`devMem`、`remDevMem` 可以关联到同一块物理显存。前者是分配方返回的基址，后两者在不同 Host connector 中表示各进程成功映射后的视图。访问时用哪个地址，要从**当前这端**的 `conn` 往上追。

源码：[peer 信息填写](../../src/init.cc#L732) · [P2P 连接与资源结构](../../src/transport/p2p.cc#L21) · [地址映射](../../src/transport/p2p.cc#L430) · [A 侧填 conn](../../src/transport/p2p.cc#L733) · [B 侧填 conn](../../src/transport/p2p.cc#L813)

</details>

<a name="shm"></a>
## 3. SHM：两张 GPU 访问同一段主机共享内存

<a name="shm-member-reference"></a>
### 3.1 先认识 SHM 的结构体和变量

与 P2P 一样，A 把数据写到 B 的中转位置，B 从该位置读。这里的位置由两个进程分别映射到可供 GPU 访问的地址。

| 对象或成员 | 保存什么 | 解决的问题 |
| --- | --- | --- |
| `shmConnectInfo.shmName/shmSize` | 共享文件名的后缀、共享段的字节数 | 对端知道要打开哪个文件、映射多长 |
| `shmSendResources.hostMem/devHostMem` | A 自己创建的发送共享段，分别为 CPU 和 GPU 视图 | A 从设备视图得到 `head` 的地址，CPU 视图供释放映射 |
| `shmSendResources.remHostMem/devRemHostMem` | A 打开的 **B 的接收段**，分别为 CPU 和 GPU 视图 | A GPU 用后者访问三个协议区及 B 的 `tail` |
| `shmRecvResources.hostMem/devHostMem` | B 自己创建的接收共享段 | B GPU 读本段的数据与 `tail` |
| `shmRecvResources.remHostMem/devRemHostMem` | B 打开的 **A 的发送段** | B GPU 用后者更新 A 的 `head` |
| `resources->shmSize/remShmSize`、`offset` | 本段长度、远端段长度、当前协议从数据区起点算的字节偏移 | 前两个用于映射或释放相应段。`offset` 逐协议累加，给 `buffs[p]` 赋正确地址 |

~~~mermaid
flowchart TD
  SH["A 创建 · 发送共享段"] --> AH["A 的 devHostMem · 读 head"]
  SH --> BH["B 的 devRemHostMem · 写 head"]
  SR["B 创建 · 接收共享段"] --> AS["A 的 devRemHostMem · 写槽和 tail"]
  SR --> BS["B 的 devHostMem · 等 tail 并读槽"]
~~~

源码：[SHM 的结构体定义](../../src/transport/shm.cc#L14)

<a name="typed-shm-fields"></a>
#### 对照 SHM 结构体的真实声明

**`struct shmConnectInfo`**。发送给对端的路径后缀与长度。两边各自创建本方向的段。 [transport/shm.cc](../../src/transport/shm.cc#L14)

~~~cpp
struct shmConnectInfo {
  // 7 个 char 的文件名后缀数组。connect 用它拼出 /dev/shm/nccl-... 并打开同一个文件。
  char shmName[7];
  // 本段申请的字节数。对端拿它作为 remShmSize，按同样长度创建自己的映射。
  int shmSize;
};
~~~

**`struct shmSendResources`**。本方向的 CPU 映射和 GPU 映射保存在同一份资源对象里。 [transport/shm.cc](../../src/transport/shm.cc#L30)

~~~cpp
struct shmSendResources {
  // connect 从对端的 shmConnectInfo 取出的字节数，打开和释放对端映射都用它。
  int remShmSize;
  // B 的接收段在本进程中的 CPU 地址，用于管理远端段的主机映射。
  struct ncclRecvMem* remHostMem;
  // 同一个远端段的 GPU 可用映射，本地 GPU 从这里访问 tail、写对端协议区。
  struct ncclRecvMem* devRemHostMem;
  // setup 算出的本地共享段字节数，创建和释放自有映射都用它。
  int shmSize;
  // A 的发送段的 CPU 地址，用于注册和销毁映射。
  struct ncclSendMem* hostMem;
  // A 的发送段的 GPU 可用地址，本地 GPU 从这里访问 head。
  struct ncclSendMem* devHostMem;
};
~~~

**`struct shmRecvResources`**。本方向的 CPU 映射和 GPU 映射保存在同一份资源对象里。 [transport/shm.cc](../../src/transport/shm.cc#L61)

~~~cpp
struct shmRecvResources {
  // connect 从对端的 shmConnectInfo 取出的字节数，打开和释放对端映射都用它。
  int remShmSize;
  // A 的发送段在本进程中的 CPU 地址，用于管理远端段的主机映射。
  struct ncclSendMem* remHostMem;
  // 同一个远端段的 GPU 可用映射，本地 GPU 从这里更新 A 的 head。
  struct ncclSendMem* devRemHostMem;
  // setup 算出的本地共享段字节数，创建和释放自有映射都用它。
  int shmSize;
  // B 的接收段的 CPU 地址，用于注册和销毁映射。
  struct ncclRecvMem* hostMem;
  // B 的接收段的 GPU 可用地址，本地 GPU 从这里访问 tail 和三个协议区。
  struct ncclRecvMem* devHostMem;
};
~~~

<details>
<summary>逐变量看 SHM 申请和两种映射地址</summary>

**SHM 申请、打开和划分数据区用到的变量**。注意 shmSize 从共享段起点计，offset 从协议数据区起点计。

| 源码声明（含类型） | 这句怎样读，值往哪里走 |
| --- | --- |
| `char shmPath[PATH_MAX]` | 发送 Setup 把路径数组交给 ncclShmOpen() 生成文件名，保存后缀到 info->shmName。 [源码](../../src/transport/shm.cc#L207) |
| `int shmSize` | 接收 Setup 里先取 sizeof(ncclRecvMem)，再加各协议容量；保存到 info 和 resources 并传给申请函数。 [源码](../../src/transport/shm.cc#L285) |
| `struct shmConnectInfo* info` | 发送 Connect 读取对端记录。用 shmName 拼路径，用 shmSize 决定打开的映射长度。 [源码](../../src/transport/shm.cc#L339) |
| `struct shmSendResources* resources` | Host 发送 connector 先前分配的资源记录，里面已有 A 的共享段地址。 [源码](../../src/transport/shm.cc#L344) |
| `int offset` | 发送 Connect 划分 B 接收段的协议区时用的字节偏移。初始 0，放好一个协议后加 buffSizes[p]。 [源码](../../src/transport/shm.cc#L363) |
| `int p` | 按协议顺序索引 conn.buffs[p] 与 comm->buffSizes[p]。 [源码](../../src/transport/shm.cc#L368) |
| `struct shmRecvResources* resources` | 接收 Connect 取出自己创建 B 段时保存的记录，再补上打开的 A 段地址。 [源码](../../src/transport/shm.cc#L416) |
| `int offset` | 接收 Connect 自己的字节游标，按同样规则逐协议计算，所以 B 与 A 指向同一批共享页位置。 [源码](../../src/transport/shm.cc#L439) |

**ncclShmOpen() 的参数为什么有 void****。Host 需要通过参数返回两个映射地址。传进去的是存放地址的变量所在位置。

| 源码声明（含类型） | 这句怎样读，值往哪里走 |
| --- | --- |
| `char* shmPath` | 可读写的路径缓冲地址。创建时可生成路径，打开时读取指定名称。 [源码](../../src/misc/shmutils.cc#L180) |
| `const int shmSize` | 要创建或映射的字节长度，本函数按值接收。 [源码](../../src/misc/shmutils.cc#L180) |
| `void** shmPtr` | CPU 地址的输出位置，成功后执行 *shmPtr=ptr。 [源码](../../src/misc/shmutils.cc#L180) |
| `void** devShmPtr` | GPU 地址的输出位置，非空时让 cudaHostGetDevicePointer() 写入这个位置。 [源码](../../src/misc/shmutils.cc#L180) |
| `int create` | 1 走创建和设置长度；0 打开已存在的段再映射。 [源码](../../src/misc/shmutils.cc#L180) |
| `int fd` | 打开共享文件时取得的文件描述符，映射完成后由准备函数关闭。 [源码](../../src/misc/shmutils.cc#L185) |
| `void* ptr` | mmap 得到的主机指针，由 ncclShmSetup() 通过 &ptr 回填，后续要注册这段内存。 [源码](../../src/misc/shmutils.cc#L190) |
| `ncclResult_t res` | 保存 NCCL 操作状态。出错路径用它返回创建、映射或注册阶段的失败结果。 [源码](../../src/misc/shmutils.cc#L195) |

</details>

### 3.2 函数怎样申请和注册，大小怎么算

1. `shmSendSetup()` 令 `shmSize=sizeof(ncclSendMem)=4,096 B`。`shmRecvSetup()` 从 `sizeof(ncclRecvMem)` 起，加三个 `comm->buffSizes[p]`。所以 B 为 `4,096+524,288+4,915,200+4,194,304=9,637,888 B`。
2. 两侧各调一次 `ncclShmOpen(..., create=1)`。该函数创建共享文件、用 `ftruncate()` 设置大小、用 `mmap(..., MAP_SHARED)` 得到 CPU 能访问的地址，再调用 `cudaHostRegister(..., cudaHostRegisterMapped)` 和 `cudaHostGetDevicePointer()` 得到 GPU 地址。
3. 这条方向一共创建两个共享段，请求长度合计 `4,096+9,637,888=9,641,984 B`。对端打开同一文件时再建立自己的映射。此处把 `shmSize` 直接传给共享内存函数，P2P 中的 2 MiB 对齐步骤属于另一条路径。

~~~mermaid
flowchart TD
  AS["shmSendSetup · 4,096 B"] --> OPEN["ncclShmOpen create=1"]
  BS["shmRecvSetup · 4,096 B 加三个协议区"] --> OPEN
  OPEN --> MAP["ftruncate 后 mmap · 返回 CPU 地址"]
  MAP --> REG["cudaHostRegister · 注册已建立的主机映射"]
  REG --> GPU["cudaHostGetDevicePointer · 返回 GPU 地址"]
~~~

源码：[shmSendSetup](../../src/transport/shm.cc#L187) · [shmRecvSetup](../../src/transport/shm.cc#L259) · [共享文件映射和 CUDA 注册](../../src/misc/shmutils.cc#L108)

### 3.3 申请后的地址怎样传，赋给谁

Setup 把本段的 `shmName/shmSize` 交给对方。`shmSendConnect()/shmRecvConnect()` 用 `ncclShmOpen(..., create=0)` 打开对端已创建的段，输出到 `remHostMem/devRemHostMem`。A 令 `send->conn.buffs[p]=(char*)(devRemHostMem+1)+offset`，B 令 `recv->conn.buffs[p]=(char*)(devHostMem+1)+offset`。两侧 `offset` 从数据区起点按协议累加。A 的 `devRemHostMem` 和 B 的 `devHostMem` 在虚拟地址上可以不同，但对应同一段主机共享页。

| 连接字段 | A 的 `send->conn` | B 的 `recv->conn` | 两端最后访问 |
| --- | --- | --- | --- |
| `head` | `&resources->devHostMem->head` | `&resources->devRemHostMem->head` | A 创建的发送段 |
| `tail` | `&resources->devRemHostMem->tail` | `&resources->devHostMem->tail` | B 创建的接收段 |

普通建链复制完成后，两侧 GPU 分别从自己的 `devPeers` 表项取得 `conn`。填表时使用的是 `devHostMem/devRemHostMem` 给出的设备地址。源码：[发送侧填写字段](../../src/transport/shm.cc#L333) · [接收侧填写字段](../../src/transport/shm.cc#L410)

![SHM 中 A 与 B 的两个地址落在同一个主机共享段](transport-buffer-diagrams/05-shm-shared-page.svg)

### 3.4 device 侧怎样收

A 等 `head` 后，由 `buffs[SIMPLE] + 槽的固定字节偏移` 找到 B 的共享页，直接 GPU 写入，再发布 B 所见的 `tail`。B 的 Simple 原语等到 `tail` 达标，从自己的 `buffs[SIMPLE]` 加同一槽偏移后加载主机页，写 GPU 本地用户输出，再更新 A 所见的 `head`。

~~~mermaid
sequenceDiagram
  participant A as GPU A
  participant H as B 的主机共享页
  participant B as GPU B
  A->>H: 通过 devRemHostMem 写槽，再更新 tail
  B->>H: 通过 devHostMem 等 tail 后读同一槽
  B->>A: 向 A 的发送共享段写 head
~~~

### 3.5 代入 1,024 B 例子

仍按 `step=2`、Simple 槽距 `524,288 B`、本片 `1,024 B`。B 共享段的 Simple 从 `5,443,584 B` 开始，实际写入的槽内数据相对**B 共享段起点**为 `[6,492,160,6,493,184)`。A 用自己的映射地址加这个偏移写，B 用自己的映射地址加同一个偏移读。随后 B 把 `head` 更新到 3。与 P2P Write 对照，容量布局中的协议起点相同，图里这片的数据落点换成了 **B 的主机共享页**。


~~~mermaid
flowchart TD
  A["B 共享段起点"] --> B["跳过控制区、LL、LL128 · 5443584 B"]
  B --> C["再跳过两个 Simple 槽 · 1048576 B"]
  C --> D["A 的映射写 1024 B · 偏移 6492160 B"]
  C --> E["B 的映射读 1024 B · 相同偏移"]
  D -->|"A 发布 tail=3"| E
  E --> F["B 发布 head=3"]
~~~

<details>
<summary>展开 SHM 建链、两套地址和字段</summary>

#### 从同一份共享页追两个进程里的指针

| 变量 | A 发送侧保存什么 | B 接收侧保存什么 |
| --- | --- | --- |
| `shmSize / remShmSize` | 本端创建 4,096 B，打开对端段时记 9,637,888 B | 本端创建 9,637,888 B，打开对端段时记 4,096 B |
| `hostMem / devHostMem` | `ncclShmOpen(create=1)` 给出 A 的发送共享段的 CPU 视图和 A GPU 视图 | 同一调用给出 B 的接收共享段的 CPU 视图和 B GPU 视图 |
| `remHostMem / devRemHostMem` | `ncclShmOpen(create=0)` 给出 B 的接收共享段在 A 进程里的 CPU/GPU 视图 | 同一调用给出 A 的发送共享段在 B 进程里的 CPU/GPU 视图 |
| `shmConnectInfo.shmName / shmSize` | 发送给 B 的建链记录含 A 共享文件的名字后缀和长度 | 发送给 A 的建链记录含 B 共享文件的名字后缀和长度 |
| `conn.buffs[SIMPLE]` | `(char*)(devRemHostMem+1) + 524288 + 4915200` | `(char*)(devHostMem+1) + 524288 + 4915200` |

~~~mermaid
sequenceDiagram
  participant A as A 进程
  participant S as B 创建的接收共享段
  participant B as B 进程
  B->>S: 创建并扩展到 9,637,888 B
  B->>S: mmap、CUDA 注册、取得 devHostMem
  B-->>A: bootstrap 传 shmName 和 shmSize
  A->>S: 按名称打开同一段并映射
  A->>S: CUDA 注册并取得 devRemHostMem，随后 unlink 文件名
  A->>S: GPU A 对 devRemHostMem 对应的 Simple 槽写数据
  B->>S: GPU B 待 tail 达标，从 devHostMem 对应的同一槽读取
~~~

沿用 `step=2`、`256 float` 的示例。B 的共享段里，`4,096 B` 的控制区之后依次是 LL、LL128、Simple，槽 2 相对该段的偏移仍是 `6,492,160 B`。因此 A 通过 `(char*)devRemHostMem + 该字节偏移` 所代表的地址写，B 通过 `(char*)devHostMem + 该字节偏移` 所代表的地址读。做实际 C/C++ 加法前要转成 `char*`。两个 GPU 地址可以不同，它们映射同一份共享页。A 的发送共享段按镜像过程打开，B 消费后由该段的 `head` 通知 A。

源码：[SHM 选择](../../src/transport/shm.cc#L131) · [创建两端资源](../../src/transport/shm.cc#L187) · [映射和注册](../../src/misc/shmutils.cc#L108) · [发送端赋值](../../src/transport/shm.cc#L333) · [接收端赋值](../../src/transport/shm.cc#L410) · [释放](../../src/misc/shmutils.cc#L258)

#### SHM 字段查阅 · 一个段，两个地址视图

| 源码成员及类型 | 赋值来源 | 用法和读者 |
| --- | --- | --- |
| `shmConnectInfo.shmName[7]` | Setup 在创建 `/dev/shm/nccl-XXXXXX` 后复制名称后缀 | 对端 `shmSendConnect()/shmRecvConnect()` 用名称重建路径来打开同一段 |
| `shmConnectInfo.shmSize`、`resources->shmSize`、`resources->remShmSize` | Setup 同时填协商记录与本端长度，connect 从对端记录保存远端长度。A 的 `shmSize=4,096`、`remShmSize=9,637,888`，B 刚好互换 | 传给 `mmap/cudaHostRegister` 及释放流程的 `ncclShmClose()` |
| `shmSendResources.hostMem/devHostMem` | A 创建的本端发送共享段，`ncclShmOpen()` 分别返回 CPU `ncclSendMem*` 视图和 GPU 视图 | GPU 端 `send->conn.head=&devHostMem->head`，CPU 视图同时用于关闭映射 |
| `shmSendResources.remHostMem/devRemHostMem` | A 打开 B 的接收段，保存 CPU `ncclRecvMem*` 视图及 GPU 视图 | A 的 GPU 通过 `devRemHostMem+1` 计算三个协议的基址。`tail` 取 `&devRemHostMem->tail` |
| `shmRecvResources.hostMem/devHostMem` | B 创建的接收段，类型为 `ncclRecvMem*` 的两套视图 | B 的 `buffs[p]` 来自 `devHostMem+1` 后逐段划分，`tail` 绑定本地控制结构 |
| `shmRecvResources.remHostMem/devRemHostMem` | B 打开 A 的发送段，类型为 `ncclSendMem*` 的两套视图 | B 的 `recv->conn.head=&devRemHostMem->head`，消费后使用它归还 A 的槽 |

`hostMem` 是 CPU 虚拟地址。`devHostMem` 是 `cudaHostGetDevicePointer()` 给出的可由 GPU 访问的对应地址。二者引用同一个 `mmap` 段。读源码时，先用变量中的 `rem` 判断段由谁创建，再用 `dev` 判断地址视图。

源码：[SHM 结构定义](../../src/transport/shm.cc#L14) · [两种地址如何返回](../../src/misc/shmutils.cc#L180) · [发送端打开对方段](../../src/transport/shm.cc#L333) · [接收端打开对方段](../../src/transport/shm.cc#L410)

</details>

<a name="net"></a>
## 4. NET：两台机器各有一个本地中转区

<a name="net-member-reference"></a>
### 4.1 先认识 NET 的结构体和变量

这里有两个阶段。先让 GPU 能在**本机**写或读一块内存，再让 **CPU Proxy**（NCCL 推进网络收发的线程）把本机的一片交给网络后端。A 与 B 的本地缓冲各自独立。下面的 `useGdr` 表示是否使用 GPUDirect RDMA。为真时，支持它的网络设备可以把对应协议区的显存地址直接作为收发地址；为假时，对应协议区使用映射的主机内存。

| 对象或成员 | 保存什么 | 下一步谁用 |
| --- | --- | --- |
| `setupReq.netDev/useGdr/shared/channelId/connIndex` | 网卡编号、协议数据能否使用显存、共享或独占、所选通道和连接 | Proxy 用它决定内存位置、是否使用共享池及哪条连接 |
| `sendResources.netSendComm`、`recvResources.netListenComm/netRecvComm` | 后端的发送、监听、接收连接对象 | listen 后，发送侧 connect、接收侧 accept。注册与数据请求在对应连接上进行 |
| `connectMap.mems[]` 与 `connectMap.offsets` | 一块实际分配的 `size/cpuPtr/gpuPtr`，以及各协议或控制区的块编号与字节偏移 | CPU/Proxy 解出本机后端所需地址，Host connector 解出 GPU 使用的地址。显存时 `cpuPtr` 字段可能携带提交后端用的 GPU 地址 |
| `resources->buffers[p]/buffSizes[p]/mhandles[p]` | 协议区或池的注册地址、注册覆盖长度、后端返回的注册句柄 | 后端收到该片的地址和实际长度，再用这个句柄定位已注册的内存 |
| `resources->sendMem/recvMem` | 本地两个控制区。`head/tail` 传写入或回收进度，`sizesFifo[]` 是每片实际字节数，`offsFifo[]` 是共享池的位置 | A 本地 GPU 与 A Proxy 通过它们交接，B 本地 GPU 与 B Proxy 通过另一组控制区交接 |
| `ncclProxyArgs`、`ncclProxySubArgs` | Proxy 任务与每条连接子任务。`base` 是本次任务的起始进度，`posted/received/transmitted/done` 分别追踪各阶段 | 从绝对 step 算环形槽，按请求完成和 GPU 消费推进 `step`。`requests[]` 保存后端的请求对象 |

源码：[NET 结构体](../../src/transport/net.cc#L122) · [setupReq](../../src/transport/net.cc#L449) · [Proxy 子任务](../../src/include/proxy.h#L139)

~~~mermaid
flowchart TD
  M["connectMap · 地址与布局"] --> CPU["本地 Proxy · buffers / mhandles"]
  M --> GPU["本地 GPU · conn.buffs"]
  S["本地控制区 · head / tail / 两个 FIFO"] <--> CPU
  S <--> GPU
  CPU --> N["网络后端 · isend / irecv"]
~~~

<a name="typed-net-fields"></a>
#### 对照 NET 结构体的真实声明

**`struct setupReq`**。NET Host Setup 填值后，将这一份记录作为 Proxy Setup 的请求。 [transport/net.cc](../../src/transport/net.cc#L449)

~~~cpp
struct setupReq {
  // 要建立连接的本端 NCCL rank。发送进度代码也用它当网络请求的 tag。
  int rank;
  // 本端机内 rank 编号。Proxy 用它找到本地 peer 的共享缓冲区状态。
  int localRank;
  // 远端 NCCL rank。接收进度把它作为期望的发送 tag。
  int remoteRank;
  // 该连接是否使用共享池，由 graph 与 NCCL_NET_SHARED_BUFFERS 参数决定。Proxy 将该值传进 map。
  int shared;
  // 拓扑选择的网络设备编号，后续 listen 和 connect 使用对应的网卡逻辑设备。
  int netDev;
  // 传输的数据区可否放显存。Proxy 用它选择 host/device bank 和注册的地址类型。
  int useGdr;
  // 本连接属于哪个通道。共享池按此编号切出该通道的槽区。
  int channelId;
  // 该方向的连接下标，标识同一个 peer 的不同用途连接。
  int connIndex;
};
~~~

**`struct connectMapMem`**。NET 已分配内存中的一块，可以是主机段、设备段或共享池。 [transport/net.cc](../../src/transport/net.cc#L122)

~~~cpp
struct connectMapMem{
  // GPU 可用的基址。Host connect 加上协议或控制区的偏移后填进 ncclConnInfo。
  char* gpuPtr;
  // 供 Host/Proxy 侧解析的基址。分配的是设备区时，它可能保存交给后端注册的显存地址。
  char* cpuPtr;
  // 该段的申请长度，以字节计。共享数据池注册时可直接使用整段 size。
  int size;
  union {
    // union 的主机共享文件路径视图。跨进程 Proxy 的另一端用此路径导入主机映射。
    char shmPath[PATH_MAX];
    // union 的显存 IPC 句柄视图。需要跨进程访问设备段时用它打开相应显存映射。
    cudaIpcMemHandle_t ipc;
  };
};
~~~

**`struct connectMap`**。Proxy Connect 用一张表描述分配好的内存布局，Host 接到表后解析出 GPU 地址。 [transport/net.cc](../../src/transport/net.cc#L156)

~~~cpp
struct connectMap {
  // 客户端与 Proxy 是否同进程。跨进程时，客户端需要按 map 里的共享路径或 CUDA IPC 信息导入内存。
  int sameProcess;
  // 标志数据区是否共享。NET 如果为 1，Host 把 offsFifo 接起来，GPU 每步从该数组取真实字节偏移。
  int shared;
  // Proxy 所在的 CUDA 设备编号，用来判断是否要启用访问其他 CUDA 设备的能力。
  int cudaDev;
  // 每个编号的内存块描述，保存该块地址与字节数；按 offsets 的高位选它。
  struct connectMapMem mems[NCCL_NET_MAP_MEMS];
  struct {
    // offsets 中的打包字段，指定发送控制头所在块与块内字节偏移。
    uint32_t sendMem;
    // offsets 中的打包字段，指定接收控制头所在块与块内字节偏移。
    uint32_t recvMem;
    // offsets 中每个协议一个打包字段，告诉 GET_POINTER 从哪一块的哪一个字节开始。
    uint32_t buffs[NCCL_NUM_PROTOCOLS];
  // 把 sendMem、recvMem、buffs 组织成一组值。ADD_POINTER 写入，GET_POINTER 解出地址。
  } offsets;
};
~~~

<details>
<summary>逐成员看 NET 发送资源、接收资源和共享池</summary>

**`struct sendResources`**。NET Proxy 持有的发送方向资源。 [transport/net.cc](../../src/transport/net.cc#L203)

~~~cpp
struct sendResources {
  // 直接内嵌的内存布局。Proxy Connect 创建分配后写入，Host Connect 从响应取得它。
  struct connectMap map;
  // 网络后端 connect 后返回的发送连接对象，供 regMr、isend 和 closeSend 使用。
  void* netSendComm;
  // Proxy 解出发送控制头的地址，从中访问 head，给本端 GPU 通知进度或收回消费完成的槽。
  struct ncclSendMem* sendMem;
  // Proxy 解出接收控制头的地址，通过它访问 tail、sizesFifo 或 offsFifo。
  struct ncclRecvMem* recvMem;
  // 从 setupReq.rank 复制的本端 rank。作为发送 tag，也用于判断客户端与 Proxy 是否同进程。
  int rank;
  // 从 setupReq.localRank 复制的机内编号。选共享池状态及本 channel 的 Proxy 队列。
  int localRank;
  // 保留 setupReq.remoteRank 中的对端编号；接收方向将它填在 irecv 的 tags 数组中。
  int remoteRank;
  // 实际连接选用的网卡逻辑设备索引，建立连接和后端属性查询使用。
  int netDev;
  // 从 setupReq 取得的 GPUDirect 开关，决定数据区使用显存还是主机映射内存。
  int useGdr;
  // 从后端网络设备属性取得。一条后端连接能在一次接收请求里一起提交多少个目标。
  int maxRecvs;
  // 可选的 GDRCopy 同步地址。发送方向可经它发布 head，接收方向可经它发布 tail。
  uint64_t* gdcSync;
  // GDRCopy 分配返回的描述句柄，释放同步或 flush 分配时用它。
  void* gdrDesc;
  // 是否使用共用数据区。从 Setup 请求复制，决定建立独占 buffer 或取得共享池。
  int shared;
  // 建立连接时的通道编号，索引本方向 Proxy 任务队列和共享池位置。
  int channelId;
  // 连接方向数组下标。NET 用它区分同一 peer 的不同连接，并决定是否适用复用路径。
  int connIndex;
  // 各协议注册地址组成的数组。Proxy 按协议选基址，再加本片偏移交给 isend 或 irecv。
  char* buffers[NCCL_NUM_PROTOCOLS];
  // 每个协议区的登记字节数。独占是单协议区，NET 共享的 Simple 项使用池大小。
  int buffSizes[NCCL_NUM_PROTOCOLS];
  // 注册返回的各协议内存句柄。请求中的片地址可以变，仍参照该句柄覆盖区域。
  void* mhandles[NCCL_NUM_PROTOCOLS];
  // Proxy 在本连接上保存的绝对传输进度，下一项 Proxy 任务选择起始 base 时使用。
  uint64_t step;
  // 结构体里保留的 LL 清理字段，本版这里的 NET 发送和接收推进代码未取它跟踪 Simple 槽。
  uint64_t llLastCleaning;
};
~~~

**`struct recvResources`**。NET Proxy 持有的接收方向资源。 [transport/net.cc](../../src/transport/net.cc#L291)

~~~cpp
struct recvResources {
  // 直接内嵌的内存布局。Proxy Connect 创建分配后写入，Host Connect 从响应取得它。
  struct connectMap map;
  // recvProxySetup() 调 listen 后得到，recvProxyConnect() 用它 accept。
  void* netListenComm;
  // 网络后端 accept 后返回的接收连接对象，供 regMr、irecv、iflush 和 closeRecv 使用。
  void* netRecvComm;
  // Proxy 解出发送控制头的地址，从中访问 head，给本端 GPU 通知进度或收回消费完成的槽。
  struct ncclSendMem* sendMem;
  // Proxy 解出接收控制头的地址，通过它访问 tail、sizesFifo 或 offsFifo。
  struct ncclRecvMem* recvMem;
  // 从 setupReq.rank 复制的本端 rank。作为发送 tag，也用于判断客户端与 Proxy 是否同进程。
  int rank;
  // 从 setupReq.localRank 复制的机内编号。选共享池状态及本 channel 的 Proxy 队列。
  int localRank;
  // 保留 setupReq.remoteRank 中的对端编号；接收方向将它填在 irecv 的 tags 数组中。
  int remoteRank;
  // 接收方向 Connect 请求携带的 Proxy rank，Proxy 从 reqBuff 读取后存入。它与 remoteRank 的对端发送 tag 含义不同。
  int proxyRank;
  // 实际连接选用的网卡逻辑设备索引，建立连接和后端属性查询使用。
  int netDev;
  // 从 setupReq 取得的 GPUDirect 开关，决定数据区使用显存还是主机映射内存。
  int useGdr;
  // 从后端网络设备属性取得。一条后端连接能在一次接收请求里一起提交多少个目标。
  int maxRecvs;
  // 可选的 GDRCopy 同步地址。发送方向可经它发布 head，接收方向可经它发布 tail。
  uint64_t* gdcSync;
  // 仅接收资源有这项。GPU Direct 接收完成时可走 GDRCopy 读取以完成可见性处理。
  uint64_t* gdcFlush;
  // GDRCopy 分配返回的描述句柄，释放同步或 flush 分配时用它。
  void* gdrDesc;
  // 是否使用共用数据区。从 Setup 请求复制，决定建立独占 buffer 或取得共享池。
  int shared;
  // 建立连接时的通道编号，索引本方向 Proxy 任务队列和共享池位置。
  int channelId;
  // 连接方向数组下标。NET 用它区分同一 peer 的不同连接，并决定是否适用复用路径。
  int connIndex;
  // 各协议注册地址组成的数组。Proxy 按协议选基址，再加本片偏移交给 isend 或 irecv。
  char* buffers[NCCL_NUM_PROTOCOLS];
  // 每个协议区的登记字节数。独占是单协议区，NET 共享的 Simple 项使用池大小。
  int buffSizes[NCCL_NUM_PROTOCOLS];
  // 注册返回的各协议内存句柄。请求中的片地址可以变，仍参照该句柄覆盖区域。
  void* mhandles[NCCL_NUM_PROTOCOLS];
  // Proxy 在本连接上保存的绝对传输进度，下一项 Proxy 任务选择起始 base 时使用。
  uint64_t step;
  // 结构体里保留的 LL 清理字段，本版这里的 NET 发送和接收推进代码未取它跟踪 Simple 槽。
  uint64_t llLastCleaning;
};
~~~

**`struct ncclProxySharedP2p`**。NET 共享池使用的状态。一个本地 peer 的 send、recv 分别有一份。 [include/proxy.h](../../src/include/proxy.h#L388)

~~~cpp
struct ncclProxySharedP2p {
  // 这份池仍被多少连接持有。共享区初始化增加，连接清理减少，到零时释放。
  int refcount;
  // 共享池字节数，由 nChannels、共享槽数与每槽容量计算。
  int size;
  // 需要设备池时保存其分配基址。
  char* cudaBuff;
  // 需要主机池时保存其分配基址。
  char* hostBuff;
  // 需要跨进程导入共享设备池时，从这项拿导出的 CUDA IPC 句柄。
  cudaIpcMemHandle_t ipc;
  // 各 channel 最新的 Proxy 任务位置。队列追加时按通道找到这一项。
  struct ncclProxyArgs* proxyAppend[MAXCHANNELS];
};
~~~

</details>

<details>
<summary>逐成员看 Proxy 请求与每条子任务的进度</summary>

**`struct ncclProxySubArgs`**。一项 Proxy 任务里一个通道连接的进度与网络请求。 [include/proxy.h](../../src/include/proxy.h#L139)

~~~cpp
struct ncclProxySubArgs {
  // 实际工作的 Proxy 连接对象。NET/CollNet 用 connection->transportResources 取得对应资源类型。
  struct ncclProxyConnection* connection;
  // 这个子操作的 channel 编号，NET 用它选择池内哪一段。
  int channelId;
  // 这个子操作一共要推进的传输步数，运行时以它判断 done 是否到头。
  int nsteps;
  // 登记的字节数，类型 ssize_t 是有符号的。接收投递会结合本槽容量确定本步可以接收的长度。
  ssize_t nbytes;
  // 这个子操作的对端 rank，追加和调度信息用它描述对应的通信边。
  int peer;
  // NET 接收合并时，相邻多少个 sub 共用同一个后端接收对象。
  int groupSize;
  // 该任务开始时的绝对传输步号，base 加本次进度再取模得到真实 FIFO 位置。
  uint64_t base;
  // 当前已发布可写槽或已向网络投递多少步，取决于发送/接收方向。
  uint64_t posted;
  // 进度中的数据已就绪步数，例如收方向网络请求已完成，发送 CollNet 方向 GPU 数据已被观察到。
  uint64_t received;
  // 接收侧已完成必要可见性处理的步数。此后才可向 GPU 发布结果。
  uint64_t flushed;
  // 进入后续传递阶段的步数。发送侧表示已提交网络，接收侧表示结果已发布给 GPU。
  uint64_t transmitted;
  // 外部使用完成、可以复用的步数。接收侧看 GPU 的 head 才知道能否推进它。
  uint64_t done;
  // 结构中保留的结束位置字段；本章的 NET 和 CollNet 运行代码以 nsteps 判断本子操作做完没有。
  uint64_t end;
  // 按循环槽存网络后端的异步请求句柄，之后交给 test 查询。
  void* requests[NCCL_STEPS];
  // 按槽保存的分析事件句柄数组，给启用的记录路径使用；正常收发通过 requests 与进度字段推进。
  void* profilingEvents[NCCL_STEPS];
};
~~~

**`struct ncclProxyArgs`**。Proxy 的一项工作，可以聚合同一操作的多个子任务。 [include/proxy.h](../../src/include/proxy.h#L220)

~~~cpp
struct ncclProxyArgs {
  // 本工作的子任务数组。进度函数逐个更新每条连接的计数和请求。
  struct ncclProxySubArgs subs[NCCL_PROXY_MAX_SUBS];
  // 对应 transport 的推进函数指针，签名为 ncclResult_t (*)(struct ncclComm*, struct ncclProxyArgs*)。Proxy 调它推进这份工作。
  proxyProgressFunc_t progress;
  // subs 数组有效项数。NET 用它限制共享池中同时在途的步数，CollNet 用它计算组数。
  int nsubs;
  // 进度函数统计已经完成的子操作数量，用来决定整项工作何时完成。
  int done;
  // 集合操作编号，用于确定来自不同连接的请求是否属于同一轮任务。
  uint64_t opCount;
  // 一个实际传输片占几步。推进 posted 等量时通常以它递增。
  int sliceSteps;
  // 一个 chunk 占几步。确定操作起点时可能用它做对齐。
  int chunkSteps;
  // 本工作的实际分块字节数，CollNet 用它决定组内各子操作的结果间距。
  int chunkSize;
  // 元素类型。CollNet 将一个组的字节长度除以类型大小，得到插件使用的元素数。
  ncclDataType_t dtype;
  // 这项归约的操作类型，CollNet 提交 iallreduce 时传它。
  ncclRedOp_t redOp;
  // 通信形态，用来描述这项 Proxy 工作归属的集合操作路径。
  ncclPattern_t pattern;
  // 这项工作使用的协议编号，NET 用它索引 buffers、buffSizes 和 mhandles。
  uint8_t protocol;
  // Proxy 工作当前状态，如准备或进行中，决定本轮 progress 执行哪个分支。
  int state;
  // 按 step 记录本轮共享缓存起点。CollNet 由此算出整组的提交地址。
  char* sharedBuff[NCCL_STEPS];
  // 按 step 记录共享片的字节数，CollNet 用它算整组长度和每片跨度。
  int sharedSize[NCCL_STEPS];
  // 本轮是否没有推进。推进任一阶段后清零，供 Proxy 线程调度使用。
  int idle;
  // Proxy 活动工作链表的下一项。
  struct ncclProxyArgs* next;
  // 和当前连接队列相连的下一项工作。
  struct ncclProxyArgs* nextPeer;
  // 指向追加位置的指针地址，追加和摘除时可更新对应方向的队列尾。
  struct ncclProxyArgs** proxyAppendPtr;
};
~~~

**`struct ncclProxyConnection`**。Proxy 侧每条连接的对象。与 Host 的 ncclConnector 各有一份 transportResources。 [include/proxy.h](../../src/include/proxy.h#L590)

~~~cpp
struct ncclProxyConnection {
  // send 保存方向，transport 保存传输编号，shared 表示复用共享资源。这三个字段都是 int。
  int send, transport, shared;
  // 该连接客户端在本机的 rank 编号，Proxy 用它定位对应的本机状态。
  int localRank;
  // Proxy 通信使用的 socket 对象地址。
  struct ncclSocket* sock;
  // 当前方向的函数表，用来选 Proxy Setup、Connect、Progress 和 Free。
  struct ncclTransportComm* tcomm;
  // 这条连接默认的 Proxy 工作追加记录。
  struct ncclProxyArgs *proxyAppend;
  // 指向实际追加位置；可指向本连接的 proxyAppend，也可指向共享的通道队列项。
  struct ncclProxyArgs **proxyAppendPtr;
  // Proxy 私有资源地址。P2P Proxy 用它保留分配原址，NET/CollNet 则转回自己的资源结构。
  void* transportResources;
};
~~~

</details>

<details>
<summary>逐变量看 NET 投递发送、接收与归还进度</summary>

**NET 配置共享池和投递接收时用到的变量**。观察字节地址、槽编号、后端请求参数分别在哪一步出现。

| 源码声明（含类型） | 这句怎样读，值往哪里走 |
| --- | --- |
| `int channel` | 要算的是哪个 channel 的池位置，通道间各有 NCCL_SHARED_STEPS 个位置。 [源码](../../src/transport/net.cc#L1184) |
| `int slot` | 当前 channel 里的位置编号。它参与池地址计算，与 buffSlot 的控制表下标用途不同。 [源码](../../src/transport/net.cc#L1184) |
| `int* offset` | 输出参数。sharedBuffersGet() 把池基址到目标位置的字节偏移写到 *offset。 [源码](../../src/transport/net.cc#L1184) |
| `int slotSize` | 共享池中一个位置预留多少字节。由 Simple 容量除以步数和 SENDRECV_SLICEFACTOR 得到。 [源码](../../src/transport/net.cc#L1191) |
| `int globalSlot` | 全池的一维槽号，等于 channel*NCCL_SHARED_STEPS 加该 channel 内部索引。 [源码](../../src/transport/net.cc#L1196) |
| `int bank` | 选择共享显存段或共享主机段的内存块编号，用来索引 map.mems。 [源码](../../src/transport/net.cc#L1689) |
| `struct ncclProxyArgs* args` | 本次要推进的接收 Proxy 工作，下面的 subs、nsubs 和 protocol 都从它读。 [源码](../../src/transport/net.cc#L2976) |
| `int maxDepth` | 接收 Proxy 限定同时在途的步数，共享区域还要分给 nsubs 个子任务。 [源码](../../src/transport/net.cc#L3075) |
| `struct ncclProxySubArgs* subGroup` | 指向同一个后端 recvComm 可一起提交的第一项 sub，对应数组后面还有 groupSize 项。 [源码](../../src/transport/net.cc#L3085) |
| `int subCount` | 本次 irecv 参数数组已经填了几个接收目标。每准备一条地址就加一。 [源码](../../src/transport/net.cc#L3090) |
| `void* ptrs[NCCL_PROXY_MAX_SUBS]` | 本次批量接收的各本机落点地址，传给 ncclNetIrecv()。 [源码](../../src/transport/net.cc#L3095) |
| `int sizes[NCCL_PROXY_MAX_SUBS]` | 各目标本次允许接收的字节长度，结合槽容量和子任务长度填写。 [源码](../../src/transport/net.cc#L3100) |
| `int tags[NCCL_PROXY_MAX_SUBS]` | 本次每个接收目标匹配的发送 tag，由该连接的 remoteRank 提供。 [源码](../../src/transport/net.cc#L3105) |
| `void* mhandles[NCCL_PROXY_MAX_SUBS]` | 与每个 ptrs 条目对应的内存注册句柄，从接收资源的协议项取得。 [源码](../../src/transport/net.cc#L3110) |
| `int stepSize` | 独占模式下每个槽的字节容量，即该协议区长度除以 NCCL_STEPS。 [源码](../../src/transport/net.cc#L3133) |
| `char* localBuff` | 当前协议区在接收 Proxy 视图中的基址，计算目标地址时作为加法起点。 [源码](../../src/transport/net.cc#L3138) |
| `int buffSlot` | 控制区 FIFO 槽下标，由 base 加 posted 后取模得到。 [源码](../../src/transport/net.cc#L3143) |
| `int sharedBuffSlot` | 当前子任务在共享池中的循环位置，还要结合 nsubs 和 channel 算出真实偏移。 [源码](../../src/transport/net.cc#L3149) |
| `int offset` | 由 sharedBuffersGet() 回填的池内字节偏移，Proxy 同时拿来算 ptrs 并写到 offsFifo[buffSlot]。 [源码](../../src/transport/net.cc#L3155) |
| `volatile uint64_t* recvTail` | 接收 Proxy 发布给 GPU 的进度地址。可选 GDRCopy 启用时指同步映射，否则取 recvMem->tail 的地址。 [源码](../../src/transport/net.cc#L3437) |
| `uint64_t done` | 从 sendHead 指向的 GPU 消费计数读出的实际值。Proxy 用它判断接收缓冲能回收多少步。 [源码](../../src/transport/net.cc#L3484) |

**NET 发送 Proxy 怎样得到一片数据的地址**。发送 GPU 写好槽，然后 Proxy 将这一片交给网络。

| 源码声明（含类型） | 这句怎样读，值往哪里走 |
| --- | --- |
| `void* mhandle` | 当前协议的登记句柄，最后与具体 buff 和 size 一起传给 ncclNetIsend()。 [源码](../../src/transport/net.cc#L2471) |
| `volatile int* sizesFifo` | 指向本机发送 GPU 写入有效长度的数组，空槽用 -1 表示。 [源码](../../src/transport/net.cc#L2553) |
| `int size` | 本片实际发送字节数，从 sizesFifo[buffSlot] 读取。 [源码](../../src/transport/net.cc#L2565) |
| `char* buff` | 给后端的发送源地址：共享池加 offsFifo 的字节距离，独占区加 buffSlot*stepSize 的固定距离。 [源码](../../src/transport/net.cc#L2571) |
| `volatile uint64_t* sendHead` | 用于向 GPU 发布可写/可复用进度的地址，取 GDRCopy 同步视图或 sendMem->head。 [源码](../../src/transport/net.cc#L2694) |

</details>

### 4.2 函数怎样申请和注册，大小怎么算

`sendSetup()/recvSetup()` 确定网卡、Proxy 和 `shared/useGdr`，接收 Proxy 先监听。两端收到对端信息后，`sendProxyConnect()/recvProxyConnect()` 调网络后端连接，连接可用后才构造 `connectMap` 并分配内存。普通按 graph 建链的连接走独占，`graph==NULL` 时可根据配置走共享池。

| 路径 | 从代码大小公式代入 | 本地申请量示例 |
| --- | --- | --- |
| 独占 & 无 GDR | 先铺三个协议共 `9,633,792 B`，再留 `2×4,096=8,192 B` 的两个控制区 | A、B **各 9,641,984 B 的主机映射内存**，各三个协议区都注册 |
| 独占 & 启用 GDR | 发送方 `p!=NCCL_PROTO_LL && useGdr` 时该协议留显存。接收方把三个协议都放显存。控制区留主机侧 | A 的请求为主机 `532,480 B`、设备 `9,109,504 B`。B 为主机 `8,192 B`、设备 `9,633,792 B`。此为同进程 Proxy，另有可选 GDRCopy 控制分配 |
| 共享，`p2pnChannels=8` | 每槽 `4,194,304/(NCCL_STEPS×SENDRECV_SLICEFACTOR)=4,194,304/(8×4)=131,072 B`。每个 channel 有 `NCCL_SHARED_STEPS=16` 个池位置 | `8×16×131,072=16,777,216 B`，即 **16 MiB**，按本地 rank、方向、实际使用的内存类型共享。每条 connector 的控制区另有 `8,192 B` |

主机内存通常由 `ncclCudaHostCalloc()` 申请，独占设备区由 `ncclCudaCalloc()` 申请。跨进程发送 Proxy 的共享映射另有打开共享段、传 CUDA IPC 句柄等分支。分配好后，Proxy 对每个有缓冲的协议调用 `ncclNetRegMr(..., buffers[p], buffSizes[p], 最终内存类型, &mhandles[p])`。内置 IB 后端注册内存区域，内置 Socket 只检查地址类型为 Host，外置插件实现自己的回调。

~~~mermaid
flowchart TD
  S["setup 选网卡 / Proxy，接收端 listen"] --> C["Proxy connect 或 accept"]
  C --> D{"独占或共享"}
  D -->|"独占"| A["按协议选择主机或显存 · 加本地两个控制区"]
  D -->|"共享"| F["取已有池或首次分配 · 本连接另分配控制区"]
  A --> R["注册各实际协议区 · 保存 mhandles"]
  F --> R
~~~

源码：[NET setup](../../src/transport/net.cc#L534) · [发送分配与注册](../../src/transport/net.cc#L1607) · [接收分配与注册](../../src/transport/net.cc#L1898) · [共享池公式](../../src/transport/net.cc#L1102) · [IB 注册](../../src/transport/net_ib.cc#L2616) · [Socket 注册接口](../../src/transport/net_socket.cc#L1710)

### 4.3 申请后的地址怎样传，赋给谁

Proxy 在完成连接后将 `connectMap` 返回给 Host 的 `sendConnect()/recvConnect()`。两个函数用 `NCCL_NET_MAP_GET_POINTER(map, gpu, buffs[p])` 填各自的 `conn.buffs[p]`；使用同样的 GPU 视图绑定本地 `head/tail/sizesFifo`。共享时再把 `offsFifo` 指向对应数组。`devPeers` 收到复制后的 `conn`。**在 GPU 和网卡后端各自需要的地址之间搭桥的是 map**，真正给网络传输请求用的注册句柄仍在 Proxy 资源里的 `mhandles[]`。

| 字段赋值 | A 的本地 send | B 的本地 recv |
| --- | --- | --- |
| `conn.buffs[SIMPLE]` | A 的发送协议区 GPU 基址 | B 的接收协议区 GPU 基址 |
| `conn.head/tail` | Proxy 向 GPU 给可写或回收进度，GPU 向本地 Proxy 发布已写数据 | Proxy 向 GPU 发布到达进度，GPU 读完后向本地 Proxy 归还槽 |
| `conn.sizesFifo`、`conn.offsFifo` | 发送 GPU 写本片长度。共享时读 Proxy 分配给本片的字节偏移 | 共享时 Proxy 给本地 GPU 写接收数据的字节偏移 |

~~~mermaid
flowchart TD
  A["Proxy 返回 connectMap"] --> B["Host 取 gpuPtr 与协议偏移"]
  A --> C["Proxy 保留后端地址与 mhandles"]
  B --> D["Host connector 的 conn"]
  D -->|"复制连接记录"| E["GPU devPeers"]
  E --> F["原语访问本机缓冲区"]
  C --> G["后端请求访问本机缓冲区"]
~~~

源码：[发送方向填连接指针](../../src/transport/net.cc#L818) · [接收方向填连接指针](../../src/transport/net.cc#L930)

### 4.4 device 侧怎样收

B 的 CPU Proxy 先向网络后端投递 `ncclNetIrecv(..., ptrs, sizes, tags, mhandles, ...)`，其中 `ptrs[]` 是 B 的本机落点。A 的 GPU 写好本地槽并更新 `tail`，A 的 Proxy 知道 `sizesFifo[buffSlot]` 中这片的字节数后调用 `ncclNetIsend()`。B 的 Proxy 用 `ncclNetTest()` 检查请求是否完成，必要时再用 `ncclNetIflush()` 或 GDRCopy 路径让网络数据对 GPU 可见，再发布 B 的 `tail`。**B 的 GPU 等的是本机的 `tail`**，随后 Simple 读本机的 `buffs[SIMPLE]` 所指位置，完成后写本机的 `head` 让接收 Proxy 知道能回收了。

![NET 的两台机器各有本机槽，网络在两个槽之间搬数据](transport-buffer-diagrams/06-net-two-buffers.svg)

源码：[A 等本地 GPU 并发送](../../src/transport/net.cc#L2553) · [B 填接收请求](../../src/transport/net.cc#L3143) · [B 发布完成和读回收进度](../../src/transport/net.cc#L3425)

<a name="net-offset-example"></a>
### 4.5 代入 1,024 B 例子，算出两个本地落点

**独占 ①。** 仍是 `step=2`，本例两端各自的 `buffs[SIMPLE]` 记作 `A 本机 Simple 基址`、`B 本机 Simple 基址`。两侧的槽地址都在相应基址后 `2×524,288=1,048,576 B`，各自映射的是自己的内存。A 写 `sizesFifo[2]=1,024`。A Proxy 发送 1,024 B，B 后端放到 B 的目标地址。B Proxy 发布 `tail=3` 后，B 的 GPU 读本机 `[1,048,576,1,049,600)`，偏移相对自己的 Simple 基址。

**共享 ②。** 用一个具体池位置看 `offsFifo`。假定 `channelId=3`、本回合只有这个子任务（`args->nsubs=1`、`s=0`），`sharedBuffSlot=2`。计算得到 channel 内位置 `2×1+0=2`。池全局位置 `3×16+2=50`，每位置 `131,072 B`，所以 Proxy 写 `offsFifo[2]=50×131,072=6,553,600`。GPU 从**共享池起点**加这个距离。`sizesFifo[2]=1,024` 仍只代表 A 发送的有效字节数。这两个值同时使用，GPU 与 Proxy 才知道**从哪里开始、搬多少**。


~~~mermaid
flowchart TD
    A{"这条 NET 连接是否共享数据区？"}
    A -->|"独占"| D["固定槽 2 · 2 × 524288 B"]
    A -->|"共享"| Q["channel 3 的位置 2 · 全池 50"]
    D --> DP["两端各用本机 Simple 基址 + 1048576 B"]
    Q --> QP["各用本机池基址 + offsFifo[2] 的 6553600 B"]
    DP --> X["有效长度 1024 B"]
    QP --> X
~~~

<details>
<summary>展开 NET 分配、注册、Proxy 进度和字段</summary>

#### Setup 选模式，Proxy Connect 才分配和注册数据区

1. `sendSetup()/recvSetup()` 选网卡、计算 `req.shared`、`req.useGdr`、`netDev`、`channelId` 等，再连接 Proxy。`graph != NULL` 时采用独占缓冲，`graph == NULL` 时 `NCCL_NET_SHARED_BUFFERS` 可覆盖，默认共享。普通 Ring/Tree 建图连接走独占缓冲，未传图的 Send/Recv 预连接通常用共享缓冲。
2. 发送侧 `ncclTopoGetNetDev()` 可选本地其他 `proxyRank`，例如 PXN（由另一张 GPU 所在的本地 Proxy 使用其邻近 NIC）。接收侧选本 rank 的 Proxy。`sendProxySetup()` 保存 `sendResources`，`recvProxySetup()` 保存 `recvResources` 并调用 `ncclNetListen()`。bootstrap 将接收侧 `ncclNetHandle_t` 交给发送端、将发送侧 `proxyRank` 交给接收端。
3. `sendProxyConnect()` 调用 `ncclNetConnect()`，`recvProxyConnect()` 调用 `ncclNetAccept()`。后端尚未返回有效连接时，`done=0` 以后续推进再试，缓冲布局在连接就绪后构造。满足 `shared`、`maxRecvs > 1` 和 `NCCL_NET_SHARED_COMMS` 等条件时可复用后端连接。共享后端连接和共享数据池各自有作用域。
4. `NCCL_NET_MAP_ADD_POINTER()` 先把每个区域编码成 **bank 编号和字节偏移**，同时累加独占 bank 请求量。`NCCL_NET_MAP_GET_POINTER(map, cpu/gpu, ...)` 用相应的 `cpuPtr` 或 `gpuPtr` 加偏移来恢复地址。对于显存，Proxy 侧的 `cpuPtr` 字段可以保存用于向注册/网络 API 传参的 CUDA 地址，CPU 并不因此可以直接解引用该显存。
5. 独占 device bank 用 `ncclCudaCalloc()`。同进程的 host bank 用 `ncclCudaHostCalloc()`，内部使用 `cudaHostAllocMapped` 并清零。发送侧跨进程 Proxy 的独占 device bank 先按 `CUDA_IPC_MIN` 对齐，再导出 CUDA IPC 句柄，host bank 用 `netCreateShm()` 建共享文件。Host connector 收到 map 后，通过 `netMapShm()` 恢复 CPU/GPU 地址，通过 `cudaIpcOpenMemHandle()` 打开独占或共享显存。共享显存映射在 `comm->proxyState.sharedDevMems[]` 缓存。使用主机数据共享池的跨进程 Proxy 在 `sharedBuffersInit()` 被拒绝。接收侧要求 `map->sameProcess`。
6. 为每个非空 `resources->buffers[p]` 调用 `ncclNetRegMr(netSendComm/netRecvComm, ptr, buffSizes[p], NCCL_PTR_HOST 或 NCCL_PTR_CUDA, &mhandles[p])`。Proxy 保存这组地址、长度和注册句柄。注册成功后回传 `connectMap`，Host connector 用 GPU 视图填连接。

源码：[NET 后端选择](../../src/net.cc#L526) · [两端 Setup](../../src/transport/net.cc#L534) · [接收 Proxy Listen](../../src/transport/net.cc#L1438) · [bank 宏](../../src/transport/net.cc#L74) · [Send Proxy Connect](../../src/transport/net.cc#L1607) · [Recv Proxy Connect](../../src/transport/net.cc#L1898) · [主机页分配助手](../../src/include/alloc.h#L48)

##### 展开 connectMap、地址编码与 Proxy 字段

##### NET 的分配记录怎样变成两个地址视图

| 字段 | 赋值时机和内容 | 谁继续使用 |
| --- | --- | --- |
| `setupReq.rank / localRank / remoteRank` | 保存本 rank、节点内编号、对端 rank。`channelId / connIndex` 保存这条 connector 的通道与索引 | Proxy 用 `localRank` 找共享池、用对端 rank 做连接和接收匹配 |
| `setupReq.shared / useGdr / netDev` | 从 graph 与参数决定是否共享，拓扑函数决定可用的 GDR 与网卡 | Proxy connect 决定放主机还是显存、用哪个网络设备建链 |
| `connectMap.mems[bank]` | 每类分配一个记录，含 `size`、`cpuPtr`、`gpuPtr`。跨进程用到共享文件路径或 IPC 句柄 | Proxy 用注册侧视图，Host connector 用 GPU 视图。`bank` 是分配记录下标 |
| `connectMap.offsets.buffs[p]` | 高位编码是否已设置及 bank 编号，低 29 位是该区域在 bank 里的起点。独占区先记偏移再累加 `mems[bank].size`，共享池的这个区域起点为 0 | `NCCL_NET_MAP_GET_POINTER()` 解码。运行时每个槽的偏移另从 `offsFifo[]` 取 |
| `resources->sendMem / recvMem` | 每个本端 Proxy connector 都从 map 得到两块控制区的视图 | Proxy 更新本端的可读或可写进度，交换 `sizesFifo[]`、`offsFifo[]` |
| `resources->buffers[p] / buffSizes[p] / mhandles[p]` | 依次代表注册起点、注册覆盖长度、网络后端返回的注册句柄 | Proxy 用同一个协议索引取地址、长度和句柄；`ncclNetIsend/Irecv` 传该片地址及对应句柄 |
| `ncclProxySubArgs.posted / received / transmitted / done` | 当前操作从 `base` 起各阶段推进的 step 数，接收端由投递、网络完成、通知 GPU、GPU 消费几个阶段分别更新 | Proxy 用这些值决定处理哪个槽、是否允许重新投递。`requests[]` 按槽保留后端进度对象 |

以无 GDR 的 NET 独占接收侧为例，Proxy 先依次记录 LL、LL128、Simple 的位置，再把两个控制结构追加到同一个 host bank。Simple 的起点是 `524,288 + 4,915,200 = 5,439,488 B`，发送控制区的起点是 `9,633,792 B`，接收控制区的起点是 `9,637,888 B`。源码由这些记录计算出一个 `9,641,984 B` 的主机分配。P2P/SHM 的协议区从控制头之后开始，NET 这条路径的控制区排在协议区之后。

~~~mermaid
flowchart TD
  A["recvProxyConnect · 记录协议段与控制段"]
  A --> M["connectMap · host bank 9,641,984 B"]
  M --> C["cpuPtr + 5,439,488 B · 协议注册地址"]
  M --> G["gpuPtr + 5,439,488 B · GPU 可访问地址"]
  C --> R["ncclNetRegMr · 保存 mhandles Simple"]
  G --> D["recvConnect · 写 conn.buffs Simple"]
  R --> N["接收 Proxy 用于网络请求"]
  D --> K["设备原语用来计算槽地址"]
~~~

源码：[bank 编码与解码](../../src/transport/net.cc#L53) · [connectMap 布局](../../src/transport/net.cc#L122) · [Recv Proxy 分配顺序](../../src/transport/net.cc#L1967) · [Proxy 各子操作字段](../../src/include/proxy.h#L139)


#### 独占 bank 的精确公式

两端各有自己的 `sizeof(ncclSendMem) + sizeof(ncclRecvMem) = 8,192 B` 控制区，始终放在本端 host bank。普通连接两边的 `conn.buffs[p]` 指向各自本地 Proxy 提供的可访问区域。

| 方向 | `useGdr` | Host bank 组成 | Device bank 组成 |
| --- | --- | --- | --- |
| Send | 0 | LL + LL128 + Simple + 两个控制结构 | 0 |
| Send | 1 | **LL** + 两个控制结构 | LL128 + Simple |
| Recv | 0 | LL + LL128 + Simple + 两个控制结构 | 0 |
| Recv | 1 | 两个控制结构 | **LL + LL128 + Simple** |

发送端 LL 始终放在主机页，`sendProxyProgress()` 会直接检查每行的两个标志。发送 LL128 在主机页时也会检查行尾标志，GDR 显存模式则走已有的发布条件。每端可以是一块主机分配，也可以是一块主机分配加一块显存分配。三个协议段各注册一次，和 `cudaMalloc` 的调用次数是两件事。

#### 共享池的槽位、长度和赋值

`sharedBuffersInit()` 根据 `progressState.localPeers[localRank]->send / recv` 取状态，并增加 `refcount`。每个状态在实际用到时申请 `cudaBuff` 或 `hostBuff`。本版 `NCCL_SHARED_STEPS = 16`、`NCCL_STEPS = 8`、`SENDRECV_SLICEFACTOR = 4`。

~~~text
每个共享槽的字节数 = comm->buffSizes[NCCL_PROTO_SIMPLE] / (NCCL_STEPS * SENDRECV_SLICEFACTOR)
共享池字节数 = p2pnChannels * (NCCL_SHARED_STEPS / NCCL_STEPS)
              * comm->buffSizes[NCCL_PROTO_SIMPLE] / SENDRECV_SLICEFACTOR
协议槽偏移 = (channelId * NCCL_SHARED_STEPS + slot) * 每个共享槽的字节数
~~~

默认 4 MiB Simple 下，共享槽 **128 KiB**，每个 P2P channel 对池容量贡献 **2 MiB**。例如 `p2pnChannels=8` 时，一个方向的一种内存类型申请 **16 MiB**，含 128 个池槽。独立的连接只保存一份 Simple 池地址并按整个池注册，LL 和 LL128 地址为空。运行中每条连接的 `offsFifo[step % 8]` 保存 **当前片在池里的字节偏移**。Proxy 按 `maxDepth = min(8, 16 / args->nsubs)` 管理在途深度，再用 `sharedBuffSlot * args->nsubs + subIndex` 一类索引划分池槽。以 `channelId=3`、池内通道槽号 2 为例，偏移是 `(3 × 16 + 2) × 131,072 = 6,553,600 B`。

~~~mermaid
flowchart TD
  M["本端 Proxy connectMap"] --> H["独占 Host bank · sendMem 和 recvMem"]
  M --> D["协议数据 · 独占段或共享 Simple 池"]
  H --> C["Host connector 填 head / tail / FIFO 指针"]
  D -->|"GPU 地址视图"| C
  D -->|"注册用地址和覆盖长度"| R["Proxy 持有 buffers 和 mhandles"]
  C -->|"复制 connector"| G["设备 devPeers"]
~~~

`sendConnect()/recvConnect()` 把 `NCCL_NET_MAP_GET_POINTER(map, gpu, buffs[p])` 写入 `conn.buffs[p]`，把 GPU 可用的 `recvMem->sizesFifo` 写入 `conn.sizesFifo`，仅共享路径配置 `conn.offsFifo`。发送 connector 的 `head` 由本地发送 Proxy 更新，`tail` 由本地 GPU 发布。接收 connector 的 `tail` 由本地接收 Proxy 更新，`head` 由本地 GPU 消费后返回。两端的这些指针都来自各自本地的连接资源。独占区 `offsFifo` 为空，GPU 使用固定槽距。

**可选 GDRCopy 控制区。** 同进程发送侧在 `ncclGdrCopy` 可用且同步开关开启时，额外映射一个 `uint64_t` 作 `head`。接收侧在 `ncclGdrCopy` 可用时申请两个 `uint64_t`，可分别用于 `tail` 和 flush 所用的 CPU 读地址。`ncclGdrCudaCalloc()` 会把映射量对齐到 64 KiB，并申请对齐余量。1 或 2 个字段的这两种情形，底层传给显存分配器的请求均为 `65,536 + 65,535 = 131,071 B`，映射 64 KiB。这是同步/可见性资源，与 `useGdr` 控制的协议数据位置分别判断。

源码：[共享池大小和地址](../../src/transport/net.cc#L1102) · [发送 connector 赋值](../../src/transport/net.cc#L818) · [接收 connector 赋值](../../src/transport/net.cc#L930) · [GDRCopy 分配](../../src/include/gdrwrap.h#L666)

##### 例子：offsFifo[2] 到底填了什么

固定默认 `NCCL_BUFFSIZE=4 MiB`、`p2pnChannels=8`、`channelId=3`，并假定只有一个 sub，`base=0`、`posted=2`。这里的 sub 是 Proxy 当前这项工作中的一条连接子任务。这一片仍举 256 个 `float`（1,024 B）。

| 计算项 | 代入结果 |
| --- | --- |
| 当前 connector 的 FIFO 索引 | `buffSlot = (base + posted) % NCCL_STEPS = 2`。`offsFifo` 只有 8 项 |
| 该 channel 的共享池子槽号 | `maxDepth = min(8,16/1) = 8`，`sharedBuffSlot = posted % maxDepth = 2`。单 sub 的索引为 `2*1+0=2` |
| 共享池的全局槽号 | `globalSlot = 3*16 + 2 = 50`。这里每个 channel 在池里预留 16 槽 |
| 每个共享槽预留的字节数 | `slotSize = 4,194,304 / (8*4) = 131,072 B` |
| `offsFifo[2]` 的内容 | Proxy 写 `50 * 131,072 = 6,553,600`。这是相对协议池基址的**字节偏移** |
| GPU 处理时的地址 | `connEltsFifo` 是 `float*`，GPU 读 `offsFifo[2] / sizeof(float) = 1,638,400`，加到指针上。对应的字节地址就是 `conn.buffs[SIMPLE] + 6,553,600` |
| `sizesFifo[2]` 的内容 | 在发送方向，GPU 在 `waitPeer()` 中写 `256 * 4 = 1,024`。这给发送 Proxy 描述本次负载；Simple 还要等 `tail` 发布 |

~~~mermaid
sequenceDiagram
  participant P as 接收 Proxy
  participant Q as 本地 offsFifo 和 tail
  participant N as 网络后端
  participant G as 接收 GPU
  P->>Q: offsFifo 槽 2 写 6,553,600
  P->>N: irecv 用本地池基址加该偏移
  N-->>P: 数据落槽，test 完成
  P->>P: 如需 GDR 可见性处理，先 flush
  P->>Q: 发布可读的 tail
  G->>Q: tail 到位后读 offsFifo 槽 2
  G->>G: 从设备池基址加 6,553,600 处加载此片
  G-->>P: 更新 head，允许回收
~~~

发送方向也由它的 Proxy 先写本地 `offsFifo[2]`，再发布可写 `head`。发送 GPU 等可写后查偏移，写数据并发布 `tail`，由发送 Proxy 提交网络。A 的发送池基址与 B 的接收池基址各自独立，同样的槽号或偏移值只表示各自池里的位置。在独占模式中 `conn.offsFifo == NULL`，本例同一个槽 2 直接用 `2 * 524,288 = 1,048,576 B` 的固定协议内偏移。

源码：[发送 Proxy 写 offset](../../src/transport/net.cc#L2494) · [接收 Proxy 写 offset 和投递](../../src/transport/net.cc#L3143) · [GPU 写长度、读字节偏移](../../src/collectives/device/prims_simple.h#L354)

#### 注册到底注册给谁

网络操作把缓冲地址交给后端。对于内置 IB，注册也会得到描述这段可用内存的句柄。GPU 在自己的地址空间里按指针加载数据，网络后端则查注册句柄。

##### 展开 IB 注册缓存、Socket 与外部插件的差别

| 后端 | 注册回调和返回结果 | 运行时如何接收 |
| --- | --- | --- |
| 内置 IB | `ncclNetRegMr() → ncclIbRegMr()` 按系统页计算起点和页数，在同一网络设备的缓存里按相同页起点与页数匹配。缓存未命中调用 `ibv_reg_mr` 或支持 Relaxed Ordering 时的 `ibv_reg_mr_iova2` 封装，返回 `ibv_mr*` 并保存到 `mhandles[p]` | `ncclIbIrecv()` 向接收 QP 投递用于完成通知的 receive WR，并由 `ncclIbPostFifo()` 把目标地址、大小、tag、`rkey` 等发布到发送端。发送 `ncclIbIsend()/ncclIbMultiSend()` 用本地 `lkey` 和对端 `rkey` 提交 RDMA Write，最后的 Write with Immediate 配合接收完成。`ncclIbTest()` 轮询 CQ |
| 内置 Socket | `ncclSocketRegMr()` 只检查 `NCCL_PTR_HOST`，接受主机指针。此回调没有 verbs MR | `ncclSocketIrecv()` 存下目标 host 地址和上限，`ncclSocketTest()` 推进 socket 头部及负载，将数据收进该地址。GPU 随后读映射页 |
| 外部 `ncclNet` 插件 | NCCL 传入指针、字节数、地址类型和输出句柄位置，具体注册由插件实现 | NCCL 通过插件 `irecv/test/iflush` 等推进，数据面的内部实现由插件决定 |

NCCL 的注册调用次数和 IB 新建 MR 的数量是两个指标。共享池用同一页范围时可命中缓存，增加引用数。IB 后端为地址发布 FIFO、接收 flush 等准备的内部 MR 也应单独统计。连接释放在 Proxy free 回调里按协议注销句柄，释放独占 bank 或归还共享池引用。IB `ncclIbDeregMr()` 引用归零时才注销缓存 MR。

源码：[NET 注册封装](../../src/include/net.h#L147) · [IB 注册缓存](../../src/transport/net_ib.cc#L2616) · [IB 数据发送](../../src/transport/net_ib.cc#L2887) · [IB 接收](../../src/transport/net_ib.cc#L3470) · [IB CQ](../../src/transport/net_ib.cc#L3729) · [Socket 接收](../../src/transport/net_socket.cc#L1781) · [Socket 注册](../../src/transport/net_socket.cc#L1710) · [NET Proxy 释放](../../src/transport/net.cc#L2099)


#### 逐项对应 Proxy 运行代码

~~~mermaid
sequenceDiagram
  participant A as GPU A
  participant S as 发送 Proxy
  participant N as 网络后端
  participant R as 接收 Proxy
  participant B as GPU B
  R->>N: irecv 发布 B 端槽地址和句柄
  opt 共享池
    S->>A: 写 offsFifo，再发布可写进度 head
  end
  A->>S: 写 A 端槽和 sizesFifo，发布 tail
  S->>N: isend 提交 A 端地址和句柄
  N->>R: 把数据写入 B 端槽，test 报告完成
  opt Simple 接收 GDR 且有数据
    R->>N: iflush 或 GDRCopy 读，确认设备可见
  end
  R->>B: 发布 B 端 tail
  B->>B: waitPeer 定位槽，GPU load / copy / reduce
  B->>R: 消费后推进 B 端 head
~~~

- **发送端** `sendProxyProgress()` 给共享连接发可写额度，等 `sizesFifo[buffSlot] != -1`。Simple 还等 `recvTail > base + transmitted`。选出独占槽或共享池地址后，用 `mhandles[p]` 调 `ncclNetIsend()`，成功提交才清回 `sizesFifo`。等待 `ncclNetTest()` 完成，随后回收槽位。独占路径通过推进 `sendHead` 放行 GPU。
- **接收端** `recvProxyProgress()` 用 `ptrs[]/sizes[]/tags[]/mhandles[]` 提交 `ncclNetIrecv()`。独占地址是 `localBuff + buffSlot * stepSize`。共享地址是 `localBuff + offset`，同一 `offset` 先写到 `offsFifo`。`ncclNetTest()` 完成后，只有总长度大于 0、Simple 且该组启用 GDR 时进入可见性处理。若有 `gdcFlush`，源码仅在 x86-64 通过 CPU 的 PCIe 读做 flush，其他架构返回错误。若未配置这个地址，调用 `ncclNetIflush()` 并在有待完成请求时继续等 `test`。随后才向 GPU 发布 `recvTail`。
- **GPU B** 从 `devPeers[A].recv[connIndex].conn` 取 B 本地的 `buffs[p]`。Simple 读 `tail`，按槽地址加载数据。无 GDR 时它直接从映射的主机页加载，有 GDR 时从 GPU 可访问的显存加载。LL/LL128 用行内标志确认数据就绪。CPU Proxy 检查 B 的 `head` 后回收 slot。

源码：[NET Send Proxy 进度](../../src/transport/net.cc#L2411) · [NET Recv Proxy 进度](../../src/transport/net.cc#L2976) · [接收投递](../../src/transport/net.cc#L3143) · [可见性处理](../../src/transport/net.cc#L3308) · [发布 tail](../../src/transport/net.cc#L3425)

#### NET 字段查阅 · 从注册记录追到 Proxy 的一步进度

##### 展开 connectMap 编码、注册字段和 Proxy 进度成员

**先读 `connectMap`。** `mems[bank]` 各项描述一次分配或映射。协议区在这块内存里的位置由 `offsets` 描述。两处都看完才能得到计算地址的完整信息。

| 成员 | 赋值者和实际内容 | 下游 |
| --- | --- | --- |
| `setupReq.rank/localRank/remoteRank` | Host setup 保存拥有该 connector 的 rank、它的节点内索引和远端逻辑 rank | Proxy 的 setup 回调把这些值复制到资源对象。NET 收发请求的 tag 和共享分配索引由这些信息参与决定 |
| `setupReq.netDev/useGdr/shared/channelId/connIndex` | 选中的网络设备号、是否允许 GDR、是否共享、channel 和连接槽索引 | Proxy 用它们选择后端连接、分配的内存类型和共享范围 |
| `connectMap.sameProcess/cudaDev/shared` | Proxy connect 判断进程关系、记录分配侧 CUDA 设备号及共享模式 | Host send connect 据此选择复用指针、打开 IPC 或映射共享主机段，再恢复 GPU 地址 |
| `connectMapMem.size/cpuPtr/gpuPtr` | 分配容量字节数与两个地址视图。显存分配时，`cpuPtr` 可装注册接口要用的 CUDA 指针值 | Proxy 使用注册或网络操作所需的地址，connector 用 `gpuPtr` 生成设备可访问的地址 |
| `connectMapMem.shmPath/ipc` | 跨进程时的 union 成员，以内存类型决定保存共享文件路径还是 CUDA IPC 句柄 | 发送端导入对应的 host/device bank，用当前进程的地址替换视图 |
| `connectMap.offsets.sendMem/recvMem/buffs[p]` | `NCCL_NET_MAP_ADD_POINTER` 写入 32 位值。bit 31 标识共享、bit 30 标识显存、bit 29 标识有效，低 29 位为字节偏移 | `GET_POINTER` 以 `value >> 30` 得到编号 0–3，再加 `value & 0x1fffffff` 得到区域起点。GDRCopy 的第 4 个编号直接使用相应 `mems[]` 项 |
| `sendResources.netSendComm`、`recvResources.netListenComm/netRecvComm` | Proxy 先拿到监听对象，连接或 accept 后得到发送/接收网络对象 | 监听对象用于建链。完成后的连接对象传给 `regMr/isend/irecv` 等后端接口 |
| `sendResources/recvResources.sendMem/recvMem` | Proxy 从自己的 map 取两个本端控制结构的地址 | 发端 GPU 与发端 Proxy 通过这对结构交接。收端 Proxy 与收端 GPU 使用另一对控制结构 |
| `resources->buffers[p]/buffSizes[p]/mhandles[p]` | connect 中分别写注册基址、注册长度、注册 API 返回的句柄 | 每次网络请求用当前槽的地址、当前片传输的长度、以及覆盖该片的注册句柄。三者是独立参数 |
| `resources->maxRecvs/proxyRank` | `maxRecvs` 来自插件属性。接收 Proxy 在 connect 得到远端实际发送 Proxy 的 rank | 用于共享接收通信对象和按同一 `netRecvComm` 组织接收分组 |
| `resources->gdcSync/gdcFlush/gdrDesc` | 启用 GDRCopy 时保存 CPU 可写同步字段、接收方可选的可见性读地址、映射清理描述 | 发送 Proxy 可更新 GPU 使用的 `head`，接收 Proxy 可更新 `tail`，必要时通过 `gdcFlush` 处理接收可见性 |
| `ncclProxySharedP2p.size/cudaBuff/hostBuff/ipc/refcount/proxyAppend[]` | `sharedBuffersInit()` 按方向和本地 rank 查状态，首用计算 `size`，按实际类型分配，跨进程显存另存句柄。`refcount` 跟踪使用次数，`proxyAppend[]` 按 channel 保存 Proxy 运行队列关联 | 各连接重用数据池和地址范围，释放过程归还引用 |
| `resources->step/llLastCleaning` | `step` 是该方向 Proxy 的累计进度，活跃任务完成时可写回 `base+nsteps`。声明里的 `llLastCleaning` 在本文所追踪的 NET 进度逻辑里未被使用 | 下一个 Proxy op 从已有 `step` 结合 `chunkSteps` 得到 `base` |

**把一条编码解开。** `6.2` 的无 GDR 独占接收侧，Simple 的起点是 `524,288 + 4,915,200 = 5,439,488 B = 0x530000`。所在 bank 是 0（独占 HOST），因此 `offsets.buffs[SIMPLE] = 0x20000000 + 0x530000 = 0x20530000`。解码后分别提供 `cpuPtr + 0x530000`（网络注册用）和 `gpuPtr + 0x530000`（GPU 查槽用）。相对 bank 的 `0x530000` 固定于建链，运行中共享模式的 `offsFifo[2]` 则指向该片选中的共享池槽，放在不同的结构里。

**再读 Proxy 的任务。** `ncclProxyOp` 是 Host 提交的描述项。`ncclProxyOpToArgs()` 将信息带到进度线程。下面以一个 NET receive sub 为例，`base=0`、`sliceSteps=1`，前两步已消费，现处理 step 2。`base` 是连接上的绝对起点，`posted/received/transmitted/done` 是相对这一任务各阶段已经推进的数量，均按 step 计。

| 成员 | 赋值/变化 | 例子里的含义 |
| --- | --- | --- |
| `ncclProxyArgs.protocol/dtype/redOp/pattern` | 首个 op 转成 args 时复制。`protocol` 选协议缓冲，`dtype/redOp` 尤其供 CollNet 插件解释归约，`pattern` 来自通信调度形态 | 本例 NET 的 `protocol=NCCL_PROTO_SIMPLE`；普通 NET 后端传输字节，GPU 原语负责是否归约 |
| `sliceSteps/chunkSteps/chunkSize` | Host 产生。前两个的单位是 step，`chunkSize` 是字节 | `sliceSteps=1` 使计数每片加 1；`chunkSteps` 用于将资源的已有 `step` 向上对齐到本任务的 `base`。CollNet 用 `chunkSize` 当组内步幅 |
| `ncclProxySubArgs.connection/channelId/nsteps/nbytes/peer/groupSize` | 前五个从 `ncclProxyOp` 复制，`peer` 来自 `op->root`。`groupSize` 在 NET 接收进度准备阶段按相同 `recvComm` 与后端限制设置 | 找本连接资源和共享池分区，约束此次任务步数。接收投递用 `nbytes` 对可接收字节数取上限。`groupSize` 支持合成后端批量接收 |
| `base/posted/requests[]` | 进入进度时设置 `base=ROUNDUP(resources->step, chunkSteps)` 并清相对进度。投递成功后推进 `posted`，`requests[]` 存后端请求 | 由 `posted=2` 找槽 2，接收投递成功后推进为 3。`requests[2]` 保存这次接收请求。普通 NET 接收中，请求数组以相对步取模，缓冲槽以绝对步取模 |
| `received` | `ncclNetTest()` 确认数据收到后更新 | 从 2 变 3。若要做显存可见性处理，此时还不能通知 GPU 读 |
| `transmitted` | 接收侧在完成必要的可见性处理后更新 | 从 2 变 3，并令 `*recvTail=base+transmitted=3`。发送侧的同名字段含义是已成功提交给网络的进度 |
| `done` | 接收 Proxy 看到 GPU 已推进 `head` 后更新；发送 Proxy 在相应网络请求完成时更新 | 接收侧看到 `head=3` 后确认这片已消费，自己的 `sub->done` 从 2 变 3。外层 `args->done` 统计完成的子任务数，单位与 `sub->done` 不同 |
| `state/progress/idle` | 准备时从回调表取得 `progress`，运行中改变状态，`idle` 表示本轮推进是否发生工作 | 由 Proxy 运行循环选择调用哪一个 transport 的推进函数 |

源码：[Map 位掩码和宏](../../src/transport/net.cc#L53) · [NET 发送/接收资源字段](../../src/transport/net.cc#L203) · [共享状态](../../src/include/proxy.h#L388) · [Op 转 Args](../../src/proxy.cc#L611) · [接收侧投递](../../src/transport/net.cc#L3143) · [发布完成进度](../../src/transport/net.cc#L3391)

</details>

<a name="collnet"></a>
## 5. CollNet：GPU 接收的是网络归约后的结果

<a name="collnet-member-reference"></a>
### 5.1 先认识 CollNet 的结构体和变量

设本机有 8 个 channel。支持集合通信的网络插件可把多个节点送来的同一片数据做归约。下面追的是一个 channel 先把输入交给发送 Proxy，稍后从接收 Proxy 准备的本机地址取回结果的过程。Proxy 是运行在 CPU 的 NCCL 服务线程，它推进网络请求。

| 源码名字 | 它负责哪件事 | 谁写，谁读 |
| --- | --- | --- |
| `channel->peers[nRanks]` | 给该 channel 多留一个连接表位置，代表 CollNet 网络端点。普通 rank 编号到 `nRanks-1` 为止 | `ncclTransportCollNetSetup` 选这个位置的 `recv[type]` 或 `send[type]`，再把 `conn` 复制到设备端的同一位置 |
| `collNetRecvConnectInfo` | 接收 Proxy 建群时给别的接收参与者看的插件握手信息，里面的 `collNetHandle` 用来组建插件的 collective 连接 | `recvSetup` 一侧准备，`ncclTransportCollNetSetup` 汇集，接收 Proxy 用于 `collNetConnect` |
| `collNetSendConnectInfo` | 本机接收端给本机发送端的交接记录。`reqFifo` 告诉发送 Proxy 去哪里找结果地址，`mhandles` 给插件识别那段结果缓冲区 | 接收 Proxy 填写，发送端 `sendConnect` 交给发送 Proxy |
| `sendResources` / `recvResources` | 两个 Proxy 的本地工作记录。`collNetComm` 是插件连接，`sendMem` / `recvMem` 指控制结构，`map` 保存本方向的协议区地址。接收端的 `mhandles[p]` 和发送端的 `sendMhandles[p]/recvMhandles[p]` 保存插件登记返回的句柄 | 各自 Proxy Connect 建好，Proxy Progress 复用；收发双方可以借 `reqFifo` 交接同一条请求 |
| `reqFifo[group][buffSlot]` / `struct reqSlot` | CPU 两边交接一组网络请求的表。`recvBuff` 是这组结果应该写到的首地址；`size` 记录组内单个子操作的结果字节数 | 接收 Proxy 投递时填 `recvBuff`；发送 Proxy 取它调用 `iallreduce`，提交时填写长度，完成后清空指针；接收 Proxy 看到完成后才让 GPU 读 |
| `map` / `map.offsets.buffs[p]` | `map` 描述本方向内存如何分布。`map.offsets.buffs[p]` 用 bank 编码和偏移定位协议区；Connect 把它解析成真正的 `conn.buffs[p]` | Proxy Connect 填 map，Host `sendConnect` / `recvConnect` 解析其中 GPU 可用的地址 |
| `ncclProxySharedCollNet` / `nChannels` / `slotSize` | Proxy 用一大片可以复用的缓冲区。`nChannels` 决定每步留多少 channel 的容量，`slotSize` 决定其中一个 channel 一步的预留字节数 | `sharedBuffersInit` 定容量；`sharedBuffersGet` 用方向、步号与起始 channel 求地址 |
| `group` / `startChannel` / `buffSlot` / `args->chunkSize` | `group` 是本批网络归约请求的组号，`startChannel` 确定这组在共享区的起点，`buffSlot` 选循环中的一步，`chunkSize` 决定同组各片在这一步中的实际间距 | Proxy 每次推进请求时计算，见 5.5 |
| `sizesFifo` / `offsFifo` / `tail` / `head` | 本端 GPU 和本端 Proxy 之间的字段。发送端用 `sizesFifo` 告诉 Proxy 数据多长；两侧用 `offsFifo` 给本步数据的偏移；接收 Proxy 用 `tail` 放行 GPU，GPU 用 `head` 交还槽 | Host Connect 绑定实际地址，运行时 GPU 和本地 Proxy 各写自己负责的字段 |

~~~mermaid
flowchart TD
    H["Host channel 的 peers[nRanks]"] --> S["send conn 给发送 GPU"]
    H --> R["recv conn 给接收 GPU"]
    S --> PS["发送 Proxy 资源和输入区"]
    R --> PR["接收 Proxy 资源和结果区"]
    PR --> Q["reqFifo 交接本机结果地址"]
    Q --> PS
    PS --> P["CollNet 插件归约请求"]
    P --> PR
~~~

源码从握手结构、连接记录和请求槽读起。[`coll_net.cc`](../../src/transport/coll_net.cc#L20)、[`reqSlot`](../../src/transport/coll_net.cc#L223)、[`ncclTransportCollNetSetup`](../../src/transport.cc#L739)。

<a name="typed-collnet-fields"></a>
#### 对照 CollNet 结构体的真实声明

**`struct collNetRecvConnectInfo`**。CollNet 接收端用来建立插件集合连接的交换信息。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L20)

~~~cpp
struct collNetRecvConnectInfo {
  // 声明中留的 rank 字段。这里实际传给 sharedConnect() 的 group rank 来自 collNetConnectArgs.rank。
  int rank;
  // 声明中留的组大小字段。此建链路径实际把 collNetConnectArgs.nranks 交给 sharedConnect()。
  int nranks;
  // listen 返回的插件握手句柄，collNetHandle_t 在 coll_net.h 中定义为 char[NCCL_NET_HANDLE_MAXSIZE]。多个参与者交换它，sharedConnect() 汇集后用来完成集合连接。
  collNetHandle_t collNetHandle;
};
~~~

**`struct collNetSendConnectInfo`**。本机接收 Proxy 把结果表和注册句柄交给本机发送 Proxy 的记录。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L39)

~~~cpp
struct collNetSendConnectInfo {
  // 接收 Proxy 登记结果池后填写的句柄数组，发送 Proxy 保存到 recvMhandles 并传给 iallreduce。
  void* mhandles[NCCL_NUM_PROTOCOLS];
  // 接收 Proxy 资源中二维请求数组的首址，以 void* 传递。发送 Proxy 将它转为指向一整行的 reqSlot (*)[NCCL_STEPS]。
  void* reqFifo;
};
~~~

**`struct collNetConnectArgs`**。Host 发给 Proxy 的 CollNet Connect 请求。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L596)

~~~cpp
struct collNetConnectArgs {
  // 本 head 在 CollNet 集合组里的编号。Proxy 以它选 connectInfos 对应项。
  int rank;
  // 这次插件集合连接涉及的成员数，sharedConnect() 用它准备握手句柄数组。
  int nranks;
  // 连接交换记录表地址。接收路径使用集合连接握手信息，发送路径取本机接收方准备的结果地址表和注册句柄。
  struct ncclConnect* connectInfos;
};
~~~

**`struct reqSlot`**。两端 CPU Proxy 为一个组、一个循环槽共享的一项请求记录。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L223)

~~~cpp
struct reqSlot {
  // 接收 Proxy 填整组归约结果的目标首址。发送 Proxy 将它提交给插件，并在测试到完成后清空。
  volatile void* recvBuff;
  // 提交时填组内单个子操作对应的字节数。接收 Proxy 再乘组内子操作数，确定可能的 flush 范围。
  volatile int size;
};
~~~

<details>
<summary>逐成员看 CollNet 的地址表、收发资源、拓扑和共享池</summary>

**`struct setupReq`**。CollNet Host Setup 发给 Proxy 的请求格式，与 net.cc 的同名结构各自独立。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L398)

~~~cpp
struct setupReq {
  // 当前 head 使用哪个插件网络设备，由拓扑选择。
  int netDev;
  // 结果或发送池是否使用显存，决定分配方式及插件注册地址的类型。
  int useGdr;
};
~~~

**`struct connectMapMem`**。CollNet 里一块真实分配的地址视图。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L165)

~~~cpp
struct connectMapMem{
  // GPU 使用的块基址，Host Connect 从它解析 conn 中的指针。
  char* gpuPtr;
  // Proxy 使用的块基址。gdr 设备池时它可携带插件能够使用的设备指针。
  char* cpuPtr;
  // 这块控制区或共享池的字节数，注册共享池时传给插件。
  int size;
};
~~~

**`struct connectMap`**。CollNet 的本地地址布局表。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L184)

~~~cpp
struct connectMap {
  // 共享内存标记字段。CollNet Simple 数据区用 sharedBuffersInit() 准备共享池，ADD_POINTER 在该项编码共享块。
  int shared;
  // 按内存区编号保存每块地址信息，包括主机控制区、共享池以及可选 GDRCopy 同步区。
  struct connectMapMem mems[NCCL_NET_MAP_MEMS];
  struct {
    // 发送控制头的索引与偏移编码。
    uint32_t sendMem;
    // 接收控制头的索引与偏移编码。
    uint32_t recvMem;
    // 协议区的索引与偏移编码；此路径配置 Simple 对应项。
    uint32_t buffs[NCCL_NUM_PROTOCOLS];
  // 打包偏移组成的成员。GET_POINTER 按指定 CPU/GPU 视图还原实际地址。
  } offsets;
};
~~~

**`struct sendResources`**。CollNet 发送 Proxy 持有的工作记录。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L238)

~~~cpp
struct sendResources {
  // 资源内嵌的布局，Proxy Connect 完成后把这张表的地址回给 Host。
  struct connectMap map;
  // 插件集合连接对象。内存注册、iallreduce 或 flush 在这个连接上执行。
  void* collNetComm;
  // 实际发送控制头的地址。Proxy 和 GPU 经 head 协调发布可写槽位或回收。
  struct ncclSendMem* sendMem;
  // 实际接收控制头的地址。Proxy 使用 tail、offsFifo 或发送长度与 GPU 交接。
  struct ncclRecvMem* recvMem;
  // 声明中的通用 rank 字段。此处真正保存请求组内 rank 的成员是 collNetRank。
  int rank;
  // 声明中的组大小字段。建插件连接时直接使用 Connect 请求 args->nranks。
  int nranks;
  // 所用插件网络设备编号，决定 sharedConnect() 的设备项和追加队列。
  int netDev;
  // 标记这一方向的 Simple 池是否用显存；注册时由此选择 NCCL_PTR_CUDA 或 NCCL_PTR_HOST。
  int useGdr;
  // 启用同步加速时的 CPU 映射地址。发送侧发布 head，接收侧发布 tail。
  uint64_t* gdcSync;
  // GDRCopy 分配的描述句柄，Proxy Free 以它撤销相应映射。
  void* gdrDesc;
  // 本发送侧注册输入池得到的各协议句柄，Simple 的句柄成为 iallreduce 的输入参数。
  void* sendMhandles[NCCL_NUM_PROTOCOLS];
  // 发送侧保存的结果池句柄，是本机接收 Proxy 经 collNetSendConnectInfo 交来的。
  void* recvMhandles[NCCL_NUM_PROTOCOLS];
  // 该 Proxy connector 的总步数进度。下一 task 用于选起始 base，防止沿用已经用过的绝对 step。
  uint64_t step;
  // 指向接收资源中 reqFifo 的一行。reqFifo[group][buffSlot] 先选整行再取一个请求。
  struct reqSlot (*reqFifo)[NCCL_STEPS];
  // Proxy Connect 保存的 args->rank，代表当前 rank 在插件集合连接中的位置。
  int collNetRank;
};
~~~

**`struct recvResources`**。CollNet 接收 Proxy 持有的工作记录。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L307)

~~~cpp
struct recvResources {
  // 资源内嵌的布局，Proxy Connect 完成后把这张表的地址回给 Host。
  struct connectMap map;
  // 插件集合连接对象。内存注册、iallreduce 或 flush 在这个连接上执行。
  void* collNetComm;
  // 实际发送控制头的地址。Proxy 和 GPU 经 head 协调发布可写槽位或回收。
  struct ncclSendMem* sendMem;
  // 实际接收控制头的地址。Proxy 使用 tail、offsFifo 或发送长度与 GPU 交接。
  struct ncclRecvMem* recvMem;
  // 声明中的通用 rank 字段。此处真正保存请求组内 rank 的成员是 collNetRank。
  int rank;
  // 声明中的组大小字段。建插件连接时直接使用 Connect 请求 args->nranks。
  int nranks;
  // 所用插件网络设备编号，决定 sharedConnect() 的设备项和追加队列。
  int netDev;
  // 标记这一方向的 Simple 池是否用显存；注册时由此选择 NCCL_PTR_CUDA 或 NCCL_PTR_HOST。
  int useGdr;
  // 启用同步加速时的 CPU 映射地址。发送侧发布 head，接收侧发布 tail。
  uint64_t* gdcSync;
  // 接收方向记录可用于 GDR 可见性处理的读地址。
  uint64_t* gdcFlush;
  // GDRCopy 分配的描述句柄，Proxy Free 以它撤销相应映射。
  void* gdrDesc;
  // 接收侧用结果池注册得到的句柄。建链时既保存在本地，也通过交换结构交给发送 Proxy。
  void* mhandles[NCCL_NUM_PROTOCOLS];
  // 该 Proxy connector 的总步数进度。下一 task 用于选起始 base，防止沿用已经用过的绝对 step。
  uint64_t step;
  // 本机接收 Proxy 分配的二维记录，按组号和循环槽索引。
  struct reqSlot reqFifo[COLLNET_MAX_GROUPS][NCCL_STEPS];
  // Proxy Connect 保存的 args->rank，代表当前 rank 在插件集合连接中的位置。
  int collNetRank;
};
~~~

**`struct sharedResources`**。按网络设备复用插件连接，与保存数据池地址的 ncclProxySharedCollNet 配合。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L875)

~~~cpp
struct sharedResources {
  // 各 netDev 的插件 listen 对象，组建插件连接前用它得到并管理握手句柄。
  void* collNetListenComms[MAXCHANNELS];
  // 各 netDev 已建好的插件集合连接，其他共用的方向或通道可取同一个对象。
  void* collNetComms[MAXCHANNELS];
  // 按网卡记录连接被多少使用者持有，最后一个使用者退出时关闭插件连接。
  int commRefCount[NCCL_MAX_NETDEVS];
};
~~~

**`struct ncclProxySharedCollNet`**。当前 Proxy 的 CollNet 共享数据池状态。 [include/proxy.h](../../src/include/proxy.h#L419)

~~~cpp
struct ncclProxySharedCollNet {
  // 一种内存类型的池所需字节数，由 2 * nChannels * buffSizes[SIMPLE] 得到。
  int size;
  // 显存池首址，第一次需要 GDR 时申请。
  char* cudaBuff;
  // 主机映射池首址，第一次走主机缓冲时申请。
  char* hostBuff;
  // 发送和接收各占一项，按 netDev 划分，用于向已有 Proxy 任务追加。
  struct ncclProxyArgs* proxyAppend[2*NCCL_MAX_NETDEVS];
  // 保存 sharedResources 的地址，专管插件 listen/连接与连接引用次数。
  void* resources;
};
~~~

**`struct ncclDirect`**。这一版 CollNet 在 channel 中的机内拓扑与网络端点描述。 [include/devcomm.h](../../src/include/devcomm.h#L510)

~~~cpp
struct ncclDirect {
  // 用于 CollNet 机内关系的深度信息。
  int depth;
  // 连向网络的 peer 编号。负责接入网络的 GPU 用 nRanks 作为附加连接条目下标。
  int out;
  // 这个 channel 在本机的网络接入 rank 数。GPU 算片时据此分配各 head 的工作。
  int nHeads;
  // 当前 rank 是哪个 head 的编号；非 head 走本机上行或下行的对应分支。
  int headRank;
  // 机内各 rank 使用的轮转偏移，用于分配发给各 head 的片。
  int shift;
  // 机内上行 peer 数组，设备原语据此寻找本机到 head 的边。
  int up[NCCL_MAX_DIRECT_ARITY];
  // 机内下行 peer 数组，结果由 head 沿这些边分给其他 rank。
  int down[NCCL_MAX_DIRECT_ARITY];
};
~~~

</details>

<details>
<summary>逐变量看 CollNet 拼组、提交和发布结果</summary>

**CollNet 分池、拼组与发布结果用到的变量**。分清整组结果的地址、连接上的槽号和池内的槽号。

| 源码声明（含类型） | 这句怎样读，值往哪里走 |
| --- | --- |
| `int type` | 0 选发送半区，1 选接收半区。算全池槽号时它乘 NCCL_STEPS 得到方向间距。 [源码](../../src/transport/coll_net.cc#L1138) |
| `int slot` | 该半区内部当前池步的编号。 [源码](../../src/transport/coll_net.cc#L1138) |
| `int channel` | 这个池步内的起始 channel，整组接收时传 startChannel。 [源码](../../src/transport/coll_net.cc#L1138) |
| `int* offset` | 以字节为单位的输出位置，函数写 *offset=slotSize*globalSlot。 [源码](../../src/transport/coll_net.cc#L1138) |
| `int slotSize` | 一个 channel 一步预留的字节数，由 Simple 容量除以 NCCL_STEPS 得出。 [源码](../../src/transport/coll_net.cc#L1144) |
| `int globalSlot` | 一维全池编号，将方向 type、池内步号 slot、通道 channel 合成一个位置。 [源码](../../src/transport/coll_net.cc#L1149) |
| `int bank` | 根据 useGdr 选共享显存或共享主机内存块编号，给 map.mems[bank] 使用。 [源码](../../src/transport/coll_net.cc#L1401) |
| `void* sendMhandle` | 输入池的插件注册句柄，发送 Proxy 从自己注册结果中按协议取。 [源码](../../src/transport/coll_net.cc#L1910) |
| `void* recvMhandle` | 输出池的插件注册句柄，来自本机接收 Proxy 交来的记录。 [源码](../../src/transport/coll_net.cc#L1915) |
| `int group` | 当前子任务 s 除以每组最大子任务数得到组号，选择 reqFifo 的行。 [源码](../../src/transport/coll_net.cc#L2013) |
| `int buffSlot` | 从绝对进度 (base+transmitted) 取模，选控制表和请求表中的循环槽。 [源码](../../src/transport/coll_net.cc#L2018) |
| `int sharedBuffSlot` | 从操作内进度 transmitted 取模，给共享池内部的地址计算使用。 [源码](../../src/transport/coll_net.cc#L2023) |
| `int totalSize` | 当前组的总有效字节数，等于组内子任务数乘每个子任务的长度。 [源码](../../src/transport/coll_net.cc#L2030) |
| `int count` | 将 totalSize 除以元素字节数，得出插件 iallreduce 需要的元素个数。 [源码](../../src/transport/coll_net.cc#L2035) |
| `char* sendAddress` | 当前组的整个输入区域首址。从这一操作的共享区起点加上前面各组占用的字节数。 [源码](../../src/transport/coll_net.cc#L2042) |
| `int startChannel` | 接收端决定本组在该步从哪个 channel 位置开始存，组 0 对应 0。 [源码](../../src/transport/coll_net.cc#L2338) |
| `int offset` | 由 sharedBuffersGet() 写回的组起始字节偏移。加到 localBuff 后成为 reqSlot.recvBuff。 [源码](../../src/transport/coll_net.cc#L2344) |
| `volatile int* offsFifo` | 设备接收连接要读的字节偏移数组。Proxy 在这里为当前子任务填充实际结果位置。 [源码](../../src/transport/coll_net.cc#L2477) |
| `volatile uint64_t* recvTail` | 发布给 GPU 的可读进度地址，写偏移之后才改进度。 [源码](../../src/transport/coll_net.cc#L2485) |

</details>

### 5.2 函数怎样申请和注册，大小怎么算

1. 初始化先连 CollNet 接收端，再连发送端。接收端建立插件连接。本机发送端还需要知道接收端的 `reqFifo` 地址及结果缓冲区的注册句柄，所以在接收端准备好以后才能交接。参见 [`init.cc`](../../src/init.cc#L2070)、[`recvProxyConnect`](../../src/transport/coll_net.cc#L1491)、[`sendProxyConnect`](../../src/transport/coll_net.cc#L1318)。
2. 每个方向的 Connect 都为 `ncclSendMem` 和 `ncclRecvMem` 留控制区，申请量为 `4,096 + 4,096 = 8,192 B`。这是一个方向的一份控制区。分别建一个发送和一个接收连接就是两份，共 `16,384 B`。其中可能还有插件或可选 GDR 同步内存的额外开销。
3. Simple 数据区由 `sharedBuffersInit` 按需准备。选择 GPU 时用 `ncclCudaCalloc`，选择主机时用 `ncclCudaHostCalloc`。共享状态来自 `comm->proxyState.progressState.collNet`，同类内存池已存在时复用；收和发用同一个内存类型时共享一块，混合使用主机和 GPU 内存时可以有两块池。读取 [`sharedBuffersInit`](../../src/transport/coll_net.cc#L1097) 和 [`sharedBuffersGet`](../../src/transport/coll_net.cc#L1138)。
4. `collNetRegMr` 把缓冲地址和字节长度交给集合通信插件，发送端将句柄写进 `sendMhandles[NCCL_PROTO_SIMPLE]`，接收端将句柄写进 `mhandles[NCCL_PROTO_SIMPLE]`。`collNetDeregMr` 在释放时撤销注册。

| 代入顺序 | 值 | 数字来源 |
| --- | ---: | --- |
| 每个 channel 的 Simple 容量 `buffSizes[SIMPLE]` | `4,194,304 B` | `DEFAULT_BUFFSIZE`，见 1.3 |
| 一个 channel 一步 `slotSize = buffSizes[SIMPLE] / NCCL_STEPS` | `4,194,304 / 8 = 524,288 B` | 代码公式和 `NCCL_STEPS=8` |
| 一个方向的 8 步、每步 8 个 channel | `8 × 8 × 524,288 = 33,554,432 B = 32 MiB` | 例子的 `nChannels=8` 来自 communicator。实际随拓扑和配置改变 |
| 一块池含两个方向 | `2 × 32 MiB = 64 MiB` | 代码总式 `2 * nChannels * buffSizes[SIMPLE]`，`type=0` 取发送半边，`type=1` 取接收半边 |

~~~mermaid
flowchart TD
    A["Proxy Connect"] --> C["当前连接的 8192 B 控制区"]
    A --> B{"本内存类型的池已创建？"}
    B -->|没有| N["分配 64 MiB"]
    B -->|已有| M["复用这块池"]
    N --> D["发送半边 32 MiB"]
    N --> E["接收半边 32 MiB"]
    M --> D
    M --> E
    D --> F["插件注册，保存句柄"]
    E --> F
~~~

### 5.3 申请后的地址怎样传，赋给谁

| 走到哪一步 | 具体赋值 | 下一步拿它做什么 |
| --- | --- | --- |
| Proxy 切出自己的控制区和 Simple 缓冲区 | `resources->sendMem`、`resources->recvMem`；数据区的基址在 `map.mems[bank]`，Simple 的位置编码在 `map.offsets.buffs[NCCL_PROTO_SIMPLE]` | Proxy 保存 CPU 侧工作地址，前端 Connect 拿回可以解析 GPU 地址的 map |
| 接收端把请求表交给发送端 | `collNetSendConnectInfo.reqFifo` 指向接收资源的请求表，`mhandles` 交接接收注册句柄 | 本机发送 Proxy 调 `collNetIallreduce` 时同时给插件输入地址、结果地址和两端对应的句柄 |
| Host 填两个 `ncclConnInfo` | 两边都填 `conn.head = &sendMem->head`，`conn.tail = &recvMem->tail`，`conn.offsFifo = recvMem->offsFifo`，Simple 的 `conn.buffs[p]` 取解析出的 GPU 地址；发送端另填 `conn.sizesFifo = recvMem->sizesFifo`。启用 GDRCopy 同步时，发送的 `head`、接收的 `tail` 可以改指对应的 GDRCopy 映射 | GPU 对本端这份控制区读写，两个方向各用自己的地址 |
| Host 发布给设备 | `ncclTransportCollNetSetup` 复制整条 `ncclConnector`，其中的 `conn` 到达 `channel->devPeers[nRanks].recv[0].conn` 或 `.send[1].conn` | GPU 的 CollNet 原语把 `nRanks` 对应的连接作为网络方向的工作入口 |

~~~mermaid
flowchart TD
    A["接收 Proxy 准备结果池和 reqFifo"] --> B["Host 给发送 Proxy 传 reqFifo 与 mhandles"]
    A --> C["接收 map 里的设备地址"]
    B --> D["发送 map 里的设备地址"]
    C --> H["Host 填 peers[nRanks] 的两个 conn"]
    D --> H
    H --> E["复制两个 conn 到 devPeers[nRanks]"]
~~~

对照 [`sendConnect`](../../src/transport/coll_net.cc#L647)、[`recvConnect`](../../src/transport/coll_net.cc#L736)、[发布设备连接](../../src/transport.cc#L809)。

### 5.4 device 侧怎样收

看 Simple 接收就够串起这条链。接收 Proxy 先把结果地址填进 `reqFifo`，发送 Proxy 在本组输入就绪后把这个地址带给插件。插件让 `test` 报告完成后，发送 Proxy 清该项的 `recvBuff`。接收 Proxy 对该步进行必要的 flush，使网络写入的结果可被 GPU 正确看见，再把本组中各子操作的偏移写入对应 `recvMem->offsFifo[buffSlot]`，最后更新各自的 `recvTail`，默认指向 `recvMem->tail`。

GPU 的接收等待线程在 `waitPeer` 看见 step 已到，从 `conn.offsFifo[step % NCCL_STEPS]` 取偏移，加到 `conn.buffs[NCCL_PROTO_SIMPLE]`，把得到的地址交给搬运线程。CollNet AllReduce 在机内分发结果时用 `tree->out` 选 `nRanks` 的 `recv[0]`，有下行 peer 的线程组调 `recvCopyDirectSend()` 复制并转发，末端的线程组调用 `recv()`。这些 Simple 原语最后用 `ReduceOrCopyMulti()` 搬运本片。`postPeer` 最后更新本连接的 `head`。

~~~mermaid
sequenceDiagram
    participant R as 接收 Proxy
    participant S as 发送 Proxy
    participant N as CollNet 插件
    participant G as 接收 GPU
    R->>S: reqFifo.recvBuff 发布结果地址
    S->>N: 保存每片长度，提交 iallreduce
    N->>S: test 完成
    S->>R: 清空 recvBuff
    R->>R: 必要时 flush，再写 offsFifo
    R->>G: tail 到达本步
    G->>G: waitPeer 按偏移取结果，执行 reduceCopy
    G->>R: postPeer 更新 head
~~~

源码检查点：[CollNet 设备 AllReduce](../../src/collectives/device/all_reduce.h#L1302) · [`reqFifo` 投递](../../src/transport/coll_net.cc#L2346)、[提交网络归约](../../src/transport/coll_net.cc#L2043)、[完成与清指针](../../src/transport/coll_net.cc#L2079)、[先发布偏移再发 tail](../../src/transport/coll_net.cc#L2478)。

<a name="collnet-example"></a>
### 5.5 代入一组 4 片 float，看 GPU 怎样定位第 4 片

给定 8 个 channel、`sub->base=0`，当前进度取 2，算出 `sharedBuffSlot=2` 与 `buffSlot=2`，第 0 组从 `startChannel=0` 开始，本次组内有 4 个子操作，每片 `args->chunkSize=262,144 B`。最后一个数字是本例选择的操作分片大小。上面的 `slotSize=524,288 B` 是按最大容量预留的间距。

| 步骤 | 使用的变量和算式 | 得到的字节数 |
| --- | --- | ---: |
| 发送端定位第 0 组 | `((0 × 8 + 2) × 8 + 0) × 524,288` | 池基址 + `8,388,608` |
| 接收端定位第 0 组 | `((1 × 8 + 2) × 8 + 0) × 524,288` | 池基址 + `41,943,040` |
| 这一组本次请求归约多少数据 | `4 × 262,144`；用 float 时再除以 `4 B` | `1,048,576 B`，即 `262,144` 个 float |
| 接收端给第 4 片所在 channel 的槽 2 写什么 | `41,943,040 + (3 % COLLNET_GROUP_NSUBS) × 262,144` | `offsFifo[2] = 42,729,472` |
| 第 4 片在 GPU 的读取区间 | `conn.buffs[SIMPLE] + offsFifo[2]` 起读 `262,144 B`（字节区间右端不含） | 相对池基址 `[42,729,472, 42,991,616)` |

`reqFifo[group][2].recvBuff` 给插件整组的起点。每个参与的 GPU channel 拿自己的 `offsFifo[2]` 和本次元素数，从整组结果中取自己的那一片。

![按发送半区、接收半区、槽 2、组内第 4 片拆开 CollNet 组偏移](transport-buffer-diagrams/07-collnet-group.svg)

<details>
<summary>展开 CollNet 建链、组内分片和字段</summary>

#### 谁负责 setup，如何分配、注册和回传

1. `initTransportsRank()` 为各 channel 的 head 调用 `ncclTransportCollNetSetup()`，先 Recv 再 Send。网络伪 peer 的索引是 `nRanks`。本版枚举 `collNetRecv=0`、`collNetSend=1`，因此主要对应设备 `devPeers[nRanks].recv[0]` 和 `devPeers[nRanks].send[1]`。参与者用 bootstrap 聚合 CollNet handle，失败通过 `ncclTransportCollNetCheck()` 等路径禁用 CollNet 并使用可用的普通算法。
2. `recvSetup()/sendSetup()` 选 `netDev`、分别判定 `useGdr`，把请求发给本 rank 的 Proxy。`recvProxySetup()` 获取 `sharedListen()` 的集合网络句柄，`sendProxySetup()` 保存发送参数。`recvProxyConnect()/sendProxyConnect()` 用 `sharedConnect()` 获取或复用 `collNetComm`。
3. 成功连接后，两个方向各调用一次 `ncclCudaHostCalloc()` 创建 **8,192 B** 控制 bank，各包含 `ncclSendMem` 与 `ncclRecvMem`。`sharedBuffersInit()` 使用 `comm->proxyState.progressState.collNet`。实际启用 GDR 时取 `cudaBuff`（`ncclCudaCalloc`），否则取 `hostBuff`（`ncclCudaHostCalloc`）。同一类型按需只分配一次，每个物理池的请求量是 `2 * comm->nChannels * comm->buffSizes[NCCL_PROTO_SIMPLE]`。如果收发判定选了不同的内存类型，两种池都可能分配，各自仍按完整公式申请。`nChannels=8`、默认 Simple 时，每个池 **64 MiB**。
4. 两端各自把 `map->offsets.buffs[SIMPLE]` 绑定到共享 bank，调用 `collNetRegMr(collNetComm, poolBase, poolSize, HOST 或 CUDA, &handle)` 对整个池注册。Recv 句柄写入 `resources->mhandles[SIMPLE]`，Send 自己的句柄写入 `resources->sendMhandles[SIMPLE]`。`recvProxyConnect()` 把接收侧的 `reqFifo` 和 `mhandles[]` 经 `collNetSendConnectInfo` 回传给发送侧，发送侧保存为 `reqFifo`、`recvMhandles[]`，供 `collNetIallreduce()` 同时使用源和目的注册句柄。`reqFifo` 是 Recv Proxy 资源对象内的数组，传的是 Host 请求槽地址。
5. CollNet Host/Proxy 同进程，Proxy connect 返回 `&resources->map`。Host `sendConnect()/recvConnect()` 从 map 生成 GPU `conn.buffs[SIMPLE]`、`head`、`tail`、`offsFifo`，发送端还填 `sizesFifo` 并初始化为 `-1`。连接复制进 `channel->devPeers[nRanks]`。可选 GDRCopy 与普通 NET 的同步路径一样，发送侧申请 1 个或接收侧申请 2 个控制字段。Proxy free 调用 `collNetDeregMr()`，共享池的销毁由 `sharedBuffersDestroy()` 用 `state->size` 避免重复执行。

源码：[CollNet 初始化](../../src/init.cc#L2070) · [虚拟网络 peer 与连接复制](../../src/transport.cc#L739) · [发送注册](../../src/transport/coll_net.cc#L1318) · [接收注册和句柄交接](../../src/transport/coll_net.cc#L1491) · [GDRCopy 控制字段](../../src/transport/coll_net.cc#L1369) · [插件注册接口](../../src/include/coll_net.h#L134)

#### 共享池如何分区，GPU 怎样接收归约结果

CollNet 只支持 Simple。每池有发送和接收两个半区，半区各有 8 个 step，每个 step 给 `nChannels` 个通道预留空间。`sharedBuffersGet()` 计算 `slotSize = buffSizes[SIMPLE] / 8`，`offset = ((type * 8 + slot) * nChannels + channel) * slotSize`。`type=0` 是发送，`type=1` 是接收。实际进度按每组最多 **8 个 sub** 处理。组起点 + `subInGroup * args->chunkSize` 取得组内紧凑地址。**池预留槽容量与实际 group 里每份结果的字节跨度要分别看。**

~~~mermaid
flowchart TD
  P["Simple 池 · 2 × nChannels × buffSizes[SIMPLE]"] --> S["发送半区 · type 0 · 8 个 step"]
  P --> R["接收半区 · type 1 · 8 个 step"]
  S -->|"GPU 用 offsFifo 写本地归约数据"| I["插件 iallreduce · 同时接收两个地址和注册句柄"]
  I -->|"结果写入 reqFifo 指定位置"| R
  R -->|"Proxy 发布 offsFifo 和 tail"| G["负责接入网络的 GPU 用 Simple 读取结果"]
~~~

接收这一片的完整次序如下。

1. **Recv Proxy 安排结果地址。** `recvProxyProgress()` 在接收半区计算组起点，把 `localBuff + offset` 放进 `reqFifo[group][buffSlot].recvBuff`。为防止覆盖前一片，按 group 和 step 管理可同时使用的槽位。
2. **Send Proxy 让本地 GPU 写入。** `sendProxyProgress()` 写发送侧 `offsFifo[buffSlot]`，发布 `head`，等待 GPU 写好该片的 `sizesFifo` 和 `tail`，然后检查 Recv Proxy 是否发布了 `recvBuff`。
3. **集合网络归约并写回。** 每组最后一个 sub 提交 `collNetIallreduce(collNetComm, sendAddress, recvBuff, count, dtype, redOp, sendMhandle, recvMhandle, request)`。`count` 由该组字节数除以元素字节数得出。完成时 `collNetTest()` 后清空 `reqFifo[group][buffSlot].recvBuff`，以此通知 Recv Proxy。
4. **Recv Proxy 把已完成槽交给 GPU。** 观察到 `recvBuff == NULL` 后，对非空 GDR 结果走可见性处理（`collNetIflush()` 或 GDRCopy 读）。结果可读后写 `offsFifo[buffSlot]`，执行同步屏障并推进 `tail`。GPU 用 `head` 反馈消费进度。
5. **GPU 原语从网络伪 peer 读取。** `RunWork<ncclFuncAllReduce, ..., NCCL_ALGO_COLLNET, NCCL_PROTO_SIMPLE>` 使用 `tree->out` 指向网络伪 peer。在 broadcast 线程组用连接号 0。若有下行 peer，`recvCopyDirectSend()` 从网络结果缓冲取数据，复制到本地输出并向机内后继发送。无下行 peer 则用 `recv()` 将结果写入本地输出。网络结果缓冲由 Simple 原语 `waitPeer()` 以 `buffs[SIMPLE] + offsFifo[step % 8]` 的字节地址读取。

源码：[池大小与分区](../../src/transport/coll_net.cc#L1097) · [Send Proxy 提交归约](../../src/transport/coll_net.cc#L2008) · [Recv Proxy 给插件结果地址](../../src/transport/coll_net.cc#L2317) · [Recv Proxy 发布结果给 GPU](../../src/transport/coll_net.cc#L2445) · [tree->out 赋值](../../src/graph/connect.cc#L733) · [CollNet 设备 AllReduce](../../src/collectives/device/all_reduce.h#L1302) · [插件接口](../../src/include/coll_net.h#L172)

#### 同一组的四片数据怎样找到各自的结果

先认清这里有两个数组。`reqFifo[group][buffSlot]` 是**两个 CPU Proxy** 的交接槽，`offsFifo[buffSlot]` 是**一个 Proxy 和它的 GPU** 的交接表。两个数组可以在同一个 step 使用相同的 `buffSlot`，内容和使用者不同。

| 结构体和变量 | 谁赋值，值是什么 | 下一步谁使用 |
| --- | --- | --- |
| `ncclDirect.out`，设备代码的 `tree->out` | 初始化对网络 head 设置为 `comm->nRanks`。这是网络伪 peer 编号 | GPU 的 reduce/broadcast 线程组按此编号查 `devPeers[nRanks].send[1]` 或 `recv[0]`。这里的 head GPU 指机内负责接入网络的 rank |
| `collNetSendConnectInfo.reqFifo` | Recv Proxy 在建链时填写，值是它自己资源里 `reqFifo` 数组的地址 | Send Proxy 建链时保存这个地址，运行中用它查看或更新相同请求槽 |
| `reqSlot.recvBuff` | Recv Proxy 先填该组结果区的**基址** | Send Proxy 把它传给 `collNetIallreduce()`。请求完成后，Send Proxy 把它写成 `NULL`，通知 Recv Proxy |
| `reqSlot.size` | Send Proxy 填 `args->sharedSize[sharedBuffSlot]`，即该组每个 sub 对应的字节跨度 | Recv Proxy 按组内 sub 数算可见性处理的总长度 |
| `sendMhandles[SIMPLE] / recvMhandles[SIMPLE]` | 前者来自 Send Proxy 注册的池，后者来自 Recv Proxy 注册并交换的句柄 | 发送侧提交插件 AllReduce 时把输入和结果两侧的句柄一起传入 |
| `args->chunkSize` | 由 Host 工作信息传给 Proxy，当前集体操作中每个 sub 的分块字节数 | Proxy 用它把组内数据紧凑排放，并给每个 GPU connector 填各自的 `offsFifo` |

假定 `nChannels=8`、`base=0`、`sharedBuffSlot=2`、`buffSlot=2`，group 0 有四个正在处理的 sub，编号 0～3，`args->chunkSize=262,144 B`。默认 Simple 槽容量 `slotSize=4,194,304/8=524,288 B`，每个发送或接收半区 `8 * 8 * 524,288 = 33,554,432 B`。

| 计算位置 | 本例的结果 |
| --- | --- |
| Send Proxy 放置 group 0 的起点 | `((0*8+2)*8+0)*524,288 = 8,388,608 B`，相对发送侧池基址 |
| Recv Proxy 给插件发布的 group 0 结果起点 | `((1*8+2)*8+0)*524,288 = 41,943,040 B`，相对接收侧池基址 |
| 插件处理的整组数据 | `4 * 262,144 = 1,048,576 B`。以 `float` 为例，传 `count=262,144` 个元素 |
| sub 3 的这片结果 | Recv Proxy 给 sub 3 的设备连接写 `offsFifo[2] = 41,943,040 + 3*262,144 = 42,729,472`。GPU 用这个偏移取结果的第 4 片 |

~~~mermaid
sequenceDiagram
  participant S as Send Proxy
  participant F as Host reqFifo 的槽
  participant N as CollNet 插件
  participant R as Recv Proxy
  participant G as head GPU
  R->>F: recvBuff 指向接收池中整组起点
  S->>N: 提交 iallreduce，四片作为一组
  N-->>S: test 完成，结果已写入该组缓冲
  S->>F: recvBuff 写 NULL，通知结果完成
  R->>F: 读 size 并判断这一组是否已完成
  R->>G: 可读后写 sub 3 的 offsFifo[2]，发布 tail
  G->>G: recv[0].conn 取池基址，加 42,729,472 B 读取
  G-->>R: 更新 head
~~~

假设两方向使用同一种内存，发送与接收半区可以在同一物理池里。若二者选择不同类型，公式仍从各自的池基址计算。图里的插件操作可以覆盖整组，设备 connector 最后仍按自己的 `offsFifo` 只处理自己的结果。

源码：[reqSlot 定义](../../src/transport/coll_net.cc#L223) · [建链传 reqFifo](../../src/transport/coll_net.cc#L1574) · [组内源与目标地址](../../src/transport/coll_net.cc#L2024) · [接收区偏移写给 GPU](../../src/transport/coll_net.cc#L2465)

#### CollNet 字段查阅 · Host 请求槽与 GPU 偏移表

##### 展开 CollNet 连接信息、共享状态及一组请求的成员

| 字段 | 赋值来源 | 具体用途 |
| --- | --- | --- |
| `collNetRecvConnectInfo.rank/nranks/collNetHandle` | 此结构中的 `collNetHandle` 由 listen 回填并经连接协商汇总，声明里的 `rank/nranks` 在所追踪的协商路径没有被取作 rank 参数 | `sharedConnect()` 取每项的 handle，再用调用参数 `rank/nranks` 建立插件连接 |
| `collNetConnectArgs.connectInfos/nranks/rank` | 本端 `sendConnect()/recvConnect()` 用拿到的连接表、集合成员数和该 head 的下标构造 | Proxy 用 `args->connectInfos + args->rank` 取得收发交接项，并把集合连接信息传给 `sharedConnect()` |
| `sharedResources` 与 `ncclProxySharedCollNet.resources` | `sharedListen()` 在需要时分配资源并保存。按网络设备保存 listen/连接对象和引用计数 | `sharedConnect()/sharedFree()` 复用及释放插件连接。独立的 `ncclProxySharedCollNet.size/hostBuff/cudaBuff` 描述共享数据池 |
| `sendResources.collNetComm / recvResources.collNetComm` | 由 `sharedConnect()` 得到本地插件连接对象 | 传给插件 `regMr/iallreduce/iflush` 等接口 |
| `resources->collNetRank` | 两个方向的 Proxy Connect 各自保存 `args->rank` | 记录本连接在 CollNet 集合组内的编号。设备侧选择网络边用 `tree->out == nRanks` 的伪 peer |
| `recvResources.reqFifo[组][槽]`、`sendResources.reqFifo` | Recv Proxy 的资源中实际内嵌二维数组，Connect 通过 `collNetSendConnectInfo.reqFifo` 将数组首地址交给 Send Proxy | 两个 CPU Proxy 读写同一条 `reqSlot` 记录，设备通过各自控制区的 `offsFifo/tail` 与 Proxy 交接 |
| `reqSlot.recvBuff` | Recv Proxy 写整组目标区地址，Send Proxy 完成后写 `NULL` | 已登记时供 `iallreduce` 作为整组目的地址，清空后通知 Recv Proxy 当前组归约完成 |
| `reqSlot.size` | Send Proxy 写每个 sub 的当前长度，源自 `args->sharedSize[sharedBuffSlot]` | Recv Proxy 用这个长度乘组内子任务数计算可能的可见性处理范围。四片结果的例子为 `262,144 × 4 = 1,048,576 B` |
| `sendResources.sendMhandles[] / recvMhandles[]` 与 `recvResources.mhandles[]` | 发送侧本地注册得到输入句柄。接收侧注册得到输出句柄，经 `collNetSendConnectInfo.mhandles[]` 交给发送 Proxy | `collNetIallreduce()` 同时使用发送区和接收区两个注册句柄 |
| `args->sharedBuff[slot]/sharedSize[slot]` | 发送 Proxy 在组内取 `localBuff+offset` 作为共享片起点、记录 `chunkSize`。接收 Proxy 从完成的 `reqSlot.size` 取得长度 | 拼组提交与接收可见性处理。GPU 读每个 sub 用自己的 `offsFifo[buffSlot]` 作为池内偏移 |
| `sub->flushed`、`transmitted`、`done` | Recv Proxy 依次在可见性处理完成、发布给设备、设备归还槽时更新 | 这三个阶段分别回答结果是否对设备可见、是否已经通知 GPU、结果槽能否复用 |

源码：[CollNet 连接结构](../../src/transport/coll_net.cc#L19) · [请求槽和资源结构](../../src/transport/coll_net.cc#L223) · [共享设备连接](../../src/transport/coll_net.cc#L913) · [建链交接注册句柄](../../src/transport/coll_net.cc#L1574) · [提交整组归约](../../src/transport/coll_net.cc#L2024) · [接收端发布 offset 与 tail](../../src/transport/coll_net.cc#L2445)


</details>

<a name="primitives"></a>
## 6. Simple、LL、LL128 怎样知道“已经收到”

| 协议 | GPU 看哪里 | 为什么要看这里 |
| --- | --- | --- |
| Simple | 等连接的 `tail` 更新，再去数据区加载 | 发送方先完成写入，再发布进度。第 2.5 节的例子中，看到 `tail>=3` 表示第 2 步可读 |
| LL | GPU 读取一行数据的同时，检查里面的 `flag1` 和 `flag2` | 两个标记都得和 `recvStep+1` 对应的预期值一致。这样继续用同一个槽时，可以辨认本轮数据 |
| LL128 | GPU 读取数据行，并检查每行末尾的就绪标记 | 每行 128 B，其中前 120 B 传数据、末 8 B 放标记，接收程序按这些行判断新数据是否到齐 |

**用户数据大小与发送登记长度。** 仍用 256 个 float 举例，用户有效数据都是 1,024 B。Simple 按 1,024 B 登记；LL 的普通非清理步和 LL128 要按自身行格式登记，本文的同量示例各为 2,048 B。初始化时留出的协议区和槽容量仍按第 1.3 节算。每一乘、除的来源见下方的「展开协议登记长度和设备原语」。[LL 检查标记](../../src/collectives/device/prims_ll.h#L422) · [LL128 接收原语](../../src/collectives/device/prims_ll128.h#L774)

<details>
<summary>对照 LL 行布局与 LL、LL128 的设备变量类型</summary>

**`union ncclLLFifoLine`**。LL 读写的 16 字节数据行，同一行有多种访问视图。 [include/devcomm.h](../../src/include/devcomm.h#L137)

~~~cpp
union ncclLLFifoLine {
  struct {
    // 第一个 32 位数据字。
    uint32_t data1;
    // 第一个数据字旁的 32 位进度标志，由发送原语写，接收原语与预期 flag 比较。
    uint32_t flag1;
    // 第二个 32 位数据字。
    uint32_t data2;
    // 第二个进度标志，接收代码同时检查两个标志。
    uint32_t flag2;
  };
  // 同一行作为两个 uint64_t 查看，适合按两个宽字搬运。
  uint64_t v[2];
  // 同一行作为 CUDA int4 向量查看，可一次处理 4 个 32 位字段。
  int4 i4;
};
~~~

**LL 用哪些有类型的变量定位数据行**。这里寻址的单位是整行 ncclLLFifoLine。

| 源码声明（含类型） | 这句怎样读，值往哪里走 |
| --- | --- |
| `const int stepLines` | 一槽有多少个 LL 数据行，协议字节数先除步数，再除每行字节数。 [源码](../../src/collectives/device/prims_ll.h#L48) |
| `uint64_t recvStep[MaxRecv]` | 每个输入 peer 的接收步号，用于得到行偏移和期望 flag。 [源码](../../src/collectives/device/prims_ll.h#L94) |
| `uint64_t sendStep[MaxSend]` | 每个输出 peer 的发送步号，用于计算要写的行及标志。 [源码](../../src/collectives/device/prims_ll.h#L98) |
| `union ncclLLFifoLine* recvBuff[MaxRecv]` | 每个接收连接的 LL 协议区行指针基址。 [源码](../../src/collectives/device/prims_ll.h#L102) |
| `union ncclLLFifoLine* sendBuff[MaxSend]` | 每个发送连接的 LL 协议区行指针基址。 [源码](../../src/collectives/device/prims_ll.h#L106) |
| `uint32_t recvFlag(int i)` | 从第 i 个输入连接的 recvStep 计算 32 位标志。读取 flag1 和 flag2 时都与它比较。 [源码](../../src/collectives/device/prims_ll.h#L179) |

**LL128 用哪些有类型的变量定位数据行**。区域以 uint64_t* 寻址，一整行 16 项，最后一项是标志。

| 源码声明（含类型） | 这句怎样读，值往哪里走 |
| --- | --- |
| `const int stepSize` | 一个槽占多少个 uint64_t 存储项，由 LL128 的协议容量换算。 [源码](../../src/collectives/device/prims_ll128.h#L58) |
| `const bool flagThread` | 标记当前线程是否负责处理行的标志位置。 [源码](../../src/collectives/device/prims_ll128.h#L66) |
| `uint64_t recvStep[MaxRecv]` | 每个接收 peer 的绝对步号。 [源码](../../src/collectives/device/prims_ll128.h#L127) |
| `uint64_t sendStep[MaxSend]` | 每个发送 peer 的绝对步号。 [源码](../../src/collectives/device/prims_ll128.h#L131) |
| `uint64_t* recvBuff[MaxRecv]` | 接收端 LL128 协议区基址。 [源码](../../src/collectives/device/prims_ll128.h#L135) |
| `uint64_t* sendBuff[MaxSend]` | 发送端 LL128 协议区基址。 [源码](../../src/collectives/device/prims_ll128.h#L139) |
| `uint64_t recvFlag(int i)` | 计算第 i 个接收 peer 当前应见到的标志，即它的 recvStep+1。 [源码](../../src/collectives/device/prims_ll128.h#L205) |

</details>

<a name="wire-size-example"></a>

<details>
<summary>展开协议登记长度和设备原语</summary>

**接收方有两个层次。** NET 的网络接收由 CPU Proxy 调后端 API，CollNet 的网络结果由插件的 `iallreduce` 写入目标槽。GPU 看到的是 `ncclConnInfo` 中的 GPU 地址，使用 kernel 内的设备原语执行 load/copy/reduce。P2P 和 SHM 的数据流直接发生在 GPU 发起的内存访问之间。

| GPU 使用的协议 | 连接从哪取 | 槽地址如何算 | 何时实际读取与处理 |
| --- | --- | --- | --- |
| Simple | `loadRecvConn(&ncclShmem.channel.devPeers[peer], connIndex, e)`，取 `recv[connIndex].conn` | 独占是 `buffs[SIMPLE] + (step % 8) * (buffSizes[SIMPLE] / 8)`，有 `offsFifo` 时用其中的字节偏移。P2P 用户缓冲直达可选 `directBuff` | `RoleWaitRecv` 等 `tail >= step + StepPerSlice`，`waitPeer()` 将源地址放进 `ncclShmem.groups[group].srcs[]`。线程同步后 `ReduceOrCopyMulti()` 让 worker 做加载、复制或归约。对齐的批量数据路径可用 `Fetch128` 向量加载。`postPeer()` 推进 `head` |
| LL | 构造器用 `devPeers[peer].recv[0].conn`，`loadRecvConn()` 把 `buffs[LL]` 转成 `ncclLLFifoLine*` | `recvOffset(i) = (recvStep[i] % 8) * stepLines`，单位是 16 B 的行，再加线程负责的行偏移 | `readLL()` 用 `ld.volatile.global.v4.u32` 加载 `data1, flag1, data2, flag2`。两个标志都等于 `NCCL_LL_FLAG(recvStep[i]+1)` 才取出数据，完成后更新接收 step 和 `head` |
| LL128 | 构造器用 `devPeers[peer].recv[0].conn`，`loadRecvConn()` 把 `buffs[LL128]` 转成 `uint64_t*` | `recvOffset(i) = (recvStep[i] % 8) * stepSize`，LL128 的 `stepSize` 以 `uint64_t` 为单位，再加各 lane 的地址偏移 | `load128()` 用 `ld.volatile.global.v2.u64` 取一对 64 位值。每组 8 个 lane 中负责标志的线程比对 `recvStep[i]+1`，`__any_sync()` 让同一 warp 一起等待，之后在寄存器做复制/归约并推进 `head` |

上表 Simple 的两个地址公式都以字节为单位。原语中 `connEltsFifo` 是 `T*`，因此共享偏移用 `offsFifo[slot] / sizeof(T)` 转成元素数，独占公式里的 `stepSize` 也先除以 `sizeof(T)`。例如一个占 4 B 的 `float`，默认 Simple 独占槽地址每次增长 131,072 个元素，对应 524,288 B。

~~~mermaid
flowchart TD
  C["GPU 从 conn 取协议缓冲地址"] --> P{"本次工作项的协议"}
  P -->|"Simple"| S["等 tail · 用固定槽距或 offsFifo 找源地址"]
  P -->|"LL"| L["加载 16 B 行 · 检查两个 32 位标志"]
  P -->|"LL128"| W["warp 加载 128 B 行 · 检查行尾 64 位标志"]
  S --> O["复制或归约，再返回 head"]
  L --> O
  W --> O
~~~

Simple 的发送 GPU 在写数据的线程组经过 barrier 后执行 `__threadfence_system()` 并发布 `tail`。NET 和 CollNet 则由接收 Proxy 在网络完成及所需 flush 后发布 `tail`。此后，从 kernel 角度看，等待 `tail` 和决定目标槽地址走同一套 Simple 模板。CollNet 网络边和 NET 共享池只肩负 Simple，独占路径能容纳三种协议，是否选到 LL128 仍由算法与协议调优决定。

接收到了也不一定立即写 `recvbuff`。例如 Ring AllReduce 的 Simple 原语中，`recvReduceSend()` 可以加载槽数据、和本地输入做归约并送下一跳，`directRecvReduceCopySend()` 会归约并同时写用户输出及下一跳，最终的 `directRecv()` 负责接收最后一块。在直达地址已经是本地输出地址的条件下，`genericOp()` 可以省去这次本地复制。

源码：[Simple 等待与地址选择](../../src/collectives/device/prims_simple.h#L347) · [Simple 数据处理与进度发布](../../src/collectives/device/prims_simple.h#L620) · [向量化复制或归约](../../src/collectives/device/common_kernel.h#L2353) · [LL 加载与标志检查](../../src/collectives/device/prims_ll.h#L422) · [LL128 warp 等待](../../src/collectives/device/prims_ll128.h#L774) · [LL128 加载指令](../../src/collectives/device/op128.h#L33)

#### 同样传 256 个 float，为什么协议登记长度可能不同

下表独立比较三种协议原语对应的**一个发送片**，`nelem` 或 `nelts` 都取 256，且发送连接启用了 `sizesFifo`。三种路径要搬运的用户元素都是 1,024 B。本表的登记字节数对应协议缓冲布局，其中 LL 取普通非清理步。

| 协议 | 展开源码的登记公式 | `sizesFifo` 的字节数及其意义 |
| --- | --- | --- |
| Simple | `nelts * sizeof(T) = 256 * 4` | **1,024 B**，该片实际的用户字节数 |
| LL | `EltPerLine = sizeof(uint64_t) / sizeof(float) = 8 / 4 = 2` 个元素。`DIVUP(256,2) = 128` 行，`128 × sizeof(ncclLLFifoLine) = 128 × 16` | **2,048 B**，包含每行的标志。触发清理步时 `waitSend()` 可改为登记整个 `stepLines * sizeof(ncclLLFifoLine)`，默认 **65,536 B** |
| LL128 | `WireWordPerSlice = 32 * 8 = 256` 个 64 位单位。每 16 单位有 1 个标志，因此 `DataEltPerSlice = (256 - 256/16) * (8/4) = 480` 个 float。`DIVUP(256,480) = 1`，`1 * 256 * 8` | **2,048 B**，按整 slice 登记，实际输入仍只有 256 个有效元素。这里的 `8` 为 `NCCL_LL128_SHMEM_ELEMS_PER_THREAD`，和初始化公式的 `120` 属于不同计算 |

上表的 **2,048 B** 不会把 LL 或 LL128 的独占槽缩成 2,048 B，槽距仍由 `buffSizes[p]` 决定。这里看到的是当前一次发送的编码长度。GPU 等待就绪的条件仍按下面的图判断。

源码：[Simple 登记长度](../../src/collectives/device/prims_simple.h#L355) · [LL 元素与行长度](../../src/collectives/device/prims_ll.h#L573) · [LL 登记及清理](../../src/collectives/device/prims_ll.h#L294) · [LL128 每 slice 的单位和有效元素](../../src/collectives/device/prims_ll128.h#L961) · [LL128 登记字节](../../src/collectives/device/prims_ll128.h#L1091)

#### 三种协议怎样认出这是第 2 步的新数据

对于协议缓冲模式，还是选 `step=2`，假设这次 Simple 每片推进 1 step。每个协议都定位到自己缓冲的第 2 槽，接收端用不同的就绪信息来识别本轮。

| 协议 | 第 2 槽相对本协议基址 | 判断第 2 步数据可读时，GPU 具体观察什么 |
| --- | ---: | --- |
| Simple | `2 * 524,288 = 1,048,576 B`（独占例） | 先看到 `*tail >= 3`，然后才由 worker 加载槽区数据 |
| LL | `2 * 65,536 = 131,072 B` | 看接收行里的 `flag1` 和 `flag2`，两个都要与 `NCCL_LL_FLAG(3)` 一致 |
| LL128 | `2 * 614,400 = 1,228,800 B` | 接收 warp 的标志线程要求行尾 64 位标志为 `3`，warp 仍有线程报告未就绪就继续加载 |

~~~mermaid
flowchart TD
  C["接收原语按协议取 buffs，按进度找槽"]
  C --> S["Simple · 查控制区 tail"]
  C --> L["LL · 16 B 行排布 data1 / flag1 / data2 / flag2"]
  C --> Q["LL128 · 128 B 行前 120 B 数据，末尾 8 B 标志"]
  S -->|"tail 达到 3"| W["worker 读取并复制或归约"]
  L -->|"两个 flag 均达到该步期望值"| W
  Q -->|"warp 判定需要的标志均匹配"| W
  W --> H["推进 head，供之后的发送或 Proxy 复用槽"]
~~~

LL 和 LL128 的老槽可能还留着上一轮的数据。同一个槽在下一轮要核对新的接收 step 期望标志，因而可以区分这次要读的片。设备到该槽的实际 load 仍使用 `conn.buffs[协议]` 加上行号、线程偏移等信息。

源码：[LL 的行地址和期望标志](../../src/collectives/device/prims_ll.h#L120) · [LL128 的行地址](../../src/collectives/device/prims_ll128.h#L153) · [LL128 的 warp 检查](../../src/collectives/device/prims_ll128.h#L774)

#### 在源码里跟踪某一个缓冲时

先记录 `channelId`、`peer`、`connIndex`、`send/recv` 四项，定位 `peers[]` 里恰好一条 Host connector。沿该 transport 的 `connect()` 找到 `conn.buffs[protocol]`，反查 `resources->devMem`、`devHostMem` 或 `connectMap` 对应 bank 的原始分配与注册。最后在 `devPeers[]` 取同一条连接，把运行中的 `step % 8` 代入所在协议的地址公式。`sizesFifo` 回答本片写了多少字节，`offsFifo` 回答共享池里的本片从哪里开始，`tail/head` 回答什么时候能读、什么时候可复用。

本文记录的是对目标分支的静态源码追踪和容量计算。

</details>

<a name="allocation-reference"></a>
## 7. 按一个方向查默认申请量

| 路径 | 默认算例怎么算 |
| --- | --- |
| P2P Write | A 的控制区向上对齐为 2 MiB，B 的控制区加三个协议区向上对齐为 10 MiB |
| P2P Read | A 的控制结构加 Simple 后向上对齐为 6 MiB，B 的控制结构加 LL、LL128 后也向上对齐为 6 MiB |
| SHM | A 创建 4,096 B，B 创建 9,637,888 B |
| NET 独占、无 GDR | A、B 各申请 9,641,984 B，其中各自的 8,192 B 为两个控制结构 |
| NET 共享、`p2pnChannels=8` 算例 | 一套方向与内存类型的池为 `8 × 16 × 131,072 B = 16 MiB`，每个方向连接另有一份本地控制区 |
| CollNet、`nChannels=8` 算例 | 一套内存类型的池为两个半区，`2 × 8 × 4,194,304 B = 64 MiB`，每个方向连接另有一份本地控制区 |

<details>
<summary>展开四种 Transport 逐项验算、配置变化与注册长度</summary>

下表按 **A→B 一条已建逻辑边**，采用 x86-64 默认协议容量。`MiB = 1,048,576 B`。表中的分配量是代码传入 allocator 的请求量，页和驱动内部额外开销由运行环境决定。网络额外的 GDRCopy 同步分配单列在对应章节。

| 路径 | 申请几个物理块，申请多大 | 申请后的注册或映射 |
| --- | --- | --- |
| P2P Write | A 一块 **2 MiB**（发送控制区对齐），B 一块 **10 MiB**（接收控制区和三个协议）。合计 **12 MiB** | `cudaMalloc`，导出 CUDA IPC 句柄。同进程直接使用 peer 可访问地址，跨进程打开句柄 |
| P2P Read | A 一块 **6 MiB**（发送控制区和 Simple），B 一块 **6 MiB**（接收控制区和 LL、LL128）。合计 **12 MiB** | 同上。Simple 数据区改由发送侧拥有 |
| SHM | A 一个 **4,096 B** 的共享段，B 一个 **9,637,888 B** 的共享段。两个 GPU 映射各自打开的共享段 | `mmap` → `cudaHostRegister(..., cudaHostRegisterMapped)` → `cudaHostGetDevicePointer` |
| NET 独占，无 GDR | A、B 各一个 **9,641,984 B** 的主机 bank，各含两块控制区与三个协议区域 | `cudaHostAllocMapped`，每端对三个区域各调用一次 `ncclNetRegMr()` |
| NET 独占，两侧均用 GDR | A 一块 **532,480 B** 的主机 bank（含 LL）和一块 **9,109,504 B** 显存；B 一块 **8,192 B** 主机 bank 和一块 **9,633,792 B** 显存 | 按协议地址的内存类型分别注册。示例以各自 Proxy 与 rank 同进程为前提 |
| NET 共享 | 每端每连接一个 **8,192 B** 控制 bank。每个 Proxy 上按本地 rank、发送或接收方向共享一个 Simple 池，每种实际用到的内存类型按需分配，**每池 `p2pnChannels × 2 MiB`** | 每连接对所用的整个共享池调用一次 `ncclNetRegMr()` |
| CollNet | 每个已建的网络方向一个 **8,192 B** 控制 bank。每个 Proxy communicator 按实际内存类型分配共享 Simple 池，**每池 `nChannels × 8 MiB`**，内含发送半区及接收半区 | 每方向对所用的整个池调用一次 `collNetRegMr()`，结果由插件解释 |

P2P Write 和 Read 的总量在这个默认例子里碰巧相同，两个端点的占用却不同。SHM 以 4 KiB 控制结构相加，P2P 则在相加后按 2 MiB 对齐，不能把这两种布局用同一公式。实际的 IB Memory Region 数还受注册缓存复用、设备和连接内部控制区影响。

#### 按同一组输入逐项验算

**已知输入**：x86-64、三个协议容量使用默认值、一个控制结构 4,096 B、不额外计入 GDRCopy 同步区。固定 A→B 一条连接。对于共享池，另假设相关的 `p2pnChannels` 或 `nChannels` 为 8。先算 `三个协议的总量 = 9,633,792 B`，再从各 Transport 的分配语句分别代入。

| 路径与条件 | 从源码代入的算式 | 一次申请量和统计口径 |
| --- | --- | --- |
| P2P Write | 发送端 `ALIGN_SIZE(4,096, 2,097,152)` 为 2,097,152。接收端 `ALIGN_SIZE(4,096+9,633,792, 2,097,152)` 为 10,485,760 | 一条 A→B，双方各申请一次。两块相加是 **12,582,912 B** |
| P2P Read | 发送端 `4,096 + 4,194,304 = 4,198,400`，对齐到 6,291,456。接收端 `4,096 + 524,288 + 4,915,200 = 5,443,584`，也对齐到 6,291,456 | 双方各申请一次，各 **6 MiB** |
| SHM | `shmSendSetup()` 用 `shmSize=4,096`。`shmRecvSetup()` 用 `shmSize=4,096+9,633,792=9,637,888` | 一条 A→B 创建两个共享段，请求长度合计 **9,641,984 B**。打开对端文件和取得设备指针是映射过程 |
| NET 独占、无 GDR | 每端都有两个控制结构，`2*4,096=8,192`。再加本端自己的三个协议 `9,633,792`，写入 host bank 的累计值 | A 和 B 各一份 **9,641,984 B**，两端共 **19,283,968 B**。三种协议各调用一次注册 |
| NET 独占、收发均使用 GDR | A 的 host bank 为 `8,192+524,288=532,480`，device bank 为 `4,915,200+4,194,304=9,109,504`。B 的 host bank 为 `8,192`，device bank 为 `9,633,792` | 双方各一块 Host、各一块显存。此处为同进程 Proxy 的请求量。每端仍对三个协议分别注册 |
| NET 共享，按一个方向、一种内存类型计算池 | `NCCL_SHARED_STEPS=16`、`NCCL_STEPS=8`、`SENDRECV_SLICEFACTOR=4`。每槽 `4,194,304/(8×4)=131,072`；每 channel 的方向池预算 `16×131,072=2,097,152`；8 个 channel 存 `8×2,097,152` | `sharedBuffersInit()` 第一次拿到该池才申请 **16,777,216 B（16 MiB）**。每个方向 connector 另外有本地 **8,192 B** 控制区。以后另一 connector 使用同一个池时，池容量无需再次计入 |
| CollNet，仅一种内存类型 | 一个 slot `4,194,304/8=524,288`。一个半区有 8 个 slot，每个 slot 有 8 个 channel 的位置，所以 `8×8×524,288 = 33,554,432`。两个半区相加 `2×33,554,432` | `sharedBuffersInit()` 为本 Proxy communicator 的这一内存类型申请 **67,108,864 B（64 MiB）**。每方向 connector 再有本地 **8,192 B** 控制区。收发选用两种内存时会分别按完整公式建池 |

最后再验算 **注册接口的参数**。比如 NET 无 GDR 独占接收端，Simple 在 host bank 内的起点为 `5,439,488 B`， `ncclNetRegMr()` 对这个起点传入 `4,194,304 B` 的覆盖长度，输出 `mhandles[SIMPLE]`。假设使用默认 4 KiB 系统页、该 host bank 基址页对齐，则起点也页对齐，内置 IB 注册这段地址覆盖 **1,024 页**。若基址、协议长度或页大小有变化，看 `ncclIbRegMr()` 怎样对齐起点并重新算页数。后续 GPU A 实际发本例的 Simple 片时，数据请求长 **1,024 B**，用的是覆盖它的既有注册句柄。共享 NET 以整个池作为注册长度，底层 IB 缓存是否复用同一 MR 还要看页起点和页数。

源码：[P2P 大小对齐](../../src/transport/p2p.cc#L552) · [SHM 接收长度](../../src/transport/shm.cc#L285) · [NET 发送 map 与注册](../../src/transport/net.cc#L1673) · [NET 接收 map 与注册](../../src/transport/net.cc#L1967) · [NET 共享池公式](../../src/transport/net.cc#L1102) · [共享槽公式](../../src/transport/net.cc#L1184) · [Send/Recv 的 slice factor](../../src/include/collectives.h#L279) · [CollNet 共享池公式](../../src/transport/coll_net.cc#L1097) · [IB 注册页范围](../../src/transport/net_ib.cc#L2616)

#### 逐片地址计算中几个相似变量

| 变量 | 单位和作用 | 查看谁为它赋值 |
| --- | --- | --- |
| `info->count` 或 `work->count` | 公开集合操作记录的元素数。原语本轮的 `nelem` 是从工作范围里分出的实际元素数 | `computeColl()` 向工作描述写 `count`，设备算法再计算当前片；[第 14 章](14_Host代理_GPU数据传输与分片.md)有不同算法的例子 |
| `nelem/nelts`、`sliceSize` | Simple 当前调用的元素数、当前 wait 的元素数以及当前片元素数。尾片会再按剩余元素缩短 | `genericOp()` 计算 `sliceSize`，将它交给 `waitPeer(..., nelts)` |
| `stepSize/StepPerSlice/SlicePerChunk` | 本例设备 Simple 的 `stepSize` 为相邻槽间的**元素差**，后两个是原语模板的步数和片数 | 原语构造时从 device communicator 算 `stepSize`；调用处的 `ProtoSimple<...>` 描述每个 chunk 的片数和每片推进步数 |
| `dstIx/srcIx/remoteIx/offset` | 原语访问用户张量或用户直达缓冲所用的元素偏移。运算基址可为输入、输出或直达缓冲 | `genericOp()` 根据原语类型填本地源/目标。进入 `waitPeer()` 的 `remoteIx` 参与直达地址计算。普通中转槽按连接进度选择 |
| `connStepPtr/connStepCache/flags` | 指向等待或发布的同步字段、缓存最近一次读值、编码该线程的角色与地址模式 | `loadRecvConn()/loadSendConn()` 把 `head` 或 `tail` 绑定给对应线程，`waitPeer/postPeer` 据此检查或更新进度 |
| `ncclShmem.groups[group].srcs[]/dsts[]` | block 内共享的片级源/目标指针表 | 角色线程由工作项和 `waitPeer()` 填地址，`subBarrier()` 后 worker 线程用它调用 `ReduceOrCopyMulti()` |
| `buffSlot/sharedBuffSlot/globalSlot` | 普通 NET 的 `buffSlot` 是每连接 8 项 FIFO 的位置；`sharedBuffSlot` 是当前进度窗口中的逻辑位置；`globalSlot` 是共享池中跨 channel 的槽索引 | `recvProxyProgress()/sendProxyProgress()` 算前两项，`sharedBuffersGet()` 用 channel 与池内槽号得到 `globalSlot`，乘 `slotSize` 后才变成字节偏移 |
| `gdcSync/gdcFlush/useGdr` | 同步字段的 CPU 视图、可选的可见性读地址、协议数据是否能走 NIC 访问显存 | Proxy connect 填前两项，Host setup 的拓扑 GDR 判断决定后一项。这三者分别用于进度、可见性处理和数据区选址 |

源码：[Simple 片大小、地址和同步](../../src/collectives/device/prims_simple.h#L556) · [Simple 线程角色](../../src/collectives/device/prims_simple.h#L1245) · [Simple 加载接收连接](../../src/collectives/device/prims_simple.h#L1000) · [block 指针表](../../src/collectives/device/common.h#L319)

#### 改变配置之后的例子

例如在 x86-64 上设 `NCCL_BUFFSIZE=2097152`，把 Simple 区从 4 MiB 改成 2 MiB。槽距变成 `2,097,152 / 8 = 262,144 B`。P2P Write 的 B 端对齐前为 `4,096 + 524,288 + 4,915,200 + 2,097,152 = 7,540,736 B`，向上对齐到 **8 MiB**，A 仍为 **2 MiB**。如果用户数据范围仍是 256 个 float，这片仍然只传 **1,024 B**。默认的 12 MiB 是特定配置下对两个分配请求的求和。

再看 CPU 架构的影响。若 `cpuArch == NCCL_TOPO_CPU_ARCH_ARM` 且未覆盖任何协议容量，Simple 为 1,048,576 B、每个槽为 131,072 B。LL 和 LL128 默认值照旧。B 的对齐前容量为 `4,096 + 524,288 + 4,915,200 + 1,048,576 = 6,492,160 B`。这个值刚超过 6 MiB，B 请求 **8 MiB**。A 请求 **2 MiB**，单方向合计 **10 MiB**。这里恰好也出现 `6,492,160`，它在 ARM 算例中是**整块对齐前容量**，在前面的 x86-64 算例中是**槽 2 内本片的地址偏移**。

</details>

<a name="member-variable-index"></a>
## 按源码变量回查

声明和逐成员说明可直接跳转到[设备连接](#typed-conn-info)、[P2P](#typed-p2p-fields)、[SHM](#typed-shm-fields)、[NET](#typed-net-fields)、[CollNet](#typed-collnet-fields)和[Simple 原语](#typed-simple-vars)。

| 正在看的名字 | 去哪看 | 用一句话先认出来 |
| --- | --- | --- |
| `ncclTransport`、`ncclTransportComm`、`ncclConnector`、`ncclConnect`、`ncclPeer`、`peers`、`devPeers` | [公共结构体](#connector-fields) | Host 选回调，交换建链记录，最后把设备连接表填好 |
| `selectTransport`、`channelId`、`connIndex`、`peerInfo`、`sendMask/recvMask` | [建链参数](#setup-argument-fields) | 本次在建哪条连接 |
| `ncclInfo`、`ncclWorkElem`、`sendbuff`、`recvbuff`、`count`、`root` | [Host 操作参数](#work-input-fields) | GPU 这次要处理哪个用户数组区间 |
| `sendSize/recvSize`、`buffSizes`、`stepSize`、`NCCL_STEPS` | [默认输入](#sizes) · [对齐计算](#p2p-size) | 先得到每个协议区大小，再得到每次申请和每槽的大小 |
| `transportResources`、`devMem`、`remDevMem`、`directPtr`、`devIpc`、`reqBuff` | [P2P 字段](#p2p-member-reference) · [资源与 Proxy 参数](#p2p-object-fields) | 连接持有什么地址，对端怎样得到可以访问的地址 |
| `ptrExchange`、`redOpArgExchange`、`directBuff`、`regUsed` | [P2P 用户缓冲直达](#p2p-exchange) | 跨 GPU 交接地址，加上直接读取归约所需的标量 |
| `ncclShmemGroup`、`ncclShmemData`、`connStepPtr`、`connStepCache`、`srcs[]/dsts[]`、`flags` | [原语对象和线程角色](#device-object-fields) | GPU 的等待线程找源和目标，搬运线程动数据，发布线程改进度 |
| `bid`、`gridOffset`、`offset`、`realChunkSize`、`nelem`、`sliceSize` | [Broadcast 例子的变量](#simple-piece-vars) | 这次工作的一片从哪个元素开始，共搬几个元素 |
| `hostMem`、`devHostMem`、`remHostMem`、`devRemHostMem` | [SHM](#shm-member-reference) | 同一段主机共享内存在不同进程和处理器下使用不同记录 |
| `connectMap`、`cpuPtr/gpuPtr`、`useGdr`、`mhandles[]`、`sizesFifo`、`offsFifo` | [NET](#net-member-reference) · [共享池算例](#net-offset-example) | GPU 地址给 GPU 使用，Proxy 用长度和注册句柄发网络请求 |
| `reqFifo`、`reqSlot.recvBuff`、`reqSlot.size`、`startChannel` | [CollNet](#collnet-member-reference) · [整组归约算例](#collnet-example) | 先把整组结果写到共享池，再告诉每个 GPU 从哪里取自己的结果 |
