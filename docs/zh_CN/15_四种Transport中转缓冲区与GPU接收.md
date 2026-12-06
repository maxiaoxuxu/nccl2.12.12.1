# NCCL 2.12.12 四种 Transport 的中转缓冲区与 GPU 接收

先看 [1. 四条路径共同使用的结构体](#connector-fields)，再按需要选 [2. P2P](#p2p)、[3. SHM](#shm)、[4. NET](#net)、[5. CollNet](#collnet)。每种传输先用一套表格讲结构体、成员和变量，再顺着图追分配、赋值和收发。表格第一列直接写源码声明，例如 `uint64_t *head`。后两列分别讲它存了什么、谁写进去、下一步拿它做什么。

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

先给下面的结构体同一个场景。rank 是参与这次通信的编号。GPU A 是 rank 0，GPU B 是 rank 1。A 在通道 0 发给 B 256 个 `float`。CPU 执行的准备和调度代码叫 Host，GPU 执行的代码叫 device。准备阶段先建立 A→B 的连接。应用每次调用时，再把这次要发的用户地址和数量交给 NCCL。

读图前只需要先认出三种对象。**`ncclTransport` 选函数**，回答这条边由哪套代码来接。**`ncclConnector` 保存一条连接的信息**，Host 在其中的 `conn` 填写 GPU 要用的地址。**`ncclWorkElem` 说明本次 GPU 要做什么**，例如写到哪个用户输出、总共几个元素。一个已建连接可以连续执行多次工作，每次应用仍可给出不同的输入和输出地址。第一次读收发流程时，可以先看设备连接表的 `buffs`、`head`、`tail`、`step` 四行，再按 2.2 到 2.5 跟一遍 P2P。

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

先跟下面这一个数字。以同进程的 P2P Write 为例，假设 A 的发送块起点是 `0x10000000`。`ncclSendMem` 的第一个字段是 `uint64_t head`，所以进度数字就放在这个地址。Host 建链时执行 `conn.head = &sendMem->head`，把地址放到 `conn` 里。B 读完槽 2 后执行 `*conn.head = 3`，此时 A 的发送块里那个数字由 2 变成 3。连接描述里的地址还指向原来的位置。以后 A 再使用槽 2，就会读到这个新进度。

看到 `*` 先问“这个地址指向什么”。`uint64_t *head` 指到一个 8 字节的数字。`void **ptrExchange` 指到一个 `void*` 槽，解引用一次得到槽里存的用户地址。看到数组先问每项是什么。`char *buffs[NCCL_NUM_PROTOCOLS]` 的每项都是一个协议区的起点。`int offsFifo[NCCL_STEPS]` 的每项则是一个字节偏移。

指针加法也要看类型。示例中的 Simple 区每槽 524,288 B。从协议区起点找槽 2，若指针是 `char*`，加 1,048,576。若是 `float*`，加 262,144。两种写法落在同一个地址，因为 `float*` 每加 1 就前进 4 B。这就是设备遇到字节偏移时，有的代码要先除以 `sizeof(T)` 的原因。

**`struct ncclTransport`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclTransport`（整体）** | 一种传输方式的可选操作集合。它在 Host 侧，P2P、SHM、NET、CollNet 各有一个这样的全局对象。 | `selectTransport()` 需要为一条连接选实现时，先问这类对象的 `canConnect`，再取 `send` 或 `recv` 中适合本端方向的函数。 [include/transport.h](../../src/include/transport.h#L233) |
| `const char name[4];` | 保存名称的 4 个字符位置。比如 `"P2P"` 用前三个位置存字母，第四个存字符串结束字符。 | 传输方式定义时就填好。Host 在日志或诊断中可以用它标出所选实现。 |
| `ncclResult_t (*canConnect)(int*, struct ncclTopoSystem* topo, struct ncclTopoGraph* graph, struct ncclPeerInfo*, struct ncclPeerInfo*);` | 存某个检查函数的地址。以 P2P 为例，指向检查两张 GPU 能否建立 P2P 连接的函数。 | Host 用本端、对端和拓扑信息调用它。函数返回的 `ncclResult_t` 说明检查本身是否成功，第一个 `int*` 的输出值才表示能不能选这个 transport。 |
| `struct ncclTransportComm send;` | 内嵌一组发送方向的函数地址。比如 P2P 这里的 `setup` 是 `p2pSendSetup`。 | A 连到 B 的发送端时，Host 把 `&transport->send` 保存在 A 的 `connector->transportComm`。 |
| `struct ncclTransportComm recv;` | 内嵌一组接收方向的函数地址。比如 P2P 这里的 `setup` 是 `p2pRecvSetup`。 | B 接 A 时选 `&transport->recv`。同一条 A→B 通信对应 A 的 send 和 B 的 recv。 |

<details>
<summary>逐成员看回调表、Host 连接、对端信息和通道类型</summary>

**`struct ncclTransportComm`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclTransportComm`（整体）** | 同一种传输、同一个方向的一组函数指针。P2P 的发送方向和接收方向各有自己的一组。 | `selectTransport()` 选好这一组以后，建链、释放或 Proxy 服务可以从同一个地方找到实际实现。 [include/transport.h](../../src/include/transport.h#L140) |
| `ncclResult_t (*setup)(struct ncclComm* comm, struct ncclTopoGraph* graph, struct ncclPeerInfo*, struct ncclPeerInfo*, struct ncclConnect*, struct ncclConnector*, int channelId, int connIndex);` | 准备本端资源用的函数地址。比如 P2P 发送侧用它算 `sendSize` 并请 Proxy 申请显存。 | Host 先调它。本端资源地址留在 `transportResources`，需要让对端知道的信息写到 `ncclConnect`。 |
| `ncclResult_t (*connect)(struct ncclComm* comm, struct ncclConnect*, int nranks, int rank, struct ncclConnector*);` | 收到对端信息后完成本端接线用的函数地址。 | 例如 P2P 的 A 用收到的 B 显存描述打开映射，再把 B 的协议区地址和同步字段地址装进 A 的 `conn`。 |
| `ncclResult_t (*free)(struct ncclConnector*);` | 释放本端传输资源的函数地址。 | 退出通信或回收连接时调用。P2P 在这里关本进程曾打开的 IPC 映射，原始显存由分配它的 Proxy 释放。 |
| `ncclResult_t (*proxySharedInit)(struct ncclProxyConnection* connection, struct ncclComm* comm, int nChannels);` | 可选的共享资源预初始化函数地址。 | 需要预建共享池的路径可以依据 `nChannels` 留好通道使用的空间。 |
| `ncclResult_t (*proxySetup)(struct ncclProxyConnection* connection, struct ncclComm* comm, void* reqBuff, int reqSize, void* respBuff, int respSize, int* done);` | Proxy 收到本端的初步资源请求时调用的函数地址。 | 从 `reqBuff` 读参数，必要时将结果写到 `respBuff`。例如 P2P 的请求里是一个 `int` 大小，回复里是显存基址和 IPC 句柄。 |
| `ncclResult_t (*proxyConnect)(struct ncclProxyConnection* connection, struct ncclComm* comm, void* reqBuff, int reqSize, void* respBuff, int respSize, int* done);` | 需要 Proxy 完成实际后端建链时调用的函数地址。 | 例如 NET 接收端在这里接受网络连接、准备本地缓冲并注册内存，把地址布局返回给 Host 的 `recvConnect()`。 |
| `ncclResult_t (*proxyFree)(struct ncclProxyConnection* connection, struct ncclComm* comm);` | Proxy 释放自己管理的分配、连接或注册记录的函数地址。 | 释放的是 Proxy 手上的资源，比如注册句柄或显存所有方的原始分配。 |
| `ncclResult_t (*proxyProgress)(struct ncclComm* comm, struct ncclProxyArgs*);` | 通信运行期间推进请求的函数地址。这里推进的意思是检查上一步完成了没有、哪些槽可以提交下一步。 | NET/CollNet 的 CPU Proxy 反复调它处理请求。P2P 的这一项为空，实际数据由 GPU 原语搬运。 |

**`struct ncclConnect`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclConnect`（整体）** | 一条建链消息的固定大小容器。两端把能让对方打开资源的信息填进去。 | 双方交换该记录后，接收方的 `connect()` 才知道要开哪个显存句柄或共享内存文件。 [include/transport.h](../../src/include/transport.h#L119) |
| `char data[CONNECT_SIZE];` | `CONNECT_SIZE=128` 个字节。P2P 可在这里放分配 rank、Read 标志和显存句柄，SHM 可放文件名后缀和大小。 | `setup()` 按自己对应的小结构写入。对端 `connect()` 按同一种小结构取回字段。真正的数据仍在之前申请的缓冲区中。 |

**`struct ncclConnector`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclConnector`（整体）** | 一个 rank 在一个通道上，到一个对端、一个方向的一条连接。例如 A 发给 B 的 Host 条目是 `channels[0].peers[1].send[0]`。 | Host 通过它找到资源和建链函数，再把其中供 GPU 收发用的 `conn` 随整条记录复制到 `devPeers` 的对应位置。 [include/devcomm.h](../../src/include/devcomm.h#L397) |
| `int connected;` | 一个整数标志。0 表示这条连接还需建立，1 表示建链标记已完成。 | Host 连接成功后写 1。下一次处理连接列表时据此跳过该项。 |
| `struct ncclProxyConnector proxyConn;` | 用于联系 CPU Proxy 的信息，例如负责本连接的 Proxy rank 和它返回的连接标识。 | Host 把它交给 `ncclProxyCall()`，让请求回到正确的 Proxy 资源。 |
| `struct ncclTransportComm* transportComm;` | 指向已选的那套方向函数。例如 A 的 P2P 发送连接指向 `&p2pTransport.send`。 | `selectTransport()` 先写入，后续从这里找到本端具体要执行的 `setup/connect/free`。 |
| `void* transportResources;` | 保存本端资源对象的地址，通用类型是 `void*`。例如 P2P 发送端实际放的是 `p2pSendResources*`。 | `p2pSendSetup()` 放入，`p2pSendConnect()` 和释放函数转回同一个具体类型，从中取显存地址或 IPC 映射地址。 |
| `struct ncclConnInfo conn;` | 保存 GPU 将要使用的协议区基址、进度地址和连接步数。这个成员直接装在 connector 里。 | Host Connect 填好地址，GPU 的 `loadRecvConn()/loadSendConn()` 从设备表取它，`waitPeer()` 用它找槽。 |
| `struct ncclComm *comm;` | 指向这一条连接所在的 Host 通信组。 | 建立连接时可从 `comm` 取到 `buffSizes[p]`，知道划分 LL、LL128、Simple 三段时各跳多少字节。 |

**`struct ncclProxyConnector`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclProxyConnector`（整体）** | Host 用来联系一条 Proxy 连接的小记录。CPU Proxy 是代表 GPU 调后端或轮询请求的 CPU 线程。 | Host 发 Setup、Connect 等消息时传它。Proxy 侧另有 `ncclProxyConnection` 保存自己的对象和资源。 [include/devcomm.h](../../src/include/devcomm.h#L369) |
| `int rank;` | 负责这个请求的 Proxy 属于哪个 rank。 | 用于定位服务端。P2P 如果指定中间 GPU 分配显存，可能会把请求发往那个 rank 的 Proxy。 |
| `int localRank;` | Proxy 在本机内的 rank 编号。跨整个 communicator 的 rank 可能更大。 | `ncclProxyConnect()` 由拓扑查出并填入，随后按它索引本机 Proxy 的 socket 或共享任务记录。 |
| `struct ncclProxyConnection* connection;` | Proxy 返回的一条连接标识，值是服务端对象的地址。 | Host 将这个值再发给 Proxy，让服务端查到同一条连接。跨进程时由持有该对象的 Proxy 使用这个地址。 |
| `struct ncclComm* comm;` | 指向发起请求的本地 Host 通信组。 | 通过它找到这个通信组对应的 Proxy 状态与连接信息。 |

**`struct ncclPeer`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclPeer`（整体）** | 当前通道视角下的一个对端。比如 A 的 `peers[1]` 是它在当前通道上对 rank 1 的全部方向连接。 | 先按对端 rank 找这条记录，再根据自己是发还是收取数组，由 `connIndex` 选数组下标。 [include/devcomm.h](../../src/include/devcomm.h#L555) |
| `struct ncclConnector send[NCCL_MAX_CONNS];` | 本 rank 向这个 peer 发数据的连接数组，`NCCL_MAX_CONNS=2`。 | 普通示例用 `send[0]`，CollNet 网络端点使用 `send[1]`。两项都属于发送方向。 |
| `struct ncclConnector recv[NCCL_MAX_CONNS];` | 本 rank 从这个 peer 收数据的连接数组，`NCCL_MAX_CONNS=2`。 | B 从 A 接收时取 B 的 `peers[0].recv[0]`，GPU 查设备表中的同一个下标。 |

**`struct ncclPeerInfo`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclPeerInfo`（整体）** | 一个 rank 的设备编号和运行环境信息。Host 交换它，是为了在真正分配前先知道两端在哪里。 | `canConnect()` 比较两端记录，例如 SHM 需要检查主机和共享内存设备是否匹配。 [include/transport.h](../../src/include/transport.h#L67) |
| `int rank;` | 通信组里的编号。例子里 A 是 0，B 是 1。 | 用它索引 peer 记录及发送、接收连接。 |
| `int cudaDev;` | 当前进程所见的 CUDA 设备号。CUDA 调用使用这种编号。 | 建立同机 GPU 访问或选择实际设备时用它。一个进程可以只看到设备 0，该进程的 NCCL rank 仍可能是 1。 |
| `int netDev;` | 端点记录中的网络设备编号字段。 | 建立某条 NET 连接时还会通过拓扑选择网卡，最终选择写入该连接自己的 `setupReq.netDev`。 |
| `int gdrSupport;` | 标记这个 GPU 支持不支持 GPUDirect RDMA。GPUDirect RDMA 允许支持的网卡访问显存数据。 | 拓扑会结合它和 GPU 到网卡的路径判断该连接能不能把网络中转区放显存。 |
| `uint64_t hostHash;` | 一个代表主机的数字。 | P2P、SHM 建链先看两边是否在同一台主机。 |
| `uint64_t pidHash;` | 一个代表进程的数字。 | P2P 映射判断是否需要打开 IPC 句柄时会比较两端进程。NET 也据此判断客户端和 Proxy 的地址能否直接共用。 |
| `dev_t shmDev;` | `/dev/shm` 所在的设备标识。 | 同机的两个进程还要检查这一项，SHM 才能确认能打开对方创建的共享段。 |
| `int64_t busId;` | 标识 GPU 在 PCI 拓扑中的位置。 | NCCL 用它查两块 GPU 之间的路径，再判断 P2P 是否适用。 |
| `struct ncclComm* comm;` | 本 rank 的 Host 通信组对象地址。 | 同进程初始化路径可以按这个地址找到本进程已有的通信组对象。 |
| `int cudaCompCap;` | GPU 计算能力的数值编码。 | 拓扑规则与算法能力判断可用这个值，例如 P2P Read 的默认选择条件之一。 |

**`struct ncclChannel`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclChannel`（整体）** | 一个通信通道的执行信息。它知道有哪些相邻 rank，连接信息放在哪，本通道还有哪些工作等 GPU 执行。 | 例如 GPU 按 `blockIdx.x=0` 找设备端的 channel 0，再从该通道取 `devPeers` 找连接。 [include/devcomm.h](../../src/include/devcomm.h#L880) |
| `struct ncclRing ring;` | Ring 算法的相邻 rank 和环顺序。 | 设备 Ring 原语借它确定从谁收、往谁发。 |
| `struct ncclTree tree;` | Tree 算法的父节点和子节点编号。 | 设备选树算法时借这些编号找收发连接。 |
| `struct ncclDirect collTree;` | CollNet 的机内收发关系及连接网络的一端。 | 网络接入 rank 用 `collTree.out` 找 `devPeers[nRanks]`。 |
| `int id;` | 通道号，例如 0。 | Host 建链以它定位到当前通道，也用它设置连接位图中的对应位。 |
| `struct ncclPeer* peers;` | Host 连接表的首地址，表中有 `nRanks+1` 项。 | 在 A 的通道 0，`peers[1].send[0]` 用于发往 B。Host 在这项中填 `conn`。 |
| `struct ncclPeer* devPeers;` | GPU 连接表的首地址，同样有 `nRanks+1` 项。 | 建链将已填写的 Host 项复制到同一位置。GPU 从 `devPeers[1].send[0].conn` 找到可读写的缓冲地址和进度地址。 |
| `struct ncclWork* workFifo;` | Host 准备工作描述时使用的队列地址。队列中的一项是 `ncclWork`。 | 应用每次调用集合通信时可向这里登记 GPU 要做什么，包括用户的输入、输出和数量。 |
| `int workCount;` | 本轮要提交的工作项数，由 Host 追加工作时维护。 |  |
| `size_t totalSize;` | Host 累计该通道本轮待处理的数据量，用于安排工作。 |  |
| `uint64_t workFifoTail;` | Host 处理到的工作队列写入位置。 | 需要提交下一项工作时，按队列长度选一个数组下标再写入。 |
| `uint16_t index;` | GPU 的工作队列读取位置。 | kernel 依次取工作项时更新。协议槽位置由连接的 `step` 单独计算。 |
| `struct ncclWork* workFifoGdr;` | 启用 GDRCopy 后得到的 CPU 地址，用它把工作描述写进相应显存。 |  |
| `struct ncclWork* workFifoDev;` | 设备 kernel 访问工作队列的地址。 | GPU 从这个视图读取待执行的工作项。连接地址则从 `devPeers` 查询。 |
| `void* gdrMemDesc;` | GDRCopy 工作队列的分配描述。 | 写工作和释放相关分配会使用它。 |
| `int data[0x80];` | 整个 union 的占位视图，用 0x80 个 int 固定通道结构的大小。 |  |

**本章用到的 Host ncclComm 成员**。通信组保存整套通道和协议大小。一个 connector 只保存其中一条连接。

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| `struct ncclChannel channels[MAXCHANNELS]` | Host 通道数组。 | 先选 channelId，才去其中的 peers 找连接。 [源码](../../src/include/comm.h#L293) |
| `struct ncclPeerInfo* peerInfo` | 按 rank 索引的端点信息数组，提供建链所需的进程及拓扑身份。 [源码](../../src/include/comm.h#L298) |  |
| `struct ncclTopoSystem* topo` | Host 持有的拓扑描述。 | P2P 检查 GPU 可达，NET 通过相关拓扑接口选网卡或 Proxy。 [源码](../../src/include/comm.h#L302) |
| `int rank` | 本地 rank 编号，和 CUDA 设备序号分别保存。 [源码](../../src/include/comm.h#L325) |  |
| `int nRanks` | 整个通信组有多少 rank。 | 分配连接表时额外为 CollNet 网络端点保留 peers[nRanks]。 [源码](../../src/include/comm.h#L329) |
| `int nChannels` | 用于集合算法的通道数。 | CollNet 共享池两半都按这个数分配空间。 [源码](../../src/include/comm.h#L441) |
| `int p2pnChannels` | Send/Recv 调度的通道数。 | NET 的共享池路径用这个量计算容量。 [源码](../../src/include/comm.h#L446) |
| `int buffSizes[NCCL_NUM_PROTOCOLS]` | Host 每个协议的数据区字节数。 | 由 computeBuffSizes() 写，之后 P2P、SHM、NET、CollNet 按各自规则使用。 [源码](../../src/include/comm.h#L460) |
| `struct ncclDevComm * devComm` | 设备通信组对象的地址，启动 kernel 时用到。 [源码](../../src/include/comm.h#L506) |  |
| `struct ncclDevComm hostDevComm` | Host 上保存的设备描述副本。 | 先在这里写 buffSizes 等，发布时复制到 GPU 可读的描述。 [源码](../../src/include/comm.h#L511) |
| `struct ncclProxyState proxyState` | Host 持有的 Proxy 状态，连接管理和后台收发进度都从它进入。 [源码](../../src/include/comm.h#L574) |  |

**从 Proxy 状态找到实际共享池**。下面几个成员说明 comm->proxyState.progressState 后面接的是哪一种资源。

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| `struct ncclProxyProgressState progressState` | Proxy 数据推进状态，保存活动任务和共享资源。 [源码](../../src/include/proxy.h#L583) |  |
| `struct ncclProxyPeer** localPeers` | 按本地 rank 保存的指针数组，NET 使用其中发送或接收的池。 [源码](../../src/include/proxy.h#L511) |  |
| `struct ncclProxySharedCollNet collNet` | CollNet 的共享状态，直接内嵌在 progressState 中。 [源码](../../src/include/proxy.h#L519) |  |
| `struct ncclProxyArgs* active` | 当前待推进的 Proxy 工作链表头。 [源码](../../src/include/proxy.h#L523) |  |

<a name="setup-argument-fields"></a>
**`selectTransport()` 怎样选到某个 connector**。例子中两端的 `channelId=0`、`connIndex=0`。A 的 `peer=1`，得到 `peers[1].send[0]`；B 的 `peer=0`，得到 `peers[0].recv[0]`。前者用发送模板参数 `type=1`，后者用接收模板参数 `type=0`。普通连接最后在设备表保留同样的下标。

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| `int type` | 函数模板参数，1 取发送，0 取接收。 [源码](../../src/transport.cc#L94) |  |
| `struct ncclComm* comm` | 当前 rank 的 Host 通信组，里面有各 channel 和 peerInfo。 [源码](../../src/transport.cc#L99) |  |
| `struct ncclTopoGraph* graph` | 这次为哪种拓扑图建链。 | NET 用它区分 graph 建链和可选共享池的 Send/Recv 路径。 [源码](../../src/transport.cc#L99) |
| `struct ncclConnect* connect` | 传给 setup 的交换记录地址，本端准备后发给对端。 [源码](../../src/transport.cc#L99) |  |
| `int channelId` | 通道编号。 | 先用它从 channels 找当前通道，再改其中的 peer。 [源码](../../src/transport.cc#L99) |
| `int peer` | 对端 NCCL rank，当作 peers 与 peerInfo 的数组下标。 [源码](../../src/transport.cc#L99) |  |
| `int connIndex` | 这个方向的连接条目下标，例如 send[0]。 | 运行时的中转槽由 step 另算。 [源码](../../src/transport.cc#L99) |
| `int* transportType` | 可选输出地址。 | 成功时将所选 transport 的整数编号写给调用者。 [源码](../../src/transport.cc#L99) |
| `struct ncclPeerInfo* myInfo` | 指向本 rank 的端点信息，canConnect() 用它判断本端条件。 [源码](../../src/transport.cc#L104) |  |
| `struct ncclPeerInfo* peerInfo` | 指向对端端点信息，与本端一起传给 canConnect()。 [源码](../../src/transport.cc#L109) |  |
| `struct ncclConnector* connector` | 从 Host peers[peer].send 或 recv 找出的连接表项，后续把选中的回调和资源挂在这里。 [源码](../../src/transport.cc#L115) |  |
| `struct ncclTransport * transport` | 当前正在尝试的传输类型，遍历 ncclTransports[] 时会改变。 [源码](../../src/transport.cc#L126) |  |
| `struct ncclTransportComm* transportComm` | 当前方式指定方向的函数表，成功后保存到 connector->transportComm。 [源码](../../src/transport.cc#L131) |  |
| `int ret` | 先设 0，再由 canConnect(&ret, ...) 写可用性结果。 | 非零才会调用这张表的 setup。 [源码](../../src/transport.cc#L136) |

**`ncclTransportP2pSetup()` 怎样挑通道并提交连接记录。**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| `uint32_t sendMask` | 取自 `comm->connectSend[sendPeer]`。 | 第 0 位有效时要处理通道 0 的发送连接。 [源码](../../src/transport.cc#L434) |
| `uint32_t recvMask` | 取自 `comm->connectRecv[recvPeer]`。 | 第 0 位有效时要处理通道 0 的接收连接。 [源码](../../src/transport.cc#L429) |

普通连接调用 `cudaMemcpyAsync()` 后等建链流完成。CollNet 使用同步拷贝。之后 `devCommSetup()` 把通道描述和 `hostDevComm` 复制到设备，kernel 从 `comm->devComm` 找到 channel，再在共享内存中引用该通道的 `devPeers`。源码：[建链复制](../../src/transport.cc#L512) · [CollNet 复制](../../src/transport.cc#L809) · [设备描述](../../src/init.cc#L633) · [kernel 选通道](../../src/collectives/device/common.h#L528)。

</details>

<a name="publication"></a>
### 1.2 GPU 等的数字，以及两个 FIFO

**两个相似的编号。** `connIndex=0` 用来选 `send[0]` 或 `recv[0]` 连接。`step=2` 时 `step%8=2`，用来选当前连接的槽 2。槽编号从 0 到 7，所以槽 2 是第 3 个位置。连接编号选哪条连接，槽编号选这条连接里的一块数据空间。

源码：[Host/设备连接字段](../../src/include/devcomm.h#L314) · [两个控制区](../../src/include/comm.h#L92) · [通道两张表](../../src/channel.cc#L66) · [选择 transport 回调](../../src/transport.cc#L99) · [普通连接复制到 GPU](../../src/transport.cc#L511) · [Simple 使用连接](../../src/collectives/device/prims_simple.h#L318)

<a name="typed-conn-info"></a>
#### 设备连接的成员表

**`struct ncclConnInfo`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclConnInfo`（整体）** | 一条设备连接的收发信息。它回答三件事：去哪里读写数据、去哪里等通知、这条连接已经用到哪一步。 | Host Connect 按 P2P、SHM、NET 或 CollNet 的内存布局填写这些地址，复制到设备连接记录后由 GPU 原语读取。 [include/devcomm.h](../../src/include/devcomm.h#L314) |
| `char *buffs[NCCL_NUM_PROTOCOLS];` | 数组按协议放地址，一项代表整个协议区的起点。0 是 LL，1 是 LL128，2 是 Simple。 | 例如 P2P Write 的 B 收到的 Simple 区基址是 `0x20531000`。第 2 槽用 GPU 可访问的基址再加 `1,048,576 B`，得到本片起点 `0x20631000`。 |
| `uint64_t *tail;` | 保存“数据已经写到哪一步”那个数字的地址。通过 `*tail` 才读到数字本身。 | P2P Write 时，A 写好第 2 槽才把 B 控制区里的 `*tail` 写为 3，B 等它至少为 3 才读。NET/CollNet 接收 Proxy 同样在数据可见后写进度。启用 GDRCopy 时可以绑定另一个同步地址。 |
| `uint64_t *head;` | 保存“前面哪些槽已经用完”那个数字的地址。例子里这个数字放在 A 的发送控制区。 | B 读完第 2 槽后把 A 发送控制区的 `*head` 写为 3。A 到第 10 步再次用第 2 槽时，检查 `*head + 8 >= 11`。NET 的本机进度也可能通过 `gdcSync` 的映射来交接。 |
| `int direct;` | 若干个整数标志位，告诉原语这条连接具备怎样的访问能力。比如 P2P 的直接读、直接写或 IPC。 | Setup 填 `NCCL_DIRECT_READ/WRITE`、`NCCL_IPC_READ/WRITE` 或 NET 的 `NCCL_DIRECT_NIC` 等标志。原语再结合调用路径决定本次是否使用用户缓冲直达。 |
| `int shared;` | 整数标志，记录当前连接是否选了共享数据池。 | NET Setup 同时把模式写给请求的 `req.shared` 与 `conn.shared`。设备访问时看到有效的 `offsFifo`，就按表中的字节偏移找本片。 |
| `void **ptrExchange;` | 保存一个 `void*` 槽的地址，因此类型有两层星号。那一个槽用于交接用户输入或输出地址。 | P2P Connect 保存 `&sendMem->ptrExchange`。运行时如果 A 直接写 B 的用户输出，由 B 把输出地址编码到槽里，A 取地址后清槽。 |
| `uint64_t* redOpArgExchange;` | 指向发送控制区两个 `uint64_t` 槽的第一项。这两个槽传的是归约所需的一个数，比如相加前乘以 2 的乘数。 | 直接读 A 的用户输入并归约时，A 将数值拆成高低两段写进去，B 收到后拼回，再清空槽。 |
| `int *sizesFifo;` | 指向一组 `int` 数字。每个位置保存该槽本次实际要发多少字节，例如第 2 项为 1,024。 | NET/CollNet 的发送 GPU 写长度，发送 Proxy 取这个长度交给后端。NET 发送侧常用 `-1` 表示这项还没有待发长度。 |
| `int *offsFifo;` | 指向一组 `int` 数字。每个数字表示本片距共享池起点多少字节。 | NET 共享或 CollNet 路径由 Proxy 先选本片的地址再写偏移。GPU 从 `buffs[协议]` 起，加这个字节距离找到这一片。 |
| `uint64_t step;` | 一个当前连接自己的绝对步号。它可以一直增加，槽号只取 `step % 8`。 | Simple 原语加载连接时得到它并按片步数规则对齐，完成后把推进的值写回，让下一个工作接着使用。比如第 2 步和第 10 步都用槽 2。 |
| `uint64_t llLastCleaning;` | 为 LL 清理相关的状态预留的字段。 | 本章走到的 Simple 收发只用自己的 `step`、`head` 和 `tail`。LL 路径由 `sendStep`、`sendConnHead` 和 `NCCL_LL_CLEAN_MASK` 判断清理时机。 |

<details>
<summary>两个控制结构的成员、字节偏移和 4,096 B 来源</summary>

本节取常见 64 位 ABI，`sizeof(uint64_t)=8`、`sizeof(void*)=8`、`sizeof(int)=4`，并代入 `CACHE_LINE_SIZE=128`。发送字段排到 288 B、接收字段排到 196 B。`pad3` 和 `pad4` 是各自 union 的 4,096 B 占位，因此两个结构的 `sizeof` 都为 4,096 B。

**`struct ncclSendMem`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclSendMem`（整体）** | 发送侧控制内存的实际布局。结构中有存进度的数值，也有为直接交换用户地址所留的位置。 | P2P Write 时，这块控制内存由 A 侧申请。B 读完数据后，经自己映射出的地址更新其中的 `head`。 [include/comm.h](../../src/include/comm.h#L92) |
| `uint64_t head;` | 实际保存已消费到哪一步的 64 位数值，布局在偏移 0，长 8 B。 | 本例 B 读完第 2 槽写 3。A 读这个值来决定旧槽是否可以覆盖。 |
| `char pad1[CACHE_LINE_SIZE-sizeof(uint64_t)];` | 紧跟 `head` 的 120 字节填充。 | 让下一个字段 `ptrExchange` 从偏移 128 B 开始。 |
| `void* ptrExchange;` | 一个实际存 `void*` 的槽，在偏移 128 B，占 8 B。 | P2P 直达时一端向这个槽发布用户地址，另一端取走并清空。普通经中转区的传输用 `buffs[]` 定位数据。 |
| `uint64_t redOpArgExchange[2];` | 两个实际存数字的槽，在偏移 136 B、144 B，各占 8 B。 | 归约参数的低 32 位与高 32 位各占一项，每项带就绪位。接收者读两项，再拼成原始 64 位参数。 |
| `char pad2[CACHE_LINE_SIZE-sizeof(void*)-2*sizeof(uint64_t)];` | 从偏移 152 B 开始的 104 B 填充。 | 使后续 `offsFifo` 从偏移 256 B 开始。 |
| `int offsFifo[NCCL_STEPS];` | 在偏移 256 B 预留的 8 个整数，占 32 B。 | 这里是发送控制结构自身的成员，本章 NET/CollNet 设备连接中的同名指针实际绑定到 `ncclRecvMem.offsFifo`。 |
| `char pad3[MEM_ALIGN];` | 覆盖同一 union 的 4,096 B 字节数组，从偏移 0 开始。 | 它与其他字段共享同一片空间，决定了这个控制结构在本例中的 `sizeof`。算申请量时用这个结构的总大小。 |

**`struct ncclRecvMem`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclRecvMem`（整体）** | 保存发布进度和逐槽交接信息的实际内存。里面的 `tail` 是数字，两个 FIFO 是整数数组。 | P2P/SHM 的接收侧用其中的 `tail`。NET/CollNet 也在本地建立这样的控制区，用于 GPU 与本机 Proxy 之间交接。 [include/comm.h](../../src/include/comm.h#L144) |
| `uint64_t tail;` | 数值本身，位于偏移 0，占 8 B。 | P2P A 完成写入后更新 B 的这项，NET 接收 Proxy 在数据到达且可读之后更新本机这一项。 |
| `char pad1[CACHE_LINE_SIZE-sizeof(uint64_t)];` | 在偏移 8 B 的填充，长 120 B。 | 让后面的长度数组从偏移 128 B 开始。 |
| `int sizesFifo[NCCL_STEPS];` | 从偏移 128 B 起的 8 个整数，依次保存 8 个槽的有效长度。 | 发送 GPU 例如写入 `sizesFifo[2]=1024`，发送 Proxy 据此提交 1,024 B 的发送请求。 |
| `int offsFifo[NCCL_STEPS];` | 从偏移 160 B 起的 8 个整数，依次保存 8 个槽在共享池里的字节位置。 | 例如 NET 共享算例的 Proxy 给第 2 项写 6,553,600，GPU 从池基址加这个字节值找到对应片段。 |
| `int flush;` | 结构保留的 4 字节字段，偏移 192 B。 | 本章走到的可选 GDRCopy 可见性处理使用 Proxy 自己的 `gdcFlush` 地址。 |
| `char pad4[MEM_ALIGN];` | 覆盖同一 union 的 4,096 B 数组，起点偏移为 0。 | 该数组决定结构占用的整块尺寸，因此紧接控制区放数据时，数据从第 4,096 个字节的偏移处开始。 |

</details>

<details>
<summary>Host 工作参数和 GPU 工作项的成员表</summary>

<a name="work-input-fields"></a>
**`struct ncclInfo`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclInfo`（整体）** | Host 为这次 API 调用保存的一份参数与计算结果。一次 256 元素的 Broadcast 就会有一份这样的本次工作信息。 | API 入口先填用户指针、元素数、类型等，Host 调度补齐算法和协议。`computeColl()` 再把 GPU 所需字段写入工作项。 [include/info.h](../../src/include/info.h#L83) |
| `ncclFunc_t coll;` | 操作类型，例如 ncclFuncBroadcast，参与选择设备函数。 | 本例 `ncclFuncBroadcast`。 |
| `const char* opName;` | 指向操作名字符串，例如 Broadcast，给 TRACE 和日志标出具体 API。 | 本例是 `"Broadcast"`。 |
| `const void* sendbuff;` | 应用给的输入起点。例子中指向用户数组第 1024 个元素。 | `computeColl()` 把该值带入设备工作项，原语从这个用户地址起读。 |
| `void* recvbuff;` | 应用给的输出起点。例子中指向接收数组第 1024 个元素。 | 该值带入设备工作项，GPU 将本次结果写到这里。 |
| `size_t count;` | API 指定的元素个数，示例为 256。 | `count` 乘每个元素的字节数才得到 1,024 B。工作项里的 `count` 仍是 256。 |
| `ncclDataType_t datatype;` | 每个元素是什么类型，示例为 `ncclFloat32`。 | Host 用它算 4 B 的元素大小，设备由相应模板按 `float` 读写。 |
| `ncclRedOp_t op;` | API 给的归约操作，例如 ncclSum。 | Broadcast 的初始化也填它，但 Broadcast 原语执行复制。 本例初始化为 `ncclSum`，Broadcast 的数据路径只复制。 |
| `int root;` | Broadcast 中是根 rank。 | Send/Recv 调度复用该字段来标记对端。 本例为 rank 0，即 A。 |
| `ncclComm_t comm;` | 应用提交工作的通信组句柄，类型 ncclComm_t 是指向 ncclComm 的指针别名。 |  |
| `cudaStream_t stream;` | CUDA 流句柄。 | 决定这次 NCCL 操作在哪条 CUDA 流上排队。 |
| `int chunkSteps;` | 一个 chunk 占几个传输步，最初来自对应集合操作常量，供调度计算。 | 本例 `BROADCAST_CHUNKSTEPS=1`。 |
| `int sliceSteps;` | 一片占几个传输步。 | Broadcast Simple 的例子用 1。 本例 `BROADCAST_SLICESTEPS=1`。 |
| `ncclDevRedOpFull opFull;` | Host 把归约操作转换为设备侧归约种类和参数形式后保存在这里。 |  |
| `int algorithm;` | Host 选定的算法编号，本例是 Ring。 | 决定谁在哪一跳向谁收发。与 `protocol` 一起选择 GPU 函数入口。 |
| `int protocol;` | Host 选定的协议编号，本例是 Simple。 | 决定使用 `conn.buffs[2]`，以及 GPU 如何判断该槽准备好。 |
| `ncclPattern_t pattern;` | 这次操作的通信形态；Host 据此选择哪些边需要 Proxy，以及每轮怎么推进。 |  |
| `int nChannels;` | 本次操作用多少通道。 | Host 填给工作项，GPU 用它分配用户数组的工作范围。 本例假设工作用 1 个通道，编号 0。 |
| `int nThreads;` | 本次操作用多少线程。 | 转成 work header 的 warp 数，参与设备线程角色安排。 |
| `size_t nBytes;` | 本次工作全部有效数据的字节长度，例子中为 1,024。 | CPU 根据 `count` 与类型计算。中转区预留容量由各协议的 `buffSizes[]` 决定。 |
| `int nstepsPerLoop;` | 一个集合算法循环包含的传输步数，Host 用它计算 Proxy 需要推进几步。 | 本例 Broadcast 流水形态每轮 1 步。 |
| `int nchunksPerLoop;` | 一个循环覆盖几个 chunk，参与计算本操作 Proxy 步数。 | 本例 Broadcast 流水形态每轮 1 个 chunk。 |
| `int chunkSize;` | 这份 Host 描述中的字段，Send/Recv 调度计算其字节大小。 | Broadcast 设备端同名变量要按该函数自己的类型和单位读。 |
| `int channelId;` | Send/Recv 调度为当前分段选的通道编号，用于找到该通道的任务和连接。 |  |

**`struct ncclWorkElemHeader`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclWorkElemHeader`（整体）** | GPU 先看的工作项开头。这里给出它接下来执行哪个函数、按什么结构读后面的字段。 | Host 入队时填写。kernel 读取后才解释其后的普通集合工作、Send/Recv 工作或已注册缓冲的工作。 [include/devcomm.h](../../src/include/devcomm.h#L635) |
| `uint16_t funcIndex;` | 设备函数表下标。 | Host 根据操作、算法、协议、元素类型等算出该下标。GPU 用它选择实际执行的函数。 |
| `enum ncclWorkElemType type;` | 后面的工作项属于哪种格式。 | GPU 读出它后，在 `ncclWork` 的几种 union 视图中选正确的一种。 |
| `unsigned nWarps:5;` | 5 位无符号字段，保存本工作需要多少组 32 个线程。 | 原语将它乘 32 得到本次工作包含的线程数。 |
| `unsigned isLast:1;` | 只有一位，标记当前工作是不是这批的最后一项。 | GPU 执行完当前项后使用它判断是否继续取下一项。 |

**`struct ncclWorkElem`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclWorkElem`（整体）** | GPU 即将执行的一小份工作说明，包含本次用户地址、元素数、算法入口等。 | Host 入队时填写，kernel 取到后提供给原语。原语再用设备连接表找到这次需要的中转区。 [include/devcomm.h](../../src/include/devcomm.h#L669) |
| `struct ncclWorkElemHeader header;` | 执行入口和工作类型。 | 设备先看 header，再按普通集合工作解析后续字段。 |
| `uint8_t regUsed;` | 是否带有已经打开映射的其他 GPU 用户缓冲地址。 | 直达分支若使用注册工作项，可以从 `ncclWorkElemReg` 使用已为当前进程准备好的对端地址。 |
| `uint8_t direct;` | 本工作使用的直达传输标志，供相应集合算法的设备线程组使用。 |  |
| `uint8_t redOpArgIsPtr;` | 为真时 redOpArg 中的位模式代表地址，kernel 在执行归约前解引用。 |  |
| `const void * sendbuff;` | 本次要读的用户输入起点。 | Host 从 `ncclInfo.sendbuff` 复制过来，原语再加本次工作的元素偏移来取输入。 |
| `void * recvbuff;` | 本次要写的用户输出起点。 | Host 从 `ncclInfo.recvbuff` 复制过来。接收原语把从中转槽读出的数据写入该地址对应的用户区间。 |
| `size_t count;` | 本次工作描述的元素数，例如 256。 | 设备 `runRing()` 读为 `size`，根据当前循环、通道和剩余量算出实际的 `nelem`。 |
| `size_t lastChunkSize;` | Host 计算后交给对应算法的尾块或实际块大小参数，以元素为单位。 |  |
| `uint32_t root;` | 集合操作的 root 编号，Broadcast 按它判断根、末端和中间转发 rank。 |  |
| `uint8_t bid;` | 这个通道在本次工作分片中的位置。 | Host 入队时填写。设备计算用户数组的分片起点时用它。block 的通道编号来自 `blockIdx.x`。 |
| `uint8_t nChannels;` | 参加本工作的通道数，用来划分一次循环处理的数据范围。 |  |
| `uint64_t redOpArg;` | 64 位参数位置，可能装数值的编码，也可能装参数的地址。 | 如果 `redOpArgIsPtr` 为真，kernel 先从指定位置读出参数。归约路径随后使用这个数，比如先乘一个系数。 |
| `uint64_t pad;` | 布局补位，保持工作项布局满足源码的尺寸约束。 |  |

**`struct ncclDevRedOpFull`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclDevRedOpFull`（整体）** | Host 将公开 API 的归约操作翻译后的设备侧信息。 | [include/collectives.h](../../src/include/collectives.h#L51) |
| `ncclDevRedOp_t op;` | 设备归约操作枚举，Host 用它选对应 kernel 函数。 |  |
| `bool scalarArgIsPtr;` | 表明下面的 64 位值是标量本身，还是必须在设备上读取的标量地址。 |  |
| `uint64_t scalarArg;` | 实际参数或参数地址的 64 位存储，复制到 ncclWorkElem.redOpArg 后交给设备处理。 |  |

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

A 与 B 各管理一块显存。先读 `ncclP2pBuff`，它回答“申请后返回什么”；再看 `p2pConnectInfo`，它回答“对端需要知道什么”；最后看两种 `Resources`，它们回答“本端留下哪些地址供建链、收发和释放”。

**`struct ncclP2pBuff`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclP2pBuff`（整体）** | 一块 P2P 显存的分配结果。申请者既给出本进程知道的地址，也给出其他进程可用来打开映射的句柄。 | `p2pProxySetup()` 填它，Host 收到后把它放在 `p2pConnectInfo`，对端的 `p2pMap()` 再取出来。 [transport/p2p.cc](../../src/transport/p2p.cc#L21) |
| `void* directPtr;` | 负责申请的进程中，这块显存的起始地址。 | `ncclCudaCalloc()` 将起点写在这里。同进程可访问该显存时使用这个地址。分配者也保留它用于最终释放。 |
| `cudaIpcMemHandle_t devIpc;` | CUDA IPC 句柄。它是识别这块分配的一份 CUDA 信息。 | `cudaIpcGetMemHandle()` 从已分配地址生成它。另一个进程调 `cudaIpcOpenMemHandle()` 时用它取得自己进程中的可访问地址。 |

**`struct p2pConnectInfo`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct p2pConnectInfo`（整体）** | P2P Setup 要发给对端的一份建链描述。这个结构承载信息，本片数据位于另外申请的显存区。 | 两边各自写好后交换。Connect 根据其中的 rank、读写布局和句柄打开对端的分配。 [transport/p2p.cc](../../src/transport/p2p.cc#L36) |
| `int rank;` | 实际申请这块资源的 rank。常规例子中 A 的描述填 0，B 的填 1。 | 选中中间 rank 代为分配时这里填中间 rank。对端映射时按此值查分配方的 `peerInfo`。 |
| `int read;` | 决定 Simple 中转区放在哪端的整数标志。示例 Write 为 0，Simple 放 B。Read 为 1，Simple 放 A。 | Setup 用它算出哪边要多申请 Simple 的字节数，Connect 也用它挑协议区基址。`NCCL_P2P_READ_ENABLE` 可覆盖默认选择，`graph && connIndex == 1` 时 Setup 设为 0。 |
| `struct ncclP2pBuff p2pBuff;` | 内嵌的 `ncclP2pBuff`，有显存地址和 IPC 句柄。 | 本端 Proxy 申请后回填，对端按进程关系使用合适信息，得到在本进程可访问的映射。 |

**`struct p2pSendResources`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct p2pSendResources`（整体）** | A 的 Host 发送 connector 保存的一份管理记录。它让后续函数找得到自己发送块的地址和需关闭的 IPC 映射。 | Setup 建立后放到 `send->transportResources`，Connect 和 Free 再以 `p2pSendResources*` 取回。 [transport/p2p.cc](../../src/transport/p2p.cc#L56) |
| `struct ncclSendMem* devMem;` | A 进程看到的 A 发送块地址，指向 `ncclSendMem`。 | Setup 时映射本端分配得到。A 的 Connect 从 `devMem->head` 取同步字段地址。Read 模式下，Simple 区从 `devMem+1` 后开始。 |
| `void* sendMemIpc;` | A 进程为发送块打开的 IPC 映射起点。同进程直接访问时可以为空。 | Setup 使用 IPC 打开该块时记入，释放连接时关闭这个映射。 |
| `void* recvMemIpc;` | A 进程为 B 的接收块打开的 IPC 映射起点。 | A 的 Connect 导入 B 的块时登记。释放连接时用这个映射首址关闭，不需要重新计算协议区地址。 |

**`struct p2pRecvResources`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct p2pRecvResources`（整体）** | B 的 Host 接收 connector 保存的一份管理记录，作用与 A 的发送资源匹配，具体指针类型对应接收块。 | Setup 将它放入 `recv->transportResources`。Connect 用它得到本地 `tail` 和各协议区地址，Free 用它处理映射。 [transport/p2p.cc](../../src/transport/p2p.cc#L75) |
| `struct ncclRecvMem* devMem;` | B 进程看到的 B 接收块地址，指向 `ncclRecvMem`。 | B 侧 Connect 取 `&devMem->tail`。Write 模式下，控制区之后接 LL、LL128、Simple，从 `devMem+1` 开始按协议大小分段。 |
| `void* sendMemIpc;` | B 进程为 A 的发送块打开的 IPC 映射起点。 | B 的 Connect 导入 A 的块后记录，Free 据此关闭这个映射。 |
| `void* recvMemIpc;` | B 进程为接收块打开的 IPC 映射首址。直接访问时可为空。 | 本地接收块经 IPC 导入时记录它，释放连接时使用。 |

<a name="p2p-object-fields"></a>
<details>

<summary>逐变量看 P2P Setup、Connect 和 Proxy 参数</summary>

**P2P 申请、映射与回填用到的变量**。两个 Connect 都有 remDevMem，因通信方向不同，声明指向不同的结构。

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| `void** devMem` | 一处可以写回指针的位置。参量值例如 `&resources->devMem`。 | `p2pMap()` 把 CUDA 映射得到的地址写进 `*devMem`，也就是调用者的 `resources->devMem`。这样函数返回后调用者就取得了映射地址。 [源码](../../src/transport/p2p.cc#L430) |
| `void** ipcPtr` | 一处用来登记 CUDA IPC 打开结果的位置。 | 跨进程用 IPC 打开时，把映射首址记到 `*ipcPtr`，释放时可以关闭。直接使用同进程地址时这里写空。 [源码](../../src/transport/p2p.cc#L430) |
| `int useRead` | p2pGetInfo() 给出的读写选择。 | Setup 写入 info->read，再按连接条件修正。 [源码](../../src/transport/p2p.cc#L530) |
| `int intermediateRank` | p2pGetInfo() 返回实际分配所在的中间 rank。 | 为 -1 时由本端分配。 [源码](../../src/transport/p2p.cc#L530) |
| `struct p2pConnectInfo* info` | Setup 把通用记录 connectInfo 按 P2P 布局解释，然后填 rank、read 和 p2pBuff。 [源码](../../src/transport/p2p.cc#L538) |  |
| `int sendSize` | 这次请求 A 侧分配多少字节。 | Write 先用控制头的 4,096 B，按 2 MiB 向上对齐后把 2 MiB 交给 Proxy。Read 才会先加 Simple 的容量。 [源码](../../src/transport/p2p.cc#L552) |
| `int recvSize` | 这次请求 B 侧分配多少字节。 | Write 先加控制头与三个协议区，得 9,637,888 B，再向上对齐成 10 MiB 发给 Proxy。 [源码](../../src/transport/p2p.cc#L671) |
| `struct ncclRecvMem* remDevMem` | A 进程所看到的 B 接收块起点。 | `p2pSendConnect()` 解读 B 的描述并映射出它。A 用 `remDevMem->tail` 的地址通知 B，Write 的协议区从 B 这块控制头之后开始。 [源码](../../src/transport/p2p.cc#L744) |
| `struct ncclSendMem* remDevMem` | B 进程所看到的 A 发送块起点。 | `p2pRecvConnect()` 解读 A 的描述并映射出它。B 通过 `&remDevMem->head` 告诉 A 本片已经读完。 [源码](../../src/transport/p2p.cc#L824) |
| `char* buff` | 当前正要填的协议区起点，是按字节加偏移的 `char*`。 | 起点是接收头后面。先填 LL，再加 524,288 B。填 LL128 后再加 4,915,200 B，到 Simple 起点。 [源码](../../src/transport/p2p.cc#L757) |
| `void* reqBuff` | Proxy 收到的请求参数所在地址。此处那块参数内放的是一个 `int` 型申请字节数。 | P2P Proxy 校验 `reqSize` 后，转成 `int*` 取出 2 MiB 或 10 MiB。随后用这个数字申请另一块显存。 [源码](../../src/transport/p2p.cc#L961) |
| `int reqSize` | 请求消息本身占多少字节。本例请求里只有一个 `int`。 | 要求等于 `sizeof(int)`。请求消息占用的字节数和它请求分配的显存容量分别由这个值与 `size` 表示。 [源码](../../src/transport/p2p.cc#L961) |
| `void* respBuff` | 回填答复所用的缓冲地址。里面将写入 `ncclP2pBuff`。 | Proxy 申请后把显存起点和 IPC 句柄填进去。调用者据此建立当前进程可访问的映射。 [源码](../../src/transport/p2p.cc#L961) |
| `int respSize` | 输出区域的长度，用于校验能容纳一条完整的 ncclP2pBuff。 [源码](../../src/transport/p2p.cc#L961) |  |
| `int* done` | Proxy Setup 完成标志的地址，申请和句柄准备完成后执行 *done=1。 [源码](../../src/transport/p2p.cc#L961) |  |
| `int size` | 从请求中读出的对齐后显存长度。 | 例如 A 的 Send Setup 发来 2,097,152，Proxy 用这个值调 `ncclCudaCalloc()`。 [源码](../../src/transport/p2p.cc#L967) |
| `struct ncclP2pBuff* p2pBuff` | respBuff 的具体类型，下一行让 allocator 回填 directPtr，随后导出 devIpc。 [源码](../../src/transport/p2p.cc#L973) |  |
| `cudaError_t res` | cudaIpcGetMemHandle() 返回的 CUDA 状态，失败时走清理和报错路径。 [源码](../../src/transport/p2p.cc#L980) |  |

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

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| `const int tid` | 当前线程在原语使用的线程组内编号，构造后固定，决定它承担等待、发布或搬运角色。 [源码](../../src/collectives/device/prims_simple.h#L72) |  |
| `int nthreads` | 本原语实际使用的线程数。 [源码](../../src/collectives/device/prims_simple.h#L77) |  |
| `int nworkers` | 参加搬运的线程数，由 nthreads 和发送发布线程的保留安排计算。 [源码](../../src/collectives/device/prims_simple.h#L82) |  |
| `const int stepSize` | 协议区两槽之间隔多少个 `T` 元素。对 `float` 而言，524,288 B 是 131,072 个元素。 | `connEltsFifo` 是 `float*` 时，从区起点寻找槽 2，可加 `2 * 131072` 个元素。 [源码](../../src/collectives/device/prims_simple.h#L87) |
| `Fan fan` | 模板参数 Fan 的实例，保存或给出原语实际有几个收发 peer。 [源码](../../src/collectives/device/prims_simple.h#L92) |  |
| `int index` | 本线程负责的 peer 顺序编号，用它索引 srcs/dsts 与连接指针。 [源码](../../src/collectives/device/prims_simple.h#L97) |  |
| `int flags` | 线程角色及功能位集合，例如等待接收、发布接收、启用 offsFifo。 | 代码按位判断执行哪段逻辑。 [源码](../../src/collectives/device/prims_simple.h#L102) |
| `int group` | 该原语使用 ncclShmem.groups 中哪组临时指针，并参与选择块内同步编号。 [源码](../../src/collectives/device/prims_simple.h#L107) |  |
| `uint64_t step` | 当前连接轮到第几步。 | 原语加载 `conn->step` 后计算槽号 `step % 8`。例如 2 与 10 都是槽 2，但需要等的进度不同。 [源码](../../src/collectives/device/prims_simple.h#L112) |
| `int * connOffsFifoPtr` | Proxy 填写的共享池偏移数组的首地址。 | 例如取第 2 项得到 6,553,600 B。因为目标基址是 `T*`，先将这个数字除以 `sizeof(T)` 再加到指针。 [源码](../../src/collectives/device/prims_simple.h#L117) |
| `T * userBuff` | 用户输入或输出的元素指针，供输入或输出角色计算本片用户地址。 [源码](../../src/collectives/device/prims_simple.h#L128) |  |
| `T * connEltsFifo` | 这个协议区的元素指针。例如 Simple 浮点接收把 `conn.buffs[2]` 从 `char*` 转为 `float*`。 | GPU 在这个指针上按元素算当前槽的地址，随后把本片真正的起点放进 `srcs[]` 或 `dsts[]`。 [源码](../../src/collectives/device/prims_simple.h#L133) |
| `int volatile * connSizesFifoPtr` | 一组发送长度数值的地址。 | 发送 GPU 在本片有 256 个 `float` 时，向槽 2 写 1,024。等待此片的本机 Proxy 看到后能按这个长度提交。 [源码](../../src/collectives/device/prims_simple.h#L145) |
| `T * directBuff` | 直达分支选择的用户缓冲元素指针。 | waitPeer() 以它为基址再加元素偏移。 [源码](../../src/collectives/device/prims_simple.h#L150) |
| `uint64_t volatile * connStepPtr` | 本线程本次应该访问的进度数值的位置。 | B 的等待接收线程令它等于 `conn.tail`，通过 `*connStepPtr` 读是否已经到 3。B 的接收完成线程用的地址则是 `conn.head`，用来写 3 告知已读完。 [源码](../../src/collectives/device/prims_simple.h#L156) |
| `uint64_t connStepCache` | 刚从进度地址读回的数值。例如 B 等待时先读到 2。 | 等待循环拿该值与 `step+StepPerSlice=3` 比较，达不到就重读地址。这一读数只保存在等待线程的局部状态中。 [源码](../../src/collectives/device/prims_simple.h#L161) |
| `intptr_t dstIx` | 接收目标用户数组内的位置，按元素计，直达目标分支会使用。 [源码](../../src/collectives/device/prims_simple.h#L318) |  |
| `intptr_t remoteIx` | 从对端直接取或写用户缓冲时使用的元素索引。 [源码](../../src/collectives/device/prims_simple.h#L318) |  |
| `int offset` | 该原语在本次工作内部已经推进过的元素数，参与地址加法。 [源码](../../src/collectives/device/prims_simple.h#L318) |  |
| `int nelts` | 本次准备处理多少个元素，乘 sizeof(T) 后写入网络发送长度槽。 [源码](../../src/collectives/device/prims_simple.h#L318) |  |
| `void ** ptrs` | 当前要填的片段地址数组的起点。 | 接收时选 `srcs`，填本片的读取位置。发送时选 `dsts`，填本片的写入位置。负责搬运的线程同步后才使用它。 [源码](../../src/collectives/device/prims_simple.h#L363) |
| `int sliceSize` | 当前小片的元素数，先从每步容量与步数算初值，再按本次 nelem 调整和截断。 [源码](../../src/collectives/device/prims_simple.h#L577) |  |

**`struct ncclShmemGroup`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclShmemGroup`（整体）** | 一个 GPU block 内，同一组线程共用的连接和本片地址。几个线程分别寻找地址，负责复制的其他线程需要看到找到的结果。 | 例如 B 的等待接收线程算出槽 2 的地址后填到 `srcs[0]`，负责复制的线程随后靠它找到读取起点。 [collectives/device/common.h](../../src/collectives/device/common.h#L319) |
| `ncclConnInfo *recvConns[NCCL_MAX_DIRECT_ARITY];` | 本组使用的设备接收连接地址列表。 | `loadRecvConn()` 将找到的 `ncclConnInfo*` 写入。原语结束时可通过这里找到正确的连接并保存步数。 |
| `ncclConnInfo *sendConns[NCCL_MAX_DIRECT_ARITY];` | 本组使用的设备发送连接地址列表。 | `loadSendConn()` 填写对端对应的一项。 |
| `void* srcs[NCCL_MAX_DIRECT_ARITY+1];` | 本片读取起点的指针数组。例如 B 的 `srcs[0]` 可指向中转槽 2。 | 等待线程选出本片地址后写入，做复制或归约的线程同步后按这里的指针读取。 |
| `void* dsts[NCCL_MAX_DIRECT_ARITY+1];` | 本片写入起点的指针数组。例如 B 的 `dsts[0]` 可指向自己的用户输出。 | 负责确定目标地址的线程写入，搬运线程读这个地址作为目标。 |
| `int totalSendSize[NCCL_MAX_SLICE_PER_CHUNK];` | scatter/gather 路径用来累计发送元素数的数组。 | 发布进度时用它判断本片是否确实写了数据，以及是否需要相应的内存顺序处理。 |

**`struct ncclShmemData`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclShmemData`（整体）** | 当前 GPU block 共用的工作记录。 | [collectives/device/common.h](../../src/collectives/device/common.h#L352) |
| `uint64_t ll128warp[NCCL_LL128_MAX_NTHREADS/WARP_SIZE][NCCL_LL128_SHMEM_ELEMS_PER_THREAD*WARP_SIZE];` | LL128 原语需要的按 warp 分组的临时数组，与下面的 groups 共享同一段存储。 |  |
| `struct ncclShmemGroup groups[NCCL_MAX_GROUPS];` | Simple 原语按 group 取得各线程组的指针列表和连接记录。 |  |
| `uint64_t redOpArgs[NCCL_MAX_DIRECT_ARITY+1];` | 各输入使用的归约参数；本地参数在第 0 项，需要的远端参数按 peer 再向后放。 |  |
| `struct ncclDevComm comm;` | 当前 block 从设备通信组拷来的描述，查 buffSizes、rank 或退出标志时使用。 |  |
| `struct ncclChannel channel;` | 当前 block 使用的 channel 描述，内部 devPeers 指向设备连接表。 |  |
| `uint64_t pad;` | 尺寸补位，使后面的 work 满足 16 字节对齐检查。 |  |
| `struct ncclWork work;` | 当前要执行的工作描述，从工作队列或内联工作复制到块内共享区。 |  |

**`struct ncclDevComm`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclDevComm`（整体）** | GPU kernel 能读取的通信组描述，里面留了设备需要的 rank、协议区大小和通道表。 | Host 先为设备准备 `hostDevComm`，随后复制到 GPU，kernel 按通道从中找到连接。 [include/devcomm.h](../../src/include/devcomm.h#L972) |
| `int rank;` | 本 rank 的编号。 | 算法按它定位自己的角色和数据位置。 |
| `int nRanks;` | 通信组 rank 总数。 | CollNet 用这个值作为网络连接的附加 peer 下标。 |
| `int buffSizes[NCCL_NUM_PROTOCOLS];` | 各协议数据区的预留字节数。例如默认 Simple 是 4,194,304 B。 | 设备原语按协议取这一项，结合 8 个槽和元素宽度，得到每个槽能装多少元素。 |
| `volatile uint32_t *abortFlag;` | GPU 与 Host 共享的退出标志地址，设备等待循环可检查它以停止等待。 |  |
| `struct ncclChannel* channels;` | GPU 通道表的首地址。 | kernel 用 `blockIdx.x` 选自己的通道，随后从该通道找到 `devPeers`。 |

**`struct ncclWork`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclWork`（整体）** | 一份 GPU 工作槽。 | 同一 union 的类型由 header.type 指示。 [include/devcomm.h](../../src/include/devcomm.h#L832) |
| `char pad[NCCL_WORK_SIZE];` | 用 512 字节占位规定工作槽大小，便于按固定间距索引。 |  |
| `struct ncclWorkElemHeader header;` | 各工作视图共同的头部，用它选函数和工作项类型。 |  |
| `struct ncclWorkElem elems[NCCL_MAX_WORK_ELEMENTS];` | 普通集合操作视图，里面是 ncclWorkElem。 |  |
| `struct ncclWorkElemP2p p2pElems[NCCL_MAX_WORK_ELEMENTS_P2P];` | ncclSend/ncclRecv 工作视图，里面各项携带 peer、buff 等参数。 |  |
| `struct ncclWorkElemReg regElems[NCCL_MAX_WORK_ELEMENTS_REG];` | 使用导入用户缓冲的集合工作视图，带对端直接访问地址。 |  |

**`struct ncclWorkElemReg`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclWorkElemReg`（整体）** | 普通集合工作加上已映射到当前进程的对端缓冲指针。 | [include/devcomm.h](../../src/include/devcomm.h#L781) |
| `struct ncclWorkElem elem;` | 先是普通集合的工作字段，CUDA kernel 可照常读 count、rank 等信息。 |  |
| `void* dnInputs[NCCL_MAX_DIRECT_ARITY+1];` | 下行端输入缓冲的可用映射地址，用于需要从这些输入直接读的归约路径。 |  |
| `void* dnOutputs[NCCL_MAX_DIRECT_ARITY+1];` | 下行端输出缓冲地址，直达写可以直接写到对方输出。 |  |
| `void* upOutputs[NCCL_MAX_DIRECT_ARITY+1];` | 上行端输出映射地址，直接拉取上游数据的路径可使用。 |  |

**`struct ncclRing`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclRing`（整体）** | 设备 Broadcast 用这个结构选择上一跳、下一跳和当前 rank 的角色。 | [include/devcomm.h](../../src/include/devcomm.h#L441) |
| `int prev;` | 环中上一跳的 rank，原语借它找 recv 的 peer。 |  |
| `int next;` | 环中下一跳的 rank，原语借它找 send 的 peer。 |  |
| `int* userRanks;` | Host 侧环顺序数组，以本 rank 为起点，后面是沿环会遇到的 rank。 |  |
| `int* devUserRanks;` | 同一顺序的 GPU 数组地址。 | Broadcast 用 [0] 识别本 rank、[1] 识别下一跳。 |
| `int index;` | 本 rank 在环上的逻辑位置，例如用于需要按环顺序分块的算法。 |  |

**`struct ncclTree`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclTree`（整体）** | 普通 Tree 算法按这份关系寻找父节点和子节点。 | [include/devcomm.h](../../src/include/devcomm.h#L486) |
| `int depth;` | 树路径深度的记录，可供拓扑与调度估算阶段使用。 |  |
| `int up;` | 父节点 rank，设备集合原语使用它选上行边。 |  |
| `int down[NCCL_MAX_TREE_ARITY];` | 子节点 rank 数组，设备原语由此确定需收发的下行边。 |  |

**`struct ncclWorkElemP2p`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclWorkElemP2p`（整体）** | ncclSend/ncclRecv 的设备工作项。 | 这里的 P2p 指操作类型，实际 transport 可为 P2P、SHM 或 NET。 [include/devcomm.h](../../src/include/devcomm.h#L737) |
| `struct ncclWorkElemHeader header;` | 工作种类和设备函数入口，kernel 看到类型后解释下方各成员。 |  |
| `int32_t peer;` | 这次 Send/Recv 的对端 rank，GPU 用于定位 peer 的 connector。 |  |
| `void* buff;` | 用户缓冲地址。 | 发送时作为输入，接收时作为输出。 |
| `size_t count;` | 该 Send/Recv 工作项的数量。 | 由入队代码按本项的数据分段填写，设备 SendRecv 将工作缓冲视为字节序列。 |
| `int chunkSize;` | 给 SendRecv 设备逻辑的分片大小，按字节使用。 |  |
| `uint8_t ngroups;` | 同一工作里的线程组数。 | 设备代码据此找本组的工作描述。 |
| `uint8_t warpStart;` | 当前组在 block 中的起始 warp 下标。 |  |
| `uint8_t nWarps;` | 当前组分到的 warp 数，据此确定其中有多少线程参与。 |  |
| `enum ncclWorkElemSubType subType;` | 标明当前项是 Send、Recv 或空项，设备代码据此挑分支。 |  |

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

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| `int bid`（`ncclKernel()` 内） | 来自 `blockIdx.x`，本例为 0，用来取设备通道。 | 下表 `runRing()` 的 `bid` 则来自工作项。 [源码](../../src/collectives/device/common.h#L543) |
| `intptr_t srcIx`（`genericOp()` 内） | 源用户数组里的元素下标，工作组把它加到本地输入地址。 [源码](../../src/collectives/device/prims_simple.h#L542) |  |
| `int nelem`（`genericOp()` 内） | 本次原语最多处理多少元素。 | 再按剩余元素截取 `sliceSize`。 [源码](../../src/collectives/device/prims_simple.h#L542) |
| `int SlicePerChunk`（模板参数） | 每个 chunk 有几片，本例为 1。 [源码](../../src/collectives/device/prims_simple.h#L12) |  |
| `int StepPerSlice`（模板参数） | 每片推进几步，本例为 1。 [源码](../../src/collectives/device/prims_simple.h#L12) |  |

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| `const int tid` | CUDA 线程编号，由 threadIdx.x 初始化，交给原语构造。 [源码](../../src/collectives/device/broadcast.h#L86) |  |
| `const int nthreads` | 工作项 header 给的是 warp 数，这里乘 WARP_SIZE 得到线程个数。 [源码](../../src/collectives/device/broadcast.h#L91) |  |
| `const int bid` | 本通道在这项工作的逻辑分片编号。 | 例子是 0，决定通道取哪个编号的切片。 [源码](../../src/collectives/device/broadcast.h#L96) |
| `const int nChannels` | 本项工作使用的通道数，算本轮总覆盖的元素数时使用。 [源码](../../src/collectives/device/broadcast.h#L101) |  |
| `const ssize_t chunkSize` | 协议容量经 sizeof(T) 转成元素，再结合每块步数得到。 | 类型是有符号的 ssize_t。 [源码](../../src/collectives/device/broadcast.h#L112) |
| `const ssize_t minChunkSizeLL128` | LL128 分片的粒度下限，由线程数乘一个粒度可容纳的元素数得到。 [源码](../../src/collectives/device/broadcast.h#L117) |  |
| `const ssize_t loopSize` | 一次循环各通道覆盖的总元素数，即 nChannels*chunkSize。 [源码](../../src/collectives/device/broadcast.h#L122) |  |
| `const ssize_t size` | 从工作项 args->count 读入的本次总元素数。 [源码](../../src/collectives/device/broadcast.h#L127) |  |
| `ssize_t gridOffset` | 当前循环处理范围在用户数组中的起始元素，从 0 开始，每轮增加 loopSize。 [源码](../../src/collectives/device/broadcast.h#L166) |  |
| `ssize_t realChunkSize` | 当前循环实际给一个通道的分片跨度，由剩余数据量及协议对齐规则计算。 [源码](../../src/collectives/device/broadcast.h#L171) |  |
| `ssize_t offset` | 本通道这片在用户数组里的起点，等于 gridOffset 加 bid*realChunkSize。 [源码](../../src/collectives/device/broadcast.h#L186) |  |
| `int nelem` | 本片真正处理的元素个数，取分片跨度与剩余个数较小者，后续传给 send()/recv()。 [源码](../../src/collectives/device/broadcast.h#L191) |  |

</details>

<a name="p2p-exchange"></a>
**用户缓冲直达放到这里再对照。** `setDataPtrs()` 在允许直达的分支使用 `ptrExchange` 交接用户地址。直接写用户输出时由 B 发布输出地址，A 从对应字段读取。直接拉取 A 的输入做归约时，`redOpArgExchange` 还让 A 交给 B 对应的标量。

实际交换分别使用 [设备连接成员表](#typed-conn-info) 里的 `void** ptrExchange` 和 `uint64_t* redOpArgExchange`。发送端由 `resources->devMem` 取两处交换槽地址，接收端从 `remDevMem` 取同一发送块上的槽。下面的表对应交换过程中的局部指针。

<details>
<summary>看直达交换的指针类型与赋值</summary>

**Simple 直达交换时的临时指针**。这些指针用来找到交换槽。登记地址和运行时写入槽里的值是两层。

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| `void const * inputBuf` | 设备用户输入基址。 | 从发送侧直接读输入的路径将它转换为 T* 后发布。 [源码](../../src/collectives/device/prims_simple.h#L1460) |
| `void * outputBuf` | 设备用户输出基址。 | 接收侧提供直达写目标时将它用于设置 directBuff。 [源码](../../src/collectives/device/prims_simple.h#L1460) |
| `uint64_t redOpArg` | 本次要用或交换的归约参数位模式。 | 交换时拆成低和高 32 位。 [源码](../../src/collectives/device/prims_simple.h#L1460) |
| `struct ncclWorkElemReg* e` | 带映射地址的设备工作项。 | 若 regUsed 有效，从该对象选择已映射的对端地址。 [源码](../../src/collectives/device/prims_simple.h#L1460) |
| `bool recvProvider` | 直达写时本接收线程负责提供输出指针，写到 slot 所在的交换槽。 [源码](../../src/collectives/device/prims_simple.h#L1470) |  |
| `bool sendAcceptor` | 直达写时发送等待线程负责从 slot 取 B 的输出地址。 [源码](../../src/collectives/device/prims_simple.h#L1475) |  |
| `bool sendProvider` | 直达读时本发送线程负责提供被读取的地址，还可发布归约标量。 [源码](../../src/collectives/device/prims_simple.h#L1480) |  |
| `bool recvAcceptor` | 直达读时本接收线程负责取得对端可读的地址及需要的标量。 [源码](../../src/collectives/device/prims_simple.h#L1485) |  |
| `int regUsed` | 从带注册结果的工作项读出。 | 非零时用映射后的地址数组获得当前进程能访问的实际地址。 [源码](../../src/collectives/device/prims_simple.h#L1490) |
| `void *volatile * slot` | 交换槽的地址。 | 解一次引用得到一个会被另一端更新的 void* 值。 [源码](../../src/collectives/device/prims_simple.h#L1502) |
| `void * ptr` | 本线程从 *slot 读到的编码指针值，通过它或工作项内的映射计算 directBuff。 [源码](../../src/collectives/device/prims_simple.h#L1526) |  |
| `volatile uint64_t* argSlot0` | 直达读的第一槽地址，发送端写入带就绪位的标量低 32 位。 [源码](../../src/collectives/device/prims_simple.h#L1550) |  |
| `volatile uint64_t* argSlot1` | 第二槽地址，等于第一槽对应的基址加一个 uint64_t，存带就绪位的高 32 位。 [源码](../../src/collectives/device/prims_simple.h#L1555) |  |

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

先分清段是谁创建的，再分清由谁访问。以 A 的记录为例，`hostMem` 是 A 的段给 CPU 用的地址，`devHostMem` 是 A 的段给 GPU 用的地址。字段名多了 `rem`，表示那一段由 B 创建。

**`struct shmConnectInfo`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct shmConnectInfo`（整体）** | 告诉对端要打开哪份共享内存，以及要映射多少字节的一份描述。 | A 发自己创建的发送段描述，B 发自己创建的接收段描述。双方的 Connect 读取对端描述再打开同一个文件。 [transport/shm.cc](../../src/transport/shm.cc#L14) |
| `char shmName[7];` | 共享文件名的后缀，比如 `/dev/shm/nccl-XXXXXX` 中的六个字符加字符串结束符。 | 创建共享段后填入。对端将它拼回完整路径，打开同一份共享文件。 |
| `int shmSize;` | 该文件对应的段占多少字节。本例 A 的描述是 4,096，B 是 9,637,888。 | 对端用这项设置映射长度，并把它保存在本地资源的 `remShmSize`。 |

**`struct shmSendResources`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct shmSendResources`（整体）** | A 发送方向在 Host 保存的共享内存描述。A 要保留自己的发送段，也要打开 B 的接收段。 | 每份段都保留 CPU 视图与 GPU 视图。建链用 GPU 视图填 `conn`，释放时需要 CPU 映射地址和正确的长度。 [transport/shm.cc](../../src/transport/shm.cc#L30) |
| `int remShmSize;` | B 接收段的长度，本例 9,637,888 B。 | A 从 B 的 `shmConnectInfo.shmSize` 读出。打开、映射与关闭 B 段使用这项长度。 |
| `struct ncclRecvMem* remHostMem;` | A 进程从 CPU 看到的 B 接收段起点。 | `shmSendConnect()` 打开 B 创建的文件后，`ncclShmOpen()` 回填这个 CPU 地址。 |
| `struct ncclRecvMem* devRemHostMem;` | A 的 GPU 能用来访问 B 接收段的起点。它仍指向主机共享页。 | 由 `cudaHostGetDevicePointer()` 取得。A 从该接收控制区后算出 B 的协议段地址，把数据写入 B 的槽，再更新 B 的 `tail`。 |
| `int shmSize;` | A 自己创建的发送段长度，本例 4,096 B。 | Setup 用 `sizeof(ncclSendMem)` 计算并申请。A 关闭该段时仍用这项长度。 |
| `struct ncclSendMem* hostMem;` | A 发送段在 A 本进程的 CPU 地址。 | 创建时通过 `mmap` 取得，随后注册使该内存也能被 GPU 使用。 |
| `struct ncclSendMem* devHostMem;` | A 发送段的 GPU 地址视图。 | A 从这块控制结构得到 `&head` 放进自己的 `conn`，运行时用它读 B 已经归还的进度。 |

**`struct shmRecvResources`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct shmRecvResources`（整体）** | B 接收方向在 Host 保存的共享内存描述。B 自己创建接收段并打开 A 的发送段。 | B 的 GPU 从自己的接收段读数据，然后向 A 的发送控制区写进度。 [transport/shm.cc](../../src/transport/shm.cc#L61) |
| `int remShmSize;` | A 发送段的长度，本例 4,096 B。 | B 从 A 的 `shmConnectInfo` 读出，打开与关闭 A 段都使用这个字节数。 |
| `struct ncclSendMem* remHostMem;` | B 进程从 CPU 看到的 A 发送段起点。 | B 打开 A 的共享文件并映射后保存下来。 |
| `struct ncclSendMem* devRemHostMem;` | B 的 GPU 可访问 A 发送段的地址。 | B 建链把 `&devRemHostMem->head` 交给设备连接，读完本片用它更新 A 段的消费进度。 |
| `int shmSize;` | B 自己创建的接收段长度，本例 9,637,888 B。 | Setup 将该段控制头与三个协议区的容量加起来，用这项长度创建内存。 |
| `struct ncclRecvMem* hostMem;` | B 接收段的 CPU 起点。 | B 创建、映射并注册该共享段，关闭它时也用这一路地址。 |
| `struct ncclRecvMem* devHostMem;` | B 的 GPU 可访问自己接收段的地址。 | B 取 `&devHostMem->tail` 等待新数据，再从控制区后面的协议区读。它与 A 的 `devRemHostMem` 可以是不同的虚拟地址，两边落到相同的主机页。 |

<details>
<summary>逐变量看 SHM 申请和两种映射地址</summary>

**SHM 申请、打开和划分数据区用到的变量**。注意 shmSize 从共享段起点计，offset 从协议数据区起点计。

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| `char shmPath[PATH_MAX]` | 发送 Setup 把路径数组交给 ncclShmOpen() 生成文件名，保存后缀到 info->shmName。 [源码](../../src/transport/shm.cc#L207) |  |
| `int shmSize` | 接收 Setup 里先取 sizeof(ncclRecvMem)，再加各协议容量；保存到 info 和 resources 并传给申请函数。 [源码](../../src/transport/shm.cc#L285) |  |
| `struct shmConnectInfo* info` | 发送 Connect 读取对端记录。 | 用 shmName 拼路径，用 shmSize 决定打开的映射长度。 [源码](../../src/transport/shm.cc#L339) |
| `struct shmSendResources* resources` | Host 发送 connector 先前分配的资源记录，里面已有 A 的共享段地址。 [源码](../../src/transport/shm.cc#L344) |  |
| `int offset` | 发送 Connect 划分 B 接收段的协议区时用的字节偏移。 | 初始 0，放好一个协议后加 buffSizes[p]。 [源码](../../src/transport/shm.cc#L363) |
| `int p` | 按协议顺序索引 conn.buffs[p] 与 comm->buffSizes[p]。 [源码](../../src/transport/shm.cc#L368) |  |
| `struct shmRecvResources* resources` | 接收 Connect 取出自己创建 B 段时保存的记录，再补上打开的 A 段地址。 [源码](../../src/transport/shm.cc#L416) |  |
| `int offset` | 接收 Connect 自己的字节游标，按同样规则逐协议计算，所以 B 与 A 指向同一批共享页位置。 [源码](../../src/transport/shm.cc#L439) |  |

**为什么 `ncclShmOpen()` 的两个输出参数是 `void**`**。其中一个要写回 CPU 地址，另一个要写回 GPU 地址，调用者给的是这两个指针字段各自的位置。

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| `char* shmPath` | 可读写的路径缓冲地址。 | 创建时可生成路径，打开时读取指定名称。 [源码](../../src/misc/shmutils.cc#L180) |
| `const int shmSize` | 要创建或映射的字节长度，本函数按值接收。 [源码](../../src/misc/shmutils.cc#L180) |  |
| `void** shmPtr` | CPU 地址写回到哪个指针变量。 | 函数内部执行 `*shmPtr=ptr`，于是调用者的 `resources->hostMem` 或 `remHostMem` 得到了 CPU 地址。 [源码](../../src/misc/shmutils.cc#L180) |
| `void** devShmPtr` | GPU 地址写回到哪个指针变量。 | 调用者传对应 GPU 地址字段的位置，`cudaHostGetDevicePointer()` 将可用地址写进去。这个地址仍指向原来那份主机页。 [源码](../../src/misc/shmutils.cc#L180) |
| `int create` | 1 走创建和设置长度；0 打开已存在的段再映射。 [源码](../../src/misc/shmutils.cc#L180) |  |
| `int fd` | 打开共享文件时取得的文件描述符，映射完成后由准备函数关闭。 [源码](../../src/misc/shmutils.cc#L185) |  |
| `void* ptr` | mmap 得到的主机指针，由 ncclShmSetup() 通过 &ptr 回填，后续要注册这段内存。 [源码](../../src/misc/shmutils.cc#L190) |  |
| `ncclResult_t res` | 保存 NCCL 操作状态。 | 出错路径用它返回创建、映射或注册阶段的失败结果。 [源码](../../src/misc/shmutils.cc#L195) |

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

A 的 GPU 写 A 的本机缓冲，B 的 GPU 读 B 的本机缓冲，网络要把两块内存连起来。先看 `setupReq` 携带什么建链参数，再看 `connectMap` 如何从本机分配中找到 Simple 区。注册的作用是把某段内存的地址和长度交给网络后端，得到提交具体收发时使用的句柄。

**`struct setupReq`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct setupReq`（整体）** | Host 告诉 NET 的 CPU Proxy，这条连接是谁到谁、在哪个通道、要选哪种内存。 | 发送与接收的 Host Setup 各自填一份，交给本端的 Proxy Setup。真正发数据前，Proxy Connect 还要根据它建连、分配和注册。 [transport/net.cc](../../src/transport/net.cc#L449) |
| `int rank;` | 拥有本端 connector 的 rank。A 发送的例子是 0，B 接收时是 1。 | Proxy 保存这个值。A 的 `ncclNetIsend()` 用发送方 rank 作 tag，供 B 匹配。 |
| `int localRank;` | 这个本端 rank 在本机内的下标。 | Proxy 用它找 `localPeers[localRank]` 里的共享池等本机资源。 |
| `int remoteRank;` | 对端的通信组编号。B 的接收连接在例子里填 0，表示数据从 A 来。 | B 给 `irecv` 填对应 tag，用来匹配 A 提交的发送。 |
| `int shared;` | 选独占区还是共享池的整数开关。 | 有 `graph` 的普通集合建链选独占。无 `graph` 时结合环境参数选择。Proxy 按它决定要不要另找共享池。 |
| `int netDev;` | 给这条连接选中的后端网卡编号。 | Host Setup 通过拓扑选它。Proxy 用该设备编号监听或连接。 |
| `int useGdr;` | 本方向的数据区是否可放在显存供网卡访问。 | Host 结合 GPU 与网卡的路径判断。Proxy 据此放置协议区，并以 `NCCL_PTR_HOST` 或 `NCCL_PTR_CUDA` 类型注册。 |
| `int channelId;` | 这条连接属于哪个 channel。 | Host 传给 Proxy。取共享池槽时用它确定本通道可用的区间。 |
| `int connIndex;` | 在这个 peer 的 send 或 recv 数组中选哪一项。 | 例如 `recv[0]` 和 `recv[1]` 是两条连接。两条连接各有自己的传输进度。 |

**`struct connectMapMem`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct connectMapMem`（整体）** | 一项描述一整块内存。比如无 GDR 的独占接收例子只有一个 9,641,984 B 的主机块，三个协议区和两个控制头都在里面。 | Proxy 先填地址和长度，Host Connect 用其中 GPU 视图给连接填指针。 [transport/net.cc](../../src/transport/net.cc#L122) |
| `char* gpuPtr;` | GPU 能访问的这块内存的起点。 | 要找 Simple，把它加上记录中的协议区偏移。所得地址填给 `conn.buffs[SIMPLE]`。 |
| `char* cpuPtr;` | Host/Proxy 一侧拿到的起点。设备内存情况下，这个字段也可携带用于注册的显存地址。 | 同样加上协议偏移，得到传给 `ncclNetRegMr()` 或网络请求的基址。收到 CUDA 地址时，CPU 把它交给后端，由后端按设备内存处理。 |
| `int size;` | 整项分配的字节数。 | 例如无 GDR 的独占 B 端主机块是 9,641,984 B。它包含多个区，这个值可以大于 Simple 自身的注册长度 4,194,304 B。 |
| `char shmPath[PATH_MAX];` | 跨进程时，共享主机内存的文件路径。 | 另一进程按路径打开并映射，从而取得自己的 CPU、GPU 地址。 |
| `cudaIpcMemHandle_t ipc;` | 跨进程时共享显存的 CUDA IPC 句柄。与 `shmPath` 位于同一 union。 | 对端需要打开显存时，用它取得本进程的设备地址。 |

**`struct connectMap`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct connectMap`（整体）** | NET Proxy 布置本端缓冲后返回的内存布局。它分开记录“哪块内存已经申请好”和“协议区、控制头从那块的哪个字节开始”。 | 例如 B 的 Host 接到它后，应把 GPU 地址填给本机的 `conn`。接收 Proxy 自己从该布局取网络要写入的地址。 [transport/net.cc](../../src/transport/net.cc#L156) |
| `int sameProcess;` | Host connector 与服务这条连接的 Proxy 是否在一个进程。 | 不在同一进程时，要使用共享文件或 IPC 句柄恢复当前进程可用的地址。 |
| `int shared;` | 该连接使用的共享模式。 | Host 由此判断设备是否需要接上 `offsFifo`，使每一片可从共享池不同位置取。 |
| `int cudaDev;` | 申请资源的 Proxy 所用 CUDA 设备号。 | Host 用它判断当前设备与分配设备的关系，涉及不同 GPU 时可据此处理设备访问。 |
| `struct connectMapMem mems[NCCL_NET_MAP_MEMS];` | 各个内存块的记录数组。每一项里有整块字节数、CPU/Proxy 地址视图与 GPU 地址视图。 | 例如 `mems[0]` 是独占主机块，先由区域编码找到这一项，再取 `cpuPtr` 或 `gpuPtr`。 |
| `uint32_t sendMem;`（`offsets` 内） | 发送控制头的位置编码，含内存块编号与块内字节偏移。 | Proxy 和 Host 分别按需要的地址视图加同一个偏移，得到各自的 `sendMem` 指针。 |
| `uint32_t recvMem;`（`offsets` 内） | 接收控制头的位置编码，含内存块编号与块内字节偏移。 | 解码得到 `recvMem` 后，还可以取其中 `tail`、`sizesFifo` 和 `offsFifo` 的地址。 |
| `uint32_t buffs[NCCL_NUM_PROTOCOLS];`（`offsets` 内） | 按协议存放区域位置编码。每项同时记录协议区所在内存块及其起始偏移。 | 例如无 GDR 独占接收，解出 Simple 从主机块偏移 5,439,488 B 开始。先加这段距离得到协议基址，再加槽内偏移得到本片地址。 |
| `struct { … } offsets;` | 打包位置的一组成员。bit 31 表示共享，bit 30 表示设备内存，bit 29 表示有效，低 29 位是块内字节偏移。 | 这些位置固定于建链。运行时共享池中一片数据选择了哪个位置，则由 `offsFifo[slot]` 决定。 |

<details>
<summary>逐成员看 NET 发送资源、接收资源和共享池</summary>

**`struct sendResources`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct sendResources`（整体）** | A 的发送 Proxy 持有的资源。它有自己的网络发送连接、本机缓冲和注册句柄。 | A 的 GPU 先写入本机缓冲，再把字节数和进度交给它。发送 Proxy 用这些字段向后端提交发送请求。 [transport/net.cc](../../src/transport/net.cc#L203) |
| `struct connectMap map;` | 本端已分配内存的布局，内含各个内存块的起点和区域位置。 | Proxy 填写并用它求后端地址。Host Connect 用它求 GPU 视图的地址。 |
| `void* netSendComm;` | 后端返回的发送连接句柄。 | `ncclNetConnect()` 建连后保存它，之后登记发送缓冲和提交 `ncclNetIsend()` 都使用这条连接。 |
| `struct ncclSendMem* sendMem;` | 本端控制结构中包含 `head` 的那块内存地址。 | 发端 Proxy 与发端 GPU 用本机的这一份交接可写额度。接收端则由 GPU 更新本机的一份，通知接收 Proxy 槽已用完。 |
| `struct ncclRecvMem* recvMem;` | 本端控制结构中包含 `tail`、长度和偏移的内存地址。 | A 的 GPU 可以在 A 的一份写发送进度与长度。B 的 Proxy 在 B 的一份写已到达的进度，B 的 GPU 等待的是 B 的这一项。 |
| `int rank;` | 从 setupReq.rank 复制的本端 rank。 | 作为发送 tag，也用于判断客户端与 Proxy 是否同进程。 |
| `int localRank;` | 从 setupReq.localRank 复制的机内编号。 | 选共享池状态及本 channel 的 Proxy 队列。 |
| `int remoteRank;` | 保留 setupReq.remoteRank 中的对端编号；接收方向将它填在 irecv 的 tags 数组中。 |  |
| `int netDev;` | 实际连接选用的网卡逻辑设备索引，建立连接和后端属性查询使用。 |  |
| `int useGdr;` | 从 setupReq 取得的 GPUDirect 开关，决定数据区使用显存还是主机映射内存。 |  |
| `int maxRecvs;` | 后端设备允许一次接收请求容纳的目标数上限。 | 接收 Proxy 选择能否合并多个接收地址时用它，单片示例只有一个接收目标。 |
| `uint64_t* gdcSync;` | 可选的本机进度数值的 CPU 映射地址。 | Proxy 可以从这里给 GPU 发布进度。发送方向用于 `head`，接收方向用于 `tail`。 |
| `void* gdrDesc;` | 创建 GDRCopy 映射得到的描述句柄。 | 释放相应同步资源时用它定位映射。 |
| `int shared;` | 是否使用共用数据区。 | 从 Setup 请求复制，决定建立独占 buffer 或取得共享池。 |
| `int channelId;` | 建立连接时的通道编号，索引本方向 Proxy 任务队列和共享池位置。 |  |
| `int connIndex;` | 连接方向数组下标。 | NET 用它区分同一 peer 的不同连接，并决定是否适用复用路径。 |
| `char* buffers[NCCL_NUM_PROTOCOLS];` | 各协议区可用于后端注册和传输的起始地址。 | 后端请求实际传的是“协议基址加该槽的偏移”。例如独占 Simple 的槽 2，再加 1,048,576 B。 |
| `int buffSizes[NCCL_NUM_PROTOCOLS];` | 各协议区登记时覆盖的总字节数。 | 独占 Simple 默认覆盖 4 MiB。一次请求的 1,024 B 则来自本次发送长度，两者各有不同用途。 |
| `void* mhandles[NCCL_NUM_PROTOCOLS];` | 各协议的内存注册句柄。它代表后端已登记过的某段范围。 | `ncclNetRegMr()` 回填。提交一片时同时传该片的地址、长度、覆盖它的句柄。 |
| `uint64_t step;` | 本方向 Proxy 已累计的绝对进度。 | 下一个任务用这一数字配合 `chunkSteps` 算自己的起步位置。GPU 有另外一份连接步号，双方经本机 `head/tail` 通知彼此。 |
| `uint64_t llLastCleaning;` | 结构体里保留的 LL 清理字段，本版这里的 NET 发送和接收推进代码未取它跟踪 Simple 槽。 |  |

**`struct recvResources`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct recvResources`（整体）** | B 的接收 Proxy 持有的资源。它管理 B 的本机槽，先让网络往该槽写，再通知 B 的 GPU 读取。 | Host 侧的接收连接通过 `map` 加入本机 GPU 地址，但异步网络请求和句柄由这份 Proxy 资源管理。 [transport/net.cc](../../src/transport/net.cc#L291) |
| `struct connectMap map;` | 本端已分配内存的布局，内含各个内存块的起点和区域位置。 | Proxy 填写并用它求后端地址。Host Connect 用它求 GPU 视图的地址。 |
| `void* netListenComm;` | 后端建链时的监听对象。 | `ncclNetListen()` 产生它，并生成给发送方的连接信息。之后用它接受发送方建立的连接。 |
| `void* netRecvComm;` | 接受连接后返回的接收连接句柄。 | 登记接收缓冲、投递 `ncclNetIrecv()` 以及必要的 `ncclNetIflush()` 使用这个句柄。 |
| `struct ncclSendMem* sendMem;` | 本端控制结构中包含 `head` 的那块内存地址。 | 发端 Proxy 与发端 GPU 用本机的这一份交接可写额度。接收端则由 GPU 更新本机的一份，通知接收 Proxy 槽已用完。 |
| `struct ncclRecvMem* recvMem;` | 本端控制结构中包含 `tail`、长度和偏移的内存地址。 | A 的 GPU 可以在 A 的一份写发送进度与长度。B 的 Proxy 在 B 的一份写已到达的进度，B 的 GPU 等待的是 B 的这一项。 |
| `int rank;` | 从 setupReq.rank 复制的本端 rank。 | 作为发送 tag，也用于判断客户端与 Proxy 是否同进程。 |
| `int localRank;` | 从 setupReq.localRank 复制的机内编号。 | 选共享池状态及本 channel 的 Proxy 队列。 |
| `int remoteRank;` | 保留 setupReq.remoteRank 中的对端编号；接收方向将它填在 irecv 的 tags 数组中。 |  |
| `int proxyRank;` | 接收方向 Connect 请求携带的 Proxy rank，Proxy 从 reqBuff 读取后存入。 | 它与 remoteRank 的对端发送 tag 含义不同。 |
| `int netDev;` | 实际连接选用的网卡逻辑设备索引，建立连接和后端属性查询使用。 |  |
| `int useGdr;` | 从 setupReq 取得的 GPUDirect 开关，决定数据区使用显存还是主机映射内存。 |  |
| `int maxRecvs;` | 后端设备允许一次接收请求容纳的目标数上限。 | 接收 Proxy 选择能否合并多个接收地址时用它，单片示例只有一个接收目标。 |
| `uint64_t* gdcSync;` | 可选的本机进度数值的 CPU 映射地址。 | Proxy 可以从这里给 GPU 发布进度。发送方向用于 `head`，接收方向用于 `tail`。 |
| `uint64_t* gdcFlush;` | 可选的可见性处理读地址。 | 网络向显存写完后，接收 Proxy 可按 GDRCopy 路径处理，让接收 GPU 再去读。 |
| `void* gdrDesc;` | 创建 GDRCopy 映射得到的描述句柄。 | 释放相应同步资源时用它定位映射。 |
| `int shared;` | 是否使用共用数据区。 | 从 Setup 请求复制，决定建立独占 buffer 或取得共享池。 |
| `int channelId;` | 建立连接时的通道编号，索引本方向 Proxy 任务队列和共享池位置。 |  |
| `int connIndex;` | 连接方向数组下标。 | NET 用它区分同一 peer 的不同连接，并决定是否适用复用路径。 |
| `char* buffers[NCCL_NUM_PROTOCOLS];` | 各协议区可用于后端注册和传输的起始地址。 | 后端请求实际传的是“协议基址加该槽的偏移”。例如独占 Simple 的槽 2，再加 1,048,576 B。 |
| `int buffSizes[NCCL_NUM_PROTOCOLS];` | 各协议区登记时覆盖的总字节数。 | 独占 Simple 默认覆盖 4 MiB。一次请求的 1,024 B 则来自本次发送长度，两者各有不同用途。 |
| `void* mhandles[NCCL_NUM_PROTOCOLS];` | 各协议的内存注册句柄。它代表后端已登记过的某段范围。 | `ncclNetRegMr()` 回填。提交一片时同时传该片的地址、长度、覆盖它的句柄。 |
| `uint64_t step;` | 本方向 Proxy 已累计的绝对进度。 | 下一个任务用这一数字配合 `chunkSteps` 算自己的起步位置。GPU 有另外一份连接步号，双方经本机 `head/tail` 通知彼此。 |
| `uint64_t llLastCleaning;` | 结构体里保留的 LL 清理字段，本版这里的 NET 发送和接收推进代码未取它跟踪 Simple 槽。 |  |

**`struct ncclProxySharedP2p`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclProxySharedP2p`（整体）** | NET 共享池使用的状态。 | 一个本地 peer 的 send、recv 分别有一份。 [include/proxy.h](../../src/include/proxy.h#L388) |
| `int refcount;` | 这份池仍被多少连接持有。 | 共享区初始化增加，连接清理减少，到零时释放。 |
| `int size;` | 共享池字节数，由 nChannels、共享槽数与每槽容量计算。 |  |
| `char* cudaBuff;` | 需要设备池时保存其分配基址。 |  |
| `char* hostBuff;` | 需要主机池时保存其分配基址。 |  |
| `cudaIpcMemHandle_t ipc;` | 需要跨进程导入共享设备池时，从这项拿导出的 CUDA IPC 句柄。 |  |
| `struct ncclProxyArgs* proxyAppend[MAXCHANNELS];` | 各 channel 最新的 Proxy 任务位置。 | 队列追加时按通道找到这一项。 |

</details>

<details>
<summary>逐成员看 Proxy 请求与每条子任务的进度</summary>

**`struct ncclProxySubArgs`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclProxySubArgs`（整体）** | Proxy 任务里一条连接上的进度记录。比如 B 接收槽 2 这一片涉及投递请求、等网络完成、通知 GPU、等 GPU 返回。 | 这几件事可以先后完成，所以结构用不同成员存它们的进度。 [include/proxy.h](../../src/include/proxy.h#L139) |
| `struct ncclProxyConnection* connection;` | 这项工作要用的 Proxy 连接地址。 | Proxy 据此取出 NET 或 CollNet 的具体缓冲区与注册句柄。 |
| `int channelId;` | 这个子操作的 channel 编号，NET 用它选择池内哪一段。 |  |
| `int nsteps;` | 这个子操作一共要推进的传输步数，运行时以它判断 done 是否到头。 |  |
| `ssize_t nbytes;` | 登记的字节数，类型 ssize_t 是有符号的。 | 接收投递会结合本槽容量确定本步可以接收的长度。 |
| `int peer;` | 这个子操作的对端 rank，追加和调度信息用它描述对应的通信边。 | `ncclProxyOpToArgs()` 从 `op->root` 取来。 |
| `int groupSize;` | NET 接收合并时，相邻多少个 sub 共用同一个后端接收对象。 |  |
| `uint64_t base;` | 这项任务从整条连接的第几步开始。 | 用已有 `resources->step` 按 `chunkSteps` 向上对齐。独占 NET 的 `base=0`、`posted=2` 时，本次落在槽 `(0+2)%8=2`。 |
| `uint64_t posted;` | 已经投递或允许使用的步数，相对本次任务起点。 | B 投递槽 2 的网络接收成功后，从 2 推进到 3。发送侧对应已给 GPU 放行的进度。 |
| `uint64_t received;` | 已经发现数据就绪的步数。 | NET 接收侧的后端报告完成后推进到 3。若需要处理显存可见性，此时还要等待，GPU 尚未收到 `tail=3`。 |
| `uint64_t flushed;` | 已做完必要可见性处理的步数。 | CollNet 接收侧可在需要的 flush 完成后推进，再发布给 GPU。 |
| `uint64_t transmitted;` | 已经交给下一阶段的步数。接收侧即已经发布给 GPU，发送侧即已提交网络。 | B 接收侧把 `tail` 推到 3 时，这一阶段到 3。 |
| `uint64_t done;` | 本子任务到哪一步可以回收。单位是步。 | B 看到 GPU 已写回 `head=3` 才推进。外层 `ncclProxyArgs.done` 数的是有几个子任务全部完成。 |
| `uint64_t end;` | 结构中保留的结束位置字段；本章的 NET 和 CollNet 运行代码以 nsteps 判断本子操作做完没有。 |  |
| `void* requests[NCCL_STEPS];` | 后端异步请求句柄数组。 | 提交后把句柄放在相应项，之后用 `test` 检查。普通 NET 接收的请求数组用相对步取模，协议缓冲槽用含 `base` 的绝对步取模。 |
| `void* profilingEvents[NCCL_STEPS];` | 按槽保存的分析事件句柄数组，给启用的记录路径使用；正常收发通过 requests 与进度字段推进。 |  |

**`struct ncclProxyArgs`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclProxyArgs`（整体）** | CPU Proxy 正在处理的一项工作。一项工作可包含多个通道或连接，每条连接自己的进度存在一项 `subs[]` 中。 | 进度函数每次遍历当前工作，能推进哪一片就推进哪一片。工作完成后不再需要继续轮询它。 [include/proxy.h](../../src/include/proxy.h#L220) |
| `struct ncclProxySubArgs subs[NCCL_PROXY_MAX_SUBS];` | 本项工作要处理的各个子任务。 | 例如第 0 个子任务负责某个 channel 的接收连接。先选 `subs[0]`，再从它的 `connection` 取得缓冲区。 |
| `proxyProgressFunc_t progress;` | 执行当前工作的函数地址，类型为 `ncclResult_t (*)(struct ncclComm*, struct ncclProxyArgs*)`。 | 创建任务时绑定该 transport 的推进函数，Proxy 线程通过它执行 NET 或 CollNet 的对应代码。 |
| `int nsubs;` | 这个数组里本次填了几条有效子任务。 | 决定进度函数要遍历多少项，也影响 NET 共享池同时可用几步和 CollNet 怎么分组。 |
| `int done;` | 已有几个子任务全部完成。单位是子任务个数。 | 当全部子任务处理完成时可结束这项工作。某一条子任务走了几步看 `subs[i].done`。 |
| `uint64_t opCount;` | 集合操作编号，用于确定来自不同连接的请求是否属于同一轮任务。 |  |
| `int sliceSteps;` | 处理一片后，传输步数应增加多少。 | 本例每片一步，处理槽 2 的这片后把相应进度从 2 增到 3。 |
| `int chunkSteps;` | 一个 chunk 占多少步。一块数据可包含多片。 | 计算任务起始位置时，可用它将 `resources->step` 向上对齐成 `base`。 |
| `int chunkSize;` | 一个子任务的分块长度，单位是字节。 | 本例 CollNet 用 262,144 B，组内第 4 片距组起点 `3 * 262,144 B`。 |
| `ncclDataType_t dtype;` | 操作传输的元素类型。 | CollNet 把请求的总字节数除以这种元素的宽度，再把元素个数传给插件。 |
| `ncclRedOp_t redOp;` | 归约操作编号，例如求和。 | Host 放入请求，CollNet 将操作交给插件执行。 |
| `ncclPattern_t pattern;` | 通信形态，用来描述这项 Proxy 工作归属的集合操作路径。 |  |
| `uint8_t protocol;` | 本次传输的协议编号。 | Proxy 用它选 `resources->buffers[p]`、`buffSizes[p]` 与 `mhandles[p]`。 |
| `int state;` | Proxy 工作当前状态，如准备或进行中，决定本轮 progress 执行哪个分支。 |  |
| `char* sharedBuff[NCCL_STEPS];` | 以循环步编号保存使用中的共享区起点。 | CollNet 发送 Proxy 可由这里加组内偏移得到传给 `iallreduce()` 的输入地址。 |
| `int sharedSize[NCCL_STEPS];` | 以循环步编号保存一个子任务片段的字节数。 | 发送 Proxy 用它乘同组片数得到提交长度，接收 Proxy 用它计算可能的可见性处理范围。 |
| `int idle;` | 本轮是否没有推进。 | 推进任一阶段后清零，供 Proxy 线程调度使用。 |
| `struct ncclProxyArgs* next;` | Proxy 活动工作链表的下一项。 |  |
| `struct ncclProxyArgs* nextPeer;` | 和当前连接队列相连的下一项工作。 |  |
| `struct ncclProxyArgs** proxyAppendPtr;` | 指向追加位置的指针地址，追加和摘除时可更新对应方向的队列尾。 |  |

**`struct ncclProxyConnection`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclProxyConnection`（整体）** | Proxy 进程内部的一条连接。它记录该调用走哪套函数、关联哪条队列、实际资源放在哪里。 | Host 用 `ncclProxyConnector` 中返回的连接标识联系它。Proxy 用自己的 `transportResources` 获取 P2P 分配或 NET/CollNet 资源。 [include/proxy.h](../../src/include/proxy.h#L590) |
| `int send;` | 接收 Proxy 建链请求时保存方向。 | 1 表示发送，0 表示接收。 |
| `int transport;` | 保存传输编号，用它从 ncclTransports 选择回调表。 |  |
| `int shared;` | 该 Proxy 连接是否使用共享资源，供 Proxy Connect 安排队列或数据区。 |  |
| `int localRank;` | 该连接客户端在本机的 rank 编号，Proxy 用它定位对应的本机状态。 |  |
| `struct ncclSocket* sock;` | Proxy 通信使用的 socket 对象地址。 |  |
| `struct ncclTransportComm* tcomm;` | 该方向的回调表地址。 | Proxy 使用对应的 `proxySetup/proxyConnect/proxyProgress/proxyFree` 处理当前连接的各阶段。 |
| `struct ncclProxyArgs *proxyAppend;` | 这条连接默认的 Proxy 工作追加记录。 |  |
| `struct ncclProxyArgs **proxyAppendPtr;` | 指向实际追加位置；可指向本连接的 proxyAppend，也可指向共享的通道队列项。 |  |
| `void* transportResources;` | Proxy 持有的资源地址，通用类型是 `void*`。 | P2P Proxy 把显存的原始申请地址留在这里，NET/CollNet 则放指向本 Proxy 的收发资源结构的指针。Host connector 也有同名字段，那是 Host 自己的管理信息。 |

</details>

<details>
<summary>逐变量看 NET 投递发送、接收与归还进度</summary>

**NET 配置共享池和投递接收时用到的变量**。观察字节地址、槽编号、后端请求参数分别在哪一步出现。

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| `int channel` | 要算的是哪个 channel 的池位置，通道间各有 NCCL_SHARED_STEPS 个位置。 [源码](../../src/transport/net.cc#L1184) |  |
| `int slot` | 当前 channel 里的位置编号。 | 它参与池地址计算，与 buffSlot 的控制表下标用途不同。 [源码](../../src/transport/net.cc#L1184) |
| `int* offset` | 输出参数。 | sharedBuffersGet() 把池基址到目标位置的字节偏移写到 *offset。 [源码](../../src/transport/net.cc#L1184) |
| `int slotSize` | 共享池中一个位置预留多少字节。 | 由 Simple 容量除以步数和 SENDRECV_SLICEFACTOR 得到。 [源码](../../src/transport/net.cc#L1191) |
| `int globalSlot` | 全池的一维槽号，等于 channel*NCCL_SHARED_STEPS 加该 channel 内部索引。 [源码](../../src/transport/net.cc#L1196) |  |
| `int bank` | 选择共享显存段或共享主机段的内存块编号，用来索引 map.mems。 [源码](../../src/transport/net.cc#L1689) |  |
| `struct ncclProxyArgs* args` | 本次要推进的接收 Proxy 工作，下面的 subs、nsubs 和 protocol 都从它读。 [源码](../../src/transport/net.cc#L2976) |  |
| `int maxDepth` | 接收 Proxy 限定同时在途的步数，共享区域还要分给 nsubs 个子任务。 [源码](../../src/transport/net.cc#L3075) |  |
| `struct ncclProxySubArgs* subGroup` | 指向同一个后端 recvComm 可一起提交的第一项 sub，对应数组后面还有 groupSize 项。 [源码](../../src/transport/net.cc#L3085) |  |
| `int subCount` | 本次 irecv 参数数组已经填了几个接收目标。 | 每准备一条地址就加一。 [源码](../../src/transport/net.cc#L3090) |
| `void* ptrs[NCCL_PROXY_MAX_SUBS]` | 本次接收中每片数据应该写入的本机地址数组。 | B 只有一片时，`ptrs[0]` 是 B 的 Simple 区加上第 2 槽的偏移。后端的 `irecv` 写这个内存位置。 [源码](../../src/transport/net.cc#L3095) |
| `int sizes[NCCL_PROXY_MAX_SUBS]` | 与 `ptrs[]` 对应的本次接收字节长度上限。 | 接收 Proxy 会结合槽容量和这份子任务的长度填写。占满一整槽的预留空间与实际接收的 1,024 B 可以不同。 [源码](../../src/transport/net.cc#L3100) |
| `int tags[NCCL_PROXY_MAX_SUBS]` | 与每个接收地址对应的消息匹配编号。 | B 从 `remoteRank` 得到 A 的 rank，填到 `tags[0]`，用来匹配 A 发送时用的 tag。 [源码](../../src/transport/net.cc#L3105) |
| `void* mhandles[NCCL_PROXY_MAX_SUBS]` | 上面每个接收地址使用的注册句柄。 | 按协议从 B 的接收资源里取一个句柄交给后端。槽 2 在被该句柄覆盖的地址范围内。 [源码](../../src/transport/net.cc#L3110) |
| `int stepSize` | 独占模式下每个槽的字节容量，即该协议区长度除以 NCCL_STEPS。 [源码](../../src/transport/net.cc#L3133) |  |
| `char* localBuff` | 当前协议区在接收 Proxy 视图中的基址，计算目标地址时作为加法起点。 [源码](../../src/transport/net.cc#L3138) |  |
| `int buffSlot` | 控制表的循环下标。例子为 `(base + posted) % 8 = 2`。 | 它决定要读写哪个 `offsFifo` 项。独占路径还用它算协议区的固定槽偏移。 [源码](../../src/transport/net.cc#L3143) |
| `int sharedBuffSlot` | 当前子任务在共享池中的循环位置，还要结合 nsubs 和 channel 算出真实偏移。 [源码](../../src/transport/net.cc#L3149) |  |
| `int offset` | 共享池起点到实际数据位置的字节数。 | `sharedBuffersGet()` 回填算好的距离，接收 Proxy 用它计算 `ptrs[]`，并写给 `offsFifo[2]`，GPU 才能访问同一片。 [源码](../../src/transport/net.cc#L3155) |
| `volatile uint64_t* recvTail` | 本机接收进度数字存放的地址。 | B 的接收 Proxy 在网络完成、数据能被 GPU 读以后，向这个地址写 3。同期设备原语从自己 `conn.tail` 指向的位置读到 3。 [源码](../../src/transport/net.cc#L3437) |
| `uint64_t done` | 从 sendHead 指向的 GPU 消费计数读出的实际值。 | Proxy 用它判断接收缓冲能回收多少步。 [源码](../../src/transport/net.cc#L3484) |

**NET 发送 Proxy 怎样得到一片数据的地址**。发送 GPU 写好槽，然后 Proxy 将这一片交给网络。

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| `void* mhandle` | 当前协议的登记句柄，最后与具体 buff 和 size 一起传给 ncclNetIsend()。 [源码](../../src/transport/net.cc#L2471) |  |
| `volatile int* sizesFifo` | 指向本机发送 GPU 写入有效长度的数组，空槽用 -1 表示。 [源码](../../src/transport/net.cc#L2553) |  |
| `int size` | 本片实际发送字节数，从 sizesFifo[buffSlot] 读取。 [源码](../../src/transport/net.cc#L2565) |  |
| `char* buff` | 给后端的发送源地址：共享池加 offsFifo 的字节距离，独占区加 buffSlot*stepSize 的固定距离。 [源码](../../src/transport/net.cc#L2571) |  |
| `volatile uint64_t* sendHead` | 用于向 GPU 发布可写/可复用进度的地址，取 GDRCopy 同步视图或 sendMem->head。 [源码](../../src/transport/net.cc#L2694) |  |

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

先分清整组结果与本通道的一片结果。发送 Proxy 把整组交给插件处理，因此它需要 `reqSlot.recvBuff`。GPU 只取属于自己的那一片，因此它使用自己连接上的 `offsFifo[slot]`。

**`struct collNetRecvConnectInfo`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct collNetRecvConnectInfo`（整体）** | 接收端向同组参与者交换的插件握手记录。 | 各方用交换回来的 `collNetHandle` 建集合连接。每个 rank 在插件组的位置则从 `collNetConnectArgs` 传入。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L20) |
| `int rank;` | 声明中留的 rank 字段。 | 这里实际传给 sharedConnect() 的 group rank 来自 collNetConnectArgs.rank。 |
| `int nranks;` | 声明中留的组大小字段。 | 此建链路径实际把 collNetConnectArgs.nranks 交给 sharedConnect()。 |
| `collNetHandle_t collNetHandle;` | 后端监听返回的握手信息，类型 `collNetHandle_t` 是固定长度字符数组。 | 收集参与者的这些句柄后，`sharedConnect()` 用它们建立插件连接。 |

**`struct collNetSendConnectInfo`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct collNetSendConnectInfo`（整体）** | 本地 CollNet 接收方送给本地发送方的一份准备信息。发送方负责调用插件，因此需要同时知道插件输入该从哪里读、结果可以写向哪里。 | 本机接收 Proxy 将结果池的注册句柄与请求表地址通过此结构交给发送 Proxy。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L39) |
| `void* mhandles[NCCL_NUM_PROTOCOLS];` | 属于接收结果池的注册句柄数组。 | 接收 Proxy 登记结果池后填入，发送 Proxy 保存为 `recvMhandles`。向插件提交 `iallreduce` 时将它作为结果侧句柄。 |
| `void* reqFifo;` | 接收 Proxy 那张二维请求表的起始地址。 | 发送 Proxy 把它转成指向一行的 `reqSlot (*)[NCCL_STEPS]`。运行时 `reqFifo[0][2]` 的第一个下标选组，第二个选本组的循环槽。 |

**`struct collNetConnectArgs`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct collNetConnectArgs`（整体）** | Host 请求 Proxy 建 CollNet 连接时带的参数。 | 告诉 Proxy 本端在插件集合组中的编号、参与总数、去哪张表找已交换的信息。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L596) |
| `int rank;` | 这个网络参与者在 CollNet 插件集合组中的编号。 | Proxy 用它选 `connectInfos` 的对应项，后续可保存到资源的 `collNetRank`。 |
| `int nranks;` | 这次插件集合组有几个参与者。 | `sharedConnect()` 按该数量取得各参与者的握手句柄。 |
| `struct ncclConnect* connectInfos;` | 交换记录数组的起点。 | 接收方向用它建插件连接。发送方向从对应记录得到本机接收方已准备的结果句柄和请求表。 |

**`struct reqSlot`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct reqSlot`（整体）** | 两个 CPU Proxy 对一组尚在处理的网络归约使用的一条共同记录。可用它确认这组结果写到哪里，以及插件是否写完。 | 例如 `reqFifo[0][2]` 对应第 0 组的槽 2。GPU 看的是另一边已经更新的本机 `offsFifo[2]` 与 `tail`。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L223) |
| `volatile void* recvBuff;` | 整组结果的起点地址。本例是结果池基址加 41,943,040 B。 | 接收 Proxy 先填入，发送 Proxy 把地址交给插件。插件完成后，发送 Proxy 将这项置空，接收 Proxy 据此看出这个结果可进入发布阶段。 |
| `volatile int size;` | 这组里**一个子任务**的数据长度，示例为 262,144 B。 | 发送 Proxy 提交时填。接收 Proxy 用它乘组内 4 个子任务，得到整组 1,048,576 B 的处理范围。 |

<details>
<summary>逐成员看 CollNet 的地址表、收发资源、拓扑和共享池</summary>

**`struct setupReq`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct setupReq`（整体）** | CollNet Host Setup 发给 Proxy 的请求格式，与 net.cc 的同名结构各自独立。 | [transport/coll_net.cc](../../src/transport/coll_net.cc#L398) |
| `int netDev;` | 当前 head 使用哪个插件网络设备，由拓扑选择。 |  |
| `int useGdr;` | 结果或发送池是否使用显存，决定分配方式及插件注册地址的类型。 |  |

**`struct connectMapMem`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct connectMapMem`（整体）** | CollNet 某一次本地分配的起点和长度记录。控制区与共享数据池都可在 `map.mems[]` 中有各自的项。 | Proxy 用 CPU/后端视图注册池，Host Connect 用 GPU 视图填设备连接。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L165) |
| `char* gpuPtr;` | GPU 使用的内存起点。 | Host Connect 解码该结构的地址，再写入 `conn` 中相应的数据或控制指针。 |
| `char* cpuPtr;` | Proxy 侧用的内存基址。 | 若这项代表显存，Proxy 把该显存地址交给插件。若是主机区，可以用对应的主机地址。 |
| `int size;` | 这整块内存有多少字节。 | 注册数据池时把池大小交给插件，运行时再由请求指定只处理其中的一组片段。 |

**`struct connectMap`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct connectMap`（整体）** | CollNet 本地方向的内存布局。它给出控制区和 Simple 池的分配位置，再说明各字段和协议区在什么地方。 | Proxy Connect 返回这份布局的地址。Host 解出 GPU 能用的 `head/tail/offsFifo/buffs[SIMPLE]` 并填写设备连接。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L184) |
| `int shared;` | 共享内存标记字段。 | CollNet Simple 数据区用 sharedBuffersInit() 准备共享池，ADD_POINTER 在该项编码共享块。 |
| `struct connectMapMem mems[NCCL_NET_MAP_MEMS];` | 按内存区编号保存每块地址信息，包括主机控制区、共享池以及可选 GDRCopy 同步区。 |  |
| `uint32_t sendMem;`（`offsets` 内） | 发送控制头的索引与偏移编码。 |  |
| `uint32_t recvMem;`（`offsets` 内） | 接收控制头的索引与偏移编码。 |  |
| `uint32_t buffs[NCCL_NUM_PROTOCOLS];`（`offsets` 内） | 协议区的索引与偏移编码；此路径配置 Simple 对应项。 |  |
| `struct { … } offsets;` | 打包偏移组成的成员。 | GET_POINTER 按指定 CPU/GPU 视图还原实际地址。 NET 编码的 bit 31 表示共享、bit 30 表示设备内存、bit 29 表示有效，低 29 位为块内字节偏移。CollNet 也用这种地址编码。 |

**`struct sendResources`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct sendResources`（整体）** | 本地 CollNet 发送 Proxy 的资源。它同时要知道输入在自己的哪个池中，以及归约完的结果应写到接收 Proxy 准备的哪里。 | 提交 `iallreduce` 时分别取输入地址、结果地址与各自的注册句柄。完成后，它回到共享请求表标记这一组结束。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L238) |
| `struct connectMap map;` | 资源内嵌的布局，Proxy Connect 完成后把这张表的地址回给 Host。 |  |
| `void* collNetComm;` | 已建立的插件集合连接对象。 | `sharedConnect()` 返回它，之后缓冲注册、归约和必要的可见性处理都用这个对象。 |
| `struct ncclSendMem* sendMem;` | 本方向本机的发送控制结构地址。 | 发送方向可用其中 `head` 通知 GPU 可写。接收方向则从自己的 `head` 看 GPU 是否用完本片。 |
| `struct ncclRecvMem* recvMem;` | 本方向本机的接收控制结构地址。 | 发送方向经它处理 GPU 发布的长度和进度。接收方向用它发布 `offsFifo` 和 `tail`。 |
| `int rank;` | 声明中的通用 rank 字段。 | 此处真正保存请求组内 rank 的成员是 collNetRank。 |
| `int nranks;` | 声明中的组大小字段。 | 建插件连接时直接使用 Connect 请求 args->nranks。 |
| `int netDev;` | 所用插件网络设备编号，决定 sharedConnect() 的设备项和追加队列。 |  |
| `int useGdr;` | 标记这一方向的 Simple 池是否用显存；注册时由此选择 NCCL_PTR_CUDA 或 NCCL_PTR_HOST。 |  |
| `uint64_t* gdcSync;` | 启用同步加速时的 CPU 映射地址。 | 发送侧发布 head，接收侧发布 tail。 |
| `void* gdrDesc;` | GDRCopy 分配的描述句柄，Proxy Free 以它撤销相应映射。 |  |
| `void* sendMhandles[NCCL_NUM_PROTOCOLS];` | 本机发送侧输入池的注册句柄。 | 发送 Proxy 注册自己的输入池得到它。调用插件时用它说明输入地址归哪个已登记缓冲区。 |
| `void* recvMhandles[NCCL_NUM_PROTOCOLS];` | 本机接收侧结果池的注册句柄。 | 接收 Proxy 经 `collNetSendConnectInfo` 交给发送 Proxy。提交插件请求时作为结果地址的句柄。 |
| `uint64_t step;` | 该 Proxy connector 的总步数进度。 | 下一 task 用于选起始 base，防止沿用已经用过的绝对 step。 |
| `struct reqSlot (*reqFifo)[NCCL_STEPS];` | 指向接收 Proxy 自身请求表的一行的指针。行有 `NCCL_STEPS` 项。 | 用 `reqFifo[group][buffSlot]` 找本组本步的整组结果起点，后端完成后通过同一项通知接收 Proxy。 |
| `int collNetRank;` | 本网络参与者在插件集合组的编号。 | Proxy Connect 从 `args->rank` 得到。GPU 选择伪 peer 时依旧用通信组的 `nRanks` 做设备连接表下标。 |

**`struct recvResources`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct recvResources`（整体）** | 本地 CollNet 接收 Proxy 的资源。它既负责选一块可写入的结果区，也负责结果到达后把每一片的地址告诉 GPU。 | 它自己持有请求表和结果池注册句柄，发送 Proxy 通过交换记录得到这两者的访问方式。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L307) |
| `struct connectMap map;` | 资源内嵌的布局，Proxy Connect 完成后把这张表的地址回给 Host。 |  |
| `void* collNetComm;` | 已建立的插件集合连接对象。 | `sharedConnect()` 返回它，之后缓冲注册、归约和必要的可见性处理都用这个对象。 |
| `struct ncclSendMem* sendMem;` | 本方向本机的发送控制结构地址。 | 发送方向可用其中 `head` 通知 GPU 可写。接收方向则从自己的 `head` 看 GPU 是否用完本片。 |
| `struct ncclRecvMem* recvMem;` | 本方向本机的接收控制结构地址。 | 发送方向经它处理 GPU 发布的长度和进度。接收方向用它发布 `offsFifo` 和 `tail`。 |
| `int rank;` | 声明中的通用 rank 字段。 | 此处真正保存请求组内 rank 的成员是 collNetRank。 |
| `int nranks;` | 声明中的组大小字段。 | 建插件连接时直接使用 Connect 请求 args->nranks。 |
| `int netDev;` | 所用插件网络设备编号，决定 sharedConnect() 的设备项和追加队列。 |  |
| `int useGdr;` | 标记这一方向的 Simple 池是否用显存；注册时由此选择 NCCL_PTR_CUDA 或 NCCL_PTR_HOST。 |  |
| `uint64_t* gdcSync;` | 启用同步加速时的 CPU 映射地址。 | 发送侧发布 head，接收侧发布 tail。 |
| `uint64_t* gdcFlush;` | 接收方向记录可用于 GDR 可见性处理的读地址。 |  |
| `void* gdrDesc;` | GDRCopy 分配的描述句柄，Proxy Free 以它撤销相应映射。 |  |
| `void* mhandles[NCCL_NUM_PROTOCOLS];` | 本地结果池的注册句柄。 | 接收 Proxy 注册结果池得到。除了留在接收资源中，还经 `collNetSendConnectInfo` 传给发送 Proxy。 |
| `uint64_t step;` | 该 Proxy connector 的总步数进度。 | 下一 task 用于选起始 base，防止沿用已经用过的绝对 step。 |
| `struct reqSlot reqFifo[COLLNET_MAX_GROUPS][NCCL_STEPS];` | 接收 Proxy 实际持有的二维数组。每一项都是 `reqSlot`，按组号和循环槽查找。 | 给插件选结果位置时写此项并让发送 Proxy 读。接收侧最终将每个子任务自己的字节偏移写到各自的 `offsFifo`。 |
| `int collNetRank;` | 本网络参与者在插件集合组的编号。 | Proxy Connect 从 `args->rank` 得到。GPU 选择伪 peer 时依旧用通信组的 `nRanks` 做设备连接表下标。 |

**`struct sharedResources`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct sharedResources`（整体）** | 按网络设备保存 CollNet 插件连接的状态。多个通道若使用同一设备，可以查询这里已准备好的连接。 | `sharedListen()/sharedConnect()` 建立或取得对象，最后一个使用者离开后按引用计数释放。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L875) |
| `void* collNetListenComms[MAXCHANNELS];` | 各 netDev 的插件 listen 对象，组建插件连接前用它得到并管理握手句柄。 |  |
| `void* collNetComms[MAXCHANNELS];` | 各 netDev 已建好的插件集合连接，其他共用的方向或通道可取同一个对象。 |  |
| `int commRefCount[NCCL_MAX_NETDEVS];` | 每个网络设备对应的连接还有几个使用者。 | 共享使用时增加，用完时减少。计数归零后才关闭相关连接。 |

**`struct ncclProxySharedCollNet`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclProxySharedCollNet`（整体）** | 一个 Proxy 管理的 CollNet 可复用数据池状态。主机池和显存池各有自己的基址。 | 连接第一次需要某种内存时申请，每个池都包含发送半区和接收半区，后续连接可以再次取用。 [include/proxy.h](../../src/include/proxy.h#L419) |
| `int size;` | 一种类型的完整池的字节数。 | 取 `nChannels=8`、Simple 为 4 MiB 时，`2*8*4 MiB=64 MiB`，发和收各分 32 MiB。 |
| `char* cudaBuff;` | 共享显存池的起点。 | 第一次有 GDR 的方向需要用到该池时分配并记录，已分配则取原地址。 |
| `char* hostBuff;` | 共享主机池的起点。 | 第一次走主机中转时分配并记录。若另一个方向也用主机池，就可使用同一块池中自己的半区。 |
| `struct ncclProxyArgs* proxyAppend[2*NCCL_MAX_NETDEVS];` | 每个网络设备的发送队列与接收队列的追加位置。 | 后来到的同方向任务可沿对应条目接入调度。 |
| `void* resources;` | 插件连接共享状态的地址。 | 通过它找到 `sharedResources`，那里面保存监听对象、已建插件连接和使用次数。 |

**`struct ncclDirect`**

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`struct ncclDirect`（整体）** | CollNet 通道里负责机内收发的关系记录，保存向哪些 GPU 发、从哪些 GPU 收，以及哪条边通向网络。 | 设备的 CollNet 原语查这里的 `out`、`up`、`down` 选择连接。 [include/devcomm.h](../../src/include/devcomm.h#L510) |
| `int depth;` | 用于 CollNet 机内关系的深度信息。 |  |
| `int out;` | 通向插件网络路径的设备连接表下标。 | 网络接入的 rank 将这里设为 `nRanks`，随后查 `devPeers[nRanks].recv[0]` 或 `send[1]`。 |
| `int nHeads;` | 这个 channel 在本机的网络接入 rank 数。 | GPU 算片时据此分配各 head 的工作。 |
| `int headRank;` | 当前 rank 是哪个 head 的编号；非 head 走本机上行或下行的对应分支。 |  |
| `int shift;` | 机内各 rank 使用的轮转偏移，用于分配发给各 head 的片。 |  |
| `int up[NCCL_MAX_DIRECT_ARITY];` | 机内上行 peer 数组，设备原语据此寻找本机到 head 的边。 |  |
| `int down[NCCL_MAX_DIRECT_ARITY];` | 机内下行 peer 数组，结果由 head 沿这些边分给其他 rank。 |  |

</details>

<details>
<summary>逐变量看 CollNet 拼组、提交和发布结果</summary>

**CollNet 分池、拼组与发布结果用到的变量**。分清整组结果的地址、连接上的槽号和池内的槽号。

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| `int type` | 0 选发送半区，1 选接收半区。 | 算全池槽号时它乘 NCCL_STEPS 得到方向间距。 [源码](../../src/transport/coll_net.cc#L1138) |
| `int slot` | 该半区内部当前池步的编号。 [源码](../../src/transport/coll_net.cc#L1138) |  |
| `int channel` | 这个池步内的起始 channel，整组接收时传 startChannel。 [源码](../../src/transport/coll_net.cc#L1138) |  |
| `int* offset` | 以字节为单位的输出位置，函数写 *offset=slotSize*globalSlot。 [源码](../../src/transport/coll_net.cc#L1138) |  |
| `int slotSize` | 一个 channel 一步预留的字节数，由 Simple 容量除以 NCCL_STEPS 得出。 [源码](../../src/transport/coll_net.cc#L1144) |  |
| `int globalSlot` | 一维全池编号，将方向 type、池内步号 slot、通道 channel 合成一个位置。 [源码](../../src/transport/coll_net.cc#L1149) |  |
| `int bank` | 根据 useGdr 选共享显存或共享主机内存块编号，给 map.mems[bank] 使用。 [源码](../../src/transport/coll_net.cc#L1401) |  |
| `void* sendMhandle` | 输入池的插件注册句柄，发送 Proxy 从自己注册结果中按协议取。 [源码](../../src/transport/coll_net.cc#L1910) |  |
| `void* recvMhandle` | 输出池的插件注册句柄，来自本机接收 Proxy 交来的记录。 [源码](../../src/transport/coll_net.cc#L1915) |  |
| `int group` | 当前子任务 s 除以每组最大子任务数得到组号，选择 reqFifo 的行。 [源码](../../src/transport/coll_net.cc#L2013) |  |
| `int buffSlot` | 从绝对步数得到的循环槽位置。本例是 2。 | 它选中请求表的第二维 `reqFifo[group][2]`，也用于每条连接的控制区数组位置。 [源码](../../src/transport/coll_net.cc#L2018) |
| `int sharedBuffSlot` | 从本次操作自己的步数得到的池内循环位置。 | 把它传给共享池寻址。示例中 `base=0` 时与 `buffSlot` 都是 2。`base` 不是 8 的倍数时二者可能不同。 [源码](../../src/transport/coll_net.cc#L2023) |
| `int totalSize` | 一次插件归约的整组字节数。 | 四片各 262,144 B，得 1,048,576 B。这个结果随后除以元素宽度。 [源码](../../src/transport/coll_net.cc#L2030) |
| `int count` | 插件本次归约需要处理的元素数。 | 对 `float` 把 1,048,576 B 除以 4，给 `iallreduce` 传 262,144 个元素。 [源码](../../src/transport/coll_net.cc#L2035) |
| `char* sendAddress` | 当前组的整个输入区域首址。 | 从这一操作的共享区起点加上前面各组占用的字节数。 [源码](../../src/transport/coll_net.cc#L2042) |
| `int startChannel` | 接收端决定本组在该步从哪个 channel 位置开始存，组 0 对应 0。 [源码](../../src/transport/coll_net.cc#L2338) |  |
| `int offset` | 由 sharedBuffersGet() 写回的组起始字节偏移。 | 加到 localBuff 后成为 reqSlot.recvBuff。 [源码](../../src/transport/coll_net.cc#L2344) |
| `volatile int* offsFifo` | 这一条接收连接的设备偏移数组地址。 | Proxy 给组内第 4 片对应连接的 `offsFifo[2]` 写 42,729,472。这个数指向组内第 4 片，而共享请求的结果指针指向整组起点。 [源码](../../src/transport/coll_net.cc#L2477) |
| `volatile uint64_t* recvTail` | 发布给 GPU 的可读进度地址，写偏移之后才改进度。 [源码](../../src/transport/coll_net.cc#L2485) |  |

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

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| **`union ncclLLFifoLine`（整体）** | LL 缓冲中 16 B 的布局。真实数据字与发送方写入的标志交替放在同一行。 | 接收 GPU 读取该行后检查两个标志都等于本步的期望值，才能使用同一行的两个数据字。 [include/devcomm.h](../../src/include/devcomm.h#L137) |
| `uint32_t data1;` | 第一个 32 位数据字。 |  |
| `uint32_t flag1;` | 第一个数据字旁的 32 位进度标志，由发送原语写，接收原语与预期 flag 比较。 |  |
| `uint32_t data2;` | 第二个 32 位数据字。 |  |
| `uint32_t flag2;` | 第二个进度标志，接收代码同时检查两个标志。 |  |
| `uint64_t v[2];` | 同一行作为两个 uint64_t 查看，适合按两个宽字搬运。 |  |
| `int4 i4;` | 同一行作为 CUDA int4 向量查看，可一次处理 4 个 32 位字段。 |  |

**LL 用哪些有类型的变量定位数据行**。这里寻址的单位是整行 ncclLLFifoLine。

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| `const int stepLines` | 一槽有多少个 LL 数据行，协议字节数先除步数，再除每行字节数。 [源码](../../src/collectives/device/prims_ll.h#L48) |  |
| `uint64_t recvStep[MaxRecv]` | 每个输入 peer 的接收步号，用于得到行偏移和期望 flag。 [源码](../../src/collectives/device/prims_ll.h#L94) |  |
| `uint64_t sendStep[MaxSend]` | 每个输出 peer 的发送步号，用于计算要写的行及标志。 [源码](../../src/collectives/device/prims_ll.h#L98) |  |
| `union ncclLLFifoLine* recvBuff[MaxRecv]` | 每个接收连接的 LL 协议区行指针基址。 [源码](../../src/collectives/device/prims_ll.h#L102) |  |
| `union ncclLLFifoLine* sendBuff[MaxSend]` | 每个发送连接的 LL 协议区行指针基址。 [源码](../../src/collectives/device/prims_ll.h#L106) |  |
| `uint32_t recvFlag(int i)` | 从第 i 个输入连接的 recvStep 计算 32 位标志。 | 读取 flag1 和 flag2 时都与它比较。 [源码](../../src/collectives/device/prims_ll.h#L179) |

**LL128 用哪些有类型的变量定位数据行**。区域以 uint64_t* 寻址，一整行 16 项，最后一项是标志。

| 源码声明 | 它保存什么或负责什么 | 谁写入，接着怎么用 |
| --- | --- | --- |
| `const int stepSize` | 一个槽占多少个 uint64_t 存储项，由 LL128 的协议容量换算。 [源码](../../src/collectives/device/prims_ll128.h#L58) |  |
| `const bool flagThread` | 标记当前线程是否负责处理行的标志位置。 [源码](../../src/collectives/device/prims_ll128.h#L66) |  |
| `uint64_t recvStep[MaxRecv]` | 每个接收 peer 的绝对步号。 [源码](../../src/collectives/device/prims_ll128.h#L127) |  |
| `uint64_t sendStep[MaxSend]` | 每个发送 peer 的绝对步号。 [源码](../../src/collectives/device/prims_ll128.h#L131) |  |
| `uint64_t* recvBuff[MaxRecv]` | 接收端 LL128 协议区基址。 [源码](../../src/collectives/device/prims_ll128.h#L135) |  |
| `uint64_t* sendBuff[MaxSend]` | 发送端 LL128 协议区基址。 [源码](../../src/collectives/device/prims_ll128.h#L139) |  |
| `uint64_t recvFlag(int i)` | 计算第 i 个接收 peer 当前应见到的标志，即它的 recvStep+1。 [源码](../../src/collectives/device/prims_ll128.h#L205) |  |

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
