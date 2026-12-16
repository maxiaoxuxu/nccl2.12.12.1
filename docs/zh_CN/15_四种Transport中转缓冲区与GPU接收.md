# NCCL 2.12.12 第 15 章 · 四种传输方式的中转缓冲区与 GPU 接收

**先看当前这条连接经过什么内存，再看谁负责搬运和通知完成。** 假设 rank 0 的 GPU A 有应用输入，rank 1 的 GPU B 要拿到数据。P2P 让两张 GPU 访问同一块显存，SHM 让它们访问同一份主机共享页，NET 让网络后端在两端各自的中转区之间搬运。CollNet 在网络侧执行集合归约，接收端拿回来的是归约结果。

本章依据 [NCCL 2.12.12 源码](../../makefiles/version.mk)。P2P、SHM、NET 用同一个双卡 Ring Broadcast + Simple 算例，发送 256 个 `float`（1,024 B）。CollNet 用 AllReduce + Simple，追踪一组输入和其中一个结果片。容量表采用 x86-64 默认配置，详细计算见[协议区和槽距](#sizes)。

<a name="transport-framework"></a>

## 1. 四种传输方式如何选、数据怎么走

| 传输方式 | 何时使用 | 数据经过哪里 | 谁推进数据 | 申请与注册入口 |
| --- | --- | --- | --- | --- |
| [P2P · GPU 点对点](#p2p) | 同机、共享内存设备一致且 GPU 路径通过检查，可有中间 GPU | Write 的 Simple 中转槽在接收显存，Read 的 Simple 中转槽在发送显存 | 两端 GPU 读写槽和进度。CPU 代理在建链时申请显存 | `p2pProxySetup()` 分配显存，导出 CUDA 进程间内存句柄 |
| [SHM · 同机主机共享内存](#shm) | 两端在同一主机、共享内存设备一致，且该传输已启用 | 两端从各自的 GPU 映射地址访问 B 在主机内存中的同一槽 | 两端 GPU 访问共享页并交换进度 | `ncclShmOpen()` 创建或打开文件，映射后调用 `cudaHostRegister()` |
| [NET · 普通网络传输](#net) | 普通边走所选网络后端，典型是跨机，也有同机场景 | A 的本地槽 → 网络 → B 的本地槽。按后端能力和拓扑使用主机内存或显存 | GPU 与本机 CPU 代理交接。代理投递并轮询网络请求 | NET 的 `sendProxyConnect()/recvProxyConnect()` 取缓冲，再调 `ncclNetRegMr()` |
| [CollNet · 集合网络传输](#collnet) | 通信器启用集合网络，插件及拓扑支持，建链通过，操作选中 CollNet 算法 | 节点内汇聚 → 发送池 → 插件归约 → 结果池 → GPU 取回各自片段 | 两个方向的本机 CPU 代理用 `reqFifo` 交接整组地址，插件完成集合归约 | CollNet 的 `recvProxyConnect()/sendProxyConnect()` 取共享池，再调 `collNetRegMr()` |

`ncclTransportP2pConnect()` 先标记需要建链的通道，`ncclTransportP2pSetup()` 再调用 `selectTransport()`，按函数表顺序询问 P2P、SHM、NET，采用首个通过 `canConnect()` 的实现。NET 的 `canConnect()` 允许跨机连接。同机时，`NCCL_NET_DISABLE_INTRA=1` 会令这组回调拒绝该边。广播、归约等算法决定本次经过哪些边，Simple、LL、LL128 决定每条边内部怎样存放数据和判定就绪。CollNet 的插件边由 `ncclTransportCollNetSetup()` 单独建立，通过 `peers[nRanks]` 访问。CollNet 仍需为机内边建立普通连接。源码见 [普通连接的选择和回调](../../src/transport.cc#L94-L147)、[NET 的选择回调](../../src/transport/net.cc#L419)和 [CollNet 初始化与节点内连接](../../src/init.cc#L2070-L2168)。

代理是 NCCL 的后台 CPU 线程。本章把控制服务的建链回调和数据进度线程的运行时回调分开画。读图时从上往下。蓝色箭头表示调用，含函数指针回调。橙色虚线表示交换描述、填连接字段或发布进度。绿色箭头表示实际数据写入。每节的调用图和缓冲区图都可以单独打开查看。

按问题跳转 · [P2P 的 2 MiB 和 10 MiB](#p2p-size) · [SHM 共享页何时可读](#shm-runtime) · [NET 如何从 A 槽搬到 B 槽](#net-runtime) · [CollNet 如何交接整组结果](#collnet-runtime)。

**逐调用阅读** · [P2P 的申请请求与映射](#p2p-hop-by-hop) · [SHM 的文件、注册和 GPU 地址](#shm-hop-by-hop) · [NET 的申请逻辑](#net-buffer-sizing-detail)、[共享池初始化](#net-shared-init-call)、[跨进程主机映射](#net-shm-call-flow)、[代理运行时](#net-runtime)和[槽位复用](#net-proxy-reuse-walkthrough) · [CollNet 的三次地址交接](#collnet-hop-by-hop)和[整组请求](#collnet-request-hop) · [实际内存申请函数](#transport-allocators)。

**公共对象速查** · `peers[peer].send/recv[connIndex]` 是 Host 端连接入口。每个 `ncclConnector` 管理该方向的回调表和私有资源，其中 `conn` 是 GPU 原语要读取的连接信息。建链把连接拷到 `devPeers`。应用每次执行时另交一个 `ncclWorkElem`，提供本次用户地址和元素数。第一次阅读可先进入四种传输，查字段时再回到[公共结构体](#connector-fields)、[GPU 如何同时取得两类地址](#transport-code)与[变量索引](#member-variable-index)。

<a name="p2p"></a>

## 2. P2P · A 和 B 的 GPU 可以访问同一个显存槽

### 2.1 从 p2pCanConnect 进入 P2P Write

`p2pCanConnect()` 先检查两端的主机和共享内存设备标识，再查拓扑与 CUDA peer access。拓扑返回中间 rank 时，函数可以在这里通过。对直接邻居，当两张卡都能在本进程枚举时，函数检查 CUDA peer access，并用一次小块显存分配探测传统 CUDA 进程间句柄支持，随后复用探测结果。设备不可见的分支另按 CUDA 版本判断。下面先跟 **P2P Write** 的 A→B，再在 [2.7](#slice-example) 对照 Read。源码见 [p2pCanConnect](../../src/transport/p2p.cc#L227-L318) 和 [Read 决策](../../src/transport/p2p.cc#L370-L383)。A 的发送块主要放消费进度 `head`。B 的接收块前面是 `tail` 等控制成员，后面紧放 LL、LL128、Simple 三段。A 的 GPU 写 B 显存里的槽，B 的 GPU 从那一槽读。两边 Host 的 `resources->devMem` 各指向自己这一方向的块，Connect 里的局部 `remDevMem` 指向对端的块。

### 2.2 P2P 专用结构体 · 先区分原始显存和映射地址

| 结构体与归属 | 关键成员 | 谁填写、下一步交给谁 |
| --- | --- | --- |
| `p2pConnectInfo`，Host 建链描述 | `rank`、`read`、`p2pBuff` | `p2pSendSetup()/p2pRecvSetup()` 填写，Bootstrap 交换给另一端的 Connect。这里的 `rank` 标识实际分配者，走中间 GPU 时会变 |
| `ncclP2pBuff`，分配结果 | `directPtr`、`devIpc` | `p2pProxySetup()` 返回。映射方通过 `p2pMap()` 得到当前进程可使用的地址 |
| `p2pSendResources`、`p2pRecvResources`，各方向 Host connector 的私有资源 | `devMem`、`sendMemIpc`、`recvMemIpc` | `transportResources` 挂住资源。Setup 填本方向的 `devMem`，Connect 再打开对端。释放时用两个 IPC 字段跟踪需要关闭的映射 |

对 A→B 而言，A 的 `devMem` 类型为 `ncclSendMem*`，B 的为 `ncclRecvMem*`。Connect 中的局部变量 `remDevMem` 则分别指向对端的接收块和发送块。结构定义见 [P2P 私有类型](../../src/transport/p2p.cc#L20-L89)，逐成员解释见 [2.8](#p2p-member-reference)。

### 2.3 谁调用谁 · 从申请显存到 GPU 搬一片

[![P2P 调用图。两端 Setup 请求分配代理申请显存，交换分配描述后各自 Connect，GPU 发送和接收原语访问同一槽。](transport-buffer-diagrams/08-p2p-call-chain.svg)](transport-buffer-diagrams/08-p2p-call-chain.svg)

建链调用从 `ncclTransportP2pSetup()` 的方向回调出发。Setup 通过 `ncclProxyCall(ncclProxyMsgSetup)` 把大小交给控制代理。服务线程通过 `proxyProgressAsync()` 调用 P2P 的 `p2pProxySetup()`。Host 之后用 `p2pMap()` 先取得本方向的分配地址，交换描述后再经 Connect 打开对端地址。GPU 运行期使用已填好的连接记录。源码见 [代理控制回调](../../src/proxy.cc#L2851-L2862)和 [P2P 回调表](../../src/transport/p2p.cc#L1017-L1022)。

<a name="p2p-hop-by-hop"></a>

#### 从 A 的申请大小追到 B 实际使用的显存指针

这里固定 `A=rank 0`、`B=rank 1`、通道 0、`connIndex=0`、P2P Write。A 的发送连接和 B 的接收连接各走一遍表中的 Setup。顺着表读一行，先找入参，再找回填的位置。

| 源码调用 | 这一步传给谁、怎么传 | 回填及下一步 |
| --- | --- | --- |
| `p2pSendSetup()` / `p2pRecvSetup()` → `p2pGetInfo()` → `ncclTopoCheckP2p()` | 本端与对端 GPU 的 `busId` 和拓扑进入检查函数，通过指针回填 `useRead`、`intermediateRank`。随后 `NCCL_P2P_READ_ENABLE` 可覆盖 Read 选择。有 `graph` 且 `connIndex==1` 时 Setup 强制 Write | `info->read` 控制布局。`info->rank` 取实际分配方，普通情形是本端 rank，中间转接情形是 `intermediateRank`。[Read 选择](../../src/transport/p2p.cc#L370-L388) · [发送布局](../../src/transport/p2p.cc#L530-L576) |
| Setup → `ncclProxyConnect()` → `ncclProxyCall(ncclProxyMsgSetup)` | 消息走分配方的本机代理控制套接字。A 发送 `&sendSize`、长度 `sizeof(int)`。B 发送 `&recvSize`，长度相同。两端都把 `&info->p2pBuff` 设为回复落点 | 请求内容是对齐后的一个字节数。本例 A 发 2,097,152，B 发 10,485,760。对端用户地址与本次通信长度要到执行阶段才进入工作项。[发送请求](../../src/transport/p2p.cc#L575-L578) · [接收请求](../../src/transport/p2p.cc#L691-L694) |
| `p2pProxySetup()` → `ncclCudaCalloc<char>()` → `cudaMalloc()`、`cudaMemsetAsync()` | 代理从 `reqBuff` 取 `int size`。模板参数是 `char`，因此 `size` 个元素就是 `size` 字节。分配函数在内部流上清零并同步，再返回 | 原始地址同时存入 `connection->transportResources` 和回复的 `directPtr`。接着 `cudaIpcGetMemHandle()` 生成 `devIpc`，和 `directPtr` 一起通过套接字回填 `info->p2pBuff`。[代理分配](../../src/transport/p2p.cc#L961-L987) · [CUDA 分配实现](../../src/include/alloc.h#L203-L223) |
| 本端 Setup → `p2pMap(myInfo, ownerInfo, &info->p2pBuff, &resources->devMem, …)` | `ownerInfo` 来自 `peerInfo[info->rank]`。同进程按卡号需要调用 `cudaDeviceEnablePeerAccess()`，再采用 `directPtr`。跨进程调用 `cudaIpcOpenMemHandle()` | `resources->devMem` 从此代表自己这一方向的块在当前进程可访问的地址。需要关闭的 IPC 映射另存到对应的 `sendMemIpc` 或 `recvMemIpc`。[映射实现](../../src/transport/p2p.cc#L430-L454) |
| `ncclTransportP2pSetup()` → `bootstrapSend()/bootstrapRecv()` → 对端 Connect | A 给 B 的 `ncclConnect` 装 A 发送块的 `rank/read/p2pBuff`。B 给 A 的记录装 B 接收块的同类信息。普通连接每个待建通道和方向使用一个 128 B 的 `ncclConnect` 记录，可把同对端的记录合成一批交换 | A 的 `p2pSendConnect()` 用 B 的描述映射得到 `ncclRecvMem* remDevMem`。B 的 `p2pRecvConnect()` 用 A 的描述得到 `ncclSendMem* remDevMem`。[记录大小](../../src/include/transport.h#L114-L124) · [交换和 Connect](../../src/transport.cc#L466-L532) |
| Connect → `cudaMemcpyAsync()` → `loadSendConn()/loadRecvConn()` | Connect 填 `conn.buffs[]`、`head/tail`、`ptrExchange`、`redOpArgExchange`。Host 复制整个 `ncclConnector` 到对应设备条目，再同步建链流 | A 的 `loadSendConn()` 和 B 的 `loadRecvConn()` 从各自的 `devPeers` 取得这些指针。两端可使用数值不同的虚拟地址访问同一个物理区域。[P2P Connect](../../src/transport/p2p.cc#L733-L855) · [同步发布](../../src/transport.cc#L511-L539) · [原语装载](../../src/collectives/device/prims_simple.h#L1000-L1127) |

**运行时会用哪类地址？** `waitPeer()` 的顺序是先看 `offsFifo`，再看当前模板和连接标志是否走用户缓冲直达，最后才用固定协议槽。P2P 中转的 Write/Read 决定 **Simple 协议区归谁**。用户缓冲直达则由具体原语、`conn.direct`、工作项 `regUsed/direct` 等共同决定。直接写时接收方提供用户输出地址，直接读时发送方提供用户地址，归约场景可能还交换 `redOpArgExchange`。即使某片绕过协议槽，本版 Setup 仍按 Read/Write 的布局申请协议区。普通 Broadcast 中转算例调用的是 `send()/recv()`，见 [Simple 地址分支](../../src/collectives/device/prims_simple.h#L318-L387)、[直达地址交换](../../src/collectives/device/prims_simple.h#L1460)和[本章直达算例](#p2p-exchange)。

~~~mermaid
sequenceDiagram
  participant A as A Host
  participant PA as A 分配代理
  participant PB as B 分配代理
  participant B as B Host
  A->>PA: MsgSetup 传一个 int，值 2097152
  B->>PB: MsgSetup 传一个 int，值 10485760
  PA-->>A: 回填 ncclP2pBuff，地址与 CUDA IPC 句柄
  PB-->>B: 回填 ncclP2pBuff，地址与 CUDA IPC 句柄
  Note over A,B: Setup 先把各自一侧的映射留在 resources.devMem
  A-->>B: Bootstrap 交发送块描述，B Connect 导入 A 的发送块
  B-->>A: Bootstrap 交接收块描述，A Connect 导入 B 的接收块
  Note over A,B: A 与 B 填同一物理数据槽的可访问地址，各自发布到 devPeers
~~~

<a name="p2p-size"></a>

### 2.4 申请函数怎样把容量变成显存指针

| 按实际执行顺序看 | 代码与本例的值 | 产生什么，交给谁 |
| --- | --- | --- |
| P1 · `p2pSendSetup()` | 创建 `p2pSendResources` 并挂到 `send->transportResources`。`int sendSize = sizeof(struct ncclSendMem)`，`read=0` 时原值 4,096 B | `ALIGN_SIZE(sendSize, CUDA_IPC_MIN)` 将它变成 2,097,152 B，Setup 把这个大小发给分配方 Proxy |
| P2 · `p2pRecvSetup()` | 创建 `p2pRecvResources`。`int recvSize` 从 4,096 B 起，对 `buffSizes[p]` 逐段累加，Write 保留三个协议 | `4,096 + 524,288 + 4,915,200 + 4,194,304 = 9,637,888 B`，向上对齐为 10,485,760 B |
| P3 · `p2pProxySetup()` | 从 `reqBuff` 取出一个 `int` 大小。`ncclCudaCalloc((char**)&p2pBuff->directPtr, size)` 申请显存并清零 | `struct ncclP2pBuff` 在回复中包含 `directPtr` 与 `cudaIpcGetMemHandle()` 返回的 `devIpc`。原始分配地址保留在 Proxy 的 `connection->transportResources` 供释放 |
| P4 · Setup 返回后 `p2pMap()` | 同进程可使用 peer 可访问的指针。跨进程用 `cudaIpcOpenMemHandle()` 得到本进程的可用地址 | A 把地址写入 `p2pSendResources.devMem`，B 写入 `p2pRecvResources.devMem`。`p2pConnectInfo` 装着拥有者 rank、Read 标志与分配描述，供对端 Connect |

`CUDA_IPC_MIN = 2,097,152 B`。向上对齐用整数除法 `((n+a-1)/a)*a`。A 要 1 个对齐单位，B 的 9,637,888 B 大于 8 MiB、不到 10 MiB，要 5 个单位。所以 **A 申请一块 2 MiB，B 申请一块 10 MiB，合计 12 MiB**。三个协议区是 B 那一块里面的三个区间。拓扑若选择中间 rank，分配方改由 `p2pConnectInfo.rank` 指定。

![P2P Write 两次显存申请，B 块每个协议区及对齐余量](transport-buffer-diagrams/03-p2p-allocation.svg)

源码：[发送容量和请求](../../src/transport/p2p.cc#L552) · [接收容量和请求](../../src/transport/p2p.cc#L671) · [Proxy 申请及导出句柄](../../src/transport/p2p.cc#L961) · [映射选择](../../src/transport/p2p.cc#L430)。

#### Read/Write 的分配账与访问方式

记 `S=sizeof(ncclSendMem)`、`R=sizeof(ncclRecvMem)`，本版各为 4,096 B。记 `L`、`L128`、`P` 为 LL、LL128、Simple 协议区的配置字节数。每个方向的实际分配请求按 `CUDA_IPC_MIN=2 MiB` 向上取整。

| 布局 | A 的请求公式与默认值 | B 的请求公式与默认值 | GPU 怎样搬 Simple 数据 |
| --- | --- | --- | --- |
| Write | `alignUp(S, 2 MiB)`，4,096 → **2,097,152 B** | `alignUp(R+L+L128+P, 2 MiB)`，9,637,888 → **10,485,760 B** | A 将数据写到拥有 B 接收块的 GPU，B 从自己的映射读 |
| Read | `alignUp(S+P, 2 MiB)`，4,198,400 → **6,291,456 B** | `alignUp(R+L+L128, 2 MiB)`，5,443,584 → **6,291,456 B** | A 写发送块的 Simple 槽，B 从 A 发送块的映射读。LL、LL128 仍在接收块 |

默认值下两种布局都为 12 MiB，原因是各自对齐后相加刚好相同。**实际分配位置还有三种路径。** 同进程可用 CUDA peer 指针，跨进程按 CUDA IPC 导入。拓扑有中间 rank 时，Setup 以这个 rank 的代理为分配方，双方访问它提供的块，公式仍按相应方向计算。这几条路径都由 GPU 原语访问映射显存。2 MiB 对齐余量留在块尾，协议区起点仍紧接控制结构，随后按 `buffSizes[]` 逐段累加。出处见 [P2P 分配分支](../../src/transport/p2p.cc#L552-L578)和 [接收分配分支](../../src/transport/p2p.cc#L671-L694)。

### 2.5 Connect 把两边的 GPU 地址接起来

P5 交换 `ncclConnect` 中的 `p2pConnectInfo`。A 的 `p2pSendConnect()` 用 B 的描述得到 `struct ncclRecvMem* remDevMem`，B 的 `p2pRecvConnect()` 则用 A 的描述得到 `struct ncclSendMem* remDevMem`。**同一个局部变量名要结合函数看类型**。A 此时拿到的是 B 的接收块，B 拿到的是 A 的发送块。

| P6 · Host 写哪个连接成员 | A 的 `send->conn` | B 的 `recv->conn` | GPU 最后访问哪里 |
| --- | --- | --- | --- |
| `char *buffs[NCCL_NUM_PROTOCOLS]` | 从 `(char*)(remDevMem+1)` 开始分 LL、LL128、Simple | 从 `(char*)(resources->devMem+1)` 开始用相同公式分段 | 都定位在 B 的接收块 |
| `uint64_t *tail` | `&remDevMem->tail` | `&resources->devMem->tail` | B 的接收控制区 |
| `uint64_t *head` | `&resources->devMem->head` | `&remDevMem->head` | A 的发送控制区 |

P7 普通连接发布把 A 的 connector 复制到 `devPeers[1].send[0]`，B 的复制到 `devPeers[0].recv[0]`。表里的 `+1` 先跨过一个控制结构，转成 `char*` 后再按协议容量加字节。

同进程和跨进程的地址来源不同。释放连接时，Host 的 `p2pSendFree()/p2pRecvFree()` 关闭自己的 IPC 映射，原始显存由分配侧的 `p2pProxyFree()` 释放。源码：[可用性检查](../../src/transport/p2p.cc#L227) · [释放方向资源与分配](../../src/transport/p2p.cc#L879)。

![从 B 的接收结构到 A 的设备连接和实际显存](transport-buffer-diagrams/04-host-to-gpu.svg)

源码：[Send Connect](../../src/transport/p2p.cc#L733) · [Recv Connect](../../src/transport/p2p.cc#L813) · [Host 复制连接记录](../../src/transport.cc#L512)。

<a name="p2p-simple-code"></a>

### 2.6 A 的用户输入怎样成为 B 的用户输出

~~~mermaid
sequenceDiagram
  participant A as GPU A · 用户输入
  participant H as A 的发送控制区
  participant M as B 的接收显存 · 数据槽与 tail
  participant B as GPU B · 用户输出
  A->>H: P8 waitPeer 看到 head=2，槽 2 可以写
  A->>A: P9 srcs[0]=用户输入，dsts[0]=B 的 Simple 基址加槽偏移
  A->>M: P10 ReduceOrCopyMulti 将 1024 B 写入 B 的槽 2
  A->>M: P11 数据写入后同步，postPeer 发布 B 的 tail=3
  B->>M: P12 waitPeer 见 tail≥3，把槽 2 地址填给 srcs[0]
  B->>B: P13 ReduceOrCopyMulti 读 srcs[0]，写用户输出 dsts[0]
  B->>H: P14 postPeer 通过 conn.head 写回 3
~~~

- **P8–P10**。A 的 `prims.send()` 进入 `genericOp()`，从工作项取用户输入。等待线程检查 `head+8 >= step+StepPerSlice`，算好共享的目标指针列表。`subBarrier()` 后，搬运线程能看到这个地址，便从用户输入读 1,024 B 并写到 B 显存。
- **P11–P12**。A 的发布角色在数据写完、完成必要的系统可见性处理后更新 B 的 `tail`。B 的 `prims.recv()` 等到步 2 的数据可读，才把本片源地址给搬运线程。
- **P13–P14**。B 用同一个数据槽作为源、自己的用户输出作为目标。读完才把 A 的 `head` 更新为 3。A 第 10 步还用槽 2，那时判断 `3+8 >= 11`。

源码：[设备发送和接收入口](../../src/collectives/device/prims_simple.h#L1665) · [等待条件与槽地址](../../src/collectives/device/prims_simple.h#L318) · [GPU 实际搬运、同步与发布](../../src/collectives/device/prims_simple.h#L620)。

**把同一片的四个实参对齐。** 对中转算例的 A，`send(offset,nelem)` 使 `genericOp(srcIx=offset, dstIx=-1, remoteIx=-1, nelem, postOp=false)` 走输入角色加发送角色。B 的 `recv(offset,nelem)` 反过来用接收角色加本地输出角色，`dstIx=offset`。在 `genericOp()` 中，用户地址进入 `srcs[0]` 或 `dsts[0]`，`waitPeer()` 将协议槽地址填入另一侧。`subBarrier()` 让工作线程拿到完整地址数组，`ReduceOrCopyMulti()` 收到线程号、工作线程数、源/目的指针数组及本片元素数。此处经 Broadcast 参数转换，`T=int8_t`，所以首片传入 1,024 个元素。复制后的 `barrier()`、发送角色的系统范围内存栅栏以及 `postPeer()` 依次发生，接收方才可用新的 `tail` 判断数据已发布。[包装到模板实参](../../src/collectives/device/prims_simple.h#L1665-L1740) · [地址合并和搬运调用](../../src/collectives/device/prims_simple.h#L620-L670)

发送侧并非每一步都等待 `head` 等于当前步。若 `StepPerSlice=1`，槽 2 首次写入时，`head=0` 已满足 `head+8>=3`。图中的 `head=2` 是一个也能通过判断的状态。等到第 10 步再次用槽 2 时才必须看到 `head>=3`，表示 B 已经用完第 2 步的数据。接收判断则是 `tail>=step+StepPerSlice`，它既不加 8，也不靠 `head` 判断生产者的写入进度。[waitPeer 的两种等待条件](../../src/collectives/device/prims_simple.h#L318-L356)

<a name="slice-example"></a>

### 2.7 把槽 2 的显存地址算到底，再切换到 Read

假设 B 接收块基址 `0x20000000`。跳过控制区、LL、LL128，共 `5,443,584 B = 0x531000`，得到 `buffs[SIMPLE] = 0x20531000`。槽 2 再跳 `1,048,576 B = 0x100000`，所以 A 写、B 读的首地址为 `0x20631000`，右端不含的范围为 `[0x20631000, 0x20631400)`。这与 B 块内 `[6,492,160, 6,493,184)` 是同一段。跨进程时用各自的映射基址做同样计算。

![用户输入、中转显存槽和用户输出中的同一片 1,024 B](transport-buffer-diagrams/01-simple-slice.svg)

**P2P Read 时仍由两个 GPU 原语交接。** Setup 令 A 申请 `4,096 + 4,194,304 B` 后对齐为 6 MiB。B 留控制头、LL 和 LL128，原长 `5,443,584 B`，也对齐为 6 MiB。Send Connect 将 Simple 指向 A 的 `resources->devMem+1`，Recv Connect 将 Simple 指向 B 进程看见的 `remDevMem+1`。A 先写 A 自己的中转槽，B 再从 A 的显存把数据读回自己的用户输出。槽 2 距 A 块起点 `4,096 + 1,048,576 = 1,052,672 B`。`head` 仍在 A 的发送控制区，`tail` 仍在 B 的接收控制区。

<a name="p2p-exchange"></a>
**直接读写用户缓冲是另一项运行时选择。** 走该分支时，`setDataPtrs()` 通过 `ptrExchange` 交换用户缓冲地址。直接从远端用户输入做归约时还可用 `redOpArgExchange` 交换归约系数。上述中转算例用的是 `conn.buffs[SIMPLE]`。源码：[Read 的缓冲区指针](../../src/transport/p2p.cc#L763) · [运行时直达交换](../../src/collectives/device/prims_simple.h#L1460)。

<details>
<summary>进阶：直接访问对端用户缓冲时的地址与标量交换</summary>

**Simple 直达交换时的临时指针**。这些指针用来找到交换槽。登记地址和运行时写入槽里的值是两层。

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| `void const * inputBuf` | 设备用户输入基址。 | 从发送侧直接读输入的路径将它转换为 T* 后发布。 [源码](../../src/collectives/device/prims_simple.h#L1460)<br>**代入** 若 A 的用户输入起点为 `0x30000000`，直达读的对应提供方可用它作为要公开的地址来源。 |
| `void * outputBuf` | 设备用户输出基址。 | 接收侧提供直达写目标时将它用于设置 directBuff。 [源码](../../src/collectives/device/prims_simple.h#L1460)<br>**代入** B 直达写的提供方可将输出起点 `0x40000000` 用于地址交换，A 将从自己的视图写向同一份数据。 |
| `uint64_t redOpArg` | 本次要用或交换的归约参数位模式。 | 交换时拆成低和高 32 位。 [源码](../../src/collectives/device/prims_simple.h#L1460)<br>**代入** 若参数是 `float` 2.0 的低 32 位 `0x40000000`，发送设备线程把这组位通过参数槽分段传给接收线程。 |
| `struct ncclWorkElemReg* e` | 带映射地址的设备工作项。 | 若 regUsed 有效，从该对象选择已映射的对端地址。 [源码](../../src/collectives/device/prims_simple.h#L1460)<br>**代入** 若启用了集合直达的预登记地址，设备可按邻居索引从 e 的 `dnOutputs` 等数组取地址。 |
| `bool recvProvider` | 直达写时本接收线程负责提供输出指针，写到 slot 所在的交换槽。 [源码](../../src/collectives/device/prims_simple.h#L1470) | **代入** B 的当前线程若是直达写的接收发布角色，取真并写交换槽，以便 A 得到可写地址。 |
| `bool sendAcceptor` | 直达写时发送等待线程负责从 slot 取 B 的输出地址。 [源码](../../src/collectives/device/prims_simple.h#L1475) | **代入** A 的当前线程若等待直达写目标，取真并解码 B 提交的地址，随后据此定 `directBuff`。 |
| `bool sendProvider` | 直达读时本发送线程负责提供被读取的地址，还可发布归约标量。 [源码](../../src/collectives/device/prims_simple.h#L1480) | **代入** A 走直达读时可成为地址提供方，把可供 B 读的位置发布给它。 |
| `bool recvAcceptor` | 直达读时本接收线程负责取得对端可读的地址及需要的标量。 [源码](../../src/collectives/device/prims_simple.h#L1485) | **代入** B 走直达读时可成为接收方，从握手取 A 的地址与所需标量。 |
| `int regUsed` | 从带注册结果的工作项读出。 | 非零时用映射后的地址数组获得当前进程能访问的实际地址。 [源码](../../src/collectives/device/prims_simple.h#L1490)<br>**代入** 如果 `e->elem.regUsed` 允许使用预登记地址，对应分支会从 e 的地址数组取已映射地址。 |
| `void *volatile * slot` | 交换槽的地址。 | 解一次引用得到一个会被另一端更新的 void* 值。 [源码](../../src/collectives/device/prims_simple.h#L1502)<br>**代入** 如果 A 的发送控制块为 `0x10000000`，握手地址可为 `0x10000080`。访问 *slot 才是这一格的内容。 |
| `void * ptr` | 本线程从 *slot 读到的编码指针值，通过它或工作项内的映射计算 directBuff。 [源码](../../src/collectives/device/prims_simple.h#L1526) | **代入** 若地址通过与 slot 地址做异或来编码，接收方按同一位置解码，随后才能把它用作数据地址。 |
| `volatile uint64_t* argSlot0` | 直达读的第一槽地址，发送端写入带就绪位的标量低 32 位。 [源码](../../src/collectives/device/prims_simple.h#L1550) | **代入** 以发送块 `0x10000000` 为例，低半槽在 `0x10000088`，可写成低 32 位参数加上第 32 位就绪标志。 |
| `volatile uint64_t* argSlot1` | 第二槽地址，等于第一槽对应的基址加一个 uint64_t，存带就绪位的高 32 位。 [源码](../../src/collectives/device/prims_simple.h#L1555) | **代入** 高半槽在 `0x10000090`。接收方确认两个槽就绪后，取各自低 32 位并拼回完整参数。 |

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

### 2.8 P2P 字段速查与跨进程地址算例

有三份不同用途的记录。`ncclP2pBuff` 描述一次显存分配的结果。`p2pConnectInfo` 是发给对端的建链描述。自己的 `p2pSendResources` 或 `p2pRecvResources` 则保留**本端能用的地址**。以 A 为例，发送资源里的 `devMem` 指自己的发送块。以后拿到的局部变量 `remDevMem` 才指 B 的接收块。

<a name="p2p-member-reference"></a>
<a name="p2p-object-fields"></a>
<a name="typed-p2p-fields"></a>

<details>
<summary>展开结构体声明和逐项说明</summary>

**`struct ncclP2pBuff`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclP2pBuff`（整体）** | 一块 P2P 显存的分配结果。申请者既给出本进程知道的地址，也给出其他进程可用来打开映射的句柄。 | `p2pProxySetup()` 填它，Host 收到后把它放在 `p2pConnectInfo`，对端的 `p2pMap()` 再取出来。 [transport/p2p.cc](../../src/transport/p2p.cc#L21)<br>**代入** Proxy 为 B 申请显存后，返回显存信息。B 把建链需要的部分编码进消息交给 A。 |
| `void* directPtr;` | 负责申请的进程中，这块显存的起始地址。 | `ncclCudaCalloc()` 将起点写在这里。同进程可访问该显存时使用这个地址。分配者也保留它用于最终释放。<br>**代入** 同进程可以读取 `directPtr`=`0x20000000`，再沿它查 B 的协议区。 |
| `cudaIpcMemHandle_t devIpc;` | CUDA IPC 句柄。它是识别这块分配的一份 CUDA 信息。 | `cudaIpcGetMemHandle()` 从已分配地址生成它。另一个进程调 `cudaIpcOpenMemHandle()` 时用它取得自己进程中的可访问地址。<br>**代入** 跨进程时 A 调用 `CUDA` 用这个句柄打开 B 的分配，可能在 A 中得到 `0x60000000`。 |

**`struct p2pConnectInfo`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct p2pConnectInfo`（整体）** | P2P Setup 要发给对端的一份建链描述。这个结构承载信息，本片数据位于另外申请的显存区。 | 两边各自写好后交换。Connect 根据其中的 rank、读写布局和句柄打开对端的分配。 [transport/p2p.cc](../../src/transport/p2p.cc#L36)<br>**代入** B 的建链记录可以描述“这块在哪个 `rank` 分配、是否直接读、怎样打开它”。 |
| `int rank;` | 实际申请这块资源的 rank。常规例子中 A 的描述填 0，B 的填 1。 | 选中中间 rank 代为分配时这里填中间 rank。对端映射时按此值查分配方的 `peerInfo`。<br>**代入** 若 B 的 Proxy 在 B 上实际分配，记录 `rank`=1。若走中间分配，则填中间 `rank`。 |
| `int read;` | 决定 Simple 中转区放在哪端的整数标志。示例 Write 为 0，Simple 放 B。Read 为 1，Simple 放 A。 | Setup 用它算出哪边要多申请 Simple 的字节数，Connect 也用它挑协议区基址。`NCCL_P2P_READ_ENABLE` 可覆盖默认选择，`graph && connIndex == 1` 时 Setup 设为 0。<br>**代入** 本例 `P2P` Write 的 read=0，A 将使用 B 接收块内的 Simple 区。 |
| `struct ncclP2pBuff p2pBuff;` | 内嵌的 `ncclP2pBuff`，有显存地址和 IPC 句柄。 | 本端 Proxy 申请后回填，对端按进程关系使用合适信息，得到在本进程可访问的映射。<br>**代入** `p2pBuff` 可携带 B 块地址 `0x20000000` 和跨进程打开这块内存的句柄。 |

**`struct p2pSendResources`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct p2pSendResources`（整体）** | A 的 Host 发送 connector 保存的一份管理记录。它让后续函数找得到自己发送块的地址和需关闭的 IPC 映射。 | Setup 建立后放到 `send->transportResources`，Connect 和 Free 再以 `p2pSendResources*` 取回。 [transport/p2p.cc](../../src/transport/p2p.cc#L56)<br>**代入** A 在 Host 发送条目中保留分配和映射记录，clean up 时由这份对象逐项处理。 |
| `struct ncclSendMem* devMem;` | A 进程看到的 A 发送块地址，指向 `ncclSendMem`。 | Setup 时映射本端分配得到。A 的 Connect 从 `devMem->head` 取同步字段地址。Read 模式下，Simple 区从 `devMem+1` 后开始。<br>**代入** 本例可指向 A 地址空间里的发送块 `0x10000000`，`head` 和交换槽都在这块内存。 |
| `void* sendMemIpc;` | A 进程为发送块打开的 IPC 映射起点。同进程直接访问时可以为空。 | Setup 使用 IPC 打开该块时记入，释放连接时关闭这个映射。<br>**代入** A 若为自己这一端打开过 `IPC` 映射，在这里保留打开结果，便于释放。 |
| `void* recvMemIpc;` | A 进程为 B 的接收块打开的 IPC 映射起点。 | A 的 Connect 导入 B 的块时登记。释放连接时用这个映射首址关闭，不需要重新计算协议区地址。<br>**代入** A 若跨进程打开 B 接收块，这里可保存 `0x60000000`，对应 A 视角映射。 |

**`struct p2pRecvResources`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct p2pRecvResources`（整体）** | B 的 Host 接收 connector 保存的一份管理记录，作用与 A 的发送资源匹配，具体指针类型对应接收块。 | Setup 将它放入 `recv->transportResources`。Connect 用它得到本地 `tail` 和各协议区地址，Free 用它处理映射。 [transport/p2p.cc](../../src/transport/p2p.cc#L75)<br>**代入** B 的接收资源登记两类地址，自己的接收块以及为了读写 A 控制区而打开的映射。 |
| `struct ncclRecvMem* devMem;` | B 进程看到的 B 接收块地址，指向 `ncclRecvMem`。 | B 侧 Connect 取 `&devMem->tail`。Write 模式下，控制区之后接 LL、LL128、Simple，从 `devMem+1` 开始按协议大小分段。<br>**代入** 本例 B 的 `devMem`=`0x20000000`，从这起点取 `tail` 与各协议区。 |
| `void* sendMemIpc;` | B 进程为 A 的发送块打开的 IPC 映射起点。 | B 的 Connect 导入 A 的块后记录，Free 据此关闭这个映射。<br>**代入** B 跨进程打开 A 发送块时保存打开的地址，B 可沿该映射更新 A 的 `head`。 |
| `void* recvMemIpc;` | B 进程为接收块打开的 IPC 映射首址。直接访问时可为空。 | 本地接收块经 IPC 导入时记录它，释放连接时使用。<br>**代入** 若接收块位于需 `IPC` 打开的分配端，本字段留设备映射，释放时可据此关闭。 |

</details>

<a name="p2p-resources-example"></a>

#### 例子 · 两个进程看到的显存地址不同，怎么认出同一片数据

沿用 A rank 0、B rank 1 和 P2P Write。这里换成**同机的两个进程**，假设 B 的接收块在 B 的进程内起于 `0x20000000`，A 打开同一块显存后得到 `0x60000000`。两个地址是用来演算的示意值。

| 哪份记录 | 此时的关键值 | 这个值接下来去哪 |
| --- | --- | --- |
| B 申请后得到 `ncclP2pBuff` | `directPtr=0x20000000`，`devIpc` 装 CUDA 导出的内存句柄 | B 的 `p2pRecvSetup()` 将它嵌入 `p2pConnectInfo.p2pBuff` |
| B 交给 A 的 `p2pConnectInfo` | `rank=1` 指这块资源由 B 负责分配，`read=0` 选择 Write 布局，带上 B 的显存描述 | A 的 `p2pSendConnect()` 得到这条信息，按所有者与进程关系调用 `p2pMap()` |
| B 自己的 `p2pRecvResources` | `devMem=0x20000000`，指本端接收结构。映射 A 发送块时还可登记 `sendMemIpc` | `recv->conn.tail` 取本端地址，`recv->conn.buffs[SIMPLE]` 取 `0x20531000` |
| A 自己的 `p2pSendResources` 和局部 `remDevMem` | `resources->devMem` 一直指 A 自己的发送块。用 B 的 `devIpc` 打开后，`remDevMem=0x60000000`，`recvMemIpc` 记录这个需关闭的映射 | `send->conn.tail` 由 B 块的映射得到，`send->conn.buffs[SIMPLE]` 得 `0x60531000` |

A 的 GPU 写 `0x60631000`，B 的 GPU 读 `0x20631000`。各自减掉本进程看到的 B 分配基址，都是 `0x631000`，即 B 那块分配内偏移 `6,492,160 B`。这样查资源结构时，先看这份记录属于谁，再问地址是本端分配、对端映射，还是用于释放的映射首地址。源码：[P2P 资源声明](../../src/transport/p2p.cc#L21) · [p2pMap 打开哪份分配](../../src/transport/p2p.cc#L430) · [A 填发送连接](../../src/transport/p2p.cc#L733) · [B 填接收连接](../../src/transport/p2p.cc#L813)。

<details>
<summary>源码查阅：显存申请、导入和回填用到的局部变量</summary>

**P2P 申请、映射与回填用到的变量**。两个 Connect 都有 remDevMem，因通信方向不同，声明指向不同的结构。

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| `void** devMem` | 一处可以写回指针的位置。参量值例如 `&resources->devMem`。 | `p2pMap()` 把 CUDA 映射得到的地址写进 `*devMem`，也就是调用者的 `resources->devMem`。这样函数返回后调用者就取得了映射地址。 [源码](../../src/transport/p2p.cc#L430)<br>**代入** 若调用者传 `&resources->devMem`，`p2pMap` 回填的是目标字段中的 `GPU` 地址。 |
| `void** ipcPtr` | 一处用来登记 CUDA IPC 打开结果的位置。 | 跨进程用 IPC 打开时，把映射首址记到 `*ipcPtr`，释放时可以关闭。直接使用同进程地址时这里写空。 [源码](../../src/transport/p2p.cc#L430)<br>**代入** 例如 A 打开 B 的接收显存得到 `0x60000000`，`ipcPtr` 使它同时留在相应的 `IPC` 记录里。 |
| `int useRead` | p2pGetInfo() 给出的读写选择。 | Setup 写入 info->read，再按连接条件修正。 [源码](../../src/transport/p2p.cc#L530)<br>**代入** 本例 `useRead`=0，Simple 数据区归 B 的接收分配。值为 1 时，Simple 改放发送方向的分配。 |
| `int intermediateRank` | p2pGetInfo() 返回实际分配所在的中间 rank。 | 为 -1 时由本端分配。 [源码](../../src/transport/p2p.cc#L530)<br>**代入** 若没有中间分配，返回负值，setup 用本方向的 `rank` 作为实际申请位置。 |
| `struct p2pConnectInfo* info` | Setup 把通用记录 connectInfo 按 P2P 布局解释，然后填 rank、read 和 p2pBuff。 [源码](../../src/transport/p2p.cc#L538) | **代入** B 写 `info->rank`=1、read=0，后续 connect 按这个布局从收到的记录取回。 |
| `int sendSize` | 这次请求 A 侧分配多少字节。 | Write 先用控制头的 4,096 B，按 2 MiB 向上对齐后把 2 MiB 交给 Proxy。Read 才会先加 Simple 的容量。 [源码](../../src/transport/p2p.cc#L552)<br>**代入** A Write 从 4,096 B 发送控制区开始算，向上对齐到 2 `MiB` 后请求 2,097,152 B。 |
| `int recvSize` | 这次请求 B 侧分配多少字节。 | Write 先加控制头与三个协议区，得 9,637,888 B，再向上对齐成 10 MiB 发给 Proxy。 [源码](../../src/transport/p2p.cc#L671)<br>**代入** B Write 从 4,096+524,288+4,915,200+4,194,304 B 算起，向上对齐到 2 `MiB` 后请求 10,485,760 B。 |
| `struct ncclRecvMem* remDevMem` | A 进程所看到的 B 接收块起点。 | `p2pSendConnect()` 解读 B 的描述并映射出它。A 用 `remDevMem->tail` 的地址通知 B，Write 的协议区从 B 这块控制头之后开始。 [源码](../../src/transport/p2p.cc#L744)<br>**代入** A 跨进程看到这个指针是 `0x60000000`。A 加 `0x531000` 得能写的 Simple 区。 |
| `struct ncclSendMem* remDevMem` | B 进程所看到的 A 发送块起点。 | `p2pRecvConnect()` 解读 A 的描述并映射出它。B 通过 `&remDevMem->head` 告诉 A 本片已经读完。 [源码](../../src/transport/p2p.cc#L824)<br>**代入** B 通过这个指针定位 A 的 `head`。读取或更新的是该映射里对应的 8 B 数值。 |
| `char* buff` | 当前正要填的协议区起点，是按字节加偏移的 `char*`。 | 起点是接收头后面。先填 LL，再加 524,288 B。填 LL128 后再加 4,915,200 B，到 Simple 起点。 [源码](../../src/transport/p2p.cc#L757)<br>**代入** A Write 分配好指针后顺次跨过控制区、`LL`、`LL128`，Simple 时 buff 指向 B 块偏移 `0x531000`。 |
| `void* reqBuff` | Proxy 收到的请求参数所在地址。此处那块参数内放的是一个 `int` 型申请字节数。 | P2P Proxy 校验 `reqSize` 后，转成 `int*` 取出 2 MiB 或 10 MiB。随后用这个数字申请另一块显存。 [源码](../../src/transport/p2p.cc#L961)<br>**代入** A 的 Proxy 调用传入申请长度的地址，接收请求的函数按 int 解引用，取得 2,097,152。 |
| `int reqSize` | 请求消息本身占多少字节。本例请求里只有一个 `int`。 | 要求等于 `sizeof(int)`。请求消息占用的字节数和它请求分配的显存容量分别由这个值与 `size` 表示。 [源码](../../src/transport/p2p.cc#L961)<br>**代入** 在 int 为 4 B 的平台，`reqSize`=4 B。size 的值则可为 2,097,152 B，表示完全不同的字节数。 |
| `void* respBuff` | 回填答复所用的缓冲地址。里面将写入 `ncclP2pBuff`。 | Proxy 申请后把显存起点和 IPC 句柄填进去。调用者据此建立当前进程可访问的映射。 [源码](../../src/transport/p2p.cc#L961)<br>**代入** Proxy 可以把保存实际地址与 `IPC` 句柄的结果写到这块答复区。 |
| `int respSize` | 输出区域的长度，用于校验能容纳一条完整的 ncclP2pBuff。 [源码](../../src/transport/p2p.cc#L961) | **代入** Proxy 校验长度等于 `sizeof(ncclP2pBuff)`，才把 `respBuff` 当作该结构写。 |
| `int* done` | Proxy Setup 完成标志的地址，申请和句柄准备完成后执行 *done=1。 [源码](../../src/transport/p2p.cc#L961) | **代入** Proxy 成功填完直接地址和句柄以后把调用者的完成位置改为 1。 |
| `int size` | 从请求中读出的对齐后显存长度。 | 例如 A 的 Send Setup 发来 2,097,152，Proxy 用这个值调 `ncclCudaCalloc()`。 [源码](../../src/transport/p2p.cc#L967)<br>**代入** A 的 Write 请求读出 size=2,097,152，分配 `API` 按该值申请并清零显存。 |
| `struct ncclP2pBuff* p2pBuff` | respBuff 的具体类型，下一行让 allocator 回填 directPtr，随后导出 devIpc。 [源码](../../src/transport/p2p.cc#L973) | **代入** 假设申请结果是 `0x10000000`，分配 `API` 经该结构的 `directPtr` 字段写回它。 |
| `cudaError_t res` | cudaIpcGetMemHandle() 返回的 CUDA 状态，失败时走清理和报错路径。 [源码](../../src/transport/p2p.cc#L980) | **代入** 导出 `CUDA` `IPC` 句柄成功时 res 为 `cudaSuccess`，后续完成答复。 |

</details>

<a name="shm"></a>

## 3. SHM · 两个 GPU 地址映射到同一段主机内存

### 3.1 何时使用共享内存

`shmCanConnect()` 先检查 `NCCL_SHM_DISABLE`，再比较两个 rank 的 `hostHash` 与 `shmDev`。分别判断是否同机、是否指向同一个主机共享内存设备。符合条件时，A 创建发送段，B 创建接收段。源码见 [shmCanConnect](../../src/transport/shm.cc#L131-L147)。

### 3.2 SHM 专用结构体 · 一个文件对应多个访问地址

| 结构体与归属 | 关键成员 | 谁填写、下一步交给谁 |
| --- | --- | --- |
| `shmConnectInfo`，Host 建链描述 | `shmName`、`shmSize` | `shmSendSetup()/shmRecvSetup()` 从两端各自创建的文件中得到，交换给对端，用于重建路径及确定打开长度 |
| `shmSendResources`，A 的发送方向 | `hostMem/devHostMem` 是 A 的发送控制段，`remHostMem/devRemHostMem` 是 B 的接收段 | `shmSendConnect()` 用 A 段的 GPU 地址填 `head`，用 B 段的 GPU 地址填 `tail` 与 `buffs[]` |
| `shmRecvResources`，B 的接收方向 | `hostMem/devHostMem` 是 B 的接收段，`remHostMem/devRemHostMem` 是 A 的发送控制段 | `shmRecvConnect()` 用 B 段的 GPU 地址填 `tail` 与 `buffs[]`，用 A 段的 GPU 地址填 `head` |

以 B 的接收段为例，A 和 B 的 Host 虚拟地址可以不同，两张 GPU 使用的映射地址也可以不同。四个地址最后都指向同一份共享页。结构定义见 [SHM 私有类型](../../src/transport/shm.cc#L14-L86)，逐成员解释见 [3.8](#shm-member-reference)。

### 3.3 谁调用谁 · 创建共享页、打开映射、两端访问同一槽

[![SHM 调用图。Setup 创建两个共享段并取得 GPU 映射，Connect 打开对端文件，GPU 写入和读取 B 的共享槽。](transport-buffer-diagrams/09-shm-call-chain.svg)](transport-buffer-diagrams/09-shm-call-chain.svg)

`ncclShmOpen(..., create=1)` 创建并映射本方向的文件，`create=0` 则打开并映射对端准备的文件。两条分支得到 Host 地址后，都通过 `cudaHostRegister()` 和 `cudaHostGetDevicePointer()` 取得 GPU 可用地址。Connect 打开成功后调用 `ncclShmUnlink()`，已有映射保留到释放。源码见 [共享内存映射和释放](../../src/misc/shmutils.cc#L180-L265)和 [SHM 回调表](../../src/transport/shm.cc#L514-L519)。

<a name="shm-hop-by-hop"></a>

#### 从共享文件到 A、B GPU 的读写地址

| 源码调用 | 这一步传给谁、怎么传 | 回填及下一步 |
| --- | --- | --- |
| `shmSendSetup()/shmRecvSetup()` → `ncclShmOpen(shmPath, shmSize, &hostMem, &devHostMem, 1)` | 传空路径、请求字节数、两个输出地址和创建标志。A 传 `sizeof(ncclSendMem)=4,096`，B 传 `sizeof(ncclRecvMem)+Σ buffSizes[p]=9,637,888` | `ncclShmSetup()` 用 `mkstemp()` 得到名字，`ftruncate()` 设文件长度，`mmap(..., MAP_SHARED, ...)` 返回主机地址，创建时清零。一个方向创建两个文件段。[发送 Setup](../../src/transport/shm.cc#L187-L216) · [接收 Setup](../../src/transport/shm.cc#L259-L297) · [共享映射](../../src/misc/shmutils.cc#L108-L132) |
| `ncclShmOpen()` → `cudaHostRegister(ptr, shmSize, cudaHostRegisterMapped)` → `cudaHostGetDevicePointer()` | 注册的是当前进程 `mmap()` 获得的主机地址以及整段字节数。查询 GPU 指针时把 `devShmPtr` 当输出参数 | `*shmPtr` 保存主机视图，`*devShmPtr` 保存 GPU 视图。创建者把两个地址留在 `hostMem/devHostMem`。[CUDA 映射](../../src/misc/shmutils.cc#L180-L213) |
| Bootstrap → `shmSendConnect()/shmRecvConnect()` → `ncclShmOpen(..., &remHostMem, &devRemHostMem, 0)` | 对端收到 `shmConnectInfo`，用 `shmName` 拼出 `/dev/shm/nccl-…`，按 `shmSize` 打开并重新映射。保存的 `shmName[7]` 含 6 字符后缀和终止符 | A 取得 B 段在 A 进程的视图，B 取得 A 段在 B 进程的视图。Connect 调 `ncclShmUnlink()` 移除名字，文件现有映射保持可用。[发送 Connect](../../src/transport/shm.cc#L333-L376) · [接收 Connect](../../src/transport/shm.cc#L410-L450) |
| Connect → 设备连接表 → `genericOp()` | GPU 连接只需要设备地址。A 把 `devRemHostMem+1` 后的 B 协议区当目的，B 把 `devHostMem+1` 后的同一区域当来源。最后按协议区内槽偏移定位片段 | A 的线程写共享页并更新 B 段 `tail`。B 的线程读同一共享页并更新 A 段 `head`。两个方向的 GPU 看见的地址可以不同，段内偏移相同。[两端地址绑定](../../src/transport/shm.cc#L363-L448) · [等待与发布](../../src/collectives/device/prims_simple.h#L318-L425) |

**申请口径与布局。** A 的共享文件只有发送控制区，B 的共享文件有接收控制区、LL、LL128、Simple。代码传给 `ftruncate()` 和 `cudaHostRegister()` 的都是原始段长，SHM 的 Setup 没有 P2P 的 2 MiB 向上对齐步骤。以 B 文件起点为 0，LL 从 4,096 B 起，LL128 从 528,384 B 起，Simple 从 5,443,584 B 起，到 9,637,888 B 结束。打开对端文件并注册自己的视图会增加映射记录，两端仍共享原来的物理页。一条 A→B 的总文件段长为 **9,641,984 B**。`shmSendFree()/shmRecvFree()` 释放各自的两份视图，先 `cudaHostUnregister()` 再 `munmap()`。源码见 [SHM 段长计算](../../src/transport/shm.cc#L207-L294)和 [映射释放](../../src/misc/shmutils.cc#L258-L265)。

~~~mermaid
flowchart TD
  A["A 的 shmSendSetup 创建发送段，4096 B"] --> AH["A 段的 head 供 B 消费后归还进度"]
  B["B 的 shmRecvSetup 创建接收段，9637888 B"] --> BS["B 段的 Simple 起点偏移 5443584 B"]
  BS --> SLOT["同一个主机物理槽 2，段内偏移 6492160 B"]
  SLOT --> AW["A 的 GPU 地址为 devRemHostMem 加偏移，从用户输入写入"]
  SLOT --> BR["B 的 GPU 地址为 devHostMem 加偏移，取出后写用户输出"]
  BR -->|"读完调用 postPeer"| AH
~~~

### 3.4 Setup 创建两段，Open 返回两种地址

| 函数正在做什么 | 关键语句与本例结果 | 下一步使用 |
| --- | --- | --- |
| S1 · A 的 `shmSendSetup()` | `info->shmSize = resources->shmSize = sizeof(struct ncclSendMem)`，即 4,096 B | A 把 `&resources->hostMem` 和 `&resources->devHostMem` 当输出参数传给 `ncclShmOpen(..., 1)` |
| S2 · B 的 `shmRecvSetup()` | `int shmSize` 从接收控制头起，循环加三个 `recv->comm->buffSizes[p]`，得到 `4,096 + 9,633,792 = 9,637,888 B` | B 用这个长度创建接收段，并把相同长度留在资源与交换描述中 |
| S3 · `ncclShmOpen()` 内部 | `ncclShmSetup()` 用 `mkstemp()` 或 `open()` 创建，`ftruncate()` 扩到申请长度，`mmap(..., MAP_SHARED, ...)` 返回主机地址 | `cudaHostRegister(..., cudaHostRegisterMapped)` 注册这段主机页，再由 `cudaHostGetDevicePointer()` 返回同一段内存的 GPU 视图 |
| S4 · Setup 发描述，Connect 按文件名打开 | `shmConnectInfo.shmName[7]` 保存路径后缀，`shmSize` 保存长度。对端调用 `ncclShmOpen(..., 0)` | A 把 B 段地址回填到 `remHostMem/devRemHostMem`。B 同样打开 A 段。已建立映射后可以删除共享文件名 |

合计两份物理段 `4,096 + 9,637,888 = 9,641,984 B`。程序按大小直接创建文件。注册与映射让 CPU 和 GPU 有各自可用的地址视图。源码：[发送段](../../src/transport/shm.cc#L187) · [接收段](../../src/transport/shm.cc#L259) · [创建与 mmap](../../src/misc/shmutils.cc#L108) · [CUDA 注册和地址回填](../../src/misc/shmutils.cc#L180)。

### 3.5 找到 GPU 的写入地址和读取地址

| S5 · Connect 语句 | 这里取的是哪个指针 | 填好后影响哪个设备动作 |
| --- | --- | --- |
| A 的 `send->conn.buffs[p] = (char*)(resources->devRemHostMem+1) + offset` | 指向 B 接收段的 GPU 地址，先过控制头，再累计各协议区字节数 | A 能把用户数据写到 B 的主机共享槽 |
| B 的 `recv->conn.buffs[p] = (char*)(resources->devHostMem+1) + offset` | B 自己接收段的 GPU 地址，采用相同布局 | B 从同一物理槽读数据 |
| A 用 `&devHostMem->head`，B 用 `&devRemHostMem->head` | 都指向 A 创建的发送控制区 | B 读完后更新进度，A 用于复用槽 |
| A 用 `&devRemHostMem->tail`，B 用 `&devHostMem->tail` | 都指向 B 创建的接收控制区 | A 写完才发布，B 等待这个值 |

S6 仍由通用建链代码复制 `ncclConnector`，GPU 在运行时才沿 `conn.buffs[SIMPLE]` 加槽偏移。源码：[A 打开并赋值](../../src/transport/shm.cc#L333) · [B 打开并赋值](../../src/transport/shm.cc#L410) · [发布 connector](../../src/transport.cc#L512)。

![A 与 B 看见不同的 GPU 地址，落到同一个 B 主机共享段](transport-buffer-diagrams/05-shm-shared-page.svg)

<a name="shm-runtime"></a>

### 3.6 同一份共享页怎样把 1,024 B 从 A 送到 B

~~~mermaid
sequenceDiagram
  participant A as GPU A · 用户输入
  participant H as A 的主机发送段
  participant M as B 的主机接收段
  participant B as GPU B · 用户输出
  A->>H: S7 waitPeer 读取 A 段 head=2，准许写槽 2
  A->>M: S8 从用户输入复制 1,024 B 到 devRemHostMem 对应的槽
  A->>M: S9 写完后 postPeer 发布 B 段 tail=3
  B->>M: S10 通过自己的 devHostMem 视图等到 tail≥3
  B->>M: S11 从同一主机共享页读取 1,024 B
  B->>B: S12 ReduceOrCopyMulti 把这片写入 B 的用户输出
  B->>H: S13 通过 B 的 devRemHostMem 更新 A 段 head=3
~~~

从代码看，S8 是 A 的 Simple `genericOp()` 把 `userBuff + srcIx + offset` 用作源，把 `waitPeer()` 找到的共享槽用作目的。S11–S12 是 B 把这个槽用作源、用户输出用作目的。`ReduceOrCopyMulti()` 执行两次 GPU 访问。CPU 在 Setup 时建映射，数据阶段两张 GPU 经各自的 GPU 地址访问主机页。

### 3.7 代入槽 2 检查两边为什么落到同一个位置

B 段的 Simple 基址在其接收控制区、LL、LL128 之后，段内偏移 `5,443,584 B`。加上槽 2 的 `1,048,576 B` 得 `6,492,160 B`。因此 A 用 `(char*)devRemHostMem + 6,492,160` 写，B 用 `(char*)devHostMem + 6,492,160` 读。两边在各自视图里访问的区间都对应 B 段内 `[6,492,160, 6,493,184)`，这段范围里才有本次的 1,024 B。

对端打开并建立映射后，Connect 会用 `ncclShmUnlink()` 移除名字，当前映射仍可用。释放时用各自的映射地址和段长调用 `ncclShmClose()`。源码：[打开对端段](../../src/transport/shm.cc#L333) · [关闭映射](../../src/misc/shmutils.cc#L258)。

### 3.8 SHM 字段速查与双视图算例

A 与 B 可以同时打开 B 创建的共享段。`shmConnectInfo` 提供名字和大小，实际映射后取得的地址留在各自的资源结构里。A 的 `devRemHostMem` 是 A 的 GPU 看 B 接收段的地址。B 的 `devHostMem` 是 B 的 GPU 看自己的接收段的地址。读两端资源时，从字段名的 `rem` 和 `dev` 就能区分这两层。

<a name="shm-member-reference"></a>
<a name="typed-shm-fields"></a>

<details>
<summary>展开结构体声明和逐项说明</summary>

**`struct shmConnectInfo`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct shmConnectInfo`（整体）** | 告诉对端要打开哪份共享内存，以及要映射多少字节的一份描述。 | A 发自己创建的发送段描述，B 发自己创建的接收段描述。双方的 Connect 读取对端描述再打开同一个文件。 [transport/shm.cc](../../src/transport/shm.cc#L14)<br>**代入** 例如 B 把“打开 nccl-b12345、映射 9,637,888 B”写进建链消息，A 据此找到 B 创建的文件。 |
| `char shmName[7];` | 共享文件名的后缀，比如 `/dev/shm/nccl-XXXXXX` 中的六个字符加字符串结束符。 | 创建共享段后填入。对端将它拼回完整路径，打开同一份共享文件。<br>**代入** b12345 占前六格，最后一格为结束字符，A 把它接在 /dev/shm/nccl- 后面。 |
| `int shmSize;` | 该文件对应的段占多少字节。本例 A 的描述是 4,096，B 是 9,637,888。 | 对端用这项设置映射长度，并把它保存在本地资源的 `remShmSize`。<br>**代入** B 写 9,637,888，A 读出后映射同样长的区间。 |

**`struct shmSendResources`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct shmSendResources`（整体）** | A 发送方向在 Host 保存的共享内存描述。A 要保留自己的发送段，也要打开 B 的接收段。 | 每份段都保留 CPU 视图与 GPU 视图。建链用 GPU 视图填 `conn`，释放时需要 CPU 映射地址和正确的长度。 [transport/shm.cc](../../src/transport/shm.cc#L30)<br>**代入** A 发送时写数据要用 B 的页，接收端释放信用又要用 A 的页，故 A 的发送资源同时登记两份。 |
| `int remShmSize;` | B 接收段的长度，本例 9,637,888 B。 | A 从 B 的 `shmConnectInfo.shmSize` 读出。打开、映射与关闭 B 段使用这项长度。<br>**代入** 从 B 的描述读出 9,637,888，记录到这里供本进程打开和关闭映射。 |
| `struct ncclRecvMem* remHostMem;` | A 进程从 CPU 看到的 B 接收段起点。 | `shmSendConnect()` 打开 B 创建的文件后，`ncclShmOpen()` 回填这个 CPU 地址。<br>**代入** A 从 `CPU` 看到的 B 段可以从 `0x51000000` 开始，用于管理映射。 |
| `struct ncclRecvMem* devRemHostMem;` | A 的 GPU 能用来访问 B 接收段的起点。它仍指向主机共享页。 | 由 `cudaHostGetDevicePointer()` 取得。A 从该接收控制区后算出 B 的协议段地址，把数据写入 B 的槽，再更新 B 的 `tail`。<br>**代入** 在 A 的 `GPU` 地址视图中 B 段从 `0x70000000` 开始，连线时用该地址加 `0x531000` 找 Simple。 |
| `int shmSize;` | A 自己创建的发送段长度，本例 4,096 B。 | Setup 用 `sizeof(ncclSendMem)` 计算并申请。A 关闭该段时仍用这项长度。<br>**代入** A 申请自己的发送段时用 `sizeof(ncclSendMem)`=4,096 B，并保存下来供释放。 |
| `struct ncclSendMem* hostMem;` | A 发送段在 A 本进程的 CPU 地址。 | 创建时通过 `mmap` 取得，随后注册使该内存也能被 GPU 使用。<br>**代入** 创建后回填 A 的 `CPU` 地址，这个地址留给管理共享页的 Host 逻辑。 |
| `struct ncclSendMem* devHostMem;` | A 发送段的 GPU 地址视图。 | A 从这块控制结构得到 `&head` 放进自己的 `conn`，运行时用它读 B 已经归还的进度。<br>**代入** 创建后回填 A 的 `GPU` 地址。发送连接里的 `head` 挂在这个发送段上。 |

**`struct shmRecvResources`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct shmRecvResources`（整体）** | B 接收方向在 Host 保存的共享内存描述。B 自己创建接收段并打开 A 的发送段。 | B 的 GPU 从自己的接收段读数据，然后向 A 的发送控制区写进度。 [transport/shm.cc](../../src/transport/shm.cc#L61)<br>**代入** B 读取数据时用自己的接收页，读完还需要沿 A 的发送页归还可用槽。 |
| `int remShmSize;` | A 发送段的长度，本例 4,096 B。 | B 从 A 的 `shmConnectInfo` 读出，打开与关闭 A 段都使用这个字节数。<br>**代入** B 映射 A 的发送段时从 A 的描述取 4,096 B。 |
| `struct ncclSendMem* remHostMem;` | B 进程从 CPU 看到的 A 发送段起点。 | B 打开 A 的共享文件并映射后保存下来。<br>**代入** B `CPU` 可用这个地址管理和解除 A 的共享映射。 |
| `struct ncclSendMem* devRemHostMem;` | B 的 GPU 可访问 A 发送段的地址。 | B 建链把 `&devRemHostMem->head` 交给设备连接，读完本片用它更新 A 段的消费进度。<br>**代入** B 接线时把 `conn.head` 指向它这一视图下的 A 发送头，B `GPU` 更新的就是 A 看到的进度数字。 |
| `int shmSize;` | B 自己创建的接收段长度，本例 9,637,888 B。 | Setup 将该段控制头与三个协议区的容量加起来，用这项长度创建内存。<br>**代入** B 算出控制头与三个协议区合计 9,637,888 B，创建和清理都用此长度。 |
| `struct ncclRecvMem* hostMem;` | B 接收段的 CPU 起点。 | B 创建、映射并注册该共享段，关闭它时也用这一路地址。<br>**代入** 示例 B 从 `CPU` 看自己的段是 `0x52000000`，创建后把它保存在这里。 |
| `struct ncclRecvMem* devHostMem;` | B 的 GPU 可访问自己接收段的地址。 | B 取 `&devHostMem->tail` 等待新数据，再从控制区后面的协议区读。它与 A 的 `devRemHostMem` 可以是不同的虚拟地址，两边落到相同的主机页。<br>**代入** 示例 B `GPU` 看自己段是 `0x80000000`，Simple 连接指向 `0x80531000`。 |

</details>

<a name="shm-resources-example"></a>

#### 例子 · 追一个 SHM 文件，找出 A、B 各自的四种地址用途

设 B 创建的接收文件名是 `/dev/shm/nccl-b12345`。沿用默认大小，B 的 `shmConnectInfo` 发给 A 的内容是后缀 `b12345` 和长度 `9,637,888`。A 创建的发送段长 4,096 B。两端都用对方发来的名称和长度打开原来的段。

| 读哪一端的资源 | 指向谁创建的段 | 假设的地址或使用方法 |
| --- | --- | --- |
| A 的 `shmSendResources.hostMem/devHostMem` | A 的发送段 | `hostMem` 让 A 的 CPU 看到该段，`devHostMem` 让 A 的 GPU 访问它。A 从 `devHostMem->head` 读 B 已消费的进度 |
| A 的 `shmSendResources.remHostMem/devRemHostMem` | B 的接收段 | 示例中 A 进程看到的 CPU 地址是 `0x51000000`，GPU 地址是 `0x70000000`。发送连接用 GPU 地址找 B 的 `tail` 与槽 |
| B 的 `shmRecvResources.hostMem/devHostMem` | B 的接收段 | 示例中 B 进程看到的 CPU 地址是 `0x52000000`，GPU 地址是 `0x80000000`。接收连接从这里找到 B 自己的 `tail` 与槽 |
| B 的 `shmRecvResources.remHostMem/devRemHostMem` | A 的发送段 | B 导入 A 的控制段。B 的 GPU 通过 `devRemHostMem->head` 发布自己已经读完 |
| 两边的 `shmSize/remShmSize` | 本端长度与对端长度各一份 | A 上是 `4,096 / 9,637,888`，B 上是 `9,637,888 / 4,096`。打开对端与关闭各段时使用对应的长度 |

以 B 接收段为例，`ncclShmOpen()` 的 `void** shmPtr` 写回调用端的 CPU 指针，`void** devShmPtr` 写回 GPU 指针。A 的调用传 `&resources->remHostMem` 与 `&resources->devRemHostMem`，B 创建时传自己的 `&resources->hostMem` 与 `&resources->devHostMem`。槽 2 在 B 文件映射内的同一个偏移 `0x631000`，所以 A GPU 写 `0x70631000`，B GPU 读 `0x80631000`，落到同一份主机共享页。源码：[两个输出参数如何回填](../../src/misc/shmutils.cc#L180) · [A 映射 B 文件并填指针](../../src/transport/shm.cc#L333) · [B 绑定自己与对端的地址](../../src/transport/shm.cc#L410)。

<details>
<summary>源码查阅：ncclShmOpen 和两种地址输出</summary>

**SHM 申请、打开和划分数据区用到的变量**。注意 shmSize 从共享段起点计，offset 从协议数据区起点计。

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| `char shmPath[PATH_MAX]` | 发送 Setup 把路径数组交给 ncclShmOpen() 生成文件名，保存后缀到 info->shmName。 [源码](../../src/transport/shm.cc#L207) | **代入** A 创建时先把 /dev/shm/nccl-`XXXXXX` 模板交给打开函数，成功后从同一数组取已选好的六字符后缀。 |
| `int shmSize` | 接收 Setup 里先取 sizeof(ncclRecvMem)，再加各协议容量；保存到 info 和 resources 并传给申请函数。 [源码](../../src/transport/shm.cc#L285) | **代入** B 的值由 4,096+524,288+4,915,200+4,194,304 得到，传给系统分配函数。 |
| `struct shmConnectInfo* info` | 发送 Connect 读取对端记录。 | 用 shmName 拼路径，用 shmSize 决定打开的映射长度。 [源码](../../src/transport/shm.cc#L339)<br>**代入** A connect 可从 info 读 b12345、9,637,888，再拼出文件路径并映射。 |
| `struct shmSendResources* resources` | Host 发送 connector 先前分配的资源记录，里面已有 A 的共享段地址。 [源码](../../src/transport/shm.cc#L344) | **代入** A connect 指到 setup 保存的 `shmSendResources`，填入新打开的 B 段而保留 A 自己的段。 |
| `int offset` | 发送 Connect 划分 B 接收段的协议区时用的字节偏移。 | 初始 0，放好一个协议后加 buffSizes[p]。 [源码](../../src/transport/shm.cc#L363)<br>**代入** A 先跳过 4,096 B 控制头，依次跨 `LL`、`LL128`，到 Simple 时是 `0x531000`。 |
| `int p` | 按协议顺序索引 conn.buffs[p] 与 comm->buffSizes[p]。 [源码](../../src/transport/shm.cc#L368) | **代入** p=1 指 `LL128`，填协议地址后让偏移跨过 4,915,200 B。 |
| `struct shmRecvResources* resources` | 接收 Connect 取出自己创建 B 段时保存的记录，再补上打开的 A 段地址。 [源码](../../src/transport/shm.cc#L416) | **代入** B connect 指到 setup 保存的 `shmRecvResources`，补入 A 段的地址视图。 |
| `int offset` | 接收 Connect 自己的字节游标，按同样规则逐协议计算，所以 B 与 A 指向同一批共享页位置。 [源码](../../src/transport/shm.cc#L439) | **代入** B 到 Simple 时也算得 `0x531000`。B 加自己的 `GPU` 基址 `0x80000000` 得 `0x80531000`。 |

**为什么 `ncclShmOpen()` 的两个输出参数是 `void**`**。其中一个要写回 CPU 地址，另一个要写回 GPU 地址，调用者给的是这两个指针字段各自的位置。

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| `char* shmPath` | 可读写的路径缓冲地址。 | 创建时可生成路径，打开时读取指定名称。 [源码](../../src/misc/shmutils.cc#L180)<br>**代入** 创建时给可被函数修改的模板字符串。打开 B 的段时给已拼好的 /dev/shm/nccl-b12345。 |
| `const int shmSize` | 要创建或映射的字节长度，本函数按值接收。 [源码](../../src/misc/shmutils.cc#L180) | **代入** B 给自己的段传 9,637,888，mmap 及 `CUDA` 固定页注册使用这段范围。 |
| `void** shmPtr` | CPU 地址写回到哪个指针变量。 | 函数内部执行 `*shmPtr=ptr`，于是调用者的 `resources->hostMem` 或 `remHostMem` 得到了 CPU 地址。 [源码](../../src/misc/shmutils.cc#L180)<br>**代入** 在 B 创建自己的段时可传 `&resources->hostMem`，函数把 `0x52000000` 写回该字段。 |
| `void** devShmPtr` | GPU 地址写回到哪个指针变量。 | 调用者传对应 GPU 地址字段的位置，`cudaHostGetDevicePointer()` 将可用地址写进去。这个地址仍指向原来那份主机页。 [源码](../../src/misc/shmutils.cc#L180)<br>**代入** 对应传 `&resources->devHostMem`，函数把可供 B `GPU` 使用的 `0x80000000` 写回去。 |
| `int create` | 1 走创建和设置长度；0 打开已存在的段再映射。 [源码](../../src/misc/shmutils.cc#L180) | **代入** B 创建自己的段时传 1，A 打开这份文件时传 0。 |
| `int fd` | 打开共享文件时取得的文件描述符，映射完成后由准备函数关闭。 [源码](../../src/misc/shmutils.cc#L185) | **代入** 某进程获得的文件描述符可以是 7，建立映射后关闭这个文件描述符。 |
| `void* ptr` | mmap 得到的主机指针，由 ncclShmSetup() 通过 &ptr 回填，后续要注册这段内存。 [源码](../../src/misc/shmutils.cc#L190) | **代入** 若 B 此次 mmap 得到 `0x52000000`，函数会把这个值留作 `CPU` 视图并向 `CUDA` 注册该区间。 |
| `ncclResult_t res` | 保存 NCCL 操作状态。 | 出错路径用它返回创建、映射或注册阶段的失败结果。 [源码](../../src/misc/shmutils.cc#L195)<br>**代入** 成功时为 `ncclSuccess`，失败时由调用方得到错误状态。 |

</details>

<a name="net"></a>

## 4. NET · A、B 各有一个本地槽，网络后端在中间传输

### 4.1 先看两个开关，再找三类内存

拿 A→B 一条跨机 NET 边来说，A 的 GPU 把用户数据写进 **A 侧待发槽**，B 侧网络后端把数据写进 **B 侧待收槽**，B 的 GPU 再从待收槽读入用户输出。发送代理在 A 侧告诉后端「读哪个地址、读多少」，接收代理在 B 侧告诉后端「写哪个地址、最多写多少」。下面的图和算例以 InfiniBand 后端为主，两侧的槽分别在各自的机器上。

[![NET 缓冲选择与数据路径。shared 决定每连接独占还是取池，useGdr 决定数据区的内存类型。](transport-buffer-diagrams/12-net-buffer-modes.svg)](transport-buffer-diagrams/12-net-buffer-modes.svg)

| 你在看什么 | 源码里对应什么 | 解决的问题 |
| --- | --- | --- |
| **独占还是共享** | `setupReq.shared` → `resources->shared` → `map.shared` | 独占给每条方向连接准备各协议区，槽地址固定。共享从本机 Simple 池借用位置，每片位置由代理发布 |
| **主机内存还是显存** | `setupReq.useGdr` → `resources->useGdr` | GPUDirect RDMA 允许后端访问显存。独占发送有一个例外，LL 仍放主机。发送和接收分别判断，可以一端用主机、一端用显存 |
| **你说的 `host_buf/device_buf`** | 独占看 `map.mems[HOSTMEM/DEVMEM]`。共享池看 `ncclProxySharedP2p.hostBuff/cudaBuff` | 前两个是当前连接的内存块记录，后两个是可复用池的实际基址。共享池再挂入 `map.mems[SHARED_HOSTMEM/SHARED_DEVMEM]` |
| **控制区** | 每个方向的 `sendMem` 与 `recvMem`，以主机块为基础 | 放 `head/tail/sizesFifo/offsFifo`。名字指控制结构类型。A 的发送连接有一对，B 的接收连接也有自己的一对。可选 GDRCopy 会替换发送 `head` 或接收 `tail` 的访问地址 |

后面的阅读顺序是[申请哪几块](#net-buffer-sizing-detail) → [怎么给 GPU 和代理同一个槽地址](#net-map-views) → [代理怎样推进一片](#net-runtime) → [共享池怎样算下标](#net-offset-example)。源码入口见 [NET 的内存块枚举和布局定义](../../src/transport/net.cc#L22-L196)、[发送 Setup](../../src/transport/net.cc#L534-L570)和[接收 Setup](../../src/transport/net.cc#L621-L654)。

### 4.2 NET 专用结构体 · 后端连接、地址布局、操作进度

| 结构体与归属 | 关键成员 | 谁填写、下一步交给谁 |
| --- | --- | --- |
| `setupReq`、`ncclNetHandle_t`，Host 与代理建链 | `netDev`、`useGdr`、`shared`，以及后端监听句柄 | Host 选择网络设备和内存模式，接收代理用监听回调取句柄，交换给发送侧发起 Connect |
| NET 的 `sendResources/recvResources`，代理连接私有资源 | `netSendComm/netRecvComm`、`buffers[]`、`mhandles[]` | Proxy Connect 保留后端连接和协议区注册句柄。Progress 以这组对象提交每片收发 |
| NET 的 `connectMap/connectMapMem`，内存布局 | `mems[]`、`offsets.buffs[]`、`cpuPtr/gpuPtr` | Proxy Connect 填内存块及区内偏移。Proxy 用后端可用地址；Host Connect 从地图解出 GPU 地址并写入 `conn` |
| NET 和 CollNet 共用的 `ncclProxyOp/ncclProxyArgs/ncclProxySubArgs` | `protocol`、`nsteps`、`subs[]`、`requests[]`、`posted/transmitted/done` | Host 保存任务，代理进度线程将任务转成正在推进的收发，按阶段检查槽、网络请求和完成状态 |

NET 的 `sendResources` 与 CollNet 的同名类型各定义在自己的源文件，分清当前看的文件再展开成员。GPU 通过 `ncclConnInfo` 取得数据和控制地址。后端的 `mhandles[]` 留在代理侧。详见 [NET 私有类型](../../src/transport/net.cc#L122-L388)、[NET 字段](#net-member-reference)和[代理进度算例](#proxy-progress-example)。

### 4.3 谁调用谁 · 接收侧监听、双方注册、本地代理推动网络

[![NET 调用图。接收代理监听，双方 Connect 建立后端连接并注册协议区，运行时发送代理投递 isend，接收代理投递 irecv 并通知 GPU。](transport-buffer-diagrams/10-net-call-chain.svg)](transport-buffer-diagrams/10-net-call-chain.svg)

NET 文件的 `sendSetup()/recvSetup()` 和 `sendConnect()/recvConnect()` 属于 Host 方向回调。带 `Proxy` 的对应函数在代理线程执行。启动通信时，Host 保存并发布代理工作，`ncclProxyProgress() → progressOps() → op->progress()` 再分派到具体方向的 Progress。图中的 `ncclNet*` 是所选网络后端的入口，使用 InfiniBand、套接字或外部插件时，下层实现随之改变。源码见 [工作分派](../../src/proxy.cc#L1481-L1496)、[提交后启动代理](../../src/enqueue.cc#L882-L907)和 [NET 回调表](../../src/transport/net.cc#L3522-L3527)。

<a name="net-hop-by-hop"></a>

#### 两个方向的 Setup 和 Connect 为什么传不同参数

| 调用顺序 | 传递内容与载体 | 结果交给谁 |
| --- | --- | --- |
| A 的 `sendSetup()` → `ncclTopoGetNetDev()`、`ncclTopoCheckGdr(..., 1, &useGdr)` → `sendProxySetup()` | 拓扑给出 `netDev` 与 `proxyRank`。控制套接字向该发送代理传 `setupReq{rank, localRank, remoteRank, shared, netDev, useGdr, channelId, connIndex}`，响应长度为 0 | 代理将参数放入 `sendResources`，并查后端 `maxRecvs`。Host 把发送侧 `proxyRank` 写入自己的 `ncclConnect` 首个 `int`。[A Host Setup](../../src/transport/net.cc#L534-L570) · [A 代理 Setup](../../src/transport/net.cc#L1358-L1394) |
| B 的 `recvSetup()` → `ncclTopoCheckGdr(..., 0, &useGdr)` → `recvProxySetup()` → `ncclNetListen()` | B 的 Host 向 B 自己的代理发同型 `setupReq`，并指定接收 `sizeof(ncclNetHandle_t)` | `ncclNetListen(netDev, respBuff, &netListenComm)` 把监听句柄放入回复，Host 直接收进 B 的 `ncclConnect`，`netListenComm` 留在 B 的代理资源中。[B Host Setup](../../src/transport/net.cc#L621-L654) · [B 代理监听](../../src/transport/net.cc#L1438-L1474) |
| Bootstrap → A 的 `sendConnect()` / B 的 `recvConnect()` | A 收 B 的网络监听描述，以 `sizeof(ncclNetHandle_t)` 交给发送代理。B 收 A 的代理 rank，以 `sizeof(int)` 交给接收代理。两端都请求返回 `sizeof(connectMap)` | A 的代理用句柄调用 `ncclNetConnect()`。B 的代理用先前保存的 `netListenComm` 调 `ncclNetAccept()`，并以收到的 `proxyRank` 参与共享后端连接索引。两端复用或建立各自的后端对象。[A Connect 请求](../../src/transport/net.cc#L818-L827) · [B Connect 请求](../../src/transport/net.cc#L930-L938) · [B Accept](../../src/transport/net.cc#L1898-L1954) |
| `sendProxyConnect()/recvProxyConnect()` → 申请与注册 → 返回 `connectMap` | 网络连接尚未就绪时回调可设 `*done=0`，控制服务保留请求，继续执行直到拿到后端对象。随后方向代理计算块内布局，分配并调用 `ncclNetRegMr(comm, address, bytes, type, &mhandle)` | 注册句柄留在 `resources->mhandles[p]`，代理复制的是 `connectMap` 的内容。若发送代理与 A 跨进程，A 的 Host 通过共享文件或 CUDA IPC 取得自己可访问的视图。[发送建链和回复](../../src/transport/net.cc#L1653-L1770) · [接收建链和回复](../../src/transport/net.cc#L1949-L2047) · [A 导入映射](../../src/transport/net.cc#L829-L861) |
| Host Connect → 通用建链 → GPU | 若映射在同进程的另一张 GPU 上，发送 Connect 可先启用 peer access。按 `map.mems[bank].gpuPtr + offset` 解包 `buffs[]`，再分别绑定本端 `head/tail/sizesFifo`。共享模式再绑定 `offsFifo` | GPU 读取设备连接表上的指针。网络代理用自己的 `cpuPtr` 视图和注册句柄提交请求。显存块的 `cpuPtr` 字段可以保存供后端登记的 CUDA 地址，内存类型由布局和注册参数确定。[布局解码](../../src/transport/net.cc#L74-L115) · [A、B 填设备指针](../../src/transport/net.cc#L870-L970) |

<a name="net-buffer-sizing-detail"></a>

### 4.4 中转缓冲区怎么申请 · 先选分支，再算块大小

<a name="net-allocation-call-flow"></a>

#### NET 中转缓冲区申请函数调用图

[![NET 分配函数调用图。Host Setup 设置 shared 和 useGdr，代理 Connect 分成独占布局和共享池，再合并申请控制区并登记协议区。](transport-buffer-diagrams/16-net-allocation-call-flow.svg)](transport-buffer-diagrams/16-net-allocation-call-flow.svg)

沿图读这三个变量。**`shared` 决定走哪条申请分支，`useGdr` 参与决定数据区放主机还是显存，`HOSTMEM/DEVMEM` 等 bank 是布局代码选出的内存块下标。** 独占时 `NCCL_NET_MAP_ADD_POINTER()` 先累计块大小，实际分配在后面。共享时 `sharedBuffersInit()` 当场申请或复用 Simple 池。两个方向最后都会给自己的 `sendMem`、`recvMem` 留主机控制区。逐行源码见[发送分支](../../src/transport/net.cc#L1667-L1769)、[接收分支](../../src/transport/net.cc#L1961-L2047)和[共享池申请](../../src/transport/net.cc#L1102-L1158)。

#### 4.4.1 `shared` 和 `useGdr` 在 Host Setup 分别决定

1. **选分配方式。** `sendSetup()`、`recvSetup()` 都用 `graph ? 0 : (参数已覆盖 ? 参数值 : 1)` 填 `req.shared`，同时设 `conn.shared`。Ring、Tree 等带拓扑图的连接走独占。普通 Send/Recv 的无图建链默认共享，可用 `NCCL_NET_SHARED_BUFFERS=0` 走独占。这里讲的是 NET 传输上的 Send/Recv。 [发送选择](../../src/transport/net.cc#L534-L544) · [接收选择](../../src/transport/net.cc#L621-L631)
2. **选数据区内存类型。** `ncclTopoGetNetDev()` 选网卡和代理，`ncclTopoCheckGdr(..., read, &req.useGdr)` 判断是否让网卡访问显存。发送传 `read=1`，表示网卡读待发显存；接收传 `read=0`，表示网卡写待收显存。检查网卡和 GPU 的 `gdrSupport`，再根据 `NCCL_NET_GDR_READ` 和 `NCCL_NET_GDR_LEVEL` 评估该方向。若走中间 GPU 代发（PXN），距离检查改用中间 GPU 到网卡的路径。 [发送网卡与代理](../../src/transport/net.cc#L551-L560) · [接收网卡与代理](../../src/transport/net.cc#L633-L649) · [GDR 判定](../../src/graph/paths.cc#L1138-L1234)
3. **在代理一侧真正申请。** Host 经 `ncclProxyMsgSetup` 发出 `setupReq`，代理保留为 `sendResources/recvResources` 的字段。常规数据区在 `sendProxyConnect()/recvProxyConnect()` 中布置和注册。两个回调先等 `netSendComm/netRecvComm` 有效，再走独占或取池。申请代码在分配方代理所在的进程，代理服务启动时绑定自己的 `comm->cudaDev`。 [代理保存字段](../../src/transport/net.cc#L1358-L1474) · [发送 Connect 判空](../../src/transport/net.cc#L1653-L1671) · [接收 Connect 判空](../../src/transport/net.cc#L1945-L1965) · [代理绑定 GPU](../../src/proxy.cc#L3091-L3100)

#### 4.4.2 独占模式 · 先记布局，再合并申请主机块和显存块

把 `NCCL_NET_MAP_ADD_POINTER()` 当作三个动作来读。先选所属块，再把当前累计长度记作该区域起点，最后将区域字节数加入该块的 `size`。这个宏在独占路径中先为 LL、LL128、Simple 排位置，再向 **同一端的主机块**追加两个控制结构。完成布局后才调用分配函数。同一端的三个协议区最多分在主机和显存两个实际分配块里。

发送的协议区选址条件是 `p != NCCL_PROTO_LL && useGdr`。接收条件是 `useGdr`。两个方向的控制结构都以 `dev=0` 加入主机块。独占分支会遍历全部协议，即使某次操作只用 Simple，这条连接也已经为 LL 和 LL128 留好了区间。下面按 x86-64 默认配置计算，LL **524,288 B**、LL128 **4,915,200 B**、Simple **4,194,304 B**，每个控制结构 **4,096 B**。

| 方向和条件 | 主机块 `HOSTMEM`，按地址顺序 | 显存块 `DEVMEM`，按地址顺序 | 本端申请量 |
| --- | --- | --- | --- |
| A 发送，`useGdr=0` | LL → LL128 → Simple → `sendMem` → `recvMem` | 0 | **9,641,984 B 主机** |
| A 发送，`useGdr=1` | LL → `sendMem` → `recvMem` | LL128 → Simple | **532,480 B 主机 + 9,109,504 B 显存** |
| B 接收，`useGdr=0` | LL → LL128 → Simple → `sendMem` → `recvMem` | 0 | **9,641,984 B 主机** |
| B 接收，`useGdr=1` | `sendMem` → `recvMem` | LL → LL128 → Simple | **8,192 B 主机 + 9,633,792 B 显存** |

[![独占 NET 的主机与显存块。对比无 GDR、有 GDR 的发送方和接收方，并标出 Simple 区基址偏移。](transport-buffer-diagrams/13-net-dedicated-layout.svg)](transport-buffer-diagrams/13-net-dedicated-layout.svg)

实际分配时，同进程的主机块走 `ncclCudaHostCalloc()`，底层是 `cudaHostAllocMapped`。显存块走 `ncclCudaCalloc()`，底层是 `cudaMalloc()`。跨进程发送代理有两个变化。主机块由 `netCreateShm()` 创建文件，Host 的 `sendConnect()` 再用 `netMapShm()` 映射。独占显存块按 2 MiB 向上对齐并导出 CUDA IPC 句柄，默认发送端 **9,109,504 B → 10,485,760 B**。尾部对齐余量不会增加 LL128 或 Simple 的登记长度。本版本的接收代理与自己的 rank 同进程。上表以单个方向连接计数，额外 GDRCopy 控制分配见[实际申请接口](#transport-allocators)。 [布局宏](../../src/transport/net.cc#L103-L116) · [发送排布与分配](../../src/transport/net.cc#L1673-L1722) · [接收排布与分配](../../src/transport/net.cc#L1961-L2006) · [跨进程导入](../../src/transport/net.cc#L829-L861)

#### 4.4.3 共享模式 · 控制块每连接一份，Simple 池按本地 rank 和方向复用

进入 `sharedBuffersInit()` 后，先从 `comm->proxyState.progressState.localPeers[resources->localRank]` 找本地 rank 的资源，再选其中 `send` 或 `recv` 的 `ncclProxySharedP2p`。这个对象有 `hostBuff`、`cudaBuff`、`size` 和引用计数。

| 源码条件 | 申请或取回什么 | 最终填到当前连接 |
| --- | --- | --- |
| `useGdr=0` 且与代理同进程 | `state->hostBuff==NULL` 时首次用 `ncclCudaHostCalloc()` 建主机池。已存在就用原来的地址 | `mems[SHARED_HOSTMEM]`，只绑定 `buffs[SIMPLE]` |
| `useGdr=1` | `state->cudaBuff==NULL` 时首次用 `ncclCudaCalloc()` 建显存池。已存在就用原地址。跨进程发送时再用池的 IPC 句柄导入 | `mems[SHARED_DEVMEM]`，只绑定 `buffs[SIMPLE]` |
| `useGdr=0` 且发送代理跨进程 | `sharedBuffersInit()` 的 `cuda==0 && sameProcess==0` 分支返回错误 | 跨进程可映射的**控制块**另走 `netCreateShm()`，与共享数据池是两块内存 |
| 共用的控制区申请 | 每条方向连接都有 `sendMem` 和 `recvMem`，仍追加到 `HOSTMEM` | 合计 **8,192 B 每方向连接**。各连接用自己的 `offsFifo[]` 记录分到的池位置 |

池容量由 `p2pnChannels × (NCCL_SHARED_STEPS/NCCL_STEPS) × buffSizes[SIMPLE] / SENDRECV_SLICEFACTOR` 决定。默认代入 `NCCL_SHARED_STEPS=16`、`NCCL_STEPS=8`、`SENDRECV_SLICEFACTOR=4`。一个池位置的间距为 `4,194,304/(8×4)=131,072 B`，一个通道有 16 个池位置，因此 `p2pnChannels=8` 时，**每个本地 rank、每个方向、每种实际分配的内存类型**的池为 **16 MiB**。再次取得同一个池时增加引用计数。两条连接共享池时，仍各有自己那 8,192 B 的控制块。A 的发送池和 B 的接收池是各自独立的池。

**跟踪日志时还要算预分配。** 初始化可发送 `ncclProxyMsgSharedInit`。NET 的 `proxySharedInit()` 固定以 `cuda=1、type=0` 提前建立显存发送池。后续有的连接实际选主机池时，仍可能看到该显存发送池的分配记录。判断本条连接的数据放在哪，追 `map.offsets.buffs[SIMPLE]` 对应的 bank。池复用与 `NCCL_NET_SHARED_COMMS` 控制的后端连接复用是两套判断。 [共享池分配与索引](../../src/transport/net.cc#L1102-L1199) · [释放引用](../../src/transport/net.cc#L1249-L1281) · [预分配调用](../../src/init.cc#L2288-L2310) · [预分配实参](../../src/transport/net.cc#L1301-L1315) · [共享后端连接条件](../../src/transport/net.cc#L1615-L1655)

<a name="net-shared-init-call"></a>

#### 4.4.4 深入 `proxySharedInit()` 和 `sharedBuffersInit()` · 谁先建池、谁后来取池

[![三个调用者怎样进入 sharedBuffersInit。初始化提前准备发送显存池，实际发送和接收连接按各自需要取池。](transport-buffer-diagrams/17-net-shared-init-call-flow.svg)](transport-buffer-diagrams/17-net-shared-init-call-flow.svg)

**预备阶段的入口在 `initTransportsRank()`。** `ncclTopoComputeP2pChannels()` 先得到 `comm->p2pnChannels`。随后 `ncclProxyConnect(comm, TRANSPORT_NET, 1, rank, &proxyConn)` 连接自己的发送代理。启用 PXN 时，代码还用 `ncclTopoGetPxnRanks()` 找到需要的同机转发代理，再挨个发送相同类型的请求。经过的真实调用与字段如下。 [初始化调用点](../../src/init.cc#L2224-L2313)

| 调用层 | 接收什么、再调用谁 |
| --- | --- |
| `ncclProxyConnect()` → 服务端 `proxyConnInit()` | Init 消息携带 `TRANSPORT_NET`、发送方向 `1`、**发起者的本地 rank**。服务端保存为 `connection->localRank`，按传输和方向填 `connection->tcomm`，返回连接标识。即使发给 PXN 代理，池索引仍区分是哪一个调用者的本地 rank。 [客户端请求](../../src/proxy.cc#L2373-L2417) · [服务端连接回填](../../src/proxy.cc#L2728-L2747) |
| `ncclProxyCall(ncclProxyMsgSharedInit)` → `ncclProxyService()` → `proxyConnSharedInit()` | 消息通过本机控制套接字，带连接标识、`reqSize=sizeof(int)`、`respSize=0`，正文只有 `p2pnChannels`。服务根据消息类型进入 `proxyConnSharedInit()`，校验长度并接收 `nChannels`，随后调用 `connection->tcomm->proxySharedInit(connection, comm, nChannels)`。 [消息格式](../../src/proxy.cc#L2468-L2488) · [服务分派](../../src/proxy.cc#L3249-L3255) · [SharedInit 解析](../../src/proxy.cc#L2779-L2809) |
| NET 的 `proxySharedInit()` → `sharedBuffersInit()` | 先查 `comm->localRankToRank[connection->localRank]`，比较发起者和服务侧 `pidHash` 得到 `sameProcess`。然后固定传 `cuda=1`、`type=0`，尾部四个输出参数均为 `NULL`。因此这一步提前建立或取得**发送显存池**，只把结果记在代理侧，控制套接字没有映射布局回复。 [回调实现](../../src/transport/net.cc#L1301-L1315) · [NET 回调表](../../src/transport/net.cc#L3522-L3527) |

进入实际 Connect 后的另外两处调用也汇入 `sharedBuffersInit()`，但传参不同。

| 入口 | `cuda` / `type` / `sameProcess` | 输出交给谁 |
| --- | --- | --- |
| `proxySharedInit()` | `1 / 0 / 按 pidHash 判断` | 四项输出皆空，提前存到代理的发送池状态 |
| `sendProxyConnect()` 的共享分支 | `resources->useGdr / 0 / map->sameProcess` | 输出 `gpuPtr/cpuPtr/size/ipc` 写入所选池的 `mapMem`，随后 `mapMem->size` 进入 `resources->buffSizes[SIMPLE]` |
| `recvProxyConnect()` 的共享分支 | `resources->useGdr / 1 / 1` | 输出 `gpuPtr/cpuPtr/size`，IPC 输出参数为空。该方向已检查接收代理与 rank 同进程 |

**`sharedBuffersInit()` 函数内部也要分开看三类动作。**

1. `cuda==0 && sameProcess==0` 时返回错误。接下来按需调用 `ncclCalloc()` 创建 `localPeers[]` 和 `localPeers[localRank]` 管理对象，选它的 `send` 或 `recv` 状态，增加 `refcount`。第一次才根据通道数、协议容量和位置数算出 `state->size`。
2. `cuda=1` 且 `cudaBuff` 为空时调用 `ncclCudaCalloc()`，内部 `cudaMalloc()`、清零并同步；跨进程的**首次显存分配分支**还调用 `cudaIpcGetMemHandle()`，把句柄放在 `state->ipc`。`cuda=0` 且 `hostBuff` 为空时调用 `ncclCudaHostCalloc()`，内部用 `cudaHostAlloc(..., cudaHostAllocMapped)` 并清零。相应池指针已存在时继续沿用。
3. 输出 `cpuPtr` 取选中的池基址。同进程时按需回填相同的 `gpuPtr`；跨进程时将输出的 `gpuPtr` 留空并按需复制 IPC 句柄，由调用者的 `sendConnect()` 打开。这组返回值最后进入 `connectMap`。共享数据池占用一块，当前方向连接还会单独申请主机控制区。销毁时预备连接（`transportResources==NULL`）与实际共享连接各由 `sendProxyFree()` 归还各自获取的引用，`sharedBuffersDestroy()` 在引用归零时释放池。 [内部选池与输出](../../src/transport/net.cc#L1102-L1158) · [主机及设备分配器](../../src/include/alloc.h#L47-L57)和[显存分配器](../../src/include/alloc.h#L203-L223) · [发送取池](../../src/transport/net.cc#L1683-L1700) · [接收取池](../../src/transport/net.cc#L1961-L1994) · [归还引用](../../src/transport/net.cc#L2099-L2131)和[共享池释放](../../src/transport/net.cc#L1249-L1282)

<a name="net-map-views"></a>

### 4.5 申请之后 · 同一批物理字节怎样交给网卡和 GPU

| 哪一步 | 读写的字段 | 下一步谁用 |
| --- | --- | --- |
| **代理保存分配结果** | `map.mems[bank].cpuPtr/gpuPtr/size` 保存被选中的块。独占区的 `map.offsets.buffs[p]` 编码「块号 + 块内偏移」，共享 Simple 在所属池里的起点偏移为 0 | 读布局时用 `NCCL_NET_MAP_GET_POINTER()` 解出 bank，再取所需视图的基址，加低 29 位的字节偏移 |
| **代理登记给后端** | `resources->buffers[p] = GET_POINTER(map, cpu, buffs[p])`。非空时传它、`resources->buffSizes[p]`、`NCCL_PTR_HOST/CUDA` 给 `ncclNetRegMr()` | 返回的 `mhandles[p]` 留在代理资源。独占登记各协议区长度，共享登记整池长度，后续请求拿槽地址与同一注册句柄 |
| **代理将布局回给 Host** | Proxy Connect 把 `connectMap` 拷进响应。Host 的 `sendConnect()/recvConnect()` 解出 `GET_POINTER(map, gpu, buffs[p])` 写进 `conn.buffs[p]` | 建链代码将 Host connector 发布到 `devPeers`。GPU 原语拿 `buffs[p]` 加固定槽偏移，或读 `offsFifo[]` 加池内字节偏移 |
| **数据代理推进一次收发** | `sendProxyProgress()/recvProxyProgress()` 从自己那份 `resources->map` 再用 `cpu` 视图解出 `localBuff` | 传给后端的是 `localBuff + 本片偏移`。单条请求的字节数由运行时长度字段给出 |

`cpuPtr` 表示代理用于寻址和向后端传参的一侧。块在显存时，本版会把 CUDA 地址写进 `cpuPtr`，再以 `NCCL_PTR_CUDA` 注册。CPU 代理的常规 Simple 路径用这个值计算地址、提交请求。普通 CPU 读写仍只会发生在 CPU 可访问的区域，例如主机控制页或 GDRCopy 映射区。跨进程发送时，代理保留原 CUDA 地址，Host 导入句柄后在自己的 `connectMap` 填回新的 `gpuPtr` 并清掉那份布局里的显存 `cpuPtr`。两份记录可持有数值不同的地址，访问的是同一分配。 [解码宏](../../src/transport/net.cc#L74-L115) · [发送登记与返回](../../src/transport/net.cc#L1744-L1769) · [接收登记与返回](../../src/transport/net.cc#L2031-L2047) · [Host 指针绑定](../../src/transport/net.cc#L829-L970)

**例子 · 分配同样的 1,024 B 数据片，GDR 如何改变实际地址。** 假设独占 Simple，当前使用槽 2，槽距为 `4,194,304/8=524,288 B`，槽内起点相对协议区为 `0x100000`。用表中地址做演算，两个方向的 Host 进程都分别有自己的基址。

| 当前侧 | Simple 区起点 | 交给后端的槽 2 地址 | GPU 做什么 |
| --- | --- | --- | --- |
| A 发送，无 GDR，主机块起点 `0x40000000` | 主机块 + `0x530000 = 0x40530000` | `0x40630000`，A 的主机内存槽 | 从 A 用户显存写这片到主机槽视图 |
| A 发送，有 GDR，显存块起点 `0x60000000` | 显存块 + `0x4B0000 = 0x604B0000` | `0x605B0000`，A 的显存槽 | 从 A 用户显存写这片到待发显存槽 |
| B 接收，无 GDR，主机块起点 `0x50000000` | 主机块 + `0x530000 = 0x50530000` | `0x50630000`，B 的主机内存槽 | 等到可读后从主机槽视图读入 B 用户显存 |
| B 接收，有 GDR，显存块起点 `0x70000000` | 显存块 + `0x530000 = 0x70530000` | `0x70630000`，B 的显存槽 | 等到可读后从待收显存槽读入 B 用户显存 |

A 和 B 各选一行就得到一条边的物理路径。例如 A 开 GDR、B 关 GDR 时，网卡读 A 的 `0x605B0000`，数据写入 B 的 `0x50630000`。开关改变的是后端访问的协议槽。这个版本的常规 NET GPU 原语依然负责用户缓冲与协议槽之间的搬运。 [NET 源地址提交](../../src/transport/net.cc#L2543-L2648) · [NET 目标地址提交](../../src/transport/net.cc#L3121-L3203) · [GPU Simple 搬运](../../src/collectives/device/prims_simple.h#L620-L670)

<a name="net-shm-call-flow"></a>

#### 4.5.1 深入 `netCreateShm()` 和 `netMapShm()` · 跨进程发送的主机块在哪创建、在哪注册

[![跨进程发送时，代理创建 HOSTMEM 共享文件并只取得 CPU 映射。连接发起进程重开同一文件，注册主机页并取得 GPU 地址。](transport-buffer-diagrams/18-net-shm-create-and-map.svg)](transport-buffer-diagrams/18-net-shm-create-and-map.svg)

这里说的是 **NET 发送 rank 和发送代理在同机不同进程**。代理执行 `sendProxyConnect()`，发起进程执行 `sendConnect()`。两者经控制套接字交接 `connectMap`。在接收侧，`recvProxyConnect()` 会检查 `map->sameProcess`，本版本要求接收代理与接收 rank 同进程。 [发送等待与布局](../../src/transport/net.cc#L1656-L1671) · [接收进程限制](../../src/transport/net.cc#L1961-L1965)

| 调用者和时机 | 继续调用什么 | 在谁的地址空间回填 |
| --- | --- | --- |
| **代理进程**，`sendProxyConnect()` 已算出 `mems[HOSTMEM].size` | `!map->sameProcess` → `netCreateShm(&mems[HOSTMEM])`，清空 `shmPath[0]` → `ncclShmOpen(path,size,&cpuPtr,NULL,1)` → `ncclShmSetup()` → `mkstemp()`、`ftruncate()`、`mmap(MAP_SHARED)`，创建分支清零 | `shmPath` 成为临时文件路径，`cpuPtr` 是代理进程的主机映射。因为 `devShmPtr=NULL`，这一侧跳过 CUDA 主机注册和设备指针查询。 [分配分支](../../src/transport/net.cc#L1717-L1722) · [创建封装](../../src/transport/net.cc#L689-L693) · [共享文件创建](../../src/misc/shmutils.cc#L108-L132) |
| **代理进程**，内存已创建、协议区进行登记、随后回复 Host | 用自己的 `cpuPtr` 加协议区偏移求 `resources->buffers[p]`，登记实际非空协议区；最后 `memcpy(respBuff,map,sizeof(connectMap))`。控制套接字返回这份布局 | 返回内容里有 `HOSTMEM.shmPath/size` 与各区域偏移。后端继续使用代理保存的地址和 `mhandles[]`。 [代理登记与回复](../../src/transport/net.cc#L1744-L1769) |
| **发起进程**，`sendConnect()` 收到布局后发现 `sameProcess=0` | `netMapShm(&mems[HOSTMEM])` → `ncclShmOpen(path,size,&cpuPtr,&gpuPtr,0)` → `ncclShmSetup()` → `open()`、`mmap(MAP_SHARED)`。回到 `ncclShmOpen()`，因传了设备输出指针，再调用 `cudaHostRegister(..., cudaHostRegisterMapped)` 与 `cudaHostGetDevicePointer()` | 发起进程的布局副本被填入**本进程**的 `cpuPtr/gpuPtr`。两个进程虚拟地址可不同，指向的是同一文件的页。最后 `netMapShm()` 调 `ncclShmUnlink()` → `unlink()`，清理文件名，两边已有映射可继续访问。 [导入调用点](../../src/transport/net.cc#L818-L861) · [映射封装](../../src/transport/net.cc#L670-L674) · [注册及返回](../../src/misc/shmutils.cc#L180-L213) · [unlink 实现](../../src/misc/shmutils.cc#L231-L234) |
| **发起进程**，Host 到 GPU 的连接发布 | `sendConnect()` 用新的 `HOSTMEM.gpuPtr` 和布局偏移填 `head`、`tail`、`sizesFifo`、`offsFifo`。属于主机块的协议区也按同一方法解析。若布局里有独占或共享显存块，再分别通过 CUDA IPC 导入相应设备指针 | `ncclTransportP2pSetup()` 将 Host `ncclConnector` 复制到对应的 `devPeers` 条目，GPU 从自己的可访问地址出发。 [GPU 指针绑定](../../src/transport/net.cc#L845-L895) · [设备表发布](../../src/transport.cc#L511-L539) |

**用 GDR 的跨进程共享发送也会走这两个函数。** 这一组调用创建和导入的是 `HOSTMEM`，共享 Simple 的有效数据仍在通过 CUDA IPC 打开的 `SHARED_DEVMEM` 池里。退出时，发起方的 `sendFree()` 对本进程主机映射传入非空 GPU 指针，`ncclShmClose()` 先 `cudaHostUnregister()` 再 `munmap()`。代理的 `sendProxyFree()` 先撤销网络登记，再以 `devShmPtr=NULL` 解除自己的文件映射。 [发起方释放](../../src/transport/net.cc#L994-L1006) · [代理释放](../../src/transport/net.cc#L2099-L2131) · [关闭映射](../../src/misc/shmutils.cc#L258-L265)

<a name="net-runtime"></a>

### 4.6 运行时 · Proxy 用哪些字段等数据、提交请求和归还槽

下面固定 **Simple 协议、单子任务、每片推进一步**。算例使用常规主机进度字段。有 GDRCopy 同步时，发送 `conn.head` 或接收 `conn.tail` 可改绑为映射的同步地址。A 的代理和 B 的代理各有一份本地控制结构、协议区和后端句柄。GPU 线程直接访问自己的协议槽视图。Proxy 的工作是在正确的时间用正确的地址投递、查询并更新进度。

[![NET 的两个代理怎样使用中转槽。A 端先给槽、等 GPU、提交发送再回收，B 端先投递、等网络和可见性、通知 GPU，再等消费。](transport-buffer-diagrams/15-net-proxy-slot-lifecycle.svg)](transport-buffer-diagrams/15-net-proxy-slot-lifecycle.svg)

若先想看数据经过的两个物理槽，可以打开[两端均用主机槽的示意图](transport-buffer-diagrams/06-net-two-buffers.svg)。
<a name="net-proxy-work-source"></a>

#### 4.6.1 谁反复调用这两个 Progress 函数

上面的两列是**每个网络方向的推进逻辑**。把它们接回 NCCL 代码时，先区分控制服务和数据进度两个线程。Host 把 Setup、Connect、SharedInit 消息送给 `ncclProxyService()`。真正通信时，Host 把描述本次操作的 `ncclProxyOp` 写入共享任务池，由 `ncclProxyProgress()` 线程按连接的回调处理。

| 链路 | 这一步实际传递的对象 |
| --- | --- |
| `proxyConnInit()` → `proxyProgressInit()` → `ncclProxyProgressCreate()` | NET 回调表存在 `proxyProgress`。代理创建 `ncclProxyOpsPool` 的主机共享映射，并启动数据进度线程。客户端 `ncclProxyConnect()` 收共享文件名后缀，用 `ncclShmOpen(..., devShmPtr=NULL, create=0)` 映射任务池。这份文件存的是任务描述；跨进程发送连接自己的 `HOSTMEM` 用[另一条建立链](#net-shm-call-flow)。 [服务创建任务池及线程](../../src/proxy.cc#L2538-L2608) · [初始化的回调条件](../../src/proxy.cc#L2735-L2744) · [客户端映射任务池](../../src/proxy.cc#L2398-L2415) |
| `ncclEnqueueP2pKernel()` → `ncclProxySaveP2p()` → `SaveProxy()` → `ncclLocalOpAppend()` | 普通 Send/Recv 用 `send[1]/recv[1]`。保存 `nsteps/nbytes/channelId/protocol` 等，附上目标代理连接标识并写入共享任务池。消息字节数和每片长度先在调度中形成，`ncclProxySaveP2p()` 按 `DIVUP(nbytes,chunkSize)` 算步数。集合操作的对应路径经 `ncclProxySaveColl()` 选边。 [P2P 入队](../../src/enqueue.cc#L2789-L2842) · [按方向保存任务](../../src/proxy.cc#L1326-L1344) · [写共享任务池](../../src/proxy.cc#L884-L938) · [集合操作选边](../../src/proxy.cc#L1109-L1145) |
| `ncclLaunchProxy()` → `ncclProxyStart()` → `ncclProxyPost()` | 发布本次待推进的任务链。进度线程空闲时通过 `ncclProxyGetPostedOps()` 取得它，`ProxyAppend()` 按 `proxyAppendPtr` 组织本地活动任务。满足共享和同一 `opCount` 等合并条件时可以追加到同一个仍处于 Ready 状态的 `args->subs[]`。 [发布入口](../../src/enqueue.cc#L879-L907) · [任务发布](../../src/proxy.cc#L1954-L1980) · [取出任务](../../src/proxy.cc#L1609-L1707) · [合并及追加](../../src/proxy.cc#L705-L755) |
| `ncclProxyOpToArgs()` → `progressOps()` → `op->progress(comm, op)` | 转换时每个 `sub` 保留自己的 `connection/channelId/nsteps/nbytes`。整组 `args` 保留 `protocol/sliceSteps/chunkSteps` 和方向回调，初始为 `ncclProxyOpReady`。数据进度线程遍历活动链，回调变成 `ncclProxyOpNone` 后移出；若本轮有请求待推进但没有进展，线程仍可在后续轮次检查。 [任务字段转换](../../src/proxy.cc#L611-L658) · [调用与出队](../../src/proxy.cc#L1481-L1508) · [进度线程循环](../../src/proxy.cc#L1840-L1912) |

下面的两张详细图用四类下标读代码。**`sub->base` 是连接的起始绝对步，`posted/transmitted/received/done` 是本操作内的相对进度，`buffSlot` 是连接的 8 项控制数组下标，网络请求数组还有自己的索引。** 两端网络请求的匹配由后端和 tag 处理，A 的本地步号与 B 的本地步号各自维护。 [发送步号初始化](../../src/transport/net.cc#L2411-L2438) · [接收步号初始化](../../src/transport/net.cc#L2976-L3063)

#### 4.6.2 A 的 `sendProxyProgress()` · GPU 把槽写好，代理把它交给后端

| 阶段 | 代码读写什么 | 谁接手 |
| --- | --- | --- |
| **准备本片** | 从 `args->subs[s]` 取得当前子任务。初始 `base=ROUNDUP(resources->step, args->chunkSteps)`，`posted/transmitted/done=0`。在 `posted<nsteps` 且 `posted<done+maxDepth` 时取 `buffSlot=(base+posted)%8` | 独占模式只推进 `posted`，槽地址固定，控制区初始的 `head=0` 提供第一轮额度。共享模式先用 `sharedBuffersGet()` 算偏移并写 `recvMem->offsFifo[buffSlot]`，再同步，推进 `posted` 并发布 `head=base+posted-8` |
| **GPU 写本地槽** | GPU 用 `conn.head` 判断额度。独占用 `conn.buffs[SIMPLE]+slot*槽距`，共享用 `conn.buffs[SIMPLE]+offsFifo[slot]`（此处均按字节表达）。`waitPeer()` 写发送长度 `sizesFifo[slot]`，原语实际复制并同步后发布 `tail` | A 的发送代理同时等有长度 `sizesFifo[slot]!=-1` 与 `tail>base+transmitted`。长度先出现时还要等数据写完 |
| **提交请求** | 用 `buffSlot=(base+transmitted)%8`，从 `map` 解出 `localBuff`。独占取 `localBuff + buffSlot*stepSize`，共享重读本连接的 `offsFifo[buffSlot]`。调用 `ncclNetIsend(netSendComm, buff, sizesFifo[buffSlot], rank, mhandles[p], &requests[buffSlot])` | `requests[buffSlot]` 非空才表示请求已接纳。代理把 `sizesFifo[buffSlot]` 复位为 `-1` 并推进 `transmitted`。调用返回且请求为空时该阶段等待后续再试 |
| **确认 A 槽可重用** | 按 `(base+done)%8` 找请求，`ncclNetTest()` 完成后推进 `done`。独占同步更新 A 本地 `head=base+done` | 共享模式用新的 `done` 打开后续投递窗口，等下一片写好 `offsFifo` 后才再次发布 `head`。即使 `sizesFifo` 早已清空，槽释放仍受发送请求完成控制 |

分配时写到 `sendMem->head` 的初值是共享 `-8`、独占 `0`。启用 GDRCopy 同步时，设备连接的 `head` 可取映射地址，运行期写进度时代理也会改用 `gdcSync`。回查初值时先辨认 `head` 指向哪里。 [控制区初始化](../../src/transport/net.cc#L1723-L1754) · [设备 head 绑定](../../src/transport/net.cc#L870-L887) · [代理 head 写入](../../src/transport/net.cc#L2513-L2524)

显存和主机槽都走这一套 Simple 发送流程，区别是传入 `ncclNetIsend()` 的地址类别和对应登记句柄。若追 LL，发送代理还查主机槽里每条协议行的两个 flag，允许 LL 就绪分支先于 `tail` 检查通过。LL128 的主机路径检查行 flag，有 GDR 的分支不做这段 CPU 扫描。 [发送准备与额度](../../src/transport/net.cc#L2411-L2535) · [地址和就绪分支](../../src/transport/net.cc#L2543-L2640) · [提交与释放](../../src/transport/net.cc#L2642-L2707) · [GPU 发布顺序](../../src/collectives/device/prims_simple.h#L318-L387)及[搬运与进度发布](../../src/collectives/device/prims_simple.h#L620-L670)

<a name="net-send-progress-branches"></a>

##### 一次回调从哪里进入，哪些条件让代码继续或返回

[![发送代理按顺序检查 GPU 槽发布、发送就绪和请求完成，并按独占或共享方式归还额度。](transport-buffer-diagrams/19-net-send-proxy-progress.svg)](transport-buffer-diagrams/19-net-send-proxy-progress.svg)

一次进入 `sendProxyProgress()` 会遍历 `args->subs[]`。以其中一项为例，顺着下面三个判断读。同一项成功发布槽或成功取得发送请求后，代码执行 `continue` 转向下一个子任务，下一轮才能继续推进这项。条件未满足时，可以落到后面的判断，顺便检查该项更早提交的请求。

1. **能不能发下一张写入许可？** 条件是 `posted<nsteps && posted<done+maxDepth`，其中 `maxDepth=min(8,16/nsubs)`。共享时，`sharedBuffersGet(comm, channelId, (posted%maxDepth)*nsubs+s, &offset)` 算池位置。代码写 `offsFifo[(base+posted)%8]`，执行内存同步，再增加 `posted` 并更新 `head=base+posted-8`。独占槽已经定址，这里只增加 `posted`。GPU 的 `waitPeer()` 走 Simple 发送等待时比较 `head+8` 和 `step+StepPerSlice`。 [发布槽和额度](../../src/transport/net.cc#L2450-L2535) · [GPU 判断额度](../../src/collectives/device/prims_simple.h#L318-L387)
2. **已经发布的槽能不能提交网络？** 条件先看 `transmitted<posted && transmitted<done+8`。用 `(base+transmitted)%8` 取本片的 `sizesFifo` 和数据地址。Simple 要求长度有值且 `tail>base+transmitted`。LL 可由协议行 flag 判定就绪，LL128 在无 GDR 时还扫描主机槽的行标记。随后调用 `ncclNetIsend()`。如果后端暂时返回空请求，长度和 `transmitted` 仍保留，以便重试；有句柄才清 `sizesFifo[slot]`、同步并推进 `transmitted`。 [网络投递前置条件](../../src/transport/net.cc#L2542-L2640) · [空请求与成功路径](../../src/transport/net.cc#L2640-L2659)
3. **已提交的槽能不能归还？** 条件是 `done<transmitted`。代理查询 `requests[(base+done)%8]`。`ncclNetTest()` 完成才推进 `done`。独占立即更新 `head=base+done`；共享用增长后的 `done` 允许未来发布另一片，再经上面的第 1 步给新的 `offsFifo` 和额度。这就是为什么 **清长度项、拿到请求句柄、槽可复用** 是先后三个时间点。子任务全部完成时保存 `resources->step=base+nsteps`，整组 `args->done==args->nsubs` 后置为 `ncclProxyOpNone`。 [发送完成、回收与续步](../../src/transport/net.cc#L2666-L2711)

#### 4.6.3 B 的 `recvProxyProgress()` · 先提供目标，再决定 GPU 何时能读

| 阶段 | 代码读写什么 | 谁接手 |
| --- | --- | --- |
| **给后端一个可写位置** | 在 `posted<nsteps` 且 `posted<done+maxDepth` 时，从 B 的 `map` 解 `localBuff`。独占用 `(base+posted)%8 * stepSize`，共享算池偏移，存入接收连接的 `offsFifo[buffSlot]`，同一个偏移生成 `ptrs[]` | 传给 `ncclNetIrecv()` 的是 `netRecvComm`、目标指针数组、长度上限数组、对端 rank 用作的 `tags[]`、登记句柄数组和请求输出。收到有效请求后 `posted` 前进。请求数组用组首的相对步 `posted%8` 取项，控制槽仍用 `(base+posted)%8` |
| **等网络完成** | `ncclNetTest()` 返回完成后取结果 `sizes[]`，推进 `received`。这个 `sizes[]` 是后端回填的接收结果，不是发送 GPU 的 `sizesFifo[]` | B 接收端的 Simple 走 GDR 且有效接收字节数大于 0 时，进入接收可见性处理。无 GDR 时走共同的通知路径 |
| **处理可见性，再发 B 的 `tail`** | 若 `gdcFlush` 有效，在支持的 x86-64 分支执行一次映射读。否则调用 `ncclNetIflush()`，需要时保留请求并再用 `ncclNetTest()` 等完成。推进 `transmitted` 后写 `tail=base+transmitted`，启用 GDRCopy 同步时写 `gdcSync` 并执行相应栅栏 | B 的 GPU 等 `tail` 到达要求，使用自己的 `conn.buffs[]` 与原来的槽偏移读数据 |
| **等 B GPU 消费** | GPU 把这片写入用户输出后，`postPeer()` 更新 B 本地 `head`。接收代理检查 `head>base+done` 且 `transmitted>done`，推进 `done` | 以后才允许把这个槽或池位置再交给网络。A 侧发送完成和 B 侧 GPU 消费结束，各用自己的进度 |

源码在生成 `irecv` 时把 `min(stepSize*sliceSteps, sub->nbytes)` 作为长度上限，已接收长度由后端返回。要追 flush 的源码指针，还需留意这里重新算 `buffSlot=(sub->base+sub->posted)%8`，独占和共享分别按固定槽或 `offsFifo[buffSlot]` 形成这次 flush 的实参。接收请求和 flush 请求则以组的相对 `step%8` 索引保存。把这几类下标分别记下，能直接在源码中找到它们的用途。 [投递接收](../../src/transport/net.cc#L3121-L3203) · [完成与 flush 实参](../../src/transport/net.cc#L3231-L3372) · [发布 tail](../../src/transport/net.cc#L3386-L3439) · [等 GPU 消费](../../src/transport/net.cc#L3468-L3502)

<a name="net-recv-progress-branches"></a>

##### 接收代理为何需要四阶段，以及每阶段用哪个下标

[![接收代理按全体接收组分阶段推进：建组、投递、等网络、等刷新并通知 GPU、等 GPU 消费。](transport-buffer-diagrams/20-net-recv-proxy-progress.svg)](transport-buffer-diagrams/20-net-recv-proxy-progress.svg)

**初次回调先分组。** `recvProxyProgress()` 在 `ncclProxyOpReady` 时按相同 `netRecvComm` 将子任务移到连续位置，组大小不超过后端的 `maxRecvs`。每个子任务保存自己的 `base` 与四个计数，组首 `subGroup` 用于保存聚合请求。下面每行是一趟遍历接收组的阶段。第一、第二、第三阶段各结束时，若本趟有任意进展（`args->idle==0`），回调先返回给 `progressOps()`，下一轮从投递检查开始。前面没有进展时才继续往后尝试，因此一轮接收推进可以处理多个组。 [Ready 时分组](../../src/transport/net.cc#L2976-L3063) · [阶段间返回](../../src/transport/net.cc#L3214) · [接收测试后](../../src/transport/net.cc#L3379) · [通知 GPU 后](../../src/transport/net.cc#L3446)

| 阶段 | 检查与调用 | 更新与索引 |
| --- | --- | --- |
| ① 提交接收 | 遍历组内各项，只收集仍有步骤的项。若其中一个在途窗口已满（`posted>=done+maxDepth`），将 `subCount=0` 并退出该组的本轮收集；整组本轮不调用 `irecv`。有可投递项时，把地址、大小、tag 和登记句柄数组传给 `ncclNetIrecv()` | 数据或控制槽是该项的 `(sub->base+sub->posted)%8`；聚合请求存在组首的 `requests[subGroup->posted%8]`。收到非空请求才给该组增加 `posted`。 [投递门槛及数组](../../src/transport/net.cc#L3075-L3203) |
| ② 等网络完成，按需提交可见性处理 | 对 `posted>received` 的组取 `requests[received%8]`，`ncclNetTest()` 返回非完成就保留状态。完成时取后端回填的 `sizes[]`。当总长度大于 0、协议为 Simple 且相关接收启用 GDR，按条件执行 GDRCopy 映射读或 `ncclNetIflush()` | 推进 `received`，先清接收请求句柄，再在同一相对步的请求项按需存 flush 请求。区分两处代码，flush 这行重算地址时用的是 `(sub->base+sub->posted)%8`，保存请求用 `step%8`，此处的 `step` 来自检查开始时保存的组首 `received`。 [网络完成和清句柄](../../src/transport/net.cc#L3220-L3301) · [flush 参数与输出](../../src/transport/net.cc#L3308-L3373) |
| ③ 可读后通知 GPU | 对 `received>transmitted` 的组，看 `requests[transmitted%8]`。存在 flush 请求则再调用 `ncclNetTest()`。没有请求则本阶段默认完成 | 推进 `transmitted`。对仍在其 `nsteps` 范围里的项，执行内存同步并写本端 `tail=base+transmitted`。这里的 `transmitted` 是**通知到 GPU 的接收进度**。 [测试及发布](../../src/transport/net.cc#L3386-L3444) |
| ④ 等 GPU 消费后才回收 | 对 `transmitted>done` 的项，读 B 本地 `sendMem->head`。只有 `head>base+done` 且 `transmitted>done` 时才能增加 `done`。后一个条件限制确认进度不能越过代理已经通知的范围 | A 侧的发送请求完成释放 A 的槽，这里的 `done` 打开 B 下一次 `irecv` 的窗口。该项做完保存 `resources->step=base+nsteps`、增加整组完成计数，全部完成后转成 `ncclProxyOpNone`。 [消费判断与退出](../../src/transport/net.cc#L3468-L3514) |

<a name="net-backend-hop"></a>

#### 再向下追：IB 网卡怎样收到地址，套接字路径怎样推进

`ncclNetIsend()/ncclNetIrecv()/ncclNetTest()` 用 `ncclNet` 函数表分派。初始化按所选环境和网络后端可用性选择插件、内置 InfiniBand 或内置套接字。下表给出两种内置实现的边界，外部插件内部由其函数表实现决定。[后端选择](../../src/net.cc#L526-L570) · [函数表包装](../../src/include/net.h#L98-L236)

| 后端与阶段 | 入参继续交给谁 | 谁最终修改缓冲区或推进进度 |
| --- | --- | --- |
| InfiniBand · 登记数据范围 | `ncclNetRegMr()` → `ncclIbRegMr()`，按系统页对齐地址并算页数。按网卡设备的缓存以页起点和页数查找，命中增加引用，未命中调用 `wrap_ibv_reg_mr()` 或 `wrap_ibv_reg_mr_iova2()` | 返回 `ibv_mr*` 作为传输层的 `mhandle`。注册覆盖范围和每次投递的字节数可分别追踪。[IB 注册与缓存](../../src/transport/net_ib.cc#L2616-L2703) |
| InfiniBand · B 发布目的地址 | `ncclNetIrecv()` → `ncclIbIrecv()` → `wrap_ibv_post_recv()`、`ncclIbPostFifo()`。后者写入 `addr/rkey/nreqs/size/tag/idx` 并通过 RDMA Write 发布到 A 的发送记录槽 | A 的网卡和发送代理之后能用这份记录找到 B 的目标。初始发布传的是收端缓冲区描述。[发布目标地址](../../src/transport/net_ib.cc#L3317-L3395) · [接收投递](../../src/transport/net_ib.cc#L3470-L3534) |
| InfiniBand · A 投递数据 | `ncclNetIsend()` → `ncclIbIsend()`。匹配已发布的接收记录，把 A 的源指针、长度和 `lkey` 与远端 `addr/rkey` 配对。配齐同组请求后，`ncclIbMultiSend()` 组织 RDMA Write 工作请求并调用 `wrap_ibv_post_send()` | 网卡将 A 槽的有效字节写到 B 槽。队列对数参与后端如何切分这笔投递，协议缓冲区仍在 Proxy Connect 时申请和登记。[匹配发送请求](../../src/transport/net_ib.cc#L3134-L3244) · [组装与提交 RDMA Write](../../src/transport/net_ib.cc#L2887-L3035) |
| InfiniBand · B 通知 GPU | `ncclIbTest()` 轮询完成队列。NET 的接收代理按本次请求和内存模式判断是否需要显存可见性处理，再写 B 的 `tail` | B 的 GPU 等 `conn.tail` 达标后才读槽，完成后写 B 的 `head`。A 自己的 `tail` 只代表本机发送数据就绪。[IB 完成检查](../../src/transport/net_ib.cc#L3729) · [NET 接收完成与设备通知](../../src/transport/net.cc#L3259-L3439) |
| 套接字 · 主机缓冲收发 | `ncclSocketRegMr()` 校验 `NCCL_PTR_HOST`。`ncclSocketIsend()/ncclSocketIrecv()` 用 `ncclSocketGetRequest()` 保存主机地址和长度，`ncclSocketTest()` 推进长度交换与实际收发。有辅助线程时可以把一笔拆成多个套接字任务 | 套接字路径由 CPU 按请求中的主机地址搬数据，GPU 仍通过本地映射槽与 Proxy 交接。[套接字注册和请求入队](../../src/transport/net_socket.cc#L1710-L1790) · [套接字完成与进度](../../src/transport/net_socket.cc#L1568-L1688) |

~~~mermaid
sequenceDiagram
  participant A as A 的代理
  participant IA as A 的 InfiniBand 后端
  participant IB as B 的 InfiniBand 后端
  participant B as B 的代理与 GPU
  B->>IB: ncclNetIrecv 传 B 槽地址、长度上限、tag 与句柄
  IB-->>IA: ncclIbPostFifo 发布 B 槽 addr、rkey 与匹配信息
  Note over A,IA: A 的 GPU 写 A 槽，发布 sizesFifo 与 tail
  A->>IA: ncclNetIsend 传 A 槽地址、有效字节数、tag 与句柄
  IA->>IB: 网卡依据发送请求把有效数据写进 B 的槽
  B->>IB: ncclNetTest 轮询请求
  IB-->>B: 后端报告请求完成
  Note over B: 代理按需完成可见性处理后写 tail
  Note over B: B 的 GPU 读槽写输出，再更新 head
~~~

<a name="net-proxy-reuse-walkthrough"></a>

#### 4.6.4 手算第 9 片 · 同一个控制槽怎样再次用上

沿用共享 Simple，取 `nsubs=1`、`channelId=3`、`base=2`、`sliceSteps=1`。这里选一项有 9 步的工作来观察环绕，表中是 A 和 B 各自可能到达的状态。两端的 `posted/done` 独立推进，只有本端的窗口允许时才能发布下一片。 [共享池索引](../../src/transport/net.cc#L1184-L1199) · [发侧窗口](../../src/transport/net.cc#L2450-L2525) · [收侧窗口](../../src/transport/net.cc#L3075-L3169)

| 台阶 | A 侧发送 | B 侧接收 |
| --- | --- | --- |
| **第 1 片，相对步 0** | `posted=0`，控制槽 `(2+0)%8=2`。共享池通道内位置 `0%8=0`，所以 `offsFifo[2]=6 MiB`。增加 `posted` 到 1 后发布 `head=2+1-8=-5`（字段按无符号位宽保存），GPU 等待条件中的 `head+8` 对应 3。A GPU 读偏移写槽，长度和 `tail` 就绪后，`isend` 的请求保存到 `requests[2]` | 也从 `base+posted` 得控制槽 2，先写自己的 `offsFifo[2]` 并据此构造 `ptrs[]`。该组的 `irecv` 请求保存在组首的 `requests[0]`，因为请求索引是相对步 `posted%8` |
| **已有 8 步在窗口，仍未回收第 1 片** | `posted=8`、`done=0`，严格条件 `posted<done+8` 不成立。此时不能改写 `offsFifo[2]` 来发布第 9 片，不过仍可检查已提交请求 | 即使第 1 片网络已完成，只要 B GPU 还没更新 `head` 让 `done` 变为 1，窗口仍满。不能再次把控制槽 2 对应的池位置提交给网卡 |
| **各自释放后发第 9 片，相对步 8** | 查询第 1 片 `requests[2]` 完成，得到 `done=1`，所以 `8<1+8` 成立。新片控制槽 `(2+8)%8=2`，池位置 `8%8=0`。发布完 `posted=9`，更新 `head=2+9-8=3`，GPU 可开始绝对步 10 | 第 1 片通知 GPU 时 `tail=3`，GPU 消费完成后 `head=3>2+0`，B 的 `done` 才进到 1。随后再次使用控制槽 2 和旧的池位置，聚合请求项也回到 `requests[0]`，这时才可让网卡写入第 9 片 |

这里的关键因果是 **A 依赖后端确认发送完成，B 依赖 GPU 确认已消费**。此前的 [6 MiB 地址算例](#net-offset-example) 只演算首次找位置。把 `posted` 继续推进八步，再结合两侧的 `done`，就能看出复用为何安全。 [A 发送测试与回收](../../src/transport/net.cc#L2666-L2707) · [B 消费与回收](../../src/transport/net.cc#L3468-L3510)

<a name="net-offset-example"></a>

### 4.7 共享模式算例 · `offsFifo[2]` 里为什么可以是 6 MiB

**先分清三个下标。** 每个方向连接的 `offsFifo[]` 有 8 个控制槽。共享池里每个通道有 16 个数据位置。网络后端另有自己的请求句柄数组。运行时分别跟踪这些对象，连接的第 2 项控制槽可以指到池中完全不同的物理位置。

| 要算的量 | 源码公式 | 本例 |
| --- | --- | --- |
| 连接控制槽 | `buffSlot=(base+posted)%NCCL_STEPS` | `base=2`，第一个待投递片 `posted=0`，所以 **控制槽 2** |
| 在途限制 | `maxDepth=min(NCCL_STEPS,NCCL_SHARED_STEPS/nsubs)` | `nsubs=1`，所以 `maxDepth=8` |
| 通道内的数据位置 | 发送侧 `slot=(posted%maxDepth)*nsubs+s`。接收侧用 `s+i` 代替 `s`，分别是接收组起点和组内编号 | 通道 3、唯一子任务、`s=0`、`i=0`，所以 **通道内位置 0** |
| 池内全局数据位置 | `globalSlot=channelId*16+slot` | `3*16+0=48` |
| 池内偏移 | `offset=globalSlot*(Simple/(8*4))` | `48*131,072=6,291,456 B (=0x600000)`。代理写 `offsFifo[2]=6,291,456` |

[![共享 NET 的控制槽和池位置。offsFifo 的第 2 项保存字节偏移，定位通道 3 的第 0 个数据位置，也就是池内位置 48。](transport-buffer-diagrams/14-net-shared-slot-address.svg)](transport-buffer-diagrams/14-net-shared-slot-address.svg)

这个算例假定两端刚好使用相同的通道与子任务下标。**A 写自己的发送池，B 的网卡写 B 自己的接收池。** 发送侧先填 `offsFifo[2]` 再发布额度。A 的 GPU 将本次 1,024 B 写到它看到的 `poolBaseGPU+0x600000`，发送代理随后把 `poolBaseProxy+0x600000` 和 `size=1,024` 交给后端。接收侧先填自己连接的 `offsFifo[2]`，直接用 `poolBaseProxy+0x600000` 作为 `irecv` 目标。等 B 端 `tail=3`，B 的 GPU 才从自己看到的 `poolBaseGPU+0x600000` 读数据。若内存类型为主机，两套地址指向共享主机池；若为显存，两套地址指向共享显存池。

**按这个例子区分四个大小。** `comm->buffSizes[SIMPLE]=4 MiB` 是配置容量。若 `p2pnChannels=8`，`resources->buffSizes[SIMPLE]=16 MiB` 是当前连接取得的**整池登记长度**。共享寻址函数用的是 **128 KiB** 的位置间距。当前发送只从 `sizesFifo[2]` 取 **1,024 B**。在接收代理里，通用代码的 `stepSize=resources->buffSizes[p]/8` 在此例算得 **2 MiB**，参与 `sizes[]` 上限计算；假设 `sub->nbytes=1,024`，最终传给 `irecv` 的上限仍是 1,024 B。共享地址使用 `offsFifo`，不拿这个 2 MiB 去乘控制槽号。 [共享登记长度](../../src/transport/net.cc#L1683-L1700) · [池位置的计算](../../src/transport/net.cc#L1184-L1198) · [发侧写与读偏移](../../src/transport/net.cc#L2494-L2571) · [接收偏移与上限](../../src/transport/net.cc#L3133-L3191)

**退出连接。** Host 的 `sendFree()/recvFree()` 清理自己的布局和导入映射。代理侧按协议调用 `ncclNetDeregMr()`，独占模式释放本方向的块，使用池的方向调用 `sharedBuffersDestroy()` 归还引用。若还有连接引用该池，后续仍可继续使用。 [Host 释放](../../src/transport/net.cc#L994-L1050) · [共享池引用](../../src/transport/net.cc#L1249-L1281) · [代理释放](../../src/transport/net.cc#L2099-L2243)

### 4.8 NET 字段速查与代理步号算例

`setupReq` 先把网卡、是否共享、是否使用显存发给负责该端的 Proxy。Proxy 资源保留网络连接、注册句柄、各协议区地址以及已分配的内存布局。`connectMap` 中每个内存块的 `cpuPtr/gpuPtr` 是地址视图，`offsets` 告诉代码从块内的哪个字节开始取某个区域。设备连接只取 GPU 视图所需的地址。

| 同一份本地缓冲怎么被找到 | 指针从哪里来 | 用于什么 |
| --- | --- | --- |
| Proxy 的地址 | `connectMapMem.cpuPtr` 加协议偏移 | 向后端登记一个范围，并给请求的本片选源地址或目标地址 |
| GPU 的地址 | `connectMapMem.gpuPtr` 加同一协议偏移，填入 `conn.buffs[p]` | GPU 计算本片槽地址。网络接收完成后，B 从这个本地缓冲读 |
| 已登记范围的句柄 | 后端注册填入 `resources->mhandles[p]` | 后端在处理本片的请求时可查到该地址所属的登记范围 |

<a name="net-member-reference"></a>
<a name="typed-net-fields"></a>

<details>
<summary>展开结构体声明和逐项说明</summary>

**`struct setupReq`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct setupReq`（整体）** | Host 告诉 NET 的 CPU Proxy，这条连接是谁到谁、在哪个通道、要选哪种内存。 | 发送与接收的 Host Setup 各自填一份，交给本端的 Proxy Setup。真正发数据前，Proxy Connect 还要根据它建连、分配和注册。 [transport/net.cc](../../src/transport/net.cc#L449)<br>**代入** B 的 Host 准备 A→B 的 `NET` 接收时把这份值交给 `CPU` Proxy，Proxy 再去选择后端、监听和分配。 |
| `int rank;` | 拥有本端 connector 的 rank。A 发送的例子是 0，B 接收时是 1。 | Proxy 保存这个值。A 的 `ncclNetIsend()` 用发送方 rank 作 tag，供 B 匹配。<br>**代入** 在 B 接收端填 1，表示这份资源记录属于 B。 |
| `int localRank;` | 这个本端 rank 在本机内的下标。 | Proxy 用它找 `localPeers[localRank]` 里的共享池等本机资源。<br>**代入** 若 B 是它所在主机的第一个本地 `rank`，`localRank`=0，即使全局 `rank` 是 1。 |
| `int remoteRank;` | 对端的通信组编号。B 的接收连接在例子里填 0，表示数据从 A 来。 | B 给 `irecv` 填对应 tag，用来匹配 A 提交的发送。<br>**代入** B 填 0 表示它从 A 接收，后端接收匹配会用这个标记。 |
| `int shared;` | 选独占区还是共享池的整数开关。 | 有 `graph` 的普通集合建链选独占。无 `graph` 时结合环境参数选择。Proxy 按它决定要不要另找共享池。<br>**代入** 专用接收例填 0，每连接放自己的协议区。共享例置 1，Simple 区可来自共用池。 |
| `int netDev;` | 给这条连接选中的后端网卡编号。 | Host Setup 通过拓扑选它。Proxy 用该设备编号监听或连接。<br>**代入** 若拓扑选中后端设备 0，Proxy 用该设备编号建立连接。 |
| `int useGdr;` | 本方向的数据区是否可放在显存供网卡访问。 | Host 结合 GPU 与网卡的路径判断。Proxy 据此放置协议区，并以 `NCCL_PTR_HOST` 或 `NCCL_PTR_CUDA` 类型注册。<br>**代入** 无 `GDR` 例填 0，B 的数据区放主机内存。满足相应条件时可为 1。 |
| `int channelId;` | 这条连接属于哪个 channel。 | Host 传给 Proxy。取共享池槽时用它确定本通道可用的区间。<br>**代入** 本例关联通道 0。共享池例若填 3，Proxy 会计算通道 3 的池段。 |
| `int connIndex;` | 在这个 peer 的 send 或 recv 数组中选哪一项。 | 例如 `recv[0]` 和 `recv[1]` 是两条连接。两条连接各有自己的传输进度。<br>**代入** 本例取 0，也就是 B 的 `peers[0].recv[0]` 那条边。 |

**`struct connectMapMem`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct connectMapMem`（整体）** | 一项描述一整块内存。比如无 GDR 的独占接收例子只有一个 9,641,984 B 的主机块，三个协议区和两个控制头都在里面。 | Proxy 先填地址和长度，Host Connect 用其中 GPU 视图给连接填指针。 [transport/net.cc](../../src/transport/net.cc#L122)<br>**代入** 本例 `mems[HOSTMEM]` 描述 B 的 `0x50000000` 开始的一整块 9,641,984 B 分配。 |
| `char* gpuPtr;` | GPU 能访问的这块内存的起点。 | 要找 Simple，把它加上记录中的协议区偏移。所得地址填给 `conn.buffs[SIMPLE]`。<br>**代入** 同进程无 `GDR` 分支赋 `gpuPtr`=`cpuPtr`=`0x50000000`，Host 给 B `GPU` 接地址时用它。 |
| `char* cpuPtr;` | Host/Proxy 一侧拿到的起点。设备内存情况下，这个字段也可携带用于注册的显存地址。 | 同样加上协议偏移，得到传给 `ncclNetRegMr()` 或网络请求的基址。收到 CUDA 地址时，CPU 把它交给后端，由后端按设备内存处理。<br>**代入** 后端注册 Simple 用这里的 `0x50000000` 加 `0x530000` 得到地址。 |
| `int size;` | 整项分配的字节数。 | 例如无 GDR 的独占 B 端主机块是 9,641,984 B。它包含多个区，这个值可以大于 Simple 自身的注册长度 4,194,304 B。<br>**代入** 总长度为 9,641,984 B。一个网包的长度可只有 1,024 B，属于不同的量。 |
| `char shmPath[PATH_MAX];` | 跨进程时，共享主机内存的文件路径。 | 另一进程按路径打开并映射，从而取得自己的 CPU、GPU 地址。<br>**代入** 走跨进程共享主机块时，发送复用方从这格获取路径，再映射到本进程。 |
| `cudaIpcMemHandle_t ipc;` | 跨进程时共享显存的 CUDA IPC 句柄。与 `shmPath` 位于同一 union。 | 对端需要打开显存时，用它取得本进程的设备地址。<br>**代入** 跨进程共享显存时，按 `IPC` 分支读 union 的这格，`CUDA` 以该句柄打开已分配的设备池。 |

**`struct connectMap`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct connectMap`（整体）** | NET Proxy 布置本端缓冲后返回的内存布局。它分开记录“哪块内存已经申请好”和“协议区、控制头从那块的哪个字节开始”。 | 例如 B 的 Host 接到它后，应把 GPU 地址填给本机的 `conn`。接收 Proxy 自己从该布局取网络要写入的地址。 [transport/net.cc](../../src/transport/net.cc#L156)<br>**代入** B 要连 Simple 时，先用它的区域编码选 `HOSTMEM`，再给该块基址加 `0x530000`。 |
| `int sameProcess;` | Host connector 与服务这条连接的 Proxy 是否在一个进程。 | 不在同一进程时，要使用共享文件或 IPC 句柄恢复当前进程可用的地址。<br>**代入** 独占接收例为 1，`GPU` 与后端视图可沿同一进程的分配取得。 |
| `int shared;` | 该连接使用的共享模式。 | Host 由此判断设备是否需要接上 `offsFifo`，使每一片可从共享池不同位置取。<br>**代入** 若为 1，Simple 的编码可指共享内存项，而且每片还需用 `offsFifo` 找位置。 |
| `int cudaDev;` | 申请资源的 Proxy 所用 CUDA 设备号。 | Host 用它判断当前设备与分配设备的关系，涉及不同 GPU 时可据此处理设备访问。<br>**代入** 例如 Proxy 在它能见的 `CUDA` 设备 0 上分配，Host 打开或使用分配时可检查这个号码。 |
| `struct connectMapMem mems[NCCL_NET_MAP_MEMS];` | 各个内存块的记录数组。每一项里有整块字节数、CPU/Proxy 地址视图与 GPU 地址视图。 | 例如 `mems[0]` 是独占主机块，先由区域编码找到这一项，再取 `cpuPtr` 或 `gpuPtr`。<br>**代入** 用 `HOSTMEM` 下标找到整块 `0x50000000`，若选显存共享池，走另一索引。数组下标索引的是内存类别。 |
| `uint32_t sendMem;`（`offsets` 内） | 发送控制头的位置编码，含内存块编号与块内字节偏移。 | Proxy 和 Host 分别按需要的地址视图加同一个偏移，得到各自的 `sendMem` 指针。<br>**代入** 独占接收例低 29 位是 `0x930000`。以这项选出的块起点加这个偏移，得到 `0x50930000`。 |
| `uint32_t recvMem;`（`offsets` 内） | 接收控制头的位置编码，含内存块编号与块内字节偏移。 | 解码得到 `recvMem` 后，还可以取其中 `tail`、`sizesFifo` 和 `offsFifo` 的地址。<br>**代入** 独占接收例低 29 位是 `0x931000`，组合块地址得到 `0x50931000`。 |
| `uint32_t buffs[NCCL_NUM_PROTOCOLS];`（`offsets` 内） | 按协议存放区域位置编码。每项同时记录协议区所在内存块及其起始偏移。 | 例如无 GDR 独占接收，解出 Simple 从主机块偏移 5,439,488 B 开始。先加这段距离得到协议基址，再加槽内偏移得到本片地址。<br>**代入** `buffs[2]` 的位置编码含有效位，字节偏移部分 =`0x530000`，`GPU` 用对应内存项还原指针。 |
| `struct { … } offsets;` | 打包位置的一组成员。bit 31 表示共享，bit 30 表示设备内存，bit 29 表示有效，低 29 位是块内字节偏移。 | 这些位置固定于建链。运行时共享池中一片数据选择了哪个位置，则由 `offsFifo[slot]` 决定。<br>**代入** 例如 `HOSTMEM` 的 Simple 项为 `0x20530000`。有效位使这项能解码，掩码留下 `0x530000`。 |

</details>

<a name="net-resources-example"></a>

#### 例子 · B 的独占接收块怎么同时交给后端和 GPU

仍跟 A→B、槽 2、Simple、1,024 B。给定这是**独占、无 GDR、同进程 Proxy**的 NET 连接，假定 B 的主机分配基址为 `0x50000000`。B 的硬件及插件确切句柄由运行返回，在例子里用 `H_B` 表示已经登记的 Simple 范围。

| 代码里的对象 | 本例具体填什么 | 下一阶段如何读 |
| --- | --- | --- |
| B 填的 `struct setupReq` | `rank=1`、`remoteRank=0`、`channelId=0`、`connIndex=0`、`shared=0`、`useGdr=0`。`netDev` 来自拓扑选择 | Proxy 据此选择 B 的网络设备并建立接收端。发送来的 rank 0 用于接收匹配 |
| B 的 `connectMapMem`，位于 `connectMap.mems[HOSTMEM]` | `size=9,641,984`，`cpuPtr=0x50000000`。此分支直接赋 `gpuPtr=cpuPtr` | 代码用 `cpuPtr` 解后端可用地址，用 `gpuPtr` 解 GPU 可用地址，二者在本例数值相同 |
| B 的 `connectMap.offsets` | Simple 从 LL、LL128 之后开始，块内偏移 `0x530000`。`sendMem` 偏移 `0x930000`，`recvMem` 偏移 `0x931000` | `NCCL_NET_MAP_GET_POINTER()` 解出 Simple 起点 `0x50530000`。两个控制头的地址分别为 `0x50930000` 和 `0x50931000` |
| B 的 `struct recvResources` | `netRecvComm` 保存后端连接，`buffers[SIMPLE]=0x50530000`，`buffSizes[SIMPLE]=4194304`，`mhandles[SIMPLE]=H_B` | Proxy 投递接收时填 `ptrs[0]=0x50630000`，同时传 `H_B`。句柄登记整段，本次只用其中这一片 |
| A 的 `struct sendResources` | A 也有自己的 `netSendComm`、本地 `buffers[SIMPLE]` 和注册句柄。A GPU 在本机写 `sizesFifo[2]=1024` 和写完进度 | `sendProxyProgress()` 从 A 端槽地址开始提交 1,024 B。B 的目标地址由 B 的接收请求给出 |
| B 的 `recv->conn` | `buffs[SIMPLE]` 指 B 端 `0x50530000`，`head/tail` 指两处本地控制位置 | 等到 B Proxy 发布 `tail=3` 后，GPU 加槽 2 的 `0x100000`，也得到 `0x50630000`，从这里读出本片 |

共享情形再看 `ncclProxySharedP2p`。例如同一 rank、方向、内存类型下多个连接复用一块 Simple 池，若 `p2pnChannels=8`，首次申请 16 MiB。主机池地址记在 `hostBuff`，显存池地址记在 `cudaBuff`，连接取得或归还池时有引用计数。设通道 3 的池内位置为 2、只有一个子任务，则 Proxy 把 `(3×16+2)×131,072 = 6,553,600` 写入 `offsFifo[2]`。此后 GPU 从共享池基址加这个字节偏移找槽。源码：[独占接收布局与注册](../../src/transport/net.cc#L1967) · [发送方向保存资源](../../src/transport/net.cc#L1673) · [Host 用 map 绑定 recv.conn](../../src/transport/net.cc#L946) · [共享池状态声明](../../src/include/proxy.h#L388) · [共享池与位置计算](../../src/transport/net.cc#L1102)。

<a name="proxy-progress-example"></a>

#### 例子 · Proxy 任务从 0 开始，连接却已经来到第 2 步

假定 B 的普通 NET 接收连接此前已用过两步，下一个工作只收一片，`resources->step=2`，`chunkSteps=1`、`sliceSteps=1`。这时 `ncclProxyProgressState.active` 指向当前可推进任务的链表，当前任务的 `progress` 指向 `recvProxyProgress()`。`ncclProxyArgs.subs[0]` 是这项任务里唯一的 `ncclProxySubArgs`。它从 `connection->transportResources` 找到 B 的 `recvResources`，把累积进度放进 `base=2`。接下来四个阶段从各自的 0 向 1 推进。

| 等待结束的事件 | 子任务的值 | 对应的地址或信号 |
| --- | --- | --- |
| `ncclNetIrecv()` 成功接纳本片请求 | `posted: 0→1` | 按绝对步号 `(base+0)%8=2` 选 B 的协议槽。按相对步号 `0%8` 将后端请求保存在 `requests[0]` |
| `ncclNetTest()` 报告接收完成 | `received: 0→1` | 数据到 B 的槽。如果是 GDR 且路径要求可见性处理，要等处理完成再通知 GPU |
| 接收 Proxy 发布本片 | `transmitted: 0→1` | `*recvTail = base + transmitted = 3`，B 的 GPU 现在可以读 |
| 接收 Proxy 看到 GPU 已读完 | `done: 0→1` | B 的 GPU 写回 `head=3`。Proxy 用 `head > base+done` 检查能否归还这一片 |

内层 `sub->done` 是这条连接在这次任务里完成了几步。外层 `args->done` 统计有多少子任务完成，因此本例完成时二者恰好都为 1。本项完成时 `resources->step` 更新为 `base+nsteps=3`，下一次工作从累计的连接进度继续。源码：[Proxy 工作字段](../../src/include/proxy.h#L139) · [准备工作起点](../../src/transport/net.cc#L3049) · [槽号与请求数组](../../src/transport/net.cc#L3143) · [就绪和消费进度](../../src/transport/net.cc#L3437)。

<details>
<summary>深入查阅：每个方向保存的连接、内存和注册句柄</summary>

**`struct sendResources`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct sendResources`（整体）** | A 的发送 Proxy 持有的资源。它有自己的网络发送连接、本机缓冲和注册句柄。 | A 的 GPU 先写入本机缓冲，再把字节数和进度交给它。发送 Proxy 用这些字段向后端提交发送请求。 [transport/net.cc](../../src/transport/net.cc#L203)<br>**代入** A 发送 Proxy 跟踪自己一端的网络连接和来源地址。A `GPU` 填好本机槽后，Proxy 用这些资源提交。 |
| `struct connectMap map;` | 本端已分配内存的布局，内含各个内存块的起点和区域位置。 | Proxy 填写并用它求后端地址。Host Connect 用它求 GPU 视图的地址。<br>**代入** 它从 map 计算注册时的 `CPU` 视图，Host 再从同一布局取 `GPU` 视图绑定设备连接。 |
| `void* netSendComm;` | 后端返回的发送连接句柄。 | `ncclNetConnect()` 建连后保存它，之后登记发送缓冲和提交 `ncclNetIsend()` 都使用这条连接。<br>**代入** 当后端建链返回发送对象时保存在这里，后续调用 isend 时直接传入。 |
| `struct ncclSendMem* sendMem;` | 本端控制结构中包含 `head` 的那块内存地址。 | 发端 Proxy 与发端 GPU 用本机的这一份交接可写额度。接收端则由 GPU 更新本机的一份，通知接收 Proxy 槽已用完。<br>**代入** 无 `GDRCopy` 同步分支可用 `&sendMem->head` 把发送完毕的进度发布给 A `GPU`。 |
| `struct ncclRecvMem* recvMem;` | 本端控制结构中包含 `tail`、长度和偏移的内存地址。 | A 的 GPU 可以在 A 的一份写发送进度与长度。B 的 Proxy 在 B 的一份写已到达的进度，B 的 GPU 等待的是 B 的这一项。<br>**代入** `GPU` 与 Proxy 共享这里的 `sizesFifo[2]`，当其为 1,024 时可提交相应片。 |
| `int rank;` | 从 setupReq.rank 复制的本端 rank。 | 作为发送 tag，也用于判断客户端与 Proxy 是否同进程。<br>**代入** A 的发送资源存 `rank`=0，对应拥有这一设备发送条目的 A。 |
| `int localRank;` | 从 setupReq.localRank 复制的机内编号。 | 选共享池状态及本 channel 的 Proxy 队列。<br>**代入** 例如本机 A 的次序是 0，资源就可以用该下标取所属共享池。 |
| `int remoteRank;` | 保留 setupReq.remoteRank 中的对端编号；接收方向将它填在 irecv 的 tags 数组中。 | **代入** A 发送给 B 时这一方向记 `remoteRank`=1。B 的接收资源独立登记 `remoteRank`=0。 |
| `int netDev;` | 实际连接选用的网卡逻辑设备索引，建立连接和后端属性查询使用。 | **代入** 若选后端设备 0，建立发送连接时用该编号。 |
| `int useGdr;` | 从 setupReq 取得的 GPUDirect 开关，决定数据区使用显存还是主机映射内存。 | **代入** 无 `GDR` 例为 0，普通数据可读本机主机映射区。 |
| `int maxRecvs;` | 后端设备允许一次接收请求容纳的目标数上限。 | 接收 Proxy 选择能否合并多个接收地址时用它，单片示例只有一个接收目标。<br>**代入** 后端例如报告上限 4，说明它一次接收可描述至多四个目标。实际接收见 `recvResources`。 |
| `uint64_t* gdcSync;` | 可选的本机进度数值的 CPU 映射地址。 | Proxy 可以从这里给 GPU 发布进度。发送方向用于 `head`，接收方向用于 `tail`。<br>**代入** 如启用对应加速，`CPU` 可写该同步地址让 `GPU` 观察发送进度。 |
| `void* gdrDesc;` | 创建 GDRCopy 映射得到的描述句柄。 | 释放相应同步资源时用它定位映射。<br>**代入** 创建 `GDRCopy` 映射时产生的描述留在这里，释放时交还对应接口。 |
| `int shared;` | 是否使用共用数据区。 | 从 Setup 请求复制，决定建立独占 buffer 或取得共享池。<br>**代入** A 独占发送例取 0，第 2 槽为协议区起点加固定的 1,048,576 B。 |
| `int channelId;` | 建立连接时的通道编号，索引本方向 Proxy 任务队列和共享池位置。 | **代入** 在通道 3 的共享例中，这一值会参与池内槽地址的计算。 |
| `int connIndex;` | 连接方向数组下标。 | NET 用它区分同一 peer 的不同连接，并决定是否适用复用路径。<br>**代入** `connIndex`=0 时，指这条边在 send[] 中的第一项。 |
| `char* buffers[NCCL_NUM_PROTOCOLS];` | 各协议区可用于后端注册和传输的起始地址。 | 后端请求实际传的是“协议基址加该槽的偏移”。例如独占 Simple 的槽 2，再加 1,048,576 B。<br>**代入** A 发送的 Simple 源基址放在 `buffers[2]`，isend 的第 2 槽源地址再加步距。 |
| `int buffSizes[NCCL_NUM_PROTOCOLS];` | 各协议区登记时覆盖的总字节数。 | 独占 Simple 默认覆盖 4 MiB。一次请求的 1,024 B 则来自本次发送长度，两者各有不同用途。<br>**代入** A 独占分支 Simple 登记 4,194,304 B，512 `KiB` 只是一格的容量。 |
| `void* mhandles[NCCL_NUM_PROTOCOLS];` | 各协议的内存注册句柄。它代表后端已登记过的某段范围。 | `ncclNetRegMr()` 回填。提交一片时同时传该片的地址、长度、覆盖它的句柄。<br>**代入** 将 A 的 Simple 注册句柄记为 `H_A`，提交 A 的 Simple 数据片时从 `mhandles[2]` 取出它。 |
| `uint64_t step;` | 本方向 Proxy 已累计的绝对进度。 | 下一个任务用这一数字配合 `chunkSteps` 算自己的起步位置。GPU 有另外一份连接步号，双方经本机 `head/tail` 通知彼此。<br>**代入** 若上一任务已完成前两步，下一项从累计 step=2 初始化，并在完成后推进到 3。 |
| `uint64_t llLastCleaning;` | 结构体里保留的 LL 清理字段，本版这里的 NET 发送和接收推进代码未取它跟踪 Simple 槽。 | **代入** 零初始化时此格为 0，发送 Simple 例的就绪性由进度与长度数组判断。 |

**`struct recvResources`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct recvResources`（整体）** | B 的接收 Proxy 持有的资源。它管理 B 的本机槽，先让网络往该槽写，再通知 B 的 GPU 读取。 | Host 侧的接收连接通过 `map` 加入本机 GPU 地址，但异步网络请求和句柄由这份 Proxy 资源管理。 [transport/net.cc](../../src/transport/net.cc#L291)<br>**代入** B 的 Proxy 从这里取目标缓冲、已注册的范围和网络连接，给后端投递写入请求。 |
| `struct connectMap map;` | 本端已分配内存的布局，内含各个内存块的起点和区域位置。 | Proxy 填写并用它求后端地址。Host Connect 用它求 GPU 视图的地址。<br>**代入** 独占 B 的 map 将 Simple 和两个控制头都指向同一项 `HOSTMEM` 中的不同位置。 |
| `void* netListenComm;` | 后端建链时的监听对象。 | `ncclNetListen()` 产生它，并生成给发送方的连接信息。之后用它接受发送方建立的连接。<br>**代入** B 用这个监听对象等待 A 接上，随后将正式接收对象保存在另一字段。 |
| `void* netRecvComm;` | 接受连接后返回的接收连接句柄。 | 登记接收缓冲、投递 `ncclNetIrecv()` 以及必要的 `ncclNetIflush()` 使用这个句柄。<br>**代入** 收到后端给出的接收对象之后，B 多次 irecv 调用可使用同一个连接对象。 |
| `struct ncclSendMem* sendMem;` | 本端控制结构中包含 `head` 的那块内存地址。 | 发端 Proxy 与发端 GPU 用本机的这一份交接可写额度。接收端则由 GPU 更新本机的一份，通知接收 Proxy 槽已用完。<br>**代入** B 本例指向 `0x50930000`，`GPU` 消费后把这里的 `head` 推到 3。 |
| `struct ncclRecvMem* recvMem;` | 本端控制结构中包含 `tail`、长度和偏移的内存地址。 | A 的 GPU 可以在 A 的一份写发送进度与长度。B 的 Proxy 在 B 的一份写已到达的进度，B 的 GPU 等待的是 B 的这一项。<br>**代入** B 指到 `0x50931000`，Proxy 向 `tail` 发布 3，`GPU` 才开始读取本次槽。 |
| `int rank;` | 从 setupReq.rank 复制的本端 rank。 | 作为发送 tag，也用于判断客户端与 Proxy 是否同进程。<br>**代入** 本例 B 的 `rank`=1。 |
| `int localRank;` | 从 setupReq.localRank 复制的机内编号。 | 选共享池状态及本 channel 的 Proxy 队列。<br>**代入** 若 B 是它这台主机的第一项，`localRank`=0，取本机接收池时用该下标。 |
| `int remoteRank;` | 保留 setupReq.remoteRank 中的对端编号；接收方向将它填在 irecv 的 tags 数组中。 | **代入** 本例 `remoteRank`=0，所以 `tags[0]` 可取 0 来匹配从 A 来的数据。 |
| `int proxyRank;` | 接收方向 Connect 请求携带的 Proxy rank，Proxy 从 reqBuff 读取后存入。 | 它与 remoteRank 的对端发送 tag 含义不同。<br>**代入** 如果 connect 请求送来 0，Proxy 这里记录对侧用于协作的 Proxy `rank` 0。 |
| `int netDev;` | 实际连接选用的网卡逻辑设备索引，建立连接和后端属性查询使用。 | **代入** 例如后端网卡索引为 0，监听和查询后端能力时使用这一索引。 |
| `int useGdr;` | 从 setupReq 取得的 GPUDirect 开关，决定数据区使用显存还是主机映射内存。 | **代入** 为 0 时结果到主机映射块，B `GPU` 可按 `GPU` 视图读取对应槽。 |
| `int maxRecvs;` | 后端设备允许一次接收请求容纳的目标数上限。 | 接收 Proxy 选择能否合并多个接收地址时用它，单片示例只有一个接收目标。<br>**代入** 若同一后端接收对象允许 4 个目标，接收推进最多在一批里合四项。 |
| `uint64_t* gdcSync;` | 可选的本机进度数值的 CPU 映射地址。 | Proxy 可以从这里给 GPU 发布进度。发送方向用于 `head`，接收方向用于 `tail`。<br>**代入** 有对应 `GDRCopy` 同步地址时，Proxy 可通过它发布本机接收进度。 |
| `uint64_t* gdcFlush;` | 可选的可见性处理读地址。 | 网络向显存写完后，接收 Proxy 可按 GDRCopy 路径处理，让接收 GPU 再去读。<br>**代入** 有匹配的 `GDR` 分支时，`CPU` 对该地址执行对应读操作后才让 `GPU` 读取结果。 |
| `void* gdrDesc;` | 创建 GDRCopy 映射得到的描述句柄。 | 释放相应同步资源时用它定位映射。<br>**代入** 接收端可用这个句柄撤销它自己的 `GDRCopy` 映射。 |
| `int shared;` | 是否使用共用数据区。 | 从 Setup 请求复制，决定建立独占 buffer 或取得共享池。<br>**代入** 独占接收例为 0，B 用协议区基址加固定槽步距。 |
| `int channelId;` | 建立连接时的通道编号，索引本方向 Proxy 任务队列和共享池位置。 | **代入** 本例 `channelId`=0。通道号也用于共享池下标的计算。 |
| `int connIndex;` | 连接方向数组下标。 | NET 用它区分同一 peer 的不同连接，并决定是否适用复用路径。<br>**代入** 本例 `connIndex`=0，选 B 的 `recv[0]`。 |
| `char* buffers[NCCL_NUM_PROTOCOLS];` | 各协议区可用于后端注册和传输的起始地址。 | 后端请求实际传的是“协议基址加该槽的偏移”。例如独占 Simple 的槽 2，再加 1,048,576 B。<br>**代入** B 的 `buffers[2]`=`0x50530000`，接收槽 2 时加 1,048,576 B 得 `0x50630000`。 |
| `int buffSizes[NCCL_NUM_PROTOCOLS];` | 各协议区登记时覆盖的总字节数。 | 独占 Simple 默认覆盖 4 MiB。一次请求的 1,024 B 则来自本次发送长度，两者各有不同用途。<br>**代入** B 的 `buffSizes[2]`=4,194,304 B，注册覆盖整个 Simple 区。 |
| `void* mhandles[NCCL_NUM_PROTOCOLS];` | 各协议的内存注册句柄。它代表后端已登记过的某段范围。 | `ncclNetRegMr()` 回填。提交一片时同时传该片的地址、长度、覆盖它的句柄。<br>**代入** B 注册 Simple 得到 `H_B`，投递槽 2 的接收请求时填到 `mhandles[0]` 这个请求参数项。 |
| `uint64_t step;` | 本方向 Proxy 已累计的绝对进度。 | 下一个任务用这一数字配合 `chunkSteps` 算自己的起步位置。GPU 有另外一份连接步号，双方经本机 `head/tail` 通知彼此。<br>**代入** 绝对进度为 2 时，本例按 `chunkSteps`=1 对齐得到 base=2。任务结束后将 base+nsteps=3 写回。 |
| `uint64_t llLastCleaning;` | 结构体里保留的 LL 清理字段，本版这里的 NET 发送和接收推进代码未取它跟踪 Simple 槽。 | **代入** 零初始化时是 0。当前例子用于推进的字段是 step、sub 的进度与 `GPU` 控制数字。 |

**`struct ncclProxySharedP2p`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclProxySharedP2p`（整体）** | NET 共享池使用的状态。 | 一个本地 peer 的 send、recv 分别有一份。 [include/proxy.h](../../src/include/proxy.h#L388)<br>**代入** 例如同一 `rank` 的两条 `NET` 发送连接用同一 Simple 发送池，它们可取得这份池状态的引用。 |
| `int refcount;` | 这份池仍被多少连接持有。 | 共享区初始化增加，连接清理减少，到零时释放。<br>**代入** 若现在有两条连接持有池，refcount 可为 2；其中一条释放时降为 1。 |
| `int size;` | 共享池字节数，由 nChannels、共享槽数与每槽容量计算。 | **代入** 例中 8 个通道×16 位置×131,072 B=16 `MiB`，记录的是完整池大小。 |
| `char* cudaBuff;` | 需要设备池时保存其分配基址。 | **代入** 若为支持 `GDR` 的共享路径，第二条连接可从 `cudaBuff` 取已建的 `GPU` 池起点。 |
| `char* hostBuff;` | 需要主机池时保存其分配基址。 | **代入** 无 `GDR` 路径用 `hostBuff` 保存整块主机池的地址。 |
| `cudaIpcMemHandle_t ipc;` | 需要跨进程导入共享设备池时，从这项拿导出的 CUDA IPC 句柄。 | **代入** 另一个进程需要接到同一 `GPU` 池时，可用这个句柄打开池。 |
| `struct ncclProxyArgs* proxyAppend[MAXCHANNELS];` | 各 channel 最新的 Proxy 任务位置。 | 队列追加时按通道找到这一项。<br>**代入** `channelId`=3 的任务通过 `proxyAppend[3]` 找对应追加位置。条目按通道区分。 |

</details>

<details>
<summary>深入查阅：Proxy 任务、阶段进度和网络收发参数</summary>

**`struct ncclProxySubArgs`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclProxySubArgs`（整体）** | Proxy 任务里一条连接上的进度记录。比如 B 接收槽 2 这一片涉及投递请求、等网络完成、通知 GPU、等 GPU 返回。 | 这几件事可以先后完成，所以结构用不同成员存它们的进度。 [include/proxy.h](../../src/include/proxy.h#L139)<br>**代入** 有两条连接合在一项 Proxy 工作时，每条连接各有一份本结构，进度数字分别计。 |
| `struct ncclProxyConnection* connection;` | 这项工作要用的 Proxy 连接地址。 | Proxy 据此取出 NET 或 CollNet 的具体缓冲区与注册句柄。<br>**代入** 通过此指针取连接的 `transportResources`，B 的 `NET` 接收例可拿到 `recvResources`。 |
| `int channelId;` | 这个子操作的 channel 编号，NET 用它选择池内哪一段。 | **代入** 共享例的通道 3 用该值挑池中的第 3 段。 |
| `int nsteps;` | 这个子操作一共要推进的传输步数，运行时以它判断 done 是否到头。 | **代入** 若只需收一片且占一步，这里取 1，等 done=1 完成。 |
| `ssize_t nbytes;` | 登记的字节数，类型 ssize_t 是有符号的。 | 接收投递会结合本槽容量确定本步可以接收的长度。<br>**代入** 例如工作登记一次要处理 1,024 B，推进时可用实际片长截取接收上限。 |
| `int peer;` | 这个子操作的对端 rank，追加和调度信息用它描述对应的通信边。 | `ncclProxyOpToArgs()` 从 `op->root` 取来。<br>**代入** B 的接收子任务 `peer` 可为 0，对应它从 A 这条边接收。 |
| `int groupSize;` | NET 接收合并时，相邻多少个 sub 共用同一个后端接收对象。 | **代入** 若当前后端接收批次由两条子任务共用一个对象，组起始项的 `groupSize` 可为 2。 |
| `uint64_t base;` | 这项任务从整条连接的第几步开始。 | 用已有 `resources->step` 按 `chunkSteps` 向上对齐。独占 NET 的 `base=0`、`posted=2` 时，本次落在槽 `(0+2)%8=2`。<br>**代入** 连接之前已到步 2 时，base=2。本任务的所有相对步数都从这个位置换算。 |
| `uint64_t posted;` | 已经投递或允许使用的步数，相对本次任务起点。 | B 投递槽 2 的网络接收成功后，从 2 推进到 3。发送侧对应已给 GPU 放行的进度。<br>**代入** B 投递第一个请求成功，从 0 加到 1，物理槽用 (2+0)%8 计算。 |
| `uint64_t received;` | 已经发现数据就绪的步数。 | NET 接收侧的后端报告完成后推进到 3。若需要处理显存可见性，此时还要等待，GPU 尚未收到 `tail=3`。<br>**代入** 测试后端请求确认收到一片后，received 从 0 加到 1。 |
| `uint64_t flushed;` | 已做完必要可见性处理的步数。 | CollNet 接收侧可在需要的 flush 完成后推进，再发布给 GPU。<br>**代入** 在 `CollNet` 接收中，一片接收已完成且无需刷新，或刷新已结束，flushed 从 0 加到 1，随后可向 `GPU` 发布。 |
| `uint64_t transmitted;` | 已经交给下一阶段的步数。接收侧即已经发布给 GPU，发送侧即已提交网络。 | B 接收侧把 `tail` 推到 3 时，这一阶段到 3。<br>**代入** B 向 `GPU` 发布第一片时从 0 加到 1，发布的绝对进度是 2+1=3。 |
| `uint64_t done;` | 本子任务到哪一步可以回收。单位是步。 | B 看到 GPU 已写回 `head=3` 才推进。外层 `ncclProxyArgs.done` 数的是有几个子任务全部完成。<br>**代入** B 看到 `GPU` 的 `head`=3 后把子任务的 done 从 0 加到 1，可处理槽的归还。 |
| `uint64_t end;` | 结构中保留的结束位置字段；本章的 NET 和 CollNet 运行代码以 nsteps 判断本子操作做完没有。 | **代入** 阅读本文所跟接收路径时，任务做到哪一项可用 base+nsteps 算结束位置，判定用到 nsteps。 |
| `void* requests[NCCL_STEPS];` | 后端异步请求句柄数组。 | 提交后把句柄放在相应项，之后用 `test` 检查。普通 NET 接收的请求数组用相对步取模，协议缓冲槽用含 `base` 的绝对步取模。<br>**代入** 本例第一片的后端请求存在 `requests[0]`。requests 的下标是相对步号 0，数据槽下标是绝对步号 2。 |
| `void* profilingEvents[NCCL_STEPS];` | 按槽保存的分析事件句柄数组，给启用的记录路径使用；正常收发通过 requests 与进度字段推进。 | **代入** 启用分析记录时，`profiler.cc` 按事件步号对 8 取余保存、取回分析事件。搬运请求存在 requests 中。 |

**`struct ncclProxyArgs`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclProxyArgs`（整体）** | CPU Proxy 正在处理的一项工作。一项工作可包含多个通道或连接，每条连接自己的进度存在一项 `subs[]` 中。 | 进度函数每次遍历当前工作，能推进哪一片就推进哪一片。工作完成后不再需要继续轮询它。 [include/proxy.h](../../src/include/proxy.h#L220)<br>**代入** 一次接收推进可把可合并的子任务装进这个对象，由同一个进度函数来推进。 |
| `struct ncclProxySubArgs subs[NCCL_PROXY_MAX_SUBS];` | 本项工作要处理的各个子任务。 | 例如第 0 个子任务负责某个 channel 的接收连接。先选 `subs[0]`，再从它的 `connection` 取得缓冲区。<br>**代入** 只有一条接收边时用 `subs[0]` 保存那条边的连接和相对进度。 |
| `proxyProgressFunc_t progress;` | 执行当前工作的函数地址，类型为 `ncclResult_t (*)(struct ncclComm*, struct ncclProxyArgs*)`。 | 创建任务时绑定该 transport 的推进函数，Proxy 线程通过它执行 NET 或 CollNet 的对应代码。<br>**代入** 例如 B 的 `NET` 工作把 progress 指向 `recvProxyProgress`。 |
| `int nsubs;` | 这个数组里本次填了几条有效子任务。 | 决定进度函数要遍历多少项，也影响 NET 共享池同时可用几步和 CollNet 怎么分组。<br>**代入** 若只有 `subs[0]` 有本次工作，nsubs=1，循环在遍历这一项后结束。 |
| `int done;` | 已有几个子任务全部完成。单位是子任务个数。 | 当全部子任务处理完成时可结束这项工作。某一条子任务走了几步看 `subs[i].done`。<br>**代入** 若两项都在跑，先完成的一个令 `args->done`=1。这个数可与另一项的 `sub->done` 不同。 |
| `uint64_t opCount;` | 集合操作编号，用于确定来自不同连接的请求是否属于同一轮任务。 | **代入** 例如操作号 7 的同轮工作可依据编号和队列条件来合并或顺序追加。 |
| `int sliceSteps;` | 处理一片后，传输步数应增加多少。 | 本例每片一步，处理槽 2 的这片后把相应进度从 2 增到 3。<br>**代入** 本例为 1，一片发布后相对步数加 1。 |
| `int chunkSteps;` | 一个 chunk 占多少步。一块数据可包含多片。 | 计算任务起始位置时，可用它将 `resources->step` 向上对齐成 `base`。<br>**代入** 本例为 1，若累计 step=2，按 `chunkSteps` 对齐后 base 仍为 2。 |
| `int chunkSize;` | 一个子任务的分块长度，单位是字节。 | 本例 CollNet 用 262,144 B，组内第 4 片距组起点 `3 * 262,144 B`。<br>**代入** 若 Host 计算得一块最多 524,288 B，把这个量带给发送或接收推进使用。 |
| `ncclDataType_t dtype;` | 操作传输的元素类型。 | CollNet 把请求的总字节数除以这种元素的宽度，再把元素个数传给插件。<br>**代入** 本例传 `float` 时可为 `ncclFloat32`，`CollNet` 插件据此解释每个元素。 |
| `ncclRedOp_t redOp;` | 归约操作编号，例如求和。 | Host 放入请求，CollNet 将操作交给插件执行。<br>**代入** 例如插件归约需做求和时，`redOp` 可携带 `ncclSum`。 |
| `ncclPattern_t pattern;` | 通信形态，用来描述这项 Proxy 工作归属的集合操作路径。 | **代入** Ring 等形态通过这一值告诉 Proxy 任务描述它所配合的通信边类型。 |
| `uint8_t protocol;` | 本次传输的协议编号。 | Proxy 用它选 `resources->buffers[p]`、`buffSizes[p]` 与 `mhandles[p]`。<br>**代入** 本例是 Simple，protocol=2，用来索引 `buffers[2]` 和句柄。 |
| `int state;` | Proxy 工作当前状态，如准备或进行中，决定本轮 progress 执行哪个分支。 | **代入** 准备态先设置 base 和计数，进入运行态后才投递和检查异步请求。 |
| `char* sharedBuff[NCCL_STEPS];` | 以循环步编号保存使用中的共享区起点。 | CollNet 发送 Proxy 可由这里加组内偏移得到传给 `iallreduce()` 的输入地址。<br>**代入** 实际使用相应共享记录的分支可按槽号保存正在用的地址，独占 `NET` 例直接从协议区算址。 |
| `int sharedSize[NCCL_STEPS];` | 以循环步编号保存一个子任务片段的字节数。 | 发送 Proxy 用它乘同组片数得到提交长度，接收 Proxy 用它计算可能的可见性处理范围。<br>**代入** `CollNet` 发送端将池内当前步的输入起点写到 `sharedBuff[sharedBuffSlot]`。组 0 的 `sendAddress` 直接使用这项。 |
| `int idle;` | 本轮是否没有推进。 | 推进任一阶段后清零，供 Proxy 线程调度使用。<br>**代入** `CollNet` 发送端可在 `sharedSize[2]` 放每个子任务的 262,144 B。若当前组四项，插件的 `totalSize` 按 4×262,144 算。 |
| `struct ncclProxyArgs* next;` | Proxy 活动工作链表的下一项。 | **代入** 如果活动列表先安排 B 收再安排另一项，就可通过 next 找那另一项。 |
| `struct ncclProxyArgs* nextPeer;` | 和当前连接队列相连的下一项工作。 | **代入** 若同一连接在当前任务后还有一项排队工作，`nextPeer` 可链到这项。 |
| `struct ncclProxyArgs** proxyAppendPtr;` | 指向追加位置的指针地址，追加和摘除时可更新对应方向的队列尾。 | **代入** 当它指到共享队列尾变量时，写 *`proxyAppendPtr` 就是在更新那条队列的尾记录。 |

**`struct ncclProxyConnection`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclProxyConnection`（整体）** | Proxy 进程内部的一条连接。它记录该调用走哪套函数、关联哪条队列、实际资源放在哪里。 | Host 用 `ncclProxyConnector` 中返回的连接标识联系它。Proxy 用自己的 `transportResources` 获取 P2P 分配或 NET/CollNet 资源。 [include/proxy.h](../../src/include/proxy.h#L590)<br>**代入** Host 交给 Proxy 的连接标识，最终对应服务端这个对象。它持有实际的 `NET` 或 `CollNet` 状态。 |
| `int send;` | 接收 Proxy 建链请求时保存方向。 | 1 表示发送，0 表示接收。<br>**代入** A 的 `NET` 发送方向可保存 send=1，Proxy 选发送回调表。 |
| `int transport;` | 保存传输编号，用它从 ncclTransports 选择回调表。 | **代入** 若选中 `TRANSPORT_NET`，Proxy 可由 `ncclTransports` 的 `NET` 项找到函数表。 |
| `int shared;` | 该 Proxy 连接是否使用共享资源，供 Proxy Connect 安排队列或数据区。 | **代入** 共享 `NET` 可置 1，使 connect 选择相应的池与追加位置。 |
| `int localRank;` | 该连接客户端在本机的 rank 编号，Proxy 用它定位对应的本机状态。 | **代入** 若客户是本机第一个 `rank`，这个下标为 0，Proxy 可以用它查本地对端状态。 |
| `struct ncclSocket* sock;` | Proxy 通信使用的 socket 对象地址。 | **代入** 服务请求是在这条 socket 上交换的，和搬运用户块的网络后端连接是不同对象。 |
| `struct ncclTransportComm* tcomm;` | 该方向的回调表地址。 | Proxy 使用对应的 `proxySetup/proxyConnect/proxyProgress/proxyFree` 处理当前连接的各阶段。<br>**代入** `NET` 的接收 Proxy 这里指向 `netTransport.recv`，后续调用其 progress 等回调。 |
| `struct ncclProxyArgs *proxyAppend;` | 这条连接默认的 Proxy 工作追加记录。 | **代入** 若连接使用自己的独占队列，这个字段记当前尾任务。 |
| `struct ncclProxyArgs **proxyAppendPtr;` | 指向实际追加位置；可指向本连接的 proxyAppend，也可指向共享的通道队列项。 | **代入** 若共享发送使用通道 3，这里可指向共享池的 `proxyAppend[3]` 那一个槽。 |
| `void* transportResources;` | Proxy 持有的资源地址，通用类型是 `void*`。 | P2P Proxy 把显存的原始申请地址留在这里，NET/CollNet 则放指向本 Proxy 的收发资源结构的指针。Host connector 也有同名字段，那是 Host 自己的管理信息。<br>**代入** B 的 `NET` 接收实现把它转回 `recvResources`*，再读 buffers、mhandles 等。 |

**NET 配置共享池和投递接收时用到的变量**。观察字节地址、槽编号、后端请求参数分别在哪一步出现。

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| `int channel` | 要算的是哪个 channel 的池位置，通道间各有 NCCL_SHARED_STEPS 个位置。 [源码](../../src/transport/net.cc#L1184) | **代入** 例如 channel=3，先跳过前三段，每段 16 个位置。 |
| `int slot` | 当前 channel 里的位置编号。 | 它参与池地址计算，与 buffSlot 的控制表下标用途不同。 [源码](../../src/transport/net.cc#L1184)<br>**代入** slot=2 表示在选出的通道段中取第 2 个位置。 |
| `int* offset` | 输出参数。 | sharedBuffersGet() 把池基址到目标位置的字节偏移写到 *offset。 [源码](../../src/transport/net.cc#L1184)<br>**代入** 调用者传 &offset，计算函数把 6,553,600 写到这个 int 中。 |
| `int slotSize` | 共享池中一个位置预留多少字节。 | 由 Simple 容量除以步数和 SENDRECV_SLICEFACTOR 得到。 [源码](../../src/transport/net.cc#L1191)<br>**代入** 由默认 Simple 容量 4,194,304 B 除以 `NCCL_STEPS`×`SENDRECV_SLICEFACTOR`=8×4，得到 131,072 B。 |
| `int globalSlot` | 全池的一维槽号，等于 channel*NCCL_SHARED_STEPS 加该 channel 内部索引。 [源码](../../src/transport/net.cc#L1196) | **代入** channel=3、slot=2 得 3×16+2=50，最后乘每位置字节数。 |
| `int bank` | 选择共享显存段或共享主机段的内存块编号，用来索引 map.mems。 [源码](../../src/transport/net.cc#L1689) | **代入** 无 `GDR` 的共享接收用共享主机池项，解码时取该块的基址。 |
| `struct ncclProxyArgs* args` | 本次要推进的接收 Proxy 工作，下面的 subs、nsubs 和 protocol 都从它读。 [源码](../../src/transport/net.cc#L2976) | **代入** 本例 args 指到 B 的接收工作，其 protocol=2、nsubs=1。 |
| `int maxDepth` | 接收 Proxy 限定同时在途的步数，共享区域还要分给 nsubs 个子任务。 [源码](../../src/transport/net.cc#L3075) | **代入** 只有一项工作时可允许最多 8 个循环位置在途。子任务多时还受共享容量约束。 |
| `struct ncclProxySubArgs* subGroup` | 指向同一个后端 recvComm 可一起提交的第一项 sub，对应数组后面还有 groupSize 项。 [源码](../../src/transport/net.cc#L3085) | **代入** 若从 `subs[0]` 开始的两项共用后端接收连接，这里指 `&subs[0]`。 |
| `int subCount` | 本次 irecv 参数数组已经填了几个接收目标。 | 每准备一条地址就加一。 [源码](../../src/transport/net.cc#L3090)<br>**代入** 本次只有槽 2 一项要投递时 `subCount`=1，传给 irecv 的数组有效长度为 1。 |
| `void* ptrs[NCCL_PROXY_MAX_SUBS]` | 本次接收中每片数据应该写入的本机地址数组。 | B 只有一片时，`ptrs[0]` 是 B 的 Simple 区加上第 2 槽的偏移。后端的 `irecv` 写这个内存位置。 [源码](../../src/transport/net.cc#L3095)<br>**代入** B 独占例的 `ptrs[0]`=`0x50630000`，后端把数据写到那里。 |
| `int sizes[NCCL_PROXY_MAX_SUBS]` | 与 `ptrs[]` 对应的本次接收字节长度上限。 | 接收 Proxy 会结合槽容量和这份子任务的长度填写。占满一整槽的预留空间与实际接收的 1,024 B 可以不同。 [源码](../../src/transport/net.cc#L3100)<br>**代入** 例如任务只剩 1,024 B，给当前项的接收长度上限可为 1,024。 |
| `int tags[NCCL_PROXY_MAX_SUBS]` | 与每个接收地址对应的消息匹配编号。 | B 从 `remoteRank` 得到 A 的 rank，填到 `tags[0]`，用来匹配 A 发送时用的 tag。 [源码](../../src/transport/net.cc#L3105)<br>**代入** `tags[0]`=0，B 指定该目标用于 A 发来的消息。 |
| `void* mhandles[NCCL_PROXY_MAX_SUBS]` | 上面每个接收地址使用的注册句柄。 | 按协议从 B 的接收资源里取一个句柄交给后端。槽 2 在被该句柄覆盖的地址范围内。 [源码](../../src/transport/net.cc#L3110)<br>**代入** `mhandles[0]`=`H_B`，让后端知道 `ptrs[0]` 落在已登记的 Simple 区。 |
| `int stepSize` | 独占模式下每个槽的字节容量，即该协议区长度除以 NCCL_STEPS。 [源码](../../src/transport/net.cc#L3133) | **代入** 独占 Simple 为 4,194,304÷8=524,288 B，这是算槽地址的步距。 |
| `char* localBuff` | 当前协议区在接收 Proxy 视图中的基址，计算目标地址时作为加法起点。 [源码](../../src/transport/net.cc#L3138) | **代入** 无 `GDR` 专用例取 `buffers[SIMPLE]`=`0x50530000`。 |
| `int buffSlot` | 控制表的循环下标。例子为 `(base + posted) % 8 = 2`。 | 它决定要读写哪个 `offsFifo` 项。独占路径还用它算协议区的固定槽偏移。 [源码](../../src/transport/net.cc#L3143)<br>**代入** 独占接收例的 base=2、posted=0，所以 `buffSlot`=2。它索引接收连接的控制数组。 |
| `int sharedBuffSlot` | 当前子任务在共享池中的循环位置，还要结合 nsubs 和 channel 算出真实偏移。 [源码](../../src/transport/net.cc#L3149) | **代入** 另取一项共享接收任务，若 base=0、posted=2、nsubs=1，则其中唯一子任务的池位置为 2，控制数组也用下标 2。 |
| `int offset` | 共享池起点到实际数据位置的字节数。 | `sharedBuffersGet()` 回填算好的距离，接收 Proxy 用它计算 `ptrs[]`，并写给 `offsFifo[2]`，GPU 才能访问同一片。 [源码](../../src/transport/net.cc#L3155)<br>**代入** channel 3 的池位置 2 算出 6,553,600 B。Proxy 将其写入 `offsFifo[2]` 并作为接收地址偏移。 |
| `volatile uint64_t* recvTail` | 本机接收进度数字存放的地址。 | B 的接收 Proxy 在网络完成、数据能被 GPU 读以后，向这个地址写 3。同期设备原语从自己 `conn.tail` 指向的位置读到 3。 [源码](../../src/transport/net.cc#L3437)<br>**代入** B 无 `GDRCopy` 例以 `&recvMem->tail` 为地址，在槽写好后写 3。 |
| `uint64_t done` | 从 sendHead 指向的 GPU 消费计数读出的实际值。 | Proxy 用它判断接收缓冲能回收多少步。 [源码](../../src/transport/net.cc#L3484)<br>**代入** 若此时 B `GPU` 读完槽 2，它把 `head` 写为 3，`CPU` 读到的 done 是绝对值 3。 |

**NET 发送 Proxy 怎样得到一片数据的地址**。发送 GPU 写好槽，然后 Proxy 将这一片交给网络。

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| `void* mhandle` | 当前协议的登记句柄，最后与具体 buff 和 size 一起传给 ncclNetIsend()。 [源码](../../src/transport/net.cc#L2471) | **代入** 若这次发 Simple，从发送资源的 `mhandles[2]` 取得 `H_A`，它的登记范围包含准备发送的槽。 |
| `volatile int* sizesFifo` | 指向本机发送 GPU 写入有效长度的数组，空槽用 -1 表示。 [源码](../../src/transport/net.cc#L2553) | **代入** `GPU` 向第 2 项写 1,024 前，Proxy 读到 -1 就继续等。 |
| `int size` | 本片实际发送字节数，从 sizesFifo[buffSlot] 读取。 [源码](../../src/transport/net.cc#L2565) | **代入** 刚就绪的 `sizesFifo[2]`=1,024 会被读入 size，传给后端的是本片字节数。 |
| `char* buff` | 给后端的发送源地址：共享池加 offsFifo 的字节距离，独占区加 buffSlot*stepSize 的固定距离。 [源码](../../src/transport/net.cc#L2571) | **代入** A 独占发送例以 A 自己的 Simple 基址加 2×524,288 B 计算槽 2 的源地址。 |
| `volatile uint64_t* sendHead` | 用于向 GPU 发布可写/可复用进度的地址，取 GDRCopy 同步视图或 sendMem->head。 [源码](../../src/transport/net.cc#L2694) | **代入** 发送测试成功后通过它向 A 的 `GPU` 推进可写进度，例如本步结束时可发布 3。 |

</details>

<a name="collnet"></a>

## 5. CollNet · 本机 GPU 交给插件多片输入，再从结果池读回一片

### 5.1 CollNet 的网络边接到了哪里

此处跟的是 **CollNet AllReduce + Simple**。一张负责接入网络的 GPU（代码里的 head rank）用 `tree->out` 查到 `devPeers[nRanks]`，向网络端点的 `send[1]` 交输入，从 `recv[0]` 取结果。`nRanks` 是实际 rank 数，也是额外端点占用的下标。向网络发送和接收在同一机器上各有一个 CPU Proxy 方向资源。

| 是什么 | 哪两个对象使用 | 里面实际上存什么 |
| --- | --- | --- |
| `reqFifo[group][buffSlot]`，类型为 `struct reqSlot` | 本机接收与发送 Proxy | 整组结果的目标地址 `recvBuff`，以及一片的字节数 `size` |
| 设备接收 `conn.offsFifo[slot]` | 本机接收 Proxy 和有该连接的 GPU | 这一连接的这片结果，在共享结果池里距基址多少字节 |
| 方向资源的 `sendMhandles[]/recvMhandles[]` | 发送 Proxy 和插件 | 分别覆盖整组输入与整组结果的注册句柄 |

### 5.2 CollNet 专用结构体 · 区分插件握手、整组结果与设备单片

| 结构体与归属 | 关键成员 | 谁填写、下一步交给谁 |
| --- | --- | --- |
| `collNetRecvConnectInfo`，跨节点集合握手 | `collNetHandle` | 接收代理通过插件监听取得。Bootstrap 汇总各节点头 rank 的描述，`sharedConnect()` 交给插件建立集合连接 |
| `collNetSendConnectInfo`，本机接收方向交给发送方向 | `mhandles[]`、`reqFifo` | 接收方向注册结果池后填入，发送方向接到后保存为 `recvMhandles[]` 和 `reqFifo` |
| CollNet 的 `sendResources/recvResources` 和 `connectMap`，代理方向资源和布局 | `collNetComm`、`sendMem/recvMem`、池基址与注册句柄 | 方向代理保存整池和插件对象。Host Connect 用返回的布局填设备 `conn.buffs[]` 和控制字段 |
| `reqSlot`，两方向代理交接一组插件请求 | `recvBuff`、`size` | 接收代理先发布整组结果起点，发送代理用它提交归约请求，提交时填写单片大小，完成后清地址。接收代理再为设备逐片发布 `offsFifo` 和 `tail` |

例如四片一起归约时，`reqFifo[group][slot].recvBuff` 指向四片结果的起点，第四片 GPU 只用这条设备连接的 `offsFifo[slot]`。插件读取的整组地址与 GPU 读取的一片地址见 [5.7 算例](#collnet-example)。定义见 [CollNet 私有类型](../../src/transport/coll_net.cc#L20-L380)。

### 5.3 谁调用谁 · 先建接收方向，再把整组结果地址交给发送方向

[![CollNet 调用图。各节点头 rank 汇总接收句柄，建立插件连接，发送代理提交集合归约，接收代理逐片通知 GPU。](transport-buffer-diagrams/11-collnet-call-chain.svg)](transport-buffer-diagrams/11-collnet-call-chain.svg)

`initTransportsRank()` 对一个头 rank 先调用 `ncclTransportCollNetSetup(..., collNetRecv)`，成功后再建 `collNetSend`。接收方向全组交换的是插件监听描述，返回给本机发送方向的是结果池句柄和请求表地址。运行时这两份信息由发送代理用于同一个插件归约调用。若建链失败，各 rank 检查并回收 CollNet 连接，通信器还有普通算法路径。源码见 [初始化顺序及失败处理](../../src/init.cc#L2120-L2168)、[握手和设备条目发布](../../src/transport.cc#L715-L829)与 [CollNet 方向回调](../../src/transport/coll_net.cc#L2528-L2534)。

<a name="collnet-hop-by-hop"></a>

#### 一次 CollNet 建链交换三类信息

| 调用顺序 | 传递内容与载体 | 写入位置及下一步 |
| --- | --- | --- |
| `initTransportsRank()` → `ncclTransportCollNetSetup(..., collNetRecv)` → `recvSetup()` → `recvProxySetup()` → `sharedListen()` | Host 选择头 rank 和图通道，创建 `peers[nRanks].recv[0]` 的回调。向该 rank 的本地代理发送 `setupReq{netDev,useGdr}`，期望回复 `collNetHandle_t` | 代理调用 `collNetListen()`，把监听对象挂在 `sharedResources.collNetListenComms[netDev]`，把句柄放进 `collNetRecvConnectInfo.collNetHandle`。[先建接收](../../src/init.cc#L2070-L2123) · [接收 Setup](../../src/transport/coll_net.cc#L496-L522) · [监听复用](../../src/transport/coll_net.cc#L913-L926) |
| `bootstrapAllGather()` → `recvConnect()` → `recvProxyConnect()` → `sharedConnect()` | 所有 rank 参加 Bootstrap 交换，选出 `isMaster` 的记录组成 `masterConnects[]`。Host 在本机控制套接字发 `collNetConnectArgs{rank,nranks,connectInfos}`，其中 `connectInfos` 是本进程数组地址，`rank` 是头 rank 在插件组里的编号 | `sharedConnect()` 取各节点的 `collNetHandle` 交给 `collNetConnect()`，在本机按网卡保留并引用 `collNetComm`。同一网卡已有集合连接时可以复用。[头 rank 记录整理](../../src/transport.cc#L781-L811) · [Connect 请求](../../src/transport/coll_net.cc#L736-L749) · [插件连接](../../src/transport/coll_net.cc#L973-L1019) |
| `recvProxyConnect()` → `sharedBuffersInit()` → `collNetRegMr()` | 结果池的基址、整池字节数、主机或 CUDA 地址类型传给插件注册。随后接收代理在本地的 `connectInfos[rank]` 写入 `collNetSendConnectInfo`，装自己的 `reqFifo` 地址和结果池句柄 | 返回给 Host 的回复是 `connectMap*`。Host 可在同一进程按地址读布局并填 `recv->conn`。接收侧 Host 再经 `bootstrapSend(..., masterPeer, ...)` 将 `collNetRank` 与回填的本机记录交给发送方向。这一版本的初始化调用把两个方向的 `masterPeer` 都设为同一个 `head`。[接收回填](../../src/transport/coll_net.cc#L1571-L1589) · [回传本机记录](../../src/transport.cc#L824-L829) · [head 实参](../../src/init.cc#L2120-L2122) |
| `ncclTransportCollNetSetup(..., collNetSend)` → `sendSetup()/sendConnect()` → `sendProxyConnect()` | 发送侧先从 `bootstrapRecv()` 拿到回传记录。发送 Setup 传 `netDev/useGdr` 且响应长度为 0。发送 Connect 传本地 `collNetConnectArgs`，目标槽已存 `reqFifo` 和接收句柄 | 发送代理保存 `reqFifo` 指针及 `recvMhandles[]`，取输入池并登记得 `sendMhandles[SIMPLE]`。发送和接收 Connect 各回填 GPU 地址，`ncclTransportCollNetSetup()` 用 `cudaMemcpy()` 发布到设备的 `send[1]`、`recv[0]`。[发送 Setup](../../src/transport/coll_net.cc#L440-L462) · [发送代理 Connect](../../src/transport/coll_net.cc#L1318-L1415) · [设备接口发布](../../src/transport.cc#L809-L822) |

这里跨节点交换的是插件监听描述。结果池注册句柄和 `reqFifo` 指针属于本机两个方向的交接，二者由本地发送代理一起用于插件调用。插件内部如何把数据发给其他节点，取决于实际加载的集合网络插件。本仓库这一层可追到回调参数，以及提交成功和完成的判断。

### 5.4 对照申请函数，看两个方向怎样获得数据池

| 在哪个函数里 | 代码在决定什么 | 结果放在哪里 |
| --- | --- | --- |
| C1 · `ncclTransportCollNetSetup()` | 各网络参与者先为接收方向建链，交换插件握手信息，再用接收侧回传值准备发送方向。`sharedConnect()` 建立或复用插件集合连接 | `collNetComm` 保存在本地方向资源中 |
| C2 · `recvProxyConnect()/sendProxyConnect()` | 两个方向各用 `ncclCudaHostCalloc()` 建一块 `4,096 + 4,096 = 8,192 B` 的主机控制区 | `resources->sendMem/recvMem` 指向本方向控制区。两条方向连接合计 16,384 B 控制区，可选 GDRCopy 字段另计 |
| C3 · `sharedBuffersInit()` | 由 `useGdr` 决定取 `cudaBuff` 还是 `hostBuff`。首次需要该类型时申请 `2 * comm->nChannels * comm->buffSizes[NCCL_PROTO_SIMPLE]`，已有则取原池 | 主机使用 `ncclCudaHostCalloc()`，设备使用 `ncclCudaCalloc()`。发送和接收用同一内存类型时可共用一块池，类型不同则可能各用一块 |
| C4 · `collNetRegMr()` | 给插件整池基址、整池字节数、地址类型 | 接收资源的 `mhandles[SIMPLE]` 保存结果池句柄。发送资源的 `sendMhandles[SIMPLE]` 保存输入池句柄 |

假设 `comm->nChannels=8`、Simple 默认 4,194,304 B。**一块池为 `2 × 8 × 4,194,304 = 67,108,864 B = 64 MiB`**。每个方向半区各 32 MiB。`sharedBuffersGet()` 用 `type=0` 选发送半区，`type=1` 选接收半区，再用 `offset = ((type*8 + slot)*nChannels + channel) * slotSize` 找本次的起点，其中 `slotSize=524,288 B`。

~~~mermaid
flowchart TD
  A["C1 先建 CollNet 接收方向，握手得到 collNetComm"] --> C["C2 recvProxyConnect 申请两个控制头，共 8,192 B"]
  C --> J{"C3 useGdr 选择哪类池"}
  J -->|"需要设备池且尚未申请"| D["ncclCudaCalloc 申请 64 MiB CUDA 内存"]
  J -->|"需要主机池且尚未申请"| H["ncclCudaHostCalloc 申请 64 MiB 可映射主机内存"]
  J -->|"所需的池已存在"| U["返回该类型的原池地址"]
  D --> T["C4 地址与整池长度交给 collNetRegMr"]
  H --> T
  U --> T
  T --> R["接收句柄 mhandles[SIMPLE]，交给发送方向"]
  R --> S["sendProxyConnect 另建 8,192 B 控制区、取池并注册输入句柄"]
~~~

源码：[CollNet 初始化顺序](../../src/init.cc#L2070) · [共享池分配](../../src/transport/coll_net.cc#L1097) · [共享池位置计算](../../src/transport/coll_net.cc#L1138) · [发送方向控制区与注册](../../src/transport/coll_net.cc#L1362) · [接收方向控制区与注册](../../src/transport/coll_net.cc#L1525)。

<a name="collnet-buffer-sizing-detail"></a>

#### 容量是按通道和内存类型算的

| 资源 | 计算及真实申请 | 分别给谁 |
| --- | --- | --- |
| 每方向控制块 | `sizeof(ncclSendMem)+sizeof(ncclRecvMem)=8,192 B`，由 `ncclCudaHostCalloc<char>()` 变成一块映射主机内存 | 发送方向一块，接收方向一块。都建起来时两块共 **16,384 B**；每块的 `head`、`tail` 与 FIFO 用于本地方向的 GPU/代理交接 |
| 协议区槽距 | `slotSize=buffSizes[SIMPLE]/NCCL_STEPS=524,288 B` | 池内一个通道位置的步距。每个实际子片大小 `args->chunkSize` 另由操作调度填入 |
| 同一种内存类型的池 | `2×nChannels×buffSizes[SIMPLE]`。这里的 2 是发送、接收两个半区。每个半区有 `NCCL_STEPS` 个槽，每槽有 `nChannels` 个位置。若 `nChannels=8`，同一个池为 **64 MiB**，每半区 32 MiB | 发送与接收都需要同一内存类型时从同一个池取各自半区。方向的 `useGdr` 各自选择 `cudaBuff` 或 `hostBuff` |
| 收发所需内存类型不同 | 若发送取主机池而接收取显存池，同样 `nChannels=8` 时为 **64 MiB 主机内存 + 64 MiB 显存**，每类池仍按两个半区申请 | 发送、接收分别向插件登记所用整池。共用同一物理池时也各执行该方向的登记回调。回调次数、物理分配次数、插件内部硬件注册数分别统计 |
| 请求表 `reqFifo` | 嵌在 `recvResources` 中。`COLLNET_MAX_GROUPS=NCCL_PROXY_MAX_SUBS/8`，本版 `MAXCHANNELS=32`，因此有 **4 组 × 8 槽 = 32 个 `reqSlot`**。每项保存结果地址和单片长度 | 接收代理持有完整数组。发送代理保存表地址。GPU 使用设备连接中的 `offsFifo`，走另一套记录 |

可选 GDRCopy 的同步或刷新位置见[实际内存申请对照](#transport-allocators)。池的尺寸受 `nChannels` 和协议容量影响。插件参与者数量 `nranks` 决定集合连接的成员，单次工作 `nsubs` 决定分成几组，二者均不直接出现在池容量公式中。出处见 [控制块与注册](../../src/transport/coll_net.cc#L1362-L1415)、[共享池与偏移](../../src/transport/coll_net.cc#L1097-L1151)、[请求分组常量](../../src/transport/coll_net.cc#L54-L59)、[代理子任务上限](../../src/include/proxy.h#L41)和 [通道上限](../../src/include/devcomm.h#L183)。

### 5.5 地址分别传给发送 Proxy 和 GPU

~~~mermaid
flowchart TD
  R["C2–C4 recvProxyConnect：创建控制区，取结果池，向插件注册"] --> M["C5 接收资源填 mhandles[SIMPLE]"]
  R --> F["C5 取得本机 reqFifo 数组的地址"]
  M --> X["collNetSendConnectInfo 内装输出句柄和请求表地址"]
  F --> X
  X -->|"给本机 sendProxyConnect"| S["存为发送资源的 recvMhandles 与 reqFifo"]
  R -->|"返回接收方向的 map"| H["C6 recvConnect 解出 GPU 地址，填 buffs、offsFifo、tail、head"]
  H -->|"复制这条接收 connector"| G["GPU 从 devPeers[nRanks].recv[0].conn 取本片信息"]
  S -->|"运行中结合输入侧 sendMhandles"| P["C9 iallreduce 把输入与输出地址交给插件"]
~~~

C5 是两个 Proxy 之间的交接。发送 Proxy 拿到整组未来的请求表和结果池句柄。C6 是 Host 到设备的地址交接。Host 的 `sendConnect()/recvConnect()` 从各自 Proxy 返回的 `connectMap*` 解出设备指针。发送方向再绑定 `sizesFifo`，以便 GPU 发布实际发送长度。`ncclTransportCollNetSetup()` 将相应条目复制到设备端的 `send[1]` 或 `recv[0]`。源码：[接收端交接](../../src/transport/coll_net.cc#L1571) · [发送端保存交接值](../../src/transport/coll_net.cc#L1324) · [Host 填方向指针](../../src/transport/coll_net.cc#L647) · [发布到设备表](../../src/transport.cc#L809)。

<a name="collnet-runtime"></a>

### 5.6 用户输入 → 发送池 → 插件 → 结果池 → 用户输出

参与机内分发的线程组用 `scatter()` 或 `directScatter()` 把用户输入片段发给负责网络的 rank。这个 rank 有下行输入时，用 `recvReduceSend()` 或 `directRecvReduceSend()` 将收到的数据与自己的该片输入归约，再写发送池。无下行输入时，`prims.send(offset, nelem)` 直接将工作项 `args->sendbuff` 对应区间写入发送池。这里追的是**写入网络发送池、再读回网络结果**的路径。

~~~mermaid
sequenceDiagram
  participant G as 运行 AllReduce 的 GPU
  participant S as 本机发送 Proxy
  participant N as CollNet 插件
  participant R as 本机接收 Proxy
  participant Q as reqFifo[0][2]
  S-->>G: C7 发布发送 offsFifo[2] 和可写进度
  G->>G: C7 Simple 将本地归约数据或本地输入写入发送池的片位置
  G-->>S: C7 更新 sizesFifo[2] 和发送侧 tail
  R->>Q: C8 recvBuff 指向整组结果起点，结果池基址加 41,943,040 B
  S->>N: C9 检查发送片与结果地址都就绪，iallreduce 填单片大小，提交整组及两个句柄
  N->>N: C9 从输入池读四片并归约，将 1,048,576 B 结果写入结果池
  S->>N: C10 collNetTest 确认完成
  S->>Q: C10 清 recvBuff，通知这组网络操作完成
  R->>Q: C11 观察完成，按需处理 GPU 可见性
  R-->>G: C11 第 4 片写 offsFifo[2]=42,729,472，再推进接收 tail
  G->>G: C12 读结果池偏移位置，写用户输出，按算法需要继续机内分发
  G-->>R: C13 postPeer 写 head，告知本片已用完
~~~

| 对应哪段逻辑 | 为什么此时能继续 |
| --- | --- |
| C7 · `sendProxyProgress()` | CPU 先写发端 `recvMem->offsFifo[buffSlot]` 并给可写额度。GPU 用自己的 `conn.offsFifo` 得到写入地址，通过 Simple 把这一片输入写到发送池，再用长度与发端 `tail` 通知 Proxy |
| C8–C9 · `recvProxyProgress()` 和 `sendProxyProgress()` | 接收 Proxy 先用 `sharedBuffersGet(..., 1, ...)` 算整组结果地址，写入 `reqFifo[group][slot].recvBuff`。当这组输入与目的都就绪，发送 Proxy 调 `collNetIallreduce(...sendAddress, recvBuff, count,...sendMhandle, recvMhandle,...)` |
| C10–C11 · 完成网络请求与通知 GPU | 发送 Proxy 测试完成才清 `recvBuff`。接收 Proxy 看到清空后按需 flush，随后写每条设备连接自己的 `offsFifo`，执行同步，最后更新 `tail` |
| C12–C13 · 设备 `recv()/recvCopyDirectSend()` | GPU 等 `tail` 后取 **接收池基址加自己的字节偏移**。具体有无机内下一跳决定仅写输出，还是写输出并继续分发。做完后归还此连接的进度 |

源码：[AllReduce 机内归约并发网络](../../src/collectives/device/all_reduce.h#L1205) · [发端发布偏移](../../src/transport/coll_net.cc#L1921) · [收端写整组目标](../../src/transport/coll_net.cc#L2345) · [提交与完成整组请求](../../src/transport/coll_net.cc#L2024) · [发布各片偏移与 tail](../../src/transport/coll_net.cc#L2472) · [GPU 从网络边读结果和机内转发](../../src/collectives/device/all_reduce.h#L1302)。

<a name="collnet-request-hop"></a>

#### 同一片数据经过几次“地址交接”与几次“进度交接”

1. **发布发送片。** `sendProxyProgress()` 计算 `buffSlot=(base+posted)%8`、`sharedBuffSlot=posted%8`。把发送半区的本轮起点加 `s*args->chunkSize` 写入 `recvMem->offsFifo[buffSlot]`，执行同步，再把可写进度置为 `base+posted-8`。设备的 `waitPeer()` 从该控制槽读偏移，加在 Simple 池基址上。GPU 写完数据，发布长度与 `tail` 给发送代理。 [发送片地址和可写额度](../../src/transport/coll_net.cc#L1921-L1948) · [GPU 地址选择](../../src/collectives/device/prims_simple.h#L347-L387)
2. **准备整组结果。** 每组最多 8 个子任务，尾组可以更少。`group=s/8`、`startChannel=group*8`。接收代理用 `sharedBuffersGet(comm, 1, sharedBuffSlot, startChannel, &offset)` 得到结果半区的组起点，填 `reqFifo[group][buffSlot].recvBuff=localBuff+offset`。每组可在途步数由 `perGroupSteps=8/ceil(nsubs/8)` 控制。 [接收组划分与目的地址](../../src/transport/coll_net.cc#L2275-L2350)
3. **提交给插件。** 发送代理检查每片的 `sizesFifo` 与 `tail`，推进组内就绪状态。到组末尾且 `recvBuff` 有值时，按 `本组子任务数×args->sharedSize[sharedBuffSlot]` 算整组字节数。这里的 `sharedSize` 来自工作项的 `args->chunkSize`。将它作为单片大小记进 `reqSlot.size`，整组字节数除以数据类型大小得到 `count`。调用 `collNetIallreduce(collNetComm, sendAddress, recvBuff, count, dtype, redOp, sendMhandle, recvMhandle, &request)`。返回有效请求后才推进 `transmitted`。 [组就绪和输入地址](../../src/transport/coll_net.cc#L1950-L2007) · [插件实参和请求输出](../../src/transport/coll_net.cc#L2008-L2050)
4. **把整组完成转换成每条连接能读。** 发送代理以 `collNetTest()` 检查请求完成，执行内存同步并清 `recvBuff`。接收代理看到地址变空后读 `reqSlot.size`，得到整组结果的可见性处理范围。需要时完成 flush，再逐连接写 `offsFifo[buffSlot] = 组起点偏移+(s%8)*args->chunkSize`，然后更新 `tail`。GPU 只加载自己的槽偏移，并在消费后更新 `head`。用 [第 4 片算例](#collnet-example) 代入，插件收到的是 1,048,576 B 的整组范围，最终该片的 GPU 读取的是从池内 42,729,472 B 开始的 **262,144 B**。 [发送完成发布](../../src/transport/coll_net.cc#L2054-L2085) · [接收完成和 flush](../../src/transport/coll_net.cc#L2352-L2441) · [逐片通知 GPU](../../src/transport/coll_net.cc#L2450-L2500)

~~~mermaid
sequenceDiagram
  participant G as 头 rank 的 GPU
  participant S as 发送代理
  participant R as 接收代理
  participant P as 集合网络插件
  S-->>G: 发送 offsFifo 给本片地址，head 给可写步号
  G-->>S: 写入发送池，交 sizesFifo 与 tail
  R-->>S: reqFifo 提供同一组的结果地址
  S->>P: iallreduce 提交两个地址、元素数、数据类型、归约和两个句柄
  P-->>S: test 确认整组请求完成
  S-->>R: 清 reqFifo 的 recvBuff，保留单片大小
  R-->>G: 发布每片 offsFifo 与 tail，GPU 才读结果
  G-->>R: postPeer 更新 head，允许结果槽复用
~~~

<a name="collnet-example"></a>

### 5.7 计算第 4 片实际从哪里读

给定组 0、池内槽 2、`base=0`、8 个通道、4 个有效子片，每片 `262,144 B`。发送池的组起点距自身池基址 `((0*8+2)*8+0)*524,288 = 8,388,608 B`。接收池的组起点 `((1*8+2)*8+0)*524,288 = 41,943,040 B`。因此 `reqFifo[0][2].recvBuff` 给的是 **整组**起点，插件归约的 `count` 是 `4*262,144/sizeof(float)=262,144` 个元素。

本地第 4 个子片在组中的编号为 3，所以接收 Proxy 计算 `offsFifo[2] = 41,943,040 + 3*262,144 = 42,729,472 B`。GPU 从自己的结果池视图加这个字节偏移读取 `[42,729,472, 42,991,616)` 的 262,144 B，再写入本次用户输出对应的片。若收发用同一内存类型，图中的两个半区可同属一个物理池。混合主机与显存时，两个数字各自加对应方向池基址。

![整组结果地址与第 4 片 GPU 偏移的对应关系](transport-buffer-diagrams/07-collnet-group.svg)

**连接销毁时的资源归属。** 插件连接可以在同机按网卡复用。`sendProxyFree()/recvProxyFree()` 清理各自注册句柄与控制块，并调用 `sharedFree()` 和 `sharedBuffersDestroy()` 处理插件连接和数据池。普通 NET 用的是网络后端的连接与注册回调。源码见 [CollNet 连接引用计数](../../src/transport/coll_net.cc#L1048-L1066)和 [CollNet 两个方向的释放](../../src/transport/coll_net.cc#L1621-L1710)。

### 5.8 CollNet 字段速查与整组结果算例

本机的接收 Proxy 拥有一张二维请求表。`collNetSendConnectInfo` 向本机的发送 Proxy 提供表的地址和结果池的注册句柄。表里的一个 `reqSlot` 服务一组数据，例如四片的首地址与单片长度。归约完成后，接收 Proxy 再为每个 GPU 接收连接分别填写自己的 `offsFifo[slot]`。所以 **`reqSlot.recvBuff` 给插件整组的目的地址，`offsFifo[slot]` 给 GPU 本片距结果池基址的字节数**。

<a name="collnet-member-reference"></a>
<a name="typed-collnet-fields"></a>

<details>
<summary>展开结构体声明和逐项说明</summary>

**`struct collNetSendConnectInfo`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct collNetSendConnectInfo`（整体）** | 本地 CollNet 接收方送给本地发送方的一份准备信息。发送方负责调用插件，因此需要同时知道插件输入该从哪里读、结果可以写向哪里。 | 本机接收 Proxy 将结果池的注册句柄与请求表地址通过此结构交给发送 Proxy。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L39)<br>**代入** 同一机器上，`CollNet` 的接收 Proxy 把结果池的登记信息和请求表交给发送 Proxy，后者据此给插件提交输入和输出。 |
| `void* mhandles[NCCL_NUM_PROTOCOLS];` | 属于接收结果池的注册句柄数组。 | 接收 Proxy 登记结果池后填入，发送 Proxy 保存为 `recvMhandles`。向插件提交 `iallreduce` 时将它作为结果侧句柄。<br>**代入** 发送 Proxy 取这份数组的 [2]，得到接收端登记 Simple 结果池的句柄。 |
| `void* reqFifo;` | 接收 Proxy 那张二维请求表的起始地址。 | 发送 Proxy 把它转成指向一行的 `reqSlot (*)[NCCL_STEPS]`。运行时 `reqFifo[0][2]` 的第一个下标选组，第二个选本组的循环槽。<br>**代入** 它收到的是接收 Proxy 表的地址。把它转换成指向一行的指针后便可访问 [0][2]。 |

**`struct reqSlot`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct reqSlot`（整体）** | 两个 CPU Proxy 对一组尚在处理的网络归约使用的一条共同记录。可用它确认这组结果写到哪里，以及插件是否写完。 | 例如 `reqFifo[0][2]` 对应第 0 组的槽 2。GPU 看的是另一边已经更新的本机 `offsFifo[2]` 与 `tail`。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L223)<br>**代入** [0][2] 这格代表组 0 在槽 2 的一次合作。接收 Proxy 先准备目的地址，发送 Proxy 跟踪插件完成。 |
| `volatile void* recvBuff;` | 整组结果的起点地址。本例是结果池基址加 41,943,040 B。 | 接收 Proxy 先填入，发送 Proxy 把地址交给插件。插件完成后，发送 Proxy 将这项置空，接收 Proxy 据此看出这个结果可进入发布阶段。<br>**代入** 接收 Proxy 把 [0][2].`recvBuff` 设为 `0x92800000`。插件完成后发送 Proxy 清为 `NULL`，接收 Proxy 可据此发布这一组。 |
| `volatile int size;` | 这组里**一个子任务**的数据长度，示例为 262,144 B。 | 发送 Proxy 提交时填。接收 Proxy 用它乘组内 4 个子任务，得到整组 1,048,576 B 的处理范围。<br>**代入** 组中若有四项、每项 262,144 B，这里记录 262,144 B。把四项相加才得到整组长度 1,048,576 B。 |

</details>

<a name="collnet-resources-example"></a>

#### 例子 · 插件收到的是整组地址，GPU 为什么能只读第 4 片

给定两台机器的网络参与者组成一个插件通信组。以 rank 0 的网络接入 GPU 为例，它的 `ncclDirect.out` 使用本 communicator 预留的 `nRanks`，设备用这一项的 `send[1]` 与 `recv[0]` 访问网络边。插件的连接参数 `collNetConnectArgs.rank/nranks` 则按**插件通信组**编号，例如这个参与者为 `0/2`。

**先跟建链时的对象。**

| 哪个结构 | 这个实例中保存什么 | 谁继续使用 |
| --- | --- | --- |
| `setupReq`、`collNetRecvConnectInfo`、`collNetConnectArgs` | 方向请求带选中的 `netDev` 与 `useGdr=0`。接收侧用握手描述交换 `collNetHandle`，连接请求再带参与者下标、数量及 `connectInfos` 数组指针 | 接收和发送方向的 Proxy 使用这些参数建立或取得 `collNetComm` |
| `sharedResources` 与 `ncclProxySharedCollNet` | 前者管理按网卡复用的插件连接及其引用次数。后者管理数据池。取 `nChannels=8`、默认 Simple 4 MiB、两个方向都用主机时，`hostBuff` 是一块 64 MiB 池的基址 | 后续连接可以再取得相同类型的池。同一池的前 32 MiB 是发送半区，后 32 MiB 是接收半区 |
| 本地方向的 `connectMap` / `connectMapMem` | 这里可有独立控制块和共享池两项内存描述。池项记录 `size=64 MiB` 和两种地址视图。假设这个主机池基址为 `0x90000000` | Host 的 Connect 解出设备协议区指针，设备用控制区 `offsFifo[]` 提供的偏移定位本片 |
| 接收 `recvResources` → `collNetSendConnectInfo` → 发送 `sendResources` | 接收资源内有真正的二维 `reqFifo` 数组和结果池句柄。交换结构带数组地址与接收 `mhandles[SIMPLE]`，发送资源保存该表指针和 `recvMhandles[SIMPLE]`，还有自己登记的 `sendMhandles[SIMPLE]` | 运行时发送 Proxy 通过表指针读目标地址，用输入与结果两个句柄提交 `iallreduce` |

**再跟运行时三个长度与地址。** 沿用 [5.7 的算例](#collnet-example)，使用组 0、池内槽 2、四个子任务，每片 262,144 B。

| 数据放在哪里 | 在共享池的什么位置 | 哪个字段将这段交给下一方 |
| --- | --- | --- |
| 整组输入 | 发送半区内偏移 `8,388,608 B`，地址 `0x90800000` | 发送 Proxy 由 `args->sharedBuff[sharedBuffSlot]` 与组内布局算 `sendAddress` |
| 整组结果 | 池内偏移 `41,943,040 B`，地址 `0x92800000` | 接收 Proxy 将该地址写入 `reqFifo[0][2].recvBuff`。发送 Proxy 填单片长度 `reqSlot.size = 262144`，并提交整组 `4×262144 = 1,048,576 B` 的归约 |
| 第 4 片结果 | 整组起点再加 `3×262,144 B`，即池内偏移 `42,729,472 B`，地址 `0x928C0000` | `collNetTest()` 完成后，发送 Proxy 清 `reqSlot.recvBuff`。接收 Proxy 检测到完成，按需做可见性处理后，为第 4 个子任务的 GPU 连接写 `offsFifo[2]=42729472`，再发布 `tail` |

这里 `reqFifo[0][2]` 的第一维选组，第二维选该组用的请求槽。每个子任务自己的 `offsFifo[2]` 只跟本连接有关。GPU 最终读 `[0x928C0000, 0x92900000)`，也就是第 4 片。源码：[设备网络边的选择](../../src/transport.cc#L727) · [池的分配与复用](../../src/transport/coll_net.cc#L1097) · [交换接收指针与句柄](../../src/transport/coll_net.cc#L1571) · [提交整组请求](../../src/transport/coll_net.cc#L2024) · [给 GPU 发布每片](../../src/transport/coll_net.cc#L2472)。

<details>
<summary>深入查阅：插件握手、内存布局、共享池和两端资源</summary>

**`struct collNetRecvConnectInfo`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct collNetRecvConnectInfo`（整体）** | 接收端向同组参与者交换的插件握手记录。 | 各方用交换回来的 `collNetHandle` 建集合连接。每个 rank 在插件组的位置则从 `collNetConnectArgs` 传入。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L20)<br>**代入** 例如插件某个参与者完成监听后，把自己的握手信息打包供同组其他参与者连接。 |
| `int rank;` | 声明中留的 rank 字段。 | 这里实际传给 sharedConnect() 的 group rank 来自 collNetConnectArgs.rank。<br>**代入** 如果想找插件参与者的确切编号，当前链路可沿 `collNetConnectArgs.rank` 追赋值。握手时关注这一结构中的句柄。 |
| `int nranks;` | 声明中留的组大小字段。 | 此建链路径实际把 collNetConnectArgs.nranks 交给 sharedConnect()。<br>**代入** 如果想找参与者数量，当前建链逻辑通过 `collNetConnectArgs.nranks` 把数给 Proxy。 |
| `collNetHandle_t collNetHandle;` | 后端监听返回的握手信息，类型 `collNetHandle_t` 是固定长度字符数组。 | 收集参与者的这些句柄后，`sharedConnect()` 用它们建立插件连接。<br>**代入** 每个网络接入者有自己的监听句柄，例如第 0 个参与者提供 H0，连接时与其他参与者的句柄一起交给插件。 |

**`struct collNetConnectArgs`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct collNetConnectArgs`（整体）** | Host 请求 Proxy 建 CollNet 连接时带的参数。 | 告诉 Proxy 本端在插件集合组中的编号、参与总数、去哪张表找已交换的信息。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L596)<br>**代入** 若插件集合组有两个网络参与者，Host 交给各自 Proxy 一份编号、组大小和交换信息。 |
| `int rank;` | 这个网络参与者在 CollNet 插件集合组中的编号。 | Proxy 用它选 `connectInfos` 的对应项，后续可保存到资源的 `collNetRank`。<br>**代入** 插件组第一个参与者这里填 0。这个编号按插件组排列，可能与它在整个通信组的全局 `rank` 不同。 |
| `int nranks;` | 这次插件集合组有几个参与者。 | `sharedConnect()` 按该数量取得各参与者的握手句柄。<br>**代入** 两个插件参与者时填 2，插件知道句柄数组应包含两方。 |
| `struct ncclConnect* connectInfos;` | 交换记录数组的起点。 | 接收方向用它建插件连接。发送方向从对应记录得到本机接收方已准备的结果句柄和请求表。<br>**代入** 若两份记录分别含 H0、H1，Proxy 通过这个地址逐项取出。 |

**`struct setupReq`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct setupReq`（整体）** | CollNet Host Setup 发给 Proxy 的请求格式，与 net.cc 的同名结构各自独立。 | [transport/coll_net.cc](../../src/transport/coll_net.cc#L398)<br>**代入** `CollNet` 当前 `head` 要为这一接入方向选择网络设备和 Simple 池的位置，Host 把这两个决定交给 Proxy。 |
| `int netDev;` | 当前 head 使用哪个插件网络设备，由拓扑选择。 | **代入** 例如拓扑选设备 0，后端监听或取得共享连接时用这个编号。 |
| `int useGdr;` | 结果或发送池是否使用显存，决定分配方式及插件注册地址的类型。 | **代入** 无 `GDR` 时填 0，选主机内存，并以 `NCCL_PTR_HOST` 登记 Simple 池。 |

**`struct connectMapMem`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct connectMapMem`（整体）** | CollNet 某一次本地分配的起点和长度记录。控制区与共享数据池都可在 `map.mems[]` 中有各自的项。 | Proxy 用 CPU/后端视图注册池，Host Connect 用 GPU 视图填设备连接。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L165)<br>**代入** Simple 结果用的大块存一条内存记录，小的控制块使用另一个内存记录。 |
| `char* gpuPtr;` | GPU 使用的内存起点。 | Host Connect 解码该结构的地址，再写入 `conn` 中相应的数据或控制指针。<br>**代入** 若共享结果池设备视图起点为 `0x90000000`，这项是设备取池偏移的基数。 |
| `char* cpuPtr;` | Proxy 侧用的内存基址。 | 若这项代表显存，Proxy 把该显存地址交给插件。若是主机区，可以用对应的主机地址。<br>**代入** 无 `GDR` 例插件从主机池的 `CPU` 地址加偏移得到目标起点。 |
| `int size;` | 这整块内存有多少字节。 | 注册数据池时把池大小交给插件，运行时再由请求指定只处理其中的一组片段。<br>**代入** 控制区记录合计两个 4,096 B 的结构。用 8 通道时，Simple 池那一项为 64 `MiB`。 |

**`struct connectMap`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct connectMap`（整体）** | CollNet 本地方向的内存布局。它给出控制区和 Simple 池的分配位置，再说明各字段和协议区在什么地方。 | Proxy Connect 返回这份布局的地址。Host 解出 GPU 能用的 `head/tail/offsFifo/buffs[SIMPLE]` 并填写设备连接。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L184)<br>**代入** `CollNet` 的 Host 用这张表接线。先选内存记录，再由编码取对应地址和池视图。 |
| `int shared;` | 共享内存标记字段。 | CollNet Simple 数据区用 sharedBuffersInit() 准备共享池，ADD_POINTER 在该项编码共享块。<br>**代入** 要跟踪实际使用共用池的地址，可看 `buffs[SIMPLE]` 的共享位置编码，推进阶段用 `offsFifo` 定位每片。 |
| `struct connectMapMem mems[NCCL_NET_MAP_MEMS];` | 按内存区编号保存每块地址信息，包括主机控制区、共享池以及可选 GDRCopy 同步区。 | **代入** 例如在 `mems[HOSTMEM]` 找两个控制头的共用主机块，在共享内存项找 Simple 池。 |
| `uint32_t sendMem;`（`offsets` 内） | 发送控制头的索引与偏移编码。 | **代入** 主机控制块从发送控制头开始，块内偏移为 0。 |
| `uint32_t recvMem;`（`offsets` 内） | 接收控制头的索引与偏移编码。 | **代入** 接收头接着放在发送头的 4,096 B 之后，后续可在这里取 `tail`、`offsFifo`。 |
| `uint32_t buffs[NCCL_NUM_PROTOCOLS];`（`offsets` 内） | 协议区的索引与偏移编码；此路径配置 Simple 对应项。 | **代入** Simple 的 [2] 指向其共享池起点。每片的实际位置由 Proxy 发布的偏移另行选择。 |
| `struct { … } offsets;` | 打包偏移组成的成员。 | GET_POINTER 按指定 CPU/GPU 视图还原实际地址。 NET 编码的 bit 31 表示共享、bit 30 表示设备内存、bit 29 表示有效，低 29 位为块内字节偏移。CollNet 也用这种地址编码。<br>**代入** 例如要取 `recvMem`，先从编码选主机内存项，再加 4,096 B 得接收控制头地址。 |

**`struct sendResources`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct sendResources`（整体）** | 本地 CollNet 发送 Proxy 的资源。它同时要知道输入在自己的哪个池中，以及归约完的结果应写到接收 Proxy 准备的哪里。 | 提交 `iallreduce` 时分别取输入地址、结果地址与各自的注册句柄。完成后，它回到共享请求表标记这一组结束。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L238)<br>**代入** 本地 `GPU` 将归约输入写进发送池后，`CollNet` 发送 Proxy 从此对象取输入、接收结果地址与已登记句柄。 |
| `struct connectMap map;` | 资源内嵌的布局，Proxy Connect 完成后把这张表的地址回给 Host。 | **代入** Host 取 map 的 `gpuPtr` 视图绑定设备连接，插件注册阶段取 Proxy 可用的视图。 |
| `void* collNetComm;` | 已建立的插件集合连接对象。 | `sharedConnect()` 返回它，之后缓冲注册、归约和必要的可见性处理都用这个对象。<br>**代入** 例如多个使用同一设备的通道，都从共享连接状态取得它。调用 iallreduce 时传该对象。 |
| `struct ncclSendMem* sendMem;` | 本方向本机的发送控制结构地址。 | 发送方向可用其中 `head` 通知 GPU 可写。接收方向则从自己的 `head` 看 GPU 是否用完本片。<br>**代入** 发送推进通过相应的 `head` 发布可用槽，令 `GPU` 能写下一批数据。 |
| `struct ncclRecvMem* recvMem;` | 本方向本机的接收控制结构地址。 | 发送方向经它处理 GPU 发布的长度和进度。接收方向用它发布 `offsFifo` 和 `tail`。<br>**代入** 发送 `GPU` 在此结构的 `sizesFifo[2]` 和 `tail` 发布好本片，Proxy 由此确认输入已就绪。 |
| `int rank;` | 声明中的通用 rank 字段。 | 此处真正保存请求组内 rank 的成员是 collNetRank。<br>**代入** 阅读当前实现，可从 `collNetRank` 找到真实的插件参与者编号。 |
| `int nranks;` | 声明中的组大小字段。 | 建插件连接时直接使用 Connect 请求 args->nranks。<br>**代入** 找当前组大小时，沿实际建链参数 `collNetConnectArgs.nranks` 查看。 |
| `int netDev;` | 所用插件网络设备编号，决定 sharedConnect() 的设备项和追加队列。 | **代入** 若选 `netDev`=0，这个方向的插件连接取自第 0 号设备项。 |
| `int useGdr;` | 标记这一方向的 Simple 池是否用显存；注册时由此选择 NCCL_PTR_CUDA 或 NCCL_PTR_HOST。 | **代入** `useGdr`=0 时输入池以主机地址类型登记。为 1 时选设备池。 |
| `uint64_t* gdcSync;` | 启用同步加速时的 CPU 映射地址。 | 发送侧发布 head，接收侧发布 tail。<br>**代入** 启用 `GDRCopy` 同步视图时，`CPU` 通过对应地址发布发送进度。 |
| `void* gdrDesc;` | GDRCopy 分配的描述句柄，Proxy Free 以它撤销相应映射。 | **代入** 创建同步映射时返回描述句柄，释放时由这个字段找回。 |
| `void* sendMhandles[NCCL_NUM_PROTOCOLS];` | 本机发送侧输入池的注册句柄。 | 发送 Proxy 注册自己的输入池得到它。调用插件时用它说明输入地址归哪个已登记缓冲区。<br>**代入** `sendMhandles[2]` 可记发送 Simple 池登记结果，传给插件以使用 `0x90800000` 起的输入。 |
| `void* recvMhandles[NCCL_NUM_PROTOCOLS];` | 本机接收侧结果池的注册句柄。 | 接收 Proxy 经 `collNetSendConnectInfo` 交给发送 Proxy。提交插件请求时作为结果地址的句柄。<br>**代入** `recvMhandles[2]` 来自同机接收侧准备的登记结果，给插件用在 `0x92800000` 起的输出。 |
| `uint64_t step;` | 该 Proxy connector 的总步数进度。 | 下一 task 用于选起始 base，防止沿用已经用过的绝对 step。<br>**代入** 若本连接之前已做了两步，新的操作可从绝对 step=2 开始。 |
| `struct reqSlot (*reqFifo)[NCCL_STEPS];` | 指向接收 Proxy 自身请求表的一行的指针。行有 `NCCL_STEPS` 项。 | 用 `reqFifo[group][buffSlot]` 找本组本步的整组结果起点，后端完成后通过同一项通知接收 Proxy。<br>**代入** 令这个指针引用接收侧数组。发送侧访问 `reqFifo[0][2]` 和接收侧访问的是同一格。 |
| `int collNetRank;` | 本网络参与者在插件集合组的编号。 | Proxy Connect 从 `args->rank` 得到。GPU 选择伪 peer 时依旧用通信组的 `nRanks` 做设备连接表下标。<br>**代入** 若本地 `head` 是插件组中第 0 个参与者，建链保存为 0。 |

**`struct recvResources`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct recvResources`（整体）** | 本地 CollNet 接收 Proxy 的资源。它既负责选一块可写入的结果区，也负责结果到达后把每一片的地址告诉 GPU。 | 它自己持有请求表和结果池注册句柄，发送 Proxy 通过交换记录得到这两者的访问方式。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L307)<br>**代入** 接收 Proxy 准备好结果的写入位置。插件写完后，它根据此对象发布每个设备连接的偏移和可读进度。 |
| `struct connectMap map;` | 资源内嵌的布局，Proxy Connect 完成后把这张表的地址回给 Host。 | **代入** 这张布局让 Host 能找到 `GPU` 可用的 Simple 池和本方向的控制头。 |
| `void* collNetComm;` | 已建立的插件集合连接对象。 | `sharedConnect()` 返回它，之后缓冲注册、归约和必要的可见性处理都用这个对象。<br>**代入** 接收方向同样持有对应的插件集合连接对象，便于注册、必要的刷新与释放。 |
| `struct ncclSendMem* sendMem;` | 本方向本机的发送控制结构地址。 | 发送方向可用其中 `head` 通知 GPU 可写。接收方向则从自己的 `head` 看 GPU 是否用完本片。<br>**代入** 本方向从发送控制头的 `head` 读 `GPU` 消费进度，确认结果槽能回收。 |
| `struct ncclRecvMem* recvMem;` | 本方向本机的接收控制结构地址。 | 发送方向经它处理 GPU 发布的长度和进度。接收方向用它发布 `offsFifo` 和 `tail`。<br>**代入** 例如向 `recvMem->offsFifo[2]` 写 42,729,472，再把接收进度发布到 `tail`。 |
| `int rank;` | 声明中的通用 rank 字段。 | 此处真正保存请求组内 rank 的成员是 collNetRank。<br>**代入** 读插件参与者在组中的实际编号时看 `collNetRank` 的赋值。 |
| `int nranks;` | 声明中的组大小字段。 | 建插件连接时直接使用 Connect 请求 args->nranks。<br>**代入** 看该组有几个参与者时沿真正传入的 `collNetConnectArgs.nranks` 查。 |
| `int netDev;` | 所用插件网络设备编号，决定 sharedConnect() 的设备项和追加队列。 | **代入** 例如使用设备 0，连接和接收方向的共享队列都与此设备有关。 |
| `int useGdr;` | 标记这一方向的 Simple 池是否用显存；注册时由此选择 NCCL_PTR_CUDA 或 NCCL_PTR_HOST。 | **代入** 无 `GDR` 时把结果池作为主机内存登记。 |
| `uint64_t* gdcSync;` | 启用同步加速时的 CPU 映射地址。 | 发送侧发布 head，接收侧发布 tail。<br>**代入** 接收器可通过已启用的同步视图让 `GPU` 观察新 `tail`。 |
| `uint64_t* gdcFlush;` | 接收方向记录可用于 GDR 可见性处理的读地址。 | **代入** 若走使用此映射的 `GDR` 可见性处理，`CPU` 先执行对应读取，随后才发布接收进度。 |
| `void* gdrDesc;` | GDRCopy 分配的描述句柄，Proxy Free 以它撤销相应映射。 | **代入** 释放接收方向的 `GDRCopy` 映射时使用自己保存的描述。 |
| `void* mhandles[NCCL_NUM_PROTOCOLS];` | 本地结果池的注册句柄。 | 接收 Proxy 注册结果池得到。除了留在接收资源中，还经 `collNetSendConnectInfo` 传给发送 Proxy。<br>**代入** `mhandles[2]` 可存结果池的登记句柄，同时交给本地发送 Proxy。 |
| `uint64_t step;` | 该 Proxy connector 的总步数进度。 | 下一 task 用于选起始 base，防止沿用已经用过的绝对 step。<br>**代入** 当旧任务把连接推进到 step=2，新任务的起点按对齐规则从该值计算。 |
| `struct reqSlot reqFifo[COLLNET_MAX_GROUPS][NCCL_STEPS];` | 接收 Proxy 实际持有的二维数组。每一项都是 `reqSlot`，按组号和循环槽查找。 | 给插件选结果位置时写此项并让发送 Proxy 读。接收侧最终将每个子任务自己的字节偏移写到各自的 `offsFifo`。<br>**代入** 本例接收 Proxy 拥有组 0、槽 2 的记录。它先填 `0x92800000`，再等发送 Proxy 清空该记录的 `recvBuff`。 |
| `int collNetRank;` | 本网络参与者在插件集合组的编号。 | Proxy Connect 从 `args->rank` 得到。GPU 选择伪 peer 时依旧用通信组的 `nRanks` 做设备连接表下标。<br>**代入** 例如当前 `rank` 在本次插件组排第 0 项，就保存 0。 |

**`struct sharedResources`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct sharedResources`（整体）** | 按网络设备保存 CollNet 插件连接的状态。多个通道若使用同一设备，可以查询这里已准备好的连接。 | `sharedListen()/sharedConnect()` 建立或取得对象，最后一个使用者离开后按引用计数释放。 [transport/coll_net.cc](../../src/transport/coll_net.cc#L875)<br>**代入** 若几个通道选中同一个插件设备，可从这份记录共享监听和已连好的插件对象。 |
| `void* collNetListenComms[MAXCHANNELS];` | 各 netDev 的插件 listen 对象，组建插件连接前用它得到并管理握手句柄。 | **代入** 建链时在设备 0 的项放监听对象，插件握手完成后按路径管理其释放。 |
| `void* collNetComms[MAXCHANNELS];` | 各 netDev 已建好的插件集合连接，其他共用的方向或通道可取同一个对象。 | **代入** 若设备 0 已建立集合连接，另一使用者可复用这个指针。 |
| `int commRefCount[NCCL_MAX_NETDEVS];` | 每个网络设备对应的连接还有几个使用者。 | 共享使用时增加，用完时减少。计数归零后才关闭相关连接。<br>**代入** 若设备 0 的连接仍有两个使用者，其计数可为 2。释放一处引用后还要保留给另一处。 |

**`struct ncclProxySharedCollNet`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclProxySharedCollNet`（整体）** | 一个 Proxy 管理的 CollNet 可复用数据池状态。主机池和显存池各有自己的基址。 | 连接第一次需要某种内存时申请，每个池都包含发送半区和接收半区，后续连接可以再次取用。 [include/proxy.h](../../src/include/proxy.h#L419)<br>**代入** 按 8 个通道示例，一个 Proxy 的一类 `CollNet` 池容纳发送半区和接收半区，可供多个连接复用。 |
| `int size;` | 一种类型的完整池的字节数。 | 取 `nChannels=8`、Simple 为 4 MiB 时，`2*8*4 MiB=64 MiB`，发和收各分 32 MiB。<br>**代入** 在 Simple 4 `MiB`、8 通道时由 2×8×4 `MiB` 得 64 `MiB`。 |
| `char* cudaBuff;` | 共享显存池的起点。 | 第一次有 GDR 的方向需要用到该池时分配并记录，已分配则取原地址。<br>**代入** 若这个 64 `MiB` 池分配在显存，基址放在这里。 |
| `char* hostBuff;` | 共享主机池的起点。 | 第一次走主机中转时分配并记录。若另一个方向也用主机池，就可使用同一块池中自己的半区。<br>**代入** 若池放在主机，例如 `0x90000000`，Proxy 从这里取同一个起点计算两半区。 |
| `struct ncclProxyArgs* proxyAppend[2*NCCL_MAX_NETDEVS];` | 每个网络设备的发送队列与接收队列的追加位置。 | 后来到的同方向任务可沿对应条目接入调度。<br>**代入** 若本机设备 0 上同时有发送和接收任务，它们按设备和方向找到各自的尾记录。 |
| `void* resources;` | 插件连接共享状态的地址。 | 通过它找到 `sharedResources`，那里面保存监听对象、已建插件连接和使用次数。<br>**代入** 例如它指向 `sharedResources`，对应设备 0 的插件连接便从那里找到。 |

**`struct ncclDirect`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclDirect`（整体）** | CollNet 通道里负责机内收发的关系记录，保存向哪些 GPU 发、从哪些 GPU 收，以及哪条边通向网络。 | 设备的 CollNet 原语查这里的 `out`、`up`、`down` 选择连接。 [include/devcomm.h](../../src/include/devcomm.h#L510)<br>**代入** 如果本机有多个负责接网络的 `GPU`，这份通道描述帮每个 `rank` 找到上行、下行以及插件连接。 |
| `int depth;` | 用于 CollNet 机内关系的深度信息。 | **代入** depth 用于描述机内路径层次。查一条实际连接时继续看上、下行 `peer` 列表。 |
| `int out;` | 通向插件网络路径的设备连接表下标。 | 网络接入的 rank 将这里设为 `nRanks`，随后查 `devPeers[nRanks].recv[0]` 或 `send[1]`。<br>**代入** 在两 `rank` 的通信组中，若本 `rank` 是 `head`，out 可为 2。设备用 `devPeers[2]` 找插件路径。 |
| `int nHeads;` | 这个 channel 在本机的网络接入 rank 数。 | GPU 算片时据此分配各 head 的工作。<br>**代入** 若本机有两个 `head`，`nHeads`=2，机内分片要考虑到这两路接入。 |
| `int headRank;` | 当前 rank 是哪个 head 的编号；非 head 走本机上行或下行的对应分支。 | **代入** 若当前 `rank` 是这些 `head` 中的第一个，`headRank` 可为 0。 |
| `int shift;` | 机内各 rank 使用的轮转偏移，用于分配发给各 head 的片。 | **代入** 若轮转位置为 1，分配本机数据片时可先从相应移动后的位置开始。 |
| `int up[NCCL_MAX_DIRECT_ARITY];` | 机内上行 peer 数组，设备原语据此寻找本机到 head 的边。 | **代入** 例如某 `rank` 的上行列表含 `rank` 0，机内上行原语用这个数字找对端连接。 |
| `int down[NCCL_MAX_DIRECT_ARITY];` | 机内下行 peer 数组，结果由 head 沿这些边分给其他 rank。 | **代入** 例如 `head` 的下行列表含 `rank` 1，结果可沿去往 `peer` 1 的接收关系分发。 |

</details>

<details>
<summary>源码查阅：按组提交与发布结果的局部变量</summary>

**CollNet 分池、拼组与发布结果用到的变量**。分清整组结果的地址、连接上的槽号和池内的槽号。

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| `int type` | 0 选发送半区，1 选接收半区。 | 算全池槽号时它乘 NCCL_STEPS 得到方向间距。 [源码](../../src/transport/coll_net.cc#L1138)<br>**代入** type=0 以池起点为发送半区基数。type=1 先跨 32 `MiB` 到接收半区。 |
| `int slot` | 该半区内部当前池步的编号。 [源码](../../src/transport/coll_net.cc#L1138) | **代入** slot=2 表示在所选半区再跨两个整步，每个整步覆盖全部通道。 |
| `int channel` | 这个池步内的起始 channel，整组接收时传 startChannel。 [源码](../../src/transport/coll_net.cc#L1138) | **代入** 若组 0 从 channel=0 开始，整组的基址选择这一步的第 0 通道位置。 |
| `int* offset` | 以字节为单位的输出位置，函数写 *offset=slotSize*globalSlot。 [源码](../../src/transport/coll_net.cc#L1138) | **代入** 调用者传本地 int 的地址，函数可把接收整组的 41,943,040 B 写到它。 |
| `int slotSize` | 一个 channel 一步预留的字节数，由 Simple 容量除以 NCCL_STEPS 得出。 [源码](../../src/transport/coll_net.cc#L1144) | **代入** Simple 每 channel 4,194,304 B，除以 8 得 524,288 B。 |
| `int globalSlot` | 一维全池编号，将方向 type、池内步号 slot、通道 channel 合成一个位置。 [源码](../../src/transport/coll_net.cc#L1149) | **代入** 接收、槽 2、通道 0 时，用 (1×8+2)×8+0 得 80，再乘 524,288 B。 |
| `int bank` | 根据 useGdr 选共享显存或共享主机内存块编号，给 map.mems[bank] 使用。 [源码](../../src/transport/coll_net.cc#L1401) | **代入** 无 `GDR` 的例子选择共享主机项，从中取 `0x90000000` 池基址。 |
| `void* sendMhandle` | 输入池的插件注册句柄，发送 Proxy 从自己注册结果中按协议取。 [源码](../../src/transport/coll_net.cc#L1910) | **代入** 提交归约时这个句柄授权后端访问 `sendAddress` 所在的发送登记区。 |
| `void* recvMhandle` | 输出池的插件注册句柄，来自本机接收 Proxy 交来的记录。 [源码](../../src/transport/coll_net.cc#L1915) | **代入** 提交归约时用接收侧给出的注册句柄，插件借此访问 `reqFifo[group][buffSlot].recvBuff` 所在结果区。 |
| `int group` | 当前子任务 s 除以每组最大子任务数得到组号，选择 reqFifo 的行。 [源码](../../src/transport/coll_net.cc#L2013) | **代入** 四个子任务在同一个示例组时，索引 s=3 仍取组 0，对应请求表第 0 行。 |
| `int buffSlot` | 从绝对步数得到的循环槽位置。本例是 2。 | 它选中请求表的第二维 `reqFifo[group][2]`，也用于每条连接的控制区数组位置。 [源码](../../src/transport/coll_net.cc#L2018)<br>**代入** 绝对步号为 2 时选列 2，整组通过 `reqFifo[0][2]` 交接。 |
| `int sharedBuffSlot` | 从本次操作自己的步数得到的池内循环位置。 | 把它传给共享池寻址。示例中 `base=0` 时与 `buffSlot` 都是 2。`base` 不是 8 的倍数时二者可能不同。 [源码](../../src/transport/coll_net.cc#L2023)<br>**代入** 池内步从任务的相对计数算，本例设为 2。连接的控制槽另用绝对步计算。 |
| `int totalSize` | 一次插件归约的整组字节数。 | 四片各 262,144 B，得 1,048,576 B。这个结果随后除以元素宽度。 [源码](../../src/transport/coll_net.cc#L2030)<br>**代入** 四个子任务各 262,144 B，传给插件的整组大小为 1,048,576 B。 |
| `int count` | 插件本次归约需要处理的元素数。 | 对 `float` 把 1,048,576 B 除以 4，给 `iallreduce` 传 262,144 个元素。 [源码](../../src/transport/coll_net.cc#L2035)<br>**代入** `float` 每个 4 B，1,048,576 B 表示归约 262,144 个元素。 |
| `char* sendAddress` | 当前组的整个输入区域首址。 | 从这一操作的共享区起点加上前面各组占用的字节数。 [源码](../../src/transport/coll_net.cc#L2042)<br>**代入** 例中池基址 `0x90000000` 加发送偏移 `0x800000`，整组输入从 `0x90800000` 开始。 |
| `int startChannel` | 接收端决定本组在该步从哪个 channel 位置开始存，组 0 对应 0。 [源码](../../src/transport/coll_net.cc#L2338) | **代入** 组 0 从 0 起，插件写入的整组连续区域从这步的第一个通道位置起算。 |
| `int offset` | 由 sharedBuffersGet() 写回的组起始字节偏移。 | 加到 localBuff 后成为 reqSlot.recvBuff。 [源码](../../src/transport/coll_net.cc#L2344)<br>**代入** 接收组 0 在槽 2 从 41,943,040 B 开始，子任务还要加自己的组内字节位置。 |
| `volatile int* offsFifo` | 这一条接收连接的设备偏移数组地址。 | Proxy 给组内第 4 片对应连接的 `offsFifo[2]` 写 42,729,472。这个数指向组内第 4 片，而共享请求的结果指针指向整组起点。 [源码](../../src/transport/coll_net.cc#L2477)<br>**代入** 组中第 4 项的本机连接将 `offsFifo[2]` 填成 41,943,040+3×262,144=42,729,472。 |
| `volatile uint64_t* recvTail` | 发布给 GPU 的可读进度地址，写偏移之后才改进度。 [源码](../../src/transport/coll_net.cc#L2485) | **代入** 接收 Proxy 先写完整的偏移，然后将 *`recvTail` 推进到 3，`GPU` 再用偏移读该片。 |

</details>

<a name="connector-fields"></a>

## 6. 公共结构体与 GPU 连接视图

每个方向的 `ncclConnector` 有三类信息。`transportComm` 是回调表，`transportResources` 是本端管理对象，`conn` 是交给设备的缓冲与进度视图。查看任一字段时，先找哪个阶段写入，再沿指针到实际的内存位置。

### 6.1 一条连接在哪里

每个 rank 有自己的 `ncclComm`，它管理本 rank 的通道。**通道**是 NCCL 在同一通信里组织一组连接和分配工作的单位。一个通道下有按对端 rank 编号的连接表。先选通道，再选对端，最后选发或收及其连接号。A 发给 B 和 B 从 A 收，分别是两边自己的记录。

~~~mermaid
flowchart TD
  C["A 的 ncclComm"] --> CH["通道 0 持有两张 peer 表"]
  T["选中的 ncclTransport"] -->|"取发送方向函数表"| F["ncclTransport.send 保存发送方向回调表"]
  CH --> H["Host 的 peers[1].send[0]"]
  CH --> D["GPU 的 devPeers[1].send[0]"]
  F -->|"保存为 transportComm"| H
  H -->|"保存 Host 管理资源"| R["transportResources 指向具体传输的资源结构"]
  H -->|"填 conn 后复制整条记录"| D
  D --> G["GPU 读取内嵌 conn：中转区和进度地址"]
~~~

图中 A 的 `peers[1].send[0]` 选择的是 B。到 B 的视角，接收来自 A，所以查 `peers[0].recv[0]`。最末尾的 0 是连接号，它选连接记录。后面的槽 2 是同一连接中循环使用的数据位置。`ncclConnect` 是建链要交换的小描述，`ncclConnector` 是本地留下来长期使用的连接记录。

**`struct ncclTransport`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclTransport`（整体）** | 一种传输方式的可选操作集合。它在 Host 侧，P2P、SHM、NET、CollNet 各有一个这样的全局对象。 | `selectTransport()` 需要为一条连接选实现时，先问这类对象的 `canConnect`，再取 `send` 或 `recv` 中适合本端方向的函数。 [include/transport.h](../../src/include/transport.h#L233)<br>**代入** 在 Host 看到 `p2pTransport` 时，可以沿它找到判断、发送准备、接收准备三个入口。 |
| `const char name[4];` | 保存名称的 4 个字符位置。比如 `"P2P"` 用前三个位置存字母，第四个存字符串结束字符。 | 传输方式定义时就填好。Host 在日志或诊断中可以用它标出所选实现。<br>**代入** `P2P` 对象的四格依次是 “P”“2”“P”和结束字符。 |
| `ncclResult_t (*canConnect)(int*, struct ncclTopoSystem* topo, struct ncclTopoGraph* graph, struct ncclPeerInfo*, struct ncclPeerInfo*);` | 存某个检查函数的地址。以 P2P 为例，指向检查两张 GPU 能否建立 P2P 连接的函数。 | Host 用本端、对端和拓扑信息调用它。函数返回的 `ncclResult_t` 说明检查本身是否成功，第一个 `int*` 的输出值才表示能不能选这个 transport。<br>**代入** 拓扑允许 A 到 B 走 `P2P` 时，检查函数把调用者提供的 ret 写成 1。 |
| `struct ncclTransportComm send;` | 内嵌一组发送方向的函数地址。比如 P2P 这里的 `setup` 是 `p2pSendSetup`。 | A 连到 B 的发送端时，Host 把 `&transport->send` 保存在 A 的 `connector->transportComm`。<br>**代入** A 准备给 B 发时，沿 `p2pTransport.send.setup` 进入 `p2pSendSetup`。 |
| `struct ncclTransportComm recv;` | 内嵌一组接收方向的函数地址。比如 P2P 这里的 `setup` 是 `p2pRecvSetup`。 | B 接 A 时选 `&transport->recv`。同一条 A→B 通信对应 A 的 send 和 B 的 recv。<br>**代入** B 准备从 A 收时，沿 `p2pTransport.recv.setup` 进入 `p2pRecvSetup`。 |

**`struct ncclChannel`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclChannel`（整体）** | 一个通信通道的执行信息。它知道有哪些相邻 rank，连接信息放在哪，本通道还有哪些工作等 GPU 执行。 | 例如 GPU 按 `blockIdx.x=0` 找设备端的 channel 0，再从该通道取 `devPeers` 找连接。 [include/devcomm.h](../../src/include/devcomm.h#L880)<br>**代入** A 的 `channels[0]` 和 `channels[1]` 都能有 `peers[1]`。每份表分别记录本通道里通向 B 的连接。 |
| `struct ncclRing ring;` | Ring 算法的相邻 rank 和环顺序。 | 设备 Ring 原语借它确定从谁收、往谁发。<br>**代入** 在 0→1→2→0 的环里，`rank` 1 这份 ring 记下 prev=0、next=2。 |
| `struct ncclTree tree;` | Tree 算法的父节点和子节点编号。 | 设备选树算法时借这些编号找收发连接。<br>**代入** 若 `rank` 1 在树里的父节点是 0、子节点是 2，`GPU` 可沿这两个方向查各自的连接。 |
| `struct ncclDirect collTree;` | CollNet 的机内收发关系及连接网络的一端。 | 网络接入 rank 用 `collTree.out` 找 `devPeers[nRanks]`。<br>**代入** 若 `rank` 1 是本机负责接网络的一端，`collTree.out` 可取 `nRanks`。 |
| `int id;` | 通道号，例如 0。 | Host 建链以它定位到当前通道，也用它设置连接位图中的对应位。<br>**代入** `channels[0].id` 为 0 时，Proxy 参数里的 `channelId` 也可取 0，以便定位同一条通道。 |
| `struct ncclPeer* peers;` | Host 连接表的首地址，表中有 `nRanks+1` 项。 | 在 A 的通道 0，`peers[1].send[0]` 用于发往 B。Host 在这项中填 `conn`。<br>**代入** `nRanks`=2 时 `peers[1]` 代表真实 `rank` 1，`peers[2]` 是额外项。再访问 .`send[0]` 才选定方向和连接号。 |
| `struct ncclPeer* devPeers;` | GPU 连接表的首地址，同样有 `nRanks+1` 项。 | 建链将已填写的 Host 项复制到同一位置。GPU 从 `devPeers[1].send[0].conn` 找到可读写的缓冲地址和进度地址。<br>**代入** B 的 `devPeers[0].recv[0].conn` 是 B 的 `GPU` 查找 A→B 接收地址的入口。它和 Host 的 `peers[0]` 使用同一 `rank` 编号。 |
| `struct ncclWork* workFifo;` | Host 准备工作描述时使用的队列地址。队列中的一项是 `ncclWork`。 | 应用每次调用集合通信时可向这里登记 GPU 要做什么，包括用户的输入、输出和数量。<br>**代入** Host 把一项工作写到 `workFifo` 中的某格。该格记录用户地址和元素数，搬运用的数据仍从这些地址读取。 |
| `int workCount;` | 本轮要提交的工作项数，由 Host 追加工作时维护。 | **代入** 本通道本轮加入两项工作后 `workCount`=2，用它确定这批涉及几格。 |
| `size_t totalSize;` | Host 累计该通道本轮待处理的数据量，用于安排工作。 | **代入** 若本轮在空通道上累计安排了两项各 1,024 B 的工作，`totalSize` 是 2,048 B。 |
| `uint64_t workFifoTail;` | Host 处理到的工作队列写入位置。 | 需要提交下一项工作时，按队列长度选一个数组下标再写入。<br>**代入** 若写序号已经走过一整圈，下一次仍用当前写序号对队列深度取余来找槽。 |
| `uint16_t index;` | GPU 的工作队列读取位置。 | kernel 依次取工作项时更新。协议槽位置由连接的 `step` 单独计算。<br>**代入** 若 `GPU` 从队列第 3 格开始读，index 先为 3。它按工作项的后续标记决定读下一格还是结束本批。 |
| `struct ncclWork* workFifoGdr;` | 启用 GDRCopy 后得到的 CPU 地址，用它把工作描述写进相应显存。 | **代入** 若启用相应分配，Host 可通过 `workFifoGdr` 写 `GPU` 可见的工作格。 |
| `struct ncclWork* workFifoDev;` | 设备 kernel 访问工作队列的地址。 | GPU 从这个视图读取待执行的工作项。连接地址则从 `devPeers` 查询。<br>**代入** B 的 kernel 从 `workFifoDev` 指向的队列读出 `count`=1024。这个指针属于工作描述队列。 |
| `void* gdrMemDesc;` | GDRCopy 工作队列的分配描述。 | 写工作和释放相关分配会使用它。<br>**代入** 若工作队列走 `GDRCopy` 分配，这个描述随分配保留，释放时交还对应接口。 |
| `int data[0x80];` | 整个 union 的占位视图，用 0x80 个 int 固定通道结构的大小。 | **代入** 在 `sizeof(int)`=4 的构建上，`0x80` 个 int 提供 512 B 的 union 布局视图。 |

**`struct ncclPeer`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclPeer`（整体）** | 当前通道视角下的一个对端。比如 A 的 `peers[1]` 是它在当前通道上对 rank 1 的全部方向连接。 | 先按对端 rank 找这条记录，再根据自己是发还是收取数组，由 `connIndex` 选数组下标。 [include/devcomm.h](../../src/include/devcomm.h#L555)<br>**代入** 在 A 的 channel 0，`peers[1]` 只定位“对端是 B”。点开它的两个方向后才能分辨发送和接收。 |
| `struct ncclConnector send[NCCL_MAX_CONNS];` | 本 rank 向这个 peer 发数据的连接数组，`NCCL_MAX_CONNS=2`。 | 普通示例用 `send[0]`，CollNet 网络端点使用 `send[1]`。两项都属于发送方向。<br>**代入** A 的 `peers[1].send[0]` 对应 B 的 `peers[0].recv[0]`。两个下标 0 都是连接编号。 |
| `struct ncclConnector recv[NCCL_MAX_CONNS];` | 本 rank 从这个 peer 收数据的连接数组，`NCCL_MAX_CONNS=2`。 | B 从 A 接收时取 B 的 `peers[0].recv[0]`，GPU 查设备表中的同一个下标。<br>**代入** A 的 `peers[1].recv[0]` 对应 B 的 `peers[0].send[0]`，数据方向是 B→A。 |

**`struct ncclConnector`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclConnector`（整体）** | 一个 rank 在一个通道上，到一个对端、一个方向的一条连接。例如 A 发给 B 的 Host 条目是 `channels[0].peers[1].send[0]`。 | Host 通过它找到资源和建链函数，再把其中供 GPU 收发用的 `conn` 随整条记录复制到 `devPeers` 的对应位置。 [include/devcomm.h](../../src/include/devcomm.h#L397)<br>**代入** A 的 `peers[1].send[0]` 把两套信息放到一起。Host 负责打开连接，`GPU` 用其中的 `conn` 找数据和通知。 |
| `int connected;` | 一个整数标志。0 表示这条连接还需建立，1 表示建链标记已完成。 | Host 连接成功后写 1。下一次处理连接列表时据此跳过该项。<br>**代入** A→B 建好后 A 这个条目的 connected=1，后续建链遍历可以跳过它。 |
| `struct ncclProxyConnector proxyConn;` | 用于联系 CPU Proxy 的信息，例如负责本连接的 Proxy rank 和它返回的连接标识。 | Host 把它交给 `ncclProxyCall()`，让请求回到正确的 Proxy 资源。<br>**代入** 若 A 的 `P2P` 内存由其他 `rank` 的 Proxy 申请，后续请求沿这项记下的 Proxy 连接发给那个 `rank`。 |
| `struct ncclTransportComm* transportComm;` | 指向已选的那套方向函数。例如 A 的 P2P 发送连接指向 `&p2pTransport.send`。 | `selectTransport()` 先写入，后续从这里找到本端具体要执行的 `setup/connect/free`。<br>**代入** 选中 `P2P` 发送时，这里指向 `p2pTransport.send`，清理也从这张函数表找 free。 |
| `void* transportResources;` | 保存本端资源对象的地址，通用类型是 `void*`。例如 P2P 发送端实际放的是 `p2pSendResources*`。 | `p2pSendSetup()` 放入，`p2pSendConnect()` 和释放函数转回同一个具体类型，从中取显存地址或 IPC 映射地址。<br>**代入** A 的 `P2P` 发送条目可存一个 `p2pSendResources` 的地址，里面登记 A 分到的显存和打开的映射。 |
| `struct ncclConnInfo conn;` | 保存 GPU 将要使用的协议区基址、进度地址和连接步数。这个成员直接装在 connector 里。 | Host Connect 填好地址，GPU 的 `loadRecvConn()/loadSendConn()` 从设备表取它，`waitPeer()` 用它找槽。<br>**代入** A 的 `P2P` Write 连接可让 `conn.buffs[2]` 指向 B 的 Simple 区，`GPU` 复制到这项后按协议取址。 |
| `struct ncclComm *comm;` | 指向这一条连接所在的 Host 通信组。 | 建立连接时可从 `comm` 取到 `buffSizes[p]`，知道划分 LL、LL128、Simple 三段时各跳多少字节。<br>**代入** A 的连接保存 A 所在通信组的地址。清理时仍可沿 comm 取得这个连接所属的上下文。 |

**`struct ncclConnect`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclConnect`（整体）** | 一条建链消息的固定大小容器。两端把能让对方打开资源的信息填进去。 | 双方交换该记录后，接收方的 `connect()` 才知道要开哪个显存句柄或共享内存文件。 [include/transport.h](../../src/include/transport.h#L119)<br>**代入** A 向 B 发建链消息时，把能打开本端内存的描述放在一个 `ncclConnect` 里。 |
| `char data[CONNECT_SIZE];` | `CONNECT_SIZE=128` 个字节。P2P 可在这里放分配 rank、Read 标志和显存句柄，SHM 可放文件名后缀和大小。 | `setup()` 按自己对应的小结构写入。对端 `connect()` 按同一种小结构取回字段。真正的数据仍在之前申请的缓冲区中。<br>**代入** `SHM` 中 A 可以把后缀 “a12345” 和 4,096 B 长度编码进这 128 字节。B 取出后才能打开对应文件。 |

<a name="peer-array-example"></a>

#### 四个 rank、两条通道时，`peers[]` 每一项都装什么

**`peers[]` 是当前 rank 在当前通道里的连接表。** `peers[r]` 的下标 `r` 就是对端 rank 编号。该项本身是一个 `struct ncclPeer`，里面按发送和接收分别存 `ncclConnector`。每个方向各有 `NCCL_MAX_CONNS=2` 个位置。一个 `ncclConnector` 里有建链状态 `connected`、Host 用的传输资源，还有 GPU 收发所需的 `conn`。实际数据位于 `conn` 中的指针所指向的缓冲区。

`initChannel()` 给**每个通道**各申请一张 Host 表 `peers` 和一张 GPU 表 `devPeers`，两张表都包含 `comm->nRanks + 1` 个 `ncclPeer`。以 `nRanks=4` 为例，每张表有 5 项，每项有 2 个发送和 2 个接收位置，合计预留 20 个 `ncclConnector` 位置。某个位置何时变成一条可用连接，要看通道的算法需要与 `connected`。真实 rank 编号为 0 到 3，额外的下标 4 留给 CollNet 的网络入口。源码：[两张表的分配](../../src/channel.cc#L79) · [每项的 send/recv 声明](../../src/include/devcomm.h#L545) · [CollNet 选择额外项](../../src/transport.cc#L727)。

**先只看 A 自己的两张 Host 表。** 假设 A、B、C、D 分别是 rank 0、1、2、3。通道 0 的 Ring 是 **A → B → C → D → A**，通道 1 是 **A → C → D → B → A**。每条箭头表示 Ring 在这个通道上从哪个 rank 向哪个 rank 发。两条 Ring 的顺序是为说明下标而给定的例子。表格只列这两条 Ring 要用的普通连接，Ring 使用 `connIndex=0`。

| A 要查哪个下标 | 这项代表谁 | A 的通道 0 首先建立哪个方向 | A 的通道 1 首先建立哪个方向 |
| --- | --- | --- | --- |
| `peers[0]` | A 自己 | 自身预留项，Ring 选邻居 | 自身预留项，Ring 选邻居 |
| `peers[1]` | B | `send[0]`，A 的下一跳是 B | `recv[0]`，A 的上一跳是 B |
| `peers[2]` | C | rank 2 的预留项 | `send[0]`，A 的下一跳是 C |
| `peers[3]` | D | `recv[0]`，A 的上一跳是 D | rank 3 的预留项 |
| `peers[4]` | CollNet 网络入口 | 额外预留项 | 额外预留项 |

A 的通道 0 虽然给 C 留了 `peers[2]`，Ring 此处只建立向 B 发、从 D 收的两个方向。等其他算法或后续工作需要另一个方向时，可以直接按 rank 找到对应位置。这样读一行代码时，只要确定它属于谁、哪个通道、对端是谁，数组下标就能直接代入。比如 A 的 `channels[1].peers[1].recv[0]` 表示“**A 在通道 1 从 B 接收**”，与通道 0 的 `channels[0].peers[1].send[0]` 是不同连接。

**再把通道 0 的 A → B 拿出来，看两端各查哪一项。**

~~~mermaid
flowchart TD
  R["通道 0 的一条 Ring 边 · A 发给 B"] -->|"A 取 ring.next = 1"| AH["A 的 Host · channels[0].peers[1].send[0]"]
  R -->|"B 取 ring.prev = 0"| BH["B 的 Host · channels[0].peers[0].recv[0]"]
  AH -->|"填好 conn，复制该 connector"| AD["A 的 GPU · devPeers[1].send[0].conn"]
  BH -->|"填好 conn，复制该 connector"| BD["B 的 GPU · devPeers[0].recv[0].conn"]
  AD -->|"若为 P2P Write，A 用此基址算写入地址"| M["同一 B 显存上的 Simple 槽"]
  BD -->|"B 用自身视图算读取地址"| M
~~~

1. **先按邻居登记建链需求。** `initTransportsRank()` 把该通道的 `ring.prev` 作为接收 peer，把 `ring.next` 作为发送 peer，传给 `ncclTransportP2pConnect(..., 0)`。该函数在相应的 `connectRecv[peer]` 或 `connectSend[peer]` 位图中标记此通道，实际建链由后续 `ncclTransportP2pSetup()` 完成。
2. **选中各自 Host 表项，再更新该项。** A 用 `peer=1` 找 `peers[1].send[0]`。B 用 `peer=0` 找 `peers[0].recv[0]`。`selectTransport()` 将选中的方向函数表写入该项。Connect 填好中转地址与进度指针后，建链代码置 `connected=1`，再把整个 `ncclConnector` 复制到同一通道的设备表对应位置。
3. **GPU 按相同下标取已建好的连接。** Simple 的原语构造根据当前线程的收发角色，从 `recvPeers[]` 或 `sendPeers[]` 得到 `peer`，将 `&ncclShmem.channel.devPeers[peer]` 交给 `loadRecvConn()/loadSendConn()`。随后原语才取该方向的 `conn`，选协议缓冲区并计算本次的槽。
4. **最后才选数据槽。** 若这条边走 P2P Write + Simple，两端的 `conn.buffs[NCCL_PROTO_SIMPLE]` 都指向 B 的 Simple 协议区。第 2 步用槽 `2 % 8 = 2`，在本章默认算例中加 `2 × 524,288 = 1,048,576 B` 即找到本片。`peers[1]` 的 1 选 rank，`send[0]` 的 0 选连接，槽 2 选的是这条连接的数据位置。三个下标分别在不同层生效。

源码：[Ring 传入上一跳和下一跳](../../src/init.cc#L2041) · [登记通道建链位图](../../src/transport.cc#L196) · [按 peer 和方向取得 connector](../../src/transport.cc#L99) · [复制 Host 条目到 GPU](../../src/transport.cc#L511) · [Simple 设备端按 peer 取连接](../../src/collectives/device/prims_simple.h#L1307)。

读到 `comm->peerInfo[r]` 时，可以用它与这张表对照。`peerInfo[r]` 放的是 rank r 的主机、进程、GPU 等身份信息，供 `canConnect()` 做路径选择。`channels[c].peers[r]` 放的是本 rank 在通道 c 上和 rank r 的具体收发连接。同一个 B 在通道 0 和通道 1 都用下标 1，但两条通道各自保存连接状态与缓冲区指针。源码：[收集各 rank 的身份信息](../../src/init.cc#L1588) · [选择时同时用身份与连接条目](../../src/transport.cc#L99)。

<a name="connector-worked-example"></a>

#### 例子 · A 的 Host 怎样把一条空连接变成可用的发送连接

接上面通道 0 的 A→B。给定 A、B 同进程且当前拓扑允许 P2P Write。A 自己的 `ncclComm` 持有通道 0 和 1。通道 0 内 `ncclChannel.ring.next=1`，所以目标条目是 A 的 `channels[0].peers[1].send[0]`。

| 执行到哪一步 | 这一刻具体存在哪里 | 下一句拿来做什么 |
| --- | --- | --- |
| ① 找到 B，准备判断路径 | `ncclPeerInfo *peerInfo = comm->peerInfo+1` 指向 B 的身份记录，例如 B 和 A 的 `hostHash`、`pidHash` 一致 | `selectTransport()` 将两端身份与拓扑传给 `p2pTransport.canConnect`。`ncclPeerInfo` 给出 rank 的环境属性，`ncclPeer` 中的发送条目保留这次选出的连接状态 |
| ② 选择发送函数表 | 选中的 `ncclTransport` 是 `p2pTransport`。它的 `struct ncclTransportComm send;` 里，`setup` 指向 `p2pSendSetup`，`connect` 指向 `p2pSendConnect` | 向这条 `ncclConnector` 写 `transportComm = &p2pTransport.send`，后续经这个指针调用实际实现 |
| ③ 申请 A 的发送块 | `p2pSendSetup()` 把自己创建的 `p2pSendResources*` 存入 Host 的 `void* transportResources;`。里面的 `devMem` 是申请结果在 A 进程中的地址 | `p2pSendConnect()` 会取回该结构，从这块发送头得到 A 的 `head` 地址 |
| ④ 把分配请求交给 Proxy | Host 的 `struct ncclProxyConnector proxyConn;` 记录要联系的 Proxy rank 和返回的 `connection`。正常本地分配时，此处的 A Proxy rank 为 0 | 请求按此找到 Proxy 侧的 `struct ncclProxyConnection`。这里另一份 `transportResources` 保留原始显存分配地址，供 `p2pProxyFree()` 释放 |
| ⑤ 交换描述并填设备连接 | `ncclConnect.data[]` 里的 `p2pConnectInfo` 被发送给对端。A 同时取得 B 的描述，打开 B 的接收块后填自己的 `conn.buffs`、`conn.head` 和 `conn.tail` | `connected` 置 1，把整个条目复制到 `devPeers[1].send[0]`。此后 GPU 根据 `conn` 直接找已经准备好的地址 |

读到两个 `transportResources` 时，先看外层指针。`send->transportResources` 跟着 A 的 Host connector，指向管理记录。`connection->transportResources` 跟着响应请求的 Proxy 连接，在这个 P2P 例子里保存原始分配的显存首地址。源码：[按 rank 取得身份与连接](../../src/transport.cc#L99) · [P2P 发送回调表](../../src/transport/p2p.cc#L1017) · [保存发送资源及调用 Proxy](../../src/transport/p2p.cc#L513) · [Proxy 保存原始分配](../../src/transport/p2p.cc#L961) · [发布已建条目](../../src/transport.cc#L511)。

<a name="setup-argument-fields"></a>

<details>
<summary>深入查阅：函数表、Host 通信组及选择连接用到的参数</summary>

**`struct ncclTransportComm`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclTransportComm`（整体）** | 同一种传输、同一个方向的一组函数指针。P2P 的发送方向和接收方向各有自己的一组。 | `selectTransport()` 选好这一组以后，建链、释放或 Proxy 服务可以从同一个地方找到实际实现。 [include/transport.h](../../src/include/transport.h#L140)<br>**代入** `p2pTransport.send` 这张表只对应 `P2P` 发送方向，A 与 B 的发送条目都可复用它。 |
| `ncclResult_t (*setup)(struct ncclComm* comm, struct ncclTopoGraph* graph, struct ncclPeerInfo*, struct ncclPeerInfo*, struct ncclConnect*, struct ncclConnector*, int channelId, int connIndex);` | 准备本端资源用的函数地址。比如 P2P 发送侧用它算 `sendSize` 并请 Proxy 申请显存。 | Host 先调它。本端资源地址留在 `transportResources`，需要让对端知道的信息写到 `ncclConnect`。<br>**代入** `P2P` Write 的 A 调用 setup，申请发送控制内存并公开本端连接信息。 |
| `ncclResult_t (*connect)(struct ncclComm* comm, struct ncclConnect*, int nranks, int rank, struct ncclConnector*);` | 收到对端信息后完成本端接线用的函数地址。 | 例如 P2P 的 A 用收到的 B 显存描述打开映射，再把 B 的协议区地址和同步字段地址装进 A 的 `conn`。<br>**代入** A 拿到 B 的记录后才调用发送 connect，把 B 的协议区接到本端 `conn.buffs`。 |
| `ncclResult_t (*free)(struct ncclConnector*);` | 释放本端传输资源的函数地址。 | 退出通信或回收连接时调用。P2P 在这里关本进程曾打开的 IPC 映射，原始显存由分配它的 Proxy 释放。<br>**代入** A 清理发送条目时按这张表调用释放函数，把本端记录的 `IPC` 映射关掉。 |
| `ncclResult_t (*proxySharedInit)(struct ncclProxyConnection* connection, struct ncclComm* comm, int nChannels);` | 可选的共享资源预初始化函数地址。 | 需要预建共享池的路径可以依据 `nChannels` 留好通道使用的空间。<br>**代入** 若 `NET` 使用共享池，Proxy 可按指定 `nChannels` 预备本地发送池。 |
| `ncclResult_t (*proxySetup)(struct ncclProxyConnection* connection, struct ncclComm* comm, void* reqBuff, int reqSize, void* respBuff, int respSize, int* done);` | Proxy 收到本端的初步资源请求时调用的函数地址。 | 从 `reqBuff` 读参数，必要时将结果写到 `respBuff`。例如 P2P 的请求里是一个 `int` 大小，回复里是显存基址和 IPC 句柄。<br>**代入** `P2P` Write 的 A 发送请求数据是一个 2,097,152 B 的申请长度，Proxy 回填一个 `ncclP2pBuff`。 |
| `ncclResult_t (*proxyConnect)(struct ncclProxyConnection* connection, struct ncclComm* comm, void* reqBuff, int reqSize, void* respBuff, int respSize, int* done);` | 需要 Proxy 完成实际后端建链时调用的函数地址。 | 例如 NET 接收端在这里接受网络连接、准备本地缓冲并注册内存，把地址布局返回给 Host 的 `recvConnect()`。<br>**代入** `NET` 的 setup 可以先取得监听句柄，随后由 connect 按对端句柄真正建立网络连接。 |
| `ncclResult_t (*proxyFree)(struct ncclProxyConnection* connection, struct ncclComm* comm);` | Proxy 释放自己管理的分配、连接或注册记录的函数地址。 | 释放的是 Proxy 手上的资源，比如注册句柄或显存所有方的原始分配。<br>**代入** `NET` 的网络数据区登记了注册句柄时，清理会用它撤销登记。 |
| `ncclResult_t (*proxyProgress)(struct ncclComm* comm, struct ncclProxyArgs*);` | 通信运行期间推进请求的函数地址。这里推进的意思是检查上一步完成了没有、哪些槽可以提交下一步。 | NET/CollNet 的 CPU Proxy 反复调它处理请求。P2P 的这一项为空，实际数据由 GPU 原语搬运。<br>**代入** `NET` 发送 Proxy 看到 `sizesFifo[2]` 已从 -1 变为 1,024 后，可以为该片提交发送。 |

**`struct ncclProxyConnector`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclProxyConnector`（整体）** | Host 用来联系一条 Proxy 连接的小记录。CPU Proxy 是代表 GPU 调后端或轮询请求的 CPU 线程。 | Host 发 Setup、Connect 等消息时传它。Proxy 侧另有 `ncclProxyConnection` 保存自己的对象和资源。 [include/devcomm.h](../../src/include/devcomm.h#L369)<br>**代入** A 的 `NET` 连接通过这个小对象记住由哪个 Proxy 承办、到哪里提交后续工作。 |
| `int rank;` | 负责这个请求的 Proxy 属于哪个 rank。 | 用于定位服务端。P2P 如果指定中间 GPU 分配显存，可能会把请求发往那个 rank 的 Proxy。<br>**代入** 若 A 选 A 自己的 Proxy，`rank`=0。若拓扑选代理 `rank` 2，此处才记 2。 |
| `int localRank;` | Proxy 在本机内的 rank 编号。跨整个 communicator 的 rank 可能更大。 | `ncclProxyConnect()` 由拓扑查出并填入，随后按它索引本机 Proxy 的 socket 或共享任务记录。<br>**代入** 若 Proxy `rank` 2 在它所在机器上排第 0 个，其 `localRank` 可为 0。 |
| `struct ncclProxyConnection* connection;` | Proxy 返回的一条连接标识，值是服务端对象的地址。 | Host 将这个值再发给 Proxy，让服务端查到同一条连接。跨进程时由持有该对象的 Proxy 使用这个地址。<br>**代入** Host 以后为该条目提交请求时沿 connection 定位已建立的服务端连接。 |
| `struct ncclComm* comm;` | 指向发起请求的本地 Host 通信组。 | 通过它找到这个通信组对应的 Proxy 状态与连接信息。<br>**代入** A 这项可留有 Proxy 服务连接相关的 comm 地址，属于 Proxy 管理使用的对象。 |

**`struct ncclPeerInfo`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclPeerInfo`（整体）** | 一个 rank 的设备编号和运行环境信息。Host 交换它，是为了在真正分配前先知道两端在哪里。 | `canConnect()` 比较两端记录，例如 SHM 需要检查主机和共享内存设备是否匹配。 [include/transport.h](../../src/include/transport.h#L67)<br>**代入** `comm->peerInfo[1]` 可以一次查到 B 的设备号、进程身份和 `PCI` 标识，建链选择用这些信息。 |
| `int rank;` | 通信组里的编号。例子里 A 是 0，B 是 1。 | 用它索引 peer 记录及发送、接收连接。<br>**代入** B 的全局编号为 1 时，从 `peerInfo[1]` 读出的 `rank` 也是 1。 |
| `int cudaDev;` | 当前进程所见的 CUDA 设备号。CUDA 调用使用这种编号。 | 建立同机 GPU 访问或选择实际设备时用它。一个进程可以只看到设备 0，该进程的 NCCL rank 仍可能是 1。<br>**代入** B 可能是本进程能见的 `CUDA` 设备 0，仍然可以是通信组 `rank` 1。 |
| `int netDev;` | 端点记录中的网络设备编号字段。 | 建立某条 NET 连接时还会通过拓扑选择网卡，最终选择写入该连接自己的 `setupReq.netDev`。<br>**代入** 如果初始化探测到本端网络设备索引 0，条目可记该编号，`NET` setup 还会按通道和拓扑选实际 `netDev`。 |
| `int gdrSupport;` | 标记这个 GPU 支持不支持 GPUDirect RDMA。GPUDirect RDMA 允许支持的网卡访问显存数据。 | 拓扑会结合它和 GPU 到网卡的路径判断该连接能不能把网络中转区放显存。<br>**代入** 若 B 支持 `GPU` 直接参与网络数据访问，此字段可为真，最终每个方向仍要做拓扑检查。 |
| `uint64_t hostHash;` | 一个代表主机的数字。 | P2P、SHM 建链先看两边是否在同一台主机。<br>**代入** 同机例子中 A、B 的 `hostHash` 相同。两端先借此判断能否尝试同机路径。 |
| `uint64_t pidHash;` | 一个代表进程的数字。 | P2P 映射判断是否需要打开 IPC 句柄时会比较两端进程。NET 也据此判断客户端和 Proxy 的地址能否直接共用。<br>**代入** 同机两个进程的 A、B 可有不同 `pidHash`，`P2P` 需要交换 `IPC` 句柄。 |
| `dev_t shmDev;` | `/dev/shm` 所在的设备标识。 | 同机的两个进程还要检查这一项，SHM 才能确认能打开对方创建的共享段。<br>**代入** 若两个进程看到的共享文件系统设备号不同，`SHM` 的可达性检查会失败。 |
| `int64_t busId;` | 标识 GPU 在 PCI 拓扑中的位置。 | NCCL 用它查两块 GPU 之间的路径，再判断 P2P 是否适用。<br>**代入** 若 `CUDA` 设备的 `PCI` 标识是 0000:81:00.0，初始化会把该标识转换成内部 `busId` 用于查拓扑设备。 |
| `struct ncclComm* comm;` | 本 rank 的 Host 通信组对象地址。 | 同进程初始化路径可以按这个地址找到本进程已有的通信组对象。<br>**代入** A 和 B 同进程时，可用 B 条目里的 comm 找 B 的通信组对象。 |
| `int cudaCompCap;` | GPU 计算能力的数值编码。 | 拓扑规则与算法能力判断可用这个值，例如 P2P Read 的默认选择条件之一。<br>**代入** 能力值用于筛选 `GPU` 相关路径。填写的是设备能力值，和 `rank` 或 `netDev` 编号是不同来源。 |

**本章用到的 Host ncclComm 成员**。通信组保存整套通道和协议大小。一个 connector 只保存其中一条连接。

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| `struct ncclChannel channels[MAXCHANNELS]` | Host 通道数组。 | 先选 channelId，才去其中的 peers 找连接。 [源码](../../src/include/comm.h#L293)<br>**代入** A 的 `channels[0]` 给出第 0 条通道上的 peers 和工作队列。 |
| `struct ncclPeerInfo* peerInfo` | 按 rank 索引的端点信息数组，提供建链所需的进程及拓扑身份。 [源码](../../src/include/comm.h#L298) | **代入** A 的 `peerInfo[1]` 给出 B 的主机、进程和设备身份，供建链选择。 |
| `struct ncclTopoSystem* topo` | Host 持有的拓扑描述。 | P2P 检查 GPU 可达，NET 通过相关拓扑接口选网卡或 Proxy。 [源码](../../src/include/comm.h#L302)<br>**代入** 选择 `P2P` 或 `NET` 时查这一份 topo，获得设备之间的通路信息。 |
| `int rank` | 本地 rank 编号，和 CUDA 设备序号分别保存。 [源码](../../src/include/comm.h#L325) | **代入** 从 A 的 comm 读 `rank`=0，从 B 的 comm 读 `rank`=1。 |
| `int nRanks` | 整个通信组有多少 rank。 | 分配连接表时额外为 CollNet 网络端点保留 peers[nRanks]。 [源码](../../src/include/comm.h#L329)<br>**代入** A、B 两个端点时，各自的 `comm->nRanks` 都为 2。 |
| `int nChannels` | 用于集合算法的通道数。 | CollNet 共享池两半都按这个数分配空间。 [源码](../../src/include/comm.h#L441)<br>**代入** 若集合工作可用 4 条通道，调度可在其中给本次操作选用 1 条或多条。 |
| `int p2pnChannels` | Send/Recv 调度的通道数。 | NET 的共享池路径用这个量计算容量。 [源码](../../src/include/comm.h#L446)<br>**代入** 若点对点工作有 8 条调度通道，`ncclSend` 的通道选择从该范围取。 |
| `int buffSizes[NCCL_NUM_PROTOCOLS]` | Host 每个协议的数据区字节数。 | 由 computeBuffSizes() 写，之后 P2P、SHM、NET、CollNet 按各自规则使用。 [源码](../../src/include/comm.h#L460)<br>**代入** `buffSizes[NCCL_PROTO_SIMPLE]`=4,194,304 时，除以 8 得单步 524,288 B。 |
| `struct ncclDevComm * devComm` | 设备通信组对象的地址，启动 kernel 时用到。 [源码](../../src/include/comm.h#L506) | **代入** 启动 B 的 kernel 时传入 B 的 `devComm`，kernel 才能找到 B 的设备通道。 |
| `struct ncclDevComm hostDevComm` | Host 上保存的设备描述副本。 | 先在这里写 buffSizes 等，发布时复制到 GPU 可读的描述。 [源码](../../src/include/comm.h#L511)<br>**代入** Host 先在自己的副本填 `rank`=1、`nRanks`=2 等值，再将设备描述复制到 `devComm`。 |
| `struct ncclProxyState proxyState` | Host 持有的 Proxy 状态，连接管理和后台收发进度都从它进入。 [源码](../../src/include/comm.h#L574) | **代入** A 的 `NET` 任务交给这个状态所管理的后台推进器，后者可以访问共享池。 |

**从 Proxy 状态找到实际共享池**。下面几个成员说明 comm->proxyState.progressState 后面接的是哪一种资源。

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| `struct ncclProxyProgressState progressState` | Proxy 数据推进状态，保存活动任务和共享资源。 [源码](../../src/include/proxy.h#L583) | **代入** 从 A 的 `proxyState.progressState` 可以找到 A 所在机器的共享 `NET` 池和还在推进的工作。 |
| `struct ncclProxyPeer** localPeers` | 按本地 rank 保存的指针数组，NET 使用其中发送或接收的池。 [源码](../../src/include/proxy.h#L511) | **代入** `localPeers[0]` 代表编号为 0 的本地 `rank`。例如取其中的 send 池为它的共享发送条目找地址。 |
| `struct ncclProxySharedCollNet collNet` | CollNet 的共享状态，直接内嵌在 progressState 中。 [源码](../../src/include/proxy.h#L519) | **代入** `CollNet` 用这一项记机内多个通道共用的显存或 Host 池，通道创建连接时可共同引用。 |
| `struct ncclProxyArgs* active` | 当前待推进的 Proxy 工作链表头。 [源码](../../src/include/proxy.h#L523) | **代入** 例如 active 首项是 A→B 的发送工作，Proxy 继续遍历 next 查其它工作。 |

**`selectTransport()` 怎样选到某个 connector**。例子中两端的 `channelId=0`、`connIndex=0`。A 的 `peer=1`，得到 `peers[1].send[0]`；B 的 `peer=0`，得到 `peers[0].recv[0]`。前者用发送模板参数 `type=1`，后者用接收模板参数 `type=0`。普通连接最后在设备表保留同样的下标。

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| `int type` | 函数模板参数，1 取发送，0 取接收。 [源码](../../src/transport.cc#L94) | **代入** 选 A 的发送端时实例化 type=1，选 B 的接收端时用 type=0。 |
| `struct ncclComm* comm` | 当前 rank 的 Host 通信组，里面有各 channel 和 peerInfo。 [源码](../../src/transport.cc#L99) | **代入** A 在自己的 comm 上取 `channels[0]`，同样的索引在 B 的 comm 上指向另一份表。 |
| `struct ncclTopoGraph* graph` | 这次为哪种拓扑图建链。 | NET 用它区分 graph 建链和可选共享池的 Send/Recv 路径。 [源码](../../src/transport.cc#L99)<br>**代入** 为 Ring 建链时可传 Ring 的图，拓扑函数据此选择相应路径。 |
| `struct ncclConnect* connect` | 传给 setup 的交换记录地址，本端准备后发给对端。 [源码](../../src/transport.cc#L99) | **代入** A 的 setup 在这条记录写出自己的可打开资源，交换后 B 的 connect 才读它。 |
| `int channelId` | 通道编号。 | 先用它从 channels 找当前通道，再改其中的 peer。 [源码](../../src/transport.cc#L99)<br>**代入** `channelId`=0 只选择通信通道，不代表对端 `rank`。 |
| `int peer` | 对端 NCCL rank，当作 peers 与 peerInfo 的数组下标。 [源码](../../src/transport.cc#L99) | **代入** 在 A，`peer`=1 会同时选 `peerInfo[1]` 和 `channels[0].peers[1]`。 |
| `int connIndex` | 这个方向的连接条目下标，例如 send[0]。 | 运行时的中转槽由 step 另算。 [源码](../../src/transport.cc#L99)<br>**代入** `connIndex`=0 从该 `peer` 对应方向的两个位置中取第 0 项。 |
| `int* transportType` | 可选输出地址。 | 成功时将所选 transport 的整数编号写给调用者。 [源码](../../src/transport.cc#L99)<br>**代入** 若调用者提供输出指针并选中 `P2P`，返回位置记录 `TRANSPORT_P2P`。 |
| `struct ncclPeerInfo* myInfo` | 指向本 rank 的端点信息，canConnect() 用它判断本端条件。 [源码](../../src/transport.cc#L104) | **代入** A 上 `myInfo` 是 `&comm->peerInfo[0]`。 |
| `struct ncclPeerInfo* peerInfo` | 指向对端端点信息，与本端一起传给 canConnect()。 [源码](../../src/transport.cc#L109) | **代入** A 上 `peerInfo` 是 `&comm->peerInfo[1]`，同一个 `rank` 数字也用于定位连接表项。 |
| `struct ncclConnector* connector` | 从 Host peers[peer].send 或 recv 找出的连接表项，后续把选中的回调和资源挂在这里。 [源码](../../src/transport.cc#L115) | **代入** 在 A、发送、`channelId`=0、`peer`=1、`connIndex`=0 时它指向 `&comm->channels[0].peers[1].send[0]`。 |
| `struct ncclTransport * transport` | 当前正在尝试的传输类型，遍历 ncclTransports[] 时会改变。 [源码](../../src/transport.cc#L126) | **代入** 若 `P2P` 可以连接，当前 transport 指向 `p2pTransport`，循环在它返回可用时找到答案。 |
| `struct ncclTransportComm* transportComm` | 当前方式指定方向的函数表，成功后保存到 connector->transportComm。 [源码](../../src/transport.cc#L131) | **代入** 确认 `NET` 接收时指向 `netTransport.recv`。后续准备和清理保持使用这张表。 |
| `int ret` | 先设 0，再由 canConnect(&ret, ...) 写可用性结果。 | 非零才会调用这张表的 setup。 [源码](../../src/transport.cc#L136)<br>**代入** 检查 `P2P` 后若 ret=0 会继续试 `SHM`。某项写成 1 后才给 connector 安装那项的函数表。 |

**`ncclTransportP2pSetup()` 怎样挑通道并提交连接记录。**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| `uint32_t sendMask` | 取自 `comm->connectSend[sendPeer]`。 | 第 0 位有效时要处理通道 0 的发送连接。 [源码](../../src/transport.cc#L434)<br>**代入** 若给 B 的待建发送通道只有 0 和 2，对应位图低位是二进制 101。建链循环看每一位是否置 1。 |
| `uint32_t recvMask` | 取自 `comm->connectRecv[recvPeer]`。 | 第 0 位有效时要处理通道 0 的接收连接。 [源码](../../src/transport.cc#L429)<br>**代入** 若只需从 A 在 channel 1 接收，低位是二进制 10。循环只在置位的通道上准备接收端。 |

</details>

### 6.2 地址、实际进度和中转数据各放哪

先设是 **P2P Write**，前两片已被 B 读完。A 发送块的 `ncclSendMem.head` 存进度数字 2。B 接收块的 `ncclRecvMem.tail` 也存数字 2，表示更早的两片已经写好。如果 A 写完当前槽 2，`tail` 增到 3，B 就能读。B 读完才把 `head` 增到 3，告诉 A 以后可以覆盖那一槽。

从这例子看，`ncclSendMem` 和 `ncclRecvMem` 描述**实际控制区的布局**。`ncclConnInfo` 则保存**指向它们的字段地址**，还保存各协议区的基址。P2P Write 的 B 控制区后面有数据，NET 则是本机 Proxy 与本机 GPU 共享进度。后面各节会具体给出指针怎样绑定。

<a name="read-types"></a>

如果 A 的发送块起点是 `0x10000000`，开头的 `uint64_t head;` 就在这个位置。建链时 B 的 `uint64_t *head;` 可以保存 B 可访问的该位置地址。在同进程可直接访问的例子里它也可以是 `0x10000000`。运行时 B 通过 `*conn.head = 3` 改那一处的 8 字节数值。两个星号的例子与此类似，`void **ptrExchange` 指向存放一个 `void*` 值的位置，解引用一次才读到槽内的用户地址。

<a name="typed-conn-info"></a>

下图里的右侧是实际内存。左侧 A、B 都有自己的连接记录。两边填入的指针可有不同的虚拟地址，只要最终访问到右侧同一位置，就能通过同一个数字交接。

~~~mermaid
flowchart TD
  AS["A 的发送 conn"] -->|"head 指向实际进度"| H["A 的发送块 · ncclSendMem.head"]
  BR["B 的接收 conn"] -->|"读完经自身映射更新 head"| H
  AS -->|"写完发布 tail"| T["B 的接收块 · ncclRecvMem.tail"]
  BR -->|"经 tail 等待可读"| T
  AS -->|"buffs[SIMPLE] 加槽偏移，GPU 写入"| M["B 的 Simple 中转槽"]
  BR -->|"buffs[SIMPLE] 加同一偏移，GPU 读取"| M
~~~

**`struct ncclConnInfo`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclConnInfo`（整体）** | 一条设备连接的收发信息。它回答三件事：去哪里读写数据、去哪里等通知、这条连接已经用到哪一步。 | Host Connect 按 P2P、SHM、NET 或 CollNet 的内存布局填写这些地址，复制到设备连接记录后由 GPU 原语读取。 [include/devcomm.h](../../src/include/devcomm.h#L314)<br>**代入** 在 B 的接收条目里，通过这些字段能知道数据从 `buffs[2]` 的哪一格来、什么时候可读、读完通知谁。 |
| `char *buffs[NCCL_NUM_PROTOCOLS];` | 数组按协议放地址，一项代表整个协议区的起点。0 是 LL，1 是 LL128，2 是 Simple。 | 例如 P2P Write 的 B 收到的 Simple 区基址是 `0x20531000`。第 2 槽用 GPU 可访问的基址再加 `1,048,576 B`，得到本片起点 `0x20631000`。<br>**代入** `P2P` Write 示例中 `buffs[2]` 指向 B 接收块的 `0x531000` 字节处。协议下标 2 与槽号 2 是两层选择。 |
| `uint64_t *tail;` | 保存“数据已经写到哪一步”那个数字的地址。通过 `*tail` 才读到数字本身。 | P2P Write 时，A 写好第 2 槽才把 B 控制区里的 `*tail` 写为 3，B 等它至少为 3 才读。NET/CollNet 接收 Proxy 同样在数据可见后写进度。启用 GDRCopy 时可以绑定另一个同步地址。<br>**代入** A 写完 step 2 的数据后把 B 接收控制区的数写成 3。B 等待的是 *`tail` 达到要求。 |
| `uint64_t *head;` | 保存“前面哪些槽已经用完”那个数字的地址。例子里这个数字放在 A 的发送控制区。 | B 读完第 2 槽后把 A 发送控制区的 `*head` 写为 3。A 到第 10 步再次用第 2 槽时，检查 `*head + 8 >= 11`。NET 的本机进度也可能通过 `gdcSync` 的映射来交接。<br>**代入** B 读完 step 2 后把 A 发送控制区里的数推进到 3。A 用这项判断前面的槽可否复用。 |
| `int direct;` | 若干个整数标志位，告诉原语这条连接具备怎样的访问能力。比如 P2P 的直接读、直接写或 IPC。 | Setup 填 `NCCL_DIRECT_READ/WRITE`、`NCCL_IPC_READ/WRITE` 或 NET 的 `NCCL_DIRECT_NIC` 等标志。原语再结合调用路径决定本次是否使用用户缓冲直达。<br>**代入** 同进程 `P2P` Write 可设置 `NCCL_DIRECT_WRITE`。原语再结合工作类型决定是否采用直达用户地址。 |
| `int shared;` | 整数标志，记录当前连接是否选了共享数据池。 | NET Setup 同时把模式写给请求的 `req.shared` 与 `conn.shared`。设备访问时看到有效的 `offsFifo`，就按表中的字节偏移找本片。<br>**代入** `NET` 专用连接可取 0，共享池连接可取 1。后一种情况下，同一协议起点还要加上 Proxy 给的偏移。 |
| `void **ptrExchange;` | 保存一个 `void*` 槽的地址，因此类型有两层星号。那一个槽用于交接用户输入或输出地址。 | P2P Connect 保存 `&sendMem->ptrExchange`。运行时如果 A 直接写 B 的用户输出，由 B 把输出地址编码到槽里，A 取地址后清槽。<br>**代入** 同进程示例，A、B 访问同一发送控制块中的槽 `0x10000080`。B 可发布输出地址 `0x40000000` 与槽地址异或后的 `0x50000080`。A 读取槽值，再异或同一地址得到输出基址。 |
| `uint64_t* redOpArgExchange;` | 指向发送控制区两个 `uint64_t` 槽的第一项。这两个槽传的是归约所需的一个数，比如相加前乘以 2 的乘数。 | 直接读 A 的用户输入并归约时，A 将数值拆成高低两段写进去，B 收到后拼回，再清空槽。<br>**代入** 若 A 要交接 `float` 2.0 的编码 `0x40000000`，归约参数数组的基址是 `0x10000088`。A 写 [0]=`0x140000000`、[1]=`0x100000000`，B 取两项的低 32 位拼回参数。 |
| `int *sizesFifo;` | 指向一组 `int` 数字。每个位置保存该槽本次实际要发多少字节，例如第 2 项为 1,024。 | NET/CollNet 的发送 GPU 写长度，发送 Proxy 取这个长度交给后端。NET 发送侧常用 `-1` 表示这项还没有待发长度。<br>**代入** `NET` A 的 `conn.sizesFifo` 指向本地 `recvMem.sizesFifo` 的第 0 项。`GPU` 向第 2 项写本片长度 1,024，发送 Proxy 据此确定后端读取多少字节。 |
| `int *offsFifo;` | 指向一组 `int` 数字。每个数字表示本片距共享池起点多少字节。 | NET 共享或 CollNet 路径由 Proxy 先选本片的地址再写偏移。GPU 从 `buffs[协议]` 起，加这个字节距离找到这一片。<br>**代入** `NET` 共享接收时从本地 `recvMem.offsFifo` 取数组地址。通道 3 的池位置 2 得 (3×16+2)×131,072=6,553,600 B，Proxy 写入第 2 项，B 的 `GPU` 将数值加到共享池基址。 |
| `uint64_t step;` | 一个当前连接自己的绝对步号。它可以一直增加，槽号只取 `step % 8`。 | Simple 原语加载连接时得到它并按片步数规则对齐，完成后把推进的值写回，让下一个工作接着使用。比如第 2 步和第 10 步都用槽 2。<br>**代入** 若已经经过 10 步，绝对编号 10 对应物理槽 2。它与以前的 step 2 复用同一格。 |
| `uint64_t llLastCleaning;` | 为 LL 清理相关的状态预留的字段。 | 本章走到的 Simple 收发只用自己的 `step`、`head` 和 `tail`。LL 路径由 `sendStep`、`sendConnHead` 和 `NCCL_LL_CLEAN_MASK` 判断清理时机。<br>**代入** 从零初始化时这里为 0。阅读当前路径时，要沿实际读写确认它是否参与进度，当前例按 step 和协议标志推进。 |

**`struct ncclSendMem`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclSendMem`（整体）** | 发送侧控制内存的实际布局。结构中有存进度的数值，也有为直接交换用户地址所留的位置。 | P2P Write 时，这块控制内存由 A 侧申请。B 读完数据后，经自己映射出的地址更新其中的 `head`。 [include/comm.h](../../src/include/comm.h#L92)<br>**代入** A 的发送控制内存起点可为 `0x10000000`。接下来每个成员都是从这同一块内存中找位置。 |
| `uint64_t head;` | 实际保存已消费到哪一步的 64 位数值，布局在偏移 0，长 8 B。 | 本例 B 读完第 2 槽写 3。A 读这个值来决定旧槽是否可以覆盖。<br>**代入** 块起点存 `head`=2 时，B 读完下一片可把它写成 3。 |
| `char pad1[CACHE_LINE_SIZE-sizeof(uint64_t)];` | 紧跟 `head` 的 120 字节填充。 | 让下一个字段 `ptrExchange` 从偏移 128 B 开始。<br>**代入** 第一项 `head` 占 8 B，这段占位把后面的交换位置推到 128 B 处。 |
| `void* ptrExchange;` | 一个实际存 `void*` 的槽，在偏移 128 B，占 8 B。 | P2P 直达时一端向这个槽发布用户地址，另一端取走并清空。普通经中转区的传输用 `buffs[]` 定位数据。<br>**代入** 它是位于发送块偏移 128 B 的一格指针变量。连接里的 `ptrExchange` 指向这一格。 |
| `uint64_t redOpArgExchange[2];` | 两个实际存数字的槽，在偏移 136 B、144 B，各占 8 B。 | 归约参数的低 32 位与高 32 位各占一项，每项带就绪位。接收者读两项，再拼成原始 64 位参数。<br>**代入** 这两个位置分别在块内偏移 136 B 和 144 B。握手时各保存参数的一部分和就绪位。 |
| `char pad2[CACHE_LINE_SIZE-sizeof(void*)-2*sizeof(uint64_t)];` | 从偏移 152 B 开始的 104 B 填充。 | 使后续 `offsFifo` 从偏移 256 B 开始。<br>**代入** 它在两个归约参数槽后面占位，`offsFifo` 从下一处相应对齐位置开始。 |
| `int offsFifo[NCCL_STEPS];` | 在偏移 256 B 预留的 8 个整数，占 32 B。 | 这里是发送控制结构自身的成员，本章 NET/CollNet 设备连接中的同名指针实际绑定到 `ncclRecvMem.offsFifo`。<br>**代入** 发送控制块基址为 `0x10000000` 时，该数组占 `0x10000100` 起的 32 B。跟读 `NET` 或 `CollNet` 时，查 `ncclRecvMem` 内另一份同名数组。 |
| `char pad3[MEM_ALIGN];` | 覆盖同一 union 的 4,096 B 字节数组，从偏移 0 开始。 | 它与其他字段共享同一片空间，决定了这个控制结构在本例中的 `sizeof`。算申请量时用这个结构的总大小。<br>**代入** 这段占位在偏移数组后面。申请端以整个控制结构为单位计算空间。 |

**`struct ncclRecvMem`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclRecvMem`（整体）** | 保存发布进度和逐槽交接信息的实际内存。里面的 `tail` 是数字，两个 FIFO 是整数数组。 | P2P/SHM 的接收侧用其中的 `tail`。NET/CollNet 也在本地建立这样的控制区，用于 GPU 与本机 Proxy 之间交接。 [include/comm.h](../../src/include/comm.h#L144)<br>**代入** B 的 `P2P` 接收控制区从 `0x20000000` 开始，`LL` 数据随后从控制结构末端开始。 |
| `uint64_t tail;` | 数值本身，位于偏移 0，占 8 B。 | P2P A 完成写入后更新 B 的这项，NET 接收 Proxy 在数据到达且可读之后更新本机这一项。<br>**代入** A 写完一步后在块起始处写 3。B 等到对应值以后再读该片。 |
| `char pad1[CACHE_LINE_SIZE-sizeof(uint64_t)];` | 在偏移 8 B 的填充，长 120 B。 | 让后面的长度数组从偏移 128 B 开始。<br>**代入** `tail` 占前 8 B，pad1 把后面的数组移到 cache line 对齐的位置。 |
| `int sizesFifo[NCCL_STEPS];` | 从偏移 128 B 起的 8 个整数，依次保存 8 个槽的有效长度。 | 发送 GPU 例如写入 `sizesFifo[2]=1024`，发送 Proxy 据此提交 1,024 B 的发送请求。<br>**代入** `NET` 发送一片 1,024 B 时，`GPU` 向控制区的 `sizesFifo[2]` 写 1,024。 |
| `int offsFifo[NCCL_STEPS];` | 从偏移 160 B 起的 8 个整数，依次保存 8 个槽在共享池里的字节位置。 | 例如 NET 共享算例的 Proxy 给第 2 项写 6,553,600，GPU 从池基址加这个字节值找到对应片段。<br>**代入** `NET` 共享接收时，Proxy 向控制区的 `offsFifo[2]` 写入池内的字节偏移。 |
| `int flush;` | 结构保留的 4 字节字段，偏移 192 B。 | 本章走到的可选 GDRCopy 可见性处理使用 Proxy 自己的 `gdcFlush` 地址。<br>**代入** 声明给 flush 留了 4 B。跟踪本章的 `NET` 和 `CollNet` 的 `GDRCopy` 刷新时，Proxy 实际使用资源里的 `gdcFlush` 地址。 |
| `char pad4[MEM_ALIGN];` | 覆盖同一 union 的 4,096 B 数组，起点偏移为 0。 | 该数组决定结构占用的整块尺寸，因此紧接控制区放数据时，数据从第 4,096 个字节的偏移处开始。<br>**代入** 控制结构的末端对齐后是 4,096 B。`P2P` Write 的 `LL` 区从后续第一个字节起算。 |

<a name="conn-values-example"></a>

#### 例子 · A、B 的 `conn` 和两块实际内存各存了什么

继续用 A→B 的 P2P Write + Simple。为便于算地址，假设 A 的发送块起点为 `0x10000000`，B 的接收块起点为 `0x20000000`，同进程两端都能访问这些指针。前两步完成，按下面一行一行核对。

| 成员或变量 | 本例的地址或值 | 谁使用它 |
| --- | --- | --- |
| A 的 `ncclSendMem.head` | 位于 `0x10000000`。本片开始前，那里存的是数字 `2` | A 查可写额度，B 读完时经 `conn.head` 把该数值改为 `3` |
| B 的 `ncclRecvMem.tail` | 位于 `0x20000000`。写本片前为 `2` | A 写完才经 `conn.tail` 改成 `3`。B 读到 `3` 才使用当前片的数据 |
| 两侧 `ncclConnInfo.head`、`tail` | `head=0x10000000`，`tail=0x20000000`，两项保存指针 | Host 在 Connect 填指针。GPU 的 `connStepPtr` 根据线程角色取其中一个地址，`connStepCache` 才是等候线程上一次读到的数字 |
| 两侧 `ncclConnInfo.buffs[SIMPLE]` | `0x20000000 + 0x531000 = 0x20531000`。`0x531000` 来自 B 控制头、LL 与 LL128 三段长度之和 | 同一个 Simple 区起点供 A 写和 B 读。加槽 2 的偏移 `0x100000` 得 `0x20631000` |
| `ncclConnInfo.step` 和 Simple 的 `stepSize` | `step=2` 选槽 `2%8=2`。`stepSize=524,288` 个 `int8_t` 元素每槽 | Broadcast 的设备原语在基址上加 `2×524,288` 个 1 B 元素，得到 `0x20631000` |

**变量变一次时再查一下是谁的内存。** A 把 1,024 B 写进 `[0x20631000, 0x20631400)` 后更新的是 B 的 `tail`。B 用完同一片数据后更新的是 A 的 `head`。当 A 走到第 10 步又要使用槽 2，`head+8=3+8=11`，满足第 10 步所需的阈值 `10+1=11`。如果 B 暂时还没读完，`head` 仍为 2，A 继续等待。

同一份控制结构在其他路径可以绑定不同字段。NET 发送 GPU 经 `conn.sizesFifo` 向本机 Proxy 写 `sizesFifo[2]=1024`，这个值是发送长度。NET 共享池或 CollNet 的接收 Proxy 经 `offsFifo[2]` 给 GPU 提供本片的字节位置。它们都是 `int` 数组，放进设备连接时保存的是数组指针。

P2P 的用户缓冲直达另外会用到 `ptrExchange` 和 `redOpArgExchange`。例如 A 的发送头按本章布局将 `ptrExchange` 放在偏移 128 B，此时 `conn.ptrExchange` 保存 `0x10000080`。运行时通过 `*conn.ptrExchange` 读写该槽中的**用户地址编码**。紧接的两个 `uint64_t` 槽可交换一个 64 位归约标量的低、高两段，详见[直达路径示例](#p2p-exchange)。源码：[P2P 绑定指针](../../src/transport/p2p.cc#L771) · [控制头布局](../../src/include/comm.h#L92) · [等待、写长度与按槽找地址](../../src/collectives/device/prims_simple.h#L318)。

### 6.3 一次应用操作的源和目标怎样记录

`ncclInfo` 是 Host 手上**这一次调用**的用户参数和调度结果。`ncclWorkElem` 是给 GPU 用的工作描述。比如应用要广播 256 个 `float`，Host 检查后将内部计数换为 1,024 个 `int8_t`。GPU 工作项带用户输入、用户输出和内部 `count=1024`。GPU 工作组临时在 `ncclShmemGroup.srcs[]/dsts[]` 里汇集本片的源、目标指针。B 从工作项得到用户输出目标，从设备连接得到中转槽源。

<a name="work-input-fields"></a>

**`struct ncclInfo`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclInfo`（整体）** | Host 为这次 API 调用保存的一份参数与计算结果。一次 256 元素的 Broadcast 就会有一份这样的本次工作信息。 | API 入口先填用户指针、元素数、类型等，Host 调度补齐算法和协议。`computeColl()` 再把 GPU 所需字段写入工作项。 [include/info.h](../../src/include/info.h#L83)<br>**代入** B 调用 Broadcast 后，这份 Host 记录同时持有原调用参数和随后选好的 Ring、Simple。它帮助 Host 生成设备工作项。 |
| `ncclFunc_t coll;` | 操作类型，例如 ncclFuncBroadcast，参与选择设备函数。 | 本例 `ncclFuncBroadcast`。<br>**代入** 若操作是 Broadcast，coll 取 `ncclFuncBroadcast`，调度按该操作种类选择算法与入口。 |
| `const char* opName;` | 指向操作名字符串，例如 Broadcast，给 TRACE 和日志标出具体 API。 | 本例是 `"Broadcast"`。<br>**代入** “Broadcast” 这段名称可用于输出日志，人读日志时能认出这次调用。 |
| `const void* sendbuff;` | 应用给的输入起点，后续用该地址加本片的相对偏移。 | `computeColl()` 把该值带入设备工作项，原语从这个用户地址起读。<br>**代入** 在 A，sendbuff=`0x30000000` 时，`GPU` 从这里取得原始数据。 |
| `void* recvbuff;` | 应用给的输出起点，接收线程据此算片段写入位置。 | 该值带入设备工作项，GPU 将本次结果写到这里。<br>**代入** 在 B，recvbuff=`0x40000000` 时，`GPU` 把收到的一片写到这里。 |
| `size_t count;` | 按当前 `datatype` 计的元素数。调用入口和内部工作阶段的单位可不同。 | `ArgsCheck()` 先用原始的元素数算 `nBytes`。Broadcast 又把结果赋给 `count`。 [源码](../../src/misc/argcheck.cc#L168)<br>**代入** 进入 `ArgsCheck` 时 `count`=256，单位为 `float` 元素。`nBytes` 算好后，Broadcast 把 `count` 改成 1,024，内部单位变为字节。 |
| `ncclDataType_t datatype;` | 决定当前元素大小，并参与选择设备入口。 | Broadcast 检查时按输入类型计算总长度，随后用字节类型构建工作项。<br>**代入** `API` 传 `ncclFloat32`，`ArgsCheck` 先按每元素 4 B 算总字节数，再把 Broadcast 的内部类型改为 `ncclInt8`。设备按 1 B 元素复制。 |
| `ncclRedOp_t op;` | API 给的归约操作，例如 ncclSum。 | Broadcast 的初始化也填它，但 Broadcast 原语执行复制。 本例初始化为 `ncclSum`，Broadcast 的数据路径只复制。<br>**代入** 若跟踪的是 `AllReduce` 求和，op 取 `ncclSum`，随后转换成设备可识别的求和配置。 |
| `int root;` | Broadcast 中是根 rank。 | Send/Recv 调度复用该字段来标记对端。 本例为 rank 0，即 A。<br>**代入** Broadcast 的 root=0 指数据源是 `rank` A，B 就能沿 Ring 上一跳接收。 |
| `ncclComm_t comm;` | 应用提交工作的通信组句柄，类型 ncclComm_t 是指向 ncclComm 的指针别名。 | **代入** B 的指针指向 B 的 `ncclComm`，用它取得 B 的通道、`rank` 和协议容量。 |
| `cudaStream_t stream;` | CUDA 流句柄。 | 决定这次 NCCL 操作在哪条 CUDA 流上排队。<br>**代入** 若应用把通信提交到 stream S，`NCCL` 的 kernel 进入 S 对应的执行顺序。 |
| `int chunkSteps;` | 一个 chunk 占几个传输步，最初来自对应集合操作常量，供调度计算。 | 本例 `BROADCAST_CHUNKSTEPS=1`。<br>**代入** Simple 的本例取 `chunkSteps`=1，一块按一步的协议容量安排。 |
| `int sliceSteps;` | 一片占几个传输步。 | Broadcast Simple 的例子用 1。 本例 `BROADCAST_SLICESTEPS=1`。<br>**代入** 本例 `sliceSteps`=1，`GPU` 每处理一片推进一个步号。 |
| `ncclDevRedOpFull opFull;` | Host 把归约操作转换为设备侧归约种类和参数形式后保存在这里。 | **代入** 若操作是带乘数求和，`opFull` 可同时记设备操作和标量参数。 |
| `int algorithm;` | Host 选定的算法编号，本例是 Ring。 | 决定谁在哪一跳向谁收发。与 `protocol` 一起选择 GPU 函数入口。<br>**代入** 选中 `NCCL_ALGO_RING`，就据环前驱和后继找连接。 |
| `int protocol;` | Host 选定的协议编号，本例是 Simple。 | 决定使用 `conn.buffs[2]`，以及 GPU 如何判断该槽准备好。<br>**代入** 选中 `NCCL_PROTO_SIMPLE`，设备原语将从 `buffs[2]` 找 Simple 数据区。 |
| `ncclPattern_t pattern;` | 这次操作的通信形态；Host 据此选择哪些边需要 Proxy，以及每轮怎么推进。 | **代入** 若拓扑安排沿环单向传送，Proxy 调度可据 pattern 判断本端哪些邻居要实际提交任务。 |
| `int nChannels;` | 本次操作用多少通道。 | Host 填给工作项，GPU 用它分配用户数组的工作范围。 本例假设工作用 1 个通道，编号 0。<br>**代入** 本例假设只用 1 条通道，同一片无需再按第二条通道分工。 |
| `int nThreads;` | 本次操作用多少线程。 | 转成 work header 的 warp 数，参与设备线程角色安排。<br>**代入** 若调度选择 256 个线程，编码进工作头时按 256÷32 得到 8 个 warp。 |
| `size_t nBytes;` | 本次工作全部有效数据的字节长度，例子中为 1,024。 | CPU 根据 `count` 与类型计算。中转区预留容量由各协议的 `buffSizes[]` 决定。<br>**代入** 入口例以 256×4 得 1,024 B。Broadcast 的类型转换只改变内部计数单位，`nBytes` 仍为 1,024。 |
| `int nstepsPerLoop;` | 一个集合算法循环包含的传输步数，Host 用它计算 Proxy 需要推进几步。 | 本例 Broadcast 流水形态每轮 1 步。<br>**代入** 若本次模式一次循环只走一步，该量为 1，Host 用它算网络任务步数。 |
| `int nchunksPerLoop;` | 一个循环覆盖几个 chunk，参与计算本操作 Proxy 步数。 | 本例 Broadcast 流水形态每轮 1 个 chunk。<br>**代入** 若模式一次循环在每通道安排 1 块，它取 1，作为计算一轮覆盖量的因子。 |
| `int chunkSize;` | 这份 Host 描述中的字段，Send/Recv 调度计算其字节大小。 | Broadcast 设备端同名变量要按该函数自己的类型和单位读。<br>**代入** 若显式 Send/Recv 的调度把一块定为 131,072 B，可把这长度写到 `ncclInfo.chunkSize`。Broadcast 的块跨度由其设备入口另算。 |
| `int channelId;` | Send/Recv 调度为当前分段选的通道编号，用于找到该通道的任务和连接。 | **代入** 点对点项被分配到通道 0 后可把 `channelId` 记为 0。 |

**`struct ncclWorkElem`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclWorkElem`（整体）** | GPU 即将执行的一小份工作说明，包含本次用户地址、元素数、算法入口等。 | Host 入队时填写，kernel 取到后提供给原语。原语再用设备连接表找到这次需要的中转区。 [include/devcomm.h](../../src/include/devcomm.h#L669)<br>**代入** B 的一项集合工作可记“执行 Broadcast，把 256 个 `float` 写到 `0x40000000`”。 |
| `struct ncclWorkElemHeader header;` | 执行入口和工作类型。 | 设备先看 header，再按普通集合工作解析后续字段。<br>**代入** 这一项集合工作头的 type 可为 `ncclWorkTypeColl`，`GPU` 按集合工作布局读后续字节。 |
| `uint8_t regUsed;` | 是否带有已经打开映射的其他 GPU 用户缓冲地址。 | 直达分支若使用注册工作项，可以从 `ncclWorkElemReg` 使用已为当前进程准备好的对端地址。<br>**代入** 普通中转例设为 0，直达地址处理不会据此使用预登记的对端指针表。 |
| `uint8_t direct;` | 本工作使用的直达传输标志，供相应集合算法的设备线程组使用。 | **代入** 启用对应的 `CollNet` 直达方式时，原语通过本工作携带的位识别该方式。 |
| `uint8_t redOpArgIsPtr;` | 为真时 redOpArg 中的位模式代表地址，kernel 在执行归约前解引用。 | **代入** 若 `redOpArg`=`0x41000000` 且标志为 1，kernel 读取该地址存放的参数。 |
| `const void * sendbuff;` | 本次要读的用户输入起点。 | Host 从 `ncclInfo.sendbuff` 复制过来，原语再加本次工作的元素偏移来取输入。<br>**代入** A 的这一项携带 `0x30000000`，后续原语用它算发送数据起点。 |
| `void * recvbuff;` | 本次要写的用户输出起点。 | Host 从 `ncclInfo.recvbuff` 复制过来。接收原语把从中转槽读出的数据写入该地址对应的用户区间。<br>**代入** B 的这一项携带 `0x40000000`，接收原语能算出本片输出地址。 |
| `size_t count;` | 本次工作描述按内部元素类型计的个数。 | 设备 `runRing()` 读为 `size`，根据当前循环、通道和剩余量算出实际的 `nelem`。<br>**代入** 本例 Host 复制归一化后的 `info->count`=1024。设备把它读作 1,024 个 `int8_t` 元素，复制的就是应用最初指定的 256 个 `float`。 |
| `size_t lastChunkSize;` | Host 计算后交给对应算法的尾块或实际块大小参数，以元素为单位。 | **代入** 例如 Tree + Simple 使用 `float` 做归约时，若 Host 把块缩至 32,768 B，这项存 32,768÷4=8,192。设备据此决定本轮处理的跨度。 |
| `uint32_t root;` | 集合操作的 root 编号，Broadcast 按它判断根、末端和中间转发 rank。 | **代入** root=0 时，A 进入 Broadcast 发起分支，B 依据自己的环位置选择接收或转发。 |
| `uint8_t bid;` | 这个通道在本次工作分片中的位置。 | Host 入队时填写。设备计算用户数组的分片起点时用它。block 的通道编号来自 `blockIdx.x`。<br>**代入** 两条通道协作时，逻辑编号可分别为 0、1。设备用这个位置算各自负责的段。 |
| `uint8_t nChannels;` | 参加本工作的通道数，用来划分一次循环处理的数据范围。 | **代入** 若 `nChannels`=1，设备一次循环只用一个通道的 `chunkSize` 作为总跨度。 |
| `uint64_t redOpArg;` | 64 位参数位置，可能装数值的编码，也可能装参数的地址。 | 如果 `redOpArgIsPtr` 为真，kernel 先从指定位置读出参数。归约路径随后使用这个数，比如先乘一个系数。<br>**代入** 若直接携带 `float` 2.0 的位表示，低 32 位可为 `0x40000000`。用指针形式时则填地址。 |
| `uint64_t pad;` | 布局补位，保持工作项布局满足源码的尺寸约束。 | **代入** 配套结构大小计算包含这格 8 B，搬运数据从 sendbuff 和 recvbuff 定位。 |

<a name="device-object-fields"></a>

**`struct ncclShmemGroup`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclShmemGroup`（整体）** | 一个 GPU block 内，同一组线程共用的连接和本片地址。几个线程分别寻找地址，负责复制的其他线程需要看到找到的结果。 | 例如 B 的等待接收线程算出槽 2 的地址后填到 `srcs[0]`，负责复制的线程随后靠它找到读取起点。 [collectives/device/common.h](../../src/collectives/device/common.h#L319)<br>**代入** B 接收本片时，一组 `GPU` 线程先在 block 的同一份共享内存里商定读写地址，再一起搬运。 |
| `ncclConnInfo *recvConns[NCCL_MAX_DIRECT_ARITY];` | 本组使用的设备接收连接地址列表。 | `loadRecvConn()` 将找到的 `ncclConnInfo*` 写入。原语结束时可通过这里找到正确的连接并保存步数。<br>**代入** 对来自 A 的唯一接收连接，本组的 `recvConns[0]` 可以记 `&devPeers[0].recv[0].conn`。 |
| `ncclConnInfo *sendConns[NCCL_MAX_DIRECT_ARITY];` | 本组使用的设备发送连接地址列表。 | `loadSendConn()` 填写对端对应的一项。<br>**代入** A 只有 B 一个发送对象时，本组的 `sendConns[0]` 可以记 `&devPeers[1].send[0].conn`。 |
| `void* srcs[NCCL_MAX_DIRECT_ARITY+1];` | 本片读取起点的指针数组。例如 B 的 `srcs[0]` 可指向中转槽 2。 | 等待线程选出本片地址后写入，做复制或归约的线程同步后按这里的指针读取。<br>**代入** B 的接收等待通过后写入 `srcs[0]`=`0x20631000`，工作线程从这片中转数据的起点读。 |
| `void* dsts[NCCL_MAX_DIRECT_ARITY+1];` | 本片写入起点的指针数组。例如 B 的 `dsts[0]` 可指向自己的用户输出。 | 负责确定目标地址的线程写入，搬运线程读这个地址作为目标。<br>**代入** 首片 offset=0，输出角色给 `dsts[0]` 填 `0x40000000`，搬运线程共同使用。 |
| `int totalSendSize[NCCL_MAX_SLICE_PER_CHUNK];` | scatter/gather 路径用来累计发送元素数的数组。 | 发布进度时用它判断本片是否确实写了数据，以及是否需要相应的内存顺序处理。<br>**代入** 例如 scatter 路径用 `totalSendSize[0]` 记录第 0 片的发送量。发布线程读它判断写过数据后，是否需要先等写入可见。 |

<a name="work-values-example"></a>

#### 例子 · 这次 Broadcast 如何告诉 GPU 读哪 256 个元素

这里跟两 rank 的普通 Ring Broadcast。应用给 A 的用户输入起点假设为 `0x30000000`，B 的输出起点假设为 `0x40000000`。两端都有自己的 Host 工作记录。给定本次用通道 0、`float`、`count=256`、`root=0`，A 就地 Broadcast。继续用上例的 B 中转槽 `0x20631000`。

| 看到哪个对象 | 用本例填入什么 | 接着用在哪 |
| --- | --- | --- |
| `struct ncclInfo` | 入口保存 `count=256`、`datatype=ncclFloat32`、`root=0` 和用户指针。`ArgsCheck()` 得 `nBytes=1024` 后，把内部 `count` 改为 1,024、类型改为 `ncclInt8` | `computeColl()` 把归一化后的元素数写入 GPU 工作描述，用操作、类型、Ring、Simple 等算函数下标 |
| `struct ncclWorkElemHeader` / `struct ncclWorkElem` | `header.type=ncclWorkTypeColl`，`funcIndex` 按操作、元素类型、算法、协议等计算。B 的工作项中 `recvbuff=0x40000000`，`count=1024` | kernel 按头选择函数，`runRing()` 以 `int8_t*` 访问输出。首轮 `bid=0`、`gridOffset=0`，因此 `offset=0`，本片 `nelem=1024` |
| `struct ncclWork` / `ncclWorkElemP2p` | 普通集合按 `elems[]` 解释工作记录。如果另一次工作是显式 Send/Recv，kernel 则按头中的类型读取 `p2pElems[]`，例如该项带 peer、`buff` 和 `subType` | 类型字段决定同一工作记录中的哪套成员对当前操作有效 |
| `struct ncclDevComm` / `ncclShmemData` | GPU kernel 有当前 rank、设备通道和 `buffSizes[]`，再把当前通道及本项工作放入 block 的共享描述 | 原语从 `ncclShmem.channel.devPeers[0]` 找来自 A 的连接，从该连接取协议区基址和 `tail` |
| `struct ncclRing` / `ncclShmemGroup` | B 的上一跳是 A，所以装入接收连接对应的 `recvConns[]`。等到 `tail=3` 后，B 这组的 `srcs[0]=0x20631000`，`dsts[0]=0x40000000` | `subBarrier()` 后，搬运线程用 `ReduceOrCopyMulti()` 复制 1,024 B，写 B 的用户输出 |
| `struct ncclTree` | 换成一条示意的树边时，若 B 的父节点是 A，则 `tree.up=0`。有下行子节点时，用 `tree.down[]` 保存它们的 rank | 树算法依上、下行列表查设备连接表，就像 Ring 依据上一跳、下一跳查表。这一步换的是算法提供的邻居关系 |

~~~mermaid
flowchart TD
  U["API · 输出 0x40000000，256 个 float"] -->|"ArgsCheck · 256×4 得 1024 B"| N["ncclInfo · 类型 ncclInt8，count 1024"]
  N -->|"computeColl 复制 count 与地址"| W["ncclWorkElem · 写向 0x40000000，共 1024 个 1 B 元素"]
  C["B 的设备接收 conn · Simple 基址 0x20531000"] --> S["waitPeer 等 tail=3，槽 2 算到 0x20631000"]
  W -->|"填 dsts[0]"| G["本组 ncclShmemGroup · 两个地址已就绪"]
  S -->|"填 srcs[0]"| G
  G -->|"同步后搬运 1,024 B"| R["B 用户输出收到本片，随后归还槽"]
~~~

归约与用户缓冲注册有各自的附加描述。`ncclDevRedOpFull` 记录算子和标量。例如带系数的求和使用标量 `2.0`，若给的是存放系数的地址，则通过 `scalarArgIsPtr` 标识，`computeColl()` 将它传入 `redOpArgIsPtr`。成功准备用户缓冲注册的集合操作还可用 `ncclWorkElemReg`。它的 `elem` 保存原工作，`dnInputs[]/dnOutputs[]/upOutputs[]` 提供直达代码所需的对端缓冲地址。例如直达写可以从 `dnOutputs[i]` 取得当前进程可访问的下游输出。源码：[Broadcast 的 count 和类型归一化](../../src/misc/argcheck.cc#L168) · [生成 GPU 工作项](../../src/enqueue.cc#L1501) · [填写注册地址](../../src/enqueue.cc#L2718) · [Broadcast 取用户指针和分片](../../src/collectives/device/broadcast.h#L148) · [共享工作描述](../../src/collectives/device/common.h#L319) · [搬运线程使用本组指针](../../src/collectives/device/prims_simple.h#L620)。

<details>
<summary>深入查阅：工作头、归约参数和 GPU 侧的工作对象</summary>

**`struct ncclWorkElemHeader`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclWorkElemHeader`（整体）** | GPU 先看的工作项开头。这里给出它接下来执行哪个函数、按什么结构读后面的字段。 | Host 入队时填写。kernel 读取后才解释其后的普通集合工作、Send/Recv 工作或已注册缓冲的工作。 [include/devcomm.h](../../src/include/devcomm.h#L635)<br>**代入** B 的 `GPU` 先看这几个字节，再决定工作记录余下部分的读法和执行入口。 |
| `uint16_t funcIndex;` | 设备函数表下标。 | Host 根据操作、算法、协议、元素类型等算出该下标。GPU 用它选择实际执行的函数。<br>**代入** 本例 `computeColl` 用 `FUNC_INDEX` 和 `ncclInt8`、`NCCL_ALGO_RING`、`NCCL_PROTO_SIMPLE` 等找到设备函数表对应项。 |
| `enum ncclWorkElemType type;` | 后面的工作项属于哪种格式。 | GPU 读出它后，在 `ncclWork` 的几种 union 视图中选正确的一种。<br>**代入** 显式 Send/Recv 的工作项带 `P2P` 类型，`GPU` 随即从 `p2pElems` 读该项。 |
| `unsigned nWarps:5;` | 5 位无符号字段，保存本工作需要多少组 32 个线程。 | 原语将它乘 32 得到本次工作包含的线程数。<br>**代入** 若 Host 选的是 256 个线程，这个位域写 8，`GPU` 乘 32 还原线程数。 |
| `unsigned isLast:1;` | 只有一位，标记当前工作是不是这批的最后一项。 | GPU 执行完当前项后使用它判断是否继续取下一项。<br>**代入** 一批有两项时，前项可为 0、末项为 1，`GPU` 执行后据此决定是否取下一项。 |

**`struct ncclDevRedOpFull`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclDevRedOpFull`（整体）** | Host 将公开 API 的归约操作翻译后的设备侧信息。 | [include/collectives.h](../../src/include/collectives.h#L51)<br>**代入** 带系数的求和需要两个信息，先乘哪个数，以及做什么归约。此结构保留两者。 |
| `ncclDevRedOp_t op;` | 设备归约操作枚举，Host 用它选对应 kernel 函数。 | **代入** 带乘数的求和记录对应设备操作枚举，原语按它取匹配的计算逻辑。 |
| `bool scalarArgIsPtr;` | 表明下面的 64 位值是标量本身，还是必须在设备上读取的标量地址。 | **代入** 若标量来自地址 `0x41000000`，这项取真，设备要读取地址里的值。 |
| `uint64_t scalarArg;` | 实际参数或参数地址的 64 位存储，复制到 ncclWorkElem.redOpArg 后交给设备处理。 | **代入** 若调用者提供 `float` 2.0 的数值，`scalarArg` 可内嵌 `0x40000000` 编码。 |

**`struct ncclShmemData`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclShmemData`（整体）** | 当前 GPU block 共用的工作记录。 | [collectives/device/common.h](../../src/collectives/device/common.h#L352)<br>**代入** B 的 channel 0 对应的 block 使用自己的共享内存对象，别的 block 同时搬运时用自己的副本。 |
| `uint64_t ll128warp[NCCL_LL128_MAX_NTHREADS/WARP_SIZE][NCCL_LL128_SHMEM_ELEMS_PER_THREAD*WARP_SIZE];` | LL128 原语需要的按 warp 分组的临时数组，与下面的 groups 共享同一段存储。 | **代入** `LL128` 中线程组可使用这段共享空间协作准备一片数据，Simple 本例用 groups 中的地址表。 |
| `struct ncclShmemGroup groups[NCCL_MAX_GROUPS];` | Simple 原语按 group 取得各线程组的指针列表和连接记录。 | **代入** 选择 group=0 的原语读写 `groups[0].srcs` 和 .dsts，其它组用对应项。 |
| `uint64_t redOpArgs[NCCL_MAX_DIRECT_ARITY+1];` | 各输入使用的归约参数；本地参数在第 0 项，需要的远端参数按 peer 再向后放。 | **代入** 当工作线程要对数据乘标量时，可从本组共享的参数位置取得已准备好的数值。 |
| `struct ncclDevComm comm;` | 当前 block 从设备通信组拷来的描述，查 buffSizes、rank 或退出标志时使用。 | **代入** 这里缓存当前设备通信组的描述，原语可读 `buffSizes[2]` 来算 Simple 每步容量。 |
| `struct ncclChannel channel;` | 当前 block 使用的 channel 描述，内部 devPeers 指向设备连接表。 | **代入** B 的 block 0 缓存设备 channel 0，随后沿它的 `devPeers[0]` 找 A。 |
| `uint64_t pad;` | 尺寸补位，使后面的 work 满足 16 字节对齐检查。 | **代入** 填补共享描述布局中的对齐位置，实际工作在 work 中。 |
| `struct ncclWork work;` | 当前要执行的工作描述，从工作队列或内联工作复制到块内共享区。 | **代入** 设备此轮执行的工作说明在这里，可读出输出基址和 `count`。 |

**`struct ncclDevComm`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclDevComm`（整体）** | GPU kernel 能读取的通信组描述，里面留了设备需要的 rank、协议区大小和通道表。 | Host 先为设备准备 `hostDevComm`，随后复制到 GPU，kernel 按通道从中找到连接。 [include/devcomm.h](../../src/include/devcomm.h#L972)<br>**代入** B 的设备通信组描述持有 B 的身份、协议容量和设备通道位置，供整个 kernel 访问。 |
| `int rank;` | 本 rank 的编号。 | 算法按它定位自己的角色和数据位置。<br>**代入** B 从这里读 `rank`=1，Broadcast 用它与 root=0 比较。 |
| `int nRanks;` | 通信组 rank 总数。 | CollNet 用这个值作为网络连接的附加 peer 下标。<br>**代入** 两 `rank` 例中 `nRanks`=2，也能帮助识别编号 2 的额外 `CollNet` 对端。 |
| `int buffSizes[NCCL_NUM_PROTOCOLS];` | 各协议数据区的预留字节数。例如默认 Simple 是 4,194,304 B。 | 设备原语按协议取这一项，结合 8 个槽和元素宽度，得到每个槽能装多少元素。<br>**代入** 设备端按 `buffSizes[2]`÷8 得 524,288 B，转成 `float` 步距时再除以 4。 |
| `volatile uint32_t *abortFlag;` | GPU 与 Host 共享的退出标志地址，设备等待循环可检查它以停止等待。 | **代入** 如果对应终止标志被置位，`GPU` 检查它可结束等待。 |
| `struct ncclChannel* channels;` | GPU 通道表的首地址。 | kernel 用 `blockIdx.x` 选自己的通道，随后从该通道找到 `devPeers`。<br>**代入** 一个 channel 0 的 block 取 `channels[0]`，取得该通道的连接表。 |

**`struct ncclWork`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclWork`（整体）** | 一份 GPU 工作槽。 | 同一 union 的类型由 header.type 指示。 [include/devcomm.h](../../src/include/devcomm.h#L832)<br>**代入** Host 把若干细项写进一个 `ncclWork`，再让 `GPU` 根据头部类型选择解释方式。 |
| `char pad[NCCL_WORK_SIZE];` | 用 512 字节占位规定工作槽大小，便于按固定间距索引。 | **代入** `NCCL_WORK_SIZE`=512，pad 给整个 union 一个 512 B 的固定大小视图。队列跨到下一格时跳过一整个 `ncclWork`。 |
| `struct ncclWorkElemHeader header;` | 各工作视图共同的头部，用它选函数和工作项类型。 | **代入** 如果 `header.type` 表示普通集合，`GPU` 接下来取 elems。 |
| `struct ncclWorkElem elems[NCCL_MAX_WORK_ELEMENTS];` | 普通集合操作视图，里面是 ncclWorkElem。 | **代入** 例如 B 的 `elems[0].recvbuff`=`0x40000000`，登记第一项集合工作写入的用户地址。 |
| `struct ncclWorkElemP2p p2pElems[NCCL_MAX_WORK_ELEMENTS_P2P];` | ncclSend/ncclRecv 工作视图，里面各项携带 peer、buff 等参数。 | **代入** 例如另一次显式接收时 `p2pElems` 中的接收项可记 `peer`=0 和 B 的用户输出地址。 |
| `struct ncclWorkElemReg regElems[NCCL_MAX_WORK_ELEMENTS_REG];` | 使用导入用户缓冲的集合工作视图，带对端直接访问地址。 | **代入** 成功准备集合直达地址时，`regElems` 可同时带工作参数和对端地址表。 |

**`struct ncclWorkElemReg`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclWorkElemReg`（整体）** | 普通集合工作加上已映射到当前进程的对端缓冲指针。 | [include/devcomm.h](../../src/include/devcomm.h#L781)<br>**代入** 当登记了对端用户缓冲地址，同一工作描述可携带用于直达访问的附加指针。 |
| `struct ncclWorkElem elem;` | 先是普通集合的工作字段，CUDA kernel 可照常读 count、rank 等信息。 | **代入** 登记前的普通集合参数继续保存在 elem 中，例如 `elem.count`=256。 |
| `void* dnInputs[NCCL_MAX_DIRECT_ARITY+1];` | 下行端输入缓冲的可用映射地址，用于需要从这些输入直接读的归约路径。 | **代入** 需要直接读下游已登记输入时，可以按下游邻居序号取 `dnInputs[i]`。 |
| `void* dnOutputs[NCCL_MAX_DIRECT_ARITY+1];` | 下行端输出缓冲地址，直达写可以直接写到对方输出。 | **代入** 若访问第 0 个下游的输出，直达代码可取 `dnOutputs[0]` 给 `directBuff`。 |
| `void* upOutputs[NCCL_MAX_DIRECT_ARITY+1];` | 上行端输出映射地址，直接拉取上游数据的路径可使用。 | **代入** 需要读上游的已登记输出时，设备可按上游邻居顺序取 `upOutputs[i]`。 |

**`struct ncclRing`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclRing`（整体）** | 设备 Broadcast 用这个结构选择上一跳、下一跳和当前 rank 的角色。 | [include/devcomm.h](../../src/include/devcomm.h#L441)<br>**代入** 对 Broadcast 而言，ring 把“我从谁收、下一跳发给谁”提前保存好。 |
| `int prev;` | 环中上一跳的 rank，原语借它找 recv 的 peer。 | **代入** A→B 的一个环边在 B 记录 prev=0，用它索引 B 的 `devPeers[0]`。 |
| `int next;` | 环中下一跳的 rank，原语借它找 send 的 peer。 | **代入** 同一环边在 A 记录 next=1，用它索引 A 的 `devPeers[1]`。 |
| `int* userRanks;` | Host 侧环顺序数组，以本 rank 为起点，后面是沿环会遇到的 rank。 | **代入** 若环按 1→2→0→1 排，从 1 开始的 `userRanks` 可排为 1、2、0。 |
| `int* devUserRanks;` | 同一顺序的 GPU 数组地址。 | Broadcast 用 [0] 识别本 rank、[1] 识别下一跳。<br>**代入** `GPU` 可用这个设备地址读取相同的环中 `rank` 顺序。 |
| `int index;` | 本 rank 在环上的逻辑位置，例如用于需要按环顺序分块的算法。 | **代入** 若 `rank` 在该通道构造的环中位于第 1 项，index 记录该位置。 |

**`struct ncclTree`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclTree`（整体）** | 普通 Tree 算法按这份关系寻找父节点和子节点。 | [include/devcomm.h](../../src/include/devcomm.h#L486)<br>**代入** 在树形操作中，同一通道用此结构指出各 `GPU` 与父节点和子节点的关系。 |
| `int depth;` | 树路径深度的记录，可供拓扑与调度估算阶段使用。 | **代入** 如果记录的树深度是 2，调度可用它估计数据传遍树需要经过的层次。 |
| `int up;` | 父节点 rank，设备集合原语使用它选上行边。 | **代入** 若 B 的父节点为 A，B 的 up=0，设备按编号 0 查连接。 |
| `int down[NCCL_MAX_TREE_ARITY];` | 子节点 rank 数组，设备原语由此确定需收发的下行边。 | **代入** 若 A 的第一个孩子是 B，A 的 `down[0]`=1，设备找 `devPeers[1]`。 |

**`struct ncclWorkElemP2p`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`struct ncclWorkElemP2p`（整体）** | ncclSend/ncclRecv 的设备工作项。 | 这里的 P2p 指操作类型，实际 transport 可为 P2P、SHM 或 NET。 [include/devcomm.h](../../src/include/devcomm.h#L737)<br>**代入** 显式 Send/Recv 工作可在本条记录说明数据地址、对端、方向和参与线程。 |
| `struct ncclWorkElemHeader header;` | 工作种类和设备函数入口，kernel 看到类型后解释下方各成员。 | **代入** `GPU` 读 header 的 `P2P` 类型后，按此布局解释工作。 |
| `int32_t peer;` | 这次 Send/Recv 的对端 rank，GPU 用于定位 peer 的 connector。 | **代入** B 接收 A 发的数据时填 `peer`=0，`GPU` 从 B 的 `devPeers[0]` 查。 |
| `void* buff;` | 用户缓冲地址。 | 发送时作为输入，接收时作为输出。<br>**代入** B 的 recv 工作可填 `0x40000000`，接收原语从此位置写用户数据。 |
| `size_t count;` | 该 Send/Recv 工作项的数量。 | 由入队代码按本项的数据分段填写，设备 SendRecv 将工作缓冲视为字节序列。<br>**代入** 若请求收 256 个 `float`，提交给这里的字节数可以是 1,024 B，设备 `P2P` 入口按字节处理。 |
| `int chunkSize;` | 给 SendRecv 设备逻辑的分片大小，按字节使用。 | **代入** 若配置块大小为 131,072 B，这个量给出设备一次分块的步长。 |
| `uint8_t ngroups;` | 同一工作里的线程组数。 | 设备代码据此找本组的工作描述。<br>**代入** 若一个 block 划成 2 个工作组，ngroups 提供组数给设备分工。 |
| `uint8_t warpStart;` | 当前组在 block 中的起始 warp 下标。 | **代入** 起点为 2 时，从 block 的第 2 个 warp 开始给这项工作安排线程。 |
| `uint8_t nWarps;` | 当前组分到的 warp 数，据此确定其中有多少线程参与。 | **代入** 若这项工作分到 2 个 warp，它使用 64 个线程。 |
| `enum ncclWorkElemSubType subType;` | 标明当前项是 Send、Recv 或空项，设备代码据此挑分支。 | **代入** B 的项使用接收子类型，`GPU` 将 buff 当目的地址。 |

</details>

<a name="typed-simple-vars"></a>

<details>
<summary>深入查阅：Simple 原语的指针和线程变量</summary>

**Simple 原语对象的线程、指针和步号成员**。下面这些声明属于模板类。主线 Broadcast 示例里 `T=int8_t`。换成浮点归约时，`T` 才随对应的归约类型取值。

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| `const int tid` | 当前线程在原语使用的线程组内编号，构造后固定，决定它承担等待、发布或搬运角色。 [源码](../../src/collectives/device/prims_simple.h#L72) | **代入** 例如 tid=0 是本原语组第一个线程。它按构造时分配的角色查本组对应的连接。 |
| `int nthreads` | 本原语实际使用的线程数。 [源码](../../src/collectives/device/prims_simple.h#L77) | **代入** 若工作项给 8 个 warp 则此处为 256，用于配置原语角色和同步。 |
| `int nworkers` | 参加搬运的线程数，由 nthreads 和发送发布线程的保留安排计算。 [源码](../../src/collectives/device/prims_simple.h#L82) | **代入** 若发送配置保留最后 32 个线程发布进度，256 个线程中有 224 个进入这组搬运线程。 |
| `const int stepSize` | 协议区两槽之间隔多少个 `T` 元素，由槽的字节容量除以 `sizeof(T)` 得到。 | `connEltsFifo` 按数据类型定位元素，基址加步距时使用元素数。 [源码](../../src/collectives/device/prims_simple.h#L87)<br>**代入** Broadcast 的 T=`int8_t`，524,288÷1=524,288 个元素。槽 2 从基址前进 2×524,288 B。 |
| `Fan fan` | 模板参数 Fan 的实例，保存或给出原语实际有几个收发 peer。 [源码](../../src/collectives/device/prims_simple.h#L92) | **代入** 若 B 此处只有 A 一个发送来源，`fan.nrecv`() 给出 1，原语只需装入一条接收连接。 |
| `int index` | 本线程负责的 peer 顺序编号，用它索引 srcs/dsts 与连接指针。 [源码](../../src/collectives/device/prims_simple.h#L97) | **代入** 对这条唯一的接收边，负责查它的线程 index=0，会填本组的第 0 个相应地址。 |
| `int flags` | 线程角色及功能位集合，例如等待接收、发布接收、启用 offsFifo。 | 代码按位判断执行哪段逻辑。 [源码](../../src/collectives/device/prims_simple.h#L102)<br>**代入** B 的等待接收线程可带 `RoleWaitRecv` 位。条件测试命中时才等待对端写入的数据。 |
| `int group` | 该原语使用 ncclShmem.groups 中哪组临时指针，并参与选择块内同步编号。 [源码](../../src/collectives/device/prims_simple.h#L107) | **代入** 选择 group=0 时，本组线程查 `ncclShmem.groups[0]`，避免混用另一组的指针。 |
| `uint64_t step` | 当前连接轮到第几步。 | 原语加载 `conn->step` 后计算槽号 `step % 8`。例如 2 与 10 都是槽 2，但需要等的进度不同。 [源码](../../src/collectives/device/prims_simple.h#L112)<br>**代入** 从 `conn.step` 取到 2 时，本轮用 2%8=2。发布线程推进到 3，析构时将步号写回连接，供下一次原语使用。 |
| `int * connOffsFifoPtr` | Proxy 填写的共享池偏移数组的首地址。 | 例如取第 2 项得到 6,553,600 B。因为目标基址是 `T*`，先将这个数字除以 `sizeof(T)` 再加到指针。 [源码](../../src/collectives/device/prims_simple.h#L117)<br>**代入** 在 `NET` 共享情形中它先指向偏移数组，读取 [2] 得 6,553,600 B。 |
| `T * userBuff` | 用户输入或输出的元素指针，供输入或输出角色计算本片用户地址。 [源码](../../src/collectives/device/prims_simple.h#L128) | **代入** 本例 B 的输出角色拿到 `int8_t*` 起点 `0x40000000`。若元素下标为 16，地址为 `0x40000010`。 |
| `T * connEltsFifo` | 把协议区基址转换为 `T*` 后得到的指针。在这个基址上加下标时，会跨越下标乘 `sizeof(T)` 的字节数。 | GPU 在这个指针上按元素算当前槽的地址，随后把本片真正的起点放进 `srcs[]` 或 `dsts[]`。 [源码](../../src/collectives/device/prims_simple.h#L133)<br>**代入** `P2P` Write 的 B 接收例将它设为 `0x20531000`。这个 `int8_t*` 再加 2×524,288 个元素，得到槽地址 `0x20631000`。 |
| `int volatile * connSizesFifoPtr` | 一组发送长度数值的地址。 | 发送 GPU 把本片实际字节数写到对应槽。本机 Proxy 取得后按该字节数提交。 [源码](../../src/collectives/device/prims_simple.h#L145)<br>**代入** `NET` A 的发送线程先计算本片长 1,024×`sizeof(int8_t)`=1,024 B，再向该指针的第 2 项写 1,024。 |
| `T * directBuff` | 直达分支选择的用户缓冲元素指针。 | waitPeer() 以它为基址再加元素偏移。 [源码](../../src/collectives/device/prims_simple.h#L150)<br>**代入** 若动作允许直达 B 的输出，它可拿到 A 可访问的 B 用户输出地址，再加输出下标。 |
| `uint64_t volatile * connStepPtr` | 本线程本次应该访问的进度数值的位置。 | B 的等待接收线程令它等于 `conn.tail`，通过 `*connStepPtr` 读是否已经到 3。B 的接收完成线程用的地址则是 `conn.head`，用来写 3 告知已读完。 [源码](../../src/collectives/device/prims_simple.h#L156)<br>**代入** B 等待时指向 `tail` 数字，B 读完发布时由对应线程指向 `head` 数字。 |
| `uint64_t connStepCache` | 刚从进度地址读回的数值。例如 B 等待时先读到 2。 | 等待循环拿该值与 `step+StepPerSlice=3` 比较，达不到就重读地址。这一读数只保存在等待线程的局部状态中。 [源码](../../src/collectives/device/prims_simple.h#L161)<br>**代入** 当缓存读到 2 而本片结束阈值是 3，等待线程继续轮询，读到 3 才往下执行。 |
| `intptr_t dstIx` | 接收目标用户数组内的位置，按元素计，直达目标分支会使用。 [源码](../../src/collectives/device/prims_simple.h#L318) | **代入** 本例 `dstIx`=0 表示写入用户缓冲的首元素。另一个 T=`float` 的直达写例中，若 `dstIx`=256，则跳过 1,024 B。 |
| `intptr_t remoteIx` | 从对端直接取或写用户缓冲时使用的元素索引。 [源码](../../src/collectives/device/prims_simple.h#L318) | **代入** 若走 T=`float` 的直达读分支且 `remoteIx`=256，则在对端用户基址上跳过 256 个 `float`。 |
| `int offset` | 该原语在本次工作内部已经推进过的元素数，参与地址加法。 [源码](../../src/collectives/device/prims_simple.h#L318) | **代入** 本例第一片的 offset=0。若同一项工作拆成多片，每处理完一片按其中 T 元素的个数推进这个偏移。 |
| `int nelts` | 本次准备处理多少个元素，乘 sizeof(T) 后写入网络发送长度槽。 [源码](../../src/collectives/device/prims_simple.h#L318) | **代入** 本例 nelts=1024，元素类型 `int8_t` 占 1 B，所以向发送长度数组登记 1,024 B。 |
| `void ** ptrs` | 当前要填的片段地址数组的起点。 | 接收时选 `srcs`，填本片的读取位置。发送时选 `dsts`，填本片的写入位置。负责搬运的线程同步后才使用它。 [源码](../../src/collectives/device/prims_simple.h#L363)<br>**代入** B 等待接收的一路可让 ptrs 指向本组的 srcs[]，然后把槽地址放到相应一格。 |
| `int sliceSize` | 当前小片的元素数，先从每步容量与步数算初值，再按本次 nelem 调整和截断。 [源码](../../src/collectives/device/prims_simple.h#L577) | **代入** 本例只剩 1,024 个 1 B 元素，搬运量截到 1,024。所在槽的预留容量是 524,288 B。 |

</details>

<a name="simple-piece-vars"></a>

<details>
<summary>深入查阅：Broadcast 的分片变量</summary>

**Ring Broadcast 把用户数组分成当前片时的局部变量**。下面的位置、长度以元素计。等拿到实际 nelem，才用 sizeof(T) 换算字节。

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| `int bid`（`ncclKernel()` 内） | 来自 `blockIdx.x`，本例为 0，用来取设备通道。 | 下表 `runRing()` 的 `bid` 则来自工作项。 [源码](../../src/collectives/device/common.h#L543)<br>**代入** `blockIdx.x`=0 给出 bid=0，从设备通信组取第 0 条通道。 |
| `intptr_t srcIx`（`genericOp()` 内） | 源用户数组里的元素下标，工作组把它加到本地输入地址。 [源码](../../src/collectives/device/prims_simple.h#L542) | **代入** 若 `srcIx`=0，A 的第一片就从用户输入起点 `0x30000000` 读。 |
| `int nelem`（`genericOp()` 内） | 本次原语最多处理多少元素。 | 再按剩余元素截取 `sliceSize`。 [源码](../../src/collectives/device/prims_simple.h#L542)<br>**代入** 本例原语接到 nelem=1024，处理 1,024 个 1 B 元素。 |
| `int SlicePerChunk`（模板参数） | 每个 chunk 有几片，本例为 1。 [源码](../../src/collectives/device/prims_simple.h#L12) | **代入** 模板配置取 1 时，一个 chunk 的本次传送由 1 片完成。 |
| `int StepPerSlice`（模板参数） | 每片推进几步，本例为 1。 [源码](../../src/collectives/device/prims_simple.h#L12) | **代入** 模板配置取 1 时，每做完一片，进度差一整步。 |

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| `const int tid` | CUDA 线程编号，由 threadIdx.x 初始化，交给原语构造。 [源码](../../src/collectives/device/broadcast.h#L86) | **代入** 若当前为 block 的第 0 个线程，tid=0，由原语按这个编号决定它的职责。 |
| `const int nthreads` | 工作项 header 给的是 warp 数，这里乘 WARP_SIZE 得到线程个数。 [源码](../../src/collectives/device/broadcast.h#L91) | **代入** 例如 `header.nWarps`=8 时，此处 nthreads=8×32=256。 |
| `const int bid` | 本通道在这项工作的逻辑分片编号。 | 例子是 0，决定通道取哪个编号的切片。 [源码](../../src/collectives/device/broadcast.h#L96)<br>**代入** 本例 bid=0，乘分片跨度仍为 0，所以通道从当前循环的首元素开始。 |
| `const int nChannels` | 本项工作使用的通道数，算本轮总覆盖的元素数时使用。 [源码](../../src/collectives/device/broadcast.h#L101) | **代入** 本例 `nChannels`=1，当前范围交这一条通道。 |
| `const ssize_t chunkSize` | 协议容量经 sizeof(T) 转成元素，再结合每块步数得到。 | 类型是有符号的 ssize_t。 [源码](../../src/collectives/device/broadcast.h#L112)<br>**代入** 本例 Simple 的 T=`int8_t` 且 `BROADCAST_CHUNKSTEPS`=1，`chunkSize`=524,288÷1×1=524,288 个元素。 |
| `const ssize_t minChunkSizeLL128` | LL128 分片的粒度下限，由线程数乘一个粒度可容纳的元素数得到。 [源码](../../src/collectives/device/broadcast.h#L117) | **代入** 若改用 `LL128` 且仍用 256 线程，源码粒度有 8×15×8÷16=60 B。归一化后每元素 1 B，`minChunkSizeLL128`=256×60=15,360 个元素。 |
| `const ssize_t loopSize` | 一次循环各通道覆盖的总元素数，即 nChannels*chunkSize。 [源码](../../src/collectives/device/broadcast.h#L122) | **代入** 本例每轮覆盖 1×524,288=524,288 个 1 B 元素。实际数据有 1,024 个元素，执行一轮即可。 |
| `const ssize_t size` | 从工作项 args->count 读入的本次总元素数。 [源码](../../src/collectives/device/broadcast.h#L127) | **代入** size=1024，单位是 `int8_t` 元素。本例第一轮做完后 `gridOffset` 将超过 size。 |
| `ssize_t gridOffset` | 当前循环处理范围在用户数组中的起始元素，从 0 开始，每轮增加 loopSize。 [源码](../../src/collectives/device/broadcast.h#L166) | **代入** 首轮 `gridOffset`=0。若数据超过一轮跨度，第二轮才从 `loopSize` 处处理。 |
| `ssize_t realChunkSize` | 当前循环实际给一个通道的分片跨度，由剩余数据量及协议对齐规则计算。 [源码](../../src/collectives/device/broadcast.h#L171) | **代入** 若用 256 个线程，Simple 向上对齐到 (256−32)×8÷1=1,792 的倍数。首轮剩 1,024 个元素，算出跨度 1,792。 |
| `ssize_t offset` | 本通道这片在用户数组里的起点，等于 gridOffset 加 bid*realChunkSize。 [源码](../../src/collectives/device/broadcast.h#L186) | **代入** 本例 offset=0+0×1,792=0，A、B 的用户数组都从起点开始。 |
| `int nelem` | 本片真正处理的元素个数，取分片跨度与剩余个数较小者，后续传给 send()/recv()。 [源码](../../src/collectives/device/broadcast.h#L191) | **代入** 本例 nelem=min(1792,1024−0)=1024，元素各占 1 B，实际搬运 1,024 B。 |

</details>

<a name="transport-code"></a>

### 6.4 从 Host 建链走到 GPU 使用两个地址

<a name="publication"></a>

#### 6.4.1 Host 怎样选实现、填地址、发布到 GPU

普通连接的入口叫 `ncclTransportP2pSetup()`。这个名字里的 P2p 指要建立 rank 与 rank 的连接，内部按拓扑为普通边选择 P2P、SHM、NET 等具体 transport。CollNet 的插件网络边使用 `ncclTransportCollNetSetup()`，它在设备连接表中使用额外的 peer 下标 `nRanks`。

| 顺序 | 源码在调用什么 | 哪条记录接到结果 |
| --- | --- | --- |
| ① 选实现 | `selectTransport()` 取当前方向的 `ncclConnector`，调用各 transport 的 `canConnect()`，保存选中的回调表 | `connector->transportComm` 决定随后调用哪组 `setup/connect/free` |
| ② 准备连接 | `transportComm->setup(...)` 准备本地记录，普通边用 Bootstrap 交换双方描述 | 本端资源留在 `transportResources`，对端收到 `ncclConnect` 中的连接信息。NET 的设备缓冲由后续 Proxy Connect 申请 |
| ③ 填 GPU 地址 | `transportComm->connect(...)` 用对端信息建立映射，或从本机 Proxy 返回的布局中取地址 | 写入 Host `ncclConnector.conn` 的协议区基址与控制区指针 |
| ④ 发到设备表 | 普通边通过 `cudaMemcpyAsync(..., sizeof(struct ncclConnector), cudaMemcpyHostToDevice, ...)` 写对应条目 | B 的接收原语随后可从 `devPeers[0].recv[0].conn` 取得这些指针 |

以已介绍的 `head` 为例，B 的 `p2pRecvConnect()` 打开 A 的发送块，得到 `remDevMem`。然后执行 `recv->conn.head = &remDevMem->head`。④ 搬的是连接记录。进入运行阶段后，GPU 通过记录中的地址更新控制区。源码：[选传输及 Setup](../../src/transport.cc#L99) · [Connect 与复制](../../src/transport.cc#L512) · [B 接收连接给 head 赋值](../../src/transport/p2p.cc#L851) · [CollNet 设备连接](../../src/transport.cc#L809)。

#### 6.4.2 GPU 从哪里得到源和目标

假设 A 是 rank 0，B 是 rank 1，通道 0，连接编号 0，发送 256 个 `float`，共 1,024 B。以 **Ring Broadcast + Simple** 为例，A 就地广播时执行 `prims.send(offset, nelem)`，两卡时 B 是最后一跳，执行 `prims.recv(offset, nelem)`。设本项工作只有通道 0，首轮 `gridOffset=0`，所以 `offset=0`，`ArgsCheck()` 已把内部类型和计数改为 `ncclInt8`、`count=1024`。设备用 `min(realChunkSize, size-offset)` 求得 `nelem=1024`，单位是 1 B 元素。这里的 `offset` 加在用 `int8_t*` 解释的用户基址上。B 从中转区读出这 1,024 B，写入自己的用户输出。 [源码](../../src/misc/argcheck.cc#L168)

| B 搬运时需要什么 | 沿哪行代码反查 | 这行给出了什么 |
| --- | --- | --- |
| 写到哪个用户地址 | `computeColl()` 执行 `work->recvbuff = info->recvbuff`。`runRing()` 读取 `args->recvbuff`，交给 `prims.recv()` | GPU 工作项 `ncclWorkElem` 给出这次的输出起点和元素数。下一次调用可以换一块输出内存 |
| 从哪个中转地址读 | `loadRecvConn()` 取 `ncclShmem.channel.devPeers[0].recv[0].conn`，再取这条连接的 `buffs[SIMPLE]` | 连接给出整个协议区的起点，`waitPeer()` 再算本次槽位置 |
| 何时才能读 | `loadRecvConn()` 让等待接收的线程访问 `conn.tail`。`waitPeer()` 反复读取地址中的值 | 槽 2 的当前步号是 2，例子每片推进一步。`*conn.tail >= 3` 后才过等待条件 |
| 谁真正读写 1,024 B | `genericOp()` 把等待线程算出的中转地址用作 `srcs[0]`，把用户输出地址填到 `dsts[0]`，再调用 `ReduceOrCopyMulti()` | `srcs[]` 和 `dsts[]` 存地址。GPU 搬运线程按这些地址读写数据，完成后 `postPeer()` 更新消费进度 |

源码：[API 构造参数](../../src/collectives/broadcast.cc#L43) · [Host 填用户工作项](../../src/enqueue.cc#L1519) · [Ring 算起点并选择 send/recv](../../src/collectives/device/broadcast.h#L148) · [waitPeer 生成源或目的地址](../../src/collectives/device/prims_simple.h#L318) · [实际搬运与发布](../../src/collectives/device/prims_simple.h#L620)。

~~~mermaid
flowchart TD
  A["建链：selectTransport 选方向函数"] --> B["setup 创建本端资源，交换 ncclConnect 描述"]
  B --> C["connect 绑定 conn.buffs、head 和 tail"]
  C -->|"复制的是整个 ncclConnector 记录"| D["devPeers[0].recv[0] 收到可用地址"]
  U["应用给 recvbuff 与 256 个 float"] -->|"ArgsCheck 得 1024 个 int8_t"| V["computeColl 写入 count=1024 和用户地址"]
  D -->|"waitPeer 等到 tail≥3，再选槽 2"| S["GPU 填 srcs[0] = 中转槽地址"]
  V -->|"prims.recv 以用户输出为目标"| T["GPU 填 dsts[0] = 用户输出地址"]
  S --> W["ReduceOrCopyMulti 读源、写目标，搬 1,024 B"]
  T --> W
  W --> H["postPeer 写 head=3，完成本片"]
~~~

**看图时先跟地址，再跟字节。** `cudaMemcpyAsync()` 在建链阶段搬连接描述。`ReduceOrCopyMulti()` 在通信阶段通过描述中的指针搬用户数据。两条线在同一次 GPU 原语里汇合。

<a name="transport-control-byteflow"></a>

#### 6.4.3 四条交接通路分别搬什么

| 交接通路 | 字节如何传 | 谁接收、收到后做什么 |
| --- | --- | --- |
| **本机 Host ↔ 控制代理** | `ncclProxyConnect()` 选择目标代理 rank，发送传输编号、方向和调用者的本地 rank，返回代理的连接标识。`ncclProxyCall()` 对 Setup 和 Connect 依次发送 `type`、连接标识、`reqSize`、`respSize`、请求内容。仅在 `respSize>0` 时接收回复 | `ncclProxyService()` → `proxyConnSetupConnect()` 按长度收请求并准备回复，`proxyProgressAsync()` 调方向回调。回调通过 `done` 控制何时发回复。P2P 用它传申请量，NET 和 CollNet 用它传建链和映射信息。[控制请求格式](../../src/proxy.cc#L2356-L2488) · [服务收包与分派](../../src/proxy.cc#L2851-L2929) |
| **一个 rank 的 Host ↔ 另一个 rank 的 Host** | 通用建链沿 Bootstrap 套接字传发送 rank、匹配 tag、连接描述。普通边按通道和方向传 `ncclConnect` 数组项。CollNet 接收建链通过 `bootstrapAllGather()` 汇总插件句柄，然后在本机把接收侧回填描述交给发送侧 | 对端用通道和方向的记录调用 Connect，把句柄转换成此进程可用的资源、偏移或地址。[普通边交换](../../src/transport.cc#L466-L532) · [Bootstrap 发送](../../src/bootstrap.cc#L914-L933) · [CollNet 握手](../../src/transport.cc#L715-L829) |
| **Host → GPU** | 建链复制 `ncclConnector`。普通边用 `cudaMemcpyAsync(cudaMemcpyHostToDevice)`，同步建链流。CollNet 插件边用 `cudaMemcpy()`。每次操作再另发工作描述，其中有用户指针、本次计数和通道分片所需参数 | GPU 从 `devPeers[peer].send/recv[connIndex].conn` 取协议区和进度地址，从集合工作项 `ncclWorkElem` 取用户输入、输出和本次工作范围。普通 Send/Recv 的设备项是 `ncclWorkElemP2p`。这两条记录在原语中汇合。[普通边发布](../../src/transport.cc#L511-L539) · [CollNet 发布](../../src/transport.cc#L809-L822) · [设备工作和分派](../../src/collectives/device/common.h#L528-L644) |
| **Host → 运行时数据代理** | `SaveProxy()` 选中有 `proxyProgress` 的连接后，`ncclLocalOpAppend()` 把 `ncclProxyOp` 和代理连接标识写入共享任务池。正常发射路径由 `ncclLaunchProxy()` 调 `ncclProxyStart()` 发布挂起任务，写满 `MAX_OPS_PER_PEER` 时也可提前发布，当前最后一组同 `opCount` 的任务留待下次一起提交 | `ncclProxyGetPostedOps()` → `ProxyAppend()` → `ncclProxyOpToArgs()` 把任务转成代理本地的 `args/sub`，再由 `progressOps()` 执行 `op->progress`。任务携带协议、步数、分片大小等调度信息，代理以后从自己管理的 `connectMap` 和槽位读取地址及数据。[任务写入和选择](../../src/proxy.cc#L884-L1054) · [启动代理](../../src/enqueue.cc#L879-L907) · [运行时入队](../../src/proxy.cc#L1609-L1749) · [本地任务转换](../../src/proxy.cc#L611-L744) |

GPU 把用户数据交出去时，P2P 访问 peer 可达显存，SHM 访问共享页，NET 用代理把本地槽交给后端，CollNet 用代理把一组槽的归约请求交给插件。**申请量由建链布局决定。实际有效长度由本次工作和具体协议决定。** 同一条连接反复执行 1,024 B、32 KiB 或更大的消息，都会按步号复用已有的协议槽或池地址。

<a name="sizes"></a>

### 6.5 把协议容量、槽容量和这次有效长度分开

`computeBuffSizes()` 把协议容量同时写到 Host 的 `comm->buffSizes[]` 和待发布的 `comm->hostDevComm.buffSizes[]`。下面的字节数会交给各 transport 的申请代码。控制结构使用 4,096 B 的 union 占位，`sizeof(ncclSendMem)` 和 `sizeof(ncclRecvMem)` 在这个布局里各是 4,096 B。

| 值在哪里定义 | 本例的算式 | 后面哪一步用 |
| --- | --- | --- |
| LL 默认式用每线程 8 行、512 线程、8 步，每行 `sizeof(ncclLLFifoLine)=16 B` | `8 × 512 × 8 × 16 = 524,288 B` | Setup 分配 LL 协议区 |
| LL128 默认式用每线程 120 个 `uint64_t`、640 线程、8 步 | `120 × 640 × 8 × 8 = 4,915,200 B` | Setup 分配 LL128 协议区 |
| Simple 的 `DEFAULT_BUFFSIZE = 1 << 22` | `4,194,304 B` | Setup 分配 Simple 区，GPU 除以 `NCCL_STEPS=8` 找固定槽距 |
| `count` 与 `datatype` 来自应用调用 | `256 × sizeof(float) = 1,024 B` | GPU 本片只搬 1,024 B，即使槽为 524,288 B |

独占 Simple 的槽距为 `4,194,304 / 8 = 524,288 B`。槽号从 0 到 7，所以槽 2 的起点是协议区基址加 `2 × 524,288 = 1,048,576 B`。这次 Broadcast 的设备原语把基址转成 `int8_t*`，所以 `stepSize=524,288 / 1 = 524,288` 个元素。用元素指针加 `2 × stepSize`，地址同样前进 1,048,576 B。`connIndex=0` 选哪条连接，`step % 8 = 2` 选这条连接里的哪一槽。

![Simple 整区、8 个槽和本次有效数据长度](transport-buffer-diagrams/02-simple-slots.svg)

源码：[协议容量和环境变量](../../src/init.cc#L1053) · [步数与 LL 行定义](../../src/include/devcomm.h#L124) · [控制结构大小来源](../../src/include/comm.h#L92) · [GPU 按 T 计算 stepSize](../../src/collectives/device/prims_simple.h#L1245)。改变 `NCCL_BUFFSIZE`、`NCCL_LL_BUFFSIZE`、`NCCL_LL128_BUFFSIZE` 或走 ARM 默认配置时，回到实际 `comm->buffSizes[]` 重新代入公式。

<a name="transport-allocators"></a>

### 6.6 真正申请内存的是哪个底层函数

| 需要的内存或视图 | 入口与实际调用 | 大小口径 |
| --- | --- | --- |
| P2P 显存块、NET 的显存块或池、CollNet 显存池 | `ncclCudaCalloc<T>()` → `cudaMalloc(ptr, nelem*sizeof(T))` → 在内部流 `cudaMemsetAsync()` 清零并等待完成 | 数据缓冲以 `char*` 传入时，`nelem` 直接按字节记。CUDA IPC 对齐由各调用点在传入前计算。[显存申请](../../src/include/alloc.h#L203-L223) |
| NET 同进程的主机块或主机池、CollNet 主机块或主机池 | `ncclCudaHostCalloc<T>()` → `cudaHostAlloc(..., cudaHostAllocMapped)` → `memset()` | 分配的是可映射主机内存，内含控制结构或协议区。显存地址分支与主机分支在 Proxy Connect 中组合。[主机申请](../../src/include/alloc.h#L40-L57) |
| SHM 共享段、NET 的跨进程发送代理主机块 | 创建者 `ncclShmOpen(create=1)` → `ftruncate()` → `mmap()`。打开者 `ncclShmOpen(create=0)` 对同一文件建立视图。请求 GPU 视图时 `cudaHostRegister()` → `cudaHostGetDevicePointer()` | `shmSize` 用来设文件长度和映射长度。NET 的 `netCreateShm()` 在代理进程创建时可只取 CPU 视图，Host Connect 打开时取 GPU 视图。[共享段](../../src/misc/shmutils.cc#L108-L213) · [NET 创建和导入](../../src/transport/net.cc#L670-L693) |
| 可选 GDRCopy 同步、刷新用显存 | `ncclGdrCudaCalloc<uint64_t>()` → 向 GPU 页大小对齐 → `ncclCudaCalloc()` → `wrap_gdr_pin_buffer()` → `wrap_gdr_map()` | 发送分支传 1 个 `uint64_t`，逻辑 8 B；接收分支传 2 个，逻辑 16 B。函数把映射范围按 **65,536 B** 对齐，并为找到页对齐起点多留一页减 1 字节。这两个例子各请求 **131,071 B** 原始显存、映射 **65,536 B**。有效同步字段只有 8 B，另一个接收字段可用于 flush。该开销独立于网络数据区和普通控制块。[GDRCopy 页大小](../../src/include/gdrwrap.h#L364-L379) · [页对齐及映射](../../src/include/gdrwrap.h#L666-L717) · [NET 条件](../../src/transport/net.cc#L1723-L1742)和[接收条件](../../src/transport/net.cc#L2007-L2028) · [CollNet 发送条件](../../src/transport/coll_net.cc#L1369-L1387)和[接收条件](../../src/transport/coll_net.cc#L1532-L1553) |

**怎样改变量来重算。** `NCCL_BUFFSIZE`、`NCCL_LL_BUFFSIZE`、`NCCL_LL128_BUFFSIZE` 改的是协议区容量，先进入 `computeBuffSizes()`。随后 P2P 按 Read/Write 重算并对齐，SHM 重新相加，NET 独占块按协议落在各内存块，共享 NET 和 CollNet 按自己的池公式计算。对普通 Send/Recv，`ncclProxyComputeP2p()` 用 `Simple/(8×4)` 起算片大小，网络小消息路径会继续缩小它，`NCCL_CHUNK_SIZE` 可覆盖该调度值。共享池申请仍使用 `buffSizes[SIMPLE]` 和通道、槽位常量。源码见 [协议容量来源](../../src/init.cc#L1053-L1147)、[Send/Recv 分片](../../src/proxy.cc#L1233-L1288)与 [NET 共享池申请](../../src/transport/net.cc#L1102-L1158)。

<a name="primitives"></a>

## 7. Simple、LL、LL128 怎样知道“已经收到”

| 协议 | GPU 看哪里 | 为什么要看这里 |
| --- | --- | --- |
| Simple | 等连接的 `tail` 更新，再去数据区加载 | 发送方先完成写入，再发布进度。[P2P 槽 2 算例](#slice-example)中，看到 `tail>=3` 表示第 2 步可读 |
| LL | GPU 读取一行数据的同时，检查里面的 `flag1` 和 `flag2` | 两个标记都得和 `recvStep+1` 对应的预期值一致。这样继续用同一个槽时，可以辨认本轮数据 |
| LL128 | GPU 读取数据行，并检查每行末尾的就绪标记 | 每行 128 B，其中前 120 B 传数据、末 8 B 放标记，接收程序按这些行判断新数据是否到齐 |

**用户数据大小与发送登记长度。** 仍用 256 个 float 举例，用户有效数据都是 1,024 B。Simple 按 1,024 B 登记；LL 的普通非清理步和 LL128 要按自身行格式登记，本文的同量示例各为 2,048 B。初始化时留出的协议区和槽容量仍按[默认协议容量与槽距](#sizes)计算。每一乘、除的来源见下方的「展开协议登记长度和设备原语」。[LL 检查标记](../../src/collectives/device/prims_ll.h#L422) · [LL128 接收原语](../../src/collectives/device/prims_ll128.h#L774)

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

<a name="primitives-types"></a>

### 7.1 LL、LL128 的数据行与原语变量

第一次跟本章的 Simple 算例时，可以从这里往下进入公共函数。需要比较 LL、LL128 时，展开看它们的数据行和设备变量。

<a name="protocol-line-example"></a>

#### 例子 · 复用槽 2 时，LL 和 LL128 怎样识别这次的数据

取 `recvStep[0]=2`，也就是接收方正处理这个连接的第 2 步。现在读的是 `recvBuff[0]` 所指协议区的槽 2。该槽的内存可能残留更早使用时的内容，读到一行之后，要按本次的步数检查协议的标志。

| 查看哪处内存 | 槽 2 里的例子 | 什么时候使用其中的有效字节 |
| --- | --- | --- |
| LL 的 `union ncclLLFifoLine` | 一行 16 B，依次包含 `data1`、`flag1`、`data2`、`flag2`，各 4 B。默认容量 524,288 B ÷ 8，每槽 65,536 B，槽 2 在 LL 区偏移 131,072 B | 当前步期望标志值为 3。两处 flag 都匹配时，使用这行的两份 4 B 数据。后续行照此检查 |
| LL128 的 `uint64_t* recvBuff[MaxRecv]` | 一行 16 个 `uint64_t`，前 15 个保存数据，最后 1 个是标志。默认 LL128 每槽 614,400 B，槽 2 在 LL128 区偏移 1,228,800 B | 负责标志位置的线程按 `recvStep[i]+1` 检查标志，当前期望 3，再使用该行对应的数据 |
| Simple 的 `uint64_t *tail;` | B 的 `conn.tail` 指向接收控制区的进度数字 | Simple 等实际 `tail≥3` 后使用本片。默认槽距 524,288 B，槽 2 在 Simple 区偏移 1,048,576 B |

所以三种协议都能从步号找到槽，之后观察的就绪信息与行布局由协议决定。源码：[LL 计算槽与期望标志](../../src/collectives/device/prims_ll.h#L120) · [LL 读标志](../../src/collectives/device/prims_ll.h#L422) · [LL128 计算槽与期望标志](../../src/collectives/device/prims_ll128.h#L153)。

<details>
<summary>深入查阅：LL 行结构和 LL / LL128 的原语变量</summary>

**`union ncclLLFifoLine`**

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| **`union ncclLLFifoLine`（整体）** | LL 缓冲中 16 B 的布局。真实数据字与发送方写入的标志交替放在同一行。 | 接收 GPU 读取该行后检查两个标志都等于本步的期望值，才能使用同一行的两个数据字。 [include/devcomm.h](../../src/include/devcomm.h#L137)<br>**代入** `LL` 每行留两格数据和两格标志。`GPU` 看见两个标志就绪后才取两格负载。 |
| `uint32_t data1;` | 第一个 32 位数据字。 | **代入** 例如要传两段 32 位值 `0x11` 和 `0x22`，data1 放 `0x11`。 |
| `uint32_t flag1;` | 第一个数据字旁的 32 位进度标志，由发送原语写，接收原语与预期 flag 比较。 | **代入** 在槽 2 第一遍使用时，这格可写 3，等待端拿它与当前预期比较。 |
| `uint32_t data2;` | 第二个 32 位数据字。 | **代入** 在同一行，data2 放 `0x22`，是另一半负载。 |
| `uint32_t flag2;` | 第二个进度标志，接收代码同时检查两个标志。 | **代入** 如果 flag1 已经为 3 而 flag2 还没到 3，接收仍要等待。 |
| `uint64_t v[2];` | 同一行作为两个 uint64_t 查看，适合按两个宽字搬运。 | **代入** `v[0]` 对应第一对数据与标志的 8 B，`v[1]` 对应第二对。 |
| `int4 i4;` | 同一行作为 CUDA int4 向量查看，可一次处理 4 个 32 位字段。 | **代入** 按 `int4` 读取时读到的四个位置依次对应 data1、flag1、data2、flag2。 |

**LL 用哪些有类型的变量定位数据行**。这里寻址的单位是整行 ncclLLFifoLine。

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| `const int stepLines` | 一槽有多少个 LL 数据行，协议字节数先除步数，再除每行字节数。 [源码](../../src/collectives/device/prims_ll.h#L48) | **代入** `LL` 默认 524,288 B ÷8 ÷16=4,096 行。取第 2 槽就跨 8,192 行。 |
| `uint64_t recvStep[MaxRecv]` | 每个输入 peer 的接收步号，用于得到行偏移和期望 flag。 [源码](../../src/collectives/device/prims_ll.h#L94) | **代入** 只有 A 一个接收来源时，B 的 `recvStep[0]`=2，先算自己的第 2 槽。 |
| `uint64_t sendStep[MaxSend]` | 每个输出 peer 的发送步号，用于计算要写的行及标志。 [源码](../../src/collectives/device/prims_ll.h#L98) | **代入** 只有 B 一个发送目标时，A 的 `sendStep[0]`=2，在这格写本步的进度标志。 |
| `union ncclLLFifoLine* recvBuff[MaxRecv]` | 每个接收连接的 LL 协议区行指针基址。 [源码](../../src/collectives/device/prims_ll.h#L102) | **代入** B 的 `recvBuff[0]` 可由自身 `LL` 的 `buffs[0]` 转得，后续按 16 B 一行加上槽偏移。 |
| `union ncclLLFifoLine* sendBuff[MaxSend]` | 每个发送连接的 LL 协议区行指针基址。 [源码](../../src/collectives/device/prims_ll.h#L106) | **代入** A 的 `sendBuff[0]` 可由发给 B 的那条连接取得，`P2P` Write 例中指向 A 能访问的 B 的 `LL` 区。 |
| `uint32_t recvFlag(int i)` | 从第 i 个输入连接的 recvStep 计算 32 位标志。 | 读取 flag1 和 flag2 时都与它比较。 [源码](../../src/collectives/device/prims_ll.h#L179)<br>**代入** B 的第 0 个来源在 step 2 时，通常路径期望 3，两个标志都与它比较。 |

**LL128 用哪些有类型的变量定位数据行**。区域以 uint64_t* 寻址，一整行 16 项，最后一项是标志。

| 源码声明 | 这一项是干什么的 | 源码怎样用 · 代入一项看 |
| --- | --- | --- |
| `const int stepSize` | 一个槽占多少个 uint64_t 存储项，由 LL128 的协议容量换算。 [源码](../../src/collectives/device/prims_ll128.h#L58) | **代入** `LL128` 的 4,915,200 B 每步 614,400 B，换成 uint64_t 得 76,800 个存储项。第 2 槽再乘 2。 |
| `const bool flagThread` | 标记当前线程是否负责处理行的标志位置。 [源码](../../src/collectives/device/prims_ll128.h#L66) | **代入** 源码用 tid % 8 == 7 识别标志线程。例如 tid=7、15 符合。其 16 B 访问覆盖一行末尾两个 64 位位置，最后一个为标志。 |
| `uint64_t recvStep[MaxRecv]` | 每个接收 peer 的绝对步号。 [源码](../../src/collectives/device/prims_ll128.h#L127) | **代入** B 只有 A 一个来源时 `recvStep[0]`=2，该项用于索引本连接 `LL128` 区并计算等待值。 |
| `uint64_t sendStep[MaxSend]` | 每个发送 peer 的绝对步号。 [源码](../../src/collectives/device/prims_ll128.h#L131) | **代入** A 给 B 发的 `sendStep[0]`=2，算出基址后 2×76,800 个 uint64_t 的槽。 |
| `uint64_t* recvBuff[MaxRecv]` | 接收端 LL128 协议区基址。 [源码](../../src/collectives/device/prims_ll128.h#L135) | **代入** 将 B 接收连接的 `buffs[1]` 转为 uint64_t* 后放在第 0 项，这个指针每加 1 前进 8 B。 |
| `uint64_t* sendBuff[MaxSend]` | 发送端 LL128 协议区基址。 [源码](../../src/collectives/device/prims_ll128.h#L139) | **代入** A 的第 0 个输出连接从自己的设备连接项取得 `buffs[1]`，同样把它当 uint64_t 起点。 |
| `uint64_t recvFlag(int i)` | 计算第 i 个接收 peer 当前应见到的标志，即它的 recvStep+1。 [源码](../../src/collectives/device/prims_ll128.h#L205) | **代入** `recvFlag`(0) 在 B 的步号为 2 时返回 3，负责标志的线程等到这个数才可读一行。 |

</details>

<a name="allocation-reference"></a>

## 8. 按一个方向查默认申请量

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

## 9. 按源码变量回查

声明和逐成员说明可直接跳转到[设备连接](#typed-conn-info)、[P2P](#typed-p2p-fields)、[SHM](#typed-shm-fields)、[NET](#typed-net-fields)、[CollNet](#typed-collnet-fields)和[Simple 原语](#typed-simple-vars)。

| 正在看的名字 | 去哪看 | 用一句话先认出来 |
| --- | --- | --- |
| `ncclTransport`、`ncclTransportComm`、`ncclConnector`、`ncclConnect`、`ncclPeer`、`peers`、`devPeers` | [公共结构体](#connector-fields) · [peer 数组例子](#peer-array-example) | Host 选回调，交换建链记录，最后把设备连接表填好 |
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
