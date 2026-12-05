# NCCL 2.12.12 四种 Transport 的中转缓冲区与 GPU 接收

**一条从 rank A 到 rank B 的连接，到底把数据放在哪里？** P2P 通常放在一端 GPU 的显存，SHM 放在 GPU 可访问的主机共享页，NET 在两端各准备本地缓冲，CollNet 则在节点内负责对外通信的 rank 上准备共享的输入、输出区域。GPU 从连接表取出地址，再按协议等待并读取。下面从分配字节数一路追到 GPU 的加载指令。

源码定位以本分支提交 [6a44fae](https://github.com/maxiaoxuxu/nccl2.12.12.1/tree/6a44fae37dcdeca8ff27803bd0b0c6bf64166e10) 为准，版本为 [NCCL 2.12.12，PKG_REVISION=1](../../makefiles/version.mk)。页内行号针对这个分析分支的带注释源码。容量示例按默认环境变量静态推导。

- [先算大小和数量](#sizes)
- [Host 怎样把地址传给 GPU](#publication)
- [P2P](#p2p) · [SHM](#shm) · [NET](#net) · [CollNet](#collnet)
- [GPU 到底用什么接收](#primitives)

<a name="sizes"></a>
## 1. 先看缓冲区里有什么，怎么算容量

用 **rank A 发送给 rank B** 作为固定方向。`channelId` 是通道号，`connIndex` 是同一 peer 下的连接槽位号。一条逻辑边包含 A 的 `send[connIndex]` 和 B 的 `recv[connIndex]`。这些连接在实际建链时分配资源，计算全 rank 占用时应按已建链的方向和槽位统计，再合并共享池。

| 名称 | 源码字段 | 用途 |
| --- | --- | --- |
| 用户缓冲 | `ncclWorkElem.sendbuff / recvbuff` | 应用的输入、输出张量。算法通过用户数据偏移找到当前元素 |
| 协议缓冲 | `ncclConnInfo.buffs[protocol]` | GPU 用来交换当前片的数据地址。一个协议区域可以切成多个循环使用的槽 |
| 发送控制区 | `ncclSendMem` | `head` 表示消费或回收进度，P2P 另用 `ptrExchange` 和 `redOpArgExchange` 交换直达信息 |
| 接收控制区 | `ncclRecvMem` | `tail` 表示已发布的数据进度，网络路径会用 `sizesFifo[]` 和 `offsFifo[]` 交换每槽字节数和字节偏移 |
| 注册句柄 | NET 的 `mhandles[]`、CollNet 的 `sendMhandles[] / mhandles[]` | Host 网络后端使用。GPU 用虚拟地址读写，通过进度字段或协议标志判断数据可用 |

`ncclSendMem` 和 `ncclRecvMem` 各有一个 `MEM_ALIGN = 4096` 字节的 union 成员。本版常用的 64 位 ABI 下二者各 **4,096 B**。`computeBuffSizes()` 根据 CPU 架构与环境变量求值，同时写入 `comm->buffSizes[p]` 和 `comm->hostDevComm.buffSizes[p]`。`NCCL_STEPS = 8`。普通独占缓冲里，一个 step 的存储量就是协议容量除以 8。`step` 是进度计数，`step % NCCL_STEPS` 才是循环槽号。

| `p` | `comm->buffSizes[p]` 默认计算 | 协议容量 | 每 step 存储量 | 覆盖变量 |
| --- | --- | ---: | ---: | --- |
| 0 · LL (Low Latency) | `8 × 512 × 8 × sizeof(ncclLLFifoLine)`，每行 16 B | 524,288 B | 65,536 B | `NCCL_LL_BUFFSIZE` |
| 1 · LL128 (Low Latency 128) | `120 × 640 × 8 × sizeof(uint64_t)` | 4,915,200 B | 614,400 B | `NCCL_LL128_BUFFSIZE` |
| 2 · Simple | `1 << 22`，ARM 分支为 `1 << 20` | 4,194,304 B，ARM 1,048,576 B | 524,288 B，ARM 131,072 B | `NCCL_BUFFSIZE` |

三协议默认 x86-64 总容量为 **9,633,792 B**。LL、LL128 的容量包含行内标志。LL 每 16 B 线路存放 8 B 数据和两个 32 位标志，LL128 每 128 B 协议行存放 120 B 数据和 8 B 标志。槽容量是可反复使用的空间，实际每次写入的片长度由算法、step 数和剩余数据决定。

源码：[常量与控制区](../../src/include/comm.h#L55) · [协议编号与行格式](../../src/include/devcomm.h#L93) · [容量计算](../../src/init.cc#L1053) · [连接字段](../../src/include/devcomm.h#L314) · [数据切分示例](14_Host代理_GPU数据传输与分片.md)

### 1.1 四种 Transport 的分配对照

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

<a name="publication"></a>
## 2. 四种 Transport 共用的 Host 到 GPU 交接

`struct ncclTransport` 有 `name`、`canConnect`、`send` 和 `recv`。后两者是回调表 `ncclTransportComm`，分别定义分配、连接、释放和可选的 Proxy 回调。普通 rank 边由 `selectTransport()` 对当前方向选取可连接的 transport，表顺序为 P2P、SHM、NET、CollNet。一般的跨机连接会由 NET 接受。源码的 CollNet `canConnect()` 直接置 1，数组扫描也包含它。集合网络正常建链走独立的 `ncclTransportCollNetSetup()`，建立到 `nRanks` 号伪 peer 的连接。

| 阶段 | 数据赋给谁 | 源码 |
| --- | --- | --- |
| 建连接表 | `initChannel()` 分配 Host `channel->peers[nRanks+1]`、GPU `channel->devPeers[nRanks+1]`，为 CollNet 网络端点留出最后一个 peer | [channel.cc](../../src/channel.cc#L58) |
| `setup()` | 先给 `connector->transportComm` 赋回调表，再由回调填资源和小结构 `ncclConnect`。经 bootstrap 收发的是连接信息，例如文件名或句柄 | [transport.cc](../../src/transport.cc#L99) · [bootstrap 交换](../../src/transport.cc#L487) |
| `connect()` | 打开映射、建立后端连接，再填 Host `channel->peers[peer].send/recv[connIndex].conn` | [transport.cc](../../src/transport.cc#L512) |
| 把连接复制到 GPU | 普通连接各执行一次 `cudaMemcpyAsync(..., sizeof(ncclConnector), cudaMemcpyHostToDevice, transportSetupStream)`，最后同步该 stream；CollNet 把 connector 同步拷贝到 `channel->devPeers[nRanks]` 的相应方向槽位 | [普通连接复制](../../src/transport.cc#L512) · [CollNet 连接复制](../../src/transport.cc#L809) |
| 把表入口交给 kernel | `devCommSetup()` 分配 `ncclDevCommAndChannels`，复制 channel 和 `hostDevComm`。channel 中的 `devPeers` 指向此前分配的显存。`argsptrs[0]` 指向 Host 保存的 `comm->devComm` 参数值 | [devCommSetup](../../src/init.cc#L633) · [kernel 参数](../../src/init.cc#L539) · [发射处](../../src/enqueue.cc#L834) |
| 设备取地址 | `ncclKernel()` 按 `blockIdx.x` 取 channel，把 device comm 和 channel 描述符放入 CUDA shared memory `ncclShmem`。原语取 `ncclShmem.channel.devPeers[peer].recv[connIndex].conn` 等字段，实际数据仍从这些字段指向的内存读取 | [kernel](../../src/collectives/device/common.h#L528) · [Simple 原语构造](../../src/collectives/device/prims_simple.h#L1245) |

P2P 操作也可在预连接阶段补建 connector，直接更新设备 `devPeers` 表内的对应条目。`conn.buffs[]` 装的是 GPU 可用的地址值。Host 的 `transportComm`、`transportResources`、`proxyConn` 随整条 connector 复制，但 GPU 原语消费的是其中的 `conn` 子结构。用户张量地址另由工作项传入，`ncclShmem` 内也只有工作和连接描述等设备执行需要的元数据。

~~~mermaid
flowchart TD
  S["每个 Transport 的 setup 和 connect"] --> H["Host peers 中的 ncclConnector.conn"]
  H -->|"H2D 复制 connector"| D["GPU devPeers 表"]
  K["kernel 取本 block 的 channel"] --> P["原语按 peer 和 connIndex 找设备 conn"]
  D --> P
  P -->|"用 buffs 和槽号求地址"| B["显存或映射的主机页"]
~~~

<a name="p2p"></a>
## 3. P2P (Peer-to-Peer) · 两个 GPU 访问同一块协议缓冲

### 3.1 分配多大、在哪里分配

1. `p2pCanConnect()` 先检查 `hostHash`、`shmDev`，再查拓扑和 CUDA peer access。`p2pGetInfo()` 返回 `useRead` 与 `intermediateRank`。拓扑对 `PATH_NVL` 且两端 compute capability 均为 80 的路径默认选择 Read，`NCCL_P2P_READ_ENABLE` 可覆盖。`graph && connIndex == 1` 时，setup 两端将 `info->read` 设为 0。
2. `p2pSendSetup()` 把一份 `p2pSendResources` 挂在 `send->transportResources`。基础 `sendSize = sizeof(ncclSendMem)`，仅 Read 模式追加 `buffSizes[NCCL_PROTO_SIMPLE]`。`p2pRecvSetup()` 同样创建 `p2pRecvResources`，从 `sizeof(ncclRecvMem)` 起累加协议容量，Read 时排除 Simple。两端都用 `ALIGN_SIZE(size, CUDA_IPC_MIN)` 向上对齐到 **2 MiB**。
3. `info->rank` 为当前 connector 所在 rank，存在 `intermediateRank` 时改为中间 GPU 所在 rank。`ncclProxyConnect(..., TRANSPORT_P2P, 方向, info->rank, ...)` 把 Setup 请求和字节数交给相应 Proxy。`p2pProxySetup()` 调 `ncclCudaCalloc()`，内部分配 `cudaMalloc` 并清零；`p2pBuff.directPtr` 返回分配地址、`p2pBuff.devIpc` 保存 `cudaIpcGetMemHandle()` 的结果，Proxy 的 `connection->transportResources` 保存所有者地址以供释放。
4. `p2pMap()` 把 setup 得到的本端资源映射到 `resources->devMem`。`connect()` 再拿对端 `p2pConnectInfo`，将对端资源映射为本进程的 `remDevMem`。同进程时异卡先 `cudaDeviceEnablePeerAccess()`，随后使用 `directPtr`。跨进程时用 `cudaIpcOpenMemHandle(..., cudaIpcMemLazyEnablePeerAccess)`，得到当前进程有效的 device 指针及待关闭的 IPC 映射。间接 P2P 走同一个映射逻辑，分配位置由 `info->rank` 决定，可以在第三张卡上。P2P 回调表没有 `proxyProgress`，建链时由 Proxy 申请显存，数据阶段由 GPU 原语推进。

源码：[能力检查](../../src/transport/p2p.cc#L227) · [拓扑默认 Read 条件](../../src/graph/paths.cc#L1030) · [选择 Read 与地址映射](../../src/transport/p2p.cc#L370) · [Send Setup](../../src/transport/p2p.cc#L513) · [Recv Setup](../../src/transport/p2p.cc#L637) · [分配与 IPC 导出](../../src/transport/p2p.cc#L961) · [CUDA 分配助手](../../src/include/alloc.h#L212)

### 3.2 分配结果赋给谁，GPU 从哪里读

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

接收端显存块具体怎样摆放，可以从分配基址向后数。以下是默认 x86-64 的 **P2P Write**。区间左端含、右端不含，图中各块按地址排序。

~~~mermaid
flowchart LR
  H["控制区 · 0 至 4,096 B"] --> L["LL · 4,096 至 528,384 B"]
  L --> Q["LL128 · 528,384 至 5,443,584 B"]
  Q --> S["Simple · 5,443,584 至 9,637,888 B"]
  S --> P["2 MiB 对齐余量 · 至 10,485,760 B"]
~~~

以默认 Simple 且 `step % 8 = 2` 为例，槽内基址偏移为 `2 × 524,288 = 1,048,576 B`。Write 时，A 将数据写到 B 分配块的 `4,096 + 524,288 + 4,915,200 + 1,048,576 = 6,492,160 B` 处，B 从自己同一段读。Read 时，A 写到自己的分配块 `4,096 + 1,048,576 = 1,052,672 B` 处，B 的 Simple 接收原语通过 peer/IPC 映射读 A 的显存。两种模式都由发送者发布 `tail`，由接收者消费后推进 `head`。

`p2pMap()` 的跨 GPU 映射、`info->read` 的协议缓冲所有者选择，以及 `Primitives` 的 **用户缓冲直达**是不同的判断。建链仍按上面的公式申请协议缓冲。满足 direct 条件的 Simple 原语，可通过 `ptrExchange` 或已准备的 IPC 用户地址使用 `directBuff`。Direct Write 让发送 GPU 写对端用户输出，Direct Read 可以从源 GPU 用户缓冲拉取。这个版本的 direct 条件受 `conn.direct`、编译模板参数、`regUsed` 和连接索引约束。用户缓冲的 IPC 注册流程在 `ncclRegBuffAndExchange()`，只在符合条件的 CollNet CUDA Graph 路径走到。

释放时 connector 的 `p2pSendFree/p2pRecvFree` 关闭其打开的 IPC 映射，`p2pProxyFree` 在分配侧释放原始显存。

源码：[Send Connect](../../src/transport/p2p.cc#L733) · [Recv Connect](../../src/transport/p2p.cc#L813) · [释放回调](../../src/transport/p2p.cc#L879) · [用户缓冲注册](../../src/enqueue.cc#L1774) · [Simple 的地址选择](../../src/collectives/device/prims_simple.h#L354)

<a name="shm"></a>
## 4. SHM (Shared Memory) · 两个 GPU 访问同一份主机共享页

`shmCanConnect()` 要求 `NCCL_SHM_DISABLE` 未禁用、两端 `hostHash` 相同且 `shmDev` 相同。发送端 `shmSendSetup()` 只申请 `sizeof(ncclSendMem)`，接收端 `shmRecvSetup()` 申请 `sizeof(ncclRecvMem) + sum(buffSizes[p])`。默认两段合计 **9,641,984 B**。每个方向的 bootstrap 信息 `shmConnectInfo` 只需文件名后缀和 `shmSize`。

1. `ncclShmOpen(..., create=1)` 创建 `/dev/shm/nccl-XXXXXX` 临时文件。此分支 `ncclShmSetup()` 实际用 `mkstemp()`、`ftruncate()`、`mmap(..., MAP_SHARED)`、`close()`，创建时再清零。
2. `cudaHostRegister(ptr, shmSize, cudaHostRegisterMapped)` 注册已经映射的主机地址，`cudaHostGetDevicePointer()` 返回 GPU 能解引用的地址。两个视图分别赋给 `resources->hostMem` 和 `resources->devHostMem`。
3. `connect()` 用对端给的名字和长度重新 `open + mmap + register`，保存 `remHostMem / devRemHostMem`，随后 `ncclShmUnlink()` 删除文件名。当时两端已打开的映射仍有效。创建与打开的是同一份物理共享页，每端有自己的地址视图。
4. A 的 `send->conn.buffs[p]` 取 `(char*)(devRemHostMem+1)+offset`，B 的 `recv->conn.buffs[p]` 取 `(char*)(devHostMem+1)+offset`，各自按 `buffSizes[p]` 递增。`head` 指向 A 的发送段，`tail` 指向 B 的接收段。公共建链流程把 connector 复制进 `devPeers`。
5. A 的 GPU store 直接写入 B 的共享主机页，B 的 GPU load 从映射后的同一页读。Simple 按 `tail/head` 周转，LL/LL128 按行内标志接收。SHM 的回调表没有 Proxy 数据推进。释放时 `ncclShmClose()` 做 `cudaHostUnregister()` 和 `munmap()`。

~~~mermaid
flowchart TD
  A["A 创建发送共享段 · 4 KiB · head 在这里"] --> AH["A/B 各自映射发送段"]
  B["B 创建接收共享段 · 4 KiB 控制区和三个协议区域"] --> BH["A/B 各自映射接收段"]
  AH --> G["GPU A 与 GPU B 通过 conn.head 管理回收"]
  BH --> S["GPU A 用 devRemHostMem 写接收槽"]
  BH --> R["GPU B 用 devHostMem 读同一接收槽"]
  S -->|"Simple 发布 tail 或写协议行标志"| R
~~~

源码：[SHM 选择](../../src/transport/shm.cc#L131) · [创建两端资源](../../src/transport/shm.cc#L187) · [映射和注册](../../src/misc/shmutils.cc#L108) · [发送端赋值](../../src/transport/shm.cc#L333) · [接收端赋值](../../src/transport/shm.cc#L410) · [释放](../../src/misc/shmutils.cc#L258)

<a name="net"></a>
## 5. NET (Network) · 两端分别申请本地缓冲，由网络搬运数据

NET 是 `struct ncclTransport` 的一种。内置 IB、内置 Socket 与外部插件是 `ncclNet` 函数表的后端选择，共用本节的 `netTransport` 建链和设备交接逻辑。`ncclTopoCheckGdr()` 分开判定发送侧能否让 NIC 读显存、接收侧能否让 NIC 写显存。两端可以得到不同的 `useGdr`。

### 5.1 Setup 选模式，Proxy Connect 才分配和注册数据区

1. `sendSetup()/recvSetup()` 选网卡、计算 `req.shared`、`req.useGdr`、`netDev`、`channelId` 等，再连接 Proxy。`graph != NULL` 时采用独占缓冲，`graph == NULL` 时 `NCCL_NET_SHARED_BUFFERS` 可覆盖，默认共享。普通 Ring/Tree 建图连接走独占缓冲，未传图的 Send/Recv 预连接通常用共享缓冲。
2. 发送侧 `ncclTopoGetNetDev()` 可选本地其他 `proxyRank`，例如 PXN（由另一张 GPU 所在的本地 Proxy 使用其邻近 NIC）。接收侧选本 rank 的 Proxy。`sendProxySetup()` 保存 `sendResources`，`recvProxySetup()` 保存 `recvResources` 并调用 `ncclNetListen()`。bootstrap 将接收侧 `ncclNetHandle_t` 交给发送端、将发送侧 `proxyRank` 交给接收端。
3. `sendProxyConnect()` 调用 `ncclNetConnect()`，`recvProxyConnect()` 调用 `ncclNetAccept()`。后端尚未返回有效连接时，`done=0` 以后续推进再试，缓冲布局在连接就绪后构造。满足 `shared`、`maxRecvs > 1` 和 `NCCL_NET_SHARED_COMMS` 等条件时可复用后端连接。共享后端连接和共享数据池各自有作用域。
4. `NCCL_NET_MAP_ADD_POINTER()` 先把每个区域编码成 **bank 编号和字节偏移**，同时累加独占 bank 请求量。`NCCL_NET_MAP_GET_POINTER(map, cpu/gpu, ...)` 用相应的 `cpuPtr` 或 `gpuPtr` 加偏移来恢复地址。对于显存，Proxy 侧的 `cpuPtr` 字段可以保存用于向注册/网络 API 传参的 CUDA 地址，CPU 并不因此可以直接解引用该显存。
5. 独占 device bank 用 `ncclCudaCalloc()`。同进程的 host bank 用 `ncclCudaHostCalloc()`，内部使用 `cudaHostAllocMapped` 并清零。发送侧跨进程 Proxy 的独占 device bank 先按 `CUDA_IPC_MIN` 对齐，再导出 CUDA IPC 句柄，host bank 用 `netCreateShm()` 建共享文件。Host connector 收到 map 后，通过 `netMapShm()` 恢复 CPU/GPU 地址，通过 `cudaIpcOpenMemHandle()` 打开独占或共享显存。共享显存映射在 `comm->proxyState.sharedDevMems[]` 缓存。使用主机数据共享池的跨进程 Proxy 在 `sharedBuffersInit()` 被拒绝。接收侧要求 `map->sameProcess`。
6. 为每个非空 `resources->buffers[p]` 调用 `ncclNetRegMr(netSendComm/netRecvComm, ptr, buffSizes[p], NCCL_PTR_HOST 或 NCCL_PTR_CUDA, &mhandles[p])`。Proxy 保存这组地址、长度和注册句柄。注册成功后回传 `connectMap`，Host connector 用 GPU 视图填连接。

源码：[NET 后端选择](../../src/net.cc#L526) · [两端 Setup](../../src/transport/net.cc#L534) · [接收 Proxy Listen](../../src/transport/net.cc#L1438) · [bank 宏](../../src/transport/net.cc#L74) · [Send Proxy Connect](../../src/transport/net.cc#L1607) · [Recv Proxy Connect](../../src/transport/net.cc#L1898) · [主机页分配助手](../../src/include/alloc.h#L48)

### 5.2 独占 bank 的精确公式

两端各有自己的 `sizeof(ncclSendMem) + sizeof(ncclRecvMem) = 8,192 B` 控制区，始终放在本端 host bank。普通连接两边的 `conn.buffs[p]` 指向各自本地 Proxy 提供的可访问区域。

| 方向 | `useGdr` | Host bank 组成 | Device bank 组成 |
| --- | --- | --- | --- |
| Send | 0 | LL + LL128 + Simple + 两个控制结构 | 0 |
| Send | 1 | **LL** + 两个控制结构 | LL128 + Simple |
| Recv | 0 | LL + LL128 + Simple + 两个控制结构 | 0 |
| Recv | 1 | 两个控制结构 | **LL + LL128 + Simple** |

发送端 LL 始终放在主机页，`sendProxyProgress()` 会直接检查每行的两个标志。发送 LL128 在主机页时也会检查行尾标志，GDR 显存模式则走已有的发布条件。每端可以是一块主机分配，也可以是一块主机分配加一块显存分配。三个协议段各注册一次，和 `cudaMalloc` 的调用次数是两件事。

### 5.3 共享池的槽位、长度和赋值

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

### 5.4 注册到底注册给谁

| 后端 | 注册回调和返回结果 | 运行时如何接收 |
| --- | --- | --- |
| 内置 IB | `ncclNetRegMr() → ncclIbRegMr()` 按系统页计算起点和页数，在同一网络设备的缓存里按相同页起点与页数匹配。缓存未命中调用 `ibv_reg_mr` 或支持 Relaxed Ordering 时的 `ibv_reg_mr_iova2` 封装，返回 `ibv_mr*` 并保存到 `mhandles[p]` | `ncclIbIrecv()` 向接收 QP 投递用于完成通知的 receive WR，并由 `ncclIbPostFifo()` 把目标地址、大小、tag、`rkey` 等发布到发送端。发送 `ncclIbIsend()/ncclIbMultiSend()` 用本地 `lkey` 和对端 `rkey` 提交 RDMA Write，最后的 Write with Immediate 配合接收完成。`ncclIbTest()` 轮询 CQ |
| 内置 Socket | `ncclSocketRegMr()` 只检查 `NCCL_PTR_HOST`，接受主机指针。此回调没有 verbs MR | `ncclSocketIrecv()` 存下目标 host 地址和上限，`ncclSocketTest()` 推进 socket 头部及负载，将数据收进该地址。GPU 随后读映射页 |
| 外部 `ncclNet` 插件 | NCCL 传入指针、字节数、地址类型和输出句柄位置，具体注册由插件实现 | NCCL 通过插件 `irecv/test/iflush` 等推进，数据面的内部实现由插件决定 |

NCCL 的注册调用次数和 IB 新建 MR 的数量是两个指标。共享池用同一页范围时可命中缓存，增加引用数。IB 后端为地址发布 FIFO、接收 flush 等准备的内部 MR 也应单独统计。连接释放在 Proxy free 回调里按协议注销句柄，释放独占 bank 或归还共享池引用。IB `ncclIbDeregMr()` 引用归零时才注销缓存 MR。

源码：[NET 注册封装](../../src/include/net.h#L147) · [IB 注册缓存](../../src/transport/net_ib.cc#L2616) · [IB 数据发送](../../src/transport/net_ib.cc#L2887) · [IB 接收](../../src/transport/net_ib.cc#L3470) · [IB CQ](../../src/transport/net_ib.cc#L3729) · [Socket 接收](../../src/transport/net_socket.cc#L1781) · [Socket 注册](../../src/transport/net_socket.cc#L1710) · [NET Proxy 释放](../../src/transport/net.cc#L2099)

### 5.5 一片 Simple 数据从 GPU A 送到 GPU B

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
- **接收端** `recvProxyProgress()` 用 `ptrs[]/sizes[]/tags[]/mhandles[]` 提交 `ncclNetIrecv()`。独占地址是 `localBuff + buffSlot * stepSize`。共享地址是 `localBuff + offset`，同一 `offset` 先写到 `offsFifo`。`ncclNetTest()` 完成后，只有总长度大于 0、Simple 且该组启用 GDR 时进入可见性处理。若有 `gdcFlush`，x86-64 通过 CPU 的 PCIe 读做 flush，否则调用 `ncclNetIflush()` 并在有待完成请求时继续等 `test`。随后才向 GPU 发布 `recvTail`。
- **GPU B** 从 `devPeers[A].recv[connIndex].conn` 取 B 本地的 `buffs[p]`。Simple 读 `tail`，按槽地址加载数据。无 GDR 时它直接从映射的主机页加载，有 GDR 时从 GPU 可访问的显存加载。LL/LL128 用行内标志确认数据就绪。CPU Proxy 检查 B 的 `head` 后回收 slot。

源码：[NET Send Proxy 进度](../../src/transport/net.cc#L2411) · [NET Recv Proxy 进度](../../src/transport/net.cc#L2976) · [接收投递](../../src/transport/net.cc#L3143) · [可见性处理](../../src/transport/net.cc#L3308) · [发布 tail](../../src/transport/net.cc#L3425)

<a name="collnet"></a>
## 6. CollNet (Collective Network) · 插件直接接收归约结果

CollNet transport 是节点内 head GPU 通往集合网络的边。本版由插件提供 `ncclCollNet`，需要初始化判定支持并启用 `NCCL_COLLNET_ENABLE=1` 等条件。下文只讲 head 与网络的连接。本机 GPU 之间的 scatter/reduce、broadcast/gather 用的是各自建立的普通连接，也可能走 P2P/SHM。

### 6.1 谁负责 setup，如何分配、注册和回传

1. `initTransportsRank()` 为各 channel 的 head 调用 `ncclTransportCollNetSetup()`，先 Recv 再 Send。网络伪 peer 的索引是 `nRanks`。本版枚举 `collNetRecv=0`、`collNetSend=1`，因此主要对应设备 `devPeers[nRanks].recv[0]` 和 `devPeers[nRanks].send[1]`。参与者用 bootstrap 聚合 CollNet handle，失败通过 `ncclTransportCollNetCheck()` 等路径禁用 CollNet 并使用可用的普通算法。
2. `recvSetup()/sendSetup()` 选 `netDev`、分别判定 `useGdr`，把请求发给本 rank 的 Proxy。`recvProxySetup()` 获取 `sharedListen()` 的集合网络句柄，`sendProxySetup()` 保存发送参数。`recvProxyConnect()/sendProxyConnect()` 用 `sharedConnect()` 获取或复用 `collNetComm`。
3. 成功连接后，两个方向各调用一次 `ncclCudaHostCalloc()` 创建 **8,192 B** 控制 bank，各包含 `ncclSendMem` 与 `ncclRecvMem`。`sharedBuffersInit()` 使用 `comm->proxyState.progressState.collNet`。实际启用 GDR 时取 `cudaBuff`（`ncclCudaCalloc`），否则取 `hostBuff`（`ncclCudaHostCalloc`）。同一类型按需只分配一次，每个物理池的请求量是 `2 * comm->nChannels * comm->buffSizes[NCCL_PROTO_SIMPLE]`。如果收发判定选了不同的内存类型，两种池都可能分配，各自仍按完整公式申请。`nChannels=8`、默认 Simple 时，每个池 **64 MiB**。
4. 两端各自把 `map->offsets.buffs[SIMPLE]` 绑定到共享 bank，调用 `collNetRegMr(collNetComm, poolBase, poolSize, HOST 或 CUDA, &handle)` 对整个池注册。Recv 句柄写入 `resources->mhandles[SIMPLE]`，Send 自己的句柄写入 `resources->sendMhandles[SIMPLE]`。`recvProxyConnect()` 把接收侧的 `reqFifo` 和 `mhandles[]` 经 `collNetSendConnectInfo` 回传给发送侧，发送侧保存为 `reqFifo`、`recvMhandles[]`，供 `collNetIallreduce()` 同时使用源和目的注册句柄。`reqFifo` 是 Recv Proxy 资源对象内的数组，传的是 Host 请求槽地址。
5. CollNet Host/Proxy 同进程，Proxy connect 返回 `&resources->map`。Host `sendConnect()/recvConnect()` 从 map 生成 GPU `conn.buffs[SIMPLE]`、`head`、`tail`、`offsFifo`，发送端还填 `sizesFifo` 并初始化为 `-1`。连接复制进 `channel->devPeers[nRanks]`。可选 GDRCopy 与普通 NET 的同步路径一样分配发送侧 1 个或接收侧 2 个控制字段。Proxy free 调用 `collNetDeregMr()`，共享池的销毁由 `sharedBuffersDestroy()` 用 `state->size` 避免重复执行。

源码：[CollNet 初始化](../../src/init.cc#L2070) · [虚拟网络 peer 与连接复制](../../src/transport.cc#L739) · [发送注册](../../src/transport/coll_net.cc#L1318) · [接收注册和句柄交接](../../src/transport/coll_net.cc#L1491) · [GDRCopy 控制字段](../../src/transport/coll_net.cc#L1369) · [插件注册接口](../../src/include/coll_net.h#L134)

### 6.2 共享池如何分区，GPU 怎样接收归约结果

CollNet 只支持 Simple。每池有发送和接收两个半区，半区各有 8 个 step，每个 step 给 `nChannels` 个通道预留空间。`sharedBuffersGet()` 计算 `slotSize = buffSizes[SIMPLE] / 8`，`offset = ((type * 8 + slot) * nChannels + channel) * slotSize`。`type=0` 是发送，`type=1` 是接收。实际进度按每组最多 **8 个 sub** 处理。组起点 + `subInGroup * args->chunkSize` 取得组内紧凑地址。**池预留槽容量与实际 group 里每份结果的字节跨度要分别看。**

~~~mermaid
flowchart TD
  P["Simple 池 · 2 × nChannels × buffSizes[SIMPLE]"] --> S["发送半区 · type 0 · 8 个 step"]
  P --> R["接收半区 · type 1 · 8 个 step"]
  S -->|"GPU 用 offsFifo 写本地归约数据"| I["插件 iallreduce · 同时接收两个地址和注册句柄"]
  I -->|"结果写入 reqFifo 指定位置"| R
  R -->|"Proxy 发布 offsFifo 和 tail"| G["GPU head 用 Simple 原语读取结果"]
~~~

接收这一片的完整次序如下。

1. **Recv Proxy 安排结果地址。** `recvProxyProgress()` 在接收半区计算组起点，把 `localBuff + offset` 放进 `reqFifo[group][buffSlot].recvBuff`。为防止覆盖前一片，按 group 和 step 管理可同时使用的槽位。
2. **Send Proxy 让本地 GPU 写入。** `sendProxyProgress()` 写发送侧 `offsFifo[buffSlot]`，发布 `head`，等待 GPU 写好该片的 `sizesFifo` 和 `tail`，然后检查 Recv Proxy 是否发布了 `recvBuff`。
3. **集合网络归约并写回。** 每组最后一个 sub 提交 `collNetIallreduce(collNetComm, sendAddress, recvBuff, count, dtype, redOp, sendMhandle, recvMhandle, request)`。`count` 由该组字节数除以元素字节数得出。完成时 `collNetTest()` 后清空 `reqFifo[group][buffSlot].recvBuff`，以此通知 Recv Proxy。
4. **Recv Proxy 把已完成槽交给 GPU。** 观察到 `recvBuff == NULL` 后，对非空 GDR 结果走可见性处理（`collNetIflush()` 或 GDRCopy 读）。结果可读后写 `offsFifo[buffSlot]`，执行同步屏障并推进 `tail`。GPU 用 `head` 反馈消费进度。
5. **GPU 原语从网络伪 peer 读取。** `RunWork<ncclFuncAllReduce, ..., NCCL_ALGO_COLLNET, NCCL_PROTO_SIMPLE>` 使用 `tree->out` 指向网络伪 peer。在 broadcast 线程组用连接号 0。若有下行 peer，`recvCopyDirectSend()` 从网络结果缓冲取数据，复制到本地输出并向机内后继发送。无下行 peer 则用 `recv()` 将结果写入本地输出。网络结果缓冲由 Simple 原语 `waitPeer()` 以 `buffs[SIMPLE] + offsFifo[step % 8]` 的字节地址读取。

源码：[池大小与分区](../../src/transport/coll_net.cc#L1097) · [Send Proxy 提交归约](../../src/transport/coll_net.cc#L2008) · [Recv Proxy 给插件结果地址](../../src/transport/coll_net.cc#L2317) · [Recv Proxy 发布结果给 GPU](../../src/transport/coll_net.cc#L2445) · [tree->out 赋值](../../src/graph/connect.cc#L733) · [CollNet 设备 AllReduce](../../src/collectives/device/all_reduce.h#L1302) · [插件接口](../../src/include/coll_net.h#L172)

<a name="primitives"></a>
## 7. GPU 到底用什么接收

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

### 在源码里跟踪某一个缓冲时

先记录 `channelId`、`peer`、`connIndex`、`send/recv` 四项，定位 `peers[]` 里恰好一条 Host connector。沿该 transport 的 `connect()` 找到 `conn.buffs[protocol]`，反查 `resources->devMem`、`devHostMem` 或 `connectMap` 对应 bank 的原始分配与注册。最后在 `devPeers[]` 取同一条连接，把运行中的 `step % 8` 代入所在协议的地址公式。`sizesFifo` 回答本片写了多少字节，`offsFifo` 回答共享池里的本片从哪里开始，`tail/head` 回答什么时候能读、什么时候可复用。

本文记录的是对目标分支的静态源码追踪和容量计算。
