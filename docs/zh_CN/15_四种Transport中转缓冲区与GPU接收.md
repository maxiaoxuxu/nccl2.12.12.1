# NCCL 2.12.12 四种 Transport 的中转缓冲区与 GPU 接收

先看 [1. 四条路径共同使用的结构体](#connector-fields)，再按需要选 [2. P2P](#p2p)、[3. SHM](#shm)、[4. NET](#net)、[5. CollNet](#collnet)。每种传输先用一套表格讲结构体、成员和变量，再顺着图追分配、赋值和收发。表格保留源码类型、指针层数和数组长度。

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

普通连接由 `selectTransport()` 按 P2P、SHM、NET、CollNet 的顺序查询哪种方式可用。CollNet 的集合网络连接由 `ncclTransportCollNetSetup()` 专门建立，用 `nRanks` 指向额外保留的网络端点。下图跟同一条 A→B 边，一路追本次工作的用户输出地址，另一路追连接的中转地址。两路在 GPU 的搬运线程汇合。

~~~mermaid
flowchart TD
  A["本例 · A 是 rank 0，B 是 rank 1"] --> W["每次调用 · ncclBroadcast"]
  A --> H["连接初始化 · selectTransport"]
  W -->|"sendbuff、recvbuff、count"| WE["ncclInfo 交给 computeColl"]
  WE --> WK["GPU 工作项 · ncclWorkElem"]
  H --> HC["B 的 Host 项 · peers[0].recv[0]"]
  HC -->|"connect 写 conn 的地址字段"| DV["复制 connector · devPeers[0].recv[0]"]
  DV -->|"loadRecvConn 取 buffs[SIMPLE] 和 tail"| WAIT["waitPeer · 等第 2 步可读，算中转地址"]
  WAIT -->|"srcs[0]"| MOVE["ReduceOrCopyMulti · 处理 256 个 float"]
  WK -->|"dsts[0] · 用户输出地址"| MOVE
  MOVE -->|"写入 1,024 B"| OUT["B 的用户输出"]
~~~

读时序图从上向下。每列是一个执行者或一块实际内存。同一列的箭头表示在本方处理，跨列箭头表示传递地址、写入数据或通知进度。图中的控制值 `head`、`tail` 计的是传输步，数据长度另标字节。

<a name="read-types"></a>
#### 先读声明里的类型、指针和单位

源码中的 `uint64_t head` 占 8 字节，里面直接放进度数字。例如值为 `3`，表示前三步已经消费。另一个结构里的 `uint64_t *head` 保存的是**这 8 字节所在的地址**。连接建立时执行 `conn.head = &sendMem->head`，原语执行 `*conn.head = 3` 才会更新进度。

同理，`void* ptrExchange` 是一个装地址的槽，`void** ptrExchange` 是这个槽的地址，读写 `*ptrExchange` 才会取到或改变槽中的指针。成员表保留类型、指针星号、数组长度、位宽和函数指针签名。查局部变量时也要认函数，同名的 `stepSize` 在 Host Proxy 可能按字节计，在 Simple 的 GPU 原语里按 `T` 元素计。

当你看到 `T* connEltsFifo` 和 `int *connOffsFifoPtr` 搭配使用时，前者是数据指针，后者指向一张用 **字节**计的偏移表。若一项偏移是 `1,048,576`，本次元素为 `float`，GPU 会先除以 `sizeof(float)=4`，再给 `float*` 加 `262,144` 个元素。

**`struct ncclTransport`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclTransport` | 一种传输方式对应一个这样的对象。Host 从这里找到建链函数。 [include/transport.h](../../src/include/transport.h#L233) |
| `name` | `const char[4]` | 4 个字符的名称字段，用于识别当前方式和输出日志，如 "P2P"。 |
| `canConnect` | `ncclResult_t (*)(int*, struct ncclTopoSystem* topo, struct ncclTopoGraph* graph, struct ncclPeerInfo*, struct ncclPeerInfo*)` | Host 调用的函数指针。传入拓扑和两端信息，函数通过第一个 int* 回填能否连通。 |
| `send` | `struct ncclTransportComm` | 发送方向的回调表。selectTransport() 为 send connector 保存这张表的地址。 |
| `recv` | `struct ncclTransportComm` | 接收方向的回调表。selectTransport() 为 recv connector 保存这张表的地址。 |

<details>
<summary>逐成员看回调表、Host 连接、对端信息和通道类型</summary>

**`struct ncclTransportComm`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclTransportComm` | 一张方向回调表。每个成员是函数指针，下面保留返回类型和完整参数列表。 [include/transport.h](../../src/include/transport.h#L140) |
| `setup` | `ncclResult_t (*)(struct ncclComm* comm, struct ncclTopoGraph* graph, struct ncclPeerInfo*, struct ncclPeerInfo*, struct ncclConnect*, struct ncclConnector*, int channelId, int connIndex)` | 为这一端的 connector 准备资源，并把需要对端知道的内容写到 ncclConnect。 |
| `connect` | `ncclResult_t (*)(struct ncclComm* comm, struct ncclConnect*, int nranks, int rank, struct ncclConnector*)` | 使用已交换的 ncclConnect 和本地资源填好 connector->conn，供 GPU 使用。 |
| `free` | `ncclResult_t (*)(struct ncclConnector*)` | 释放 Host connector 持有的 transport 专用资源或映射。 |
| `proxySharedInit` | `ncclResult_t (*)(struct ncclProxyConnection* connection, struct ncclComm* comm, int nChannels)` | 有需要的 transport 用它预先建共享资源，由 nChannels 决定要覆盖多少通道。 |
| `proxySetup` | `ncclResult_t (*)(struct ncclProxyConnection* connection, struct ncclComm* comm, void* reqBuff, int reqSize, void* respBuff, int respSize, int* done)` | Proxy 收到 reqBuff 后准备资源，把结果写入 respBuff，完成时置 *done。 |
| `proxyConnect` | `ncclResult_t (*)(struct ncclProxyConnection* connection, struct ncclComm* comm, void* reqBuff, int reqSize, void* respBuff, int respSize, int* done)` | Proxy 进一步建立连接，例如 NET 调后端并注册缓冲，结果经 respBuff 返回。 |
| `proxyFree` | `ncclResult_t (*)(struct ncclProxyConnection* connection, struct ncclComm* comm)` | 由 Proxy 释放该 Proxy connection 拥有的分配、连接或注册。 |
| `proxyProgress` | `ncclResult_t (*)(struct ncclComm* comm, struct ncclProxyArgs*)` | Proxy 的数据传输推进入口。NET 和 CollNet 用 args 跟踪哪些步已发、已收或已完成。 |

**`struct ncclConnect`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclConnect` | 两端建链时交换的固定长度记录。 [include/transport.h](../../src/include/transport.h#L119) |
| `data` | `char[CONNECT_SIZE]` | 字节数组。setup 以 p2pConnectInfo 或 shmConnectInfo 等具体类型往记录里写，connect 用同一类型读出。 `CONNECT_SIZE=128`，因此每条交换记录是 128 B。 |

**`struct ncclConnector`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclConnector` | 某个通道、某个对端、某个方向上的一条连接记录。 [include/devcomm.h](../../src/include/devcomm.h#L397) |
| `connected` | `int` | Host connect 成功后置 1，后续建链遍历据此跳过已连项。 |
| `proxyConn` | `struct ncclProxyConnector` | Host 找负责这一端的 Proxy 所用的定位信息，调用 ncclProxyCall() 时传它。 |
| `transportComm` | `struct ncclTransportComm*` | 指向选中的 ncclTransportComm 表。Host 通过它调 setup、connect、free。 |
| `transportResources` | `void*` | Host 持有的未定类型资源地址。由选中的 transport 转回真实类型，例如 p2pSendResources*。 |
| `conn` | `struct ncclConnInfo` | 内嵌设备收发描述。Host 先填地址，随后复制，GPU 原语从 devPeers 取这份 conn。 |
| `comm` | `struct ncclComm *` | 连接所属的 Host communicator，建链代码通过它取 buffSizes[] 等参数。 |

**`struct ncclProxyConnector`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclProxyConnector` | Host connector 里定位 Proxy 用的小记录。 [include/devcomm.h](../../src/include/devcomm.h#L369) |
| `rank` | `int` | 负责该任务的 Proxy 所在的 rank，可能与实际发起连接的 rank 不同。 |
| `localRank` | `int` | 通信组中该 Proxy 对应的机内编号，用于索引本地 Proxy 通讯资源。 |
| `connection` | `struct ncclProxyConnection*` | Proxy 侧连接对象的指针值。Host 将它当作标识传回 Proxy，由 Proxy 找正确的资源。 |
| `comm` | `struct ncclComm*` | 从 Host 侧访问 Proxy 时需要的本地通信组上下文。 |

**`struct ncclPeer`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclPeer` | 一个对端在一个 channel 上的两组连接。连接编号选数组项，step 选中转槽。 [include/devcomm.h](../../src/include/devcomm.h#L555) |
| `send` | `struct ncclConnector[NCCL_MAX_CONNS]` | 本 rank 发往该 peer 的连接数组。常规例子用 send[0]，CollNet 网络端点可用 send[1]。 `NCCL_MAX_CONNS=2`。对同一个 peer，可以分别用 `send[0]` 和 `send[1]` 两个连接。 |
| `recv` | `struct ncclConnector[NCCL_MAX_CONNS]` | 本 rank 从该 peer 收的连接数组。常规例子和 CollNet 的网络接收都可看到 recv[0]。 |

**`struct ncclPeerInfo`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclPeerInfo` | 建链会交换各 rank 的这份端点信息，选 transport 时拿两端记录作比较。 [include/transport.h](../../src/include/transport.h#L67) |
| `rank` | `int` | 该记录属于哪个 NCCL rank。建链还用它区别实际申请资源的 rank。 |
| `cudaDev` | `int` | 该 rank 在自己进程中的 CUDA 设备号，和通信组的 rank 编号含义不同。 |
| `netDev` | `int` | 记录中的网络设备编号字段；NET setup 仍用拓扑函数为实际连接选网卡。 |
| `gdrSupport` | `int` | 设备是否具备 GPUDirect RDMA 支持的标志，供拓扑和网络路径判断使用。 |
| `hostHash` | `uint64_t` | 主机标识。P2P、SHM 用它检查两端是否位于同台主机。 |
| `pidHash` | `uint64_t` | 进程标识。P2P 判断是否可直接使用进程内地址，NET 判断 Proxy 与客户端映射是否跨进程。 |
| `shmDev` | `dev_t` | 共享内存所在设备的标识。SHM 要求双方看到相同的共享内存设备。 |
| `busId` | `int64_t` | PCI 总线设备标识，以 int64_t 保存，供拓扑查询和 CUDA 设备匹配。 |
| `comm` | `struct ncclComm*` | 该 rank 的 Host communicator 地址。同进程初始化可以用它找到同进程的其他通信组对象。 |
| `cudaCompCap` | `int` | GPU 的 CUDA 计算能力编码，参与平台和算法能力判断。 |

**`struct ncclChannel`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclChannel` | 连接、算法拓扑和待执行工作都按通道组织。一份通道结构中的 peers 与 devPeers 指向不同的表。 [include/devcomm.h](../../src/include/devcomm.h#L880) |
| `ring` | `struct ncclRing` | Ring 的前后相邻关系、rank 顺序和本 rank 的环内位置。 |
| `tree` | `struct ncclTree` | 普通树算法的父节点与子节点记录。 |
| `collTree` | `struct ncclDirect` | CollNet 的机内分发关系及到网络端点的编号。 |
| `id` | `int` | 该通道的编号，建链时可将它转成连接掩码位。 |
| `peers` | `struct ncclPeer*` | Host 管理的连接表首址，用 peer 下标和方向选 Host connector。 `initChannel()` 一端分配 `nRanks+1` 项，额外一项留给 CollNet。 |
| `devPeers` | `struct ncclPeer*` | GPU 可访问的连接表首址。初始化把 Host 表中准备好的条目复制到对应位置。 也是 `nRanks+1` 项。普通边使用真实 rank 作为下标，CollNet 网络边用 `nRanks`。 |
| `workFifo` | `struct ncclWork*` | Host 写待运行工作的队列，主要存 ncclWork 工作项。 |
| `workCount` | `int` | 本轮要提交的工作项数，由 Host 追加工作时维护。 |
| `totalSize` | `size_t` | Host 累计该通道本轮待处理的数据量，用于安排工作。 |
| `workFifoTail` | `uint64_t` | Host 下一次写入工作队列的位置计数，按队列容量取模再取数组下标。 |
| `index` | `uint16_t` | GPU 使用的工作队列读取位置，与数据中转缓冲的 step 分开。 |
| `workFifoGdr` | `struct ncclWork*` | 启用 GDRCopy 后得到的 CPU 地址，用它把工作描述写进相应显存。 |
| `workFifoDev` | `struct ncclWork*` | 设备实际访问的工作队列地址；不开 GDRCopy 时由初始化选择可用的工作队列视图。 |
| `gdrMemDesc` | `void*` | GDRCopy 工作队列的分配描述。写工作和释放相关分配会使用它。 |
| `data` | `int[0x80]` | 整个 union 的占位视图，用 0x80 个 int 固定通道结构的大小。 |

**本章用到的 Host ncclComm 成员**。通信组保存整套通道和协议大小。一个 connector 只保存其中一条连接。

| 变量与所在函数 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `channels` | `struct ncclChannel[MAXCHANNELS]` | Host 通道数组。先选 channelId，才去其中的 peers 找连接。 [源码](../../src/include/comm.h#L293) |
| `peerInfo` | `struct ncclPeerInfo*` | 按 rank 索引的端点信息数组，提供建链所需的进程及拓扑身份。 [源码](../../src/include/comm.h#L298) |
| `topo` | `struct ncclTopoSystem*` | Host 持有的拓扑描述。P2P 检查 GPU 可达，NET 通过相关拓扑接口选网卡或 Proxy。 [源码](../../src/include/comm.h#L302) |
| `rank` | `int` | 本地 rank 编号，和 CUDA 设备序号分别保存。 [源码](../../src/include/comm.h#L325) |
| `nRanks` | `int` | 整个通信组有多少 rank。分配连接表时额外为 CollNet 网络端点保留 peers[nRanks]。 [源码](../../src/include/comm.h#L329) |
| `nChannels` | `int` | 用于集合算法的通道数。CollNet 共享池两半都按这个数分配空间。 [源码](../../src/include/comm.h#L441) |
| `p2pnChannels` | `int` | Send/Recv 调度的通道数。NET 的共享池路径用这个量计算容量。 [源码](../../src/include/comm.h#L446) |
| `buffSizes` | `int[NCCL_NUM_PROTOCOLS]` | Host 每个协议的数据区字节数。由 computeBuffSizes() 写，之后 P2P、SHM、NET、CollNet 按各自规则使用。 [源码](../../src/include/comm.h#L460) |
| `devComm` | `struct ncclDevComm *` | 设备通信组对象的地址，启动 kernel 时用到。 [源码](../../src/include/comm.h#L506) |
| `hostDevComm` | `struct ncclDevComm` | Host 上保存的设备描述副本。先在这里写 buffSizes 等，发布时复制到 GPU 可读的描述。 [源码](../../src/include/comm.h#L511) |
| `proxyState` | `struct ncclProxyState` | Host 持有的 Proxy 状态，连接管理和后台收发进度都从它进入。 [源码](../../src/include/comm.h#L574) |

**从 Proxy 状态找到实际共享池**。下面几个成员说明 comm->proxyState.progressState 后面接的是哪一种资源。

| 变量与所在函数 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `progressState` | `struct ncclProxyProgressState` | Proxy 数据推进状态，保存活动任务和共享资源。 [源码](../../src/include/proxy.h#L583) |
| `localPeers` | `struct ncclProxyPeer**` | 按本地 rank 保存的指针数组，NET 使用其中发送或接收的池。 [源码](../../src/include/proxy.h#L511) |
| `collNet` | `struct ncclProxySharedCollNet` | CollNet 的共享状态，直接内嵌在 progressState 中。 [源码](../../src/include/proxy.h#L519) |
| `active` | `struct ncclProxyArgs*` | 当前待推进的 Proxy 工作链表头。 [源码](../../src/include/proxy.h#L523) |

<a name="setup-argument-fields"></a>
**`selectTransport()` 怎样选到某个 connector**。例子中两端的 `channelId=0`、`connIndex=0`。A 的 `peer=1`，得到 `peers[1].send[0]`；B 的 `peer=0`，得到 `peers[0].recv[0]`。前者用发送模板参数 `type=1`，后者用接收模板参数 `type=0`。普通连接最后在设备表保留同样的下标。

| 变量与所在函数 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `type` | `int` | 函数模板参数，1 取发送，0 取接收。 [源码](../../src/transport.cc#L94) |
| `comm` | `struct ncclComm*` | 当前 rank 的 Host 通信组，里面有各 channel 和 peerInfo。 [源码](../../src/transport.cc#L99) |
| `graph` | `struct ncclTopoGraph*` | 这次为哪种拓扑图建链。NET 用它区分 graph 建链和可选共享池的 Send/Recv 路径。 [源码](../../src/transport.cc#L99) |
| `connect` | `struct ncclConnect*` | 传给 setup 的交换记录地址，本端准备后发给对端。 [源码](../../src/transport.cc#L99) |
| `channelId` | `int` | 通道编号。先用它从 channels 找当前通道，再改其中的 peer。 [源码](../../src/transport.cc#L99) |
| `peer` | `int` | 对端 NCCL rank，当作 peers 与 peerInfo 的数组下标。 [源码](../../src/transport.cc#L99) |
| `connIndex` | `int` | 这个方向的连接条目下标，例如 send[0]。运行时的中转槽由 step 另算。 [源码](../../src/transport.cc#L99) |
| `transportType` | `int*` | 可选输出地址。成功时将所选 transport 的整数编号写给调用者。 [源码](../../src/transport.cc#L99) |
| `myInfo` | `struct ncclPeerInfo*` | 指向本 rank 的端点信息，canConnect() 用它判断本端条件。 [源码](../../src/transport.cc#L104) |
| `peerInfo` | `struct ncclPeerInfo*` | 指向对端端点信息，与本端一起传给 canConnect()。 [源码](../../src/transport.cc#L109) |
| `connector` | `struct ncclConnector*` | 从 Host peers[peer].send 或 recv 找出的连接表项，后续把选中的回调和资源挂在这里。 [源码](../../src/transport.cc#L115) |
| `transport` | `struct ncclTransport *` | 当前正在尝试的传输类型，遍历 ncclTransports[] 时会改变。 [源码](../../src/transport.cc#L126) |
| `transportComm` | `struct ncclTransportComm*` | 当前方式指定方向的函数表，成功后保存到 connector->transportComm。 [源码](../../src/transport.cc#L131) |
| `ret` | `int` | 先设 0，再由 canConnect(&ret, ...) 写可用性结果。非零才会调用这张表的 setup。 [源码](../../src/transport.cc#L136) |

**`ncclTransportP2pSetup()` 怎样挑通道并提交连接记录。**

| 变量与所在函数 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `sendMask` | `uint32_t` | 取自 `comm->connectSend[sendPeer]`。第 0 位有效时要处理通道 0 的发送连接。 [源码](../../src/transport.cc#L434) |
| `recvMask` | `uint32_t` | 取自 `comm->connectRecv[recvPeer]`。第 0 位有效时要处理通道 0 的接收连接。 [源码](../../src/transport.cc#L429) |

普通连接调用 `cudaMemcpyAsync()` 后等建链流完成。CollNet 使用同步拷贝。之后 `devCommSetup()` 把通道描述和 `hostDevComm` 复制到设备，kernel 从 `comm->devComm` 找到 channel，再在共享内存中引用该通道的 `devPeers`。源码：[建链复制](../../src/transport.cc#L512) · [CollNet 复制](../../src/transport.cc#L809) · [设备描述](../../src/init.cc#L633) · [kernel 选通道](../../src/collectives/device/common.h#L528)。

</details>

<a name="publication"></a>
### 1.2 GPU 等的数字，以及两个 FIFO

**两个相似的编号。** `connIndex=0` 用来选 `send[0]` 或 `recv[0]` 连接。`step=2` 时 `step%8=2`，用来选当前连接的第 2 号数据槽。更换连接和更换槽是不同的操作。

源码：[Host/设备连接字段](../../src/include/devcomm.h#L314) · [两个控制区](../../src/include/comm.h#L92) · [通道两张表](../../src/channel.cc#L66) · [选择 transport 回调](../../src/transport.cc#L99) · [普通连接复制到 GPU](../../src/transport.cc#L511) · [Simple 使用连接](../../src/collectives/device/prims_simple.h#L318)

<a name="typed-conn-info"></a>
#### 设备连接的成员表

**`struct ncclConnInfo`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclConnInfo` | 建链填好指针以后，GPU 用它定位数据和进度。它的 `head/tail` 是地址；控制区里的 `head/tail` 是数值。 [include/devcomm.h](../../src/include/devcomm.h#L314) |
| `buffs` | `char *[NCCL_NUM_PROTOCOLS]` | 按协议编号保存 GPU 可访问的字节基址。Simple 将其中一项转成 T* 再加槽偏移。 协议下标 `NCCL_PROTO_LL=0`、`NCCL_PROTO_LL128=1`、`NCCL_PROTO_SIMPLE=2`。 |
| `tail` | `uint64_t *` | 指向生产方写进度的 uint64_t。step=2 的普通 Simple 接收等 *tail >= 3 后才读槽。 NET/CollNet 接收端启用 GDRCopy 同步时也可绑定 `gdcSync` 的 GPU 映射。 |
| `head` | `uint64_t *` | 指向消费方写进度的 uint64_t。发送等待线程按 head 和槽数判断旧槽能否覆盖。 P2P Write 时，发送方读 `head + NCCL_STEPS` 判断可否覆盖槽，接收完成线程写 `*head=step`。NET 独占发送方向也可用 `gdcSync` 的 GPU 映射看到 Proxy 推进的额度。 |
| `direct` | `int` | 建链填的直达能力标志位。Simple 用它判断能否选直达读或直达写；它自身是整数。 取值包括 `NCCL_DIRECT_WRITE/READ`、`NCCL_IPC_WRITE/READ` 和 NET 用的 `NCCL_DIRECT_NIC`。 |
| `shared` | `int` | 标记这条连接是否经共享池。NET setup 将 req.shared 同时写进这个字段。 |
| `ptrExchange` | `void **` | 指向发送控制区中一个 void* 槽，所以本字段是 void**。直达路径通过 *ptrExchange 交换用户指针。 |
| `redOpArgExchange` | `uint64_t*` | 指向发送控制区中两个 uint64_t 槽的第 0 项；直达读取远端输入做归约时，从这里取得标量。 |
| `sizesFifo` | `int *` | 指向长度数组首项。对应发送路径中 GPU 写 sizesFifo[slot] 的字节数，Proxy 据此提交网络发送。 NET 的两个方向和 CollNet 的发送方向会绑定此指针。NET 发送使用 `-1` 表示尚未有待发长度。 |
| `offsFifo` | `int *` | 指向偏移数组首项。NET 共享或 CollNet 由 Proxy 写 offsFifo[slot]，GPU 从共享池基址加该字节偏移。 |
| `step` | `uint64_t` | GPU 上保存这条连接用到了第几步。原语开始读取，结束时保存，后一次原语从这里接续。 连接清零后从 0 起步。Simple 在读取它后还会按 `SlicePerChunk * StepPerSlice` 向上对齐。 |
| `llLastCleaning` | `uint64_t` | 这版结构保留的 LL 清理相关进度字段。§2.4 的 Simple 收发用 step 与 head/tail；本例不读写此字段。 LL 普通路径用 `sendStep`、`sendConnHead` 与 `NCCL_LL_CLEAN_MASK` 判断何时清理。 |

<details>
<summary>两个控制结构的成员、字节偏移和 4,096 B 来源</summary>

本节取常见 64 位 ABI，`sizeof(uint64_t)=8`、`sizeof(void*)=8`、`sizeof(int)=4`，并代入 `CACHE_LINE_SIZE=128`。发送字段排到 288 B、接收字段排到 196 B。`pad3` 和 `pad4` 是各自 union 的 4,096 B 占位，因此两个结构的 `sizeof` 都为 4,096 B。

**`struct ncclSendMem`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclSendMem` | 发送侧控制区的内存布局。接收方可能通过对端地址写其中的 `head`，因此结构名表示布局归属。 [include/comm.h](../../src/include/comm.h#L92) |
| `head` | `uint64_t` | 本例布局为 **0 B，长度 8 B**。消费进度的实际 64 位数值。P2P Write 中 B 从槽读完后写 A 的这个位置。 |
| `pad1` | `char[CACHE_LINE_SIZE-sizeof(uint64_t)]` | 本例布局为 **8 B，长度 120 B**。填满 head 所在的缓存行，使后面的地址交换字段从下一行开始。 |
| `ptrExchange` | `void*` | 本例布局为 **128 B，长度 8 B**。真正装指针的一个 void* 槽。建链存它的地址，运行时直达一方提供用户指针、另一方读取并清空。 |
| `redOpArgExchange` | `uint64_t[2]` | 本例布局为 **136 B 和 144 B，各 8 B**。两个实际存储槽。低、高 32 位分别装一半归约参数并附就绪位，读取两槽后可拼回原参数。 |
| `pad2` | `char[CACHE_LINE_SIZE-sizeof(void*)-2*sizeof(uint64_t)]` | 本例布局为 **152 B，长度 104 B**。补齐含指针和两个标量槽的缓存行；元素是 char，所以表达式给的是字节数。 |
| `offsFifo` | `int[NCCL_STEPS]` | 本例布局为 **256 B，长度 32 B**。发送控制结构也预留了 8 个 int 偏移槽。NET/CollNet 当前建链实际将 conn.offsFifo 接到 recvMem 中的同名数组。 |
| `pad3` | `char[MEM_ALIGN]` | 本例布局为 **0 B，union 占位 4,096 B**。union 的整块占位成员。MEM_ALIGN=4096 给控制结构提供 4096 字节的布局空间。 |

**`struct ncclRecvMem`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclRecvMem` | 接收侧控制区的布局。网络发送 Proxy 也为其本地连接准备此结构，与发送 GPU 交接。 [include/comm.h](../../src/include/comm.h#L144) |
| `tail` | `uint64_t` | 本例布局为 **0 B，长度 8 B**。生产进度的实际 64 位数值。例如 NET 的接收 Proxy 等网络写入可见，再推进它通知 GPU。 |
| `pad1` | `char[CACHE_LINE_SIZE-sizeof(uint64_t)]` | 本例布局为 **8 B，长度 120 B**。填满 tail 所在缓存行，让下面的小数组从下一行开始。 |
| `sizesFifo` | `int[NCCL_STEPS]` | 本例布局为 **128 B，长度 32 B**。每槽一个 int 字节长度。网络发送时空槽常设为 -1，本步可发时写入实际长度。 |
| `offsFifo` | `int[NCCL_STEPS]` | 本例布局为 **160 B，长度 32 B**。每槽一个 int 字节偏移，记录共享池中本片实际落点相对基址的距离。 |
| `flush` | `int` | 本例布局为 **192 B，长度 4 B**。为 GDRCopy flush 预留的 int 字段。本文网络快路径的实际 GDRCopy 读地址另由 resources->gdcFlush 保存。 |
| `pad4` | `char[MEM_ALIGN]` | 本例布局为 **0 B，union 占位 4,096 B**。union 的 4096 字节占位成员。协议数据在 P2P Write、SHM 的接收分配中从这个控制头之后开始。 |

</details>

<details>
<summary>Host 工作参数和 GPU 工作项的成员表</summary>

<a name="work-input-fields"></a>
**`struct ncclInfo`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclInfo` | Host 上先放 API 参数、再写算法和分块结果的结构。它的同名字段可能和设备局部变量使用不同单位。 [include/info.h](../../src/include/info.h#L83) |
| `coll` | `ncclFunc_t` | 操作类型，例如 ncclFuncBroadcast，参与选择设备函数。 本例 `ncclFuncBroadcast`。 |
| `opName` | `const char*` | 指向操作名字符串，例如 Broadcast，给 TRACE 和日志标出具体 API。 本例是 `"Broadcast"`。 |
| `sendbuff` | `const void*` | 应用传入的输入基址。const 表明通过这个指针读取输入，Host 把它带入 work。 本例传给 API 的指针已指到原数组下标 1024。 |
| `recvbuff` | `void*` | 应用提供的输出基址。Host 把它带给 work，GPU 原语执行复制或归约后写此处。 本例传给 API 的指针已指到接收数组下标 1024。 |
| `count` | `size_t` | 应用这次传几个元素。乘以 datatype 对应的元素字节数后才得到 nBytes。 |
| `datatype` | `ncclDataType_t` | NCCL 的数据类型枚举，例如 ncclFloat32，用它取得元素字节数并选择设备模板类型。 本例 `ncclFloat32`，每个元素 4 B。 |
| `op` | `ncclRedOp_t` | API 给的归约操作，例如 ncclSum。Broadcast 的初始化也填它，但 Broadcast 原语执行复制。 本例初始化为 `ncclSum`，Broadcast 的数据路径只复制。 |
| `root` | `int` | Broadcast 中是根 rank。Send/Recv 调度复用该字段来标记对端。 本例为 rank 0，即 A。 |
| `comm` | `ncclComm_t` | 应用提交工作的通信组句柄，类型 ncclComm_t 是指向 ncclComm 的指针别名。 |
| `stream` | `cudaStream_t` | CUDA 流句柄。决定这次 NCCL 操作在哪条 CUDA 流上排队。 |
| `chunkSteps` | `int` | 一个 chunk 占几个传输步，最初来自对应集合操作常量，供调度计算。 本例 `BROADCAST_CHUNKSTEPS=1`。 |
| `sliceSteps` | `int` | 一片占几个传输步。Broadcast Simple 的例子用 1。 本例 `BROADCAST_SLICESTEPS=1`。 |
| `opFull` | `ncclDevRedOpFull` | Host 把归约操作转换为设备侧归约种类和参数形式后保存在这里。 |
| `algorithm` | `int` | Host 选择的算法编号，如 Ring。后续参与计算设备函数索引。 本例选择 Ring。 |
| `protocol` | `int` | Host 选择的协议编号，例如 Simple，对应 comm->buffSizes[protocol]。 本例选择 Simple。 |
| `pattern` | `ncclPattern_t` | 这次操作的通信形态；Host 据此选择哪些边需要 Proxy，以及每轮怎么推进。 |
| `nChannels` | `int` | 本次操作用多少通道。Host 填给工作项，GPU 用它分配用户数组的工作范围。 本例假设工作用 1 个通道，编号 0。 |
| `nThreads` | `int` | 本次操作用多少线程。转成 work header 的 warp 数，参与设备线程角色安排。 |
| `nBytes` | `size_t` | CPU 计算的有效载荷字节数；256 个 float 对应 1024。 |
| `nstepsPerLoop` | `int` | 一个集合算法循环包含的传输步数，Host 用它计算 Proxy 需要推进几步。 本例 Broadcast 流水形态每轮 1 步。 |
| `nchunksPerLoop` | `int` | 一个循环覆盖几个 chunk，参与计算本操作 Proxy 步数。 本例 Broadcast 流水形态每轮 1 个 chunk。 |
| `chunkSize` | `int` | 这份 Host 描述中的字段，Send/Recv 调度计算其字节大小。Broadcast 设备端同名变量要按该函数自己的类型和单位读。 |
| `channelId` | `int` | Send/Recv 调度为当前分段选的通道编号，用于找到该通道的任务和连接。 |

**`struct ncclWorkElemHeader`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclWorkElemHeader` | GPU 工作描述的头。GPU 先读这里决定工作类型和执行入口。 [include/devcomm.h](../../src/include/devcomm.h#L635) |
| `funcIndex` | `uint16_t` | 设备函数表编号，Host 由操作、归约、元素类型、算法和协议算出。 |
| `type` | `enum ncclWorkElemType` | 工作项类型枚举，用来解释后面的 union，辨认普通集合、Send/Recv 或注册缓冲的集合。 |
| `nWarps` | `unsigned:5` | 占 5 位的无符号字段，表示本工作用几个 warp。 |
| `isLast` | `unsigned:1` | 占 1 位的无符号字段，提示 kernel 何时结束当前工作序列。 |

**`struct ncclWorkElem`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclWorkElem` | 普通集合操作的设备工作项，跟着每次工作发送给 kernel。 [include/devcomm.h](../../src/include/devcomm.h#L669) |
| `header` | `struct ncclWorkElemHeader` | 执行入口和工作类型。设备先看 header，再按普通集合工作解析后续字段。 |
| `regUsed` | `uint8_t` | 表示本工作是否携带已映射的对端用户缓冲；直达原语据此选工作项中的映射地址。 |
| `direct` | `uint8_t` | 本工作使用的直达传输标志，供相应集合算法的设备线程组使用。 |
| `redOpArgIsPtr` | `uint8_t` | 为真时 redOpArg 中的位模式代表地址，kernel 在执行归约前解引用。 |
| `sendbuff` | `const void *` | 用户输入基址，从 ncclInfo.sendbuff 来。 |
| `recvbuff` | `void *` | 用户输出基址，从 ncclInfo.recvbuff 来。 |
| `count` | `size_t` | 本次操作的元素数。例子中 runRing() 读 256 后计算本片 nelem。 |
| `lastChunkSize` | `size_t` | Host 计算后交给对应算法的尾块或实际块大小参数，以元素为单位。 |
| `root` | `uint32_t` | 集合操作的 root 编号，Broadcast 按它判断根、末端和中间转发 rank。 |
| `bid` | `uint8_t` | 当前通道在本工作内的逻辑分片编号，设备算法用它算用户数组的 offset。 |
| `nChannels` | `uint8_t` | 参加本工作的通道数，用来划分一次循环处理的数据范围。 |
| `redOpArg` | `uint64_t` | 归约所需的 64 位参数槽。依 redOpArgIsPtr 的值，初始可能装标量位模式或地址。 |
| `pad` | `uint64_t` | 布局补位，保持工作项布局满足源码的尺寸约束。 |

**`struct ncclDevRedOpFull`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclDevRedOpFull` | Host 将公开 API 的归约操作翻译后的设备侧信息。 [include/collectives.h](../../src/include/collectives.h#L51) |
| `op` | `ncclDevRedOp_t` | 设备归约操作枚举，Host 用它选对应 kernel 函数。 |
| `scalarArgIsPtr` | `bool` | 表明下面的 64 位值是标量本身，还是必须在设备上读取的标量地址。 |
| `scalarArg` | `uint64_t` | 实际参数或参数地址的 64 位存储，复制到 ncclWorkElem.redOpArg 后交给设备处理。 |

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

例子里的 `ncclInfo.count=256 → ncclWorkElem.count=256 → runRing() 的 size=256 → nelem=256` 都按**元素数**计。换算字节数时再乘 4。源码：[Broadcast 填 info](../../src/collectives/broadcast.cc#L58) · [computeColl 填工作项](../../src/enqueue.cc#L1519)。

<a name="p2p"></a>
## 2. P2P：两张 GPU 访问同一块显存

<a name="p2p-member-reference"></a>
### 2.1 先认识 P2P 的结构体和变量

这条路径的应用数据在 GPU 显存里。A 和 B 各有一份本地资源记录，从对端收到的交换信息用来打开对端显存。

<a name="typed-p2p-fields"></a>
#### P2P 结构体的成员表

**`struct ncclP2pBuff`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclP2pBuff` | Proxy 申请显存后返回的一对地址信息。 [transport/p2p.cc](../../src/transport/p2p.cc#L21) |
| `directPtr` | `void*` | ncclCudaCalloc() 回填的显存分配起点。分配所在的 Proxy 在释放时继续持有它；同进程映射可以拿它直接访问。 |
| `devIpc` | `cudaIpcMemHandle_t` | cudaIpcGetMemHandle() 导出的 CUDA IPC 句柄。别的进程用它打开这同一块分配并取得本进程的显存地址。 |

**`struct p2pConnectInfo`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct p2pConnectInfo` | 写入 ncclConnect 再发给对端的 P2P 建链记录。 [transport/p2p.cc](../../src/transport/p2p.cc#L36) |
| `rank` | `int` | 显存实际由哪个 rank 的 Proxy 申请。会经过中转 rank 时，这里填实际分配者，connect 用它找分配者的 peerInfo。 |
| `read` | `int` | 由拓扑与参数选择的整数标志。1 时 Simple 中转区放发送块，0 时放接收块。 `NCCL_P2P_READ_ENABLE` 可覆盖拓扑默认值。`graph && connIndex == 1` 时两端 Setup 强制设为 0。 |
| `p2pBuff` | `struct ncclP2pBuff` | 内嵌显存返回记录，包含直接地址与 IPC 句柄，接收该记录后用 p2pMap() 恢复可访问地址。 |

**`struct p2pSendResources`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct p2pSendResources` | 挂在本方向 Host connector 的 transportResources 中，供 connect 和 free 取回。 [transport/p2p.cc](../../src/transport/p2p.cc#L56) |
| `devMem` | `struct ncclSendMem*` | A 本端发送块（ncclSendMem）的可访问地址。Write 时块内逻辑上只有控制区；Read 时 Simple 区从 devMem+1 开始。 |
| `sendMemIpc` | `void*` | 如果本进程通过 CUDA IPC 打开过发送块，保存打开得到的映射首址，free 用它关闭该映射。 同进程直接地址时此项为空。 |
| `recvMemIpc` | `void*` | 如果本进程通过 CUDA IPC 打开过接收块，保存打开得到的映射首址，free 用它关闭该映射。 |

**`struct p2pRecvResources`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct p2pRecvResources` | 挂在本方向 Host connector 的 transportResources 中，供 connect 和 free 取回。 [transport/p2p.cc](../../src/transport/p2p.cc#L75) |
| `devMem` | `struct ncclRecvMem*` | B 本端接收块（ncclRecvMem）的可访问地址。Write 时 devMem+1 是 LL 区起点，之后是 LL128 和 Simple。 |
| `sendMemIpc` | `void*` | 如果本进程通过 CUDA IPC 打开过发送块，保存打开得到的映射首址，free 用它关闭该映射。 |
| `recvMemIpc` | `void*` | 如果本进程通过 CUDA IPC 打开过接收块，保存打开得到的映射首址，free 用它关闭该映射。 同进程直接地址时此项为空。 |

<a name="p2p-object-fields"></a>
<details>

<summary>逐变量看 P2P Setup、Connect 和 Proxy 参数</summary>

**P2P 申请、映射与回填用到的变量**。两个 Connect 都有 remDevMem，因通信方向不同，声明指向不同的结构。

| 变量与所在函数 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `devMem` | `void**` | p2pMap() 输出地址的位置。调用点传 &resources->devMem 或 &remDevMem，函数写 *devMem 回填可访问显存首址。 [源码](../../src/transport/p2p.cc#L430) |
| `ipcPtr` | `void**` | p2pMap() 输出 IPC 映射记录的位置。跨进程时记录打开得到的首址，同进程时写 NULL。 [源码](../../src/transport/p2p.cc#L430) |
| `useRead` | `int` | p2pGetInfo() 给出的读写选择。Setup 写入 info->read，再按连接条件修正。 [源码](../../src/transport/p2p.cc#L530) |
| `intermediateRank` | `int` | p2pGetInfo() 返回实际分配所在的中间 rank。为 -1 时由本端分配。 [源码](../../src/transport/p2p.cc#L530) |
| `info` | `struct p2pConnectInfo*` | Setup 把通用记录 connectInfo 按 P2P 布局解释，然后填 rank、read 和 p2pBuff。 [源码](../../src/transport/p2p.cc#L538) |
| `sendSize` | `int` | 起值是发送控制头的字节数。Read 时加 Simple；对齐后发给 Proxy 作为显存申请参数。 [源码](../../src/transport/p2p.cc#L552) |
| `recvSize` | `int` | 起值是接收控制头的字节数。按 read 选择保留哪些协议区，再对齐并发给 Proxy。 [源码](../../src/transport/p2p.cc#L671) |
| `remDevMem` | `struct ncclRecvMem*` | A 的 Send Connect 中，p2pMap() 输出 B 接收块在 A 可访问的地址；A 由此取 B 的 tail 和数据区。 [源码](../../src/transport/p2p.cc#L744) |
| `remDevMem` | `struct ncclSendMem*` | B 的 Recv Connect 中，p2pMap() 输出 A 发送块在 B 可访问的地址；B 由此取 A 的 head 与两个交换字段。 [源码](../../src/transport/p2p.cc#L824) |
| `buff` | `char*` | A 从 B 接收头之后开始按字节走；每填写一项 conn.buffs[p]，就加上该协议分配的字节数。 [源码](../../src/transport/p2p.cc#L757) |
| `reqBuff` | `void*` | Proxy Setup 的输入地址，这里实际指向一个 int 型的申请字节数。 [源码](../../src/transport/p2p.cc#L961) |
| `reqSize` | `int` | 输入字节长度。必须与 sizeof(int) 一致，Proxy 才按 int 解出请求。 [源码](../../src/transport/p2p.cc#L961) |
| `respBuff` | `void*` | Proxy Setup 的输出地址，实际按 ncclP2pBuff* 解释并写入分配地址和句柄。 [源码](../../src/transport/p2p.cc#L961) |
| `respSize` | `int` | 输出区域的长度，用于校验能容纳一条完整的 ncclP2pBuff。 [源码](../../src/transport/p2p.cc#L961) |
| `done` | `int*` | Proxy Setup 完成标志的地址，申请和句柄准备完成后执行 *done=1。 [源码](../../src/transport/p2p.cc#L961) |
| `size` | `int` | 对 reqBuff 解引用得到对齐后的申请字节数，直接作为 ncclCudaCalloc() 的大小参数。 [源码](../../src/transport/p2p.cc#L967) |
| `p2pBuff` | `struct ncclP2pBuff*` | respBuff 的具体类型，下一行让 allocator 回填 directPtr，随后导出 devIpc。 [源码](../../src/transport/p2p.cc#L973) |
| `res` | `cudaError_t` | cudaIpcGetMemHandle() 返回的 CUDA 状态，失败时走清理和报错路径。 [源码](../../src/transport/p2p.cc#L980) |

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

以下从上到下读 **P2P Write 建链**。①–④ 两端各自分配；⑤ 只交换描述；⑥ 打开对端资源才有 `remDevMem`；⑦ 把实际地址写入该方向的 `conn`。本例没有中间 GPU；有中间 GPU 时由 `p2pConnectInfo.rank` 指定分配方。

~~~mermaid
sequenceDiagram
  participant A as A 的 Host
  participant PA as A 的 Proxy
  participant PB as B 的 Proxy
  participant B as B 的 Host
  A->>PA: ① p2pSendSetup · sendSize = 2 MiB
  PA->>PA: ncclCudaCalloc A 发送块，导出 IPC 句柄
  PA-->>A: ② p2pBuff · directPtr 和 devIpc
  A->>A: p2pMap 填发送资源 devMem
  B->>PB: ③ p2pRecvSetup · recvSize = 10 MiB
  PB->>PB: ncclCudaCalloc B 接收块，导出 IPC 句柄
  PB-->>B: ④ p2pBuff · directPtr 和 devIpc
  B->>B: p2pMap 填接收资源 devMem
  A-->>B: ⑤ bootstrap 交给 B 发送块的描述
  B-->>A: ⑤ bootstrap 交给 A 接收块的描述
  A->>A: ⑥ p2pSendConnect 映射 B 块到 remDevMem
  B->>B: ⑥ p2pRecvConnect 映射 A 块到 remDevMem
  A->>A: ⑦ 填 send.conn · 复制至 devPeers[1].send[0]
  B->>B: ⑦ 填 recv.conn · 复制至 devPeers[0].recv[0]
~~~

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

下图是同一连接的 **运行时**。按两块实际内存读图。A 发送块保存 `head`，B 接收块保存 `tail` 和数据。左边的 GPU A 写 B 的槽，右边的 GPU B 从该槽读回，再更新 A 的 `head`。数值使用下一节的步 2 算例。

~~~mermaid
sequenceDiagram
  participant A as GPU A
  participant H as A 发送块 · head
  participant M as B 接收块 · Simple 和 tail
  participant B as GPU B
  A->>A: ① loadSendConn 取 devPeers[1].send[0].conn
  B->>B: ① loadRecvConn 取 devPeers[0].recv[0].conn
  A->>H: ② waitPeer 读到 head = 2，2 + 8 ≥ 3
  A->>A: ③ slot = 2 mod 8，B 的 Simple 基址加 1,048,576 B
  A->>M: ④ 从用户输入向槽 2 写 1,024 B
  A->>M: ⑤ 写完并同步后 postPeer 更新 tail = 3
  B->>M: ⑥ waitPeer 等 tail ≥ 3，算出同一个槽
  B->>M: ⑦ 从槽 2 读取 1,024 B，复制到用户输出
  B->>H: ⑧ postPeer 回写 head = 3
  Note over A,H: 第 10 步再用槽 2，检查 3 + 8 ≥ 11
~~~

源码：[绑定两种方向的进度指针](../../src/collectives/device/prims_simple.h#L1000) · [waitPeer 选槽](../../src/collectives/device/prims_simple.h#L318) · [复制与发布](../../src/collectives/device/prims_simple.h#L620) · [保存 step](../../src/collectives/device/prims_simple.h#L1342)

<a name="typed-simple-vars"></a>
#### Simple 原语和设备工作结构的表格

<details>
<summary>逐变量看 Simple 原语的指针、线程角色和步号</summary>

**Simple 原语对象的线程、指针和步号成员**。下面这些声明属于模板类。示例使用 float，因此 T* 在这个实例中就是 float*。

| 变量与所在函数 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `tid` | `const int` | 当前线程在原语使用的线程组内编号，构造后固定，决定它承担等待、发布或搬运角色。 [源码](../../src/collectives/device/prims_simple.h#L72) |
| `nthreads` | `int` | 本原语实际使用的线程数。 [源码](../../src/collectives/device/prims_simple.h#L77) |
| `nworkers` | `int` | 参加搬运的线程数，由 nthreads 和发送发布线程的保留安排计算。 [源码](../../src/collectives/device/prims_simple.h#L82) |
| `stepSize` | `const int` | 以 T 元素计的每槽步长。Simple 默认 524288 字节的槽，对 float 等于 131072 个元素。 [源码](../../src/collectives/device/prims_simple.h#L87) |
| `fan` | `Fan` | 模板参数 Fan 的实例，保存或给出原语实际有几个收发 peer。 [源码](../../src/collectives/device/prims_simple.h#L92) |
| `index` | `int` | 本线程负责的 peer 顺序编号，用它索引 srcs/dsts 与连接指针。 [源码](../../src/collectives/device/prims_simple.h#L97) |
| `flags` | `int` | 线程角色及功能位集合，例如等待接收、发布接收、启用 offsFifo。代码按位判断执行哪段逻辑。 [源码](../../src/collectives/device/prims_simple.h#L102) |
| `group` | `int` | 该原语使用 ncclShmem.groups 中哪组临时指针，并参与选择块内同步编号。 [源码](../../src/collectives/device/prims_simple.h#L107) |
| `step` | `uint64_t` | 当前绝对传输步号。load 阶段从设备 conn->step 取值，wait/post 推进，结束时保存。 [源码](../../src/collectives/device/prims_simple.h#L112) |
| `connOffsFifoPtr` | `int *` | 取自 conn->offsFifo。Shared 路径从这里读一个 int 字节偏移，再除以 sizeof(T) 转成元素偏移。 [源码](../../src/collectives/device/prims_simple.h#L117) |
| `userBuff` | `T *` | 用户输入或输出的元素指针，供输入或输出角色计算本片用户地址。 [源码](../../src/collectives/device/prims_simple.h#L128) |
| `connEltsFifo` | `T *` | 普通中转路径的协议区起点，由 char* 转为 T*。从这个地址加每槽元素数或共享偏移。 [源码](../../src/collectives/device/prims_simple.h#L133) |
| `connSizesFifoPtr` | `int volatile *` | 从 conn->sizesFifo 取得的长度槽地址。发送等待线程写入 nelts*sizeof(T)，Proxy 读它。 [源码](../../src/collectives/device/prims_simple.h#L145) |
| `directBuff` | `T *` | 直达分支选择的用户缓冲元素指针。waitPeer() 以它为基址再加元素偏移。 [源码](../../src/collectives/device/prims_simple.h#L150) |
| `connStepPtr` | `uint64_t volatile *` | 指向当前线程实际负责的 head 或 tail。指针指向的进度值由另一端线程并行更新。 [源码](../../src/collectives/device/prims_simple.h#L156) |
| `connStepCache` | `uint64_t` | 等待线程最近一次从 *connStepPtr 读回的数值；while 循环用它比较目标步号。 [源码](../../src/collectives/device/prims_simple.h#L161) |
| `dstIx` | `intptr_t` | 接收目标用户数组内的位置，按元素计，直达目标分支会使用。 [源码](../../src/collectives/device/prims_simple.h#L318) |
| `remoteIx` | `intptr_t` | 从对端直接取或写用户缓冲时使用的元素索引。 [源码](../../src/collectives/device/prims_simple.h#L318) |
| `offset` | `int` | 该原语在本次工作内部已经推进过的元素数，参与地址加法。 [源码](../../src/collectives/device/prims_simple.h#L318) |
| `nelts` | `int` | 本次准备处理多少个元素，乘 sizeof(T) 后写入网络发送长度槽。 [源码](../../src/collectives/device/prims_simple.h#L318) |
| `ptrs` | `void **` | 当前角色选择的指针列表；发送等待选 dsts，接收等待选 srcs，并把这一片的地址写入列表。 [源码](../../src/collectives/device/prims_simple.h#L363) |
| `sliceSize` | `int` | 当前小片的元素数，先从每步容量与步数算初值，再按本次 nelem 调整和截断。 [源码](../../src/collectives/device/prims_simple.h#L577) |

**`struct ncclShmemGroup`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclShmemGroup` | 一个 GPU block 内一组线程用来交接指针的共享结构。 [collectives/device/common.h](../../src/collectives/device/common.h#L319) |
| `recvConns` | `ncclConnInfo *[NCCL_MAX_DIRECT_ARITY]` | loadRecvConn() 存本组所选的设备 ncclConnInfo 地址，随后可更新这些连接的 step。 |
| `sendConns` | `ncclConnInfo *[NCCL_MAX_DIRECT_ARITY]` | loadSendConn() 存对应发送连接地址，位置由本方向的 peer 序号决定。 |
| `srcs` | `void*[NCCL_MAX_DIRECT_ARITY+1]` | 本片数据的源指针列表，可能包含中转槽、远端直接映射地址或本地输入。 |
| `dsts` | `void*[NCCL_MAX_DIRECT_ARITY+1]` | 本片数据的目标指针列表，指向用户输出、远端输出或发送中转槽。 |
| `totalSendSize` | `int[NCCL_MAX_SLICE_PER_CHUNK]` | scatter/gather 逐片累计本轮发送元素数，发布时据实际有无数据执行必要的内存顺序操作。 |

**`struct ncclShmemData`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclShmemData` | 当前 GPU block 共用的工作记录。 [collectives/device/common.h](../../src/collectives/device/common.h#L352) |
| `ll128warp` | `uint64_t[NCCL_LL128_MAX_NTHREADS/WARP_SIZE][NCCL_LL128_SHMEM_ELEMS_PER_THREAD*WARP_SIZE]` | LL128 原语需要的按 warp 分组的临时数组，与下面的 groups 共享同一段存储。 |
| `groups` | `struct ncclShmemGroup[NCCL_MAX_GROUPS]` | Simple 原语按 group 取得各线程组的指针列表和连接记录。 |
| `redOpArgs` | `uint64_t[NCCL_MAX_DIRECT_ARITY+1]` | 各输入使用的归约参数；本地参数在第 0 项，需要的远端参数按 peer 再向后放。 |
| `comm` | `struct ncclDevComm` | 当前 block 从设备通信组拷来的描述，查 buffSizes、rank 或退出标志时使用。 |
| `channel` | `struct ncclChannel` | 当前 block 使用的 channel 描述，内部 devPeers 指向设备连接表。 |
| `pad` | `uint64_t` | 尺寸补位，使后面的 work 满足 16 字节对齐检查。 |
| `work` | `struct ncclWork` | 当前要执行的工作描述，从工作队列或内联工作复制到块内共享区。 |

**`struct ncclDevComm`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclDevComm` | 设备 kernel 使用的最小通信组描述。 [include/devcomm.h](../../src/include/devcomm.h#L972) |
| `rank` | `int` | 本 rank 的编号。算法按它定位自己的角色和数据位置。 |
| `nRanks` | `int` | 通信组 rank 总数。CollNet 用这个值作为网络连接的附加 peer 下标。 |
| `buffSizes` | `int[NCCL_NUM_PROTOCOLS]` | 每个协议预留的整区字节数。Simple 用这里的容量除以 NCCL_STEPS 和元素宽度来算槽距离。 |
| `abortFlag` | `volatile uint32_t *` | GPU 与 Host 共享的退出标志地址，设备等待循环可检查它以停止等待。 |
| `channels` | `struct ncclChannel*` | 设备通道数组。启动的 block 根据 blockIdx.x 选通道描述。 |

**`struct ncclWork`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclWork` | 一份 GPU 工作槽。同一 union 的类型由 header.type 指示。 [include/devcomm.h](../../src/include/devcomm.h#L832) |
| `pad` | `char[NCCL_WORK_SIZE]` | 用 512 字节占位规定工作槽大小，便于按固定间距索引。 |
| `header` | `struct ncclWorkElemHeader` | 各工作视图共同的头部，用它选函数和工作项类型。 |
| `elems` | `struct ncclWorkElem[NCCL_MAX_WORK_ELEMENTS]` | 普通集合操作视图，里面是 ncclWorkElem。 |
| `p2pElems` | `struct ncclWorkElemP2p[NCCL_MAX_WORK_ELEMENTS_P2P]` | ncclSend/ncclRecv 工作视图，里面各项携带 peer、buff 等参数。 |
| `regElems` | `struct ncclWorkElemReg[NCCL_MAX_WORK_ELEMENTS_REG]` | 使用导入用户缓冲的集合工作视图，带对端直接访问地址。 |

**`struct ncclWorkElemReg`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclWorkElemReg` | 普通集合工作加上已映射到当前进程的对端缓冲指针。 [include/devcomm.h](../../src/include/devcomm.h#L781) |
| `elem` | `struct ncclWorkElem` | 先是普通集合的工作字段，CUDA kernel 可照常读 count、rank 等信息。 |
| `dnInputs` | `void*[NCCL_MAX_DIRECT_ARITY+1]` | 下行端输入缓冲的可用映射地址，用于需要从这些输入直接读的归约路径。 |
| `dnOutputs` | `void*[NCCL_MAX_DIRECT_ARITY+1]` | 下行端输出缓冲地址，直达写可以直接写到对方输出。 |
| `upOutputs` | `void*[NCCL_MAX_DIRECT_ARITY+1]` | 上行端输出映射地址，直接拉取上游数据的路径可使用。 |

**`struct ncclRing`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclRing` | 设备 Broadcast 用这个结构选择上一跳、下一跳和当前 rank 的角色。 [include/devcomm.h](../../src/include/devcomm.h#L441) |
| `prev` | `int` | 环中上一跳的 rank，原语借它找 recv 的 peer。 |
| `next` | `int` | 环中下一跳的 rank，原语借它找 send 的 peer。 |
| `userRanks` | `int*` | Host 侧环顺序数组，以本 rank 为起点，后面是沿环会遇到的 rank。 |
| `devUserRanks` | `int*` | 同一顺序的 GPU 数组地址。Broadcast 用 [0] 识别本 rank、[1] 识别下一跳。 |
| `index` | `int` | 本 rank 在环上的逻辑位置，例如用于需要按环顺序分块的算法。 |

**`struct ncclTree`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclTree` | 普通 Tree 算法按这份关系寻找父节点和子节点。 [include/devcomm.h](../../src/include/devcomm.h#L486) |
| `depth` | `int` | 树路径深度的记录，可供拓扑与调度估算阶段使用。 |
| `up` | `int` | 父节点 rank，设备集合原语使用它选上行边。 |
| `down` | `int[NCCL_MAX_TREE_ARITY]` | 子节点 rank 数组，设备原语由此确定需收发的下行边。 |

**`struct ncclWorkElemP2p`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclWorkElemP2p` | ncclSend/ncclRecv 的设备工作项。这里的 P2p 指操作类型，实际 transport 可为 P2P、SHM 或 NET。 [include/devcomm.h](../../src/include/devcomm.h#L737) |
| `header` | `struct ncclWorkElemHeader` | 工作种类和设备函数入口，kernel 看到类型后解释下方各成员。 |
| `peer` | `int32_t` | 这次 Send/Recv 的对端 rank，GPU 用于定位 peer 的 connector。 |
| `buff` | `void*` | 用户缓冲地址。发送时作为输入，接收时作为输出。 |
| `count` | `size_t` | 该 Send/Recv 工作项的数量。由入队代码按本项的数据分段填写，设备 SendRecv 将工作缓冲视为字节序列。 |
| `chunkSize` | `int` | 给 SendRecv 设备逻辑的分片大小，按字节使用。 |
| `ngroups` | `uint8_t` | 同一工作里的线程组数。设备代码据此找本组的工作描述。 |
| `warpStart` | `uint8_t` | 当前组在 block 中的起始 warp 下标。 |
| `nWarps` | `uint8_t` | 当前组分到的 warp 数，据此确定其中有多少线程参与。 |
| `subType` | `enum ncclWorkElemSubType` | 标明当前项是 Send、Recv 或空项，设备代码据此挑分支。 |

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

给 B 的接收分配一个示例基址 `0x20000000`。加上控制区、LL、LL128 的总大小 `0x531000`，得到 `conn.buffs[SIMPLE]=0x20531000`。再加槽 2 的 `0x100000`，本片地址是 `0x20631000`。同进程直接地址的例子里，两边可看到同一个值；跨进程时两边会以各自的映射基址加同样的偏移。

本例 `chunkSize=524,288/4=131,072` 个元素，`loopSize=1×131,072` 个元素，所以只做一轮。上面的 `offset=0` 是相对 **API 用户指针**，连接槽 2 的偏移是相对 **Simple 协议区**，两者分别加在不同地址上。

<details>
<summary>看 Broadcast 算例的局部变量、类型和单位</summary>

**Ring Broadcast 把用户数组分成当前片时的局部变量**。下面的位置、长度以元素计。等拿到实际 nelem，才用 sizeof(T) 换算字节。

| 变量与所在函数 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `ncclKernel() 的 bid` | `int` | 来自 `blockIdx.x`，本例为 0，用来取设备通道。下表 `runRing()` 的 `bid` 则来自工作项。 [源码](../../src/collectives/device/common.h#L543) |
| `genericOp() 的 srcIx` | `intptr_t` | 源用户数组里的元素下标，工作组把它加到本地输入地址。 [源码](../../src/collectives/device/prims_simple.h#L542) |
| `genericOp() 的 nelem` | `int` | 本次原语最多处理多少元素。再按剩余元素截取 `sliceSize`。 [源码](../../src/collectives/device/prims_simple.h#L542) |
| `SlicePerChunk` | `int（模板参数）` | 每个 chunk 有几片，本例为 1。 [源码](../../src/collectives/device/prims_simple.h#L12) |
| `StepPerSlice` | `int（模板参数）` | 每片推进几步，本例为 1。 [源码](../../src/collectives/device/prims_simple.h#L12) |

| 变量与所在函数 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `tid` | `const int` | CUDA 线程编号，由 threadIdx.x 初始化，交给原语构造。 [源码](../../src/collectives/device/broadcast.h#L86) |
| `nthreads` | `const int` | 工作项 header 给的是 warp 数，这里乘 WARP_SIZE 得到线程个数。 [源码](../../src/collectives/device/broadcast.h#L91) |
| `bid` | `const int` | 本通道在这项工作的逻辑分片编号。例子是 0，决定通道取哪个编号的切片。 [源码](../../src/collectives/device/broadcast.h#L96) |
| `nChannels` | `const int` | 本项工作使用的通道数，算本轮总覆盖的元素数时使用。 [源码](../../src/collectives/device/broadcast.h#L101) |
| `chunkSize` | `const ssize_t` | 协议容量经 sizeof(T) 转成元素，再结合每块步数得到。类型是有符号的 ssize_t。 [源码](../../src/collectives/device/broadcast.h#L112) |
| `minChunkSizeLL128` | `const ssize_t` | LL128 分片的粒度下限，由线程数乘一个粒度可容纳的元素数得到。 [源码](../../src/collectives/device/broadcast.h#L117) |
| `loopSize` | `const ssize_t` | 一次循环各通道覆盖的总元素数，即 nChannels*chunkSize。 [源码](../../src/collectives/device/broadcast.h#L122) |
| `size` | `const ssize_t` | 从工作项 args->count 读入的本次总元素数。 [源码](../../src/collectives/device/broadcast.h#L127) |
| `gridOffset` | `ssize_t` | 当前循环处理范围在用户数组中的起始元素，从 0 开始，每轮增加 loopSize。 [源码](../../src/collectives/device/broadcast.h#L166) |
| `realChunkSize` | `ssize_t` | 当前循环实际给一个通道的分片跨度，由剩余数据量及协议对齐规则计算。 [源码](../../src/collectives/device/broadcast.h#L171) |
| `offset` | `ssize_t` | 本通道这片在用户数组里的起点，等于 gridOffset 加 bid*realChunkSize。 [源码](../../src/collectives/device/broadcast.h#L186) |
| `nelem` | `int` | 本片真正处理的元素个数，取分片跨度与剩余个数较小者，后续传给 send()/recv()。 [源码](../../src/collectives/device/broadcast.h#L191) |

</details>

<a name="p2p-exchange"></a>
**用户缓冲直达放到这里再对照。** `setDataPtrs()` 在允许直达的分支使用 `ptrExchange` 交接用户地址。直接写用户输出时由 B 发布输出地址，A 从对应字段读取。直接拉取 A 的输入做归约时，`redOpArgExchange` 还让 A 交给 B 对应的标量。

实际交换分别使用 [设备连接成员表](#typed-conn-info) 里的 `void** ptrExchange` 和 `uint64_t* redOpArgExchange`。发送端由 `resources->devMem` 取两处交换槽地址，接收端从 `remDevMem` 取同一发送块上的槽。下面的表对应交换过程中的局部指针。

<details>
<summary>看直达交换的指针类型与赋值</summary>

**Simple 直达交换时的临时指针**。这些指针用来找到交换槽。登记地址和运行时写入槽里的值是两层。

| 变量与所在函数 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `inputBuf` | `void const *` | 设备用户输入基址。从发送侧直接读输入的路径将它转换为 T* 后发布。 [源码](../../src/collectives/device/prims_simple.h#L1460) |
| `outputBuf` | `void *` | 设备用户输出基址。接收侧提供直达写目标时将它用于设置 directBuff。 [源码](../../src/collectives/device/prims_simple.h#L1460) |
| `redOpArg` | `uint64_t` | 本次要用或交换的归约参数位模式。交换时拆成低和高 32 位。 [源码](../../src/collectives/device/prims_simple.h#L1460) |
| `e` | `struct ncclWorkElemReg*` | 带映射地址的设备工作项。若 regUsed 有效，从该对象选择已映射的对端地址。 [源码](../../src/collectives/device/prims_simple.h#L1460) |
| `recvProvider` | `bool` | 直达写时本接收线程负责提供输出指针，写到 slot 所在的交换槽。 [源码](../../src/collectives/device/prims_simple.h#L1470) |
| `sendAcceptor` | `bool` | 直达写时发送等待线程负责从 slot 取 B 的输出地址。 [源码](../../src/collectives/device/prims_simple.h#L1475) |
| `sendProvider` | `bool` | 直达读时本发送线程负责提供被读取的地址，还可发布归约标量。 [源码](../../src/collectives/device/prims_simple.h#L1480) |
| `recvAcceptor` | `bool` | 直达读时本接收线程负责取得对端可读的地址及需要的标量。 [源码](../../src/collectives/device/prims_simple.h#L1485) |
| `regUsed` | `int` | 从带注册结果的工作项读出。非零时用映射后的地址数组获得当前进程能访问的实际地址。 [源码](../../src/collectives/device/prims_simple.h#L1490) |
| `slot` | `void *volatile *` | 交换槽的地址。解一次引用得到一个会被另一端更新的 void* 值。 [源码](../../src/collectives/device/prims_simple.h#L1502) |
| `ptr` | `void *` | 本线程从 *slot 读到的编码指针值，通过它或工作项内的映射计算 directBuff。 [源码](../../src/collectives/device/prims_simple.h#L1526) |
| `argSlot0` | `volatile uint64_t*` | 直达读的第一槽地址，发送端写入带就绪位的标量低 32 位。 [源码](../../src/collectives/device/prims_simple.h#L1550) |
| `argSlot1` | `volatile uint64_t*` | 第二槽地址，等于第一槽对应的基址加一个 uint64_t，存带就绪位的高 32 位。 [源码](../../src/collectives/device/prims_simple.h#L1555) |

</details>

<details>
<summary>P2P Read、跨进程映射和用户缓冲直达</summary>

#### P2P Write 与 P2P Read 的指针差别

下面以无中间 rank 且经过协议缓冲为例。`resources->devMem+1` 使用结构体指针运算，跨过 4 KiB 的控制区再转成字节指针。连续协议段按 LL、LL128、Simple 顺序摆放，Read 的接收块没有 Simple 段。

| 字段 | A 端 `send->conn` | B 端 `recv->conn` |
| --- | --- | --- |
| `buffs[LL/LL128]` | 对端 `remDevMem+1` 起按协议累加 | 本端 `resources->devMem+1` 起按协议累加 |
| `buffs[Simple]`，Write | B 的接收块中，在 LL 和 LL128 后面 | B 的同一个接收块 |
| `buffs[Simple]`，Read | A 的 `resources->devMem+1` | 对端发送块 `remDevMem+1` |
| `tail` | `&remDevMem->tail` | `&resources->devMem->tail` |
| `head / ptrExchange / redOpArgExchange` | 来自本端发送控制区 | 来自对端发送控制区的映射 |

源码：[Send Connect](../../src/transport/p2p.cc#L733) · [Recv Connect](../../src/transport/p2p.cc#L813)

#### P2P 初始化、映射和资源生命周期

##### 展开源码顺序 · setup、CUDA IPC、devMem、remDevMem 和释放

1. `p2pCanConnect()` 先检查 `hostHash`、`shmDev`，再查拓扑和 CUDA peer access。`p2pGetInfo()` 返回 `useRead` 与 `intermediateRank`。拓扑对 `PATH_NVL` 且两端 compute capability 均为 80 的路径默认选择 Read，`NCCL_P2P_READ_ENABLE` 可覆盖。`graph && connIndex == 1` 时，setup 两端将 `info->read` 设为 0。
2. `p2pSendSetup()` 把一份 `p2pSendResources` 挂在 `send->transportResources`。基础 `sendSize = sizeof(ncclSendMem)`，仅 Read 模式追加 `buffSizes[NCCL_PROTO_SIMPLE]`。`p2pRecvSetup()` 同样创建 `p2pRecvResources`，从 `sizeof(ncclRecvMem)` 起累加协议容量，Read 时排除 Simple。两端都用 `ALIGN_SIZE(size, CUDA_IPC_MIN)` 向上对齐到 **2 MiB**。
3. `info->rank` 为当前 connector 所在 rank，存在 `intermediateRank` 时改为中间 GPU 所在 rank。`ncclProxyConnect(..., TRANSPORT_P2P, 方向, info->rank, ...)` 把 Setup 请求和字节数交给相应 Proxy。`p2pProxySetup()` 调 `ncclCudaCalloc()`，内部分配 `cudaMalloc` 并清零；`p2pBuff.directPtr` 返回分配地址、`p2pBuff.devIpc` 保存 `cudaIpcGetMemHandle()` 的结果，Proxy 的 `connection->transportResources` 保存所有者地址以供释放。
4. `p2pMap()` 把 setup 得到的本端资源映射到 `resources->devMem`。`connect()` 再拿对端 `p2pConnectInfo`，将对端资源映射为本进程的 `remDevMem`。同进程时异卡先 `cudaDeviceEnablePeerAccess()`，随后使用 `directPtr`。跨进程时用 `cudaIpcOpenMemHandle(..., cudaIpcMemLazyEnablePeerAccess)`，得到当前进程有效的 device 指针及待关闭的 IPC 映射。间接 P2P 走同一个映射逻辑，分配位置由 `info->rank` 决定，可以在第三张卡上。P2P 回调表没有 `proxyProgress`，建链时由 Proxy 申请显存，数据阶段由 GPU 原语推进。

**这里的 P2P 是一种 transport。** 例如 Ring AllReduce 同机的一条边也可以使用它。用户调用 `ncclSend()/ncclRecv()` 时，这条边能否使用 P2P transport 仍由建链判断，也可能走 SHM 或 NET。

源码：[能力检查](../../src/transport/p2p.cc#L227) · [拓扑默认 Read 条件](../../src/graph/paths.cc#L1030) · [选择 Read 与地址映射](../../src/transport/p2p.cc#L370) · [Send Setup](../../src/transport/p2p.cc#L513) · [Recv Setup](../../src/transport/p2p.cc#L637) · [分配与 IPC 导出](../../src/transport/p2p.cc#L961) · [CUDA 分配助手](../../src/include/alloc.h#L212)

例如把 A 的发送块基址写成 `sendBaseOnA`，把 B 的同一块映射写成 `sendBaseSeenByB`。`p2pSendConnect()` 在 A 端赋 `conn.head = &resources->devMem->head`，`p2pRecvConnect()` 在 B 端赋 `conn.head = &remDevMem->head`。这两个视图来自同一发送块，跨进程时虚拟地址可以不同。B 写 `*conn.head`，A 能从自己的视图读到同一存储位置的值。

释放时 connector 的 `p2pSendFree/p2pRecvFree` 关闭其打开的 IPC 映射，`p2pProxyFree` 在分配侧释放原始显存。

源码：[Send Connect](../../src/transport/p2p.cc#L733) · [Recv Connect](../../src/transport/p2p.cc#L813) · [释放回调](../../src/transport/p2p.cc#L879) · [用户缓冲注册](../../src/enqueue.cc#L1774) · [Simple 的地址选择](../../src/collectives/device/prims_simple.h#L354)

#### 进阶 · 用户缓冲直达和标量交换

##### 展开 ptrExchange、redOpArgExchange 与 directBuff 的读写握手

在 [P2P 的中转例子](#p2p-simple-code)里，`buffs[SIMPLE]` 指向 NCCL 协议区。Simple 原语有些调用还可以选择 **直接读写用户缓冲**。建链时分配协议区的公式仍由 `info->read` 决定。运行时能否绕过这片协议区，再由原语模板 `Direct`、调用方是否请求 direct、`conn.direct`、`regUsed`、`connIndex` 等决定。`loadRecvConn()/loadSendConn()` 先设置 `DirectRead/DirectWrite` 角色标志，`setDataPtrs()` 处理交换，`waitPeer()` 再选择实际地址。带 `offsFifo` 的路径优先用共享池槽位。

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

</details>

<a name="shm"></a>
## 3. SHM：两张 GPU 访问同一段主机共享内存

<a name="shm-member-reference"></a>
### 3.1 先认识 SHM 的结构体和变量

与 P2P 一样，A 把数据写到 B 的中转位置，B 从该位置读。这里的位置由两个进程分别映射到可供 GPU 访问的地址。

<a name="typed-shm-fields"></a>
#### SHM 结构体的成员表

**`struct shmConnectInfo`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct shmConnectInfo` | 发送给对端的路径后缀与长度。两边各自创建本方向的段。 [transport/shm.cc](../../src/transport/shm.cc#L14) |
| `shmName` | `char[7]` | 7 个 char 的文件名后缀数组。connect 用它拼出 /dev/shm/nccl-... 并打开同一个文件。 |
| `shmSize` | `int` | 本段申请的字节数。对端拿它作为 remShmSize，按同样长度创建自己的映射。 |

**`struct shmSendResources`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct shmSendResources` | 本方向的 CPU 映射和 GPU 映射保存在同一份资源对象里。 [transport/shm.cc](../../src/transport/shm.cc#L30) |
| `remShmSize` | `int` | connect 从对端的 shmConnectInfo 取出的字节数，打开和释放对端映射都用它。 本例 A 导入 B 的 9,637,888 B。 |
| `remHostMem` | `struct ncclRecvMem*` | B 的接收段在本进程中的 CPU 地址，用于管理远端段的主机映射。 |
| `devRemHostMem` | `struct ncclRecvMem*` | 同一个远端段的 GPU 可用映射，本地 GPU 从这里访问 tail、写对端协议区。 |
| `shmSize` | `int` | setup 算出的本地共享段字节数，创建和释放自有映射都用它。 本例 A 申请 4,096 B。 |
| `hostMem` | `struct ncclSendMem*` | A 的发送段的 CPU 地址，用于注册和销毁映射。 |
| `devHostMem` | `struct ncclSendMem*` | A 的发送段的 GPU 可用地址，本地 GPU 从这里访问 head。 |

**`struct shmRecvResources`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct shmRecvResources` | 本方向的 CPU 映射和 GPU 映射保存在同一份资源对象里。 [transport/shm.cc](../../src/transport/shm.cc#L61) |
| `remShmSize` | `int` | connect 从对端的 shmConnectInfo 取出的字节数，打开和释放对端映射都用它。 本例 B 导入 A 的 4,096 B。 |
| `remHostMem` | `struct ncclSendMem*` | A 的发送段在本进程中的 CPU 地址，用于管理远端段的主机映射。 |
| `devRemHostMem` | `struct ncclSendMem*` | 同一个远端段的 GPU 可用映射，本地 GPU 从这里更新 A 的 head。 |
| `shmSize` | `int` | setup 算出的本地共享段字节数，创建和释放自有映射都用它。 本例 B 申请 9,637,888 B。 |
| `hostMem` | `struct ncclRecvMem*` | B 的接收段的 CPU 地址，用于注册和销毁映射。 |
| `devHostMem` | `struct ncclRecvMem*` | B 的接收段的 GPU 可用地址，本地 GPU 从这里访问 tail 和三个协议区。 |

<details>
<summary>逐变量看 SHM 申请和两种映射地址</summary>

**SHM 申请、打开和划分数据区用到的变量**。注意 shmSize 从共享段起点计，offset 从协议数据区起点计。

| 变量与所在函数 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `shmPath` | `char[PATH_MAX]` | 发送 Setup 把路径数组交给 ncclShmOpen() 生成文件名，保存后缀到 info->shmName。 [源码](../../src/transport/shm.cc#L207) |
| `shmSize` | `int` | 接收 Setup 里先取 sizeof(ncclRecvMem)，再加各协议容量；保存到 info 和 resources 并传给申请函数。 [源码](../../src/transport/shm.cc#L285) |
| `info` | `struct shmConnectInfo*` | 发送 Connect 读取对端记录。用 shmName 拼路径，用 shmSize 决定打开的映射长度。 [源码](../../src/transport/shm.cc#L339) |
| `resources` | `struct shmSendResources*` | Host 发送 connector 先前分配的资源记录，里面已有 A 的共享段地址。 [源码](../../src/transport/shm.cc#L344) |
| `offset` | `int` | 发送 Connect 划分 B 接收段的协议区时用的字节偏移。初始 0，放好一个协议后加 buffSizes[p]。 [源码](../../src/transport/shm.cc#L363) |
| `p` | `int` | 按协议顺序索引 conn.buffs[p] 与 comm->buffSizes[p]。 [源码](../../src/transport/shm.cc#L368) |
| `resources` | `struct shmRecvResources*` | 接收 Connect 取出自己创建 B 段时保存的记录，再补上打开的 A 段地址。 [源码](../../src/transport/shm.cc#L416) |
| `offset` | `int` | 接收 Connect 自己的字节游标，按同样规则逐协议计算，所以 B 与 A 指向同一批共享页位置。 [源码](../../src/transport/shm.cc#L439) |

**ncclShmOpen() 的参数为什么有 void****。Host 需要通过参数返回两个映射地址。传进去的是存放地址的变量所在位置。

| 变量与所在函数 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `shmPath` | `char*` | 可读写的路径缓冲地址。创建时可生成路径，打开时读取指定名称。 [源码](../../src/misc/shmutils.cc#L180) |
| `shmSize` | `const int` | 要创建或映射的字节长度，本函数按值接收。 [源码](../../src/misc/shmutils.cc#L180) |
| `shmPtr` | `void**` | CPU 地址的输出位置，成功后执行 *shmPtr=ptr。 [源码](../../src/misc/shmutils.cc#L180) |
| `devShmPtr` | `void**` | GPU 地址的输出位置，非空时让 cudaHostGetDevicePointer() 写入这个位置。 [源码](../../src/misc/shmutils.cc#L180) |
| `create` | `int` | 1 走创建和设置长度；0 打开已存在的段再映射。 [源码](../../src/misc/shmutils.cc#L180) |
| `fd` | `int` | 打开共享文件时取得的文件描述符，映射完成后由准备函数关闭。 [源码](../../src/misc/shmutils.cc#L185) |
| `ptr` | `void*` | mmap 得到的主机指针，由 ncclShmSetup() 通过 &ptr 回填，后续要注册这段内存。 [源码](../../src/misc/shmutils.cc#L190) |
| `res` | `ncclResult_t` | 保存 NCCL 操作状态。出错路径用它返回创建、映射或注册阶段的失败结果。 [源码](../../src/misc/shmutils.cc#L195) |

</details>

### 3.2 函数怎样申请和注册，大小怎么算

1. `shmSendSetup()` 令 `shmSize=sizeof(ncclSendMem)=4,096 B`。`shmRecvSetup()` 从 `sizeof(ncclRecvMem)` 起，加三个 `comm->buffSizes[p]`。所以 B 为 `4,096+524,288+4,915,200+4,194,304=9,637,888 B`。
2. 两侧各调一次 `ncclShmOpen(..., create=1)`。该函数创建共享文件、用 `ftruncate()` 设置大小、用 `mmap(..., MAP_SHARED)` 得到 CPU 能访问的地址，再调用 `cudaHostRegister(..., cudaHostRegisterMapped)` 和 `cudaHostGetDevicePointer()` 得到 GPU 地址。
3. 这条方向一共创建两个共享段，请求长度合计 `4,096+9,637,888=9,641,984 B`。对端打开同一文件时再建立自己的映射。此处把 `shmSize` 直接传给共享内存函数，P2P 中的 2 MiB 对齐步骤属于另一条路径。

SHM 建链只传文件名后缀和大小。两端合计创建 **两份**共享段；④ 打开的是对方现有的文件。接下来 A 的 `devRemHostMem` 与 B 的 `devHostMem` 指向同一 B 段。反过来，B 的 `devRemHostMem` 与 A 的 `devHostMem` 对应同一 A 段。

~~~mermaid
sequenceDiagram
  participant A as A 的 Host
  participant S as 两个 /dev/shm 段
  participant B as B 的 Host
  A->>S: ① shmSendSetup 创建 A 段 4,096 B
  B->>S: ① shmRecvSetup 创建 B 段 9,637,888 B
  A->>A: ② mmap 得 hostMem，CUDA 注册后得 devHostMem
  B->>B: ② mmap 得 hostMem，CUDA 注册后得 devHostMem
  A-->>B: ③ bootstrap 发 A 段的文件名后缀与大小
  B-->>A: ③ bootstrap 发 B 段的文件名后缀与大小
  A->>S: ④ shmSendConnect 打开 B 段，create = 0
  B->>S: ④ shmRecvConnect 打开 A 段，create = 0
  A->>A: ⑤ 远端两种映射写入 remHostMem 和 devRemHostMem
  B->>B: ⑤ 远端两种映射写入 remHostMem 和 devRemHostMem
  A->>A: ⑥ 写 send.conn，再复制到设备发送项
  B->>B: ⑥ 写 recv.conn，再复制到设备接收项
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

<a name="shm-runtime"></a>
图中 A 的 `devRemHostMem` 和 B 的 `devHostMem` 可以是不同地址。步骤 ② 与 ⑥ 各自从本进程的 GPU 映射加上相同字节偏移，所以实际访问的是同一份主机页。

~~~mermaid
sequenceDiagram
  participant A as GPU A
  participant H as A 的主机段 · head
  participant M as B 的主机段 · tail 和 Simple
  participant B as GPU B
  A->>H: ① 读本端 devHostMem 的 head = 2，允许写
  A->>A: ② 按 devRemHostMem 算 B 段内偏移 6,492,160 B
  A->>M: ③ 写槽 2 的 1,024 B
  A->>M: ④ 写完后更新 B 段的 tail = 3
  B->>M: ⑤ 从自己的 devHostMem 检查 tail ≥ 3
  B->>M: ⑥ 用 B 的 devHostMem 加同一偏移读共享页
  B->>B: ⑦ 搬到 B 的 GPU 用户输出
  B->>H: ⑧ 通过 B 的 devRemHostMem 写 A 段 head = 3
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

对端打开并建立映射后，Connect 会 `ncclShmUnlink()` 删除共享文件的名字。已建立的映射仍可继续使用，释放时用对应长度调用 `ncclShmClose()`。源码：[发送端打开并 unlink](../../src/transport/shm.cc#L333) · [接收端打开并 unlink](../../src/transport/shm.cc#L410) · [关闭映射](../../src/misc/shmutils.cc#L258)。

<a name="net"></a>
## 4. NET：两台机器各有一个本地中转区

<a name="net-member-reference"></a>
### 4.1 先认识 NET 的结构体和变量

这里有两个阶段。先让 GPU 能在**本机**写或读一块内存，再让 **CPU Proxy**（NCCL 推进网络收发的线程）把本机的一片交给网络后端。A 与 B 的本地缓冲各自独立。下面的 `useGdr` 表示是否使用 GPUDirect RDMA。为真时，支持它的网络设备可以把对应协议区的显存地址直接作为收发地址；为假时，对应协议区使用映射的主机内存。

<a name="typed-net-fields"></a>
#### NET 结构体的成员表

**`struct setupReq`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct setupReq` | NET Host Setup 填值后，将这一份记录作为 Proxy Setup 的请求。 [transport/net.cc](../../src/transport/net.cc#L449) |
| `rank` | `int` | 要建立连接的本端 NCCL rank。发送进度代码也用它当网络请求的 tag。 |
| `localRank` | `int` | 本端机内 rank 编号。Proxy 用它找到本地 peer 的共享缓冲区状态。 |
| `remoteRank` | `int` | 远端 NCCL rank。接收进度把它作为期望的发送 tag。 |
| `shared` | `int` | 该连接是否使用共享池，由 graph 与 NCCL_NET_SHARED_BUFFERS 参数决定。Proxy 将该值传进 map。 |
| `netDev` | `int` | 拓扑选择的网络设备编号，后续 listen 和 connect 使用对应的网卡逻辑设备。 |
| `useGdr` | `int` | 传输的数据区可否放显存。Proxy 用它选择 host/device bank 和注册的地址类型。 |
| `channelId` | `int` | 本连接属于哪个通道。共享池按此编号切出该通道的槽区。 |
| `connIndex` | `int` | 该方向的连接下标，标识同一个 peer 的不同用途连接。 |

**`struct connectMapMem`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct connectMapMem` | NET 已分配内存中的一块，可以是主机段、设备段或共享池。 [transport/net.cc](../../src/transport/net.cc#L122) |
| `gpuPtr` | `char*` | GPU 可用的基址。Host connect 加上协议或控制区的偏移后填进 ncclConnInfo。 |
| `cpuPtr` | `char*` | 供 Host/Proxy 侧解析的基址。分配的是设备区时，它可能保存交给后端注册的显存地址。 |
| `size` | `int` | 该段的申请长度，以字节计。共享数据池注册时可直接使用整段 size。 |
| `shmPath` | `char[PATH_MAX]` | union 的主机共享文件路径视图。跨进程 Proxy 的另一端用此路径导入主机映射。 |
| `ipc` | `cudaIpcMemHandle_t` | union 的显存 IPC 句柄视图。需要跨进程访问设备段时用它打开相应显存映射。 |

**`struct connectMap`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct connectMap` | Proxy Connect 用一张表描述分配好的内存布局，Host 接到表后解析出 GPU 地址。 [transport/net.cc](../../src/transport/net.cc#L156) |
| `sameProcess` | `int` | 客户端与 Proxy 是否同进程。跨进程时，客户端需要按 map 里的共享路径或 CUDA IPC 信息导入内存。 |
| `shared` | `int` | 标志数据区是否共享。NET 如果为 1，Host 把 offsFifo 接起来，GPU 每步从该数组取真实字节偏移。 |
| `cudaDev` | `int` | Proxy 所在的 CUDA 设备编号，用来判断是否要启用访问其他 CUDA 设备的能力。 |
| `mems` | `struct connectMapMem[NCCL_NET_MAP_MEMS]` | 每个编号的内存块描述，保存该块地址与字节数；按 offsets 的高位选它。 |
| `offsets.sendMem` | `uint32_t` | offsets 中的打包字段，指定发送控制头所在块与块内字节偏移。 |
| `offsets.recvMem` | `uint32_t` | offsets 中的打包字段，指定接收控制头所在块与块内字节偏移。 |
| `offsets.buffs` | `uint32_t[NCCL_NUM_PROTOCOLS]` | offsets 中每个协议一个打包字段，告诉 GET_POINTER 从哪一块的哪一个字节开始。 |
| `offsets` | `struct（匿名聚合）` | 把 sendMem、recvMem、buffs 组织成一组值。ADD_POINTER 写入，GET_POINTER 解出地址。 NET 编码的 bit 31 表示共享、bit 30 表示设备内存、bit 29 表示有效，低 29 位为块内字节偏移。CollNet 也用这种地址编码。 |

<details>
<summary>逐成员看 NET 发送资源、接收资源和共享池</summary>

**`struct sendResources`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct sendResources` | NET Proxy 持有的发送方向资源。 [transport/net.cc](../../src/transport/net.cc#L203) |
| `map` | `struct connectMap` | 直接内嵌的内存布局。Proxy Connect 创建分配后写入，Host Connect 从响应取得它。 |
| `netSendComm` | `void*` | 网络后端 connect 后返回的发送连接对象，供 regMr、isend 和 closeSend 使用。 |
| `sendMem` | `struct ncclSendMem*` | Proxy 解出发送控制头的地址，从中访问 head，给本端 GPU 通知进度或收回消费完成的槽。 |
| `recvMem` | `struct ncclRecvMem*` | Proxy 解出接收控制头的地址，通过它访问 tail、sizesFifo 或 offsFifo。 |
| `rank` | `int` | 从 setupReq.rank 复制的本端 rank。作为发送 tag，也用于判断客户端与 Proxy 是否同进程。 |
| `localRank` | `int` | 从 setupReq.localRank 复制的机内编号。选共享池状态及本 channel 的 Proxy 队列。 |
| `remoteRank` | `int` | 保留 setupReq.remoteRank 中的对端编号；接收方向将它填在 irecv 的 tags 数组中。 |
| `netDev` | `int` | 实际连接选用的网卡逻辑设备索引，建立连接和后端属性查询使用。 |
| `useGdr` | `int` | 从 setupReq 取得的 GPUDirect 开关，决定数据区使用显存还是主机映射内存。 |
| `maxRecvs` | `int` | 从后端网络设备属性取得。一条后端连接能在一次接收请求里一起提交多少个目标。 |
| `gdcSync` | `uint64_t*` | 可选的 GDRCopy 同步地址。发送方向可经它发布 head，接收方向可经它发布 tail。 |
| `gdrDesc` | `void*` | GDRCopy 分配返回的描述句柄，释放同步或 flush 分配时用它。 |
| `shared` | `int` | 是否使用共用数据区。从 Setup 请求复制，决定建立独占 buffer 或取得共享池。 |
| `channelId` | `int` | 建立连接时的通道编号，索引本方向 Proxy 任务队列和共享池位置。 |
| `connIndex` | `int` | 连接方向数组下标。NET 用它区分同一 peer 的不同连接，并决定是否适用复用路径。 |
| `buffers` | `char*[NCCL_NUM_PROTOCOLS]` | 各协议注册地址组成的数组。Proxy 按协议选基址，再加本片偏移交给 isend 或 irecv。 |
| `buffSizes` | `int[NCCL_NUM_PROTOCOLS]` | 每个协议区的登记字节数。独占是单协议区，NET 共享的 Simple 项使用池大小。 |
| `mhandles` | `void*[NCCL_NUM_PROTOCOLS]` | 注册返回的各协议内存句柄。请求中的片地址可以变，仍参照该句柄覆盖区域。 |
| `step` | `uint64_t` | Proxy 在本连接上保存的绝对传输进度，下一项 Proxy 任务选择起始 base 时使用。 |
| `llLastCleaning` | `uint64_t` | 结构体里保留的 LL 清理字段，本版这里的 NET 发送和接收推进代码未取它跟踪 Simple 槽。 |

**`struct recvResources`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct recvResources` | NET Proxy 持有的接收方向资源。 [transport/net.cc](../../src/transport/net.cc#L291) |
| `map` | `struct connectMap` | 直接内嵌的内存布局。Proxy Connect 创建分配后写入，Host Connect 从响应取得它。 |
| `netListenComm` | `void*` | recvProxySetup() 调 listen 后得到，recvProxyConnect() 用它 accept。 |
| `netRecvComm` | `void*` | 网络后端 accept 后返回的接收连接对象，供 regMr、irecv、iflush 和 closeRecv 使用。 |
| `sendMem` | `struct ncclSendMem*` | Proxy 解出发送控制头的地址，从中访问 head，给本端 GPU 通知进度或收回消费完成的槽。 |
| `recvMem` | `struct ncclRecvMem*` | Proxy 解出接收控制头的地址，通过它访问 tail、sizesFifo 或 offsFifo。 |
| `rank` | `int` | 从 setupReq.rank 复制的本端 rank。作为发送 tag，也用于判断客户端与 Proxy 是否同进程。 |
| `localRank` | `int` | 从 setupReq.localRank 复制的机内编号。选共享池状态及本 channel 的 Proxy 队列。 |
| `remoteRank` | `int` | 保留 setupReq.remoteRank 中的对端编号；接收方向将它填在 irecv 的 tags 数组中。 |
| `proxyRank` | `int` | 接收方向 Connect 请求携带的 Proxy rank，Proxy 从 reqBuff 读取后存入。它与 remoteRank 的对端发送 tag 含义不同。 |
| `netDev` | `int` | 实际连接选用的网卡逻辑设备索引，建立连接和后端属性查询使用。 |
| `useGdr` | `int` | 从 setupReq 取得的 GPUDirect 开关，决定数据区使用显存还是主机映射内存。 |
| `maxRecvs` | `int` | 从后端网络设备属性取得。一条后端连接能在一次接收请求里一起提交多少个目标。 |
| `gdcSync` | `uint64_t*` | 可选的 GDRCopy 同步地址。发送方向可经它发布 head，接收方向可经它发布 tail。 |
| `gdcFlush` | `uint64_t*` | 仅接收资源有这项。GPU Direct 接收完成时可走 GDRCopy 读取以完成可见性处理。 |
| `gdrDesc` | `void*` | GDRCopy 分配返回的描述句柄，释放同步或 flush 分配时用它。 |
| `shared` | `int` | 是否使用共用数据区。从 Setup 请求复制，决定建立独占 buffer 或取得共享池。 |
| `channelId` | `int` | 建立连接时的通道编号，索引本方向 Proxy 任务队列和共享池位置。 |
| `connIndex` | `int` | 连接方向数组下标。NET 用它区分同一 peer 的不同连接，并决定是否适用复用路径。 |
| `buffers` | `char*[NCCL_NUM_PROTOCOLS]` | 各协议注册地址组成的数组。Proxy 按协议选基址，再加本片偏移交给 isend 或 irecv。 |
| `buffSizes` | `int[NCCL_NUM_PROTOCOLS]` | 每个协议区的登记字节数。独占是单协议区，NET 共享的 Simple 项使用池大小。 |
| `mhandles` | `void*[NCCL_NUM_PROTOCOLS]` | 注册返回的各协议内存句柄。请求中的片地址可以变，仍参照该句柄覆盖区域。 |
| `step` | `uint64_t` | Proxy 在本连接上保存的绝对传输进度，下一项 Proxy 任务选择起始 base 时使用。 |
| `llLastCleaning` | `uint64_t` | 结构体里保留的 LL 清理字段，本版这里的 NET 发送和接收推进代码未取它跟踪 Simple 槽。 |

**`struct ncclProxySharedP2p`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclProxySharedP2p` | NET 共享池使用的状态。一个本地 peer 的 send、recv 分别有一份。 [include/proxy.h](../../src/include/proxy.h#L388) |
| `refcount` | `int` | 这份池仍被多少连接持有。共享区初始化增加，连接清理减少，到零时释放。 |
| `size` | `int` | 共享池字节数，由 nChannels、共享槽数与每槽容量计算。 |
| `cudaBuff` | `char*` | 需要设备池时保存其分配基址。 |
| `hostBuff` | `char*` | 需要主机池时保存其分配基址。 |
| `ipc` | `cudaIpcMemHandle_t` | 需要跨进程导入共享设备池时，从这项拿导出的 CUDA IPC 句柄。 |
| `proxyAppend` | `struct ncclProxyArgs*[MAXCHANNELS]` | 各 channel 最新的 Proxy 任务位置。队列追加时按通道找到这一项。 |

</details>

<details>
<summary>逐成员看 Proxy 请求与每条子任务的进度</summary>

**`struct ncclProxySubArgs`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclProxySubArgs` | 一项 Proxy 任务里一个通道连接的进度与网络请求。 [include/proxy.h](../../src/include/proxy.h#L139) |
| `connection` | `struct ncclProxyConnection*` | 实际工作的 Proxy 连接对象。NET/CollNet 用 connection->transportResources 取得对应资源类型。 |
| `channelId` | `int` | 这个子操作的 channel 编号，NET 用它选择池内哪一段。 |
| `nsteps` | `int` | 这个子操作一共要推进的传输步数，运行时以它判断 done 是否到头。 |
| `nbytes` | `ssize_t` | 登记的字节数，类型 ssize_t 是有符号的。接收投递会结合本槽容量确定本步可以接收的长度。 |
| `peer` | `int` | 这个子操作的对端 rank，追加和调度信息用它描述对应的通信边。 `ncclProxyOpToArgs()` 从 `op->root` 取来。 |
| `groupSize` | `int` | NET 接收合并时，相邻多少个 sub 共用同一个后端接收对象。 |
| `base` | `uint64_t` | 该任务开始时的绝对传输步号，base 加本次进度再取模得到真实 FIFO 位置。 准备任务时以 `ROUNDUP(resources->step, chunkSteps)` 计算，`base=0`、`posted=2` 时缓冲槽为 2。 |
| `posted` | `uint64_t` | 当前已发布可写槽或已向网络投递多少步，取决于发送/接收方向。 |
| `received` | `uint64_t` | 进度中的数据已就绪步数，例如收方向网络请求已完成，发送 CollNet 方向 GPU 数据已被观察到。 |
| `flushed` | `uint64_t` | 接收侧已完成必要可见性处理的步数。此后才可向 GPU 发布结果。 |
| `transmitted` | `uint64_t` | 进入后续传递阶段的步数。发送侧表示已提交网络，接收侧表示结果已发布给 GPU。 |
| `done` | `uint64_t` | 外部使用完成、可以复用的步数。接收侧看 GPU 的 head 才知道能否推进它。 它以步为单位，外层 `ncclProxyArgs.done` 则统计完成的子任务数。 |
| `end` | `uint64_t` | 结构中保留的结束位置字段；本章的 NET 和 CollNet 运行代码以 nsteps 判断本子操作做完没有。 |
| `requests` | `void*[NCCL_STEPS]` | 按循环槽存网络后端的异步请求句柄，之后交给 test 查询。 普通 NET 接收的请求数组用相对步取模，协议缓冲槽用加上 `base` 的绝对步取模。 |
| `profilingEvents` | `void*[NCCL_STEPS]` | 按槽保存的分析事件句柄数组，给启用的记录路径使用；正常收发通过 requests 与进度字段推进。 |

**`struct ncclProxyArgs`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclProxyArgs` | Proxy 的一项工作，可以聚合同一操作的多个子任务。 [include/proxy.h](../../src/include/proxy.h#L220) |
| `subs` | `struct ncclProxySubArgs[NCCL_PROXY_MAX_SUBS]` | 本工作的子任务数组。进度函数逐个更新每条连接的计数和请求。 |
| `progress` | `proxyProgressFunc_t` | 对应 transport 的推进函数指针，签名为 ncclResult_t (*)(struct ncclComm*, struct ncclProxyArgs*)。Proxy 调它推进这份工作。 |
| `nsubs` | `int` | subs 数组有效项数。NET 用它限制共享池中同时在途的步数，CollNet 用它计算组数。 |
| `done` | `int` | 进度函数统计已经完成的子操作数量，用来决定整项工作何时完成。 |
| `opCount` | `uint64_t` | 集合操作编号，用于确定来自不同连接的请求是否属于同一轮任务。 |
| `sliceSteps` | `int` | 一个实际传输片占几步。推进 posted 等量时通常以它递增。 |
| `chunkSteps` | `int` | 一个 chunk 占几步。确定操作起点时可能用它做对齐。 |
| `chunkSize` | `int` | 本工作的实际分块字节数，CollNet 用它决定组内各子操作的结果间距。 |
| `dtype` | `ncclDataType_t` | 元素类型。CollNet 将一个组的字节长度除以类型大小，得到插件使用的元素数。 |
| `redOp` | `ncclRedOp_t` | 这项归约的操作类型，CollNet 提交 iallreduce 时传它。 |
| `pattern` | `ncclPattern_t` | 通信形态，用来描述这项 Proxy 工作归属的集合操作路径。 |
| `protocol` | `uint8_t` | 这项工作使用的协议编号，NET 用它索引 buffers、buffSizes 和 mhandles。 来自 `ncclProxyOp` 的首项，本例选 Simple。 |
| `state` | `int` | Proxy 工作当前状态，如准备或进行中，决定本轮 progress 执行哪个分支。 |
| `sharedBuff` | `char*[NCCL_STEPS]` | 按 step 记录本轮共享缓存起点。CollNet 由此算出整组的提交地址。 |
| `sharedSize` | `int[NCCL_STEPS]` | 按 step 记录共享片的字节数，CollNet 用它算整组长度和每片跨度。 |
| `idle` | `int` | 本轮是否没有推进。推进任一阶段后清零，供 Proxy 线程调度使用。 |
| `next` | `struct ncclProxyArgs*` | Proxy 活动工作链表的下一项。 |
| `nextPeer` | `struct ncclProxyArgs*` | 和当前连接队列相连的下一项工作。 |
| `proxyAppendPtr` | `struct ncclProxyArgs**` | 指向追加位置的指针地址，追加和摘除时可更新对应方向的队列尾。 |

**`struct ncclProxyConnection`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclProxyConnection` | Proxy 侧每条连接的对象。与 Host 的 ncclConnector 各有一份 transportResources。 [include/proxy.h](../../src/include/proxy.h#L590) |
| `send` | `int` | 接收 Proxy 建链请求时保存方向。1 表示发送，0 表示接收。 |
| `transport` | `int` | 保存传输编号，用它从 ncclTransports 选择回调表。 |
| `shared` | `int` | 该 Proxy 连接是否使用共享资源，供 Proxy Connect 安排队列或数据区。 |
| `localRank` | `int` | 该连接客户端在本机的 rank 编号，Proxy 用它定位对应的本机状态。 |
| `sock` | `struct ncclSocket*` | Proxy 通信使用的 socket 对象地址。 |
| `tcomm` | `struct ncclTransportComm*` | 当前方向的函数表，用来选 Proxy Setup、Connect、Progress 和 Free。 |
| `proxyAppend` | `struct ncclProxyArgs *` | 这条连接默认的 Proxy 工作追加记录。 |
| `proxyAppendPtr` | `struct ncclProxyArgs **` | 指向实际追加位置；可指向本连接的 proxyAppend，也可指向共享的通道队列项。 |
| `transportResources` | `void*` | Proxy 私有资源地址。P2P Proxy 用它保留分配原址，NET/CollNet 则转回自己的资源结构。 |

</details>

<details>
<summary>逐变量看 NET 投递发送、接收与归还进度</summary>

**NET 配置共享池和投递接收时用到的变量**。观察字节地址、槽编号、后端请求参数分别在哪一步出现。

| 变量与所在函数 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `channel` | `int` | 要算的是哪个 channel 的池位置，通道间各有 NCCL_SHARED_STEPS 个位置。 [源码](../../src/transport/net.cc#L1184) |
| `slot` | `int` | 当前 channel 里的位置编号。它参与池地址计算，与 buffSlot 的控制表下标用途不同。 [源码](../../src/transport/net.cc#L1184) |
| `offset` | `int*` | 输出参数。sharedBuffersGet() 把池基址到目标位置的字节偏移写到 *offset。 [源码](../../src/transport/net.cc#L1184) |
| `slotSize` | `int` | 共享池中一个位置预留多少字节。由 Simple 容量除以步数和 SENDRECV_SLICEFACTOR 得到。 [源码](../../src/transport/net.cc#L1191) |
| `globalSlot` | `int` | 全池的一维槽号，等于 channel*NCCL_SHARED_STEPS 加该 channel 内部索引。 [源码](../../src/transport/net.cc#L1196) |
| `bank` | `int` | 选择共享显存段或共享主机段的内存块编号，用来索引 map.mems。 [源码](../../src/transport/net.cc#L1689) |
| `args` | `struct ncclProxyArgs*` | 本次要推进的接收 Proxy 工作，下面的 subs、nsubs 和 protocol 都从它读。 [源码](../../src/transport/net.cc#L2976) |
| `maxDepth` | `int` | 接收 Proxy 限定同时在途的步数，共享区域还要分给 nsubs 个子任务。 [源码](../../src/transport/net.cc#L3075) |
| `subGroup` | `struct ncclProxySubArgs*` | 指向同一个后端 recvComm 可一起提交的第一项 sub，对应数组后面还有 groupSize 项。 [源码](../../src/transport/net.cc#L3085) |
| `subCount` | `int` | 本次 irecv 参数数组已经填了几个接收目标。每准备一条地址就加一。 [源码](../../src/transport/net.cc#L3090) |
| `ptrs` | `void*[NCCL_PROXY_MAX_SUBS]` | 本次批量接收的各本机落点地址，传给 ncclNetIrecv()。 [源码](../../src/transport/net.cc#L3095) |
| `sizes` | `int[NCCL_PROXY_MAX_SUBS]` | 各目标本次允许接收的字节长度，结合槽容量和子任务长度填写。 [源码](../../src/transport/net.cc#L3100) |
| `tags` | `int[NCCL_PROXY_MAX_SUBS]` | 本次每个接收目标匹配的发送 tag，由该连接的 remoteRank 提供。 [源码](../../src/transport/net.cc#L3105) |
| `mhandles` | `void*[NCCL_PROXY_MAX_SUBS]` | 与每个 ptrs 条目对应的内存注册句柄，从接收资源的协议项取得。 [源码](../../src/transport/net.cc#L3110) |
| `stepSize` | `int` | 独占模式下每个槽的字节容量，即该协议区长度除以 NCCL_STEPS。 [源码](../../src/transport/net.cc#L3133) |
| `localBuff` | `char*` | 当前协议区在接收 Proxy 视图中的基址，计算目标地址时作为加法起点。 [源码](../../src/transport/net.cc#L3138) |
| `buffSlot` | `int` | 控制区 FIFO 槽下标，由 base 加 posted 后取模得到。 [源码](../../src/transport/net.cc#L3143) |
| `sharedBuffSlot` | `int` | 当前子任务在共享池中的循环位置，还要结合 nsubs 和 channel 算出真实偏移。 [源码](../../src/transport/net.cc#L3149) |
| `offset` | `int` | 由 sharedBuffersGet() 回填的池内字节偏移，Proxy 同时拿来算 ptrs 并写到 offsFifo[buffSlot]。 [源码](../../src/transport/net.cc#L3155) |
| `recvTail` | `volatile uint64_t*` | 接收 Proxy 发布给 GPU 的进度地址。可选 GDRCopy 启用时指同步映射，否则取 recvMem->tail 的地址。 [源码](../../src/transport/net.cc#L3437) |
| `done` | `uint64_t` | 从 sendHead 指向的 GPU 消费计数读出的实际值。Proxy 用它判断接收缓冲能回收多少步。 [源码](../../src/transport/net.cc#L3484) |

**NET 发送 Proxy 怎样得到一片数据的地址**。发送 GPU 写好槽，然后 Proxy 将这一片交给网络。

| 变量与所在函数 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `mhandle` | `void*` | 当前协议的登记句柄，最后与具体 buff 和 size 一起传给 ncclNetIsend()。 [源码](../../src/transport/net.cc#L2471) |
| `sizesFifo` | `volatile int*` | 指向本机发送 GPU 写入有效长度的数组，空槽用 -1 表示。 [源码](../../src/transport/net.cc#L2553) |
| `size` | `int` | 本片实际发送字节数，从 sizesFifo[buffSlot] 读取。 [源码](../../src/transport/net.cc#L2565) |
| `buff` | `char*` | 给后端的发送源地址：共享池加 offsFifo 的字节距离，独占区加 buffSlot*stepSize 的固定距离。 [源码](../../src/transport/net.cc#L2571) |
| `sendHead` | `volatile uint64_t*` | 用于向 GPU 发布可写/可复用进度的地址，取 GDRCopy 同步视图或 sendMem->head。 [源码](../../src/transport/net.cc#L2694) |

</details>

### 4.2 函数怎样申请和注册，大小怎么算

`sendSetup()/recvSetup()` 确定网卡、Proxy 和 `shared/useGdr`，接收 Proxy 先监听。两端收到对端信息后，`sendProxyConnect()/recvProxyConnect()` 调网络后端连接，连接可用后才构造 `connectMap` 并分配内存。普通按 graph 建链的连接走独占，`graph==NULL` 时可根据配置走共享池。

| 路径 | 从代码大小公式代入 | 本地申请量示例 |
| --- | --- | --- |
| 独占 & 无 GDR | 先铺三个协议共 `9,633,792 B`，再留 `2×4,096=8,192 B` 的两个控制区 | A、B **各 9,641,984 B 的主机映射内存**，各三个协议区都注册 |
| 独占 & 启用 GDR | 发送方 `p!=NCCL_PROTO_LL && useGdr` 时该协议留显存。接收方把三个协议都放显存。控制区留主机侧 | A 的请求为主机 `532,480 B`、设备 `9,109,504 B`。B 为主机 `8,192 B`、设备 `9,633,792 B`。此为同进程 Proxy，另有可选 GDRCopy 控制分配 |
| 共享，`p2pnChannels=8` | 每槽 `4,194,304/(NCCL_STEPS×SENDRECV_SLICEFACTOR)=4,194,304/(8×4)=131,072 B`。每个 channel 有 `NCCL_SHARED_STEPS=16` 个池位置 | `8×16×131,072=16,777,216 B`，即 **16 MiB**，按本地 rank、方向、实际使用的内存类型共享。每条 connector 的控制区另有 `8,192 B` |

主机内存通常由 `ncclCudaHostCalloc()` 申请，独占设备区由 `ncclCudaCalloc()` 申请。跨进程发送 Proxy 的共享映射另有打开共享段、传 CUDA IPC 句柄等分支。分配好后，Proxy 对每个有缓冲的协议调用 `ncclNetRegMr(..., buffers[p], buffSizes[p], 最终内存类型, &mhandles[p])`。内置 IB 后端注册内存区域，内置 Socket 只检查地址类型为 Host，外置插件实现自己的回调。

图里的 ④ 决定数据缓冲的布局。两个控制结构依旧按本连接建立。⑦ 返回之前，Proxy 保留了网络后端用的注册句柄。

~~~mermaid
flowchart TD
  S["① Host · sendSetup 和 recvSetup"] -->|"netDev、useGdr、shared"| L["② 接收 Proxy · ncclNetListen"]
  L -->|"握手句柄回给发送 Host"| C["③ Proxy · connect 或 accept 成功"]
  C --> D{"④ req.shared"}
  D -->|"0 · 独占"| A["按协议放入 host 或 device bank"]
  D -->|"非零 · 共享"| F["取已建池或首次分配 Simple 池"]
  A --> M["⑤ 布局补两份控制头 · 8,192 B"]
  F --> M
  M -->|"为每个有效协议区选注册地址与长度"| R["⑥ ncclNetRegMr · 保存 mhandles[p]"]
  R -->|"连接完成后返回本端 map"| B["⑦ Host Connect 解出 GPU 地址，填 conn"]
~~~

源码：[NET setup](../../src/transport/net.cc#L534) · [发送分配与注册](../../src/transport/net.cc#L1607) · [接收分配与注册](../../src/transport/net.cc#L1898) · [共享池公式](../../src/transport/net.cc#L1102) · [IB 注册](../../src/transport/net_ib.cc#L2616) · [Socket 注册接口](../../src/transport/net_socket.cc#L1710)

### 4.3 申请后的地址怎样传，赋给谁

Proxy 在完成连接后将 `connectMap` 返回给 Host 的 `sendConnect()/recvConnect()`。两个函数用 `NCCL_NET_MAP_GET_POINTER(map, gpu, buffs[p])` 填各自的 `conn.buffs[p]`；使用同样的 GPU 视图绑定本地 `head/tail/sizesFifo`。共享时再把 `offsFifo` 指向对应数组。`devPeers` 收到复制后的 `conn`。**在 GPU 和网卡后端各自需要的地址之间搭桥的是 map**，真正给网络传输请求用的注册句柄仍在 Proxy 资源里的 `mhandles[]`。

| 字段赋值 | A 的本地 send | B 的本地 recv |
| --- | --- | --- |
| `conn.buffs[SIMPLE]` | A 的发送协议区 GPU 基址 | B 的接收协议区 GPU 基址 |
| `conn.head/tail` | Proxy 向 GPU 给可写或回收进度，GPU 向本地 Proxy 发布已写数据 | Proxy 向 GPU 发布到达进度，GPU 读完后向本地 Proxy 归还槽 |
| `conn.sizesFifo`、`conn.offsFifo` | 发送 GPU 写本片长度。共享时读 Proxy 分配给本片的字节偏移 | 共享时 Proxy 给本地 GPU 写接收数据的字节偏移 |

以 **B 的 NET 独占、无 GDR 接收**为例。一条线给网络请求，另一条线给 GPU 指针。两个地址视图来自同一 B 端分配。槽 2 在下图的 Simple 段内再偏移 1,048,576 B，距离整个 bank 的起点是 6,488,064 B。

~~~mermaid
flowchart TD
  A["Recv Proxy 的无 GDR 独占 host bank · 9,641,984 B"] --> B["Simple 段从 bank 偏移 5,439,488 B 开始"]
  B -->|"GET_POINTER 选 cpuPtr"| C["Proxy 视图 · cpuPtr 加 5,439,488 B"]
  B -->|"GET_POINTER 选 gpuPtr"| G["GPU 视图 · gpuPtr 加 5,439,488 B"]
  C -->|"RegMr 注册 Simple 全段"| M["保存 buffers[SIMPLE] 与 mhandles[SIMPLE]"]
  M -->|"槽 2 再加 1,048,576 B"| N["ncclNetIrecv 的本地目标 ptrs[0]"]
  G -->|"recvConnect 填 conn.buffs[SIMPLE]"| D["复制到 B 的 devPeers[A].recv[0]"]
  D -->|"waitPeer 再加相同槽距"| K["GPU B 从同一物理槽读这一片"]
~~~

源码：[发送方向填连接指针](../../src/transport/net.cc#L818) · [接收方向填连接指针](../../src/transport/net.cc#L930)

### 4.4 device 侧怎样收

B 的 CPU Proxy 先向网络后端投递 `ncclNetIrecv(..., ptrs, sizes, tags, mhandles, ...)`，其中 `ptrs[]` 是 B 的本机落点。A 的 GPU 写好本地槽并更新 `tail`，A 的 Proxy 知道 `sizesFifo[buffSlot]` 中这片的字节数后调用 `ncclNetIsend()`。B 的 Proxy 用 `ncclNetTest()` 检查请求是否完成，必要时再用 `ncclNetIflush()` 或 GDRCopy 路径让网络数据对 GPU 可见，再发布 B 的 `tail`。**B 的 GPU 等的是本机的 `tail`**，随后 Simple 读本机的 `buffs[SIMPLE]` 所指位置，完成后写本机的 `head` 让接收 Proxy 知道能回收了。

![NET 的两台机器各有本机槽，网络在两个槽之间搬数据](transport-buffer-diagrams/06-net-two-buffers.svg)
<a name="net-runtime"></a>

时序图按 **独占、无 GDR、Simple** 的 1,024 B 算例画。A 的 `tail` 只通知 A 的发送 Proxy。B 的 `tail` 由 B 的接收 Proxy 另行发布。先跟 ① 的网络接收地址，再跟 ⑤ 的网络发送地址，两边的槽各自位于本机。

~~~mermaid
sequenceDiagram
  participant A as GPU A
  participant S as A 的发送 Proxy
  participant N as 网络后端
  participant R as B 的接收 Proxy
  participant B as GPU B
  R->>N: ① irecv 提交 B 的槽 2 地址、长度上限和 B 的句柄
  A->>A: ② 写 A 的槽 2 和 sizesFifo[2] = 1,024
  A-->>S: ③ A 的 tail = 3，通知本机 Proxy
  S->>S: ④ 读 A 的 sizesFifo[2] 和 tail，选定本机源地址
  S->>N: ⑤ isend 提交 A 的槽 2 地址、1,024 B 和 A 的句柄
  N->>N: ⑥ 从 A 的本机槽传到 B 的本机槽
  R->>N: ⑦ ncclNetTest 确认 B 端接收完成
  R-->>B: ⑧ 发布 B 的 tail = 3
  B->>B: ⑨ waitPeer 看到 3，读取 B 的槽 2 到用户输出
  B-->>R: ⑩ 写 B 的 head = 3，接收 Proxy 回收本机槽
~~~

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
<summary>NET 的跨进程分配、地址编码及共享池进度</summary>

#### Setup 选模式，Proxy Connect 才分配和注册数据区

1. `sendSetup()/recvSetup()` 选网卡、计算 `req.shared`、`req.useGdr`、`netDev`、`channelId` 等，再连接 Proxy。`graph != NULL` 时采用独占缓冲，`graph == NULL` 时 `NCCL_NET_SHARED_BUFFERS` 可覆盖，默认共享。普通 Ring/Tree 建图连接走独占缓冲，未传图的 Send/Recv 预连接通常用共享缓冲。
2. 发送侧 `ncclTopoGetNetDev()` 可选本地其他 `proxyRank`，例如 PXN（由另一张 GPU 所在的本地 Proxy 使用其邻近 NIC）。接收侧选本 rank 的 Proxy。`sendProxySetup()` 保存 `sendResources`，`recvProxySetup()` 保存 `recvResources` 并调用 `ncclNetListen()`。bootstrap 将接收侧 `ncclNetHandle_t` 交给发送端、将发送侧 `proxyRank` 交给接收端。
3. `sendProxyConnect()` 调用 `ncclNetConnect()`，`recvProxyConnect()` 调用 `ncclNetAccept()`。后端尚未返回有效连接时，`done=0` 以后续推进再试，缓冲布局在连接就绪后构造。满足 `shared`、`maxRecvs > 1` 和 `NCCL_NET_SHARED_COMMS` 等条件时可复用后端连接。共享后端连接和共享数据池各自有作用域。
4. `NCCL_NET_MAP_ADD_POINTER()` 先把每个区域编码成 **bank 编号和字节偏移**，同时累加独占 bank 请求量。`NCCL_NET_MAP_GET_POINTER(map, cpu/gpu, ...)` 用相应的 `cpuPtr` 或 `gpuPtr` 加偏移来恢复地址。对于显存，Proxy 侧的 `cpuPtr` 字段可以保存用于向注册/网络 API 传参的 CUDA 地址，CPU 并不因此可以直接解引用该显存。
5. 独占 device bank 用 `ncclCudaCalloc()`。同进程的 host bank 用 `ncclCudaHostCalloc()`，内部使用 `cudaHostAllocMapped` 并清零。发送侧跨进程 Proxy 的独占 device bank 先按 `CUDA_IPC_MIN` 对齐，再导出 CUDA IPC 句柄，host bank 用 `netCreateShm()` 建共享文件。Host connector 收到 map 后，通过 `netMapShm()` 恢复 CPU/GPU 地址，通过 `cudaIpcOpenMemHandle()` 打开独占或共享显存。共享显存映射在 `comm->proxyState.sharedDevMems[]` 缓存。使用主机数据共享池的跨进程 Proxy 在 `sharedBuffersInit()` 被拒绝。接收侧要求 `map->sameProcess`。
6. 为每个非空 `resources->buffers[p]` 调用 `ncclNetRegMr(netSendComm/netRecvComm, ptr, buffSizes[p], NCCL_PTR_HOST 或 NCCL_PTR_CUDA, &mhandles[p])`。Proxy 保存这组地址、长度和注册句柄。注册成功后回传 `connectMap`，Host connector 用 GPU 视图填连接。

源码：[NET 后端选择](../../src/net.cc#L526) · [两端 Setup](../../src/transport/net.cc#L534) · [接收 Proxy Listen](../../src/transport/net.cc#L1438) · [bank 宏](../../src/transport/net.cc#L74) · [Send Proxy Connect](../../src/transport/net.cc#L1607) · [Recv Proxy Connect](../../src/transport/net.cc#L1898) · [主机页分配助手](../../src/include/alloc.h#L48)

以无 GDR 的 NET 独占接收侧为例，Proxy 先依次记录 LL、LL128、Simple 的位置，再把两个控制结构追加到同一个 host bank。Simple 的起点是 `524,288 + 4,915,200 = 5,439,488 B`，发送控制区的起点是 `9,633,792 B`，接收控制区的起点是 `9,637,888 B`。源码由这些记录计算出一个 `9,641,984 B` 的主机分配。P2P/SHM 的协议区从控制头之后开始，NET 这条路径的控制区排在协议区之后。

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

- **发送端** `sendProxyProgress()` 给共享连接发可写额度，等 `sizesFifo[buffSlot] != -1`。Simple 还等 `recvTail > base + transmitted`。选出独占槽或共享池地址后，用 `mhandles[p]` 调 `ncclNetIsend()`，成功提交才清回 `sizesFifo`。等待 `ncclNetTest()` 完成，随后回收槽位。独占路径通过推进 `sendHead` 放行 GPU。
- **接收端** `recvProxyProgress()` 用 `ptrs[]/sizes[]/tags[]/mhandles[]` 提交 `ncclNetIrecv()`。独占地址是 `localBuff + buffSlot * stepSize`。共享地址是 `localBuff + offset`，同一 `offset` 先写到 `offsFifo`。`ncclNetTest()` 完成后，只有总长度大于 0、Simple 且该组启用 GDR 时进入可见性处理。若有 `gdcFlush`，源码仅在 x86-64 通过 CPU 的 PCIe 读做 flush，其他架构返回错误。若未配置这个地址，调用 `ncclNetIflush()` 并在有待完成请求时继续等 `test`。随后才向 GPU 发布 `recvTail`。
- **GPU B** 从 `devPeers[A].recv[connIndex].conn` 取 B 本地的 `buffs[p]`。Simple 读 `tail`，按槽地址加载数据。无 GDR 时它直接从映射的主机页加载，有 GDR 时从 GPU 可访问的显存加载。LL/LL128 用行内标志确认数据就绪。CPU Proxy 检查 B 的 `head` 后回收 slot。

源码：[NET Send Proxy 进度](../../src/transport/net.cc#L2411) · [NET Recv Proxy 进度](../../src/transport/net.cc#L2976) · [接收投递](../../src/transport/net.cc#L3143) · [可见性处理](../../src/transport/net.cc#L3308) · [发布 tail](../../src/transport/net.cc#L3425)

**把一条编码解开。** [第 4.2 节](#net) 的无 GDR 独占接收侧，Simple 的起点是 `524,288 + 4,915,200 = 5,439,488 B = 0x530000`。所在 bank 是 0（独占 HOST），因此 `offsets.buffs[SIMPLE] = 0x20000000 + 0x530000 = 0x20530000`。解码后分别提供 `cpuPtr + 0x530000`（网络注册用）和 `gpuPtr + 0x530000`（GPU 查槽用）。相对 bank 的 `0x530000` 固定于建链，运行中共享模式的 `offsFifo[2]` 则指向该片选中的共享池槽，放在不同的结构里。

**再读 Proxy 的任务。** `ncclProxyOp` 是 Host 提交的描述项。`ncclProxyOpToArgs()` 将信息带到进度线程。下面以一个 NET receive sub 为例，`base=0`、`sliceSteps=1`，前两步已消费，现处理 step 2。`base` 是连接上的绝对起点，`posted/received/transmitted/done` 是相对这一任务各阶段已经推进的数量，均按 step 计。

`posted=2` 时投递槽 2，投递成功后推进到 3。`received=3` 表示网络已经收完，但可能还要做可见性处理。向 GPU 发布 `tail=3` 时，`transmitted` 才到 3。观察到 GPU 写回 `head=3` 后，`done` 才到 3。查各计数的类型可回到 [NET 的 Proxy 任务表](#typed-net-fields)。

源码：[Map 位掩码和宏](../../src/transport/net.cc#L53) · [NET 发送/接收资源字段](../../src/transport/net.cc#L203) · [共享状态](../../src/include/proxy.h#L388) · [Op 转 Args](../../src/proxy.cc#L611) · [接收侧投递](../../src/transport/net.cc#L3143) · [发布完成进度](../../src/transport/net.cc#L3391)

</details>

<a name="collnet"></a>
## 5. CollNet：GPU 接收的是网络归约后的结果

<a name="collnet-member-reference"></a>
### 5.1 先认识 CollNet 的结构体和变量

设本机有 8 个 channel。支持集合通信的网络插件可把多个节点送来的同一片数据做归约。下面追的是一个 channel 先把输入交给发送 Proxy，稍后从接收 Proxy 准备的本机地址取回结果的过程。Proxy 是运行在 CPU 的 NCCL 服务线程，它推进网络请求。

<a name="typed-collnet-fields"></a>
#### CollNet 结构体的成员表

**`struct collNetRecvConnectInfo`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct collNetRecvConnectInfo` | CollNet 接收端用来建立插件集合连接的交换信息。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L20) |
| `rank` | `int` | 声明中留的 rank 字段。这里实际传给 sharedConnect() 的 group rank 来自 collNetConnectArgs.rank。 |
| `nranks` | `int` | 声明中留的组大小字段。此建链路径实际把 collNetConnectArgs.nranks 交给 sharedConnect()。 |
| `collNetHandle` | `collNetHandle_t` | listen 返回的插件握手句柄，collNetHandle_t 在 coll_net.h 中定义为 char[NCCL_NET_HANDLE_MAXSIZE]。多个参与者交换它，sharedConnect() 汇集后用来完成集合连接。 |

**`struct collNetSendConnectInfo`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct collNetSendConnectInfo` | 本机接收 Proxy 把结果表和注册句柄交给本机发送 Proxy 的记录。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L39) |
| `mhandles` | `void*[NCCL_NUM_PROTOCOLS]` | 接收 Proxy 登记结果池后填写的句柄数组，发送 Proxy 保存到 recvMhandles 并传给 iallreduce。 |
| `reqFifo` | `void*` | 接收 Proxy 资源中二维请求数组的首址，以 void* 传递。发送 Proxy 将它转为指向一整行的 reqSlot (*)[NCCL_STEPS]。 |

**`struct collNetConnectArgs`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct collNetConnectArgs` | Host 发给 Proxy 的 CollNet Connect 请求。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L596) |
| `rank` | `int` | 本 head 在 CollNet 集合组里的编号。Proxy 以它选 connectInfos 对应项。 |
| `nranks` | `int` | 这次插件集合连接涉及的成员数，sharedConnect() 用它准备握手句柄数组。 |
| `connectInfos` | `struct ncclConnect*` | 连接交换记录表地址。接收路径使用集合连接握手信息，发送路径取本机接收方准备的结果地址表和注册句柄。 |

**`struct reqSlot`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct reqSlot` | 两端 CPU Proxy 为一个组、一个循环槽共享的一项请求记录。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L223) |
| `recvBuff` | `volatile void*` | 接收 Proxy 填整组归约结果的目标首址。发送 Proxy 将它提交给插件，并在测试到完成后清空。 |
| `size` | `volatile int` | 提交时填组内单个子操作对应的字节数。接收 Proxy 再乘组内子操作数，确定可能的 flush 范围。 四片示例中为 `262,144 B`，接收 Proxy 按 4 片计算出 `1,048,576 B` 的处理范围。 |

<details>
<summary>逐成员看 CollNet 的地址表、收发资源、拓扑和共享池</summary>

**`struct setupReq`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct setupReq` | CollNet Host Setup 发给 Proxy 的请求格式，与 net.cc 的同名结构各自独立。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L398) |
| `netDev` | `int` | 当前 head 使用哪个插件网络设备，由拓扑选择。 |
| `useGdr` | `int` | 结果或发送池是否使用显存，决定分配方式及插件注册地址的类型。 |

**`struct connectMapMem`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct connectMapMem` | CollNet 里一块真实分配的地址视图。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L165) |
| `gpuPtr` | `char*` | GPU 使用的块基址，Host Connect 从它解析 conn 中的指针。 |
| `cpuPtr` | `char*` | Proxy 使用的块基址。gdr 设备池时它可携带插件能够使用的设备指针。 |
| `size` | `int` | 这块控制区或共享池的字节数，注册共享池时传给插件。 |

**`struct connectMap`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct connectMap` | CollNet 的本地地址布局表。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L184) |
| `shared` | `int` | 共享内存标记字段。CollNet Simple 数据区用 sharedBuffersInit() 准备共享池，ADD_POINTER 在该项编码共享块。 |
| `mems` | `struct connectMapMem[NCCL_NET_MAP_MEMS]` | 按内存区编号保存每块地址信息，包括主机控制区、共享池以及可选 GDRCopy 同步区。 |
| `offsets.sendMem` | `uint32_t` | 发送控制头的索引与偏移编码。 |
| `offsets.recvMem` | `uint32_t` | 接收控制头的索引与偏移编码。 |
| `offsets.buffs` | `uint32_t[NCCL_NUM_PROTOCOLS]` | 协议区的索引与偏移编码；此路径配置 Simple 对应项。 |
| `offsets` | `struct（匿名聚合）` | 打包偏移组成的成员。GET_POINTER 按指定 CPU/GPU 视图还原实际地址。 NET 编码的 bit 31 表示共享、bit 30 表示设备内存、bit 29 表示有效，低 29 位为块内字节偏移。CollNet 也用这种地址编码。 |

**`struct sendResources`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct sendResources` | CollNet 发送 Proxy 持有的工作记录。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L238) |
| `map` | `struct connectMap` | 资源内嵌的布局，Proxy Connect 完成后把这张表的地址回给 Host。 |
| `collNetComm` | `void*` | 插件集合连接对象。内存注册、iallreduce 或 flush 在这个连接上执行。 |
| `sendMem` | `struct ncclSendMem*` | 实际发送控制头的地址。Proxy 和 GPU 经 head 协调发布可写槽位或回收。 |
| `recvMem` | `struct ncclRecvMem*` | 实际接收控制头的地址。Proxy 使用 tail、offsFifo 或发送长度与 GPU 交接。 |
| `rank` | `int` | 声明中的通用 rank 字段。此处真正保存请求组内 rank 的成员是 collNetRank。 |
| `nranks` | `int` | 声明中的组大小字段。建插件连接时直接使用 Connect 请求 args->nranks。 |
| `netDev` | `int` | 所用插件网络设备编号，决定 sharedConnect() 的设备项和追加队列。 |
| `useGdr` | `int` | 标记这一方向的 Simple 池是否用显存；注册时由此选择 NCCL_PTR_CUDA 或 NCCL_PTR_HOST。 |
| `gdcSync` | `uint64_t*` | 启用同步加速时的 CPU 映射地址。发送侧发布 head，接收侧发布 tail。 |
| `gdrDesc` | `void*` | GDRCopy 分配的描述句柄，Proxy Free 以它撤销相应映射。 |
| `sendMhandles` | `void*[NCCL_NUM_PROTOCOLS]` | 本发送侧注册输入池得到的各协议句柄，Simple 的句柄成为 iallreduce 的输入参数。 |
| `recvMhandles` | `void*[NCCL_NUM_PROTOCOLS]` | 发送侧保存的结果池句柄，是本机接收 Proxy 经 collNetSendConnectInfo 交来的。 |
| `step` | `uint64_t` | 该 Proxy connector 的总步数进度。下一 task 用于选起始 base，防止沿用已经用过的绝对 step。 |
| `reqFifo` | `struct reqSlot (*)[NCCL_STEPS]` | 指向接收资源中 reqFifo 的一行。reqFifo[group][buffSlot] 先选整行再取一个请求。 |
| `collNetRank` | `int` | Proxy Connect 保存的 args->rank，代表当前 rank 在插件集合连接中的位置。 |

**`struct recvResources`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct recvResources` | CollNet 接收 Proxy 持有的工作记录。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L307) |
| `map` | `struct connectMap` | 资源内嵌的布局，Proxy Connect 完成后把这张表的地址回给 Host。 |
| `collNetComm` | `void*` | 插件集合连接对象。内存注册、iallreduce 或 flush 在这个连接上执行。 |
| `sendMem` | `struct ncclSendMem*` | 实际发送控制头的地址。Proxy 和 GPU 经 head 协调发布可写槽位或回收。 |
| `recvMem` | `struct ncclRecvMem*` | 实际接收控制头的地址。Proxy 使用 tail、offsFifo 或发送长度与 GPU 交接。 |
| `rank` | `int` | 声明中的通用 rank 字段。此处真正保存请求组内 rank 的成员是 collNetRank。 |
| `nranks` | `int` | 声明中的组大小字段。建插件连接时直接使用 Connect 请求 args->nranks。 |
| `netDev` | `int` | 所用插件网络设备编号，决定 sharedConnect() 的设备项和追加队列。 |
| `useGdr` | `int` | 标记这一方向的 Simple 池是否用显存；注册时由此选择 NCCL_PTR_CUDA 或 NCCL_PTR_HOST。 |
| `gdcSync` | `uint64_t*` | 启用同步加速时的 CPU 映射地址。发送侧发布 head，接收侧发布 tail。 |
| `gdcFlush` | `uint64_t*` | 接收方向记录可用于 GDR 可见性处理的读地址。 |
| `gdrDesc` | `void*` | GDRCopy 分配的描述句柄，Proxy Free 以它撤销相应映射。 |
| `mhandles` | `void*[NCCL_NUM_PROTOCOLS]` | 接收侧用结果池注册得到的句柄。建链时既保存在本地，也通过交换结构交给发送 Proxy。 |
| `step` | `uint64_t` | 该 Proxy connector 的总步数进度。下一 task 用于选起始 base，防止沿用已经用过的绝对 step。 |
| `reqFifo` | `struct reqSlot[COLLNET_MAX_GROUPS][NCCL_STEPS]` | 本机接收 Proxy 分配的二维记录，按组号和循环槽索引。 |
| `collNetRank` | `int` | Proxy Connect 保存的 args->rank，代表当前 rank 在插件集合连接中的位置。 |

**`struct sharedResources`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct sharedResources` | 按网络设备复用插件连接，与保存数据池地址的 ncclProxySharedCollNet 配合。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L875) |
| `collNetListenComms` | `void*[MAXCHANNELS]` | 各 netDev 的插件 listen 对象，组建插件连接前用它得到并管理握手句柄。 |
| `collNetComms` | `void*[MAXCHANNELS]` | 各 netDev 已建好的插件集合连接，其他共用的方向或通道可取同一个对象。 |
| `commRefCount` | `int[NCCL_MAX_NETDEVS]` | 按网卡记录连接被多少使用者持有，最后一个使用者退出时关闭插件连接。 |

**`struct ncclProxySharedCollNet`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclProxySharedCollNet` | 当前 Proxy 的 CollNet 共享数据池状态。 [include/proxy.h](../../src/include/proxy.h#L419) |
| `size` | `int` | 一种内存类型的池所需字节数，由 2 * nChannels * buffSizes[SIMPLE] 得到。 |
| `cudaBuff` | `char*` | 显存池首址，第一次需要 GDR 时申请。 |
| `hostBuff` | `char*` | 主机映射池首址，第一次走主机缓冲时申请。 |
| `proxyAppend` | `struct ncclProxyArgs*[2*NCCL_MAX_NETDEVS]` | 发送和接收各占一项，按 netDev 划分，用于向已有 Proxy 任务追加。 |
| `resources` | `void*` | 保存 sharedResources 的地址，专管插件 listen/连接与连接引用次数。 |

**`struct ncclDirect`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `struct ncclDirect` | 这一版 CollNet 在 channel 中的机内拓扑与网络端点描述。 [include/devcomm.h](../../src/include/devcomm.h#L510) |
| `depth` | `int` | 用于 CollNet 机内关系的深度信息。 |
| `out` | `int` | 连向网络的 peer 编号。负责接入网络的 GPU 用 nRanks 作为附加连接条目下标。 网络接入 rank 在设备端按这个值查 `devPeers[nRanks].send[1]` 或 `recv[0]`。 |
| `nHeads` | `int` | 这个 channel 在本机的网络接入 rank 数。GPU 算片时据此分配各 head 的工作。 |
| `headRank` | `int` | 当前 rank 是哪个 head 的编号；非 head 走本机上行或下行的对应分支。 |
| `shift` | `int` | 机内各 rank 使用的轮转偏移，用于分配发给各 head 的片。 |
| `up` | `int[NCCL_MAX_DIRECT_ARITY]` | 机内上行 peer 数组，设备原语据此寻找本机到 head 的边。 |
| `down` | `int[NCCL_MAX_DIRECT_ARITY]` | 机内下行 peer 数组，结果由 head 沿这些边分给其他 rank。 |

</details>

<details>
<summary>逐变量看 CollNet 拼组、提交和发布结果</summary>

**CollNet 分池、拼组与发布结果用到的变量**。分清整组结果的地址、连接上的槽号和池内的槽号。

| 变量与所在函数 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `type` | `int` | 0 选发送半区，1 选接收半区。算全池槽号时它乘 NCCL_STEPS 得到方向间距。 [源码](../../src/transport/coll_net.cc#L1138) |
| `slot` | `int` | 该半区内部当前池步的编号。 [源码](../../src/transport/coll_net.cc#L1138) |
| `channel` | `int` | 这个池步内的起始 channel，整组接收时传 startChannel。 [源码](../../src/transport/coll_net.cc#L1138) |
| `offset` | `int*` | 以字节为单位的输出位置，函数写 *offset=slotSize*globalSlot。 [源码](../../src/transport/coll_net.cc#L1138) |
| `slotSize` | `int` | 一个 channel 一步预留的字节数，由 Simple 容量除以 NCCL_STEPS 得出。 [源码](../../src/transport/coll_net.cc#L1144) |
| `globalSlot` | `int` | 一维全池编号，将方向 type、池内步号 slot、通道 channel 合成一个位置。 [源码](../../src/transport/coll_net.cc#L1149) |
| `bank` | `int` | 根据 useGdr 选共享显存或共享主机内存块编号，给 map.mems[bank] 使用。 [源码](../../src/transport/coll_net.cc#L1401) |
| `sendMhandle` | `void*` | 输入池的插件注册句柄，发送 Proxy 从自己注册结果中按协议取。 [源码](../../src/transport/coll_net.cc#L1910) |
| `recvMhandle` | `void*` | 输出池的插件注册句柄，来自本机接收 Proxy 交来的记录。 [源码](../../src/transport/coll_net.cc#L1915) |
| `group` | `int` | 当前子任务 s 除以每组最大子任务数得到组号，选择 reqFifo 的行。 [源码](../../src/transport/coll_net.cc#L2013) |
| `buffSlot` | `int` | 从绝对进度 (base+transmitted) 取模，选控制表和请求表中的循环槽。 [源码](../../src/transport/coll_net.cc#L2018) |
| `sharedBuffSlot` | `int` | 从操作内进度 transmitted 取模，给共享池内部的地址计算使用。 [源码](../../src/transport/coll_net.cc#L2023) |
| `totalSize` | `int` | 当前组的总有效字节数，等于组内子任务数乘每个子任务的长度。 [源码](../../src/transport/coll_net.cc#L2030) |
| `count` | `int` | 将 totalSize 除以元素字节数，得出插件 iallreduce 需要的元素个数。 [源码](../../src/transport/coll_net.cc#L2035) |
| `sendAddress` | `char*` | 当前组的整个输入区域首址。从这一操作的共享区起点加上前面各组占用的字节数。 [源码](../../src/transport/coll_net.cc#L2042) |
| `startChannel` | `int` | 接收端决定本组在该步从哪个 channel 位置开始存，组 0 对应 0。 [源码](../../src/transport/coll_net.cc#L2338) |
| `offset` | `int` | 由 sharedBuffersGet() 写回的组起始字节偏移。加到 localBuff 后成为 reqSlot.recvBuff。 [源码](../../src/transport/coll_net.cc#L2344) |
| `offsFifo` | `volatile int*` | 设备接收连接要读的字节偏移数组。Proxy 在这里为当前子任务填充实际结果位置。 [源码](../../src/transport/coll_net.cc#L2477) |
| `recvTail` | `volatile uint64_t*` | 发布给 GPU 的可读进度地址，写偏移之后才改进度。 [源码](../../src/transport/coll_net.cc#L2485) |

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
  R["① recvProxyConnect · 先建结果侧"] --> C["两个方向各有 8,192 B 控制区"]
  R --> P{"② 本内存类型的池已经存在？"}
  P -->|"首次请求"| N["申请 2 × 8 × 4 MiB = 64 MiB"]
  P -->|"已存在"| N2["取出原池基址"]
  N --> S["③ 发送半边 type=0 · 32 MiB"]
  N --> T["③ 接收半边 type=1 · 32 MiB"]
  N2 --> S
  N2 --> T
  T -->|"RegMr 传全池地址和长度"| M["④ 接收 resources.mhandles[SIMPLE]"]
  S -->|"发送连接准备后 RegMr"| O["⑤ 发送 resources.sendMhandles[SIMPLE]"]
~~~

### 5.3 申请后的地址怎样传，赋给谁

| 走到哪一步 | 具体赋值 | 下一步拿它做什么 |
| --- | --- | --- |
| Proxy 切出自己的控制区和 Simple 缓冲区 | `resources->sendMem`、`resources->recvMem`；数据区的基址在 `map.mems[bank]`，Simple 的位置编码在 `map.offsets.buffs[NCCL_PROTO_SIMPLE]` | Proxy 保存 CPU 侧工作地址，前端 Connect 拿回可以解析 GPU 地址的 map |
| 接收端把请求表交给发送端 | `collNetSendConnectInfo.reqFifo` 指向接收资源的请求表，`mhandles` 交接接收注册句柄 | 本机发送 Proxy 调 `collNetIallreduce` 时同时给插件输入地址、结果地址和两端对应的句柄 |
| Host 填两个 `ncclConnInfo` | 两边都填 `conn.head = &sendMem->head`，`conn.tail = &recvMem->tail`，`conn.offsFifo = recvMem->offsFifo`，Simple 的 `conn.buffs[p]` 取解析出的 GPU 地址；发送端另填 `conn.sizesFifo = recvMem->sizesFifo`。启用 GDRCopy 同步时，发送的 `head`、接收的 `tail` 可以改指对应的 GDRCopy 映射 | GPU 对本端这份控制区读写，两个方向各用自己的地址 |
| Host 发布给设备 | `ncclTransportCollNetSetup` 复制整条 `ncclConnector`，其中的 `conn` 到达 `channel->devPeers[nRanks].recv[0].conn` 或 `.send[1].conn` | GPU 的 CollNet 原语把 `nRanks` 对应的连接作为网络方向的工作入口 |

把图分成两条线读。**发送 Proxy** 需要接收端的插件注册句柄和请求表地址。**接收 GPU** 需要自己的 `conn`。请求表在 Host 中，GPU 的字段来自接收侧的 map。

~~~mermaid
flowchart TD
  R["接收 Proxy · recvProxyConnect"] -->|"把结果池登记给插件"| R1["mhandles[SIMPLE]"]
  R -->|"取自身资源中的二维表地址"| R2["reqFifo[group][buffSlot]"]
  R1 --> H["Host · collNetSendConnectInfo"]
  R2 --> H
  H -->|"本机发送连接收到两项"| S["发送 Proxy · recvMhandles 与 reqFifo"]
  R -->|"返回接收侧 map 指针"| C["Host recvConnect · 解出 GPU 地址"]
  C -->|"复制接收 connector"| G["GPU · devPeers[nRanks].recv[0].conn"]
  S -->|"运行时交给 iallreduce"| F["插件结果地址来自 reqFifo 的一项"]
~~~

对照 [`sendConnect`](../../src/transport/coll_net.cc#L647)、[`recvConnect`](../../src/transport/coll_net.cc#L736)、[发布设备连接](../../src/transport.cc#L809)。

### 5.4 device 侧怎样收

看 Simple 接收就够串起这条链。接收 Proxy 先把结果地址填进 `reqFifo`，发送 Proxy 在本组输入就绪后把这个地址带给插件。插件让 `test` 报告完成后，发送 Proxy 清该项的 `recvBuff`。接收 Proxy 对该步进行必要的 flush，使网络写入的结果可被 GPU 正确看见，再把本组中各子操作的偏移写入对应 `recvMem->offsFifo[buffSlot]`，最后更新各自的 `recvTail`，默认指向 `recvMem->tail`。

GPU 的接收等待线程在 `waitPeer` 看见 step 已到，从 `conn.offsFifo[step % NCCL_STEPS]` 取偏移，加到 `conn.buffs[NCCL_PROTO_SIMPLE]`，把得到的地址交给搬运线程。CollNet AllReduce 在机内分发结果时用 `tree->out` 选 `nRanks` 的 `recv[0]`，有下行 peer 的线程组调 `recvCopyDirectSend()` 复制并转发，末端的线程组调用 `recv()`。这些 Simple 原语最后用 `ReduceOrCopyMulti()` 搬运本片。`postPeer` 最后更新本连接的 `head`。

<a name="collnet-runtime"></a>
下图用下一节 **group 0、槽 2、组内第 4 片**的数字。`reqFifo[0][2]` 交接的是整组结果地址，`offsFifo[2]` 是当前接收连接里这一片的偏移。⑧ 发布偏移和就绪进度，⑨ 才用池基址加偏移读取第 4 片。

~~~mermaid
sequenceDiagram
  participant R as 接收 Proxy
  participant Q as reqFifo[0][2]
  participant S as 发送 Proxy
  participant N as CollNet 插件
  participant G as 接收 GPU · 当前通道
  R->>Q: ① recvBuff = 结果池基址 + 41,943,040 B
  S->>Q: ② 读整组结果地址，写 size = 262,144 B
  S->>N: ③ iallreduce · 4 片合计 1,048,576 B
  N->>N: ④ 写入上述整组结果区域
  S->>N: ⑤ test 确认完成
  S->>Q: ⑥ 清 recvBuff，由接收 Proxy 观察
  R->>Q: ⑦ 看到 NULL，必要时处理可见性
  R->>G: ⑧ 第 4 片 offsFifo[2] = 42,729,472，再令 tail = 3
  G->>G: ⑨ 等 tail，按池基址加偏移读 262,144 B
  G-->>R: ⑩ postPeer 更新该接收连接的 head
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
<summary>CollNet 伪 peer、插件连接复用和组内处理</summary>

#### 谁负责 setup，如何分配、注册和回传

1. `initTransportsRank()` 为各 channel 的 head 调用 `ncclTransportCollNetSetup()`，先 Recv 再 Send。网络伪 peer 的索引是 `nRanks`。本版枚举 `collNetRecv=0`、`collNetSend=1`，因此主要对应设备 `devPeers[nRanks].recv[0]` 和 `devPeers[nRanks].send[1]`。参与者用 bootstrap 聚合 CollNet handle，失败通过 `ncclTransportCollNetCheck()` 等路径禁用 CollNet 并使用可用的普通算法。
2. `recvSetup()/sendSetup()` 选 `netDev`、分别判定 `useGdr`，把请求发给本 rank 的 Proxy。`recvProxySetup()` 获取 `sharedListen()` 的集合网络句柄，`sendProxySetup()` 保存发送参数。`recvProxyConnect()/sendProxyConnect()` 用 `sharedConnect()` 获取或复用 `collNetComm`。
3. 成功连接后，两个方向各调用一次 `ncclCudaHostCalloc()` 创建 **8,192 B** 控制 bank，各包含 `ncclSendMem` 与 `ncclRecvMem`。`sharedBuffersInit()` 使用 `comm->proxyState.progressState.collNet`。实际启用 GDR 时取 `cudaBuff`（`ncclCudaCalloc`），否则取 `hostBuff`（`ncclCudaHostCalloc`）。同一类型按需只分配一次，每个物理池的请求量是 `2 * comm->nChannels * comm->buffSizes[NCCL_PROTO_SIMPLE]`。如果收发判定选了不同的内存类型，两种池都可能分配，各自仍按完整公式申请。`nChannels=8`、默认 Simple 时，每个池 **64 MiB**。
4. 两端各自把 `map->offsets.buffs[SIMPLE]` 绑定到共享 bank，调用 `collNetRegMr(collNetComm, poolBase, poolSize, HOST 或 CUDA, &handle)` 对整个池注册。Recv 句柄写入 `resources->mhandles[SIMPLE]`，Send 自己的句柄写入 `resources->sendMhandles[SIMPLE]`。`recvProxyConnect()` 把接收侧的 `reqFifo` 和 `mhandles[]` 经 `collNetSendConnectInfo` 回传给发送侧，发送侧保存为 `reqFifo`、`recvMhandles[]`，供 `collNetIallreduce()` 同时使用源和目的注册句柄。`reqFifo` 是 Recv Proxy 资源对象内的数组，传的是 Host 请求槽地址。
5. CollNet Host/Proxy 同进程，Proxy connect 返回 `&resources->map`。Host `sendConnect()/recvConnect()` 从 map 生成 GPU `conn.buffs[SIMPLE]`、`head`、`tail`、`offsFifo`，发送端还填 `sizesFifo` 并初始化为 `-1`。连接复制进 `channel->devPeers[nRanks]`。可选 GDRCopy 与普通 NET 的同步路径一样，发送侧申请 1 个或接收侧申请 2 个控制字段。Proxy free 调用 `collNetDeregMr()`，共享池的销毁由 `sharedBuffersDestroy()` 用 `state->size` 避免重复执行。

源码：[CollNet 初始化](../../src/init.cc#L2070) · [虚拟网络 peer 与连接复制](../../src/transport.cc#L739) · [发送注册](../../src/transport/coll_net.cc#L1318) · [接收注册和句柄交接](../../src/transport/coll_net.cc#L1491) · [GDRCopy 控制字段](../../src/transport/coll_net.cc#L1369) · [插件注册接口](../../src/include/coll_net.h#L134)

#### 共享池如何分区，GPU 怎样接收归约结果

CollNet 只支持 Simple。每池有发送和接收两个半区，半区各有 8 个 step，每个 step 给 `nChannels` 个通道预留空间。`sharedBuffersGet()` 计算 `slotSize = buffSizes[SIMPLE] / 8`，`offset = ((type * 8 + slot) * nChannels + channel) * slotSize`。`type=0` 是发送，`type=1` 是接收。实际进度按每组最多 **8 个 sub** 处理。组起点 + `subInGroup * args->chunkSize` 取得组内紧凑地址。**池预留槽容量与实际 group 里每份结果的字节跨度要分别看。**

接收这一片的完整次序如下。

1. **Recv Proxy 安排结果地址。** `recvProxyProgress()` 在接收半区计算组起点，把 `localBuff + offset` 放进 `reqFifo[group][buffSlot].recvBuff`。为防止覆盖前一片，按 group 和 step 管理可同时使用的槽位。
2. **Send Proxy 让本地 GPU 写入。** `sendProxyProgress()` 写发送侧 `offsFifo[buffSlot]`，发布 `head`，等待 GPU 写好该片的 `sizesFifo` 和 `tail`，然后检查 Recv Proxy 是否发布了 `recvBuff`。
3. **集合网络归约并写回。** 每组最后一个 sub 提交 `collNetIallreduce(collNetComm, sendAddress, recvBuff, count, dtype, redOp, sendMhandle, recvMhandle, request)`。`count` 由该组字节数除以元素字节数得出。完成时 `collNetTest()` 后清空 `reqFifo[group][buffSlot].recvBuff`，以此通知 Recv Proxy。
4. **Recv Proxy 把已完成槽交给 GPU。** 观察到 `recvBuff == NULL` 后，对非空 GDR 结果走可见性处理（`collNetIflush()` 或 GDRCopy 读）。结果可读后写 `offsFifo[buffSlot]`，执行同步屏障并推进 `tail`。GPU 用 `head` 反馈消费进度。
5. **GPU 原语从网络伪 peer 读取。** `RunWork<ncclFuncAllReduce, ..., NCCL_ALGO_COLLNET, NCCL_PROTO_SIMPLE>` 使用 `tree->out` 指向网络伪 peer。在 broadcast 线程组用连接号 0。若有下行 peer，`recvCopyDirectSend()` 从网络结果缓冲取数据，复制到本地输出并向机内后继发送。无下行 peer 则用 `recv()` 将结果写入本地输出。网络结果缓冲由 Simple 原语 `waitPeer()` 以 `buffs[SIMPLE] + offsFifo[step % 8]` 的字节地址读取。

源码：[池大小与分区](../../src/transport/coll_net.cc#L1097) · [Send Proxy 提交归约](../../src/transport/coll_net.cc#L2008) · [Recv Proxy 给插件结果地址](../../src/transport/coll_net.cc#L2317) · [Recv Proxy 发布结果给 GPU](../../src/transport/coll_net.cc#L2445) · [tree->out 赋值](../../src/graph/connect.cc#L733) · [CollNet 设备 AllReduce](../../src/collectives/device/all_reduce.h#L1302) · [插件接口](../../src/include/coll_net.h#L172)

同一个 `buffSlot` 在两个数组中有不同用途。`reqFifo[group][buffSlot]` 在两侧 CPU Proxy 之间共享。`offsFifo[buffSlot]` 由接收 Proxy 写入该通道的控制区，接收 GPU 只读取自己的字节偏移。收发采用相同内存类型时，图中的两个半区可以同属一个物理池。采用不同类型时，偏移各自从本方向的池基址起算。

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

**`union ncclLLFifoLine`**

| 成员 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `整体` | `union ncclLLFifoLine` | LL 读写的 16 字节数据行，同一行有多种访问视图。 [include/devcomm.h](../../src/include/devcomm.h#L137) |
| `data1` | `uint32_t` | 第一个 32 位数据字。 |
| `flag1` | `uint32_t` | 第一个数据字旁的 32 位进度标志，由发送原语写，接收原语与预期 flag 比较。 |
| `data2` | `uint32_t` | 第二个 32 位数据字。 |
| `flag2` | `uint32_t` | 第二个进度标志，接收代码同时检查两个标志。 |
| `v` | `uint64_t[2]` | 同一行作为两个 uint64_t 查看，适合按两个宽字搬运。 |
| `i4` | `int4` | 同一行作为 CUDA int4 向量查看，可一次处理 4 个 32 位字段。 |

**LL 用哪些有类型的变量定位数据行**。这里寻址的单位是整行 ncclLLFifoLine。

| 变量与所在函数 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `stepLines` | `const int` | 一槽有多少个 LL 数据行，协议字节数先除步数，再除每行字节数。 [源码](../../src/collectives/device/prims_ll.h#L48) |
| `recvStep` | `uint64_t[MaxRecv]` | 每个输入 peer 的接收步号，用于得到行偏移和期望 flag。 [源码](../../src/collectives/device/prims_ll.h#L94) |
| `sendStep` | `uint64_t[MaxSend]` | 每个输出 peer 的发送步号，用于计算要写的行及标志。 [源码](../../src/collectives/device/prims_ll.h#L98) |
| `recvBuff` | `union ncclLLFifoLine*[MaxRecv]` | 每个接收连接的 LL 协议区行指针基址。 [源码](../../src/collectives/device/prims_ll.h#L102) |
| `sendBuff` | `union ncclLLFifoLine*[MaxSend]` | 每个发送连接的 LL 协议区行指针基址。 [源码](../../src/collectives/device/prims_ll.h#L106) |
| `recvFlag(int i)` | `uint32_t` | 从第 i 个输入连接的 recvStep 计算 32 位标志。读取 flag1 和 flag2 时都与它比较。 [源码](../../src/collectives/device/prims_ll.h#L179) |

**LL128 用哪些有类型的变量定位数据行**。区域以 uint64_t* 寻址，一整行 16 项，最后一项是标志。

| 变量与所在函数 | 源码类型 | 赋值来源和具体用途 |
| --- | --- | --- |
| `stepSize` | `const int` | 一个槽占多少个 uint64_t 存储项，由 LL128 的协议容量换算。 [源码](../../src/collectives/device/prims_ll128.h#L58) |
| `flagThread` | `const bool` | 标记当前线程是否负责处理行的标志位置。 [源码](../../src/collectives/device/prims_ll128.h#L66) |
| `recvStep` | `uint64_t[MaxRecv]` | 每个接收 peer 的绝对步号。 [源码](../../src/collectives/device/prims_ll128.h#L127) |
| `sendStep` | `uint64_t[MaxSend]` | 每个发送 peer 的绝对步号。 [源码](../../src/collectives/device/prims_ll128.h#L131) |
| `recvBuff` | `uint64_t*[MaxRecv]` | 接收端 LL128 协议区基址。 [源码](../../src/collectives/device/prims_ll128.h#L135) |
| `sendBuff` | `uint64_t*[MaxSend]` | 发送端 LL128 协议区基址。 [源码](../../src/collectives/device/prims_ll128.h#L139) |
| `recvFlag(int i)` | `uint64_t` | 计算第 i 个接收 peer 当前应见到的标志，即它的 recvStep+1。 [源码](../../src/collectives/device/prims_ll128.h#L205) |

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
