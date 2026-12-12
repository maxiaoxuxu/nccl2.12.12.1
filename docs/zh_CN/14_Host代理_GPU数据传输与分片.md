# 第 14 章　NCCL 2.12.12 的结构体、Host 提交、GPU 数据切分与 Proxy 传输

本文依据 `maxiaoxuxu/nccl2.12.12.1` 的 `nccl-2.12.12-codex` 分支，源码固定在提交 `ace0cc995277ceeeb48dc404073c561ba5630a45`。第 1～4 节可以连续阅读。第 5 节用一组可复算的数据串起变量，第 6～8 节沿对应函数追到 GPU 和网络。如果你想定位一次逐点收发为何分到这个通道、为何取这些字节，从 [第 8.2 节的入口追踪](#p2p-channel-id) 开始，再对照第 6.3 节的实际传输地址。示例固定算法、协议、通道数和线程数，数值由源码推导。原有数据图保留在对应步骤。协议缓冲区的申请、注册和映射见第 15 章。[第 15 章 四种传输方式的中转缓冲区](15_%E5%9B%9B%E7%A7%8DTransport%E4%B8%AD%E8%BD%AC%E7%BC%93%E5%86%B2%E5%8C%BA%E4%B8%8EGPU%E6%8E%A5%E6%94%B6.md)

## 阅读目录

1. [先认清数据、通道和两张任务单](#1-先认清数据通道和两张任务单)
2. [Host 和 GPU 的结构体及成员](#2-host-和-gpu-的结构体及成员)
3. [Proxy 和后端的结构体及成员](#3-proxy-和后端的结构体及成员)
4. [切分和地址变量索引](#4-切分和地址变量索引)
5. [手算一遍 Ring AllReduce 和 Simple 协议](#5-手算一遍-ring-allreduce-和-simple-协议)
6. [沿函数追 Host 提交、GPU 切分和网络传输](#6-沿函数追-host-提交gpu-切分和网络传输)
7. [切换算法或协议后如何计算](#7-切换算法或协议后如何计算)
8. [其他集合通信与逐点发送接收](#8-其他集合通信与逐点发送接收)
9. [源码阅读入口和变量查找顺序](#9-源码阅读入口和变量查找顺序)

## 1. 先认清数据、通道和两张任务单

假设应用在每张 GPU 上有一段浮点数组，要执行 `ncclAllReduce`，也就是把各张卡相同位置的数据归约，再把完整结果交给每张卡。应用交给 NCCL 的是两个缓冲地址和元素数。一次 AllReduce 的 Host 规划会为 GPU 准备 `ncclWorkElem`，也会为需要 CPU 代理推进的连接准备 `ncclProxyOp`。

| 第一次遇到的概念 | 在本章中的作用 |
| --- | --- |
| `rank` | 通信器内的参与者编号。四个 rank 可以分别操作四张 GPU |
| `channel` | 一路并行通信。每个实际通道有自己的环或树、邻居连接和工作队列。一次操作还用 `bid` 为本次参与的通道编号，以划分用户缓冲的责任区 |
| `chunk` 与 `slice` | `chunk` 是算法一次交给 GPU 通信原语处理的数据块。在 Simple 协议中，原语可以把该块分成多片 `slice`，让 GPU 与连接分片推进 |
| `step` 与 `slot` | `step` 是连接进度的计量单位，持续累加。`slot` 是有限的协议缓冲槽下标，由 `step % NCCL_STEPS` 复用。本版 `NCCL_STEPS = 8` |
| 通信原语 | `send`、`recvReduceSend` 等 GPU 函数，分别完成发送、接收后归约再发送等动作。它们把用户数组的片段接到传输连接上 |
| Proxy | 运行在 CPU 的数据推进线程。对普通网络，它根据连接控制字段提交发送、接收请求并检查完成。数据位置由 GPU 原语和双方网络连接一起确定 |
| `Simple`、`LL`、`LL128` | 本版的三种协议。`LL` 是低延迟协议，`LL128` 是采用 128 字节协议行的低延迟协议。协议规定每槽怎么装数据、如何判断已就绪 |

| 用户提到的名字 | 它是什么 | 一句话理解 |
| --- | --- | --- |
| `loopSize` | 局部变量。GPU `all_reduce.h::runRing` 的类型是 `const ssize_t`。Host `enqueue.cc::computeColl` 的低延迟协议分支有一个同名局部变量 | GPU 版本表示整轮覆盖多少个用户元素。Host 同名量表示一轮可覆盖多少有效字节，用于算 Host 的 `work->lastChunkSize` |
| `gridOffset` | GPU 算法循环里的 `ssize_t` 局部变量，每次从 0 开始 | 表示本轮从用户数组的哪个元素起算。Ring AllReduce 一轮走完后加 `loopSize` |
| `ncclWorkElem` | 集合通信的设备工作项结构体 | Host 交给 GPU 的一张任务单，包含用户缓冲地址、元素数、逻辑通道编号等。GPU 在 `runRing(ncclWorkElem* args)` 中用这些成员算 `loopSize` 和 `gridOffset` |

[Ring GPU 局部变量](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L142-L250) · [Host 同名变量](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1585-L1598) · [工作项定义](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L635-L725)

```mermaid
flowchart TD
    API["应用传入地址、元素数和通信器"]
    HOST["Host 用 ncclInfo 规划"]
    WORK["ncclWorkElem：GPU 任务单"]
    PROXY["ncclProxyOp：CPU 代理任务单"]
    GPU["GPU 算 gridOffset、offset 和 nelem"]
    NET["Proxy 按连接和 step 提交网络请求"]
    BUF["协议缓冲、sizesFifo、head、tail"]
    API --> HOST
    HOST --> WORK --> GPU --> BUF
    HOST --> PROXY --> NET
    BUF --- NET
```

## 2. Host 和 GPU 的结构体及成员

### 2.1 `ncclInfo` 保存一次调用及 Host 的规划输入

`ncclAllReduce` 在 Host 栈上构造 `ncclInfo info`，经 `ncclEnqueueCheck`、参数校验和算法选择，把表中的字段交给后续代码。

| 成员与类型 | 从哪里来 | 谁使用，具体用途 |
| --- | --- | --- |
| `coll: ncclFunc_t`、`opName: const char*` | 接口入口写入通信类型与可读名称 | `coll` 决定算法支持范围、通信形态和设备函数编号。`opName` 用于参数检查消息 |
| `sendbuff: const void*`、`recvbuff: void*` | 应用传入的源、目标缓冲地址 | `computeColl` 写到 `work->sendbuff`、`work->recvbuff`，GPU 按地址访问用户数据。Send/Recv 路径通过 `recvbuff` 携带该方向的单个 `buff` |
| `count: size_t` | 入口是应用传入的元素数。AllGather、Broadcast 在 `ArgsCheck` 改成单段字节数并把类型改为 `ncclInt8`。Send/Recv 在 `scheduleSend` / `scheduleRecv` **重新建一份** `ncclInfo`，其中 `count` 填当前通道段的字节数 | 集合通信写 `ncclWorkElem.count`。逐点工作项写 `ncclWorkElemP2p.count`，同一段的字节数还写到 `ncclProxyOp.nbytes`。例如整条消息 2336 KiB，只分给通道 5 的 800 KiB 才是此时的 `count` |
| `datatype: ncclDataType_t` | 应用传入或由参数检查改写 | 决定每元素字节数，参与 `FUNC_INDEX`，写入 `proxyOp->dtype` |
| `op: ncclRedOp_t`、`opFull: ncclDevRedOpFull` | 应用指定归约操作，Host 经 `hostToDevRedOp` 转成设备归约操作和参数 | `opFull.op` 进入函数编号，`opFull.scalarArg`、`scalarArgIsPtr` 写入工作项。集合网络插件需要时，`op` 也用于生成 `proxyOp->redOp` |
| `root: int` | Broadcast、Reduce 的根 rank。逐点操作借用该字段装对端 rank。AllReduce 入口填 0 | 写入工作项和代理任务。Broadcast、Reduce 用它决定链的端点 |
| `comm: ncclComm_t`、`stream: cudaStream_t` | 应用传入的通信器和 CUDA 执行流 | `comm` 让 Host 找通道、缓冲大小、拓扑与提交状态。`stream` 提供应用所要求的执行顺序 |
| `chunkSteps: int`、`sliceSteps: int` | 集合接口填入由 `ALLREDUCE_CHUNKSTEPS` 等常量给出的预设 | `computeColl` 对 Ring + Simple 使用该预设，其余集合组合使用 1 和 1 |
| `algorithm: int`、`protocol: int`、`pattern: ncclPattern_t` | `getAlgoInfo` 选算法与协议，`getPatternInfo` 据此产生通信形态 | `algorithm` 和 `protocol` 编进 `funcIndex`。`pattern` 决定代理要找哪些方向、邻居及每轮预算 |
| `nChannels: int`、`nThreads: int` | 调优或聚合规划选出的本操作通道数和每工作项线程数 | `work->nChannels`、`work->header.nWarps`。内核启动维度会同时考虑该次启动中其他工作项 |
| `nBytes: size_t` | `ArgsCheck` 计算。AllGather、ReduceScatter 还乘 `nRanks` | Host 用于调优、估算轮数和比较门槛。`work->count` 保留它自己的元素或字节语义 |
| `nchunksPerLoop: int` | 一轮中单个通道在用户地址上覆盖几个块。由 `getLoopInfo` 按通信形态填写 | Host 用 `nChannels×nchunksPerLoop×chunkEffectiveSize` 算该轮容量。例如 4-rank Ring AllReduce 每通道覆盖 4 个块 |
| `nstepsPerLoop: int` | 一轮中同一连接方向经历几次块传递，由 `getLoopInfo` 填写。上面 4-rank Ring AllReduce 为 `2×(4-1)=6` 次 | `computeColl` 再乘 `nLoops` 和每块的 `chunkSteps`，得到 `proxyOp->nsteps`。每块 4 step 时，单轮这一方向走 24 个协议 step |
| `channelId: int` | **这段数据交给哪一条实际通道。** `scheduleSend` / `scheduleRecv` 用对端、收发方向和段编号调用 `ncclChannelCompute`。例如第 2 段可映射到实际通道 5 | `ncclProxyComputeP2p` 把它复制到 `ncclProxyOp.channelId`。Host 据此选择 `comm->channels[5]` 的任务队列和 `peers[peer].send[1]` / `recv[1]`。GPU 的 `blockIdx.x=5` 读取同一通道 |
| `chunkSize: int` | **同一个通道里，GPU 原语一次最多处理多少字节。** `ncclProxyComputeP2p` 先算协议缓冲容量的 `1/(8×4)`，再看此通道段的大小、有无数据推进回调以及 `NCCL_CHUNK_SIZE` | 复制为 `ncclWorkElemP2p.chunkSize`，GPU 用 `min(chunkSize,count-offset)` 取本次大小。复制为 `ncclProxyOp.chunkSize`，Host 用 `ceil(nbytes/chunkSize)` 算代理步数。例如 800 KiB 的段按 64 KiB 处理，需要 12 个整块和 1 个 32 KiB 尾块 |

[参数对象](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/info.h#L83-L185) · [归约接口](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/all_reduce.cc#L42-L61) · [参数检查](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/misc/argcheck.cc#L169-L174) · [入队](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L3748-L3827)

### 2.2 `ncclWorkElemHeader` 与 `ncclWorkElem` 的全部成员

`ncclWorkElem` 表示 **某个通道执行某一次集合操作所需的参数**。一个 AllReduce 用两个通道时，Host 会把公共参数复制给两份设备工作项，各自填 `bid`。GPU 得到 `args` 后，再根据其指向的工作项算地址。对于 `ncclWorkElemHeader`，设备工作记录开头的这份头部决定整个记录如何分派。

| 成员与类型 | 谁填入 | GPU 端的作用 |
| --- | --- | --- |
| `header.funcIndex: uint16_t` | `computeColl` 用 `FUNC_INDEX(coll, opFull.op, datatype, algorithm, protocol)` 生成。少量单 rank 分支用专门编号 | 决定调用哪一种 GPU 实现。普通集合工作项通过这一编号确定模板类型 `T`、归约操作、算法和协议 |
| `header.type: ncclWorkElemType` | Host 写入工作项类别 | `ncclWorkTypeUnused` 表示空闲记录或结束工作项遍历，`ncclWorkTypeColl` 表示普通集合通信，`ncclWorkTypeP2p` 表示逐点工作项，`ncclWorkTypeRegColl` 表示扩展集合工作项 |
| `header.nWarps: unsigned:5` | 集合任务取 `info->nThreads/WARP_SIZE`。逐点入口先设为 `NCCL_MAX_NTHREADS/WARP_SIZE`，用于准备线程块启动维度和记录内分组 | 一个 warp 是 32 个线程。集合任务用它限制实际参加工作的 warp；逐点任务的每项实际 warp 数由 `ncclWorkElemP2p.nWarps` 指定 |
| `header.isLast: unsigned:1` | `setupLaunch` 标记通道本批的末条记录，内联首项也有相应标记 | 完成该记录后退出本次读取工作队列的循环 |
| `regUsed: uint8_t` | `enqueueSegOp` 在附加成功映射的注册缓冲地址时置位 | 集合网络算法据此选择带直接缓冲访问的路径，Simple 原语裹入相应注册工作项 |
| `direct: uint8_t` | `computeColl` 在 CollNet + Simple 中按每通道消息大小选择直接写或直接读 | 和连接能力以及 `regUsed` 一起决定原语的直接访问方式。例如某些接收路径可以直接读取对端输入 |
| `redOpArgIsPtr: uint8_t` | `info->opFull.scalarArgIsPtr` | GPU 用 `ncclRedopPtrDeref` 判断是否需要先从指针取归约标量 |
| `sendbuff: const void*`、`recvbuff: void*` | 从 `info` 复制 | 通信原语读取用户输入和写入用户输出。指针随工作项传递，张量数据由 GPU 原语按计算出的下标读写 |
| `count: size_t` | 从参数检查后的 `info->count` 复制 | `args->count` 决定循环边界。本例是 `float` 元素数，AllGather、Broadcast 的设备端以单字节元素解释 |
| `lastChunkSize: size_t` | `computeColl` 按算法和协议写入，单位为设备类型的元素数 | Tree + Simple、Tree + LL128、CollNet + Simple 用作基准块长。部分 Ring 集合的 LL 路径用作尾块长。Ring AllReduce 的三种协议都在设备端自己算实际块长 |
| `root: uint32_t` | `info->root` | Broadcast 决定最先发出数据的 rank，Reduce 决定最后写结果的 rank。AllReduce 主要使用环的 `index` 和拓扑成员 |
| `bid: uint8_t` | `ncclEnqueueCollKernel` 按本操作遍历的逻辑序号填写 | 同一个实际通道可以在不同操作中拿到不同 `bid`。例中 `bid=1` 表示本操作的第二个地址分区 |
| `nChannels: uint8_t` | `info->nChannels` | 本次操作的逻辑通道总数。Ring AllReduce 用它求整轮跨度和尾轮块长 |
| `redOpArg: uint64_t` | `info->opFull.scalarArg` | 存归约标量的位表示或指针，原语将实际归约参数交给归约运算 |
| `pad: uint64_t` | 结构体布局保留字段 | 用于工作项布局。当前数据切分公式不读取该成员 |

[工作项定义](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L635-L725) · [Host 写入](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1501-L1657) · [GPU 取归约标量并分派](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/common.h#L598-L628)

### 2.3 工作记录、队列与特殊工作项

| 对象 | 成员和工作 |
| --- | --- |
| `ncclQueueElem` | Host 暂存项。`work` 装设备记录，`proxyOp` 装网络代理计划，`buffRegInfo` 装启用注册缓冲路径时的地址元数据 |
| `ncclQueueInfo` | `comm` 为所属通信器，`elemList` 为待提交项列表，`maxChannels` 为本批启动覆盖的通道数，`ret` 为 Host 设置结果，`nRegBuffs` 跟踪注册缓冲数量 |
| `ncclBuffRegInfo` | `sendbuffsBase[]`、`recvbuffsBase[]` 记录映射基址，`sendbuffs[]`、`recvbuffs[]` 为加过原缓冲相对偏移后的可用地址，`nBuffs` 记录个数。下标按代码使用的本机 rank 索引 |
| `ncclWork` | 每条记录固定 `NCCL_WORK_SIZE = 512` 字节。联合体以 `header` 查看记录的首部，以 `elems[]`、`p2pElems[]` 或 `regElems[]` 解释内容，`pad[]` 保证记录容量。多条小操作可聚合到同一个记录 |
| `ncclWorkElemP2p` | 对应某实际通道上一条逐点发送或接收段。`buff`、`count`、`chunkSize` 决定段内寻址，`peer` 选择连接，`ngroups`、`warpStart`、`nWarps` 分配线程。第 8.2 节逐项跟踪这些字段的赋值和读取 |
| `ncclWorkElemReg` | `elem` 是原来的集合工作项。`dnInputs[]`、`dnOutputs[]`、`upOutputs[]` 分别保存相应下方邻居的输入或输出、上方邻居的输出映射地址。下标来自邻居表的位置，用于 CollNet 直接读写路径 |

[三类设备记录](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L737-L862) · [Host 暂存结构](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/enqueue.h#L110-L193) · [逐点分组和注册地址入队](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2636-L2757) · [逐点 GPU 读取](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/sendrecv.h#L238-L289)

### 2.4 通道、拓扑和对端连接

| 结构体 | 成员和作用 |
| --- | --- |
| `ncclComm` | Host 上的通信器。`nRanks`、`nNodes` 表示参与 rank 数和节点数。`channels[]` 是实际通道数组，`nChannels` 是集合通信可用通道数。`buffSizes[]` 按协议索引保存缓冲容量。`p2pnChannels`、`p2pnChannelsPerPeer`、`p2pChannels[]` 供逐点操作布置通道。`enqueueInfo`、`myParams`、`args` 分别关联 Host 待提交项、内核启动参数和候选内联首项。`collOpCount` 用于集合代理的操作编号 |
| `ncclDevComm` 和 `ncclDevCommAndChannels` | 设备读取的通信器含 `rank`、`nRanks`、`buffSizes[]`、`abortFlag`、`channels`。外层把 `comm` 和 `channels[MAXCHANNELS]` 排在相邻的设备内存里。`devCommSetup` 准备这份对象和 GPU 通道需要的映射 |
| `ncclChannel` | `id` 是实际通道号，`ring`、`tree`、`collTree` 是本通道的三套算法邻接信息。`peers` 是 Host 侧按 rank 查找的连接数组，`devPeers` 是 GPU 侧镜像。`workFifo` 是 Host 工作记录环，`workCount` 是本批在此通道的记录数，`totalSize` 是 Host 做聚合负载估算的字节数。`workFifoTail` 是 Host 写位置计数，`index` 是 GPU 的下一读取槽。`workFifoDev` 是 GPU 读地址，`workFifoGdr` 与 `gdrMemDesc` 用于可选的 GDRCopy 工作队列路径。结构体的 `data[]` 让对象维持固定布局 |
| `ncclRing` | `prev` 是收数据的前驱 rank，`next` 是发数据的后继 rank，`index` 是本 rank 在环中的位置。`userRanks[]`、`devUserRanks[]` 是 Host、GPU 使用的环顺序映射，数组从本 rank 起排，`devUserRanks[1]` 是后继。环上位置和通信器 rank 编号可不同 |
| `ncclTree` | `depth` 影响 Host 的树块长调优。`up` 是父 rank，根处为 -1。`down[]` 保存孩子 rank，末尾无效位置用 -1 表示 |
| `ncclDirect` | 在 `channel.collTree` 中保存机内外集合网络关系。`depth` 参与 Host 块长选择，`nHeads` 是该通道每节点的 head 数，`headRank` 是本 rank 的 head 序号，非 head 的场景按拓扑初始化值处理。`up[]`、`down[]` 是本机 head 或其下挂 rank 的列表，`shift` 调整机内遍历次序，`out` 是 head 面向集合网络的虚拟对端 |
| `ncclPeer` | 某一个对端的两组方向连接。`send[]`、`recv[]` 分别是向它发、从它收。 `NCCL_MAX_CONNS = 2`，内层下标是连接索引。Ring、Tree 用 0，逐点 Send/Recv 用 1，CollNet 虚拟对端的发送用 1、接收用 0 |
| `ncclConnector` | `connected` 表示连接是否建立，`proxyConn` 定位代理，`transportComm` 是该方向的传输函数表，`transportResources` 保存该 connector 的传输相关资源，`conn` 是 GPU 通信用的 `ncclConnInfo`，`comm` 指回 Host 通信器 |

例如实际通道 3 的 Ring 后继是 rank 2，CPU 从 `comm->channels[3].peers[2].send[0]` 找这一条发送连接，GPU 从共享内存中的通道副本取 `ncclShmem.channel.devPeers[2].send[0].conn`。其中 **3** 选通道，**2** 选对端，**0** 选连接索引。用户数组切分仍由该工作项的 `args->bid` 决定。[拓扑及连接定义](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L314-L564) · [通道和设备通信器](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L880-L1018) · [设备初始化](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/init.cc#L633-L663) · [连接索引](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1109-L1163)

### 2.5 GPU 连接、协议握手和共享内存

| `ncclConnInfo` 成员 | 指向哪里、什么时候用 |
| --- | --- |
| `buffs[NCCL_NUM_PROTOCOLS]: char*[]` | 按协议选连接的数据缓冲。网络连接由传输层映射出 GPU 可访问地址。GPU 原语的 `connEltsFifo` 等指针来自这里 |
| `head: uint64_t*` | 指向该连接方向的**可用空间进度**。Simple 的发送等待线程读取它检查 `head+NCCL_STEPS >= step+StepPerSlice`。例如槽深度 8，`step=8` 且 `StepPerSlice=1`，`head` 至少到 1 才能重用槽 0。同机 P2P / SHM 通常由接收 GPU 发布，普通网络各本地连接的发布者见第 6 节 |
| `tail: uint64_t*` | 指向该连接方向的**数据就绪进度**。Simple 等待需经协议槽的接收时，`tail >= step+StepPerSlice` 才能消费。以 `step=0`、每片 1 step 为例，生产者写入第 0 槽后发布 `tail=1`。同机连接由发送 GPU 发布，普通网络跨网后的接收缓冲由接收 Proxy 发布 |
| `direct: int` | 由连接建立时设置可用的直接访问标志。Simple 原语还要看调用方式、读写方向和是否有注册工作项，才决定把本片地址指向用户缓冲还是协议槽。同机 P2P 写入对端用户缓冲时，另用 `ptrExchange` 交换目标地址 |
| `shared: int` | 表示此传输是否采用共享协议数据区。走共享槽路径时，`offsFifo[slot]` 提供共享池字节偏移；专用缓冲用 `slot×物理槽字节数`。这里的共享能力也用于普通 NET 的共享池选择 |
| `ptrExchange: void**` | 直接写的接收 GPU 把**当前通道段输出起点**编码后发布到此控制槽，发送 GPU 读取、解码并清槽，得到 `directBuff`。随后用 `directBuff+段内偏移+片内偏移` 写对端用户缓冲。该槽保存地址，实际数据写在地址指向的缓冲中 |
| `redOpArgExchange: uint64_t*` | 直接从对端缓冲读取并做归约时交换需要的归约标量，指向可供交换的控制内存 |
| `sizesFifo: int*` | GPU 可访问的长度数组。发送时 `sizesFifo[slot]` 是该片登记的字节数，`-1` 表示还没有待提交的数据，`0` 表示已经登记一片零字节 |
| `offsFifo: int*` | 有共享数据池时，Proxy 为该槽登记数据在共享池中的字节偏移，GPU 据此找片地址 |
| `step: uint64_t` | GPU 侧持久连接进度。原语开始时读出，Simple 按一个块的步宽对齐，析构把结束进度写回 |
| `llLastCleaning: uint64_t` | 与低延迟协议清理相关的保留字段。本文追踪的 LL 清理条件直接比较 `sendStep[i]` 或 `sendConnHead` 与 `NCCL_LL_CLEAN_MASK` |

`ncclSendMem`、`ncclRecvMem` 提供底层存储。`ncclSendMem.head`、`ptrExchange`、`redOpArgExchange[2]`、`offsFifo[8]` 对应进度、指针与标量交换、可供传输使用的偏移区。`ncclRecvMem.tail`、`sizesFifo[8]`、`offsFifo[8]`、`flush` 对应生产进度、数据字节数、共享位置和可见性处理用存储。两端分别有自己的控制内存。普通网络的发送和接收映射在 `net.cc` 各赋值一次，发送端共享偏移和接收端共享偏移分别由各自的 Proxy 发布。`pad*` 是缓存行或分配布局用字段。[连接成员](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L314-L363) · [控制内存](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/comm.h#L92-L182) · [普通网络发送映射](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L870-L895) · [普通网络接收映射](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L940-L971)

| GPU 侧临时对象 | 成员和来源 |
| --- | --- |
| `ncclShmemData` | `comm`、`channel`、`work` 是本线程块共享内存里的通信器、通道、当前工作记录。`groups[]` 和 `ll128warp[][]` 共用一片临时区，分别供 Simple 线程组和 LL128 的 warp 使用。`redOpArgs[]` 装归约参数，`pad` 保证工作项对齐 |
| `ncclShmemGroup` | `recvConns[]`、`sendConns[]` 按原语邻居位置保存连接。`srcs[]`、`dsts[]` 是本片实际使用的源和目标地址，按需把用户地址放在首项，其他位置留给对端连接。`totalSendSize[]` 供 Simple 分发或收集原语记录片长 |
| `Primitives` 的 Simple 特化 | `tid` 是当前线程组内编号，`nthreads` 是组内线程数，`nworkers` 是参与搬运的线程数。`fan` 记录当前接收、发送邻居数，`index` 定位当前线程负责的邻居，`flags` 标出等待、发布等责任，`group` 选共享区。`stepSize` 是一物理槽可容纳的 `T` 元素数。`userBuff`、`connEltsFifo` 取用户或协议缓冲地址，`directBuff` 取直接访问地址。`connSizesFifoPtr`、`connOffsFifoPtr` 读写长度和偏移，`connStepPtr` 指向此角色要读写的 `head` 或 `tail`，`connStepCache` 保存已看到的进度，`step` 为本线程角色的当前连接步 |

[共享内存结构](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/common.h#L319-L389) · [Simple 原语成员](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L54-L161) · [构造及角色分配](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L1245-L1315) · [连接进度回写](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L1344-L1358)

## 3. Proxy 和后端的结构体及成员

### 3.1 从一条计划到一组正在执行的代理任务

Host 先生成 `ncclProxyOp`。`SaveProxy` 根据传输函数表确认这条连接有数据推进回调，然后把任务放到相应 Proxy。`ncclProxyOpToArgs` 把单条计划转换成 `ncclProxyArgs` 的一项 `subs[]`。可以把 `args` 理解为一次回调共同推进的一组连接子任务，`sub` 则是其中一条连接的一个方向。

| `ncclProxyOp` 成员 | 赋值与消费者 |
| --- | --- |
| `connection: ncclProxyConnection*` | 本地代理任务入队时由 connector 的 `proxyConn.connection` 提供。Proxy 用它取传输回调及资源 |
| `channelId: int` | 实际通道号。Host 先定位 `comm->channels[channelId]`，再用对端和收发方向定位 connector。普通 NET 共享池还用它定位这条通道的槽区。例如通道 5 的共享池全局槽号从 `5×NCCL_SHARED_STEPS` 起算 |
| `nsteps: int` | 集合调用用 `nstepsPerLoop × nLoops × chunkSteps`。Send/Recv 用该通道字节数除以微块字节数向上取整，最少 1 |
| `nbytes: ssize_t` | 集合调用填 `stepSize × sliceSteps`，表示一个 slice 的物理容量上限。Send/Recv 填本通道该方向的整段字节数。普通 NET 真正的发送请求长度从 `sizesFifo[buffSlot]` 取出 |
| `root: int` | 集合通信的根 rank，或者逐点操作的对端 rank。保存成代理子任务的 `peer` |
| `next: int` | 待发布任务池中的下一项索引 |
| `opCount: uint64_t` | 集合用 `comm->collOpCount`，逐点用所属通道的队列位置。供代理保持操作关联与顺序 |
| `sliceSteps: int`、`chunkSteps: int` | 前者是每推进一片增加的连接步数，后者用于预算及把连接起点向上对齐 |
| `chunkSize: int` | 字节数，读取方式随路径而异。逐点 `ncclProxySaveP2p` 用它除通道段字节数算 `nsteps`。CollNet 用它作为每个代理子项占用的固定共享缓冲步距。普通 NET 提交发送时实际使用 `sizesFifo[buffSlot]`，例如末片登记 32 KiB 就提交 32 KiB |
| `dtype: ncclDataType_t`、`redOp: ncclRedOp_t` | `dtype` 关联数据类型。CollNet 用 `dtype` 和 `redOp` 提交集合网络归约。普通路径的 `redOp` 填 `ncclNumOps` 作为标记 |
| `pattern: ncclPattern_t`、`protocol: uint8_t` | `pattern` 选拓扑边及方向，`protocol` 选缓冲及就绪规则 |
| `pad: uint16_t` | 保持 `ncclProxyOp` 的 64 字节布局 |

| `ncclProxyArgs` 成员 | 执行时怎样使用 |
| --- | --- |
| `subs[]`、`nsubs` | 子任务数组和有效项数。普通 NET 接收可按网络接收通信对象重新组织子项成批 |
| `progress`、`state`、`idle`、`done` | 函数指针取自 `connection->tcomm->proxyProgress`。`state` 在待初始化、推进中和结束状态之间切换。`idle` 表示这一次回调有没有推进，普通 NET 的 `done` 统计已完成的子任务个数 |
| `opCount`、`sliceSteps`、`chunkSteps`、`chunkSize`、`dtype`、`redOp`、`pattern`、`protocol` | 首项从 `ncclProxyOp` 复制的公共参数。合并新的子任务时，源码检查步宽、协议、数据类型、归约类型与待启动状态 |
| `sharedBuff[]`、`sharedSize[]` | 集合网络代理记录共享缓冲地址和每项的固定字节数 |
| `next`、`nextPeer`、`proxyAppendPtr` | 活跃代理任务的串接、同连接后继任务和追加指针，用于管理进度链表 |

| `ncclProxySubArgs` 成员 | 如何读懂 |
| --- | --- |
| `connection`、`peer` | `connection` 决定回调可以读到哪个 `transportResources`。`peer` 从 `op->root` 复制，逐点任务中是通信器内的对端 rank |
| `channelId` | 从 `op->channelId` 复制，普通 NET 共享池据此选通道的地址区 |
| `nsteps` | 从 `op->nsteps` 复制，表示这个子任务要推进的相对步数。`sub->done==sub->nsteps` 后此子任务可以完成 |
| `nbytes` | 从 `op->nbytes` 复制。逐点时代表当前通道的整段字节数，普通 NET 接收用它限制申请给后端的单次接收容量，例如 `min(物理槽大小×sliceSteps, nbytes)`。发送实际长度另读 GPU 发布的 `sizesFifo` |
| `groupSize` | 普通 NET 接收时，共用同一个 `netRecvComm` 的连续子项数，受后端 `maxRecvs` 限制 |
| `base: uint64_t` | 当前任务的**绝对起始 step**，取 `ROUNDUP(resources->step, args->chunkSteps)` |
| `posted` | 从 `base` 算起已安排的相对步数。NET 发送侧表示已安排 GPU 可以生产的片，接收侧表示已经过 `Irecv` 提交的片 |
| `received` | 普通 NET 和 CollNet 接收侧，已拿到网络接收完成信息的相对步数。Simple 接收 GPU 看到的 `tail` 还要等必要的可见性处理 |
| `flushed` | CollNet 接收侧确认可见性处理完成的相对步数。普通 NET 用 `received`、`transmitted` 和中间请求跟踪这一过程 |
| `transmitted` | NET 发送侧表示 `Isend` 已被后端接收的步数。NET 和 CollNet 接收侧则是已经向 GPU 发布的相对步数 |
| `done` | 当前连接方向已经可以回收的步数。普通 NET 发送侧等待 `ncclNetTest`，接收侧等待 GPU 的 `head`。例如 `base=8`、`done=2` 时，要用下一步的缓冲槽就查 `(8+2)%8=2` |
| `end: uint64_t` | 结构体中声明的结束字段。本章两种网络传输进度回调用 `nsteps` 判定该子任务完成 |
| `requests[NCCL_STEPS]`、`profilingEvents[NCCL_STEPS]` | 异步请求句柄和性能分析记录。普通 NET 发送按绝对步取模存请求，普通 NET 批接收按组首项的相对步取模存请求 |

`ncclProxyConnector` 是 Host 连接里用于找 Proxy 的对象，`rank`、`localRank` 标识负责代理的 rank，`connection` 是代理连接，`comm` 是所属通信器。`ncclProxyConnection` 的 `send`、`transport`、`shared` 说明方向、传输类型和共享方式，`localRank`、`sock` 关联本地代理与控制连接，`tcomm`、`transportResources` 定位回调和执行所需的传输资源，`proxyAppend`、`proxyAppendPtr` 组织待推进任务。[代理结构定义](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/proxy.h#L59-L300) · [代理连接结构](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/proxy.h#L590-L621) · [参数转换](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L611-L657) · [连接选择](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1031-L1163)

### 3.2 从代理连接找到协议缓冲和网络请求

`ncclTransport` 用 `name` 标识传输类型，`canConnect` 判断两端能否用它，`send` 和 `recv` 分别是方向函数表 `ncclTransportComm`。该表的 `setup`、`connect`、`free` 管理连接建立和清理，`proxySharedInit`、`proxySetup`、`proxyConnect`、`proxyFree` 管理代理侧资源，`proxyProgress` 负责实际收发推进。Host 选传输时设置 `ncclConnector.transportComm`，代理执行时从 `ncclProxyConnection.tcomm` 取回调。[传输函数表](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/transport.h#L140-L257)

| 对象 | 成员和消费者 |
| --- | --- |
| 普通 NET 的 `sendResources`、`recvResources` | `map` 保存 GPU 和后端地址映射。`netSendComm`、`netRecvComm` 是网络后端的发送和接收通信对象，`netListenComm` 用于接收连接的建立。`sendMem`、`recvMem` 指向进度和槽信息。`buffers[]`、`buffSizes[]`、`mhandles[]` 分别是缓冲指针、每协议缓冲大小和注册句柄。`rank`、`localRank`、`remoteRank` 及接收侧 `proxyRank` 用于区分通信端和代理端。`netDev` 选网络设备，`channelId`、`connIndex` 关联连接，`shared` 控制共享缓冲，`useGdr` 控制网卡直接访问 GPU 缓冲的路径，`maxRecvs` 限制成批接收项数。`gdcSync`、接收侧 `gdcFlush`、`gdrDesc` 与可选的 GDRCopy 同步、可见性和映射资源有关。`step` 跨任务承接连接进度，`llLastCleaning` 是结构体中的清理相关字段 |
| `connectMap`、`connectMapMem` | `sameProcess`、`shared`、`cudaDev` 定义地址使用场景，`mems[]` 按内存类型保存 `gpuPtr`、`cpuPtr`、`size` 及共享路径或 CUDA 进程间内存句柄。`offsets.sendMem`、`offsets.recvMem`、`offsets.buffs[]` 用于构造相应一侧的地址。后端视图取名 `cpu`，仍能表示交给网络设备的 GPU 内存地址 |
| 集合网络的 `sendResources`、`recvResources` | `collNetComm` 是插件通信对象，`sendMhandles[]`、`recvMhandles[]`、接收侧 `mhandles[]` 提供注册句柄。`reqFifo[group][slot]` 联系本机集合网络的发送和接收代理，`reqSlot.recvBuff` 是结果目的地址，`reqSlot.size` 是每组内一个子项的字节数。`collNetRank` 给出集合网络内部的 rank。双方还有各自的 `map`、`sendMem`、`recvMem`、`rank`、`nranks`、`netDev`、`useGdr`、`gdcSync`、`gdrDesc`、`step`，接收侧另有 `gdcFlush` |
| 内置 InfiniBand 后端的 `ncclIbRequest` | `verbs` 是后端上下文，`type` 是请求类别，`events` 是待回收完成计数，`addr` 是网络对端地址信息，`nreqs` 保存该组请求数量。发送项有 `send.data`、`send.size`、`send.lkey`、`send.offset`，分别是本地起点、请求字节数、本地内存键、请求内的字节进度。接收项 `recv.sizes[]` 返回各项实际接收大小 |
| `ncclIbSendFifo`、`ncclIbSendComm` | 接收端公布 `addr`、`size`、`rkey`、`nreqs`、`tag`、`idx`，分别给出远端地址、接收容量、远端内存键、组大小、匹配标签、槽序号。发送对象用 `fifoHead` 查 `fifo[][]`，用 `fifoReqs[][]` 保存每组的请求指针，再用 `qps[]`、`nqps`、`wrs[]`、`sges[]` 把请求提交到队列对。工作请求描述操作，散布聚集项描述本地内存地址、键和长度 |

[普通网络映射和资源](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L122-L385) · [缓冲注册](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1676-L1763) · [集合网络资源](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L223-L369) · [InfiniBand 请求与发送对象](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L1118-L1329)

## 4. 切分和地址变量索引

源码用同一个变量名表达不同层次的量。先找它的声明位置，再看它的单位及相对起点。下表中的 `ceil(a/b)` 表示向上取整，`roundUp(a,b)` 表示把 `a` 向上对齐到 `b` 的倍数。

### 4.1 Host 怎样计算连接预算

| 名字 | 身份和单位 | 从哪里得到和值交给谁 |
| --- | --- | --- |
| `NCCL_STEPS` | 编译期宏，8 个协议槽 | 集合及逐点路径用它算物理槽容量，设备和代理用它对连接进度取模 |
| `comm->buffSizes[protocol]` | 通信器成员，字节 | `computeBuffSizes` 用协议默认或环境变量配置，同时填 Host 和设备通信器的容量 |
| `computeColl::stepSize` | `int` 局部变量，字节每物理槽 | `buffSizes[protocol] / 8`。用于计算 `chunkSize` 和 `proxyOp->nbytes` |
| `computeColl::chunkSteps`、`sliceSteps` | `int` 局部变量，连接 step 数 | Ring + Simple 取接口预设，其他集合组合取 1。AllReduce 的预设为 4 和 2。它们写入 `proxyOp` |
| `computeColl::chunkSize` | `int` 局部变量，每块候选物理字节数 | 初值 `stepSize × chunkSteps`，部分 Tree、CollNet 分支会对它减半。写到 `proxyOp->chunkSize`，特定算法还换算为 `work->lastChunkSize` |
| `computeColl::sliceSize`、`loopSize` | 仅 LL 分支的 `const ssize_t` 局部量，分别为一个 LL 物理槽的有效字节数、整轮有效字节数 | `sliceSize = stepSize / 2`，`loopSize = nChannels × nchunksPerLoop × sliceSize`。Host 用总字节数对这轮跨度求余，再平均并对齐得到 `lastChunkSize` |
| `computeColl::chunkEffectiveSize` | `int` 局部变量，每块可计入用户数据的字节数 | Simple 使用候选块字节数，LL 除以 2，LL128 按协议行的 15 个数据字和 1 个标记字折算 |
| `info->nchunksPerLoop`、`info->nstepsPerLoop` | `ncclInfo` 的 `int` 成员，每通道块数、每连接方向的块操作次数 | Ring AllReduce 分别为 `nranks`、`2*(nranks-1)`。Tree AllReduce 为 1、1，CollNet AllReduce 为 `nHeads`、1。后者预算的是有关连接的一次块传递 |
| `nLoops` | `int` 局部变量，轮数 | `ceil(info->nBytes /(nChannels × nchunksPerLoop × chunkEffectiveSize))`，用于 `proxyOp->nsteps` |
| `proxyOp->nsteps` | `ncclProxyOp` 成员，连接 step 数 | `nLoops × info->nstepsPerLoop × chunkSteps`。每条需要 Proxy 的连接方向分别使用该预算 |

[协议缓冲默认值](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/init.cc#L1053-L1147) · [每轮计划](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1348-L1367) · [Host 大小计算](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1547-L1657)

### 4.2 GPU 怎样算用户数组地址

| 名字 | 身份、类型和单位 | 从哪里得到，以及读它的位置 |
| --- | --- | --- |
| `args` | GPU 算法入口的 `ncclWorkElem*` 参数 | `RunWork` 从 `ncclWork` 中取本项地址传入。设备的逐点入口则收 `ncclWorkElemP2p*` |
| `tid`、`nthreads` | GPU 局部 `int`，线程编号和线程数 | Ring AllReduce 用 `threadIdx.x`、`args->header.nWarps × 32`。通信原语内部也有对应的线程角色属性 |
| `bid`、`nChannels` | Ring 等算法的局部 `int`，通道逻辑编号与总数 | 来源是 `args->bid`、`args->nChannels`。`ncclKernel` 还有局部同名 `bid = blockIdx.x`，那个变量用来选实际通道 |
| `nranks`、`ringIx` | GPU 局部 `int`，rank 数与本 rank 的环位置 | 来自 `ncclShmem.comm.nRanks`、`ring->index`，参与轮跨度和首发块编号 |
| `size` | GPU 的 `ssize_t` 局部量，按类型 `T` 计的元素数 | 来自 `args->count`，作为循环与边界裁剪条件 |
| `runRing::chunkSize` | `const ssize_t` 局部变量，基准块元素数 | `Proto::calcBytePerStep()/sizeof(T)`，Simple 再乘每块的连接步数。Ring AllReduce 在设备自己计算 |
| `runRing::loopSize` | `const ssize_t` 局部变量，一轮基准覆盖元素数 | Ring AllReduce 取 `nChannels × nranks × chunkSize`。用于 `gridOffset += loopSize` |
| `gridOffset` | `ssize_t` 循环局部变量，距用户数组起点的元素偏移 | 从 0 开始，按基准轮跨度累加。第二轮起点等于第一轮覆盖的元素数 |
| `minChunkSize`、`realChunkSize` | Ring AllReduce 的局部量，分别是对齐粒度（`int`）、用于本轮地址排列的块步长（`ssize_t`） | LL、LL128 分支显式算 `minChunkSize`。Simple 分支在取平均并限到基准块长后，按含有 `nthreads-WARP_SIZE` 的表达式对齐。实际元素数还要看 `nelem` |
| `chunk`、`j` | Ring AllReduce 局部 `int`，环内块编号和算法内部阶段循环计数 | `chunk` 由 `ringIx`、`nranks` 和 `j` 算出。首发 `chunk = modRanks(ringIx + nranks - 1)`，同一轮里随收发阶段改变 |
| `offset`、`nelem` | Ring AllReduce 的局部量，`ssize_t` 元素起点、`int` 实际元素数候选 | `offset` 由 `gridOffset`、`bid`、`chunk` 和 `realChunkSize` 得到。`nelem=min(realChunkSize,size-offset)`。槽起点越界时结果可能为负，Simple 原语入口随后钳为 0 |
| `chunkOffset`、`rankDest` | AllGather 和 ReduceScatter 的局部变量，段内元素偏移以及用户 rank 号 | `chunkOffset` 用 `gridOffset+bid*realChunkSize`。`rankDest*size` 用来选整段输入或输出，具体方向见第 8 节 |

[Ring GPU 算法](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L142-L332) · [AllGather 地址](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_gather.h#L179-L256) · [ReduceScatter 地址](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/reduce_scatter.h#L162-L231)

### 4.3 原语小片、协议槽和网络请求

| 名字 | 在哪一层，单位是什么 | 它从哪里开始算 |
| --- | --- | --- |
| `SlicePerChunk`、`StepPerSlice` | `ProtoSimple` 的编译期成员，片数、步数 | Ring AllReduce 的特化用 `ProtoSimple<2,2>`。一次原语处理一个块，安排两片，每片推进 2 step |
| `stepSize` | Simple 原语的 `const int` 成员，元素数 | `buffSizes[SIMPLE]/8/sizeof(T)`。普通 NET 代理也有同名局部变量，单位为字节。LL 原语用 `stepLines` 计行，LL128 原语按 `uint64_t` 字计 `stepSize` |
| `genericOp::srcIx`、`dstIx`、`remoteIx` | `intptr_t` 形参，元素偏移 | 从各原语接口传入，分别是本地源、目标、需要直接访问时的远端索引。是否使用取决于该次原语的参数和连接能力 |
| `genericOp::slice`、`offset`、`sliceSize` | 局部 `int`，片编号、块内元素偏移、该片元素数 | `offset` 从本次调用的块起点算。每做一片累计其实际元素数。用户源读 `userBuff + srcIx + offset`，目标地址也按同样方式加偏移 |
| `step`、`buffSlot` | `step` 是连接绝对进度。`buffSlot` 是实际 0～7 槽下标 | GPU 用 `step % 8`，Proxy 用 `(base+相对进度)%8`。槽号决定读哪项长度或共享偏移以及哪段物理槽 |
| `sizesFifo[buffSlot]`、`offsFifo[buffSlot]` | 两者都是字节单位 | 前者表示当前片实际发送多少字节，后者表示共享协议缓冲的相对地址。专用缓冲地址为 `buffer + buffSlot × 物理槽字节数` |
| `sub->nbytes`、`size`、`sizes[]` | 代理中的长度参数，字节 | `sub->nbytes` 是该操作的计划量，普通 NET 接收用 `min(stepSize × sliceSteps, sub->nbytes)` 形成容量。发送局部 `size` 直接读 GPU 登记长度。接收局部 `sizes[]` 在提交时表示容量、在测试完成时表示实际收到的长度 |
| `maxDepth`、`subCount` | 普通 NET 回调局部量，步数窗口和本次提交的接收地址个数 | `maxDepth=min(8,16/nsubs)`，`subCount` 累加当前批中有效的接收项 |
| `req->send.offset`、`ncclIbMultiSend::chunkSize`、`length` | InfiniBand 后端中的字节进度、每个队列对的规划块长及本次实际长度 | 以当前网络请求的 `send.data` 为起点。规划块长先除队列对数向上取整，再对齐到 128 B。实际长度受请求剩余字节数限制 |

[Simple 地址换算](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L318-L388) · [块内分片](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L542-L698) · [网络发送与接收](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2411-L2710) · [后端队列对分片](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L2986-L3035)

<a name="1-从整段输入看到每块每片"></a>

## 5. 手算一遍 Ring AllReduce 和 Simple 协议

取四个 rank、两个通道，每个 rank 输入 **4,197,804 个 `float`，即 16,791,216 字节**。环顺序取 rank 0、1、2、3、再回到 0。假设本次 GPU 工作项用 288 个线程（`header.nWarps=9`），主机使用默认 4 MiB Simple 缓冲，并跟踪一条专用普通网络连接，连接从 step 0 起步。

### 5.1 先从物理缓冲换算到用户数组

| 计算项 | 公式 | 本例 |
| --- | --- | --- |
| 每物理槽字节数 | `4 MiB / NCCL_STEPS` | 524,288 字节 |
| Simple 原语 `stepSize` | `524,288 / sizeof(float)` | 131,072 个元素 |
| GPU 基准 `chunkSize` | `131,072 × ALLREDUCE_CHUNKSTEPS` | 524,288 个元素 |
| GPU `loopSize` | `2 × 4 × 524,288` | 4,194,304 个元素 |
| 第 1、2 轮的 `gridOffset` | 起始 0，每轮加 `loopSize` | 0、4,194,304 |
| 第 2 轮剩余元素 | `size - gridOffset` | 3,500 |
| 第 2 轮的 `realChunkSize` | `ceil(3,500/8)=438`，再按 `(288-32)×8/4=512` 对齐 | 512 个元素，用于算八个块的起点 |

Simple 的地址公式是 `offset = gridOffset + (bid×nranks + chunk)×realChunkSize`。区间 `[开始,结束)` 包含开始、不含结束。每行是同一轮中的同一个位置。末轮超出输入的起点照常算出，最终在原语内把负的 `nelem` 钳为 0。

| `bid` | `chunk` | 第 1 轮的用户数组区间 | 第 2 轮 `offset` | 第 2 轮有效元素 |
| ---: | ---: | --- | ---: | ---: |
| 0 | 0 | `[0,524288)` | 4,194,304 | 512 |
| 0 | 1 | `[524288,1048576)` | 4,194,816 | 512 |
| 0 | 2 | `[1048576,1572864)` | 4,195,328 | 512 |
| 0 | 3 | `[1572864,2097152)` | 4,195,840 | 512 |
| 1 | 0 | `[2097152,2621440)` | 4,196,352 | 512 |
| 1 | 1 | `[2621440,3145728)` | 4,196,864 | 512 |
| 1 | 2 | `[3145728,3670016)` | 4,197,376 | 428 |
| 1 | 3 | `[3670016,4194304)` | 4,197,888 | 0，源码传入原语前为 -84 |

```mermaid
flowchart TD
    A["首轮 gridOffset = 0"]
    B["bid 0：chunk 0～3"]
    C["bid 1：chunk 0～3"]
    D["尾轮 gridOffset = 4,194,304"]
    E["bid 0：512、512、512、512"]
    F["bid 1：512、512、428、0"]
    A --> B
    A --> C
    D --> E
    D --> F
    A -->|"加 loopSize = 4,194,304"| D
```

[基准块长与尾轮对齐](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L168-L250)

![Ring Simple 的首轮八块、首块两片与尾块有效区间](proxy-data-diagrams/data-ring-simple.svg)

<details>
<summary>跟源码计算第二轮首发块并追踪 428 个元素怎样到发送 Proxy</summary>

![跟源码计算第二轮首发块并追踪 428 个元素怎样到发送 Proxy](proxy-data-diagrams/ring-simple-tail-flow.svg)

</details>

### 5.2 跟踪两次实际的原语调用

**第一轮 `bid=0, chunk=0`。** 环位置 `ringIx=1` 的 rank 在本轮计算 `modRanks(1+4-1)=0`，由 `prims.send(0, 524288)` 首发。Simple 的 `genericOp` 先计算

```text
sliceSize = max(ceil(nelem / (16 × SlicePerChunk)) × 16,
                (stepSize × StepPerSlice) / 32)
```

代入 `nelem=524,288` 得 262,144 个元素。两片各 1,048,576 字节，第一片在连接 step 0 开始，第二片在 step 2 开始。专用缓冲的第一片从槽 0 起连续占用两槽容量，第二片从槽 2 起。只在每片起始槽登记一次长度。

**第二轮 `bid=1, chunk=2`。** 环位置 3 的 rank 首发块就是 `modRanks(3+4-1)=2`，用户数组起点 `4,194,304+(1×4+2)×512=4,197,376`，余量 428 个元素。初算 `sliceSize=max(224,8192)=8192`，第一片裁成 428，第二片按空片走。第一轮本方向已经过 `6×4=24` step，新一轮的这两片在 step 24 和 26 开始，取模后再次落在槽 0 和槽 2。这里的尾轮与上一段首轮示例使用不同通道、不同 rank 的连接，两个例子各从对应连接初始进度 0 推算。

| 原语这一片 | 用户数据 | 协议缓冲起始槽 | `sizesFifo` 登记 | 发布后的 `tail` |
| --- | --- | ---: | ---: | ---: |
| 首块第 1 片 | `[0,262144)` | 0 | 1,048,576 字节 | 2 |
| 首块第 2 片 | `[262144,524288)` | 2 | 1,048,576 字节 | 4 |
| 尾块第 1 片 | `[4197376,4197804)` | 0 | 1,712 字节 | 26 |
| 尾块第 2 片 | 0 元素 | 2 | 0 字节 | 28 |

等待空位和登记尺寸发生在搬运前。GPU 对有数据的片完成搬运、同步与必要的系统内存栅栏后才发布 `tail`。尾块第二片虽无数据，仍按相同片数推进。此规则让 GPU 与 Proxy 的步数预算一致。[首发块与通信原语](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L255-L331) · [长度发布与空片](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L318-L425) · [分片、搬运、推进](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L572-L698)

![GPU 从用户缓冲读取两个分片，再写到协议缓冲的槽 0 和槽 2](proxy-data-diagrams/device-slices-to-fifo.svg)

### 5.3 为何 Host 算出 48，而 GPU 数组只走两轮

Host 的一轮容量为 `2 × 4 × (524,288 × 4) = 16,777,216` 字节。输入为 `16,791,216` 字节，`nLoops=2`。四 rank 的 Ring AllReduce 每轮在同一方向传六次块，前三次属于沿环归约，后三次属于沿环分发。连接的发送方向有自己的六次，接收方向也有自己的六次。一次块传递四步，所以 **每条需要 Proxy 的连接方向推进 `2 × 6 × 4 = 48` step**。`loopSize` 计用户元素，`nLoops` 计轮，`nsteps` 计连接协议进度。

以块 0 为例，归约阶段依次经过 rank 1 → 2 → 3 → 0。rank 0 把归约结果写本地输出并继续发出去。分发阶段 rank 0 → 1 → 2 → 3，每个接收者保存结果。GPU 的 `prims.send`、`recvReduceSend`、`directRecvReduceCopySend`、`directRecvCopySend`、`directRecv` 分别对应初次发送、接收归约并继续、完成归约并写出及继续、转发最终结果、终止接收。函数名带 `direct` 时，原语按连接条件决定实际地址路径。[Host 预算](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1348-L1367) · [Ring 的阶段顺序](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L271-L331)

<details>
<summary>通道0的环内块0怎样沿环归约和分发</summary>

![通道0的环内块0怎样沿环归约和分发](proxy-data-diagrams/ring-chunk.svg)

</details>

## 6. 沿函数追 Host 提交、GPU 切分和网络传输

<a name="2-host-怎样把任务交给-gpu"></a>

### 6.1 Host 怎样把工作项交给 GPU，把计划交给 Proxy

1. `ncclAllReduce` 构造 `ncclInfo`，`ncclEnqueueCheck` 走参数检查，随后由 `ncclSetupCollKernel` 从 `comm->enqueueInfo->elemList` 取 Host 暂存项。`computeColl` 先选算法、协议、通道数与线程数，再填 `eqElem->work.elems[0]` 和 `eqElem->proxyOp`。单 rank 且使用内建归约操作时，可提前走本地设备内存复制。
2. `ncclEnqueueHostSetup` 调 `ncclEnqueueCollKernel`。`getNextChannel` 选实际 `channelId`，普通分配按 `lastChannel` 轮转，配置的聚合模式可选较短队列。设备任务的 `elem->bid` 逐项填入，写入该通道的 `workFifo`。Host 用 `workFifoTail % NCCL_MAX_OPS` 找下一个写槽，等待槽的 `header.type` 标为空闲。聚合时还可能把函数编号和 warp 数匹配的工作项并到同一条记录。
3. 同一阶段，`ncclProxySaveColl` 用实际 `channelId` 和 `pattern` 找对端及方向。Ring 找 `prev` 收、`next` 发，Tree 用父子边的对应方向，CollNet 用 `collTree.out`。该边的 `transportComm->proxyProgress` 存在时，`SaveProxy` 才保存数据推进任务。`ncclLaunchProxy` 调 `ncclProxyStart` 发布，代理线程转换并执行任务。
4. `setupLaunch` 为每个通道标记末条记录，按需同步可选的 GDRCopy 工作记录镜像。普通即时提交路径随后启动 `ncclLaunchKernel`。GPU 的 `ncclKernel` 用 `blockIdx.x` 找实际通道，复制通信器、通道元数据和工作项到共享内存。满足单项集合内联条件时，通道 0 可从 kernel 参数 `first` 读取工作项。其余按 `channel->index` 从 `workFifoDev` 取记录。
5. GPU 复制记录且通过中止检查后，可把 Host 队列槽标记为 `Unused`，并推进 `index`。这表示工作记录已经取走。GPU 还会按 `funcIndex` 分派，由 `RunWork` 在允许的 warp 范围内把 `&work->elems[e]` 传给算法。真实通信接着按 `conn->step`、`head`、`tail` 推进。

[提交入口](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L3748-L3827) · [建立工作项与内联候选](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1909-L1958) · [选通道和入队](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2978-L3069) · [发布](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L3120-L3166) · [GPU 读记录](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/common.h#L528-L630)

![Host 工作项字段、设备取队列与内联路径](proxy-data-diagrams/host-work-to-device.svg)

<details>
<summary>从 Host 算计划、GPU 算地址到 Proxy 读协议状态的实际执行流程</summary>

![从 Host 算计划、GPU 算地址到 Proxy 读协议状态的实际执行流程](proxy-data-diagrams/split-levels.svg)

</details>

<a name="3-gpu-怎样把用户分片写进协议缓冲"></a>

### 6.2 GPU 从哪读、写到哪，双方怎样交接

以下以 **Simple + 专用普通网络缓冲** 为例。发送 Proxy 与发送 GPU 通过本端控制内存协作，接收 Proxy 与接收 GPU 通过远端各自的控制内存协作。图中的网络搬运通过后端提交，内置 InfiniBand 时由网卡读写协议数据缓冲。

```mermaid
sequenceDiagram
    participant SG as 发送 GPU
    participant SP as 发送 Proxy
    participant N as 网络后端
    participant RP as 接收 Proxy
    participant RG as 接收 GPU
    RP->>N: Irecv 提供接收缓冲地址
    SG->>SG: 等 head，登记 sizesFifo，写协议槽
    SG-->>SP: 发布 tail
    SP->>N: Isend 传协议槽地址和实际字节数
    N->>N: 执行数据传输
    N-->>RP: Test 确认接收
    RP->>RP: 按需做 GPU 内存可见性处理
    RP-->>RG: 发布接收 tail
    RG->>RG: 读协议槽，复制或归约
    RG-->>RP: 更新接收 head
    N-->>SP: Test 确认发送完成
    SP-->>SG: 更新发送 head，可复用槽
```

图按依赖关系展示，发送端和接收端的完成检查各自推进，接收 GPU 消费可以与发送端回收交错。

| 所在侧 | 读写关系 | 本版源码的判断与更新 |
| --- | --- | --- |
| 发送 GPU 等空间 | `RoleWaitSend` 读本端 `head` | 等到 `head+8 >= step+StepPerSlice`。定位槽，写 `sizesFifo[slot] = 本片元素数 × sizeof(T)` |
| 发送 GPU 生产 | 搬运线程写协议缓冲，`RolePostSend` 写本端 `tail` | 写数据后同步并执行必要的系统内存栅栏，再发布新的绝对进度。`tail` 与长度登记配合区分“知道长度”和“可以使用数据” |
| 发送 Proxy 发请求 | 读 `sizesFifo[buffSlot]` 和 `tail` | Simple 等到 `size != -1 && tail > base+transmitted`。调用 `ncclNetIsend`，收到非空请求时将长度槽清为 -1，并增加 `sub->transmitted` |
| 发送 Proxy 回收 | 检查 `ncclNetTest`，更新发送端 `head` | 确认发送完成后增加 `sub->done`。专用缓冲此时释放对应空间 |
| 接收 Proxy 发布 | `ncclNetIrecv`、`ncclNetTest`，随后写接收端 `tail` | 先提交接收地址，接收完成后需要时做 GPU 可见性处理。待可见性条件满足，按 `base+transmitted` 发布供 GPU 等待的进度 |
| 接收 GPU 消费 | `RoleWaitRecv` 读本端 `tail`，`RolePostRecv` 写本端 `head` | Simple 等到 `tail >= step+StepPerSlice`，读对应槽，复制或归约完成后发布消费进度 |

| 相对进度字段 | 普通 NET 发送 | 普通 NET 接收 |
| --- | --- | --- |
| `sub->posted` | 允许后续发送一片。共享路径先写偏移并为 GPU 发布空间 | `Irecv` 得到非空请求后，该地址已有接收安排 |
| `sub->received` | 此回调使用 `posted/transmitted/done` 推进 | `Test` 确认网络接收完成。Simple、GPU 直达且实际接收正字节时可发起可见性处理 |
| `sub->transmitted` | `Isend` 获得非空请求 | 接收数据已可发布给 GPU，随后更新 `tail` |
| `sub->done` | 网络发送完成 | 已看到 GPU 的 `head` 越过对应位置，消费完成 |

在普通 NET 中，任务结束时 `resources->step = base+nsteps`。Simple 原语开始也用 `roundUp(conn->step, SlicePerChunk*StepPerSlice)` 对齐绝对步，结束把进度写回 `conn->step`。两端分别保持各自的历史进度。普通 NET 接收按同一 `netRecvComm` 和后端 `maxRecvs` 成组，组首项用相对进度取模管理请求；协议数据槽继续用带 `base` 的绝对进度取模。共享模式用 `offsFifo` 找地址，发送 Proxy 先公布共享位置，再更新发送 `head=base+posted-8`，使 GPU 能使用已分配的位置。[GPU 等待及发布](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L318-L425) · [发送代理](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2411-L2710) · [接收代理](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2976-L3513)

<details>
<summary>Simple NET 收发时序</summary>

![Simple NET 收发时序](proxy-data-diagrams/simple-sequence.svg)

</details>

<a name="5-proxy-怎样拿到发送长度并发给网络"></a>

### 6.3 传输方式决定协议槽放在哪里

| 传输方式 | 本章数据如何通过 |
| --- | --- |
| 同机 GPU 直接互访，源码传输名 `P2P` | 通过连接映射对方可访问的 GPU 内存，原语按连接标志选择协议缓冲或直接用户地址；该传输的数据推进回调为空 |
| 同机共享内存，源码传输名 `SHM` | 两边 GPU 使用映射的主机共享内存和进度，在 GPU 上推进。该传输的数据推进回调为空 |
| 普通网络 `NET`，关闭 GPUDirect RDMA | GPU 把数据写入 GPU 可访问的主机协议缓冲。InfiniBand 网卡从本端主机缓冲读，写到远端主机协议缓冲，然后远端 GPU 消费 |
| 普通网络 `NET`，开启 GPUDirect RDMA | 网卡可直接访问注册的 GPU **协议缓冲**。发送和接收各自选择位置。专用 LL 发送用主机缓冲，Simple 和 LL128 专用发送可用 GPU 缓冲，专用接收按接收侧配置。若启用同机中转的网络出口，另一 rank 的 Proxy 可以接管发送请求 |
| 普通网络 `NET`，共享池 | 无拓扑图的普通跨机 Send/Recv 可采用共享池。Simple 通过 `offsFifo` 定位里面的一片，所在主机或 GPU 内存取决于传输配置 |
| 普通网络 `NET` 的 Socket 后端 | CPU 在可访问的协议缓冲间推进 TCP 字节流传输。内置 InfiniBand 的队列对和内存键属于另一种后端 |
| 集合网络 `CollNet` | 机内 GPU 原语先分发数据给各 head 并归约。Proxy 按组提交集合网络插件，结果回来后由机内 GPU 继续发布 |

[普通 NET 初始化与注册](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1676-L1763) · [接收缓冲及注册](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1970-L2041) · [同机直接互访](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/p2p.cc#L1017) · [共享内存](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/shm.cc#L514) · [Socket 后端](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_socket.cc#L1590-L1684)

<details>
<summary>NET 数据经过协议缓冲，Proxy 负责网络请求</summary>

![NET 数据经过协议缓冲，Proxy 负责网络请求](proxy-data-diagrams/buffers.svg)

</details>

**沿字段找物理地址。** 同一条逐点操作可以用相同的 `buff/count/chunkSize` 执行，但连接上的 `conn->buffs[SIMPLE]`、`head` 和 `tail` 来自不同传输。以 `send[1]` / `recv[1]` 为例，`selectTransport` 选择支持此对端的传输函数表并做 `setup`。双方交换 `ncclConnect` 中的连接资料，然后 `connect` 填写本端 connector。Host 最后把填好的 connector 复制到 `devPeers[peer]` 对应位置，GPU 才能读取它。

| 传输 | 哪个结构体提供什么地址 | 两端怎样找到同一槽 |
| --- | --- | --- |
| `P2P`，写入接收侧协议缓冲 | `p2pSendResources.devMem` 是发送侧本地控制块，`p2pRecvResources.devMem` 是接收侧本地控制块。`p2pConnectInfo.rank` 标记缓冲拥有者，`p2pBuff.directPtr` / `devIpc` 提供同进程指针或跨进程映射句柄 | `p2pSendConnect` 得到 `remDevMem` 后，从远端接收控制块末尾排各协议缓冲。接收侧从自己的 `resources->devMem+1` 得到同一组缓冲。发送者写 `tail`，接收者写 `head`，双方各自保存可访问的视图 |
| `P2P`，Simple 缓冲留在发送侧 | `p2pConnectInfo.read` 由拓扑或 `NCCL_P2P_READ_ENABLE` 配置决定，且 `graph && connIndex==1` 的建立路径会强制改为 0。读模式为发送侧 `ncclSendMem` 之后追加 Simple 容量 | 发送方的 `conn.buffs[SIMPLE]` 取本端发送控制块之后，接收方取映射的对端发送控制块之后。`read` 决定协议缓冲位置。是否走用户缓冲直接访问还看设备原语的连接标志 |
| `SHM` | `hostMem` 是本进程 CPU 用的本地共享分配地址，`devHostMem` 是 GPU 可访问的同一分配。`remHostMem`、`devRemHostMem` 是对端共享分配的对应视图。`shmConnectInfo.shmName`、`shmSize` 供对端打开同一个共享对象 | 发送 GPU 通过 `devRemHostMem` 找接收侧协议缓冲，接收 GPU 通过 `devHostMem` 找同一块共享内存。`shmRecvSetup` 在 `ncclRecvMem` 后追加各协议容量，发送侧本地块只分配 `ncclSendMem` 控制区 |
| `NET` 专用缓冲 | `connectMap` 为同一块内存提供 GPU 与后端可用的视图，`mhandles[protocol]` 是后端提交该内存时用的注册句柄。发送和接收各有本地协议缓冲 | GPU 与本端 Proxy 以同一个 `slot` 计算协议偏移。网络将发送端本地槽写入接收端本地槽，两端 GPU 进度各自维护 |
| `NET` 共享缓冲 | `resources->shared` 使 Proxy 先到共享区算分区地址，再写本端控制区的 `recvMem->offsFifo[buffSlot]` | 本端 GPU 用 `conn->offsFifo` 取得同一偏移。`offsFifo[buffSlot]` 是字节偏移，`sizesFifo[buffSlot]` 是该次请求长度。用偏移定位地址后，再用长度确定网络读多少字节 |

[选择和复制连接](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport.cc#L99-L146) · [连接复制到设备](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport.cc#L501-L533) · [P2P 资源声明](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/p2p.cc#L21-L88) · [P2P 读模式和发送分配](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/p2p.cc#L370-L387) · [发送和接收指针映射](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/p2p.cc#L733-L855) · [主机共享结构](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/shm.cc#L14-L86) · [共享内存接收端分配](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/shm.cc#L259-L297) · [共享内存地址映射](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/shm.cc#L351-L449) · [NET 共享池地址](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2495-L2571)

### 6.4 内置 InfiniBand 怎样再分一次字节

接收端用 `ncclIbIrecv` 准备接收完成通知，再由 `ncclIbPostFifo` 把远端写入所需的接收地址、远端内存键、容量、标签发布到发送端的 InfiniBand 控制队列。发送端 `ncclIbIsend` 按序号和标签匹配，构造 `ncclIbRequest`，由 `ncclIbMultiSend` 提交远程直接内存访问写请求。最后一个工作请求带立即数，用于通知接收端完成。若接收缓冲在 GPU 上并启用相应可见性处理，Simple 的接收 Proxy 会走 `gdcFlush` 映射读取或 `ncclNetIflush`，本版内置 InfiniBand 的后者可用自连队列对执行远程直接内存访问读。

沿用首轮第一片 1,048,576 字节，假设 `NCCL_IB_QPS_PER_CONNECTION=4`，且此连接的实际 `comm->nqps=4`。每个队列对的规划长度为 `roundUp(ceil(1048576/4),128)=262144` 字节。

| 队列对下标 | `req->send.offset`（字节） | 该请求中的字节区间 |
| ---: | ---: | --- |
| 0 | 0 | `[0,262144)` |
| 1 | 262,144 | `[262144,524288)` |
| 2 | 524,288 | `[524288,786432)` |
| 3 | 786,432 | `[786432,1048576)` |

该偏移同时加到本地数据地址和对端写入地址。若某个队列对分到的剩余有效字节为 0，源码去掉其数据项，结构中的工作请求仍按后端构造处理。这一层从**单次网络请求的起点**计字节。前面 `gridOffset` 从整个用户数组起点计元素。

[请求匹配](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L3134-L3250) · [按队列对分配](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L2887-L3039) · [接收和可见性处理](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L3470-L3644)

<details>
<summary>同一片数据从0号FIFO槽进入内置IB并分给4个队列对</summary>

![同一片数据从0号FIFO槽进入内置IB并分给4个队列对](proxy-data-diagrams/ib-request.svg)

</details>

<a name="4-换算法或协议后同一段输入怎么切"></a>

## 7. 切换算法或协议后如何计算

### 7.1 先看协议容量和就绪条件

缓冲容量都以 `NCCL_STEPS=8` 划物理槽。Simple 的默认缓冲由**主机 CPU 架构**决定。`computeBuffSizes` 从拓扑读 CPU 类型，ARM 主机默认 1 MiB，其余类型默认 4 MiB。环境变量 `NCCL_BUFFSIZE` 可覆盖 Simple，`NCCL_LL_BUFFSIZE` 和 `NCCL_LL128_BUFFSIZE` 分别覆盖另两种。物理槽容量还要同用户数据的有效容量、整片实际发出的字节数分别对照。

| 协议 | 默认缓冲和单物理槽 | 一槽有效容量 | 双方如何判断该片就绪 |
| --- | --- | --- | --- |
| Simple | 常见 x86-64 取 4 MiB，一槽 512 KiB。ARM 取 1 MiB，一槽 128 KiB | 物理容量全用于数据 | 发送 Proxy 等合法长度且 `tail` 已推进。接收 GPU 等接收 `tail` 跨过本片 |
| LL | 512 KiB，一槽 64 KiB | 32 KiB。`ncclLLFifoLine` 每 16 字节含 `data1`、`flag1`、`data2`、`flag2`，每项 4 字节 | 发送 Proxy 找到有效长度后逐行检查两个 `flag`。接收 GPU 逐行匹配 `NCCL_LL_FLAG(recvStep+1)` |
| LL128 | 4,800 KiB，一槽 600 KiB | 562.5 KiB。一个 128 字节协议行有 15 个 64 位数据字和 1 个 64 位标记 | 发送 Proxy 等合法长度和 `tail`，主机内存的发送缓冲还逐行查标记，GPU 直达发送缓冲省去 CPU 扫描。接收 GPU 由负责标记的线程核对行标记，warp 判断数据是否需要重读 |

LL 一次原语在该方向进 1 step，`EltPerLine` 表示一个有效数据行可放多少个 `T` 类型元素。长度按 `ceil(nelem/EltPerLine)×16` 登记。满足 `NCCL_LL_CLEAN_MASK` 时，可登记整个物理槽用于清理旧标记。LL128 同样一次原语进 1 step，`WireWordPerSlice` 是一个 warp 单次装填 256 个 64 位字的物理单位（2,048 B），`DataEltPerSlice` 是对应的用户元素量（1,920 B，`float` 为 480 个元素）。它们用于在同一个协议 step 内给 warp 分工。`wireOffset` 以 64 位字为单位找该 warp 的放置位置，`flagThread` 标出负责写入或检查标记的线程。LL128 的登记长度为 `ceil(nelem/DataEltPerSlice) × WireWordPerSlice × sizeof(uint64_t)`。

[缓冲默认值](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/init.cc#L1053-L1147) · [LL 行结构及标记](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L124-L271) · [各协议单步有效容量](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/primitives.h#L42-L215) · [LL 发送登记](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_ll.h#L283-L305) · [LL128 装填](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_ll128.h#L961-L1129) · [发送 Proxy 判定](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2543-L2649)

### 7.2 AllReduce 七种组合，保持输入相同

沿用 4,197,804 个 `float`、四个 rank 和两个通道。Ring LL 取 512 个线程，Ring LL128 取 640 个线程。Tree 深度取 2，节点数为 2、每节点两个 rank。CollNet 每节点有两个 head。表格给出这组示例假设下由源码推导的值。普通网络的步数列按一条实际有代理的连接方向计算，CollNet 按 head 的虚拟网络边计算。

| 算法和协议 | GPU 基准块长（元素） | 一轮基准跨度（元素） | Host 预算轮数 | 该连接方向的 step |
| --- | ---: | ---: | ---: | ---: |
| Ring + Simple | 524,288 | 4,194,304 | 2 | 48 |
| Ring + LL | 8,192 | 65,536 | 65 | 390 |
| Ring + LL128 | 144,000 | 1,152,000 | 4 | 24 |
| Tree + Simple | 131,072 | 262,144 | 17 | 17 |
| Tree + LL | 8,192 | 16,384 | 257 | 257 |
| Tree + LL128 | 18,000 | 36,000 | 117 | 117 |
| CollNet + Simple | 32,768 | 131,072 | 33 | 33 |

本版调优代码只给 AllReduce 考虑 Tree 和 CollNet，CollNet 只使用 Simple。Ring、Tree 是算法，Simple、LL、LL128 是协议，普通 NET、GPU 同机直接互访、共享内存是连接的传输方式。一张 Ring 可以同时跨过由不同传输方式实现的边。[支持组合](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/graph/tuning.cc#L546-L591) · [代理选边](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1109-L1163)

#### Ring 的两种低延迟协议

Ring Simple 在一轮里按 `bid×nranks+chunk` 排列。Ring LL 和 LL128 采用 `chunk×nChannels+bid`。把 `bid=1,chunk=2` 代进去，三个系数分别是 6、5、5，得到的用户数组起点还要乘各自的 `realChunkSize`。

- **Ring LL**。64 KiB 槽除去协议标记剩 32 KiB，可放 8,192 个 `float`。尾轮 `gridOffset=4,194,304`，线程对齐粒度为 `512 × 8/4 = 1,024` 元素。尾轮八个按地址排列的有效块长为 1,024、1,024、1,024、428、0、0、0、0。GPU 的 Ring AllReduce 用当前轮剩余元素求这个对齐后的块长。
- **Ring LL128**。600 KiB 槽除标记剩 576,000 字节，等于 144,000 个 `float`。尾轮 `gridOffset=3,456,000`，对齐粒度为 `640 × (60/4) / 2 = 4,800`，`realChunkSize=96,000`，末块 69,804 个元素。首轮完整块有 `144000/480=300` 个装填单位，登记 `300×2048=614,400` 字节。

[Ring 的两种排址和对齐公式](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L168-L250)

<details>
<summary>Ring LL 的通道交错地址、协议行和尾块有效区间</summary>

![Ring LL 的通道交错地址、协议行和尾块有效区间](proxy-data-diagrams/data-ring-ll.svg)

</details>

<details>
<summary>Ring LL128 的通道交错地址、协议分组和尾块有效区间</summary>

![Ring LL128 的通道交错地址、协议分组和尾块有效区间](proxy-data-diagrams/data-ring-ll128.svg)

</details>

#### Tree 怎样切，再怎样走父子边

Tree AllReduce 的各 rank 都按本通道的 `offset=gridOffset+bid×chunkSize` 取相同地址区间。上行由 `tree.up` 找父、`tree.down[]` 找孩子，沿树合并贡献。下行把该地址的最终结果发回。`runTreeSplit` 用 `nthreadsSplit` 划分非根上行、下行线程组。Simple 从特定 CUDA 版本和设备架构组合进入 `runTreeUpDown` 时，分成先做上行、再做下行的循环。消息总长小于基准轮跨度时，这两个设备实现还有单独的短消息对齐分支。

| 组合 | Host 和 GPU 各自怎样定块 |
| --- | --- |
| Tree + Simple | Host 从 524,288 B 候选开始。第一层门槛比较 `floor(nBytes/(nChannels×chunkSize))` 与 `tree.depth×8`。本例两边都为 16，块长保持，交给 GPU 的 `lastChunkSize=131,072` 元素。每通道一块，最后一轮通道 0 只剩 3,500 元素 |
| Tree + LL | GPU 用协议每步的 32 KiB 有效容量，得 8,192 元素。每通道一块，两通道一轮 16,384 元素。最后一轮通道 0 有 3,500 元素，通道 1 越过输入边界 |
| Tree + LL128 | Host 用 `nNodes` 与 `ppn=nRanks/nNodes`，从 614,400 B 候选减半到 76,800 B，再折算出 72,000 B 有效数据，即 `lastChunkSize=18,000` 元素。该块需 38 个 warp 装填单位，实际登记 `38×2048=77,824` B。该协议的专用物理槽仍为 614,400 B |

[Host Tree 块长](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1567-L1618) · [Tree 设备线程与地址](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L696-L956)

<details>
<summary>Tree Simple 每通道一块与尾轮截断</summary>

![Tree Simple 每通道一块与尾轮截断](proxy-data-diagrams/data-tree-simple.svg)

</details>

<details>
<summary>同一个 Tree 块如何上行归约和下行分发</summary>

![同一个 Tree 块如何上行归约和下行分发](proxy-data-diagrams/tree.svg)

</details>

<details>
<summary>Tree LL 每通道一块、协议行及尾轮截断</summary>

![Tree LL 每通道一块、协议行及尾轮截断](proxy-data-diagrams/data-tree-ll.svg)

</details>

<details>
<summary>Tree LL128 设备块长、协议分组和尾轮截断</summary>

![Tree LL128 设备块长、协议分组和尾轮截断](proxy-data-diagrams/data-tree-ll128.svg)

</details>

#### CollNet 的两次划分

1. **设备分用户数据。** 本例 Host 候选块由 524,288 B 缩到 131,072 B，给 GPU 的 `lastChunkSize=32,768` 元素。每轮每通道安排 `nHeads=2` 段。通道起点是 `gridOffset+bid×nHeads×chunkSize`。某个 head 的分段开头再加 `headRank×chunkSize`。所以首轮 `bid=1,headRank=0` 的起点是 65,536，同一通道的 `headRank=1` 从 98,304 开始。这两个值是用户数组中的元素下标，代理共享区的步距另用 `args->chunkSize=131072` 字节计算。`hasUp`、`hasDn` 依据上方及下方邻居是否存在进行线程分工。`nThreadsScatter`、`nThreadsGather`、`nThreadsBcast`、`nThreadsReduce` 分别计分发、收集、机内广播和归约线程数，`tidStartBcast`、`tidStartScatter`、`tidStartReduce` 给出各组首线程位置。
2. **Proxy 把子项排入集合网络请求。** 接收 Proxy 用 `reqFifo[group][buffSlot].recvBuff` 公布结果地址。发送 Proxy 等 `sizesFifo` 和 `tail`，按 `offset+s×args->chunkSize` 把子项排入共享区。`group` 是子任务组编号，`sharedBuffSlot` 是这一轮共享区索引，`perGroupSteps` 限制各组的在途步数。最后一个子项带组发出 `collNetIallreduce`，`totalSize=组内子项数×args->chunkSize`，再换成插件所需的元素数。此例第一段尾轮仅有 3,500 个有效元素，插件仍按各子项预留的 131,072 字节组批。收到结果、完成必要的可见性处理后，接收代理先写共享偏移，再发布接收 `tail`，GPU 读入有效区间并由机内线程组拼回结果。

[CollNet 拓扑](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/graph/connect.cc#L683-L771) · [Host 计算多个 head 的块大小](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1576-L1584) · [GPU 的 head、线程与地址](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L1080-L1360) · [代理组批](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L1846-L2106) · [接收及回收](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L2241-L2517)

<details>
<summary>CollNet Simple 按通道与 head 排列的用户块及尾轮</summary>

![CollNet Simple 按通道与 head 排列的用户块及尾轮](proxy-data-diagrams/data-collnet-simple.svg)

</details>

<details>
<summary>跨两个节点的同一 head 分片如何经插件归约</summary>

![跨两个节点的同一 head 分片如何经插件归约](proxy-data-diagrams/collnet.svg)

</details>

<a name="6-其他集合通信与-sendrecv-的切分入口"></a>

## 8. 其他集合通信与逐点发送接收

### 8.1 其他 Ring 集合通信的输入输出坐标

沿用四个 rank。可以把 4,197,804 个 `float` 看作四段，每段 1,049,451 个 `float`。

| 操作 | 应用传入与 GPU 的 `args->count` | GPU 访问位置与流向 |
| --- | --- | --- |
| AllGather，把各 rank 的贡献拼完整 | `sendcount=1,049,451` 个 `float`。参数检查改成 `ncclInt8`，GPU 看到的单个 rank 段为 4,197,804 个一字节元素 | 从输入的 `chunkOffset` 读本 rank 段，写到输出的 `rankDest×size+chunkOffset`。`rankDest` 每次用 `ring->devUserRanks[]` 取当前贡献者。原位使用时，可直接从相应地址发送 |
| ReduceScatter，归约后每个 rank 留一段 | `recvcount=1,049,451` 个 `float`。GPU 的 `count` 就是本 rank 输出段长度 | 输入地址是 `rankDest×size+chunkOffset`。运行到本 rank 自己的目标段并完成归约后，结果写入本地输出的 `chunkOffset` |
| Broadcast，沿环广播根的数据 | `count=4,197,804` 个 `float`，GPU `count` 转为 16,791,216 个一字节元素 | 按 `offset=gridOffset+bid×realChunkSize` 寻址。`root` 首发，后续 rank 逐个保存并转发，根的前驱只接收 |
| Reduce，沿环在根归约成一份 | `count=4,197,804` 个 `float`。GPU 保持该元素数 | 地址同 Broadcast 的表达式。以根后继开始，每一跳归约本地输入，根写最后结果 |

上面四种设备算法都以 `nChannels×chunkSize` 作为基准轮跨度。AllGather 与 ReduceScatter 的设备循环范围是一段，Host 的 `info->nBytes` 同时算四段，并在预算分母里使用 `nchunksPerLoop=nranks`。这两种的 Ring 形态每轮同一方向有 `nranks-1` 次块传递。Broadcast 与 Reduce 各通道每轮一个块，只走链上所需方向。四种操作的 Ring LL 都在相应尾轮读 `args->lastChunkSize`。Ring LL128 的设备对齐粒度在 Broadcast、Reduce 乘全部 `nthreads`，AllGather、ReduceScatter 乘后再除以 2。Simple 的 AllGather、ReduceScatter 用 `ProtoSimple<2,2>`，Broadcast、Reduce 用 `ProtoSimple<1,1>`。

[AllGather](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_gather.h#L101-L258) · [ReduceScatter](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/reduce_scatter.h#L94-L232) · [Broadcast](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/broadcast.h#L81-L213) · [Reduce](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/reduce.h#L90-L269) · [协议常量](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/collectives.h#L229-L284)

<details>
<summary>四种 Ring 集合通信首轮怎样选输入地址、输出段和协议分片</summary>

![四种 Ring 集合通信首轮怎样选输入地址、输出段和协议分片](proxy-data-diagrams/ring-other-collectives.svg)

</details>

### 8.2 `ncclSend` / `ncclRecv` 先分通道，再在每个通道内循环

#### 8.2.1 从一条应用调用到每通道一条工作项

读这条路径时，先分清两个层次。逐点操作是应用调用 `ncclSend` / `ncclRecv`，意思是指定一个对端 rank 发送或接收。`P2P` 是 `src/transport/p2p.cc` 实现的一种底层传输，可用时让 GPU 访问对端 GPU 可见的内存。逐点操作使用哪种底层传输，由连接建立时选定的 `transportComm` 决定，也可能是共享主机内存 `SHM` 或普通网络 `NET`。

```mermaid
flowchart TD
    API["ncclSend 和 ncclRecv 提供用户地址与元素数"]
    SAVE["ncclSaveP2p 保存整条消息的起点和字节数"]
    SPLIT["ncclGroupEnd 切通道段并选择 channelId"]
    PLAN["ncclProxyComputeP2p 计算每次原语的 chunkSize"]
    GPU["GPU 工作项保存 buff、count 和 chunkSize"]
    PROXY["有数据推进回调时登记 Proxy 步数"]
    COPY["GPU 按段内 offset 循环处理"]
    API --> SAVE --> SPLIT --> PLAN
    PLAN --> GPU --> COPY
    PLAN --> PROXY
```

1. **入口保存应用原始参数。** `ncclSend(sendbuff, count, datatype, peer, comm, stream)` 与 `ncclRecv` 都把对端放进 `ncclInfo.root`，把本方向的用户地址放进 `ncclInfo.recvbuff`。所以读 `ncclSend` 时，`info->recvbuff` 的值是应用发送地址。此时 `count` 的单位还是应用指定的数据类型的元素个数。接口自身有一层 `ncclGroupStart` / `ncclGroupEnd`，若应用已在外部成组，等最外层 `ncclGroupEnd` 统一调度。
2. **`ncclSaveP2p` 记录整条消息。** 计算 `nBytes=info->count*ncclTypeSize(info->datatype)`，分方向保存到 `comm->p2pSends[peer]` 或 `p2pRecvs[peer]`。其 `ncclP2Pinfo.buff` 是整条消息的起点，`nbytes` 是整条消息的字节数。待连接通道的位图 `connectSend[peer]` / `connectRecv[peer]` 用 `1<<channelId` 标记尚未建立的 `send[1]` / `recv[1]`。成组预连接调用 `ncclTransportP2pSetup(comm, NULL, 1)`，准备好各方向的 `transportComm`，再计算通道内的拆分。
3. **`ncclGroupEnd` 取整条消息，按大段切通道。** `sendPeer`、`recvPeer` 是依据节点和节点内 rank 的调度顺序找到的对端。`totSendBytes`、`totRecvBytes` 从各自的队列记录取得整条字节数。`getP2pChunkSize` 计算每通道候选段大小。发送段实际字节数为 `min(sendChunkSize, totSendBytes-sendOffset)`，该段起点为 `(char*)sendBuff+sendOffset`。接收同理。`sendOffset`、`recvOffset` 均相对整条用户缓冲，`chunk` 是这轮分配的段编号。
4. **`scheduleSend` / `scheduleRecv` 为一段重建 `ncclInfo`。** 这一次 `recvbuff` 已经指向该段的起点，`count` 是**该段字节数**，`datatype=ncclInt8` 使一个设备元素正好是一个字节。`ncclChannelCompute` 将段编号及对端映射为 `info.channelId`，随后调用 `ncclSetupP2pKernel`。
5. **`ncclSetupP2pKernel` 生成 GPU 工作项和代理计划。** 它先调 `ncclProxyComputeP2p`，再调 `computeP2pWorkElem`，所以设备项读到的是已算好的 `info->chunkSize`。`ncclEnqueueP2pKernel` 用 `proxyOp->channelId` 取得实际通道并写入 `workFifo`，同时通过 `ncclProxySaveP2p` 按连接类型判断是否需要代理数据任务。

| 对象或字段 | 哪一层的起点、大小或编号 | 下一次读取 |
| --- | --- | --- |
| `comm->p2pSends[peer]`、`p2pRecvs[peer]` | 数组下标是通信器 rank 号，每个方向的列表保存该对端多条待调度的调用 | `ncclGroupEnd` 用 `sendPeer` / `recvPeer` 取各方向下一条 `ncclP2Pinfo` |
| `ncclP2Pinfo.buff: void*`、`nbytes: ssize_t` | 整条用户消息起点、整条消息字节数 | 拆段时地址加 `sendOffset` / `recvOffset`，长度减去该偏移 |
| `ncclInfo.channelId: int` | 该段使用的实际通道编号 | 复制到 `ncclProxyOp.channelId`。Host 按它选工作队列，GPU 通过对应的 `blockIdx.x` 进入该通道 |
| `ncclInfo.chunkSize: int` | 在该通道内，GPU 循环一次最多交给通信原语的字节数 | 复制到 `ncclWorkElemP2p.chunkSize` 供 GPU 切块，也复制到 `ncclProxyOp.chunkSize` 供 Host 算代理步数 |
| `ncclWorkElemP2p.buff: void*`、`count: size_t` | 当前通道段起点、段内有效字节数 | `runSend` / `runRecv` 从该起点加段内 `offset`，循环到 `count` |
| `ncclWorkElemP2p.peer: int32_t`、`subType` | `peer` 来自 `info.root`。`subType` 来自 `info.coll`，记录发送或接收 | Host 先用 `subType` 选择工作记录内的奇偶槽。GPU 用 `peer` 查对应方向的 `devPeers[peer]` |
| `ncclProxyOp.nbytes: ssize_t`、`nsteps: int` | 前者拷贝该段总字节数，后者由 `ncclProxySaveP2p` 计算每方向所需的步数 | `ncclProxyOpToArgs` 复制给对应 `sub`。网络按 `sub->nsteps` 完成本段，单次发送字节数再从 `sizesFifo` 读取 |

[接口和参数](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/sendrecv.cc#L54-L132) · [按对端保存](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2355-L2426) · [`ncclP2Pinfo` 定义](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/p2p.h#L20-L66) · [预连接和通道拆分](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/group.cc#L937-L1216) · [生成两份工作描述](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2873-L2912) · [字段复制](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2541-L2550)

<a name="p2p-channel-id"></a>

#### 8.2.2 `channelId` 选的是哪一路

在 `group.cc`，局部 `stepSize=comm->buffSizes[SIMPLE]/NCCL_STEPS` 是 Simple **物理槽字节数**。作为 `getP2pChunkSize` 的 `minSize`，它还决定候选通道段按多大粒度对齐。`maxSize=SENDRECV_SLICEFACTOR*stepSize` 是决定是否继续增加通道的门槛。初始用 `nChannelsMin` 均分，候选段大于门槛且通道数还能翻倍时重新均分，最后把候选长度向上对齐。消息末段按实际剩余字节截短。

| 名称 | 作用 |
| --- | --- |
| `comm->p2pnChannels` | 通信器的逐点通道总数，实际 `channelId` 落在 0 到总数减 1。它是 `comm->channels[]` 的索引范围 |
| `comm->p2pnChannelsPerPeer` | 对同一对端循环使用的候选通道数。`chunk % p2pnChannelsPerPeer` 得到 `channelInc` |
| `comm->p2pChannels[channelInc]` | 通道偏移表。初始化时按通道编号位宽翻转 `channelInc` 的二进制位，让前几段散到不同通道编号。总数为 8 时，该表前四项是 0、4、2、6 |
| `nChannelsMin`、`nChannelsMax` | `ncclGroupEnd` 从 `p2pnChannelsPerPeer` 出发，分别用 rank 数与通道总数关系调整。这两个量控制均分的起点与倍增上限 |
| `step`、`delta`、`base` | `ncclChannelComputeBase` 中，`step` 是收发双方节点内 rank 位置差，`delta` 是节点编号差。收端公式反向取差，使相匹配的两端得到同一 `base`。这里的 `step` 是选通道的局部变量，在连接传输前计算 |
| `channelId` | `(base + comm->p2pChannels[channelInc]) % comm->p2pnChannels`。Host 用它找 `comm->channels[channelId].peers[peer].send[1]` 或 `recv[1]`。当 GPU 线程块被提交，`blockIdx.x` 直接选择这个实际通道，GPU 工作项无需再保存一份 `channelId` |

注：单节点的 `base=step`；多节点的 `base=delta+step/p2pGroupSize`，`p2pGroupSize=NCCL_MAX_WORK_ELEMENTS_P2P/2` 是一条工作记录内各方向可占的工作项数。[通道数和偏移表初始化](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/graph/paths.cc#L2096-L2165) · [通道段大小](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/group.cc#L510-L526) · [通道数上下限](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/group.cc#L1020-L1035) · [`base` 与 `channelId` 的公式](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/channel.h#L63-L161)

<a name="p2p-compute-chunk-size"></a>

#### 8.2.3 `ncclProxyComputeP2p` 怎样定 `chunkSize`

这个函数收到的是 **已经分给某个通道的一个方向的一段**。它把代理计划清零，拷贝 `channelId`、`dtype`、`root=对端rank` 和 `nbytes=这一段的字节数`，协议固定为 `NCCL_PROTO_SIMPLE`，`sliceSteps=chunkSteps=1`。发送选择 `ncclPatternSend` 与 `peer->send[1]`，接收选择 `ncclPatternRecv` 与 `peer->recv[1]`。

函数内恰好也有名为 `stepSize` 的局部变量，这里是**默认原语处理上限**，计算式为 `buffSizes[SIMPLE]/NCCL_STEPS/SENDRECV_SLICEFACTOR`。默认 4 MiB 缓冲、8 个协议槽、`SENDRECV_SLICEFACTOR=4`，得到 `128 KiB`。前一节 `group.cc` 的同名量为 `512 KiB`，它用于通道段对齐与物理槽容量换算。

| 当前段与连接满足的条件 | 无环境变量覆盖时的 `info->chunkSize` | 以 4 MiB Simple 缓冲计算 |
| --- | --- | ---: |
| 非本 rank，已选中传输，且该方向的 `transportComm->proxyProgress` 存在，`count < stepSize` | `stepSize / 4` | 小于 128 KiB 的段，每块至多 32 KiB |
| 相同的代理条件，`stepSize <= count < 8*stepSize` | `stepSize / 2` | 128 KiB 至小于 1 MiB 的段，每块至多 64 KiB |
| 相同的代理条件，`count >= 8*stepSize` | `stepSize` | 1 MiB 起，每块至多 128 KiB |
| 本 rank，或传输没有 `proxyProgress`，例如普通同机 P2P 和 SHM | `stepSize` | 保留 128 KiB 的默认分块。配对的本 rank 任务后续走本地复制 |
| `ncclParamChunkSize() != 0` | `NCCL_CHUNK_SIZE` 的值 | 在上述分支之后最后覆盖。此函数直接使用配置值，下面的算例取默认正值 |

接着 `op->chunkSize=info->chunkSize`。`computeP2pWorkElem` 把同值写到 `elem->chunkSize`。直到 `ncclProxySaveP2p` 才根据它计算 `op->nsteps=max(1, ceil(op->nbytes/op->chunkSize))`。`SaveProxy` 看见数据推进回调为空就直接返回，因此 **调用了 `ncclProxyComputeP2p` 的逐点工作项也可以只由 GPU 传数据**。实际零字节的远端 Send/Recv 各走一次原语，代理条件满足时对应一步。未配对安排的方向在 Host 调度用 -1 表示，不会生成零字节任务。[参数定义和覆盖优先级](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1171-L1289) · [计算步数并检查传输回调](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1326-L1344) · [`SaveProxy`](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1031-L1053) · [零字节与缺席方向](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/group.cc#L1129-L1216)

<a name="p2p-worked-example"></a>

#### 8.2.4 两个通道算例，从用户地址算到协议槽

假定 8 个 rank 分布在两个节点，每节点 4 个，rank 按节点连续编号。rank 1 向 rank 6 发送 **2,336 KiB**，接收侧匹配同一大小。调用参数可写成 `count=598016, datatype=ncclFloat32`。设通信器已有 `p2pnChannels=8`、`p2pnChannelsPerPeer=4`，Simple 缓冲取 4 MiB，两段选择普通网络、没有 `NCCL_CHUNK_SIZE` 覆盖。这是一组用于代入公式的参数。

1. `group.cc` 算出 `nChannelsMin=1`、`nChannelsMax=4`。按一个通道给 2,336 KiB，超过门槛 2,048 KiB，改按两个通道均分得 1,168 KiB，再向上对齐到 512 KiB 的倍数得到 `sendChunkSize=1536 KiB`。第二段只剩 800 KiB。
2. 从 rank 1 发出时，节点内序号差 `step=2-1=1`，节点差 `delta=1`，所以 `base=1`。rank 6 接收时，用反向差亦得 `base=1`。`chunk=0`、`chunk=1` 分别查得偏移 0、4，实际通道号为 1、5。
3. 通道 1 的一段有 1,536 KiB，达到 1 MiB 门槛，原语每次 128 KiB。通道 5 有 800 KiB，原语每次 64 KiB。`buff` 先定通道段的基址。GPU 的 `offset` 在该段内从 0 开始。下表的区间写作 `[起点, 终点)`，单位为 KiB。

| 段号 `chunk` | 实际 `channelId` | 相对用户消息起点的区间 | `workElem.count` | `workElem.chunkSize` | 原语调用与每方向代理预算 |
| ---: | ---: | --- | ---: | ---: | --- |
| 0 | 1 | `[0,1536)` | 1,536 KiB | 128 KiB | 12 次，每次 128 KiB，12 step |
| 1 | 5 | `[1536,2336)` | 800 KiB | 64 KiB | 12 次 64 KiB 加最后 1 次 32 KiB，13 step |

```mermaid
flowchart TD
    MSG["整条消息 2336 KiB"]
    CH1["channelId 1：用户范围 0 到 1536 KiB"]
    CH5["channelId 5：用户范围 1536 到 2336 KiB"]
    P1["每次 128 KiB，12 step"]
    P5["每次 64 KiB，末次 32 KiB，共 13 step"]
    MSG --> CH1 --> P1
    MSG --> CH5 --> P5
```

在通道 5 上，`buff=应用发送首地址+1536 KiB`。第 2 次原语的 `offset=64 KiB`、`nelem=64 KiB`，读整条消息的 `[1600,1664) KiB`。最后一次 `offset=768 KiB`、`nelem=32 KiB`，读 `[2304,2336) KiB`。接收方的 `buff` 由自己的接收首地址加同一个段起点得到，段内循环将结果写回对应位置。两个通道各有自己的连接计数，12 和 13 是各方向独立推进的步数。

假设通道 5 的发送连接从绝对 `base=0` 开始。`ProtoSimple<1,1>` 一次原语是一片、推进一步，所以第 2 次用槽 `1 % 8=1`，最后一次用槽 `12 % 8=4`。GPU 分别写 `sizesFifo[1]=65536` 与 `sizesFifo[4]=32768`。专用缓冲按 `buf+slot*512 KiB` 寻址，槽 4 的基址是 `buf+2048 KiB`；这片用户数据来自 `2304 KiB`。同一槽在上一圈使用过，发送端等可复用进度允许后才使用它。

若这条连接走 NET 共享缓冲，空间地址从 `offsFifo` 取。单个子任务的例子中，`maxDepth=8`，末片的 `sharedBuffSlot=12%8=4`。假设发送 Proxy 此次只有 `nsubs=1`、子项序号 `s=0`，`sharedBuffersGet` 里的 `slot` 为 4，`globalSlot=5*16+4=84`，共享池偏移为 `84*128 KiB=10752 KiB`。三个坐标分别是**用户段内 768 KiB、协议槽号 4、共享池内 10,752 KiB**。发送 Proxy 在收到就绪进度后用长度登记调用 `ncclNetIsend`。接收 Proxy 的 `Irecv` 为本槽准备的容量取 `min(物理槽字节数*sliceSteps, sub->nbytes)`，实际发送仍只有 32 KiB。两端地址相对于各自的用户缓冲和协议缓冲独立计算。[GPU 循环](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/sendrecv.h#L59-L189) · [共享池偏移](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1184-L1198) · [GPU 选槽并登记长度](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L318-L388) · [Proxy 读取地址与送出长度](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2495-L2577) · [接收容量](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L3133-L3170)

<a name="p2p-gpu-path"></a>

#### 8.2.5 GPU 如何拿到这份工作，以及怎样真正搬数据

`getSegment` 把接收工作项放 `p2pElems[]` 的偶数标号，发送放奇数标号，同一记录同方向遇到相同对端会另开记录。`enqueueSegOp` 按已占用的最后槽推导 `ngroups`（向上取到 2 的幂），再填写 `warpStart`（本项起始 warp 号）、`nWarps`（本项实际用的 warp 数）。例如一条记录只在槽 1 有发送项时，`ngroups=2`，`NCCL_MAX_NTHREADS=640`、`WARP_SIZE=32`，整个线程块按 20 个 warp 编号。槽 1 从 warp 10 起，用 9 个 warp，槽 0 留空。`header.nWarps=20` 用于启动准备，单个 `p2pElems[1].nWarps=9` 用于设备分工。

GPU 的 `ncclKernel` 先按 `blockIdx.x` 取通道，再由 `RunWork<ncclFuncSendRecv,...>` 按 warp 计算 `group`、读 `work->p2pElems[group]`。线程组编号低 16 位保留组号，高位写入 `1<<16`，Simple 构造函数通过 `group>>16` 得到 `connIndex=1`。偶数槽调 `runRecv`，奇数槽调 `runSend`；源代码将这条设备实例固定为 `int8_t`。循环中的 `nelem=min(chunkSize,count-offset)` 因此也就是这次原语实际处理的字节数。

| 选中的路径 | 发送 GPU 做什么 | 接收 GPU 怎样拿到数据 |
| --- | --- | --- |
| 同进程 P2P 且该连接启用直接写 | `setDataPtrs` 通过 `ptrExchange` 取得接收 GPU 的该通道段输出地址。`directBuff + remoteIx + offset` 指向对端用户输出中的当前片。这里 `remoteIx` 是 `runSend` 的段内偏移，`genericOp` 自己的 `offset` 是当前调用内部的片内偏移 | 接收方向公布该段输出地址，并等待 `tail`。若原语看到读地址已经等于目标输出地址，就省掉一次本地复制，仍发布进度 |
| P2P 传输走协议缓冲 | 发送 GPU 从用户段读此片，写到 `conn->buffs[SIMPLE]` 对应槽并推进 `tail`。连接配置为写模式时 Simple 缓冲在接收侧，读模式时在发送侧，通过映射供另一端访问 | 看到 `tail` 后从同一协议槽读出并复制到自己的用户段，随后推进 `head`。跨进程的 CUDA 进程间内存句柄可以映射协议缓冲；普通逐点工作项没有注册集合缓冲的 `e` 参数，看到 `NCCL_IPC_WRITE` 本身不足以选择直接写用户地址 |
| SHM 共享主机内存 | 发送端 `conn->buffs[SIMPLE]` 指向接收端主机共享区的 GPU 映射，GPU 写槽，发布 `tail` | 接收 GPU 用自己的 GPU 映射读同一片主机共享区，写用户输出并发布 `head` |
| NET 普通网络 | GPU 向普通协议槽或共享池写片，登记 `sizesFifo` 和 `tail`，发送 Proxy 根据这两个字段提交网络请求 | 接收 Proxy 发布接收缓冲以及完成后的 `tail`，接收 GPU 读取协议缓冲再写用户输出，`head` 告诉接收 Proxy 哪些槽可以复用 |
| 发送给本 rank | 同一工作记录中 `runSend` 用 `args-1` 找紧邻的接收工作项。源和目标地址不同则直接本地复制，地址相同可以跳过复制 | 目的地址就是匹配的 `recvArgs->buff`，`runRecv` 在本 rank 条件下没有远端接收循环 |

`directSend` / `directRecv` 只是可以走直接地址的原语入口。最终指针由 `loadSendConn`、`loadRecvConn` 和 `waitPeer` 根据 `offsFifo`、`sizesFifo`、直接访问标记选定。P2P 与 SHM 普通传输的数据 `proxyProgress` 为空，P2P 设置阶段的 `p2pProxySetup` 仍可在连接拥有者上分配 CUDA 缓冲。一个是连接资源准备，另一个是每片数据的推进职责。[工作项奇偶放置与分组](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2475-L2510) · [warp 分配](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2636-L2682) · [设备使用字节类型](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/common.h#L798-L805) · [设备分组和收发](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/sendrecv.h#L59-L289) · [直接指针公布与取得](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L1460-L1534) · [连接索引与 GPU 邻居](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L1244-L1315) · [直接写、共享偏移和协议槽的分支](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L318-L388)

<a name="7-对照旧章节时先确认这几个场景"></a>

## 9. 源码阅读入口和变量查找顺序

| 要查的问题 | 从哪个字段或函数开始 |
| --- | --- |
| 用户输入总共有多长，谁保存指针 | `ncclAllReduce` → `ncclInfo.count/sendbuff/recvbuff` → `computeColl` → `ncclWorkElem` |
| 为什么某个 CUDA 线程块处理这段数据 | `ncclKernel::bid=blockIdx.x` 确定实际通道，读取 `ncclWorkElem.bid` 决定用户地址区 → `runRing::gridOffset`、`chunk`、`offset`、`nelem` |
| GPU 写了哪块协议内存，谁能看到 | `Primitives::genericOp` → `waitPeer` → `conn->buffs[protocol]`、`offsFifo[slot]`、`sizesFifo[slot]` → `postPeer` 写 `head` 或 `tail` |
| CPU 准备推进多少步，哪一步已经完成 | `computeColl::nLoops` → `ncclProxyOp.nsteps` → `ncclProxySubArgs.base/posted/received/transmitted/done` |
| 单次请求如何交给网卡 | 普通 NET `sendProxyProgress` / `recvProxyProgress` → `ncclNetIsend` / `ncclNetIrecv` → 内置 InfiniBand `ncclIbMultiSend` 与 `req->send.offset` |
| Send/Recv 第二段为何分给这个通道 | `ncclSend` / `ncclRecv` → `ncclSaveP2p` → `ncclGroupEnd` / `getP2pChunkSize` → `ncclChannelCompute` → `info.channelId`。参见 [通道号计算](#p2p-channel-id) |
| 通道已经确定，每次 GPU 搬多少 | `ncclProxyComputeP2p` → `ncclWorkElemP2p.chunkSize` → `runSend` / `runRecv` 的 `nelem`。参见 [逐点分块公式](#p2p-compute-chunk-size) 和 [两个通道算例](#p2p-worked-example) |
| 从日志判断逐点操作到底走哪种传输 | 沿 `comm->channels[channelId].peers[peer].send[1]` / `recv[1]` 查 `transportComm`。进入 GPU 后查 `conn->buffs[SIMPLE]`、直接读写标志以及共享偏移。参见 [实际 GPU 路径](#p2p-gpu-path) |
| 从旧章节看见不同的常量或分片 | [第 1 章的 16 KiB 教学示例](01_%E9%80%9A%E4%BF%A1%E5%8E%9F%E8%AF%AD%E4%B8%8E%E7%AE%97%E6%B3%95%E5%9B%BE%E8%A7%A3.md) 与本例使用的缓冲容量和线程数不同。 [第 2 章的 Ring 集合操作](02_Ring%E4%BA%94%E7%B1%BB%E9%9B%86%E5%90%88%E9%80%9A%E4%BF%A1_%E6%BA%90%E7%A0%81%E7%B2%BE%E8%AF%BB.md) 用具体操作解释各段地址。 [第 3 章的 Host 与通道初始化](03_%E5%88%9D%E5%A7%8B%E5%8C%96_Channel%E7%94%9F%E6%88%90%E4%B8%8EKernel%E6%89%A7%E8%A1%8C.md) 补充设备通道与任务队列。 [第 4 章的 Proxy 和网络资源](04_Proxy_RDMA%E4%B8%8EQP_MR%E8%B5%84%E6%BA%90%E6%A0%B8%E7%AE%97.md) 补充连接及资源生命周期 |
