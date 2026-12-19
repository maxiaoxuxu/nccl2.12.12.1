# 第 14 章　NCCL 2.12.12 的结构体、Host 提交、GPU 数据切分与 Proxy 传输

本章依据 `nccl-2.12.12-codex` 分支，源码行号固定在提交 `ace0cc995277ceeeb48dc404073c561ba5630a45`。

第一次读，请按 [第 1.2 节宏定义与调用关系](#chapter14-source-call-and-macro-map) → [第 5 节逐层计算](#diagram-slicing-hierarchy) → [第 6 节 Proxy 提交](#6-沿函数追-host-提交gpu-切分和网络传输) → [第 7 节协议对照](#diagram-protocol-slicing-comparison) → [第 8 节逐点收发](#8-其他集合通信与逐点发送接收) 阅读。按类型和字段查询可打开 [文末查阅区](#chapter14-reference)。

从第 15 章可进一步核对各传输方式的申请、注册和映射。 [第 15 章 四种传输方式的中转缓冲区](15_%E5%9B%9B%E7%A7%8DTransport%E4%B8%AD%E8%BD%AC%E7%BC%93%E5%86%B2%E5%8C%BA%E4%B8%8EGPU%E6%8E%A5%E6%94%B6.md)

<a name="chapter14-reading-directory"></a>

## 阅读目录

**图示更新说明：** 核心图文件已重绘，不只增加正文。每层以源码函数为入口、结构体字段为输入输出，显示变量计算及下层用途。Ring 三协议、Tree 三协议、CollNet 的独立放大图保留原有协议行/有效区细节，并在前面增加字段传递和逐层推导图。

章节、算例和查阅区都可以返回本节开头或阅读目录。离线版右下角的「返回上次阅读位置」会回到点击内部链接之前的页面位置。

**正文顺读**

- [第 1 节 · 认清数据、通道和两张任务单](#1-先认清数据通道和两张任务单)
- [第 1.2 节 · 宏定义、完整调用关系和字段血缘图](#chapter14-source-call-and-macro-map)
- [第 5 节 · 固定 Ring + Simple，手算一条连接从用户数组到协议槽](#5-手算一遍-ring-allreduce-和-simple-协议)
- [第 6 节 · 跟踪同一片数据在 Host、GPU 和 Proxy 之间交接](#6-沿函数追-host-提交gpu-切分和网络传输)
- [第 6.0 节 · 传输筛选、计划池提交和运行时进度](#chapter14-runtime-dispatch)
- [第 6.1.1 节 · 先认 Proxy 的池，再看编号、子任务和数据坐标](#proxy-operation-hierarchy)
- [第 7 节 · 固定输入换协议或算法，对照切分、装填和实际发送长度](#7-切换算法或协议后如何计算)
- [第 8 节 · 看其他集合操作和逐点 Send/Recv](#8-其他集合通信与逐点发送接收)
- [第 10 节 · 用端到端总图串回建连、收发和 GPU 写回](#chapter14-end-to-end)

**[字段与源码查阅区](#chapter14-reference)**

- [第 2 节 · Host 和 GPU 的结构体](#2-host-和-gpu-的结构体及成员)
- [第 3 节 · Proxy 和后端的结构体](#3-proxy-和后端的结构体及成员)
- [第 4 节 · 切分、地址和进度变量](#4-切分和地址变量索引)
- [第 9 节 · 源码入口和字段查找顺序](#9-源码阅读入口和变量查找顺序)

<details>
<summary>按图查找分片、协议和传输路径</summary>

按场景查图。正文中的每张图也留在对应的算例里。

- [5.0 逐层放大图 · 用户数组、轮、块、片、槽和元素](#diagram-slicing-hierarchy)
- [7.1.1 三种协议固定整份输入 · 容量、轮、块、片、步和有效载荷](#diagram-protocol-slicing-comparison)
- [7.1.2 三种协议固定 428 个 float · 布局、标记和实际发送长度](#chapter14-gpu-protocol-packing)
- [7.1.3 Simple · 一块两片、四步和物理槽](#diagram-ring-tail-address)
- [6.1.1 Proxy 的池如何申请、索引和回收](#proxy-pool-lifetimes)
- [6.1.1 从共享计划池放大到 opCount、subs 与数据槽](#diagram-proxy-pool-object-zoom)
- [6.1.1 Proxy 三类池怎样接到同一条 32 KiB 尾片](#diagram-proxy-pools-and-payload-bridge)
- [6.1.1 同一个 Ring 块如何对上计划、运行组和协议槽](#proxy-ring-slicing-bridge)
- [6.1.1 同一组内放大两个子项的用户段、尾片和共享槽](#proxy-two-subs-slicing)
- [6.1.2 Proxy 何时发布、怎样领取与循环复用](#proxy-publication-and-progress)
- [6.1.2 发布后怎样续交计划和续发当前片](#proxy-next-submission)
- [6.2 同一尾片如何交给网络 Proxy](#diagram-ring-tail-net)
- [7.2 更换算法和协议后，块如何排列](#diagram-allreduce-layout)
- [7.1.3 LL · 一槽、214 行和每行四字](#diagram-ring-ll-zoom)
- [7.1.3 LL128 · 装填组、128 B 行和 8 B 字](#diagram-ring-ll128-zoom)
- [InfiniBand · 从单次请求放大到四个队列对](#zoom-ib-request)
- [Tree Simple · 两通道、3,500 个有效元素与单槽](#zoom-tree-simple)
- [Tree LL · 两通道、1,750 行与行内标记](#zoom-tree-ll)
- [Tree LL128 · 两通道、8 个装填单位与行内标记](#zoom-tree-ll128)
- [CollNet · 通道、head 和共享池子项](#zoom-collnet)
- [四种 Ring 集合操作 · 输入输出段、用户块与分片](#zoom-other-collectives)
- [8.2.4 逐点 Send/Recv · 通道段、尾片和槽](#diagram-p2p-slices)
- [10.3.1 沿切分图复算同一块，再接到两端续发](#chapter14-same-chunk)
- [10.5 CPU 规划、GPU 三种协议装填与网络请求拆分](#chapter14-cpu-gpu-slicing)

</details>

## 1. 先认清数据、通道和两张任务单

[返回阅读目录](#chapter14-reading-directory)

先区分三件在不同时间准备的东西。连接建好后有 `conn` 地址；应用提交后有 GPU 的工作项和 Proxy 的步数任务；运行中才产生每片长度和就绪进度。这里先认清对象，第 10 节按时间把它们接起来。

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

<details>
<summary>速查 loopSize、gridOffset 和 ncclWorkElem</summary>

| 用户提到的名字 | 它是什么 | 一句话理解 |
| --- | --- | --- |
| `loopSize` | 局部变量。GPU `all_reduce.h::runRing` 的类型是 `const ssize_t`。Host `enqueue.cc::computeColl` 的低延迟协议分支有一个同名局部变量 | GPU 版本表示整轮覆盖多少个用户元素。Host 同名量表示一轮可覆盖多少有效字节，用于算 Host 的 `work->lastChunkSize` |
| `gridOffset` | GPU 算法循环里的 `ssize_t` 局部变量，每次从 0 开始 | 表示本轮从用户数组的哪个元素起算。Ring AllReduce 一轮走完后加 `loopSize` |
| `ncclWorkElem` | 集合通信的设备工作项结构体 | Host 交给 GPU 的一张任务单，包含用户缓冲地址、元素数、逻辑通道编号等。GPU 在 `runRing(ncclWorkElem* args)` 中用这些成员算 `loopSize` 和 `gridOffset` |

</details>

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

从工作项跟到实际用户区间，参见 [第 5.0 节数据逐层放大图](#diagram-slicing-hierarchy)。

### 1.1 先读懂对象和字段在表示什么

<details>
<summary>展开对象关系、常见字段与算例索引</summary>

假设 rank 3 的 GPU 要把一片数据发出去。它至少要回答四个问题：**本次要处理什么，走哪条连接，能写哪里，何时能复用**。下面把这些问题和源码对象逐个对应起来。

| 源码对象 | 里面装的是哪类信息 | 为什么需要它 |
| --- | --- | --- |
| `ncclInfo` | Host 收到的这一次调用及规划结果。比如“对 4,197,804 个 `float` 做 AllReduce，使用 2 个通道” | Host 要检查参数、选择算法和协议，再把结果变成 GPU 和代理各自能执行的描述 |
| `ncclWorkElem` / `ncclWorkElemP2p` | 一个通道要在 GPU 上做的事。集合项里的 `bid` 表示本操作哪一份，逐点项里的 `buff/count` 描述已分给本通道的区间 | GPU 收到描述就知道用户缓冲和处理边界，可以在设备上算地址。若集合项从 `bid=0` 改为 `bid=1`，地址公式会选本操作的另一份 |
| `ncclWork` / `workFifo` | `ncclWork` 是可放多个工作项的一条固定大小记录，`workFifo` 是某实际通道的记录队列 | Host 可以把兼容的工作项放进一条记录。GPU 每次取出整条记录执行 |
| `ncclChannel`、`ncclPeer`、`ncclConnector` | 依次把范围缩小到“一条通道 → 一个对端 → 一个收/发连接”。例如 `channels[3].peers[2].send[0]` | 同一个对端可能经不同通道传输。不同方向、不同连接有独立的地址与进度 |
| `ncclConnInfo` | 这一条连接给 GPU 使用的地址和状态。`buffs[]` 指到协议缓冲，`head` / `tail` 指到双方交接进度 | GPU 需要知道本片可以放进哪里、何时能读、旧槽何时能再次使用 |
| `ncclProxyOp` → `ncclProxyArgs.subs[i]` | Host 发给代理的一条传输计划和执行时的连接进度。例如通道 5 的一条发送方向需要 13 step | 代理要安排网络请求和回收缓冲。即便看到长度登记，也要根据协议判断数据是否已经能发 |
| `sendResources` / `recvResources` | 代理这端长期持有的控制块地址、数据缓冲映射、网络对象及注册句柄 | 同一个资源可供这条连接上的多个通信任务复用。当前任务推进到哪一片，由 `sub` 单独记录 |

**先把相似的数值放回它各自的对象。** 队列的 `workFifoTail=41` 表示 Host 的下一条记录编号是 41。连接的 `*tail=26` 表示接收者可以看到绝对 step 26 之前发布的数据。`sizesFifo[0]=1712` 描述本槽这一片传 1,712 字节。它们分别数工作记录、数连接步、数数据字节。

按下面的入口看对应的具体值：

| 你正在追的变量 | 直接看这一段 |
| --- | --- |
| `count/nBytes`、`bid/channelId`、`header/funcIndex`、`workFifoTail/index` | [同一份工作项怎样从 Host 交给 GPU](#example-work-record) |
| `buffs[]`、`head/tail`、`step`、`sizesFifo/offsFifo` | [同一个槽的地址、长度、就绪和复用](#example-slot-controls) |
| `base/posted/received/transmitted/done`、`requests[]`、`groupSize` | [同一片的发送与接收进度](#example-proxy-progress) |
| `gpuPtr/cpuPtr/offsets`、`direct/regUsed`、`ptrExchange` | [三种地址怎么得到](#example-address-views) |
| `flag/stepLines`、`WireWordPerSlice/DataEltPerSlice`、`realChunkSize/nelem` | [同一批元素用不同协议时实际占多少](#example-protocol-fields) |
| `idx/tag/addr/rkey/lkey`、`events`、`send.offset`、`reqSlot` | [网络端点怎样匹配和拆请求](#example-backend-requests) |
| `sendChunkSize`、`channelId`、`chunkSize`、`offset` | [一个 2,336 KiB 的逐点通信怎样用两个通道](#p2p-worked-example) |

</details>


<a name="chapter14-source-call-and-macro-map"></a>

### 1.2 源码主线：先确定常量和调用关系，再推导数据切分

本节是第 5—8 节的前置阅读路径，不是另一套切分算法。**先看源码如何产生参数，再看数值算例。** 这里使用第 14 章原有源码快照和当前分析分支核对真实函数体（不以中文自动注释替代函数体）。默认配置是示例条件，不是对任意硬件调优结果的保证。下面的图使用纯文本，不依赖在线 Mermaid 或图片服务。

#### 1.2.1 切分计算所需的宏与单位

![宏定义到容量、步宽、工作项和计划池的依赖图](proxy-data-diagrams/chapter14-macro-dependencies.svg)


| 文件与宏定义（源码表达式） | 用途 |
| --- | --- |
| `src/include/devcomm.h`: `#define NCCL_STEPS 8` | 每条连接的协议控制槽数量；绝对连接步取模才能得到槽编号 |
| `#define WARP_SIZE 32` | 一个线程束的线程数，用于 `header.nWarps` 和 GPU 尾块对齐 |
| `#define NCCL_MAX_NTHREADS 640` | 最大线程数；逐点工作记录内部线程分组上限 |
| `#define NCCL_LL_MAX_NTHREADS 512`；`#define NCCL_LL_LINES_PER_THREAD 8` | 计算 LL 默认协议缓冲容量 |
| `#define NCCL_LL128_LINESIZE 128`；`#define NCCL_LL128_LINEELEMS (NCCL_LL128_LINESIZE/sizeof(uint64_t))`；`#define NCCL_LL128_DATAELEMS (NCCL_LL128_LINEELEMS-1)` | 每行 16 个 8 B 字，其中 15 个数据字和 1 个标记字 |
| `#define NCCL_LL128_MAX_NTHREADS 640`；`#define NCCL_LL128_ELEMS_PER_THREAD 120`；`#define NCCL_LL128_SHMEM_ELEMS_PER_THREAD 8` | 前两个计算 LL128 缓冲容量，第三个决定装填单位和对齐粒度 |
| `src/include/collectives.h`: `#define ALLREDUCE_CHUNKSTEPS (NCCL_STEPS/2)`；`#define ALLREDUCE_SLICESTEPS (NCCL_STEPS/4)` | AllReduce 的 Ring + Simple 才沿用这些 API 步宽 |
| `#define ALLGATHER_CHUNKSTEPS (NCCL_STEPS/2)`；`#define ALLGATHER_SLICESTEPS (NCCL_STEPS/4)` | AllGather 的 Ring + Simple 步宽 |
| `#define REDUCESCATTER_CHUNKSTEPS (NCCL_STEPS/2)`；`#define REDUCESCATTER_SLICESTEPS (NCCL_STEPS/4)` | ReduceScatter 的 Ring + Simple 步宽 |
| `#define BROADCAST_CHUNKSTEPS 1`；`#define BROADCAST_SLICESTEPS 1`；`#define REDUCE_CHUNKSTEPS 1`；`#define REDUCE_SLICESTEPS 1` | Broadcast / Reduce 的 API 步宽 |
| `#define SENDRECV_SLICEFACTOR 4` | 逐点通道段门槛及原语默认块长的换算，不是集合的片数 |
| `src/init.cc`: `#define DEFAULT_BUFFSIZE (1 << 22)`；`#define DEFAULT_BUFFSIZE_ARM (1 << 20)` | Simple 默认缓冲：非 ARM 4 MiB、ARM 1 MiB；可由 NCCL_BUFFSIZE 覆盖 |
| `#define DEFAULT_LL_BUFFSIZE (NCCL_LL_LINES_PER_THREAD*NCCL_LL_MAX_NTHREADS*NCCL_STEPS*sizeof(union ncclLLFifoLine))` | LL：8 × 512 × 8 × 16 B = 524,288 B |
| `#define DEFAULT_LL128_BUFFSIZE (NCCL_LL128_ELEMS_PER_THREAD*NCCL_LL128_MAX_NTHREADS*NCCL_STEPS*sizeof(uint64_t))` | LL128：120 × 640 × 8 × 8 B = 4,915,200 B |
| `src/transport/net.cc`: `#define NCCL_SHARED_STEPS 16` | NET 共享数据区每通道的分配位置数，不是 GPU 的 8 个协议控制槽 |
| `src/include/devcomm.h`: `#define MAXCHANNELS 32`；`#define NCCL_MAX_OPS 2048`；`#define NCCL_MAX_TREE_ARITY 3` | 通道上限、每通道工作记录队列容量、树的子节点数组长度 |
| `#define NCCL_WORK_SIZE 512`；`#define NCCL_MAX_WORK_ELEMENTS_P2P (NCCL_WORK_SIZE/sizeof(struct ncclWorkElemP2p))` | 每条逐点工作记录最多可放的工作项数，收偶发奇 |
| `src/transport/coll_net.cc`: `#define COLLNET_GROUP_NSUBS 8`；`#define COLLNET_MAX_GROUPS (NCCL_PROXY_MAX_SUBS/COLLNET_GROUP_NSUBS)` | CollNet 插件组批的子项上限与组数，不是 Ring 的算法块数 |
| `src/include/proxy.h`: `#define NCCL_PROXY_MAX_SUBS MAXCHANNELS`；`#define MAX_OPS_PER_PEER (2*MAXCHANNELS*NCCL_MAX_WORK_ELEMENTS_P2P)` | 本地运行组子项上限、每提交者的共享计划池分区长度；都不是数据字节数 |

`src/include/align.h` 的源码宏如下（不是另外假设的计算规则）：

```c
#define DIVUP(x, y) (((x)+(y)-1)/(y))
#define ROUNDUP(x, y) (DIVUP((x), (y))*(y))
#define ALIGN_SIZE(size, align) \
  size = ((size + (align) - 1) / (align)) * (align);
```

设备端 `divUp(x,y)` 返回 `(x+y-1)/y`，`roundUp(x,y)` 返回 `(x+y-1)-(x+y-1)%y`。注意：Host 的 `stepSize` 通常是字节，Simple GPU 原语中的同名量是元素；LL 的 `stepLines` 是 16 B 行数，LL128 原语的 `stepSize` 是 8 B 字数。不能只按变量名互相替换。

源码：[collectives.h](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/collectives.h) · [devcomm.h](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h) · [init.cc](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/init.cc) · [proxy.h](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/proxy.h)。

#### 1.2.2 集合通信与逐点通信：完整主干调用图

![从集合或逐点 API 到 Host 工作项、GPU 执行和 Proxy 运行时的主干调用图](proxy-data-diagrams/chapter14-call-chain.svg)


以下是正常非 CUDA Graph 路径；箭头表示直接调用或明确标注的函数表分发，两个运行线程之间用发布/读取表示，不画成互相调用。

```text
集合通信：collectives/all_reduce.cc（其他集合入口类似）
ncclAllReduce
  └─ ncclEnqueueCheck [enqueue.cc]
       ├─ 非 Group：ncclSetupCollKernel
       │    └─ computeColl(info, work, proxyOp)
       │         ├─ getCollNetSupport / getAlgoInfo（尚未预选时）
       │         ├─ getPatternInfo → pattern
       │         ├─ getLoopInfo → nchunksPerLoop, nstepsPerLoop
       │         ├─ 计算 stepSize、chunkSteps、sliceSteps、chunkSize
       │         ├─ 按算法/协议修正 lastChunkSize / chunkEffectiveSize
       │         └─ 计算 nLoops → proxyOp.nsteps、nbytes 等
       └─ Group：ncclSaveAsyncColl
            └─ 最外层 ncclGroupEnd → ncclSetupAsyncKernels
                                      └─ ncclSetupCollKernel → computeColl

逐点通信：collectives/sendrecv.cc
ncclSend / ncclRecv（内部也有 GroupStart/End）
  └─ ncclEnqueueCheck → ncclSaveP2p → p2pSends/Recvs[peer]
       最外层 ncclGroupEnd [group.cc]
         ├─ 必要时预连接 → ncclTransportP2pSetup(..., 1)
         ├─ getP2pChunkSize → sendChunkSize / recvChunkSize（通道段）
         ├─ 按 sendOffset / recvOffset 截出段的地址与字节数
         └─ scheduleSend / scheduleRecv
              ├─ ncclChannelCompute → info.channelId
              └─ ncclSetupP2pKernel
                   ├─ ncclProxyComputeP2p → info.chunkSize, proxyOp
                   └─ computeP2pWorkElem → work.p2pElems

两条 Host 路径在 ncclQueueInfo.elemList 汇合：
ncclEnqueueHostSetup<0> [enqueue.cc]
  ├─ 遍历 ncclQueueElem { work, proxyOp, buffRegInfo }
  │    ├─ ncclEnqueueCollKernel
  │    │    ├─ getNextChannel → channelId；逻辑 bid 另存入 work
  │    │    ├─ ncclProxySaveColl → 依据 pattern 找每条收发连接
  │    │    └─ getNextOp（需要新记录时）/ enqueueSegOp → workFifo
  │    └─ ncclEnqueueP2pKernel
  │         ├─ 按 channelId 找 workFifo，getSegment / getNextOp
  │         ├─ ncclProxySaveP2p → nsteps → SaveProxy(connIndex=1)
  │         └─ enqueueSegOp → p2pElems[segment]
  ├─ setupLaunch → 准备 GPU 队列/启动参数
  └─ ncclLaunchProxy → ncclProxyStart → ncclProxyPost
                                        ↓ 发布计划链
随后调用 ncclLaunchBarrier / ncclLaunchKernel / ncclRecordEvents
  GPU launch: Parallel 直接 cudaLaunchKernel；Group 经 CPU barrier 路径
  CUDA Graph: Host setup 作为 ncclEnqueueHostSetup<1> 回调在图中运行
```

关键点：Host 并不把每个 GPU 尾片的 `offset/nelem` 全部展开后交给 Proxy。集合的 GPU 工作项保留整个用户缓冲和逻辑通道号，GPU 自己算元素地址；逐点则由 Host 先截出每个通道的用户段。两种操作的 Proxy 计划只保存连接及预算，实际长度通过协议控制字段在运行时交接。

源码：[enqueue.cc](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc) · [group.cc](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/group.cc) · [proxy.cc](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc)。

#### 1.2.3 两张任务单如何共享同一份切分语义（字段血缘图）

![ncclInfo 到 ncclWorkElem、ncclProxyOp、ncclProxyArgs 与协议槽的字段传递关系](proxy-data-diagrams/chapter14-field-flow.svg)


```text
应用参数           ncclInfo（Host 临时规划）
sendbuff ────────→ sendbuff ───────────→ work.sendbuff ─┐
recvbuff ────────→ recvbuff ───────────→ work.recvbuff ─┤
count, datatype ─→ count ─────────────→ work.count ────┤
                   nBytes               （元素）        │
调优结果 ─────────→ nChannels ─────────→ work.nChannels ┤ GPU 地址坐标
                   nThreads / WARP_SIZE → header.nWarps ┤
                   coll/op/datatype/algo/proto          │
                       └─ FUNC_INDEX → header.funcIndex │
实际通道分配 ───────→ channelId         work.bid ← 逻辑循环编号 ┘
                      │                 （逻辑编号，非 channelId）
                      │
pattern → getLoopInfo ├─ nchunksPerLoop → 参与每轮数据容量
                      └─ nstepsPerLoop  → 每连接每轮块动作数
buffSizes[protocol] ─→ stepSize（B）× chunkSteps → chunkSize（B）
                                       │
                        ┌──────────────┴──────────────────┐
                        ↓                                 ↓
          chunkEffectiveSize（有效B）           proxyOp.chunkSize（物理B）
          nLoops = ceil(nBytes /                 proxyOp.sliceSteps
             (nChannels*nchunksPerLoop*          proxyOp.chunkSteps
              chunkEffectiveSize))              proxyOp.protocol
                        │                        proxyOp.nbytes（片容量）
                        ↓                                 │
          nstepsPerLoop*nLoops*chunkSteps                 │
                        ↓                                 ↓
               proxyOp.nsteps ────────────────→ ncclProxyOp
                                                     │
                                   SaveProxy 根据实际连接复制并绑定 connection
                                                     ↓
              GPU workFifo                Proxy 共享计划池 pool->ops[]
                   │                                 │
                   ↓                                 ↓
              ncclShmem.work              ProxyAppend / ncclProxyOpToArgs
                   │                                 │
          runRing / runSend/Recv             ncclProxyArgs（共用参数）
                   │                         subs[s]（每连接独立 nsteps）
          offset、nelem、sliceSize                  │
                   │                                 │
                   └───────→ 协议槽 + sizesFifo ←─────┘
```

`work.bid` 由 `ncclEnqueueCollKernel` 的本次操作循环产生，并非直接由 `channelId` 计算。实际通道由 `channelId` 和设备 `blockIdx.x` 定位；两者都可能为 1，但数值相同并不意味着同一个编号空间。逐点没有集合的逻辑 `bid` 排块公式，用户区间已保存在 `work.p2pElems[segment].buff/count` 中。

#### 1.2.4 必须区分的三种“步数”

```text
算法动作层     nstepsPerLoop：每条方向连接一轮需要几次块级原语
               nchunksPerLoop：一条通道一轮排几个用户块位置
协议逻辑层     chunkSteps：一次块原语消耗几个绝对连接 step
               sliceSteps：每次握手/Proxy 推进几个绝对 step
               nsteps：整次操作在单条方向连接上的协议步预算
有限物理层     NCCL_STEPS：只有 8 个可循环使用的控制槽
               slot = absoluteStep % NCCL_STEPS
```

`nsteps` 不是分配缓冲区大小的依据；连接的缓冲已在建连时按协议配置申请。Ring 中一次用户数据轮的所有通道/块位置是数据坐标，而同一发送连接的多次原语调用是时间坐标，二者只能通过实际算法调用顺序对应。


<a name="1-从整段输入看到每块每片"></a>

## 5. 手算一遍 Ring AllReduce 和 Simple 协议

[返回阅读目录](#chapter14-reading-directory)

本节只跟踪一次 Ring AllReduce 和一条发送连接。四个 rank 各准备本地 GPU 的 `sendbuff`、`recvbuff`，并调用 `ncclAllReduce(sendbuff, recvbuff, 4197804, ncclFloat32, ncclSum, comm, stream)`。假设环为 rank 0 → 1 → 2 → 3 → 0，Host 选 Simple、两个通道、288 个线程、4 MiB Simple 缓冲。图中始终跟踪**逻辑通道 `bid=1` 上的 rank 3 → rank 0 发送方向**，该连接使用普通 NET 专用缓冲，初始 `base=0`。第 7 节复用这份输入，对照 [切换协议或算法后的变化](#diagram-protocol-slicing-comparison)。

<a name="diagram-slicing-hierarchy"></a>

### 5.0 连续推导与逐层放大 · 从输入到协议槽和 Proxy 请求

先用用户数组确定这一片的数据范围和长度，再用连接进度确定这一片对应的步和槽。图和正文都按这个依赖顺序展开。图中的算式随用随解释。例如轮数公式直接标出被除数是本 rank 的输入字节，除数是一轮的有效字节。到尾块时再标出轮起点、块位置、块距和有效元素数。

| 读图顺序 | 跟踪什么 | 这一段交给下一段 |
| --- | --- | --- |
| [5.1 用户数组怎么切](#51-先从物理缓冲换算到用户数组) · 图 1–3 | 从输入算每轮跨度，定位满块和尾块，再按有效元素切片 | `gridOffset/realChunkSize/offset/nelem` 与片内长度 |
| [5.2 连接怎么推进](#diagram-connection-step-zoom) · 图 4–5 | 固定一条发送边，数每轮发送多少个块，再算每块和整次操作的步数 | `nstepsPerLoop/chunkSteps/nsteps` 与片首逻辑步 |
| [5.3 GPU 和 Proxy 怎样在槽上交接](#diagram-simple-device-slices) · 图 6 | 用 `step` 取模选物理槽，把片长交给 Proxy | `buffSlot/sizesFifo/head/tail` 与实际网络请求 |

重新绘制的完整 SVG 放大图移至第 5.3 节计算结束处，请先按 5.1–5.3 的顺序得到所有数值，再看图核对。

<a name="51-先从物理缓冲换算到用户数组"></a>

### 5.1 用户数组怎么切 · 输入、轮、块、片

#### 5.1.1 这次调用给了什么

| 图上的值 | 它表示什么 | 本例怎样得到 |
| --- | --- | --- |
| `sendbuff` 与 `recvbuff` | 当前 rank 的本地 GPU 输入、输出基址 | 应用先准备这两份缓冲。各 rank 的地址和输入值可以不同，本例跟踪其中一个地址区间。 |
| `count=4,197,804`、`datatype=ncclFloat32` | 每个 rank 的元素数与元素类型。4,197,804 的单位是元素，`float` 每个占 4 B | 这是本节选定的 API 输入。选 `4,194,304+3,500` 个元素是为了同时观察后面算出的一个满轮和一个短尾轮。参数检查在 `ncclInfo.nBytes` 中保存 `4,197,804*4=16,791,216 B`。 |
| `comm->nRanks=4`、环顺序 `0 → 1 → 2 → 3 → 0` | 前者是通信器内的参与者数，后者决定本通道上谁发给谁 | 算例设定一个四 rank 的通信器和这条通道的环顺序。从 rank 0 数环位置，得到 rank 3 的 `ring->index=3`。GPU 的 `runRing` 把它读到 `ringIx`，把通信器的参与者数读到 `nranks`。 |
| `algorithm=Ring`、`protocol=Simple`、`nChannels=2`、`nThreads=288` | Host 选择的算法、协议、本次使用的通道数和每通道线程块的线程数 | 本例把它们设为 Host 选择后的结果。源码在 `getAlgoInfo` 写入选择结果，`computeColl` 以 `nThreads/WARP_SIZE=288/32=9` 写 `work->header.nWarps`，GPU 在 `runRing` 恢复 `nthreads=9*32=288`。 |
| `bid=1`、`channelId` | `bid` 是这次操作内的逻辑通道编号，`channelId` 是通信器里实际通道的下标 | 两个通道的 `bid` 分别是 0、1。算例选 `bid=1`。Host 入队把逻辑编号写进 GPU 的工作项，把实际通道号写进 `proxyOp->channelId`，各自用于算用户地址和定位连接。 |
| `buffSizes[SIMPLE]=4 MiB`、`NCCL_STEPS=8`、连接初始进度 0 | 协议缓冲总容量、环形协议槽多少、这次连接从哪个逻辑步继续 | 4 MiB 取 `computeBuffSizes` 的非 ARM 默认值，允许由 `NCCL_BUFFSIZE` 覆盖。8 是 `devcomm.h` 常量。连接进度 0 是本例的新连接起点，用来让图里的绝对步易于复算。 |

[API 参数与步宽常量](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/all_reduce.cc#L42-L60) · [换算输入字节](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/misc/argcheck.cc#L155-L180) · [环位置初始化](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/init.cc#L798-L828) · [协议缓冲默认值及覆盖](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/init.cc#L1059-L1147) · [协议槽常量与 warp 宽度](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L119-L178) · [Host 选择后的字段](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1215-L1250) · [GPU 获取工作项字段](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L137-L183) · [通道和工作项入队](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L3012-L3034)

#### 5.1.2 由输入推到每轮有多少元素

| 推导 | 式子里的每个量 | 结果交给谁 |
| --- | --- | --- |
| Host 的 `stepSize = 4 MiB / 8` | 4 MiB 是当前协议缓冲的总字节数，8 是 `NCCL_STEPS`，专用缓冲按相同容量划为 8 槽 | `524,288 B` 是一槽的物理容量。GPU Simple 原语再除以 `sizeof(float)=4`，以同名 `stepSize` 保存 131,072 **个元素**。 |
| `chunkSteps=8/2=4`、`sliceSteps=8/4=2` | 分子都取 `NCCL_STEPS=8`。分母分别来自 `ALLREDUCE_CHUNKSTEPS`、`ALLREDUCE_SLICESTEPS` 的源码定义。Ring + Simple 分支沿用 API 传入的这两个值 | 一次块级原语推进 4 步，每片推进 2 步。两者相除得到 `SlicePerChunk=2`，每片的 `StepPerSlice=2`，对应 GPU 的 `ProtoSimple<2,2>`。 |
| Host 的 `chunkSize=524,288*4` | 前者是一槽 524,288 B，后者是每块协议步数 `chunkSteps=4` | 每个名义满块 2,097,152 B。Simple 没有额外行内标记，Host 的 `chunkEffectiveSize` 仍为 2,097,152 B。GPU 对应的名义 `chunkSize=524,288` 个 `float`。 |
| GPU 的 `loopSize=2*4*524,288` | 2 是本次操作使用的 `nChannels`，4 是 Ring 每通道每轮的 `nchunksPerLoop=nRanks`，524,288 是一个名义块的元素数 | 一轮有 8 个用户块位置，跨度 4,194,304 个元素，对应 16,777,216 B。Host 按相同的通道数、块数和有效块字节数得出这个字节容量。 |
| Host 的 `nLoops=DIVUP(16,791,216,16,777,216)` | 分子为本 rank 的输入字节数，分母为一轮名义有效字节容量，`DIVUP` 向上取整以保留短尾轮 | 共 2 轮。GPU 的 `gridOffset` 是本轮起始元素下标，先为 0，再加 `loopSize` 到 4,194,304。尾轮元素余量为 `4,197,804-4,194,304=3,500`。 |

[AllReduce 步宽宏](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/collectives.h#L225-L234) · [Host 容量和轮数](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1547-L1657) · [GPU 原语模板](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L920-L930) · [设备端每槽的元素数](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L1235-L1253)

<a name="531-offset41943046512-的三个输入"></a>

#### 5.1.3 选同一块，看首轮和尾轮各从哪读

本例在 `bid=1` 上跟踪 rank 3 的首发。`runRing` 取 `ringIx=3`，执行 `modRanks(ringIx+nranks-1)=modRanks(3+4-1)=2`，所以两轮首发都选 `chunk=2`。下面用三个量算这个块在用户数组中的起点。

| 式子里的量 | 计算过程 | 本例结果 |
| --- | --- | --- |
| `gridOffset` | `runRing` 外层循环从 0 开始，每轮增加 `loopSize` | 首轮 0，尾轮 4,194,304。 |
| 位置号 `bid*nranks+chunk` | Simple 每通道前面有 `bid` 组、每组 `nranks` 块，再加当前块号。`bid=1`，`nranks=4`，首发 `chunk=2` 来自上面的 `modRanks` | `1*4+2=6`，从零编号的第七格。这里的 6 是用户数组里的位置号。第 5.2 节的 6 则数连接一轮发送几次。 |
| `realChunkSize` | 候选取 `min(chunkSize, ceil((size-gridOffset)/(nChannels*nranks)))`，再按 `(nthreads-WARP_SIZE)*sizeof(uint64_t)/sizeof(T)` 向上对齐。`size=args->count`；8 个位置来自两通道各四块。 | 首轮候选和对齐结果都是 524,288。尾轮候选 `ceil(3500/8)=438`。对齐粒度是 `(288-32)*8/4=512` 个元素，32 是一个 warp 的线程数，8 和 4 是两个类型的字节数。尾轮的块距因此是 512。 |
| `offset`、`nelem` | 先用 `gridOffset + 位置号*realChunkSize` 求用户起点。再用 `min(realChunkSize,size-offset)` 按输入终点裁有效元素数；负值进入 Simple 原语后钳为 0 | 首轮 `offset=3,145,728`、`nelem=524,288`。尾轮 `offset=4,194,304+6*512=4,197,376`，`nelem=min(512,4,197,804-4,197,376)=428`。 |

[GPU 的 `loopSize`、对齐与地址公式](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L142-L283) · [Simple 对负的元素数钳位](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L562-L578)

<a name="532-候选片长怎样变成实际写入长度"></a>

#### 5.1.4 将满块和尾块各展开成两片

`runRing::offset` 通过 `prims.send(offset, nelem)` 变成用户块的起点 `srcIx`。原语内部还有一个从 0 起的片内 `offset`，用已经处理的元素数找到下一片。用户读地址按 `sendbuff+srcIx+片内offset` 计算。原语选片宽时先算候选，再以 `nelem-片内offset` 裁出实际这一片的元素量。

```text
候选 sliceSize = max(ceil(nelem / (16 * SlicePerChunk)) * 16,
                    (stepSize * StepPerSlice) / 32)
```

| 算式里的量 | 具体来源与本例 |
| --- | --- |
| `SlicePerChunk=2`、`StepPerSlice=2` | 两者是 `ProtoSimple<2,2>` 的模板参数。前者数一个块的片数，后者数一片消耗的连接步数。 |
| `nelem`、`16` | `nelem` 是刚裁出的块内有效元素。源码的 16 元素粒度用于把均分候选向上对齐。首轮 `ceil(524288/(16*2))*16=262144`，尾轮 `ceil(428/(16*2))*16=224`。 |
| `stepSize=131072`、`32` | 原语的 `stepSize` 是一槽容纳的 `float` 元素数。第二项用一片的槽容量 `131072*2` 除以源码里的常量 32，作候选下限，结果是 8,192 个元素。 |
| 实际片长及长度登记 | 首轮候选取最大值 262,144，两片都写满。尾轮候选取 8,192，第 0 片遇到用户数组终点，只剩 428 个，第 1 片余量为 0。因此在用户数组这一侧，首轮两片各有 262,144 个元素，尾轮两片有 428 和 0 个元素。第 5.3 节再确定各片在哪个槽登记长度。 |

[Simple 候选、真实片长与片循环](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L566-L698) · [连接等槽、长度登记](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L318-L387)


#### 5.1.5 用同一张数据坐标图连接所有 GPU 字段

先用前面算出的块距和 `nelem` 展开用户数组，随后才引入连接进度。下图中范围单位均为 float 元素，除明确标注的 B。

```text
ncclWorkElem: count=4,197,804; nChannels=2; bid=1
              header.nWarps=288/32=9; sendbuff / recvbuff 为用户首地址
ncclShmem.comm: nRanks=4; buffSizes[SIMPLE]=4 MiB
ncclShmem.channel.ring.index=3（本例环中位置）
      │
      ├─ ProtoSimple<ALLREDUCE_CHUNKSTEPS/ALLREDUCE_SLICESTEPS,
      │                ALLREDUCE_SLICESTEPS> = ProtoSimple<2,2>
      ├─ stepSize = (4 MiB/8)/4 = 131,072 元素
      ├─ chunkSize = 131,072*4 = 524,288 元素
      └─ loopSize = 2*4*524,288 = 4,194,304 元素
                           │
sendbuff 整份数组          │ gridOffset 每轮 += loopSize
[首轮：4,194,304 个元素    ][尾轮：3,500 个元素]
  gridOffset=0              gridOffset=4,194,304
                            realChunkSize=roundUp(ceil(3500/8),512)=512
                            512=(nWarps*WARP_SIZE-WARP_SIZE)*8/4

尾轮块位置（每格块距512，不保证有效元素等宽）
           bid=0                        bid=1
chunk    0      1      2      3      |  0      1      2      3
格号     0      1      2      3      |  4      5      6      7
有效   [512]  [512]  [512]  [512]   |[512]  [512]  [428]   [0]
                                                   ↑
   首发 chunk=(ring.index+nRanks-1)%nRanks=(3+4-1)%4=2
   offset=gridOffset+(bid*nRanks+chunk)*realChunkSize
         =4,194,304+(1*4+2)*512=4,197,376
   nelem=min(realChunkSize,count-offset)=428
                                                   │
   prims.send(offset,nelem) → genericOp(srcIx=offset, nelem=428)
                                                   │
   SlicePerChunk=2，StepPerSlice=2
   候选 sliceSize=max(ceil(428/(16*2))*16,131072*2/32)=8192
   实际片长=min(候选, 本块剩余有效元素数)
        [slice 0: 428元素][slice 1: 0元素]  ← 固定2次握手
         srcIx+0          不访问用户数据
         1,712 B          0 B
```

两个线程相关量不能混淆：`header.nWarps` 决定算法参与线程数及对齐，`ncclShmem.groups[group]` 保存当前原语的来源/目的地址等线程协作信息；它不是额外的数据切分层。集合工作项也不会为每一个 chunk 保存独立的 Host 描述符。

<a name="diagram-connection-step-zoom"></a>
<a name="53-为何-host-算出-48而-gpu-数组只走两轮"></a>

### 5.2 连接怎么推进 · 先数一轮的发送，再算总步数

上一节已经得到两轮，以及每块的两片。现在固定 `bid=1` 上 rank 3 → rank 0 的发送连接，算 `step` 怎样沿这条边增长。Host 计算这个连接的方向预算，GPU 按环上的原语依次执行。

Host 按 `AllReduce + Ring` 写入 `info->pattern=ncclPatternRingTwice`。`getLoopInfo` 在这一个分支同时写 `nchunksPerLoop=nRanks=4` 和 `nstepsPerLoop=2*(nRanks-1)=6`。图 2 用前者排每通道的四个地址块，图 4 用后者数同一方向有几次块级发送。图 5 再把一次块级发送展开成 `chunkSteps=4` 个连接步。换成其他集合操作或算法时，两项取值按 [第 7.2 节的模式图](#diagram-collective-loop-patterns) 查。

图 4 的公式可直接读成 **2 个阶段 ×（4 个参与 rank − 每阶段已经持有数据的 1 个起点）= 6 次发送/轮**。两个阶段指归约分散和结果分发，4 来自本次通信器的 `comm->nRanks`。固定一条发送方向，每个阶段会有三个不同的块经过该方向。接下来把这六次发送逐条对到 GPU 原语。

图里跟踪的 `chunk=2` 在归约阶段走 **3 → 0 → 1 → 2**，在分发阶段走 **2 → 3 → 0 → 1**。固定其中一条边 **rank 3 → rank 0** 来看整轮，则轮转发送多个不同块。下面直接把 `runRing` 的原语和循环下标代进去。它的 `modRanks` 在参数达到 `nranks` 时减去 `nranks`，在这些表达式的取值范围内等价于对 4 取模。

| 阶段和原语 | `chunk` 怎样得到 | 固定边上的次数 | 首轮起始 `step` → 尾轮起始 `step` |
| --- | --- | ---: | --- |
| 归约分散，`send` | `modRanks(ringIx+nranks-1)=modRanks(3+4-1)=2` | 1 | `0 → 24` |
| 归约分散，`recvReduceSend` | 循环 `2 <= j < nranks` 取 `j=2、3`。代入 `modRanks(ringIx+nranks-j)` 得 `1、0` | 2 | `4、8 → 28、32` |
| 开始分发，`directRecvReduceCopySend` | `chunk=ringIx=3`。收到此块做最后一次归约，同时写本地结果并发给下一 rank | 1 | `12 → 36` |
| 继续分发，`directRecvCopySend` | 循环 `1 <= j < nranks-1` 取 `j=1、2`。同一取模式给出 `2、1` | 2 | `16、20 → 40、44` |
| 末尾接收，`directRecv` | `modRanks(ringIx+1)=modRanks(4)=0`，写本地结果后结束 | 0 | 只推进接收方向 |

因此固定发送方向的次数是 `(1+2)+(1+2)=6`。一轮在该方向走 `6 次块级发送 * 4 步/次 = 24 步`，两轮按半开区间记作 `[0,24)`、`[24,48)`。最终 `nsteps=nstepsPerLoop*nLoops*chunkSteps=6*2*4=48`。Host 存入 `ncclProxyOp.nsteps`，Progress 再复制到这条连接的 `ncclProxySubArgs.nsteps`。`chunkSteps/sliceSteps` 同时写到运行组的公共字段，发送进度按 2 步一片推进。

[Ring AllReduce 选择 RingTwice](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1287-L1302) · [`getLoopInfo` 的分支与算式](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1348-L1366) · [设备原语循环](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L244-L331) · [Host 写方向预算和步宽](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1633-L1657) · [Proxy 复制任务字段](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L611-L657)

<a name="52-跟踪两次实际的原语调用"></a>
<a name="diagram-simple-device-slices"></a>

<a name="533-片首步物理槽和-gpu--proxy-的交接"></a>

### 5.3 GPU 和 Proxy 怎样在同一个协议槽交接

把前两节的结果并起来。第 5.1 节知道尾轮第 0 片要读 428 个 `float`，第 5.2 节知道它是尾轮第一次 `send` 的第一片，从 `step=24` 开始。GPU 用前者确定它要搬多少字节，用后者确定搬到哪个槽。Proxy 从同一条连接得到这一片的槽号，再读取 GPU 登记的实际长度。

| 同一位置的原语调用 | GPU 用户读区间，单位为元素 | 片首 `step → slot` | `sizesFifo[slot]` | 发布后的 `tail` |
| --- | --- | --- | --- | --- |
| 首轮片 0 | `[3145728,3407872)` | `0 → 0` | 1,048,576 B | 2 |
| 首轮片 1 | `[3407872,3670016)` | `2 → 2` | 1,048,576 B | 4 |
| 尾轮片 0 | `[4197376,4197804)` | `24 → 0` | 1,712 B | 26 |
| 尾轮片 1 | 空，0 个元素 | `26 → 2` | 0 B | 28 |

1. **`step` 从哪来。** GPU 发送侧从连接的历史 `step` 进入本次原语，按 `SlicePerChunk*StepPerSlice=4` 对齐。本例以 0 开始。一轮走 24 步，所以尾轮片 0 从 24 起，下一片从 `24+StepPerSlice=26` 起。
2. **`slot` 从哪来。** 协议缓冲只有 `NCCL_STEPS=8` 个可复用物理位置，所以用 `step%8` 选片首。尾轮第 0 片 `24%8=0`，第 1 片 `26%8=2`。GPU 在专用路径按 `connEltsFifo+slot*stepSize` 求目的地址，这里的指针和 `stepSize` 都按元素计算。
3. **`sizesFifo` 与 `tail` 何时写。** GPU 等到有空位，在槽 0 登记 `428*4=1,712 B`，完成搬运与同步以后发布 `tail=24+2=26`。下一片为空，登记 0 B，仍按 `StepPerSlice` 把 `tail` 发布到 28。
4. **Proxy 怎样定位同一片。** `sub->base=ROUNDUP(resources->step,args->chunkSteps)` 来自发送连接保存的历史进度，本例为 0。`sub->transmitted` 是本次子任务已提交的相对步数，从 0 开始，每片取得请求后加 `args->sliceSteps=2`。轮到尾轮第 0 片时它为 24，`buffSlot=(0+24)%8=0`。Proxy 按协议缓冲基址加 `slot*524288 B` 求网络源地址，在其他队列条件满足且长度有效、`tail>24` 时，用 `sizesFifo[0]=1712` 提交这片。

[GPU 连接步对齐和 `tail` 指针](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L1105-L1125) · [GPU 发布步](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L415-L424) · [Proxy 初始化 `base/transmitted`](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2411-L2437) · [Proxy 取槽、判就绪、提交与推进](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2543-L2656)

[继续看同一尾片怎样经 Proxy 过网](#diagram-ring-tail-net) · [查看该发送计划在 Proxy 池里的位置](#proxy-ring-slicing-bridge) · [返回第 5.0 节总图](#diagram-slicing-hierarchy) · [返回阅读目录](#chapter14-reading-directory)

<a name="chapter14-ring-verified-overview"></a>

#### 5.3.1 计算完成后的 Ring Simple 总放大图

![新版 Ring Simple 数据切分图：宏、Host 规划、两张任务单、GPU 轮块片、连接进度和网络交接](proxy-data-diagrams/data-slicing-hierarchy.svg)

**新版图按函数和结构体逐层连接。** 从 API 和宏推导容量、步宽、轮数，再通过 ncclWorkElem 与 ncclProxyOp 分成两条路径。用户块、原语片、连接逻辑步和物理槽都有独立的可视化条带，最终汇合到同一片的 sizesFifo、tail 和网络请求。

## 6. 沿函数追 Host 提交、GPU 切分和网络传输

[返回阅读目录](#chapter14-reading-directory)

从已建好的通信器继续。6.1 先把本次工作传到 GPU 和 CPU Proxy，6.2 用刚算出的两个地址看双方怎样交接，6.3 回查协议缓冲的来源，6.4 再看网络后端如何细分已就绪的一片。若要从缓冲申请开始顺读，用 [第 10 节总图](#chapter14-end-to-end)。

<a name="2-host-怎样把任务交给-gpu"></a>


<a name="chapter14-runtime-dispatch"></a>

### 6.0 将切分计划交给代理：从实际连接选择到 GPU/Proxy 并行执行

#### 6.0.1 不是“集合走 NET、逐点走 P2P”：按方向连接的回调分发

![连接回调筛选、共享计划池、本地运行组和运行态进度图](proxy-data-diagrams/chapter14-proxy-dispatch.svg)


```text
ncclProxySaveColl(comm, op, nranks)          ncclProxySaveP2p(comm, op)
  Ring / RingTwice / Pipeline               opCount=channel.workFifoTail-1
    NeedProxy → ring.prev / ring.next       self → 直接返回
  Tree Up / Down                            nsteps=max(1,DIVUP(nbytes,chunkSize))
    tree.up / tree.down[i]                  root=peer，pattern=Send/Recv
  CollTreeUpDown                            │
    collTree.out: send[1],recv[0]            │
  普通集合 connIndex=0                      逐点 connIndex=1
                      └─────────────┬─────────────┘
                                    ↓
  SaveProxy(channel,type,peer,op,connIndex)
    peer<0 → 跳过
    connector = channel->peers[peer].send/recv[connIndex]
    transportComm == NULL → ncclInternalError
    transportComm->proxyProgress == NULL → 返回 ncclSuccess
           │                              │
           │ 有回调                       │ 无回调
           ↓                              ↓
    ncclLocalOpAppend               不进运行时 Proxy 计划池
           │                        P2P / SHM：GPU 原语直接访问
           │                        映射的连接缓冲或远端用户内存
           ↓
    NET / CollNet 对应 progress 回调
```

核对 `src/transport/p2p.cc` 的 `p2pTransport` 初始化表：收发端都有 `p2pProxySetup`、`p2pProxyFree`，但最后一个 `proxyProgress` 字段为 NULL。这是建连阶段的代理服务，不是运行时数据代理。NET 对应最后字段为 `sendProxyProgress` / `recvProxyProgress`；所以同一次 Ring AllReduce 的一条边可以是 P2P，另一条边可以是 NET；同一个 `ncclSend` 也能因实际连接不同选择 P2P、SHM、NET。对于 CollNet，独立使用其传输回调，不能把它等同于普通点对点 NET。

#### 6.0.2 计划对象如何变成运行对象（完整队列主干）

```text
Host 调用线程
ncclQueueElem.proxyOp（临时计划，随 channelId/peer/方向更新）
  └─ SaveProxy → ncclLocalOpAppend
       ├─ proxyConn.localRank → 目标代理的 ncclProxyOps
       ├─ freeOp 或 pool.freeOps[提交者 localRank] → 取得 opIndex
       ├─ memcpy(pool.ops[opIndex], proxyOp, sizeof(ncclProxyOp))
       ├─ op.connection = proxyConn.connection（绑定实际传输）
       └─ 用 op.next 串进 nextOps ... nextOpsEnd
            ├─ count 到 MAX_OPS_PER_PEER：可提前发布完整 opCount 链
            └─ ncclLaunchProxy → ncclProxyStart → ncclProxyPost
                                     │
                            pool.nextOps / nextOpsEnd
                            pthread_cond_signal
                                     │
Proxy 数据推进线程                  ↓
ncclProxyProgress
  ├─ progressOps(state.active) → args->progress(comm,args)
  └─ 空闲时 ncclProxyGetPostedOps（无活动且无计划则条件变量等待）
       ├─ 摘下 pool.nextOps 链到 state.nextOps
       ├─ ProxyAppend
       │    ├─ 已有运行组且 connection.shared && opCount 相同
       │    │     → ncclProxyOpToArgs(op,args,args.nsubs)
       │    ├─ 已有运行组但不满足合并条件
       │    │     → allocateArgs → ncclProxyOpToArgs(...,0) → nextPeer
       │    └─ 无运行组 → allocateArgs → ncclProxyOpToArgs(...,0)
       │                    → state.active 的 next 链
       └─ 计划描述符 opIndex 归还 pool.freeOps[提交者]
                    │
                    ↓
ncclProxyArgs (运行组)
  opCount, pattern, protocol, dtype, redOp
  chunkSteps, sliceSteps, chunkSize, progress, state, nsubs
    ├─ subs[0]: connection, channelId, peer, nsteps, nbytes
    │           base, posted, received, transmitted, done, requests[]
    └─ subs[1..]: 其他满足合并条件的独立连接任务（如果有）
                    │
             args.progress 函数指针
                    ↓
     NET sendProxyProgress / recvProxyProgress
     args.state=Ready → Progress → None
     progressOps → removeOp → 运行参数池复用
```

`ncclProxyOpToArgs` 把每个连接的 `nsteps/nbytes/channelId/connection/root` 写入 `subs[s]`，把协议、步宽等写入公共 `args`。共享运行组追加还会校验协议、数据类型、归约操作及步宽一致，且运行组仍为 Ready。**共享计划池存描述符，不存 GPU 用户数据；本地运行池存状态，不存用户数据；协议缓冲才存实际 payload。** `opCount` 集合来自 `comm->collOpCount`，逐点来自该通道的工作记录序号，不能拿它作用户数据偏移。

#### 6.0.3 把第 5 节同一尾片的两个坐标真正接起来

先计算本次连接的预算：RingTwice 的 `nstepsPerLoop=2*(4-1)=6`，第 5 节 `nLoops=2`，每次原语 `chunkSteps=4`，所以 `nsteps=6*2*4=48`。每轮在单发送连接上消耗 24 步；尾轮首发的两片起始相对步是 24 与 26。假定建连历史进度为 0，`base=ROUNDUP(resources->step,chunkSteps)=0`。若历史进度不是 0，则加真实 base 后取模，不能直接使用 24 和 26 作槽号。

```text
Host 传给 NET Proxy 的一条方向计划
  op.channelId=实际通道号; op.nsteps=48; op.chunkSteps=4
  op.sliceSteps=2; op.chunkSize=2 MiB; op.nbytes=1 MiB（接收容量上限）
                          │ ncclProxyOpToArgs
                          ↓
  args.chunkSteps=4; args.sliceSteps=2; sub.nsteps=48
  sub.base=0; sub.posted/transmitted/done 从0起，按2推进

GPU user coordinate                      NET connection coordinate
gridOffset=4,194,304                     base=0
bid=1, chunk=2                           transmitted=24
realChunkSize=512                        absoluteStep=base+transmitted=24
offset=4,197,376                         buffSlot=24%8=0
nelem=428                                stepSize=512 KiB
     │                                         │
     └─ prims.send → genericOp → waitPeer ──────┤
          检查 head 信用                       │ 专用缓冲基址+0*512 KiB
          选 connEltsFifo/offsFifo/direct ptr    │
          sizesFifo[0]=428*4=1712 B ────────────┤
          ReduceOrCopyMulti（SM 搬运/归约）     │
          同步 / 必要的 system fence           │
          postPeer → tail=24+2=26 ─────────────┘
                                                ↓
 sendProxyProgress:
   posted 预留可用窗口；transmitted<posted 且窗口允许
   sizesFifo[0]!=-1 且 tail>24（Simple）
   → ncclNetIsend(..., buff, 1712, ..., &requests[0])
   → 请求成功提交：sizesFifo[0]=-1，transmitted+=2
   → ncclNetTest 完成：done+=2，专用路径返还 head 信用

 recvProxyProgress（接收端独立 base/posted/received/transmitted/done）:
   ncclNetIrecv(...,容量 min(stepSize*sliceSteps,sub.nbytes),...)
   → ncclNetTest → received+=2
   → 必要时 ncclNetIflush + ncclNetTest
   → transmitted+=2，发布 recvTail
   → 接收 GPU waitPeer → ReduceOrCopyMulti → postPeer 更新 head
   → Proxy 观察 head → done+=2，下一轮复用槽
```

发送的 `sizesFifo` 是 GPU 等待/选址阶段登记的长度，**它可以早于实际数据搬运完成**；NET Simple 不能只凭 `sizesFifo!=-1` 就发送，必须等 tail 越过片首步。LL 改用行标记检查，LL128 另按协议条件检查标记。接收端提交的容量不是实际有效字节数；网络请求完成也不是接收 GPU 已消费，接收 `done` 要等 GPU 的 head。以上示例采用集合 NET 专用缓冲；共享地址的逐点例子见第 8.2.4 节。

源码：[proxy.cc](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc) · [net.cc](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc) · [p2p.cc](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/p2p.cc) · [prims_simple.h](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h)。

### 6.1 Host 怎样把工作项交给 GPU，把计划交给 Proxy


**设备端完整的主干函数分发（不是 Host 直接调用 runRing）：**

```text
cudaLaunchKernel / Group 启动路径
 → common.h::ncclKernel<Fn,T,RedOp,Algo,Proto,FnIndex>
    blockIdx.x → 实际 channel
    copyToShmem → ncclShmem.comm / channel
    内联 first 或 workFifoDev[channel.index] → ncclShmem.work
    header.funcIndex == FnIndex ? RunWork<...>.run : ncclFuncs[funcIndex]()
      集合：RunWork → RunWorkElement.run → AllReduce runRing / Tree / CollNet
        → 原语 send / recvReduceSend / directRecvReduceCopySend 等
      逐点：RunWork<ncclFuncSendRecv,...>.run
        → 按 ngroups/warpStart/nWarps 分组 → runSend / runRecv
    Simple 原语 → genericOp → waitPeer → ReduceOrCopyMulti → postPeer
    LL / LL128 → 各自的原语装填、标记判断与步数推进
    header.isLast → 结束；否则继续取下一条 workFifo 记录
```

设备从 `workFifoDev` 复制工作项到共享内存，与 `pool->ops[]` 没有直接读写关系。Proxy 只能通过连接控制字段看到 GPU 的片就绪和消费进度。设备入口见 [common.h](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/common.h)。



[返回第 6 节开头](#6-沿函数追-host-提交gpu-切分和网络传输) · [返回阅读目录](#chapter14-reading-directory)

从算法队列取到的 `workFifo` 槽装的是任务描述，GPU 在 Simple 缓冲复用的槽装的是这一次通信的数据。第 10 节总图保留这两条独立的地址来源。

1. `ncclAllReduce` 构造 `ncclInfo`，`ncclEnqueueCheck` 做参数检查。`ncclSetupCollKernel` 从 `comm->enqueueInfo->elemList` 取 Host 暂存项，`computeColl` 选择或沿用算法、协议、通道数与线程数，填 `eqElem->work.elems[0]` 和 `eqElem->proxyOp`。单 rank 配合内建归约操作时可以提前走本地设备内存复制。
2. `ncclEnqueueHostSetup` 调 `ncclEnqueueCollKernel`。`getNextChannel` 选实际 `channelId`，普通模式按 `lastChannel` 轮转，聚合时可选较短队列。该通道先用 `channelId` 和 `pattern` 调 `ncclProxySaveColl` 保存需要推进的连接方向，再填 `elem->bid`，把设备工作项写到 `workFifo`。Host 按 `workFifoTail % NCCL_MAX_OPS` 等到空闲槽；聚合时也可把函数编号和 warp 数匹配的项合并。
3. 各通道入队后，`setupLaunch` 标记末条记录，按需同步 GDRCopy 工作记录镜像。随后 `ncclLaunchProxy` 调 `ncclProxyStart`，发布余下的非空暂存链。入队期间暂存链满时也可提前发布完整前缀，实际推进由建连时创建的 `ncclProxyProgress` 线程执行。Ring 的连接方向来自 `prev/next`，Tree 与 CollNet 取各自的拓扑边。
4. 普通即时路径经 `ncclLaunchBarrier` 后调用 `ncclLaunchKernel`。设备的 `ncclKernel` 用 `blockIdx.x` 选实际通道，先载入通信器和通道，再从 `workFifoDev` 取工作项。满足内联条件时通道 0 可用 kernel 参数 `first`。通过中止检查后，已取走的 FIFO 记录可标 `Unused`，`index` 随之推进。
5. `RunWork` 由 `funcIndex` 分派到具体设备算法，在允许的 warp 范围内读 `&work->elems[e]`。算出用户区间后，GPU 原语另从已经准备的 `devPeers` 取 `conn`；传输再按 `conn->step`、`head`、`tail` 与 Proxy 协作。

[提交入口](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L3748-L3827) · [建立工作项与内联候选](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1909-L1958) · [选通道和入队](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2978-L3069) · [发布](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L3120-L3166) · [GPU 读记录](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/common.h#L528-L630)

![Host 工作项字段、设备取队列与内联路径](proxy-data-diagrams/host-work-to-device.svg)

<details>
<summary>从 Host 算计划、GPU 算地址到 Proxy 读协议状态的实际执行流程</summary>

![从 Host 算计划、GPU 算地址到 Proxy 读协议状态的实际执行流程](proxy-data-diagrams/split-levels.svg)

</details>

<a name="proxy-operation-hierarchy"></a>

#### 6.1.1 Proxy 的共享计划池、本地运行参数池和数据缓冲

[返回第 6 节开头](#6-沿函数追-host-提交gpu-切分和网络传输) · [返回阅读目录](#chapter14-reading-directory)

**池**是预先或分批申请的一组可反复使用的位置。读这段源码时，需要同时问两个问题。**这块内存里放的是什么**，以及**谁能取这个位置，什么时候可以把它给别人用**。

| 先认名字 | 这个对象里实际放什么 | 共享或本地的范围 |
| --- | --- | --- |
| **共享计划池** · `ncclProxyOpsPool` | `ops[]` 中放 Host 生成的 `ncclProxyOp`。一条记录写连接、`opCount`、步数预算和协议 | 同一个目标 Proxy 的提交者可在本机跨进程映射同一段共享内存。提交者各有自己的空闲槽范围 |
| **Host 本地空闲链** · `ncclProxyOps.freeOp` | 一个整数链头，靠 `pool->ops[index].next` 串出后续索引 | 每个 Host 通信器为每个目标代理保留一份本地链头。领到链只改使用权，记录仍在共享计划池原位置 |
| **Progress 本地运行参数池** · `ncclProxyPool` | `elems[]` 中放运行记录 `ncclProxyArgs`，每条记录内嵌 `subs[]` | 目标 Proxy 的数据推进线程自己分配、自己回收。Host 的提交代码只写计划池 |
| **Service 本地连接池** · `ncclProxyConnectionPool` | `ncclProxyConnection` 持有方向、回调表、传输资源和追加队列位置 | Proxy 服务线程创建。建连后同一个对象可以被以后多批计划和运行项引用 |
| **NET 共享数据缓冲区** · `ncclProxySharedP2p` | `cudaBuff` 或 `hostBuff` 指向 GPU 装填、网络收发的协议字节。相同对象上的 `proxyAppend[]` 单独保存运行队列尾指针 | 数据是否共享由传输建连配置决定。普通 NET 共享区按本机 rank、发送或接收方向、实际通道分区 |
| **网络后端请求池** · 如 InfiniBand 的 `reqs[]` | 网络后端正在做的请求对象。Proxy 的子项用 `requests[]` 记请求句柄 | 后端通信对象自己维护，请求完成后归还 |

<a name="proxy-pool-lifetimes"></a>

##### 一、池是怎样申请的，容量怎样算，取完又怎样归还

![Proxy 共享计划池、本地空闲链、本地运行参数池和协议缓冲区的分配、下标、指针与回收](proxy-data-diagrams/proxy-pool-lifetimes.svg)

**1. 共享计划池由谁创建，提交者怎样看到同一批槽**

1. `ncclProxyConnect` 将 `ncclProxyMsgInit`、传输编号、方向和提交者的 `comm->localRank` 发给目标代理。Service 的 `proxyConnInit` 从连接池领一个连接。若该方向有 `tcomm->proxyProgress`，第一次进入 `proxyProgressInit` 才申请计划池和启动 Progress。后续连接可以使用同一个目标代理的计划池。
2. `proxyProgressInit` 以 `sizeof(ncclProxyOpsPool)` 为长度执行 `ncclShmOpen(..., create=1)`。底层创建 `/dev/shm/nccl-XXXXXX`、调 `ftruncate` 并用 `MAP_SHARED` 映射。代理保存 `progressState.opsPool`。Service 把文件名的六字节后缀发给提交者，提交者打开同一个文件并用 `MAP_SHARED` 映射，保存到 `comm->proxyState.proxyOps[proxyConn->localRank].pool`。两边虚拟地址可不同，通过数组索引定位同一条记录。两次调用的设备地址输出都传 `NULL`，这块计划池供 CPU 使用。
3. 池的固定数组是 `ops[MAX_OPS_PER_PEER*NCCL_MAX_LOCAL_RANKS]`。64 位算例中 `NCCL_WORK_SIZE=512`、`sizeof(ncclWorkElemP2p)=32`，所以一条 GPU 工作记录可放 `512/32=16` 个逐点工作项。代入得到 `MAX_OPS_PER_PEER=2*32*16=1024`，即**每个本机提交者拥有 1,024 个计划槽**。按 `NCCL_MAX_LOCAL_RANKS=64` 预留 65,536 个槽，每槽 64 B，纯计划数组占 **4 MiB**。实际共享映射申请整个结构体，包含两个发布链索引、64 个空闲链头、互斥量和条件变量。常见 Linux x86-64、glibc 布局下是 **4,194,656 B**，即 4 MiB 再加 352 B。初始化只为 `r < comm->localRanks` 的提交者建立空闲链。

[Service 初始化连接](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L2711-L2747) · [客户端打开计划池](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L2356-L2418) · [实际分配与初始化](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L2538-L2607) · [共享映射及设备地址参数](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/misc/shmutils.cc#L108-L205) · [结构体与宏](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/proxy.h#L305-L382) · [工作记录容量](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L730-L811)

**2. Host 本地空闲链，怎样从共享池取得一条计划**

设目标 Proxy 的本机编号是 0，提交者的本机编号是 2。Host 先定位自己进程里的 `proxyOps[0]`，再在其映射指向的共享池里找 `freeOps[2]`。两个下标分别回答“交给谁”和“这批槽属于谁”。

| 时间点 | 哪个字段变化 | 这个例子里看到的值 |
| --- | --- | --- |
| 该代理刚建池 | `pool->freeOps[2]` 指向提交者 2 的可领取链头 | `2*1024=2048`。链是 `2048 → 2049 → … → 3071 → -1` |
| Host 第一次无本地空闲槽 | `ncclLocalOpAppend` 用比较并交换把共享链头取走，并将它置为 `-1` | 本次从 `ops[2048]` 写入计划，余链头 `2049` 存入 Host 的 `proxyOps[0].freeOp`。下次直接取 `ops[2049]` |
| Host 暂存并发布 | `nextOps/nextOpsEnd` 先在 Host 手中链接；`ncclProxyPost` 再把链交给共享端的 `pool->nextOps/nextOpsEnd` | 刚写的槽从空闲链进入待发布链。满门槛提前发布时用尾部 `opCount` 保留未凑齐的最后一组。正常 `ncclProxyStart` 会把剩余链交给 Progress |
| Progress 领取并复制 | `state->nextOps` 接收已发布链。对每个 `opIndex` 调 `ProxyAppend`，再以 `opIndex/1024` 确定归属 | `2048/1024=2`。这一槽处理完后并回共享 `freeOps[2]`，允许 Host 再领。真正传输随后通过已复制进运行记录的字段推进 |

本地 `ncclProxyOps` 数组按 `comm->localRanks` 分配。在上述 64 位布局，每个目标代理的本地记录只有 **24 B**，内容为 1 个指针和 4 个整数。`freeOp` 可以暂存多个槽的使用权，前后关系仍写在共享 `ops[].next`。Host 的本地链和共享链都空时，提交者用 `sched_yield()` 等归还。提前发布的 `count==1024` 数的是某个目标代理的**暂存描述符**。例如暂存满 1,024 条时，尾部同编号有 4 条，则先发布前 1,020 条。这个门槛和数据窗口里的 8 step 或 16 个共享槽各自独立。

[两个下标的来源](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L2356-L2418) · [本地领取、复制和提前发布](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L884-L988) · [取链、转换与按归属归还](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1614-L1744) · [正常提交余链](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1954-L1978)

**3. Progress 运行参数怎样从本地池领取**

`allocateArgs` 发现 `state->pool==NULL` 时才以 `ncclCalloc` 分配一块 `ncclProxyPool`。源码中批块的定义就是 `next + elems[PROXYARGS_ALLOCATE_SIZE]`，其中 `PROXYARGS_ALLOCATE_SIZE=NCCL_MAX_OPS=2048`。每个 `elems[i]` 是一条运行组记录，**记录内部已经预留了 32 个 `ncclProxySubArgs`**。`args->nsubs` 表示本组真正填了几个。循环只访问这些有效项。新增第一个子项领取一条 `args`，以后能合入的计划直接填同一条记录里的下一个 `subs[s]`。

在上述 Linux x86-64 布局下，`sizeof(ncclProxySubArgs)=216 B`，其中 `requests[8]` 与 `profilingEvents[8]` 各占 64 B。`sizeof(ncclProxyArgs)=7096 B`，其中数组占 `32*216=6912 B`。一批占 `8+2048*7096=14,532,616 B`，约 **13.86 MiB**。这里的 2,048 是**一次扩容的记录数**。用光时可以再分一批，和 GPU 的 `workFifo` 容量分开理解。

`state->pools` 指向全部已分配的批块链，负责退出时逐块释放。`state->pool` 指向当前空闲运行记录链，负责平时取还。普通 NET 运行完成一条连接方向时，`sub->done` 达到它自己的 `nsteps` 后才把 `args->done` 加一。整个组达到 `args->done==nsubs` 时，`removeOp` 把记录放回空闲链，并让同一追加位置的 `nextPeer` 接手。计划槽和运行记录可在两个不同时间归还。

[运行参数批块与分配算法](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L91-L178) · [子项和运行组的完整布局](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/proxy.h#L139-L300) · [普通 NET 发送结束](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2694-L2709) · [运行记录归还和批块释放](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1387-L1424) · [退出时释放批块](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L2045-L2067)

**4. 数据缓冲区、连接池和请求池怎样得到容量**

| 对象 | 创建、容量和范围 | 运行时定位与回收 |
| --- | --- | --- |
| 普通 NET 专用协议缓冲 | `sendProxyConnect/recvProxyConnect` 按协议把 `comm->buffSizes[p]` 加入连接映射。在第 5 节 4 MiB Simple 算例中，一条连接方向的 Simple 缓冲里有 8 个 512 KiB 槽 | 用 `base+相对step` 取模，地址是协议基址加 `buffSlot*512 KiB`。本端发完或收端 GPU 消费后可复用数据槽 |
| 普通 NET 共享数据区 | `sharedBuffersInit` 首次给本 `localRank`、本方向设置大小。正常共享建连传入 `comm->p2pnChannels`，可由代理 SharedInit 消息先建发送区。公式为 `nChannels*(16/8)*buffSizes[SIMPLE]/SENDRECV_SLICEFACTOR`，等价于 16 槽每通道乘以槽长。在 4 MiB、`SENDRECV_SLICEFACTOR=4` 时，一个槽 **128 KiB**，一个通道 **2 MiB**，8 通道一个 rank 的一个方向 **16 MiB**。发送和接收均建同等数据区时合计 32 MiB | `useGdr` 决定选择设备内存或固定页主机内存。设备内存跨进程时交换 CUDA IPC 句柄。共享基址和长度进入 `connectMap`，Proxy 按相应基址注册给网络后端，GPU 用本端映射拿到 `conn.buffs[SIMPLE]`。每片的池内偏移通过 `offsFifo[buffSlot]` 交接，以引用计数判断何时释放整个方向的数据区 |
| CollNet 共享数据区 | `sharedBuffersInit` 用 `2*nChannels*buffSizes[SIMPLE]`，发送区和接收区各占一半。举例 8 通道、4 MiB Simple 时共 **64 MiB** | `globalSlot=(type*NCCL_STEPS+slot)*nChannels+channel`，基本槽步长是 `buffSizes[SIMPLE]/NCCL_STEPS`。归约分组再按 `args->chunkSize` 布置各通道的片。其 `reqFifo[group][slot]` 用来交接结果地址和完成状态 |
| Service 本地连接池 | `ncclProxyNewConnection` 按 **128** 条扩一批，`id=(bank*128)+offset`。上述 64 位布局的连接记录 56 B，每批连接本体 **7,168 B**，另有批指针表和传输资源 | Service 建连时传回连接指针作为代理标识。每条 `op` 和转换后的 `sub` 引用它，运行时由 `transportResources` 找数据缓冲和连接进度。退出时逐个调用传输清理，再释放批 |
| 内置 InfiniBand 请求池 | 每个后端 `ncclIbVerbs` 的 `reqs[]` 容量 `NCCL_NET_MAX_REQUESTS*NCCL_NET_IB_MAX_RECVS=8*8=64` 条，字节数为 `64*sizeof(ncclIbRequest)` | `ncclIbGetRequest` 选空闲记录，`Test` 确认完成后标回空闲。一个请求内部可拆到多个队列对 |
| 内置 Socket 请求池和线程任务队列 | 每个 `ncclSocketComm` 有 8 条 `requests[]`。数据线程第一次取任务时另分配队列，`len=MAX_REQUESTS*ceil(nSocks/nThreads)` | 请求记录分配成功标 `used=1`。本次请求按数据套接字划出的子段进入线程队列，相关完成后归还。这里的 `nSubs` 是 Socket 请求内部的任务数 |

上表数据容量以 4 MiB Simple 为例。容量实际取 `comm->buffSizes[SIMPLE]`，它可由环境配置覆盖，ARM 的默认值是 1 MiB。**共享槽 128 KiB、专用槽 512 KiB、逐点算例的 `chunkSize=64 KiB` 属于不同计算**。逐点算例用一部分槽容量处理一个 64 KiB 原语块，末块只发送剩余 32 KiB。NET 的共享连接还会把**整个区的大小**记进 `resources->buffSizes[SIMPLE]`，所以回调中同名局部 `stepSize=resources->buffSizes[p]/8` 在共享模式属于请求容量计算。共享寻址用的是 `sharedBuffersGet` 的 128 KiB 步长，发包实际字节取 GPU 发布的 `sizesFifo[buffSlot]`。

[默认值与配置](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/init.cc#L1059-L1148) · [共享数据区的申请与槽地址](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1102-L1198) · [SharedInit 与回收](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1249-L1314) · [连接数据映射](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1673-L1703) · [注册与返回映射](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1759-L1768) · [共享接收地址与容量](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L3133-L3169) · [CollNet 数据区](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L1097-L1151) · [连接池](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L2117-L2298) · [InfiniBand 请求池](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L2392-L2430) · [Socket 线程队列](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_socket.cc#L1420-L1461)

<a name="proxy-count-and-subs"></a>

##### 二、沿着指针走一遍，从计划槽到运行组和 subs

从物理对象往里读是 **共享 `ops[opIndex]` → 转换 → 本地 `elems[i]` → `args->subs[s]` → 连接资源及当前数据槽**。`opIndex` 选共享记录的位置，`opCount` 是存入记录的值。两条计划可以占不同槽却带同一个 `opCount`。转换时，第一条计划写 `args->opCount` 并初始化公共参数，后续子项不再存一份 `opCount`，而是由它所属的 `args` 表示是哪个操作。源计划槽归还以后，运行组仍然保有自己的编号、连接和进度。

| 数据或成员 | 谁赋值 | 为什么需要它 |
| --- | --- | --- |
| 集合 `ncclProxyOp.opCount` | `ncclEnqueueCollKernel` 对当前工作选实际通道，逐通道设置 `proxyOp->opCount=comm->collOpCount`，全部通道处理完才 `collOpCount++` | 让同一次本地集合操作的多个方向计划可以被归到同一操作。是否聚在同一个运行组，还要看追加位置和共享条件 |
| 逐点 `ncclProxyOp.opCount` | `ncclEnqueueP2pKernel` 先选择沿用或新建一条 `ncclWork`，再由 `ncclProxySaveP2p` 写 `channel->workFifoTail-1` | 表示这个通道的逻辑工作记录序号。多个不同 peer 可占同一记录的空闲工作项，因而拥有同一个编号；环形记录的实际槽另用 `% NCCL_MAX_OPS` 求得 |
| `comm->opCount`、`ncclProxyOps.count` | 前者由 `ncclProxyStart` 递增并用于本地提交计数和日志；后者由 `ncclLocalOpAppend` 每暂存一条计划加一 | 前者回答已走过多少次本地提交点，后者回答某个目标代理当前有多少条待发布计划。提前发布检查的是后者，截留尾部才比较计划内的 `opCount` |
| `connection->proxyAppendPtr` | 传输建连时写入。专用 NET 指向连接自己的 `proxyAppend`；共享 NET 指向该本机 rank、方向、实际通道的 `proxyAppend[channelId]`；CollNet 用 `proxyAppend[2*netDev+方向]` | 它指向某条追加链的尾指针地址。Progress 先找到这条链，再用尾组的 `opCount` 判定是否尝试合并；编号相同的其他追加链可以独立推进 |
| `args->subs[s]`、`args->nsubs` | `ncclProxyOpToArgs` 将每条计划的 `connection/channelId/nsteps/nbytes/root` 复制为 `sub->connection/channelId/nsteps/nbytes/peer`，并写 `nsubs=s+1` | 每个子项持有一条连接方向的执行进度。NET 接收可在运行开始时重排子项，处理时一直用当前数组位置搭配当前子项自己的字段 |
| `args->sliceSteps/chunkSteps/chunkSize/protocol` | 第一条计划构造运行组时写公共字段。追加时核对 `sliceSteps/chunkSteps/protocol/dtype/redOp` 并要求尾组仍为 `ncclProxyOpReady` | 普通 NET 回调按公共步进和协议跑各子项，各自的终点仍取 `sub->nsteps`。追加检查没有比较 `chunkSize`；逐点 GPU 用各自 `workElem.chunkSize`，各自步数在 Host 已算好。CollNet 共享放置和打包使用 `args->chunkSize` |
| `args->next`、`args->nextPeer` | `ProxyAppend` 将一个追加位置的首组放进 `active` 的 `next` 链；同一位置的后继组挂在 `nextPeer` | `progressOps` 遍历各位置的活动首组。首组完成时 `removeOp` 把 `nextPeer` 提到原位置。没有后继时从活动链摘除，并清该链的追加尾指针 |

依次代入 `ProxyAppend` 的三个分支就能判断一条计划放在哪。追加位置为空时，新建组，填 `subs[0]`，加入 `active`。已有尾组且 `shared && args->opCount == op->opCount` 时，尝试填 `subs[args->nsubs]`；容量、公共字段和 Ready 状态由转换函数检查，条件被破坏时报错。已有尾组且合并条件不成立时，申请新组挂到尾组的 `nextPeer`。普通 NET 发送/接收分别执行各自的回调。上面的编号属于本地调度，即使对端或另一个通道碰巧使用同一个整数，也要回到各自的连接和追加位置解释。

[集合编号与自增](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2989-L3069) · [逐点如何装进工作记录](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2475-L2492) · [逐点选择记录后再编号](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2789-L2842) · [逐点编号与步数](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1326-L1343) · [计划转运行组](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L611-L657) · [追加分支](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L705-L759) · [完成后的接续](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1387-L1424) · [NET 方向建连](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1625-L1655) · [CollNet 的收方向追加位置](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L1514-L1520)

<a name="diagram-proxy-pool-object-zoom"></a>

###### 放大图 · 共享池、两条计划、同一运行组、两个 sub

![从目标 Proxy 的共享计划数组放大到提交者分区、两条计划的 opCount、本地运行组的 subs，再放大各连接的一片和共享数据槽](proxy-data-diagrams/proxy-pool-object-zoom.svg)

图的前三层沿**内存中的位置**逐层放大。从目标代理的共享计划池选提交者 2 的区间 `[2048,3072)`，再选 `ops[2048]` 和 `ops[2049]`。例中两条计划各有自己的连接和步数，因同一逐点工作记录而都带 `opCount=40`。到第四层才从共享记录跨到本地参数池。若合组条件成立，一条 `args` 保存公共编号和 `nsubs=2`，它的 `subs[0]` 和 `subs[1]` 各自保存 13 步和 5 步。**下标 2048、操作编号 40、运行组中的下标 0 处在不同层。**

图底再把每个 sub 的最后一个 32 KiB 片放大为协议控制槽与共享数据槽。两条连接各自在控制槽 4 写偏移，但实际数据落到共享区内槽 8 和 9。原共享计划槽在转换后就能归还，协议字节在该片完成后才能复用，参数池中的整条 `args` 要等两项都完成才能归还。[继续看双子项逐格复算](#proxy-two-subs-slicing) · [回到池的分配与容量](#proxy-pool-lifetimes)

<a name="diagram-proxy-pools-and-payload-bridge"></a>

###### 同一条 32 KiB 尾片，从申请池到网络请求

![Proxy 共享计划池、本地参数池和共享数据区在同一逐点尾片中的作用，带字段来源、地址计算和回收顺序](proxy-data-diagrams/proxy-pools-and-payload-bridge.svg)

先读这三个名字对应的所有者。**共享计划池**由目标 Proxy 的服务线程创建，Host 和 Progress 从各自地址映射同一段 CPU 内存，交换的是操作描述符。**本地运行参数池**由 Progress 在需要一个新运行组且空闲链用完时申请，其他进程通过共享记录交付任务。**共享数据区**由 NET 建连时按本机 rank 和连接方向申请，保存 GPU 原语装填后的字节，由 GPU 和网络后端访问。Host 的 `freeOp` 是本地变量，用共享数组里的整数索引串起它已经领到的空闲位置。

| 要回答的问题 | 哪个对象或字段给出答案 | 同一个 32 KiB 尾片中的用法 |
| --- | --- | --- |
| Host 到哪个共享数组领槽 | `proxyConn->localRank` 选目标代理的 `proxyOps[目标]`；`comm->localRank` 选该池的 `freeOps[提交者]`。Service 通过 `proxyProgressInit` 创建，提交者收到路径后打开 | 目标 0，提交者 2。典型值每区 1,024 条 64 B，整池计划数组 4 MiB，加同步结构后为 4,194,656 B |
| 计划在哪，属于哪次工作 | `pool->ops[opIndex]` 是计划的位置；它保存 `connection/channelId/nbytes/nsteps/opCount` 等字段 | A 在 `ops[2048]`。逐点的 `opCount=40` 从通道工作记录序号 `workFifoTail-1` 得到。A 的 `nbytes=800 KiB` 是段长，给出 `nsteps=13`。集合走 `comm->collOpCount`，且 `op.nbytes` 保存每片物理容量预算 |
| 同一组怎样容纳两个连接 | `connection->proxyAppendPtr` 先选追加链。共享尾组编号相等时检查 Ready 和公共参数，再由 `ncclProxyOpToArgs` 复制。一个 `args` 在本地 `ncclProxyPool.elems[]` 中，内部有 `subs[32]` | 一批有 2,048 条组记录，Linux x86-64 示例为 14,532,616 B。示例 `args->opCount=40`，`nsubs=2`，A 和 B 分别在 `subs[0]` 和 `subs[1]`。每个 `sub` 持自己的连接和预算。不同追加链可以各有一个同编号的 `args` |
| GPU 从哪里读 32 KiB | 逐点 GPU 工作项的 `buff/count/chunkSize`，以及 `runSend` 的段内 `offset/nelem` | `buff=用户首地址+1536 KiB`、`offset=768 KiB`。`nelem=32 KiB`，对应原始消息 `[2304,2336) KiB`。这里用逐点的 `T=int8_t` 表示字节 |
| 这 32 KiB 放进哪个共享数据槽 | `sub->connection->transportResources` 指向连接资源。相对步加 `base` 取模得到 `buffSlot`。共享分支再用 `nsubs` 与当前数组位置 `s` 算池内地址，公布到 `offsFifo[buffSlot]` | 8 通道、单向共享数据区为 `8*16*128 KiB=16 MiB`。A 的控制槽 `(0+12)%8=4`，共享区内槽 `(12%8)*2+0=8`，通道 5 的全局槽为 88。GPU 从 `offsFifo[4]` 拿到 11,264 KiB 字节偏移 |
| 网络实际交付多少字节 | GPU 发布 `sizesFifo/尾部进度`，`sendProxyProgress` 按协议等就绪，用连接映射的基址和已登记长度调用 `ncclNetIsend` | `sizesFifo[4]=32768`。请求带数据区已有的注册句柄和匹配标签，返回的请求句柄入 `sub->requests[buffSlot]`。请求完成、运行组完成、共享计划归还各有自己的条件 |

这一片的地址有两个单位。**应用坐标**是从用户首地址偏移 2,304 KiB。**协议坐标**是从共享协议区基址偏移 11,264 KiB，并经控制槽 4 交接。通信器同时为同一操作生成 GPU 工作项和 Proxy 计划，所以两条路径在**连接、绝对步和协议槽**相遇。第 7 节的 Ring 专用协议对照把共享池寻址换成 `buffSlot*stepSize`，对应的实际长度仍从 `sizesFifo` 读取。

[计划池创建与打开](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L2356-L2418) · [计划池分区](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L2538-L2607) · [运行池申请](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L91-L178) · [转换与合并](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L611-L759) · [数据区大小与地址](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1102-L1198) · [设置共享偏移和提交](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2450-L2656) · [三种协议统一对照](#diagram-protocol-slicing-comparison)

<a name="proxy-ring-slicing-bridge"></a>

##### 三、回到 Ring Simple 的同一块，把两套坐标对齐

[查看第 5.0 节数据逐层放大](#diagram-slicing-hierarchy) · [查看第 10.3.1 节两端续发](#chapter14-same-chunk) · [返回阅读目录](#chapter14-reading-directory)

![同一 Ring Simple 尾块的 GPU 数据切分与 Proxy 计划池、运行参数池和协议缓冲区对齐](proxy-data-diagrams/proxy-operation-hierarchy.svg)

用第 5 节的 **rank 3 → rank 0、逻辑通道 `bid=1`、轮内 `chunk=2`** 做对照。两条路径从同一次 Host 操作开始，会合在**这个发送连接上的协议起始槽**。以下演算取本次集合编号 `opCount=17`，假设发送连接初始 `base=0`，走 Ring 的普通 NET 专用缓冲。

| 同一个操作中的层次 | GPU 的数据坐标 | Proxy 此时看的字段 |
| --- | --- | --- |
| 一次操作和一轮 | 用户数组有 4,197,804 个 `float`。首轮覆盖 `loopSize=2*4*524288=4,194,304` 个元素，尾轮从 `gridOffset=4,194,304` 起 | Host 从同一总量算 `nLoops=2`，为该通道上的发送方向生成一条计划。计划写 `opCount=17`、`nsteps=2*6*4=48`、`chunkSteps=4`、`sliceSteps=2`。`channelId` 是实际通道下标，`bid` 是算法内部逻辑编号 |
| 同一个轮中的某个连接和块 | `chunk=2` 在 `bid=1` 对应第七格。尾轮 `realChunkSize=512`，读起点 `4194304+6*512=4197376`，只剩 428 个元素 | Progress 从共享池领到计划，复制到本地 `args` 和 `subs[0]`。这个子项的 `nsteps=48` 覆盖两轮，各轮还包含六次环计算连接操作。尾块继续使用同一个 `sub` |
| 放大两片和四步 | 第一片写 428 个元素，即 1,712 B。第二片按空片推进。两片在本连接从绝对步 24、26 起，分别以槽 0、2 开始。这里每步代表一个 512 KiB 的物理槽容量 | `sub->base=0`，首轮的六个连接动作已走 `6*4=24` 步。发送 Proxy 用 `buffSlot=(base+transmitted)%8` 跟同一个槽。尾片开始时相对 `transmitted=24`，得到槽 0 |
| 数据落入槽后交给网络 | GPU 在协议缓冲槽 0 起点写 1,712 B，并登记 `sizesFifo[0]=1712`，发布可读进度 | NET 回调取 `buffer+0*512 KiB` 和登记长度提交请求，网络完成后推进 `sub->done`。整个 48 步完成，才向运行组登记这个子项已完成 |

因此，同一次操作可以覆盖多轮、多通道和多方向；一条计划对应一条需要 Proxy 推进的连接方向；一个 `sub` 可以贯穿许多片。一片的用户地址来自 GPU 的 `gridOffset/chunkOffset/offset`，网络看到的是协议槽地址和实际协议字节数。在共享 NET 的下一例里，`nsubs` 和 `s` 还会进入共享数据池寻址公式，所处理的用户段及原语分片仍沿用各自的 GPU 工作项。

[Host 的集合步数与计划字段](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1633-L1657) · [GPU 计算轮和块](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L142-L282) · [NET 的步、地址和实际长度](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2411-L2656)

<a name="proxy-two-subs-slicing"></a>

##### 四、用两个逐点 sub 验证计划槽、用户块和共享槽

![同一个逐点工作记录中的两个连接子项，各自通道段、chunk、相对步、共享数据槽与发送长度](proxy-data-diagrams/proxy-two-subs-slicing.svg)

复用 [第 8.2.4 节](#p2p-worked-example) 的通道 5 和 800 KiB 段作为发送 A。为了观察合组，再假设有另一个对端的 288 KiB 发送 B，已经排到同一通道、同一条 `ncclWork` 的另一个发送位置。两条连接使用同一代理内的本机 rank 和发送方向共享区，使用普通 NET 共享模式，且 `workFifoTail=41`、两条连接的 `base=0`。沿用上面的空闲槽演算，令提交者为本机索引 2，目标代理为本机索引 0，刚从空闲链取得 `ops[2048]` 和 `ops[2049]`。这些是演算初值，原来的两 rank 算例只跟踪 A。

| 放大层次 | A，`subs[0]` | B，`subs[1]` |
| --- | --- | --- |
| 应用缓冲与通道段 | 总消息 2,336 KiB，通道 5 取用户区间 `[1536,2336) KiB`，`nbytes=800 KiB` | 设本段从自己的用户缓冲起点开始，通道 5 取 `[0,288) KiB`，`nbytes=288 KiB` |
| 共享计划槽 | `ops[2048]` 存 `opCount=40`、连接 A 和 13 步预算 | `ops[2049]` 也存 `opCount=40`，连接和预算分别是 B 和 5 步 |
| 本地运行组 | 同一 `proxyAppendPtr` 下 A 先分到 `args->subs[0]`，运行组保存 `args->opCount=40` | 尾组仍 Ready，B 进入同一条 `args->subs[1]`，`nsubs=2`。两条共享计划槽复制后均可归还 |
| 每条连接内的片 | `chunkSize=64 KiB`，GPU 做 12 个满块加 1 个 32 KiB 尾块，`nsteps=13` | `chunkSize=64 KiB`，GPU 做 4 个满块加 1 个 32 KiB 尾块，`nsteps=5` |
| 放大最后一片 | 相对步 12。GPU 读自己的 `[2304,2336) KiB`，控制槽 `(0+12)%8=4` | 相对步 4。GPU 读自己的 `[256,288) KiB`，控制槽 `(0+4)%8=4` |
| 放大共享数据位置 | `maxDepth=min(8,16/2)=8`。共享区内槽为 `(12%8)*2+0=8`，写 `offsFifo[4]=(5*16+8)*128 KiB=11264 KiB` | 同一规则取 `(4%8)*2+1=9`，写自己连接的 `offsFifo[4]=(5*16+9)*128 KiB=11392 KiB` |
| 放大发送请求 | 该连接看到尾片就绪后读自己的 `sizesFifo[4]=32768`，从共享基址加 11,264 KiB 发 32 KiB | 也发 32 KiB，源地址是共享基址加 11,392 KiB。两条连接各提交自己的 `Isend` |

两条片均取步长 1 的 Simple 原语，因此这里一个原语块对应一片和一步。A 的用户区间在单子项和双子项时相同，变动的是运行组内序号及共享池地址。两条尾片各出现在本连接自己的时间线上。若同一组有 3 个子项，`16/3` 向下取整为 5，`maxDepth` 会从 8 变为 5；窗口按 step 容量收紧，但每个 GPU 工作项仍用原有的 `buff/count/chunkSize` 切用户数据。假如先观察到 B 完成，`B.done=5` 让 `args->done` 增为 1；A 仍向 13 推进，`nsubs` 仍是 2，所以 `maxDepth` 公式保持原样。A 也完成后，`args->done=2`，整个组才归还参数池。

在接收端还会多一道组织。普通 NET 先按同一 `netRecvComm` 和 `maxRecvs` 将相邻项分组。一组的 `groupSize` 可以为 2，但一轮只剩一个子项待收时，这次传给 `Irecv` 的 `subCount` 可以为 1。CollNet 使用另一条路径，按 `COLLNET_GROUP_NSUBS=8` 将子项按位置分组，当组员对应的协议片就绪后，把这些通道的片交给一个 `collNetIallreduce`。这两种批处理均发生在已经形成 `args->subs[]` 之后。内置 Socket 的 `ncclSocketRequest.nSubs` 又是另一层，它数单个网络请求切出了几个 `ncclSocketTask`。一个 32 KiB 请求走带数据套接字的路径时，只派一个非空子任务，和 Proxy 示例的 `nsubs=2` 是独立的计数。第 5 节的 Ring 专用 NET 例子对应这里的单子项情形，只需换回两步一片和专用槽公式。

[普通 NET 发送选槽、投递与完成](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2440-L2710) · [NET 接收重排与分组投递](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2984-L3205) · [CollNet 分组与网络归约](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L1885-L2044) · [Socket 请求内拆分](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_socket.cc#L1590-L1675) · [回到第 10.5.2 节的网络后端切分](#chapter14-proxy-request-splitting) · [返回阅读目录](#chapter14-reading-directory)

<a name="proxy-publication-and-progress"></a>

#### 6.1.2 Proxy 何时发布、怎样领取与循环复用

[返回第 6 节开头](#6-沿函数追-host-提交gpu-切分和网络传输) · [返回阅读目录](#chapter14-reading-directory)

把这里的“提交”拆成连续的三个时刻。Host 先把 `ncclProxyOp` 发布给数据推进线程；进度线程拿到任务后按槽检查数据和空间；后端真正把网络工作请求交给网卡。`MAX_OPS_PER_PEER`、`NCCL_STEPS` 和内置网络后端的组条件分别在这三个位置起作用。

![Proxy 发布和网络提交逻辑图，显示 1024 条提前发布分支、数据推进线程唤醒、槽就绪及 InfiniBand 接收组匹配](proxy-data-diagrams/proxy-publication-and-progress.svg)

先沿左、右分支看 Host 怎样发布任务，再看 Progress 线程怎样取任务，最后看槽就绪和后端匹配。

**Host 暂存链上有两条发布路径**

`SaveProxy` 先查选中连接的 `transportComm->proxyProgress`。需要数据推进的方向才交给 `ncclLocalOpAppend`。提交者用 `proxyConn->localRank` 找本机目标代理的 `ncclProxyOps`，拷贝计划进映射的 `pool->ops[opIndex]`，接到自己的 `nextOps/nextOpsEnd`，同时增加 `count`。计划的 `count` 计任务条目：一次 AllReduce 的一个通道方向可以是一个 `ncclProxyOp`，里面再带该方向的 `nsteps`。

提前发布的条件是 `++proxyOps->count == MAX_OPS_PER_PEER`。本版宏为 `2 × MAXCHANNELS × NCCL_MAX_WORK_ELEMENTS_P2P`。常见 64 位布局下 `MAXCHANNELS=32`，`NCCL_WORK_SIZE=512 B`，`sizeof(ncclWorkElemP2p)=32 B`，所以 `NCCL_MAX_WORK_ELEMENTS_P2P=16`、门槛为 **1,024 条计划**。它对应同一提交者在同一个目标代理池里的一条暂存链。

触顶后，`ncclLocalOpAppend` 取链尾的 `opCount`，扫描到最后一个不同的编号作为切点。例如前 1,020 条已完整，最后 4 条是同一新 `opCount`，就提前发布前 1,020 条，把 4 条留在暂存链，便于同一操作的后续子任务聚合。若整条链都找不到切点，源码报 `Unable to post incomplete proxy op chain` 并返回内部错误。

正常提交时，`ncclEnqueueHostSetup` 按 `setupLaunch → ncclLaunchProxy → ncclProxyStart` 发布每个代理剩下的非空暂存链。普通非 CUDA Graph 路径随后执行 `ncclLaunchBarrier` 和 `ncclLaunchKernel`。CUDA Graph 路径将 `ncclEnqueueHostSetup<1>` 放进图中的 Host 节点，图运行时进入同一发布逻辑。少量任务也能在正常提交点发布。

GPU 的 `workFifo` 还有独立的 `NCCL_MAX_OPS=2048`。`getNextOp` 发现当前聚合在一个通道已填到该上限时返回 `ncclInvalidUsage`；目标环形队列槽仍在使用时等待它变为 `ncclWorkTypeUnused`。Proxy 计划池的提前发布由自己的 `MAX_OPS_PER_PEER` 检查负责。 [GPU 工作记录上限](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L115-L124) · [取工作队列槽](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L364-L391)

[保存与提前发布](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L884-L1053) · [池条目上限](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/proxy.h#L310-L381) · [GPU 工作项大小](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L737-L811) · [正常发布](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1954-L1979) · [普通 Host 调用径](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L3120-L3167) · [普通 kernel 启动](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L3812-L3826) · [CUDA Graph Host 节点](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L3433-L3478)

**Progress 线程何时创建、何时醒来、何时取任务**

| 运行者 | 条件与动作 | 继续推进的对象 |
| --- | --- | --- |
| `ncclProxyService`，Host 侧服务线程 | `ncclProxyCreate` 启动服务线程。建连时 `proxyConnInit` 读出方向回调；存在 `proxyProgress` 时，`proxyProgressInit` 创建共享任务池与跨进程 `mutex/cond`，再经 `ncclProxyProgressCreate` 创建线程。服务线程也处理 Setup / Connect 控制消息。 | 创建后的数据线程入口是 `ncclProxyProgress`，线程名为 `NCCL Progress` 加设备编号。 |
| Host 生产者调用 `ncclProxyPost` | 加 `pool->mutex`，将计划链接到共享已发布链。此前 `pool->nextOps==-1` 时设置链头并 `pthread_cond_signal(&pool->cond)`，否则接到共享链尾。 | 条件变量只通知已存在的进度线程。发布过的任务留在 `pool->nextOps` 链，直到线程取走。 |
| `ncclProxyProgress` 和 `ncclProxyGetPostedOps` | 每轮先跑现有 `active`。`progressOps` 用 `*idle &= op->idle` 汇总，整轮未推进才去取新任务。已有运行项时取锁失败或队列为空就继续轮询；无运行项且发布链为空时进入 `pthread_cond_wait`。 | 取到链后转入 `state->nextOps`，`ProxyAppend` 建 `ncclProxyArgs` 或合并 `subs[]`。共享末项同 `opCount` 且符合聚合约束时才能追加子项，否则按该连接的顺序排队。计划描述复制进运行态后，原池槽即可还给 `freeOps`。 |

[共享链发布与唤醒](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L795-L805) · [运行项聚合](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L611-L750) · [轮询与 idle 汇总](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1481-L1507) · [取链、等待和归还计划槽](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1609-L1740) · [进度线程入口](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1840-L1911) · [建连时创建](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L2538-L2606) · [方向回调检查](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L2711-L2744) · [创建服务线程](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L3328-L3332)

**槽未满也能发，后端还有自己的条件**

下面的逻辑发生在数据推进线程执行运行项时。以普通 NET 为例，`posted`、`transmitted` 和 `done` 是相对连接进度，槽号还要加当前运行项的 `base`。`8` 是物理槽数。`maxDepth=min(NCCL_STEPS, NCCL_SHARED_STEPS/nsubs)=min(8,16/nsubs)` 限制按步计的在途窗口。`done` 推进后才有新的空间可用。

| 在哪一层 | 达到什么条件就继续 | 谁做下一步 |
| --- | --- | --- |
| 普通 NET 预留和接收投递 | 还需更多步（`posted < nsteps`）且有窗口（`posted < done + maxDepth`）。发送侧共享路径先填写 `offsFifo` 并发布相应空间；接收侧提交由同一 `netRecvComm` 和 `maxRecvs` 形成的组内可用地址，有窗口不足的成员时本轮推迟该组。 | 进度线程调用 `ncclNetIrecv`，取得非空请求后推进 `posted`。单连接可提前挂接收，接收容量是上限。 |
| 普通 NET 发送投递 | `transmitted < posted && transmitted < done + NCCL_STEPS`，当前 `sizesFifo[buffSlot] != -1`，再查协议要求的 `tail` 与标记。Simple 用 `tail > base + transmitted`；LL 检查行里的两个步标记；LL128 还因缓冲位置决定是否逐行扫描。 | 同一进度线程调用 `ncclNetIsend`。拿到非空请求后，清长度登记并推进 `transmitted`。发送 `ncclNetTest` 完成才推进发送 `done`；接收在完成及可见后发布 `tail`，再等 GPU 消费的 `head` 推进接收 `done`。 |
| 内置 InfiniBand 实际发出 | `ncclIbIsend` 等对端 FIFO 的当前 `idx`，用 `tag` 匹配接收描述。多接收组以对端发布的 `nreqs` 为准，全部 `reqs[r]` 都已匹配时才调 `ncclIbMultiSend`。 | 该后端在进度线程调用栈内执行 `wrap_ibv_post_send`。单接收 `nreqs=1` 时匹配这一项即可。组内先配上的成员可以先返回本地请求句柄，直至整组齐备才真正向网卡投递。 |
| 内置 Socket 的辅助线程 | 若配置了数据套接字，`ncclSocketGetTask` 第一次使用该辅助队列时创建 `persistentSocketThread`。每次向空闲槽填入一个子任务后就 `pthread_cond_signal`。 | 辅助线程推进套接字字节流；无子任务时等待条件变量。`MIN_CHUNKSIZE=64 KiB` 只用于计算子任务大小，尾片可以更短。 |
| CollNet 的组边界 | `LAST_OF_GROUP` 取每 8 项的组尾或当前任务的最后一项，尾组可以少于 8。发送还需该组到达相应进度，且 `reqFifo[group][slot].recvBuff` 已就绪。 | 进度线程调用集合网络插件 `collNetIallreduce`；这是另一种按子项组织请求的规则。 |

拿第 5 节的 Ring Simple 尾块举例。单方向任务有 `nsteps=48`，单子项 `maxDepth=8`，每片推进 2 步，因此在途窗口最多覆盖 4 片。当前片从 `step=24` 开始且窗口内有空间时，GPU 发布 `tail=26` 和 `sizesFifo[0]=1712`，Progress 可尝试提交这片。后续空片从 `step=26` 开始，仍登记长度 0 并把 `tail` 推到 28。数据不足一槽时依实际长度提交，槽窗口满时等待回收。

[发送窗口、就绪与请求返回](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2429-L2699) · [接收组和窗口](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2994-L3214) · [接收可见与 GPU 消费确认](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L3259-L3502) · [IB 组匹配](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L3165-L3249) · [IB 投递与立即数](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L2967-L3021) · [Socket 辅助队列](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_socket.cc#L1420-L1472) · [Socket 子任务切分](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_socket.cc#L1619-L1638) · [CollNet 组尾](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L1713-L1714) · [CollNet 插件提交](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L2008-L2050)

如果观察到内置 InfiniBand 的 `NCCL_IB_AR_THRESHOLD`，本版默认 8,192 B。`ncclIbMultiSend` 对超过该值的单请求改用单独的带立即数通知工作请求。它改变的是同一次提交的工作请求组合。 [阈值和后端分支](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L263-L265) · [工作请求的组合](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L2967-L2977)

<a name="proxy-next-submission"></a>

##### 发布后怎样续交计划和续发当前片

[返回第 6 节开头](#6-沿函数追-host-提交gpu-切分和网络传输) · [返回阅读目录](#chapter14-reading-directory)

这里沿两条时间线看“再提交”。一条跨 Host 和 Progress，处理下一批 `ncclProxyOp`。另一条发生在已运行的 `ncclProxyArgs` 里，处理同一个任务的下一片网络请求。

![Proxy 继续提交的两个闭环，计划描述符空闲链如何归还，网络协议槽如何在完成后回绕并补投](proxy-data-diagrams/proxy-next-submission.svg)

上方回路复用计划描述符，下方回路复用连接的数据窗口。两个回路可在同一段运行时间内并行推进。

**计划发布后，Host 怎样继续加入下一批**

承接前面的提前发布算例，暂存链达到 1,024 条时，Host 提前发布前 1,020 条。`count -= toSend` 后剩 4 条尾部同一 `opCount` 的计划，暂存链头也移到保留的尾部。

Progress 在可领取任务的一轮将 `pool->nextOps` 转到 `state->nextOps` 并清共享链头尾。逐条调用 `ProxyAppend` 把计划转成运行项以后，就把计划槽按生产者归入 `pool->freeOps[peer]`。运行中的子任务通过 `args->subs[]` 保存自己的进度。

Host 下次调用 `ncclLocalOpAppend` 时先取自己的 `freeOp`。手上没有空闲描述符时，对共享 `freeOps[comm->localRank]` 等待，然后用 CAS 取走这条空闲链。比如再加 2 条，暂存变成 6 条。继续积累到门槛时可以再发一次完整前缀；正常提交点到达时，`ncclProxyStart` 直接发布剩余的 6 条，并清零 `count`。

后续一批如果遇到共享发布链仍非空，`ncclProxyPost` 会接到链尾。如果 Progress 已摘走前一批，下一批使共享链从空变为非空，再发一次条件变量信号。已有活跃任务时，Progress 先推进现有项，整轮无推进才尝试领取新计划。

[Host 领取空闲链、切前缀与减计数](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L884-L988) · [共享链追加与唤醒](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L795-L805) · [取链、转换和归还描述符](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1627-L1748) · [Progress 回到下一轮](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1874-L1910) · [正常提交点](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1954-L1979)

**当前网络片提交后，Progress 怎样继续**

普通 NET 发送回调为子任务先检查能否预留步，再尝试对已就绪的一片调用 `ncclNetIsend`，最后检查已提交请求的完成。预留或发送成功的分支会 `continue`，随后由同一个 Progress 线程在后续轮次继续。若 `ncclNetIsend` 返回空句柄，保留 `sizesFifo` 和 `transmitted`，本片仍可在后续轮次尝试。

成功提交后，`transmitted` 先增加 `sliceSteps`；网络 `Test` 确认发完才增加 `done`，专用缓冲同时更新发送侧 `head`。下一轮只要 `posted < nsteps` 且 `posted < done + maxDepth`，便能继续预留。共享缓冲会先从共享池取位置写 `offsFifo`，再公布 GPU 可写进度。

接收方向由 `Irecv` 接纳、网络完成、发布可读、GPU 消费四个时刻推进 `posted → received → transmitted → done`。收到网络数据并发布 `tail` 后，接收侧还要等 GPU 消费并写 `head`；`done` 前进才释放接收窗口，下一轮再挂新的 `Irecv`。

一个运行组全部结束时，NET 将 `args->state` 置为 `ncclProxyOpNone`；`progressOps` 调 `removeOp`，如果同一追加链下还有 `nextPeer`，它接到活动链原位置。上一个子任务结束时保存 `resources->step=base+nsteps`，下一个任务初始化再按自己的 `chunkSteps` 对齐 `base`。

[发送准备、提交与发送完成](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2495-L2707) · [接收投递与网络完成](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L3185-L3308) · [发布接收进度与消费回收](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L3406-L3510) · [活动链接续](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1387-L1439) · [下一任务取 base](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2411-L2437)

以 `base=0`、单子项的 Ring Simple 为例，`maxDepth=8`，一片 2 步。允许四片处在窗口内时，起始 `step` 依次是 0、2、4、6。若 `posted=8` 且 `done=0`，窗口已满。发端第一片完成后 `done=2`，第 5 片可重用物理 `slot=8 % 8=0`。收端要等第一片由 GPU 消费，才在自己的窗口重新投递。两端各读本端的进度。

这里的“同一操作”用 `opCount` 判断；同一组各连接的步数放在 `subs[]`。可接着看 [第 6.1.1 节的池与数据坐标](#proxy-operation-hierarchy)。

从两个回路回到 [第 10.3.1 节同一块的端到端算例](#chapter14-same-chunk) 或 [本节的发布条件](#proxy-publication-and-progress)。

<a name="3-gpu-怎样把用户分片写进协议缓冲"></a>

### 6.2 GPU 从哪读、写到哪，双方怎样交接

[返回第 6 节开头](#6-沿函数追-host-提交gpu-切分和网络传输) · [返回阅读目录](#chapter14-reading-directory)

输入是 5.2 节算出的同一片 1,712 B。下图从 GPU 的 `prims.send` 和接收 Proxy 的预投递汇合开始，发送 Proxy 读协议槽与长度，接收 Proxy 发布本端进度。rank 0 的这一跳执行 `recvReduceSend`，后续分发才把最终归约值写进该 rank 的 `recvbuff`。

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

把这里的 Isend 放大到槽内字节，参见 [第 6.2 节尾片放大图](#diagram-ring-tail-net)。

图按依赖关系展示，发送端和接收端的完成检查各自推进，接收 GPU 消费可以与发送端回收交错。

| 所在侧 | 读写关系 | 本版源码的判断与更新 |
| --- | --- | --- |
| 发送 GPU 等空间 | `RoleWaitSend` 读本端 `head` | 等到 `head+8 >= step+StepPerSlice`。定位槽，写 `sizesFifo[slot] = 本片元素数 × sizeof(T)` |
| 发送 GPU 生产 | 搬运线程写协议缓冲，`RolePostSend` 写本端 `tail` | 写数据后同步并执行必要的系统内存栅栏，再发布新的绝对进度。`tail` 与长度登记配合区分“知道长度”和“可以使用数据” |
| 发送 Proxy 发请求 | 读 `sizesFifo[buffSlot]` 和 `tail` | 先检查 `transmitted < posted` 且 `transmitted < done+NCCL_STEPS`。Simple 再检查 `size != -1 && tail > base+transmitted`。`ncclNetIsend` 返回非空请求时清长度槽为 -1，并增加 `sub->transmitted` |
| 发送 Proxy 回收 | 检查 `ncclNetTest`，更新发送端 `head` | 确认发送完成后增加 `sub->done`。专用缓冲此时释放对应空间 |
| 接收 Proxy 发布 | `ncclNetIrecv`、`ncclNetTest`，随后写接收端 `tail` | 先提交接收地址，接收完成后需要时做 GPU 可见性处理。待可见性条件满足，按 `base+transmitted` 发布供 GPU 等待的进度 |
| 接收 GPU 消费 | `RoleWaitRecv` 读本端 `tail`，`RolePostRecv` 写本端 `head` | Simple 等到 `tail >= step+StepPerSlice`，读对应槽，复制或归约完成后发布消费进度 |

| 相对进度字段 | 普通 NET 发送 | 普通 NET 接收 |
| --- | --- | --- |
| `sub->posted` | 允许后续发送一片。共享路径先写偏移并为 GPU 发布空间 | `Irecv` 得到非空请求后，该地址已有接收安排 |
| `sub->received` | 此回调使用 `posted/transmitted/done` 推进 | `Test` 确认网络接收完成。Simple 且采用 GPU 直达时，若后端完成值表明本批有数据，可发起可见性处理 |
| `sub->transmitted` | `Isend` 获得非空请求 | 接收数据已可发布给 GPU，随后更新 `tail` |
| `sub->done` | 网络发送完成 | 已看到 GPU 的 `head` 越过对应位置，消费完成 |

在普通 NET 中，任务结束时 `resources->step = base+nsteps`。Simple 原语开始也用 `roundUp(conn->step, SlicePerChunk*StepPerSlice)` 对齐绝对步，结束把进度写回 `conn->step`。两端分别保持各自的历史进度。普通 NET 接收按同一 `netRecvComm` 和后端 `maxRecvs` 成组，组首项用相对进度取模管理请求；协议数据槽继续用带 `base` 的绝对进度取模。共享模式用 `offsFifo` 找地址，发送 Proxy 先公布共享位置，再更新发送 `head=base+posted-8`，使 GPU 能使用已分配的位置。[GPU 等待及发布](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L318-L425) · [发送代理](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2411-L2710) · [接收代理](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2976-L3513)

<details>
<summary>Simple NET 收发时序</summary>

![Simple NET 收发时序](proxy-data-diagrams/simple-sequence.svg)

</details>

<a name="5-proxy-怎样拿到发送长度并发给网络"></a>

<a name="diagram-ring-tail-net"></a>

![Ring Simple 的 1,712 字节尾片从发送 GPU 经两个代理到达接收 GPU，标出槽号和发布条件](proxy-data-diagrams/ring-tail-net-handoff.svg)

**图解 · 尾片何时能发送和接收**。沿用上图的 428 个元素。第一个 `slice` 发送 1,712 B，第二个 `slice` 是空片。把 `step` 写在时间进度上，把 `slot` 写在缓冲位置上，再看 `sizesFifo`、`tail` 和 `head` 由哪一端写以及另一端何时可读。

### 6.3 传输方式决定协议槽放在哪里

[返回第 6 节开头](#6-沿函数追-host-提交gpu-切分和网络传输) · [返回阅读目录](#chapter14-reading-directory)

本节回查前一节读取的 `conn` 来自哪种连接。先按 Transport 建好和映射缓冲，设备才能在运行时把 `slot` 换成地址。普通 NET 分配时序见 [第 10.1 节](#chapter14-connect-first)。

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

[返回第 6 节开头](#6-沿函数追-host-提交gpu-切分和网络传输) · [返回阅读目录](#chapter14-reading-directory)

本节换回 5.2 节的首轮满块第一片。GPU 先把 262,144 个 `float` 写入发送端协议区，并登记 `sizesFifo[0]=1,048,576`。该长度随后成为一次 `ncclNetIsend` 的 `size`，后端才能按队列对再次切分这次请求。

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

<a name="zoom-ib-request"></a>

![InfiniBand · 从单次请求放大到四个队列对](proxy-data-diagrams/ib-request.svg)

先选满块的第一片，再把同一请求展开成四个字节区间。下方按比例对照 1,712 B 尾片的四段，末段只有 176 B。

<a name="4-换算法或协议后同一段输入怎么切"></a>

<a name="7-切换算法或协议后如何计算"></a>

## 7. Simple、LL、LL128 统一分析 · 从选块、装填到网络发送

[返回阅读目录](#chapter14-reading-directory)

用 [第 5 节的 Ring Simple 手算](#5-手算一遍-ring-allreduce-和-simple-协议) 当作基准。第 7 节回答「用同一份输入，**换协议或算法后，哪些值会改变**」。第 7.1 节固定 Ring、输入和拓扑，先对比三种协议算出不同的轮、尾块和发送字节，再固定 428 个 `float`，看同一块在槽内怎样装填。第 7.2 节沿用相同输入规模，对照 Ring、Tree 和 CollNet 的合法组合，看算法如何改变轮内排块、方向连接与步数预算。

<a name="71-先看协议容量和就绪条件"></a>

### 7.1 同一份 Ring 输入，三种协议并排推导

[返回第 7 节开头](#7-切换算法或协议后如何计算) · [返回阅读目录](#chapter14-reading-directory)

先看下表的五层。`Simple`、`LL`、`LL128` 在相同 Ring AllReduce 算例里都走 `ncclPatternRingTwice`，所以四个 rank 始终得到 `nchunksPerLoop=4` 与 `nstepsPerLoop=6`。图中各列的轮数取决于每块有效容量，总步数还取决于 `chunkSteps`。算法或集合操作换掉时，先看[模式如何选出这两个数](#diagram-collective-loop-patterns)。

| 看哪一层 | 这一层的变量、来源与下一步 |
| --- | --- |
| 用户输入和通道 | 应用给 `sendbuff/recvbuff/count/datatype`。Host 得到 `nBytes=count*sizeof(T)`，调优选 `algorithm/protocol/nChannels/nThreads`。实际通道是 `channelId`，该操作中的逻辑通道是 `bid`。逐点操作额外按 `sendOffset/recvOffset` 切用户地址段，见第 8.2 节。 |
| Host 规划容量和轮数 | `stepSize=buffSizes[protocol]/NCCL_STEPS` 是专用缓冲的一槽字节数。初始 `computeColl::chunkSize=stepSize*chunkSteps` 是物理字节预算。LL、LL128 从中扣协议标记预算得 `chunkEffectiveSize`。`nChannels*nchunksPerLoop*chunkEffectiveSize`，结果是每轮有效字节，进而算出 `nLoops`。 |
| GPU 找用户范围 | GPU 的 `chunkSize` 按有效容量除 `sizeof(T)` 转成元素，`loopSize` 是一轮的元素跨度；`gridOffset` 推到本轮起点。尾轮的 `realChunkSize` 决定相邻块间距；`bid` 和 `chunk` 决定选第几格。算出全局元素 `offset` 后，再用 `nelem` 截取有效长度。部分算法按 `lastChunkSize` 取块长，值由 Host 写工作项。 |
| 原语装填和连接步 | Simple 的 `SlicePerChunk` 决定一块循环几片，`StepPerSlice` 决定每片步宽，块内 `offset` 累加本片有效元素数。LL 的 `EltPerLine` 和 LL128 的 `DataEltPerSlice` 则决定**一个连接步内**要处理几行或几个装填单位。GPU 以绝对 `step%NCCL_STEPS` 找片首槽，写 `sizesFifo` 和对应就绪状态。 |
| Proxy 找协议数据 | Host 预先计算 `nsteps=nLoops*nstepsPerLoop*chunkSteps`，一条方向任务保存一份预算。运行时从 `sub->base + sub->transmitted` 找发送片首槽，从 `sub->base + sub->posted` 找接收待投槽。专用地址按槽步长计算，共享地址读 `offsFifo[buffSlot]`。网络发送长度取 `sizesFifo[buffSlot]`，请求对象自身另有 ID 和完成状态。 |

`NCCL_STEPS=8` 是每条连接的控制槽数。常用非 ARM 配置 Simple 缓冲为 4 MiB，ARM 默认 1 MiB，环境变量 `NCCL_BUFFSIZE` 可覆盖。LL、LL128 分别可由 `NCCL_LL_BUFFSIZE`、`NCCL_LL128_BUFFSIZE` 覆盖。下面取默认非 ARM 数值和普通 NET 专用缓冲，避免把共享内存的 128 KiB 步长代入协议容量。

<a name="diagram-protocol-slicing-comparison"></a>

#### 7.1.1 同一输入怎样切出不同的实际尾块


**先完整计算，再看三列图（同一个输入，协议/线程数为各列的已选条件）。** 下表使用 `computeColl`、`Proto*::calcBytePerStep`、`runRing` 和各协议原语的真实表达式，而不是把图中的输出作为输入。LL 取 512 线程，LL128 取 640 线程。

| 推导顺序 | Simple | LL | LL128 |
| --- | --- | --- | --- |
| 默认缓冲来源 | 1<<22 = 4,194,304 B | 8×512×8×16 = 524,288 B | 120×640×8×8 = 4,915,200 B |
| Host stepSize = 缓冲/NCCL_STEPS | 524,288 B | 65,536 B | 614,400 B |
| chunkSteps / sliceSteps | 8/2=4；8/4=2 | 1；1 | 1；1 |
| chunkSize（Host物理B） | 524,288×4=2,097,152 | 65,536×1=65,536 | 614,400×1=614,400 |
| chunkEffectiveSize（Host有效B） | 2,097,152 | 65,536/2=32,768 | (614,400/16)×15=576,000 |
| GPU 名义 chunkSize（float元素） | 2,097,152/4=524,288 | 32,768/4=8,192 | 576,000/4=144,000 |
| 每轮块位置数 | 2通道×4块=8 | 同左 | 同左 |
| GPU loopSize（元素） | 8×524,288=4,194,304 | 8×8,192=65,536 | 8×144,000=1,152,000 |
| Host nLoops（总字节/每轮有效字节向上取整） | ceil(16,791,216/16,777,216)=2 | ceil(16,791,216/262,144)=65 | ceil(16,791,216/4,608,000)=4 |
| nstepsPerLoop / nsteps | 2×(4-1)=6；6×2×4=48 | 6；6×65×1=390 | 6；6×4×1=24 |
| 末轮 gridOffset=(nLoops-1)×loopSize | 4,194,304 | 4,194,304 | 3,456,000 |
| 剩余元素 | 3,500 | 3,500 | 741,804 |
| 对齐粒度 | (288-32)×8/4=512 | 512×8/4=1,024 | 640×(8×15×8/16/4)/2=4,800 |
| realChunkSize（元素） | roundUp(min(524,288,ceil(3500/8)),512)=512 | min(8192,ceil(3500/(8×1024))×1024)=1024 | min(144000,ceil(741804/(8×4800))×4800)=96000 |
| offset / nelem | 4,194,304+(1×4+2)×512=4,197,376；428 | 4,194,304+(1×2+1)×1024=4,197,376；428 | 3,456,000+(3×2+1)×96,000=4,128,000；69,804 |
| 实际登记长度 | 428×4=1,712 B；另一片0 B | EltPerLine=8/4=2；ceil(428/2)×16=3,424 B（非清理步） | WireWordPerSlice=32×8=256；DataEltPerSlice=(256-256/16)×(8/4)=480；ceil(69804/480)×256×8=299,008 B |

LL 的 `work.lastChunkSize` 由 Host 计算，但不能把它直接套到所有 GPU 算法：本版 Ring `runRing` 使用自己的 `realChunkSize` 算式。LL 清理步可能发送完整槽；LL128 的装填单位中 16 行×128 B 包含数据和标记，并不等于额外的连接 step。第 7.2 节的 Tree 和 CollNet 分支还要先按各自条件调整 `chunkSize`；不能直接用上表的 Ring 值代替。


![同一 Ring AllReduce 输入对照 Simple LL LL128 的缓冲、轮、通道与块、尾轮地址、片、步、槽、就绪与实际协议字节](proxy-data-diagrams/protocol-slicing-comparison.svg)

图中第 1 排在三个协议列内标 `chunkSteps` 和 `sliceSteps`，第 2 排标 `nstepsPerLoop`、`nLoops` 与 `nsteps`。Ring 的算法顺序相同，因此三列每轮都取 6 次块级动作。每次动作的步宽分别为 4、1、1，三列总连接步数为 48、390、24。往下还能对上各自的尾轮起点和物理槽。

三列都从 **4,197,804 个 `float`、4 个 rank、2 个通道**开始。先看同一 `bid=1,chunk=2`。Simple 根据 `bid*nranks+chunk` 选格号 6，LL 和 LL128 根据 `chunk*nChannels+bid` 选格号 5。再看各列的真实尾轮，要跟到最后一个有效块，它们选择的 `chunk` 可以不同。下表的 `gridOffset`、`offset`、`realChunkSize`、`nelem` 都按 **`float` 元素**计。

| 按同一轴对照 | Simple | LL | LL128 |
| --- | --- | --- | --- |
| 单槽物理、有效字节 | 524,288 / 524,288 | 65,536 / 32,768 | 614,400 / 576,000 |
| Ring 基准块的物理、有效字节 | 2,097,152 / 2,097,152 | 65,536 / 32,768 | 614,400 / 576,000 |
| GPU `chunkSize` → `loopSize` | 524,288 → 4,194,304 | 8,192 → 65,536 | 144,000 → 1,152,000 |
| Host 方向步数 | `2×6×4=48` | `65×6×1=390` | `4×6×1=24` |
| 尾轮起点、相邻块距 | `gridOffset=4194304`，`realChunkSize=512` | `gridOffset=4194304`，`realChunkSize=1024` | `gridOffset=3456000`，`realChunkSize=96000` |
| 尾块选择和存放 | rank 3 首发 `chunk=2`，`offset=4197376`，428 元素。片首步 24、26 | rank 2 首发 `chunk=1`，`offset=4197376`，428 元素。片首步 384 | rank 0 首发 `chunk=3`，`offset=4128000`，69,804 元素。片首步 18 |
| 本次实际登记 | 1,712 B、0 B | 非清理步 214 行，共 3,424 B | 146 个装填单位，共 299,008 B |

三列真实尾块的 `base=0` 是各自连接上的演算初值。实际运行时 GPU 和 Proxy 都从本端连接的历史 `step` 进入操作，新的起点按 `chunkSteps` 对齐。看尾轮块距时，LL 例取 512 线程，LL128 取 640 线程。LL 的对齐粒度是 `512*8/4=1024` 元素，LL128 的粒度是 `640*(60/4)/2=4800` 元素。套用 `runRing` 的余量和对齐式，就能复算两个尾轮的 1,024 与 96,000。

[默认缓冲](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/init.cc#L1059-L1149) · [Host 块长、有效容量和预算](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1547-L1657) · [各协议的单步有效字节与对齐单位](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/primitives.h#L41-L218) · [Ring 排址、裁尾和发送原语](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L142-L331)

<a name="chapter14-gpu-protocol-packing"></a>

#### 7.1.2 固定 428 个 float，把三种槽内布局放大

![固定 428 个 float 比较三种协议，从片和物理槽放大到连续元素、LL 行及标记、LL128 装填单位及行内布局](proxy-data-diagrams/protocol-wire-zoom.svg)

这一小节把 `nelem=428` 固定，只比较原语装填。同一张图里的 LL128 因此是一个对照块。上节 LL128 实际尾块另有 69,804 个元素和 146 个装填单位。

| 协议 | 放大之后怎样算登记长度 | 发送 Proxy 怎样确认这片可读 |
| --- | --- | --- |
| Simple | `ProtoSimple<2,2>` 把这块分两片。第一片 `genericOp::offset=0`，有效 428 个，写连续 `428*4=1712 B`。第二片偏移到块末，登记 0 B。两片的 `StepPerSlice` 都是 2。 | `sizesFifo[buffSlot] != -1` 且 `tail > base+transmitted`。Proxy 按登记值发送，接收 GPU 通过本端发布的 `tail` 等待。 |
| LL | 每行 `data1/flag1/data2/flag2` 均为 4 B，两个数据字正好装两个 `float`。`EltPerLine=2`，写 `ceil(428/2)*16=3424 B`。清理步是特例，会登记整槽并补写剩余标记。 | 发送端逐行看两份标记是否等于 `NCCL_LL_FLAG(base+transmitted+1)`。接收 GPU 检查自己期待的 `NCCL_LL_FLAG(recvStep+1)`。 |
| LL128 | 一个 warp 装填单位的 `WireWordPerSlice=256` 个 64 位字，即 16 行、2,048 B。数据区 `DataEltPerSlice=480` 个 `float`，每行 15 个数据字和 1 个标记字。此块占一组，1,712 B 有效数据、208 B 数据容量余量、128 B 标记位置。 | 发送端先看长度和 `tail`。缓冲在主机内存时还逐行核对标记；GPUDirect RDMA 发端路径省去 CPU 的额外逐行扫描。GPU 中由 `flagThread` 负责相应标记，`wireOffset` 按 64 位字给 warp 定位。 |

[Simple 两片装填与步进](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L318-L422) · [Simple 片循环](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L542-L698) · [LL 大小与清理](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_ll.h#L285-L383) · [LL 数据装填](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_ll.h#L960-L1025) · [LL128 装填和步进](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_ll128.h#L954-L1127) · [NET 三种就绪检查和提交](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2543-L2648)

<a name="ring-的两种低延迟协议"></a>

#### 7.1.3 分别复算三张细节图

<a name="diagram-ring-tail-address"></a>

![Ring Simple 逐层放大：首轮八块、一个满块两片四步、物理槽与尾轮对照](proxy-data-diagrams/data-ring-simple.svg)

**Simple 的放大顺序**。从首轮八块框出 `bid=1, chunk=2`，放大成两个 `slice` 和四个 `step`，再放大其中一个物理槽，看 512 KiB 如何对应连续的 `float`。图底用同一连接的尾轮对照，橙色片只有 1,712 B，另一个片登记 0 B。 [第 5.3 节同一发送位置的首尾轮对照](#diagram-simple-device-slices)

<a name="diagram-ring-ll-zoom"></a>

![Ring LL 逐层放大：尾轮八块、一个连接槽、214 行和一行的四个字](proxy-data-diagrams/data-ring-ll.svg)

**LL 的放大顺序**。橙框选 `chunk=1, bid=1` 的 428 个有效元素，在 rank 2 发送连接以 `step=384` 进入槽 0。槽内实际使用 3,424 B，拆成 214 行。放大一行即可对上 `ncclLLFifoLine` 的 `data1/flag1/data2/flag2`。

<a name="diagram-ring-ll128-zoom"></a>

![Ring LL128 逐层放大：尾轮八块、一个连接槽、146 组、每组 16 行和每行 16 个字](proxy-data-diagrams/data-ring-ll128.svg)

**LL128 的放大顺序**。橙框选 `chunk=3, bid=1` 的 69,804 个有效元素，在 rank 0 发送连接以 `step=18` 进入槽 2。有效数据分成 146 个装填单位，最后一组只有 204 个有效元素；它仍占 2,048 B，整个块登记 299,008 B。图继续把这一组展开为 16 行，再把其中一行展开为 15 个数据字和 1 个标记字。

<a name="72-allreduce-七种组合保持输入相同"></a>

### 7.2 换算法时怎样切 · Ring 基准、Tree 和 CollNet

[返回第 7 节开头](#7-切换算法或协议后如何计算) · [返回阅读目录](#chapter14-reading-directory)

<a name="diagram-collective-loop-patterns"></a>

`computeColl` 先确定 `algorithm/protocol`，再由 `getPatternInfo` 将集合操作和算法映射到 `info->pattern`。`getLoopInfo` 的同一个 `case` 会在 `ncclInfo` 中填两个量，各自接到不同的计算位置。

**从用户地址看**，`nchunksPerLoop` 表示一轮给**每个通道**安排多少个逻辑块位置。乘以 `nChannels` 和每块有效字节 `chunkEffectiveSize` 得到一轮的名义有效容量。Host 用 `info->nBytes` 除以这个容量并向上取整得到 `nLoops`。**从一条有代理的连接方向看**，`nstepsPerLoop` 是一轮有几次块级推进。每次占 `chunkSteps` 个连接步，再以 `sliceSteps` 步为一片推进。Host 把本次操作的总步数写入 `ncclProxyOp.nsteps`。

![集合通信模式对照图，逐个展开 getLoopInfo 的块位置数和方向动作数](proxy-data-diagrams/collective-loop-patterns.svg)

图中 `nRanks=4` 来自 `info->comm->nRanks`，`nHeads=2` 是本例里 `info->comm->channels[0].collTree.nHeads` 的取值。Broadcast/Reduce 的 Tree 分支在 `getPatternInfo` 中分别叫 `ncclPatternTreeDown`、`ncclPatternTreeUp`，标准调优只给 AllReduce 评估 Tree 与 CollNet，因此本版普通 Broadcast/Reduce 走 Ring 算法的 `ncclPatternPipelineFrom`、`ncclPatternPipelineTo`。单 rank 集合走 `computeColl` 的提前返回，逐点收发在 [第 8.2 节](#82-ncclsend--ncclrecv-先分通道再在每个通道内循环) 走自己的通道段预算。

[模式选择](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1287-L1302) · [块数与动作数的全部分支](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1348-L1366) · [调优候选与 CollNet 协议限制](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/graph/tuning.cc#L546-L591) · [单 rank 提前返回](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1528-L1534) · [方向任务保存](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1109-L1163)

第 7.2 节各图的输入沿用第 5 节 API 调用及两个应用缓冲。表中每一行假设一次不同的 Host 选择，`computeColl` 把具体组合写入 `header.funcIndex`，把 `nChannels` 和需要的 `lastChunkSize` 写给 GPU；因此同一个 `bid=1` 在 Ring、Tree、CollNet 设备函数中能得到不同的 `offset`。这些 `offset` 最终用于设备通信原语计算 `sendbuff` 或 `recvbuff` 的地址。

沿用 4,197,804 个 `float`、四个 rank 和两个通道。Ring LL 取 512 个线程，Ring LL128 取 640 个线程。Tree 深度取 2，节点数为 2、每节点两个 rank。CollNet 每节点有两个 head。表格给出这组示例假设下由源码推导的值。普通网络的步数列按一条实际有代理的连接方向计算，CollNet 按 head 的虚拟网络边计算。


**先计算 Tree 与 CollNet 候选块的调整过程，再看下方结果表和旧 SVG。** 取 `nBytes=16,791,216 B`，`nChannels=2`，`tree.depth=2`，`nNodes=2`，`nRanks=4`。CollNet 的示例另取 `collTree.depth=2` 和 `nHeads=2`；树深度和 head 数是拓扑搜索/连接结果的示例输入，而不是从 rank 数直接推导出的固定值。

```text
getLoopInfo:
  TreeUpDown      → nchunksPerLoop=1,      nstepsPerLoop=1
  CollTreeUpDown  → nchunksPerLoop=nHeads, nstepsPerLoop=1
  两种模式都不满足 Ring + Simple 的特例，因此 chunkSteps=sliceSteps=1

Tree Simple（computeColl）：
  初始 chunkSize=524288 B；nBytes/(2*524288) 整除=16
  门槛 tree.depth*8=16，16<16 不成立 → 不减半
  后两个门槛为8、2，也不成立
  work.lastChunkSize=524288/4=131072 元素
  nLoops=ceil(16791216/(2*1*524288))=17
  GPU loopSize=2*131072=262144 元素
  最后 gridOffset=(17-1)*262144=4194304
  bid=0 有3500元素；bid=1越界；每条有效方向预算17步

Tree LL：
  chunkSize=65536 B；chunkEffectiveSize=32768 B
  GPU runTreeSplit 取 ProtoLL::calcBytePerStep()/sizeof(T)
     =32768/4=8192 元素（不是 Host 的 lastChunkSize）
  nLoops=ceil(16791216/(2*1*32768))=257
  loopSize=16384 元素；末轮起点=256*16384=4194304
  bid=0 有3500元素 → 非清理步 ceil(3500/2)*16=28000 B

Tree LL128：
  初始 chunkSize=614400 B
  ppn=nRanks/(float)nNodes=2
  nstepsLL128=1+log2i(nNodes)+0.1*ppn=2.2
  第一段门槛 nstepsLL128*64/ppn=70.4
    chunkSize(B)       614400 → 307200 → 153600 → 76800
    nBytes/(2*size)       13        27        54      109
  109不小于70.4；第二段门槛2.2*16/2=17.6，也不满足
  work.lastChunkSize=76800*15/(16*4)=18000 元素
  chunkEffectiveSize=(76800/16)*15=72000 B
  nLoops=ceil(16791216/(2*1*72000))=117
  loopSize=2*18000=36000 元素
  末轮 gridOffset=116*36000=4176000
  bid=0 offset=4176000 → 18000有效
  bid=1 offset=4194000 → 3804有效
  该尾块 LL128 装填=ceil(3804/480)*2048=16384 B
  仍用原始协议物理槽614400 B，不把调整后的块长当作槽步长

CollNet Simple（computeColl）：
  初始 chunkSize=524288 B
  第一段门槛 collTree.depth*64=128
     chunkSize(B)          524288 → 262144 → 131072
     nBytes/(2*2*size)          8        16       32
  到131072 B时第一段 while 的大小条件不再成立
  第二、三段门槛 depth*8=16；32<16不成立
  work.lastChunkSize=131072/4=32768 元素
  nchunksPerLoop=nHeads=2；chunkEffectiveSize=131072 B
  nLoops=ceil(16791216/(2*2*131072))=33
  loopSize=2*2*32768=131072 元素
  尾轮 gridOffset=32*131072=4194304
  offset=gridOffset+(bid*nHeads+headRank)*32768
  bid=0,headRank=0 有3500有效元素→14000 B
  其余3个块位置为空；每条head方向预算33步
  插件批次由共享子项步距和 COLLNET_GROUP_NSUBS 决定，
  不是把该 head 的14000 B 直接当成插件整组请求长度。
```

树设备函数分支条件也要分开：Simple 在 `CUDART_VERSION >= 11020 && CUDART_VERSION < 11040 && __CUDA_ARCH__ >= 800` 时走 `runTreeUpDown`，否则走 `runTreeSplit`；LL、LL128 使用 `runTreeSplit`。这里的例子输入大于基准轮，短消息对齐分支不触发。两个方向上的预算分别登记，不能因为上下行共有两阶段就把每条 Tree 单向连接的 `nstepsPerLoop` 改成2。


| 算法和协议 | GPU 基准块长（元素） | 一轮基准跨度（元素） | `nchunksPerLoop` | Host `nLoops` | `nstepsPerLoop` | `chunkSteps / sliceSteps` | 该方向 `nsteps` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Ring + Simple | 524,288 | 4,194,304 | 4 | 2 | 6 | 4 / 2 | 48 |
| Ring + LL | 8,192 | 65,536 | 4 | 65 | 6 | 1 / 1 | 390 |
| Ring + LL128 | 144,000 | 1,152,000 | 4 | 4 | 6 | 1 / 1 | 24 |
| Tree + Simple | 131,072 | 262,144 | 1 | 17 | 1 | 1 / 1 | 17 |
| Tree + LL | 8,192 | 16,384 | 1 | 257 | 1 | 1 / 1 | 257 |
| Tree + LL128 | 18,000 | 36,000 | 1 | 117 | 1 | 1 / 1 | 117 |
| CollNet + Simple | 32,768 | 131,072 | 2 | 33 | 1 | 1 / 1 | 33 |

表中的 `nchunksPerLoop` 先参与一轮跨度的计算。Ring 从每通道四块中用 `chunk` 选一块，Tree 一个通道只有一块，直接用 `bid` 找位置。CollNet 用 `bid` 选定通道，再按 `headRank` 选块。Tree 的上行与下行分属不同方向任务，CollNet 按 head 的虚拟网络边建立任务。因此这两种模式中，每条有效方向边都使用 `nstepsPerLoop=1`。

[Ring 块地址](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L244-L331) · [Tree Simple 块地址](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L440-L483) · [CollNet 的 head 和轮跨度](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L1105-L1121) · [代理选边](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1109-L1163)

<a name="diagram-allreduce-layout"></a>

![同一输入下的 Ring Simple、Ring LL 和 LL128、Tree 及 CollNet 的全局块位置与示例元素偏移](proxy-data-diagrams/allreduce-chunk-layout.svg)

**图解 · 换算法或协议为什么会换地址**。固定首轮和 `bid=1`。在两条 Ring 布局里跟着高亮的 `chunk=2` 看位置号从 6 变到 5，再乘各协议的一块有效元素数。Tree 直接由 `bid` 选块，CollNet 再用 `headRank` 选通道内的块。图中每格宽度为示意。

图中对比的是**首轮排地址**。保持相同输入，再看各算法最后一轮。尾轮的起点由各自的 `loopSize` 决定，`count` 决定剩余的有效数据。下表均以 `float` 元素计，`bid` 和 `chunk` 按本轮从左到右的地址顺序排列。

| 组合 | 末轮 `gridOffset` | 本轮块起点间距 | 有效元素，按地址先后 |
| --- | --- | --- | --- |
| Ring Simple | 4,194,304 | 512 | `512 × 6`，428，0，先排 `bid` |
| Ring LL | 4,194,304 | 1,024 | `1,024 × 3`，428，`0 × 4`，先排 `chunk` |
| Ring LL128 | 3,456,000 | 96,000 | `96,000 × 7`，69,804，先排 `chunk` |
| Tree Simple | 4,194,304 | 131,072 | 3,500，0，每个 `bid` 一块 |
| Tree LL | 4,194,304 | 8,192 | 3,500，0，每个 `bid` 一块 |
| Tree LL128 | 4,176,000 | 18,000 | 18,000，3,804，每个 `bid` 一块 |
| CollNet Simple | 4,194,304 | 32,768 | 3,500，0，0，0，每个 `bid` 两个 `headRank` |

#### Tree 怎样切，再怎样走父子边

Tree AllReduce 的各 rank 都按本通道的 `offset=gridOffset+bid×chunkSize` 取相同地址区间。上行由 `tree.up` 找父、`tree.down[]` 找孩子，沿树合并贡献。下行把该地址的最终结果发回。`runTreeSplit` 用 `nthreadsSplit` 划分非根上行、下行线程组。Simple 从特定 CUDA 版本和设备架构组合进入 `runTreeUpDown` 时，分成先做上行、再做下行的循环。消息总长小于基准轮跨度时，这两个设备实现还有单独的短消息对齐分支。

| 组合 | Host 和 GPU 各自怎样定块 |
| --- | --- |
| Tree + Simple | Host 从 524,288 B 候选开始。第一层门槛比较 `floor(nBytes/(nChannels×chunkSize))` 与 `tree.depth×8`。本例两边都为 16，块长保持，交给 GPU 的 `lastChunkSize=131,072` 元素。每通道一块，最后一轮通道 0 只剩 3,500 元素 |
| Tree + LL | GPU 用协议每步的 32 KiB 有效容量，得 8,192 元素。每通道一块，两通道一轮 16,384 元素。最后一轮通道 0 有 3,500 元素，通道 1 越过输入边界 |
| Tree + LL128 | Host 用 `nNodes` 与 `ppn=nRanks/nNodes`，从 614,400 B 候选减半到 76,800 B，再折算出 72,000 B 有效数据，即 `lastChunkSize=18,000` 元素。该块需 38 个 warp 装填单位，实际登记 `38×2048=77,824` B。该协议的专用物理槽仍为 614,400 B |

[Host Tree 块长](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1567-L1618) · [Tree 设备线程与地址](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L696-L956)

<a name="zoom-tree-simple"></a>

![Tree Simple · 两通道、3,500 个有效元素与单槽](proxy-data-diagrams/data-tree-simple.svg)

尾轮先展开两个通道的名义块。橙框的 3,500 个有效元素写为 14,000 B，再放大这段看槽内的连续 float。

<details>
<summary>同一个 Tree 块如何上行归约和下行分发</summary>

![同一个 Tree 块如何上行归约和下行分发](proxy-data-diagrams/tree.svg)

</details>

<a name="zoom-tree-ll"></a>

![Tree LL · 两通道、1,750 行与行内标记](proxy-data-diagrams/data-tree-ll.svg)

尾块的 3,500 个 float 在非清理步占 28,000 B，共 1,750 行。图继续把一行展开成数据字和标记字。

<a name="zoom-tree-ll128"></a>

![Tree LL128 · 两通道、8 个装填单位与行内标记](proxy-data-diagrams/data-tree-ll128.svg)

跟踪尾轮 bid=1 的 3,804 个有效元素，放大 8 个装填单位、其中的 16 个协议行，以及一行的数据区和标记。

#### CollNet 的两次划分

1. **设备分用户数据。** 本例 Host 候选块由 524,288 B 缩到 131,072 B，给 GPU 的 `lastChunkSize=32,768` 元素。每轮每通道安排 `nHeads=2` 段。通道起点是 `gridOffset+bid×nHeads×chunkSize`。某个 head 的分段开头再加 `headRank×chunkSize`。所以首轮 `bid=1,headRank=0` 的起点是 65,536，同一通道的 `headRank=1` 从 98,304 开始。这两个值是用户数组中的元素下标，代理共享区的步距另用 `args->chunkSize=131072` 字节计算。`hasUp`、`hasDn` 依据上方及下方邻居是否存在进行线程分工。`nThreadsScatter`、`nThreadsGather`、`nThreadsBcast`、`nThreadsReduce` 分别计分发、收集、机内广播和归约线程数，`tidStartBcast`、`tidStartScatter`、`tidStartReduce` 给出各组首线程位置。
2. **Proxy 把子项排入集合网络请求。** 接收 Proxy 用 `reqFifo[group][buffSlot].recvBuff` 公布结果地址。发送 Proxy 等 `sizesFifo` 和 `tail`，按 `offset+s×args->chunkSize` 把子项排入共享区。`group` 是子任务组编号，`sharedBuffSlot` 是这一轮共享区索引，`perGroupSteps` 限制各组的在途步数。最后一个子项带组发出 `collNetIallreduce`，`totalSize=组内子项数×args->chunkSize`，再换成插件所需的元素数。此例第一段尾轮仅有 3,500 个有效元素，插件仍按各子项预留的 131,072 字节组批。收到结果、完成必要的可见性处理后，接收代理先写共享偏移，再发布接收 `tail`，GPU 读入有效区间并由机内线程组拼回结果。

[CollNet 拓扑](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/graph/connect.cc#L683-L771) · [Host 计算多个 head 的块大小](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1576-L1584) · [GPU 的 head、线程与地址](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L1080-L1360) · [代理组批](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L1846-L2106) · [接收及回收](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L2241-L2517)

<a name="zoom-collnet"></a>

![CollNet · 通道、head 和共享池子项](proxy-data-diagrams/data-collnet-simple.svg)

尾轮先按 bid 和 headRank 展开四个块。只放大 3,500 个有效元素，对照 GPU 写入的 14,000 B 和插件组批使用的 131,072 B 子项步距。

<details>
<summary>跨两个节点的同一 head 分片如何经插件归约</summary>

![跨两个节点的同一 head 分片如何经插件归约](proxy-data-diagrams/collnet.svg)

</details>

<a name="6-其他集合通信与-sendrecv-的切分入口"></a>

## 8. 其他集合通信与逐点发送接收

[返回阅读目录](#chapter14-reading-directory)

先确定应用为每个 rank 提供几个数组段。集合通信据此决定输入段和输出段怎样寻址；逐点收发先把单条消息切给实际通道，再由每通道工作项给 GPU 计算段内位置。

### 8.1 其他 Ring 集合通信的输入输出坐标

[返回第 8 节开头](#8-其他集合通信与逐点发送接收) · [返回阅读目录](#chapter14-reading-directory)

这一节的四种 API 调用分别构造各自的 `ncclInfo`，再由参数检查和 `computeColl` 填 `ncclWorkElem`。同一组 4,197,804 个 `float` 在 AllGather 中是拼接后的总输出、在 ReduceScatter 中是每个 rank 的输入，在 Broadcast 和 Reduce 中是根要广播或归约的一整份数组。先按下面的表确定用户缓冲大小，再解释图上的 `chunkOffset` 和 `offset` 为什么采用不同单位。

沿用四个 rank。可以把 4,197,804 个 `float` 看作四段，每段 1,049,451 个 `float`。

| 操作 | 应用传入与 GPU 的 `args->count` | GPU 访问位置与流向 |
| --- | --- | --- |
| AllGather，把各 rank 的贡献拼完整 | `sendcount=1,049,451` 个 `float`。参数检查改成 `ncclInt8`，GPU 看到的单个 rank 段为 4,197,804 个一字节元素 | 从输入的 `chunkOffset` 读本 rank 段，写到输出的 `rankDest×size+chunkOffset`。`rankDest` 每次用 `ring->devUserRanks[]` 取当前贡献者。原位使用时，可直接从相应地址发送 |
| ReduceScatter，归约后每个 rank 留一段 | `recvcount=1,049,451` 个 `float`。GPU 的 `count` 就是本 rank 输出段长度 | 输入地址是 `rankDest×size+chunkOffset`。运行到本 rank 自己的目标段并完成归约后，结果写入本地输出的 `chunkOffset` |
| Broadcast，沿环广播根的数据 | `count=4,197,804` 个 `float`，GPU `count` 转为 16,791,216 个一字节元素 | 按 `offset=gridOffset+bid×realChunkSize` 寻址。`root` 首发，后续 rank 逐个保存并转发，根的前驱只接收 |
| Reduce，沿环在根归约成一份 | `count=4,197,804` 个 `float`。GPU 保持该元素数 | 地址同 Broadcast 的表达式。以根后继开始，每一跳归约本地输入，根写最后结果 |

上面四种设备算法都以 `nChannels×chunkSize` 作为基准轮跨度。AllGather 和 ReduceScatter 在单个 rank 段内使用这个跨度，`rankDest×size` 再把段内块放到拼接缓冲的对应段。一次外层轮给每通道在 `nRanks` 个段中各排一个块位置，Host 因此使用 `nchunksPerLoop=nRanks`。参数检查也将单段字节乘 `nRanks` 计入 `info->nBytes`。该因子在轮数公式的分子和分母中相消，算出的轮数与 GPU 遍历一个 rank 段的轮数一致。

AllGather 与 ReduceScatter 使用 `ncclPatternRing`，一条方向边每轮完成一个环阶段的 `nRanks−1` 次块传递。Broadcast 与 Reduce 使用 `ncclPatternPipelineFrom`、`ncclPatternPipelineTo`，每轮把同一块沿链逐跳传递，每条有效方向边推进一次。Broadcast 从根发出，跳过根的前驱 → 根；Reduce 在根收尾，跳过根 → 根的后继。图中把每通道在用户数组里的块位置展开，图下表格再按固定连接方向计算总步数。

四种操作的 Ring LL 在相应尾轮读 `args->lastChunkSize`，其 Host 计算也用 `nChannels×nchunksPerLoop` 分配尾轮余量。Ring LL128 的设备对齐粒度在 Broadcast、Reduce 乘全部 `nthreads`，AllGather、ReduceScatter 乘后再除以 2。两种协议的 `chunkSteps` 和 `sliceSteps` 都是 1。Simple 的 AllGather、ReduceScatter 用 `ProtoSimple<2,2>`，给每块 4 步、每片 2 步。Broadcast、Reduce 用 `ProtoSimple<1,1>`，每块和每片都是 1 步。

[AllGather](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_gather.h#L101-L258) · [ReduceScatter](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/reduce_scatter.h#L94-L232) · [Broadcast](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/broadcast.h#L81-L213) · [Reduce](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/reduce.h#L90-L269) · [协议常量](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/collectives.h#L229-L284)

<a name="zoom-other-collectives"></a>

| 图中的 Simple 算例 | 块位置怎样得到 | 从字节算轮数 | 一条有 Proxy 的连接方向 |
| --- | --- | --- | --- |
| AllGather / ReduceScatter | `nchunksPerLoop=4` 是四个 rank 段，每段取该通道的一块。两通道合计八个块位置 | 每段 `4,197,804 B`，每轮每段容量 `2×2,097,152=4,194,304 B`，向上取整得 `nLoops=2`。按 Host 的四段总量除以四段每轮容量也得 2 | `nstepsPerLoop=4−1=3`，每次 `chunkSteps=4`，所以 `nsteps=2×3×4=24` |
| Broadcast / Reduce | `nchunksPerLoop=1`，每通道在整份数组中取一块。两通道合计两个块位置 | 整份 `16,791,216 B`，每轮容量 `2×524,288=1,048,576 B`，向上取整得 `nLoops=17` | 链上的 `nstepsPerLoop=1`，每次 `chunkSteps=1`，所以 `nsteps=17×1×1=17` |

![四种 Ring 集合操作 · 输入输出段、用户块与分片](proxy-data-diagrams/ring-other-collectives.svg)

四个子图分别从选中的用户段或首轮放大。标出输入与输出的起算位置，以及 Simple 原语的片数和连接步宽。

#### 用相同的段内位置区分四种集合通信

假定四个 rank、每段 1,049,451 个 `float`，跟踪 rank 2 对应的段内下标 3 的元素。这里刻意固定段内位置，方便看同一个 `rankDest` 在不同算法中改变的是哪一侧地址。

| 调用 | `rankDest`、`root` 和地址变量的作用 |
| --- | --- |
| AllGather | 第 2 段的贡献者是 rank 2。它的本地 `sendbuff` 只有自身的一段，源侧取段内第 3 个 `float`；每个接收者的结果都要拼所有 rank 的段，所以写输出第 `2×1049451+3` 个 `float`。设备归一化为字节后，该例的段内 `chunkOffset` 相当于 12 字节，目标是 `2×4197804+12` 字节。 |
| ReduceScatter | 所有 rank 的输入都含目标 rank 2 的整段贡献，读输入时加 `2×1049451`。到 rank 2 写结果时，它的本地 `recvbuff` 只存自己的那一段，因此输出只用段内元素索引 3。这里的 `chunkOffset` 按 `float` 元素计。 |
| Broadcast | 若 `root=2`，rank 2 发出该位置的数据，其他 rank 保存并按环链传递。不同 rank 处理相同的单份消息位置，`offset` 不增加 rank 段偏移。 |
| Reduce | 若 `root=2`，沿环逐跳把各 rank 的同一位置合并，只有根的该输出位置保存最终值。`root` 定最终输出者，`offset` 定同一位置的元素。 |

这些地址是用于说明某个位置的绝对索引。实际 GPU 原语把 `chunkOffset` 表示为一个连续块的**起始位置**，块内下标 3 的元素由该起点上的片内距离得到。[AllGather 的 rank 分段](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_gather.h#L179-L256) · [ReduceScatter 的源段和输出段](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/reduce_scatter.h#L162-L231) · [Broadcast 按根选动作](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/broadcast.h#L122-L210) · [Reduce 按根选动作](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/reduce.h#L136-L267)

再用相同的四段数据看一次 **Simple 尾轮**，取 2 通道、288 个线程来代入。跟踪 rank 2 且 `bid=1` 的最后一块。以下区间都使用 `[起点, 终点)`。

| 操作 | 末轮与 `chunkOffset` 的计算 | 本地输入位置 → 本地输出位置 |
| --- | --- | --- |
| AllGather | 设备按字节算。一段 4,197,804 B，`gridOffset=4,194,304`，余 3,500 B。两个通道均分后按 2,048 B 对齐，`realChunkSize=2,048 B`，`bid=1` 的 `chunkOffset=4,196,352 B`，有效 1,452 B。 | 从 rank 2 的输入 `[4,196,352, 4,197,804)` B，拼到每个 rank 的输出第 2 段 `[12,591,960, 12,593,412)` B。 |
| ReduceScatter | 设备按 `float` 元素算。一段 1,049,451 元素，`gridOffset=1,048,576`，余 875。均分后按 512 元素对齐，`realChunkSize=512`，`bid=1` 的 `chunkOffset=1,049,088`，有效 363 元素。 | 每个 rank 读输入第 2 段 `[3,147,990, 3,148,353)` 元素，按环归约后，rank 2 写输出 `[1,049,088, 1,049,451)` 元素。 |

### 8.2 `ncclSend` / `ncclRecv` 先分通道，再在每个通道内循环

[返回第 8 节开头](#8-其他集合通信与逐点发送接收) · [返回阅读目录](#chapter14-reading-directory)

#### 8.2.1 从一条应用调用到每通道一条工作项

[返回第 8 节开头](#8-其他集合通信与逐点发送接收) · [返回阅读目录](#chapter14-reading-directory)

逐点操作由应用调用 `ncclSend` 或 `ncclRecv` 指定一个对端 rank。它可以走 `src/transport/p2p.cc` 的同机设备互访、共享内存 `SHM` 或网络 `NET`。实际传输由连接的 `transportComm` 决定。

在 Host 上，`ncclGroupEnd` 先切用户地址得到通道段，`ncclProxyComputeP2p` 再给这一段生成本通道 `chunkSize`，并设置 `chunkSteps=1`、`sliceSteps=1`。`ncclProxySaveP2p` 用段长 `nbytes` 除以该 `chunkSize` 并向上取整，若结果为 0 则保留 1 步。这个分支使用 `ncclPatternSend` 或 `ncclPatternRecv`，跳过集合的 `getLoopInfo`，因此公式中没有 `nchunksPerLoop` 或 `nstepsPerLoop`。

[逐点计算 chunkSize 与协议](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1243-L1289) · [保存逐点代理任务](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1326-L1344)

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

把通道段展开到最后一片，参见 [第 8.2.4 节逐点放大图](#diagram-p2p-slices)。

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

[返回第 8 节开头](#8-其他集合通信与逐点发送接收) · [返回阅读目录](#chapter14-reading-directory)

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

[返回第 8 节开头](#8-其他集合通信与逐点发送接收) · [返回阅读目录](#chapter14-reading-directory)

先完成通道段排程，再用该段的 `info->count` 决定原语块大小。下节会用 1,536 KiB 和 800 KiB 两段验证输出如何分别进入 GPU 工作项和 Proxy 任务。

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

[返回第 8 节开头](#8-其他集合通信与逐点发送接收) · [返回阅读目录](#chapter14-reading-directory)

算例起点是应用在 rank 1 提交 `ncclSend(sendbuff, 598016, ncclFloat32, 6, ...)`，rank 6 提交匹配的 `ncclRecv(recvbuff, 598016, ncclFloat32, 1, ...)`。整条消息换算为 `598,016 × 4 = 2,392,064 B`，进入各自的逐点队列。排程用同一对端上的 `totSendBytes` / `totRecvBytes` 作为切通道的总长度。

通信器预先建立，8 个 rank 分布在两个节点且按节点连续编号，每节点 4 个。取 `p2pnChannels=8`、`p2pnChannelsPerPeer=4`、Simple 缓冲 4 MiB，两段均走普通 NET，无 `NCCL_CHUNK_SIZE` 覆盖。


**先按源码算通道段，再算通道内原语块。** 为避免把两个不同的 `stepSize` 混用，下面保留变量所在函数名。已知本例的 8 个 rank、2 个节点、每节点 4 个 rank、`p2pnChannels=8`、`p2pnChannelsPerPeer=4`，且没有环境覆盖。

```text
应用 count=598016, datatype=Float32
 → ncclSaveP2p：nBytes=598016*4=2,392,064 B=2336 KiB
 → ncclP2Pinfo {buff=用户起点, nbytes=2336 KiB}

group.cc::ncclGroupEnd
  nChannelsMin=4 →2→1（nChannelsMin*nRanks>p2pnChannels）
  nChannelsMax=4（4*8=8*4，不满足继续减半）
  stepSize=4 MiB/8=512 KiB
  minSize=512 KiB; maxSize=4*512=2048 KiB
  getP2pChunkSize：
    size=max(512,ceil(2336/1))=2336 KiB > 2048 KiB
    nChannels 翻倍至2 → size=ceil(2336/2)=1168 KiB
    ALIGN_SIZE(1168 KiB,512 KiB)=1536 KiB
  sendChunkSize=1536 KiB
  sendOffset=0 →1536 KiB
  sendbytes=min(剩余,sendChunkSize)

用户缓冲（2336 KiB）
[段0：1536 KiB                         ][段1：800 KiB       ]
  chunk=0, channelId=1                   chunk=1, channelId=5
  buff=用户起点                           buff=用户起点+1536 KiB
  count=1536 KiB                          count=800 KiB
              │ scheduleSend / scheduleRecv，datatype=ncclInt8
              ↓
  ncclProxyComputeP2p [proxy.cc]
    本函数 stepSize=4 MiB/8/4=128 KiB（不是物理槽大小）
    NET 有 progress：段0 >= 8*128 → chunkSize=128 KiB
                     段1 < 8*128 且 >=128 → chunkSize=64 KiB
    普通 P2P/SHM 无 progress：两段都保留 chunkSize=128 KiB
              │
              ├─ computeP2pWorkElem → buff/count/chunkSize/peer/subType
              └─ ncclProxySaveP2p → op.nsteps=max(1,ceil(nbytes/chunkSize))
                     NET：段0=12步；段1=13步
                     P2P：段1 GPU 执行7次原语，无运行时 Proxy 请求

段1 NET：GPU runSend/Recv → ProtoSimple<1,1>
[64][64][64][64][64][64][64][64][64][64][64][64][32] KiB
                                                ↑ 第13次
  offset=12*64=768 KiB（段内）
  nelem=min(64,800-768)=32 KiB（ncclInt8）
  全消息偏移=1536+768=2304 KiB
  step=base+12；假设 base=0 → buffSlot=12%8=4
  sizesFifo[4]=32*1024=32768 B
  NET 专用槽地址=localBuff+4*512 KiB
  NET 共享槽（nsubs=1,s=0）：
    maxDepth=min(8,16/1)=8
    sharedBuffSlot=12%8=4
    globalSlot=channelId*16+(sharedBuffSlot*nsubs+s)=5*16+4=84
    offsFifo[4]=84*(512 KiB/4)=10752 KiB
    GPU/Proxy 依据 offsFifo[4] 找共享地址，不用4*512 KiB
```

逐点设备工作记录还有 `segment`、`ngroups`、`warpStart`、`nWarps`：它们控制一个 GPU 线程块内的收/发任务分组。接收占偶数工作项、发送占奇数工作项；设备 `sendrecv.h::run` 由线程束编号定位工作项，`group |= 1<<16` 选择连接下标 1，然后 `runSend/runRecv` 才按各自的 `buff/count/chunkSize` 循环。线程组编号不是通道段号、Proxy 子项编号或物理槽号。


| 在哪切 | 读到的值 | 切完写给谁 |
| --- | --- | --- |
| `ncclGroupEnd` / `getP2pChunkSize` | 整条消息 2,336 KiB，试分后按 512 KiB 对齐 | 用 `sendChunkSize` 定 1,536 KiB 段的边界；`sendOffset` 推到 1,536 KiB 后，尾段 `sendbytes=800 KiB` |
| `scheduleSend` / `scheduleRecv` | 第二段给实际 `channelId=5`，地址是本端用户首地址加 1,536 KiB | 为这一段构造新的 `ncclInfo`，其中 `recvbuff` 保存本方向的地址，`count` 按字节保存 800 KiB |
| `ncclProxyComputeP2p` / `computeP2pWorkElem` | 第二段连着普通 NET，原语块取 64 KiB | GPU 用 `ncclWorkElemP2p.buff/count/chunkSize`；Proxy 用 `ncclProxyOp.channelId/nbytes/chunkSize`，保存时得到 `nsteps=13` |
| `runSend` / `runRecv` | 片内的原语块按 64 KiB 向前，每次对段内剩余字节取最小值 | 最后一次 `offset=768 KiB`、`nelem=32 KiB`，交给 Simple 原语；接收 GPU 将该片放回其用户输出的 `[2304,2336)` KiB |

[通道段的来源和地址推进](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/group.cc#L1132-L1216) · [每通道逐点工作项](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2541-L2595) · [推进预算](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1257-L1289) · [设备收发循环](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/sendrecv.h#L59-L189)

1. `group.cc` 算出 `nChannelsMin=1`、`nChannelsMax=4`。按一个通道给 2,336 KiB，超过门槛 2,048 KiB，改按两个通道均分得 1,168 KiB，再向上对齐到 512 KiB 的倍数得到 `sendChunkSize=1536 KiB`。第二段只剩 800 KiB。
2. 从 rank 1 发出时，节点内序号差 `step=2-1=1`，节点差 `delta=1`，所以 `base=1`。rank 6 接收时，用反向差亦得 `base=1`。`chunk=0`、`chunk=1` 分别查得偏移 0、4，实际通道号为 1、5。
3. 通道 1 的一段有 1,536 KiB，达到 1 MiB 门槛，原语每次 128 KiB。通道 5 有 800 KiB，原语每次 64 KiB。`buff` 先定通道段的基址。GPU 的 `offset` 在该段内从 0 开始。下表的区间写作 `[起点, 终点)`，单位为 KiB。

| 段号 `chunk` | 实际 `channelId` | 相对用户消息起点的区间 | `workElem.count` | `workElem.chunkSize` | 原语调用与每方向代理预算 |
| ---: | ---: | --- | ---: | ---: | --- |
| 0 | 1 | `[0,1536)` | 1,536 KiB | 128 KiB | 12 次，每次 128 KiB，12 step |
| 1 | 5 | `[1536,2336)` | 800 KiB | 64 KiB | 12 次 64 KiB 加最后 1 次 32 KiB，13 step |

通道 5 的 `chunkSize=64 KiB` 是 `runSend` 每次原语最多从该段取的字节数。下面追同一条发送连接从槽 0 用到一圈后的槽 0，再到最后一片。假设 `base=0`，用户区间相对整条消息起点。

| `runSend` 第几次 | 段内 `offset`（KiB） | 本片用户区间（KiB） | `nelem`（B） | 起始 `step` → `slot` |
| --- | --- | --- | --- | --- |
| 第 1 次 | 0 | `[1536,1600)` | 65,536 | `0 → 0` |
| 第 8 次 | 448 | `[1984,2048)` | 65,536 | `7 → 7` |
| 第 9 次 | 512 | `[2048,2112)` | 65,536 | `8 → 0` |
| 第 13 次 | 768 | `[2304,2336)` | 32,768 | `12 → 4` |

逐点图回到同一个 `slot` 时，`step` 仍向上走。第 9 次开始写槽 0 前，发送 GPU 需要等上一圈的槽已归还。远端 `runRecv` 对同一通道按对应的段内区间写入自己的 `recvbuff`；当地使用自己的连接起始进度来换算槽号。

在通道 5 上，`buff=应用发送首地址+1536 KiB`。第 2 次原语的 `offset=64 KiB`、`nelem=64 KiB`，读整条消息的 `[1600,1664) KiB`。最后一次 `offset=768 KiB`、`nelem=32 KiB`，读 `[2304,2336) KiB`。接收方的 `buff` 由自己的接收首地址加同一个段起点得到，段内循环将结果写回对应位置。两个通道各有自己的连接计数，12 和 13 是各方向独立推进的步数。

假设通道 5 的发送连接从绝对 `base=0` 开始。`ProtoSimple<1,1>` 一次原语是一片、推进一步，所以第 2 次用槽 `1 % 8=1`，最后一次用槽 `12 % 8=4`。GPU 分别写 `sizesFifo[1]=65536` 与 `sizesFifo[4]=32768`。专用缓冲按 `buf+slot*512 KiB` 寻址，槽 4 的基址是 `buf+2048 KiB`；这片用户数据来自 `2304 KiB`。同一槽在上一圈使用过，发送端等可复用进度允许后才使用它。

若这条连接走 NET 共享缓冲，空间地址从 `offsFifo` 取。单个子任务的例子中，`maxDepth=8`，末片的 `sharedBuffSlot=12%8=4`。假设发送 Proxy 此次只有 `nsubs=1`、子项序号 `s=0`，`sharedBuffersGet` 里的 `slot` 为 4，`globalSlot=5*16+4=84`，共享池偏移为 `84*128 KiB=10752 KiB`。三个坐标分别是**用户段内 768 KiB、协议槽号 4、共享池内 10,752 KiB**。发送 Proxy 在收到就绪进度后用长度登记调用 `ncclNetIsend`。接收 Proxy 的 `Irecv` 为本槽准备的容量取 `min((resources->buffSizes[p]/NCCL_STEPS)*sliceSteps, sub->nbytes)`，实际发送仍只有 32 KiB。两端地址相对于各自的用户缓冲和协议缓冲独立计算。[GPU 循环](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/sendrecv.h#L59-L189) · [共享池偏移](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1184-L1198) · [GPU 选槽并登记长度](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L318-L388) · [Proxy 读取地址与送出长度](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2495-L2577) · [接收容量](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L3133-L3170)

<a name="diagram-p2p-slices"></a>

![逐点 Send/Recv 逐层放大：整条消息、800 KiB 通道段、32 KiB 尾片和两种网络缓冲布局](proxy-data-diagrams/p2p-channel-slice-map.svg)

**逐点收发的放大顺序**。从 2,336 KiB 用户消息框出 800 KiB 的通道段，再展开成 12 个 64 KiB 满片与 1 个 32 KiB 尾片。图底按比例对照这 32 KiB 在专用槽和共享池中的占用，并注明同机 `P2P` Transport 的默认块长和地址来源。

此算例的共享计划槽、本地运行记录和 `offsFifo` 坐标在 [第 6.1.1 节的 32 KiB 尾片全过程](#diagram-proxy-pools-and-payload-bridge) 对照。

<a name="p2p-gpu-path"></a>

#### 8.2.5 GPU 如何拿到这份工作，以及怎样真正搬数据

[返回第 8 节开头](#8-其他集合通信与逐点发送接收) · [返回阅读目录](#chapter14-reading-directory)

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

<a name="chapter14-end-to-end"></a>

## 10. 端到端小结 · 从连接缓冲申请到用户数据写回

[返回阅读目录](#chapter14-reading-directory)

CPU 侧和 GPU 侧都参与切分。CPU 提交线程先算每个通道处理多少数据、每条连接要推进多少步；CPU Proxy 按这个计划安排协议缓冲和网络请求；GPU 再按工作项计算用户数组的实际区间，并用本次选中的 Simple、LL 或 LL128 格式装填协议缓冲。普通 NET 发送时读取 GPU 已经登记的协议字节，后端还可能把这一次请求按字节拆给多个队列对或套接字。 [查看切分总图和三种协议算例](#chapter14-cpu-gpu-slicing)

用第 5 节的 Ring Simple 尾块把第 14 章的数据切分和第 15 章的缓冲生命周期接在一起。示例跟踪 rank 3 发到 rank 0 的第一跳，取同进程 Proxy、专用 NET、不开 GPUDirect RDMA，也不使用 GDRCopy 控制映射。应用缓冲在 GPU 上，两端网络协议缓冲在各自 CUDA 映射的主机内存中。其他传输如何替换缓冲路径见第 10.4 节。

图中蓝色表示 Host，紫色表示 CPU Proxy 与网络后端，绿色表示 GPU。按箭头跟随每一次赋值和数据传递。

![完整流程图，连接建立时 Proxy 申请并注册本地缓冲，设备获得连接指针，应用提交后 GPU 切轮块片，Proxy 在两端协议槽之间收发并由 GPU 完成归约输出](proxy-data-diagrams/host-proxy-device-end-to-end.svg)

<a name="chapter14-connect-first"></a>

### 10.1 通信器建连时，先把协议内存交给两类使用者

[返回第 10 节开头](#chapter14-end-to-end) · [返回阅读目录](#chapter14-reading-directory)

普通 Ring 在通信器初始化时登记 `ring.prev` / `ring.next`，调用 `ncclTransportP2pSetup(comm, &ringGraph, 0)`。`selectTransport` 若为这条边选中 NET，Host 才经 Proxy 建立该方向的网络资源。这里函数名里的 `P2pSetup` 是建连接公共入口，它也服务 Ring。

| 先后顺序 | 谁写入哪些变量 | 下一步谁读取 |
| --- | --- | --- |
| Host 选网卡与缓冲模式 | NET `sendSetup` / `recvSetup` 填 `setupReq.netDev/useGdr/shared`。`ringGraph` 非空，专用模式 `shared=0`；接收 Proxy 通过 `ncclNetListen` 返回握手描述。 | Host 交换 `ncclConnect`，再向本端 Proxy 发 Connect 请求。 |
| Proxy 建立后端连接、计算内存布局 | `sendProxyConnect` / `recvProxyConnect` 完成 connect / accept。用 `comm->buffSizes[p]` 累加 `map.mems[bank].size`，记录 `map.offsets.buffs[p]`，再加 `sendMem` 和 `recvMem` 控制区。 | 本例每端走 `ncclCudaHostCalloc`。三个协议区合计 9,633,792 B，加控制区 8,192 B，共 9,641,984 B；Simple 段占 4,194,304 B。 |
| Proxy 注册整区并返回映射描述 | 后端地址取 `cpuPtr + 协议偏移`，写到 `resources->buffers[p]`。`ncclNetRegMr` 用地址、整区大小、主机地址类型，写 `resources->mhandles[p]`；`respBuff` 返回 `connectMap`。 | Proxy 提交请求时使用本端地址与句柄。Host 从同一个映射取 `gpuPtr + 协议偏移`。 |
| Host 写设备连接描述 | `sendConnect` / `recvConnect` 给 `connector.conn.buffs[SIMPLE]`、`head/tail/sizesFifo` 赋值。专用模式 `offsFifo=NULL`。 | `cudaMemcpyAsync` 把 connector 放到本端 `channels[c].devPeers[peer].send[0]` 或 `recv[0]`。设备原语可从这里读取协议缓冲和状态指针。 |

[Ring 初始化](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/init.cc#L2036-L2044) · [服务线程派发 Setup / Connect](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L2851-L2863) · [发送侧申请注册](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1673-L1769) · [接收侧申请注册](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1967-L2047) · [Host 填连接](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L870-L974) · [连接复制到设备](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport.cc#L500-L532)

<a name="chapter14-submit-work"></a>

### 10.2 应用提交时，Host 同时准备 GPU 工作项和 Proxy 任务

[返回第 10 节开头](#chapter14-end-to-end) · [返回阅读目录](#chapter14-reading-directory)

连接就绪后，应用提交 `ncclAllReduce`。GPU 工作项携带 `sendbuff/recvbuff/count/nChannels/header.nWarps/funcIndex/bid`，按实际通道入 `workFifo` 或走内联路径。Proxy 任务携带真实 `channelId`、`protocol=SIMPLE`、`chunkSteps=4`、`sliceSteps=2` 和 `nsteps=48`，并由 `ncclProxySaveColl` 绑定有推进回调的方向。这里 `ncclProxyOp.nbytes=1,048,576` 是该集合的每片接收容量预算；实际发送长度稍后由 GPU 登记。

普通非 CUDA Graph 提交中，`ncclEnqueueHostSetup` 先入队并调用 `setupLaunch`，然后 `ncclLaunchProxy` 调 `ncclProxyStart` 发布非空暂存链。入队触及上限时可提前发布完整前缀，建连时创建的 Progress 线程消费两种来源的已发布任务。Host 随后启动 GPU kernel。 [两条发布路径](#proxy-publication-and-progress)Proxy 可先挂接收，GPU 也可先执行本地准备；传输能否继续由连接的 `head`、`tail` 和长度登记决定。GPU 通过 kernel 取得工作项，通过 `devPeers` 取得已建好的连接，两个来源在 `Primitives` 中汇合。

[Host 入队和发布顺序](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L3120-L3167) · [普通路径启动设备](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L3812-L3826) · [GPU 取工作记录](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/common.h#L550-L626)

<a name="chapter14-runtime"></a>

### 10.3 把同一片从用户数组追到接收 GPU 和最终输出

[返回第 10 节开头](#chapter14-end-to-end) · [返回阅读目录](#chapter14-reading-directory)

| 谁先算什么 | 值写到哪里 | 下一步怎样消费 |
| --- | --- | --- |
| rank 3 的 `runRing` 算用户区间 | 为 `bid=1, chunk=2` 算出 `gridOffset=4,194,304`、`realChunkSize=512`、`offset=4,197,376`、`nelem=428`，调用 `prims.send(offset, nelem)`。 | `genericOp` 以该用户数组起点为 `srcIx`，在块内再用自己的 `offset` 定位两片。 |
| rank 3 的 Simple 原语等可复用的槽 | 本例首片起始 `step=24`，`slot=0`。从 `sendbuff` 读 428 个 `float` 写入本端协议槽；`sizesFifo[0]=1,712`，写完后发 `tail=26`。空片用 `slot=2`、登记 0 B 并发 `tail=28`。 | `sendProxyProgress` 等待合法长度且 `tail` 越过片起点，用本端 `localBuff + slot × 524,288` 和注册句柄提交 `ncclNetIsend`。 |
| rank 0 的 `recvProxyProgress` 可先挂接收 | 本例接收方向当前目的槽也是 0，`ncclNetIrecv` 接收容量 1,048,576 B，并使用 rank 0 本端协议区地址与自己的注册句柄。网络后端把实际 1,712 B 写入这个地址。 | 接收请求完成、数据可见后，接收 Proxy 发布 rank 0 的 `tail=26`；发送 Proxy 完成请求后在发送端推进 `head`。 |
| rank 0 的 GPU 等本端 `tail`，消费并继续环上处理 | `recvReduceSend` 从本端协议槽读这 428 个 `float`，用同一用户区间取 rank 0 的本地输入完成归约，再写下一跳的发送协议槽。消费后推进接收 `head`。 | 归约路径是 3 → 0 → 1 → 2；rank 2 完成此块并写本地 `recvbuff`。分发继续 2 → 3 → 0 → 1，各 rank 的相同用户区间最终填完。 |

对照三种单位。用户 `offset` 按元素，协议槽基址按物理槽字节容量，网络长度使用实际字节数。示例的 `slot=0` 只表示各端都选了本地第一个槽，发送地址与接收地址由各端的 connector 和映射独立计算。

[Ring 原语顺序](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L238-L331) · [GPU 切片与推进](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L542-L698) · [发送提交](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2543-L2699) · [接收投递和发布](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L3122-L3443)

<a name="chapter14-same-chunk"></a>

#### 10.3.1 沿切分图复算同一块，再接到两端续发

[返回第 10 节开头](#chapter14-end-to-end) · [返回阅读目录](#chapter14-reading-directory)

把 [第 5.0 节的逐层放大图](#diagram-slicing-hierarchy) 和上面的端到端步骤放在同一张图里。仍跟踪 rank 3 向 rank 0 发的 `bid=1, chunk=2`，比较它在首轮和尾轮从哪个用户位置起算、写几字节、在哪个绝对步与哪个物理槽交给 Proxy。

![同一个 Ring Simple 块在首轮和尾轮的逐层放大与端到端传输，含两端协议槽和继续投递的条件](proxy-data-diagrams/chapter14-same-chunk-end-to-end.svg)

两列是同一连接的两轮。橙框总是轮内第七格，向下展开后明示两片的实际长度，底部继续跟踪尾轮第 0 片。

图底还对齐了三个归还点。共用计划槽在转换后可归还，专用协议槽按片复用，本地运行参数等连接预算走完且整组结束再归还。[查看同一块的任务与池层级](#proxy-ring-slicing-bridge)

| 沿图核对 | 首轮的第一个发送块 | 尾轮的第一个发送块 |
| --- | --- | --- |
| 选择轮与轮内块 | `gridOffset=0`，本轮 `realChunkSize=524,288`。第七格从元素 3,145,728 起。 | `gridOffset=4,194,304`，本轮 `realChunkSize=512`。同一个第七格从元素 4,197,376 起。 |
| 原语的两个片 | 两片各有 262,144 个 `float`，各登记 1,048,576 B。 | 块尾按 `count` 截到 428 个 `float`。第 0 片登记 1,712 B，第 1 片登记 0 B。 |
| 连接进度与物理槽 | 发送首块走 `0 → 2 → 4`，每片起始槽为 0、2。 | 前一轮在本发送方向共走 24 步。尾块走 `24 → 26 → 28`，同样映射到槽 0、2。 |
| Proxy 与对端如何使用 | 满片在专用槽中连续占 1 MiB 的容量。发端按片长提交，收端以本端缓冲地址预投递。 | 实际送到接收槽的只有 1,712 B。rank 0 读取这一片后沿环归约、转发，最后各 rank 的同一用户区间得到结果。 |

当第 0 片在发端完成，发送 Proxy 的 `done/head` 归还发端空间；当第 0 片在收端被 GPU 消费，接收 Proxy 读到本端 `head` 后归还接收空间。两个时间点各自发生。任一端窗口有空间后可继续该方向的下一次投递。

[查看第 6.1.2 节计划槽和数据槽的再次提交回路](#proxy-next-submission) · [回到第 5.0 节逐层放大图](#diagram-slicing-hierarchy)

<a name="chapter14-transport-paths"></a>

### 10.4 切换传输时，在哪一步换掉缓冲和数据路径

[返回第 10 节开头](#chapter14-end-to-end) · [返回阅读目录](#chapter14-reading-directory)

| 路径 | 哪部分会替换 | GPU 如何获得缓冲并送达结果 |
| --- | --- | --- |
| 普通 NET 专用或共享 | 专用按连接和协议布局。普通跨机 Send/Recv 还可在 Connect 阶段通过 `sharedBuffersInit` 获取 Simple 共享池，运行中 Proxy 为片写 `offsFifo[slot]`。 | 专用用固定槽距，共享用字节偏移。GPU 仍从本端协议缓冲写入或读取；网络直接访问 GPU 显存时，本端协议区可在注册的显存中。 |
| 同机 P2P Transport | 连接创建/映射 GPU 缓冲，本版 Simple 的 Read/Write 模式可把协议区放到发送侧或接收侧；直接用户地址路径还取决于连接标志。 | GPU 从自己的 connector 取得合法地址。在支持的连接路径中直接访问对端内存，数据推进由 GPU 完成。 |
| 同机 SHM Transport | 创建并打开同一份主机共享内存，双方持有各自的 GPU 地址视图。 | GPU 访问映射到同一共享页的协议区，由 GPU 协作推进进度。 |
| CollNet | 机内先按 `headRank` 切分和归约，跨机由 CollNet Proxy 把多片提交给集合网络插件。 | GPU 把数据写到发送池；插件处理后写结果池；GPU 取所在 head 的片，继续机内分发。 |

逐点 Send/Recv 若遇到尚未建立的方向，分组提交可在排程前经预连接线程调用 `ncclTransportP2pSetup(comm, NULL, 1)`，具体选择哪种缓冲仍由该边的 Transport 决定。 [逐点预连接](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/group.cc#L454-L469) · [第 15 章，按四种 Transport 追申请和地址交接](15_%E5%9B%9B%E7%A7%8DTransport%E4%B8%AD%E8%BD%AC%E7%BC%93%E5%86%B2%E5%8C%BA%E4%B8%8EGPU%E6%8E%A5%E6%94%B6.md)

<a name="chapter14-cpu-gpu-slicing"></a>

### 10.5 对照 Host 步数预算和网络后端请求

[返回第 10 节开头](#chapter14-end-to-end) · [返回阅读目录](#chapter14-reading-directory)

切分总图先把 `stepSize`、`chunkSize`、`loopSize`、`realChunkSize`、`sliceSize`、绝对 `step` 与物理 `slot` 放在同一算例中。回到第 5 节可查每个量的公式、变化位置和使用者。 [5.0 一张图 · 从输入推到两轮、48 步和首尾块的协议槽](#diagram-slicing-hierarchy)

切分从应用的 `count × sizeof(T)` 开始。集合通信的 Host 先按 [第 7.2 节的模式图](#diagram-collective-loop-patterns) 取两项计数。`nchunksPerLoop` 参与算轮容量，`nstepsPerLoop` 参与算每条连接方向的步数。Proxy 获取 `nsteps`、`chunkSteps`、`sliceSteps` 等描述来推进槽位。GPU 通过 `funcIndex` 进入对应设备算法，用自己的通道、rank 或 head 坐标计算用户地址，再按协议装填。逐点收发从 Host 切出的每通道地址段出发，Proxy 按段长算预算，GPU 按同一段和 `chunkSize` 取数据。

![CPU、GPU 和网络后端的分层切分图，包含 CPU 的集合通信步数预算与逐点通道分段、GPU 的 Simple LL LL128 装填、Proxy 请求和后端拆分](proxy-data-diagrams/cpu-gpu-protocol-slicing.svg)

<a name="chapter14-host-budget"></a>

#### 10.5.1 Host 怎样给集合与逐点操作安排步数

| CPU 源码位置 | 切的对象与输入 | 结果写到哪里，谁读 |
| --- | --- | --- |
| `computeColl` 集合通信计划 | 把 `info.nBytes` 除以一轮的有效字节容量。初始物理块长 `chunkSize = stepSize × chunkSteps`；`chunkEffectiveSize` 对 LL 取一半，对 LL128 按 `(chunkSize / NCCL_LL128_LINEELEMS) * NCCL_LL128_DATAELEMS` 整数计算。`nLoops = ceil(nBytes / (nChannels × nchunksPerLoop × chunkEffectiveSize))`。 | 把原始用户地址、`count`、通道数和编码后的 `funcIndex` 写到 `ncclWorkElem`，入队时填 `bid`。适用分支填写 `lastChunkSize`，例如 Tree Simple、Tree LL128、CollNet Simple 及 LL 的相关尾轮预算路径。GPU 的 `runRing` 仍按自己的元素坐标计算实际 `offset/nelem`。 规划期间用户数据留在 GPU 的 `sendbuff`，CPU 向设备交付的是地址与工作描述。 |
| `ncclProxySaveColl` 保存方向任务 | 每条需要代理的实际连接引用既有 connector。CPU 用 `nLoops × nstepsPerLoop × chunkSteps` 计算步数，`stepSize × sliceSteps` 给出集合网络接收容量预算。 | `ncclProxyOp` 保存 `channelId/protocol/chunkSize/sliceSteps/chunkSteps/nsteps/nbytes`。合并进运行结构时，`ncclProxyArgs` 保留协议和步宽，`ncclProxySubArgs` 保留对应方向的 `nsteps/nbytes`。 |
| `ncclGroupEnd` 的逐点切分 | `getP2pChunkSize` 对整条消息求通道段长；`sendOffset`/`recvOffset` 在总消息中前进，每段取剩余字节与通道段长的较小值。 | `scheduleSend/Recv` 构造该段自己的 `ncclInfo`，以用户基址加段起点作为地址，`count` 已按字节。`ncclChannelCompute` 写实际通道号。 |
| `ncclProxyComputeP2p` 与 `computeP2pWorkElem` | 按当前通道段大小及该方向的传输回调，计算该段的每次原语上限 `chunkSize`。普通逐点收发固定使用 Simple，步宽为 1。 | 两个输出都保存 `chunkSize`。GPU 读取 `ncclWorkElemP2p.buff/count/chunkSize`，按 `offset` 计算块并用 `nelem` 截短。Proxy 保存时把 `nbytes/chunkSize` 向上整除，至少 1 步。 |

| 同一份 Ring AllReduce 输入 | CPU 每通道每块的物理预算 → 有效预算 | CPU 一轮有效字节 | CPU `nLoops` → 每条有代理连接方向 `nsteps` | `ncclProxyOp.nbytes` 接收容量上限 |
| --- | --- | --- | --- | --- |
| Simple | `2,097,152 B → 2,097,152 B` | 16,777,216 B | `2 → 2 × 6 × 4 = 48` | 1,048,576 B |
| LL | `65,536 B → 32,768 B` | 262,144 B | `65 → 65 × 6 × 1 = 390` | 65,536 B |
| LL128 | `614,400 B → 576,000 B` | 4,608,000 B | `4 → 4 × 6 × 1 = 24` | 614,400 B |

表沿用第 5、7 节的 `4,197,804 × 4 = 16,791,216 B`、两通道、四个 rank 和默认协议缓冲。三行分别假定选中了对应协议。集合通信的 CPU 表给出预算，GPU 还要依据算法、`bid` 和尾轮剩余元素来算地址。逐点示例中 CPU 已经划出通道 5 的 `[1536,2336)` KiB，它的 `ncclWorkElemP2p.buff` 指向 1536 KiB。GPU 仅在这个通道段内迭代，最后以 `offset=768 KiB` 和 `nelem=32 KiB` 交给 Simple 原语。

[集合容量与预算](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1541-L1662) · [运行任务的字段复制](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L615-L655) · [逐点通道划分](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/group.cc#L1132-L1216) · [逐点块大小](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1249-L1289) · [逐点步数](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1326-L1344) · [GPU 逐点循环](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/sendrecv.h#L59-L189)

GPU 在协议槽内如何装填，统一放在 [第 7.1.2 节 Simple、LL、LL128 对照](#chapter14-gpu-protocol-packing)。下面继续跟踪 Proxy 何时取槽、网络后端怎样拆请求。

<a name="chapter14-proxy-request-splitting"></a>

#### 10.5.2 Proxy 如何按协议槽提交，网络后端又切哪一段

[返回第 10 节开头](#chapter14-end-to-end) · [返回阅读目录](#chapter14-reading-directory)

进入本节前可用 [两个共享 NET 子项的逐层放大图](#proxy-two-subs-slicing) 区分用户区间、`sub`、协议控制槽和真实数据位置。下面继续跟踪网络请求内部怎么组织字节。

建连阶段已经分配协议缓冲并注册。先由 Host 发布计划，进度线程领取任务，下面这些条件才用于投递当前协议片。 [发布、唤醒和取任务](#proxy-publication-and-progress) 运行时 `sendProxyProgress` 与 `recvProxyProgress` 先用 `base=roundUp(resources->step, args->chunkSteps)` 衔接历史进度，再按 `args->sliceSteps` 移动 `posted`、`transmitted`、`done` 等计数。这里每一次提交的单位是对应通道方向上的协议片，物理槽在 8 个下标中循环。

| 运行节点 | 源码怎样按片组织地址和长度 | 输出给谁 |
| --- | --- | --- |
| 接收 Proxy 可以预投递 | 用 `(base+posted)%8` 算槽号，专用模式用槽号乘物理槽步长，共享模式计算地址并把池内偏移写入 `offsFifo[slot]`。容量为 `min((resources->buffSizes[p]/NCCL_STEPS)*sliceSteps, sub->nbytes)`。 | `ncclNetIrecv` 取得接收地址、容量、标签和注册句柄。独立于对端 GPU 什么时候写好该片。 |
| 发送 Proxy 等数据就绪 | 用 `(base+transmitted)%8` 算槽号，按专用或共享模式选源地址，实际长度取 `sizesFifo[slot]`，然后按协议检查就绪。 | `ncclNetIsend` 取得已经装填的协议片及实际字节数。请求被接受后清除长度登记并推进 `transmitted`，完成后再回收对应资源。 |
| 内置 InfiniBand 按队列对拆分 | `ncclIbMultiSend` 用 `roundUp(ceil(req->send.size / nqps), 128)` 算每队列对的目标长，随后按请求内剩余长度裁尾。每次前进时更新 `req->send.offset` 以及本端和远端地址。 | 以已经建立 4 个队列对为例，Simple 的 1,712 B 拆为 `512 + 512 + 512 + 176` B，LL 的 3,424 B 为 `896 + 896 + 896 + 736` B，LL128 的 2,048 B 为 `512 × 4` B。这是后端提交的字节区间。 |
| 内置 Socket 可按数据套接字拆分 | 交换实际大小后，有数据套接字时按 `max(64 KiB, ceil(size / nSocks))` 建子任务，最后一段取剩余字节。无子任务则在控制套接字继续推进数据。 | 一个 1 MiB 请求在 4 个数据套接字的配置下可切 4 个 256 KiB 子任务；1,712 B 只生成一个非空子任务。 |
| CollNet 的 Simple 聚合路径 | GPU 先把每个通道的片写入共享池。Proxy 按 `COLLNET_GROUP_NSUBS=8` 对可并入的子任务分组，用共享池基址和 `args->sharedSize[sharedBuffSlot]` 计算组的发送地址、单片间距和总字节数。 | 将 `totalSize / ncclTypeSize(dtype)` 换成元素数，交给 `collNetIallreduce`，接收 GPU 从结果池读自己的片。 |

每种长度只在自己的层次内使用。CPU 规划的有效字节控制预算，GPU 的 `nelem` 控制用户元素，`sizesFifo[slot]` 控制当前实际协议请求，后端子请求的 `offset` 从本次请求起算。网络包或链路帧怎样形成取决于后端和硬件配置。

[发送 Proxy 的步与共享槽](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2411-L2559) · [接收 Proxy 投递](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L3122-L3206) · [InfiniBand 拆分](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L2970-L3040) · [Socket 子任务](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_socket.cc#L1590-L1669) · [CollNet 按组提交](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L1980-L2050)

<a name="chapter14-reference"></a>


<a name="chapter14-audit-results"></a>

### 10.6 本次静态核对结果与适用边界

对照现有核心 SVG（Ring Simple 逐层图、三协议同轴图、逐点通道段图、集合模式、AllReduce 块布局、Tree 三协议、CollNet Simple 和 CPU/GPU 切分总图）的文本标注与函数体复算，原算例的主要数值成立。此次进一步直接重绘核心 SVG；每层标注源码函数、输入结构体字段、计算公式、下一层接收者及必要的数据块条带。主要修订是把宏定义、调用主干、两张任务单字段血缘、原语的运行时长度登记、代理连接筛选与进度状态显式连接，并将 Ring 总放大图移到计算之后。不是为了改数值而改数值。

| 核对项 | 结论与边界 |
| --- | --- |
| Ring Simple 的满轮和尾轮 | 4,194,304 元素/轮、尾轮 3,500 元素；选中块 428 元素，另外一片为 0；48 是一条方向连接的逻辑步，不是物理槽数 |
| LL / LL128 对照 | 390 / 24 步、LL 非清理步 3,424 B、LL128 299,008 B 成立；三列选中尾块并非同一个 chunk，固定相同元素数比较装填另见 7.1.2 |
| 逐点两通道 | 1536 / 800 KiB 的通道段、NET 128 / 64 KiB 原语块、12 / 13 步及尾片 32 KiB 成立；P2P/SHM 的无数据回调路径不能画成网络发送 |
| Tree 三协议 / CollNet | 在明确的 tree.depth / collTree.depth / nNodes / nHeads 假设下，17 / 257 / 117 / 33 步成立；Tree LL128 的候选块缩小不会改变物理槽容量 |
| 其他 Ring 集合 | 参数检查将 AllGather / Broadcast 归一化为 ncclInt8；AllGather / ReduceScatter 的 Host nBytes 再乘 rank 数，分母也含 nchunksPerLoop=nRanks；Simple 主例 24 / 17 步 |
| 槽就绪 | sizesFifo 是长度登记，不是数据完成事件；Simple 还要检查 tail，LL/LL128 依各自标记条件 |
| 适用边界 | 本章为源码静态分析与算术复算；没有在实际 GPU 上采集调优或网络运行 trace。图中选择的算法、协议、通道数、线程数和 base 是明示的算例条件，而不是声称某个硬件必然选中这些值。其余旧图仍是相关章节的辅助图；核心 SVG 已按上述字段重绘；核对了上述核心图的标注和计算，不表示所有图片已逐像素、完整覆盖所有分支或运行时验证。 |


## 字段与源码查阅区

[返回阅读目录](#chapter14-reading-directory)

第 2～4 节是详细的结构体、字段、变量公式和算例，按主题展开。第 9 节按问题列出源码入口。查完可以回到 [第 5.0 节逐层放大图](#diagram-slicing-hierarchy) 或 [第 6.1.2 节 Proxy 提交与复用流程](#proxy-publication-and-progress)。原节号用于原有交叉引用。

## 2. Host 和 GPU 的结构体及成员

[返回阅读目录](#chapter14-reading-directory)

这一节从应用参数开始沿设备任务往下查。`ncclInfo` 保存本次调用，`ncclWorkElem` 接收其工作描述，`ncclWork` 和通道队列负责交付；GPU 最后从已建立的 `ncclConnInfo` 找到协议缓冲。应用指针和协议指针在设备原语里同时被使用。

沿一个任务读源码时，先锁定 **哪个 rank、哪个实际通道、哪个对端、哪个方向、连接索引是多少**。接着用工作项找用户缓冲的起点和数据长度，用连接找协议缓冲与进度。下面的字段按对象列出，数组说明同时指出下标的编号空间。

| 正在查什么 | 从哪里开始 |
| --- | --- |
| 应用参数怎样变成设备任务 | [Host 调用描述](#field-ncclinfo) → [设备工作项](#field-work) |
| GPU 工作项和实际连接怎样对应 | [通道、拓扑和对端](#field-channel) → [协议缓冲、控制字段及原语成员](#field-conn-info) |
| Proxy 怎样找到该片和网卡请求 | [代理计划与进度](#field-proxy) → [传输资源](#field-transport) → [后端请求](#field-network-request) |
| 多个同名变量的单位和起点 | [切分和地址变量索引](#4-切分和地址变量索引) → [Ring 算例](#5-手算一遍-ring-allreduce-和-simple-协议) 或 [逐点算例](#p2p-worked-example) |

<details>
<summary>2.1 应用调用描述 ncclInfo 与派生值</summary>

<a name="field-ncclinfo"></a>

### 2.1 `ncclInfo` 保存一次调用及 Host 的规划输入

[返回字段查阅区](#chapter14-reference) · [返回阅读目录](#chapter14-reading-directory)

入口在 Host 构造 `ncclInfo`。`ArgsCheck` 由输入推导 `nBytes`，某些操作还会改写 `count` 和 `datatype`。集合路径继续在 `computeColl` 规划，逐点路径在分完通道段后另构造一份 `ncclInfo`。同一个字段在不同阶段的值可以不同。

| 成员与类型 | 谁填入、值的单位或范围 | 谁读取、会影响什么 |
| --- | --- | --- |
| `coll: ncclFunc_t` | 接口写入操作枚举，如 `ncclFuncAllReduce`、`ncclFuncSend` | `ncclEnqueueCheck` 据此分派集合或逐点路径，`getPatternInfo` 据此选择要经过哪些边 |
| `opName: const char*` | 接口填写静态名称，如 `"AllReduce"` | 参数检查与日志用它指出出错的调用 |
| `sendbuff: const void*` | 集合入口填写用户输入起始地址 | `computeColl` 复制到 `ncclWorkElem.sendbuff`，作为设备发送、归约的本地输入基址 |
| `recvbuff: void*` | 集合入口填写用户输出起始地址。逐点发送、接收都借该字段装本方向的唯一地址，拆段后值已加通道段起点 | 集合路径复制到 `ncclWorkElem.recvbuff`。逐点路径复制到 `ncclWorkElemP2p.buff`，发送把它当源，接收把它当目的地 |
| `count: size_t` | 入口是应用元素数。AllGather、Broadcast 经 `ArgsCheck` 改成单段字节数，同时改为 `ncclInt8`。逐点分通道后另构造的 `info` 已按本段字节计数 | 写入对应设备工作项的 `count`。例如 AllReduce 的 4,197,804 个 `float` 到 GPU 仍是 4,197,804；逐点示例第二通道填 800 KiB，即 819,200 |
| `datatype: ncclDataType_t` | 应用的类型枚举。复制型集合会改为 `ncclInt8`，逐点工作项也按 `ncclInt8` 构造 | `ncclTypeSize` 用它算元素字节数，集合 `FUNC_INDEX` 用它选设备模板类型，代理中复制到 `dtype` |
| `op: ncclRedOp_t` | 应用公开归约操作或用户归约操作句柄 | `hostToDevRedOp` 展开成设备操作。CollNet 代理按插件支持的操作写 `proxyOp->redOp` |
| `root: int` | 按调用含义为 Broadcast/Reduce 的根、逐点对端 rank。AllReduce 入口填 0 | `getPatternInfo` 和设备算法按操作类型使用，逐点路径复制到 `ncclWorkElemP2p.peer`，代理复制到 `proxyOp.root` |
| `comm: ncclComm_t` | 应用传入该 rank 所属的 Host 通信器句柄 | `computeColl` 通过它取拓扑、线程预算、协议缓冲大小。队列和连接选择也沿这个指针找 |
| `stream: cudaStream_t` | 应用传入的 CUDA 执行流 | `checkSetStream` 记录或检查组内使用的流。单 rank 内置归约的本地复制走 `cudaMemcpyAsync` 时也用它 |
| `chunkSteps: int` | 入口填写每块协议进度预算，例如 AllReduce 为 `ALLREDUCE_CHUNKSTEPS=4` | `computeColl` 仅在 Ring + Simple 沿用入口值，其他集合组合令局部 `chunkSteps=1`。它进入 Host 的块字节数和代理步数计算 |
| `sliceSteps: int` | 入口填写每片协议步宽。Ring AllReduce + Simple 为 2 | 同样由 `computeColl` 按组合选有效值，复制给 `proxyOp.sliceSteps`；代理在成功推进一片时按该步宽加计数 |
| `opFull: ncclDevRedOpFull` | `hostToDevRedOp` 生成。`op` 是设备操作枚举，`scalarArg` 是标量位模式或地址，`scalarArgIsPtr` 指示是否通过地址取值 | `op` 编入 `funcIndex`，其余两个字段复制给设备工作项，用于预乘、后除等归约步骤 |
| `algorithm: int` | `getAlgoInfo` 写入 Ring、Tree、CollNet 的算法编号 | 用于预估开销、确定通信形态、选择 `funcIndex` 以及块长计算分支 |
| `protocol: int` | `getAlgoInfo` 选 Simple、LL、LL128 的协议编号 | 作为 `buffSizes[]` 和 `buffs[]` 的协议下标，写入设备函数索引和代理计划 |
| `pattern: ncclPattern_t` | `getPatternInfo` 根据操作和算法设置，如 Ring AllReduce 用 `ncclPatternRingTwice` | `getLoopInfo` 据此算每轮块数与传递次数。`ncclProxySaveColl` 据此决定给哪条拓扑边登记收发 |
| `nChannels: int` | 调优或聚合规划得出的**本操作**逻辑通道数 | 复制到 `ncclWorkElem.nChannels`，参与 GPU 排址与 Host 每轮覆盖量。例如第 5 节等于 2 |
| `nThreads: int` | `getAlgoInfo` 选定的单工作项线程数，Simple 可加同步用 warp | `computeColl` 除以 32 写 `header.nWarps`。启动时线程块大小取本批所需线程数的上界 |
| `nBytes: size_t` | `ArgsCheck` 由 `count×类型字节数` 算。AllGather、ReduceScatter 额外乘 `nRanks` 表示集合总规模 | 用于算法选择、Host 缩块门槛、`nLoops` 预算。GPU 使用工作项 `count` 决定本地循环边界 |
| `nstepsPerLoop: int` | `getLoopInfo` 填一轮在一条连接方向上的块级动作次数。Ring 为 `nRanks−1`，RingTwice 为 `2*(nRanks−1)`，Tree、CollNet 和 Pipeline 为 1。[模式与适用操作](#diagram-collective-loop-patterns) | `computeColl` 乘 `nLoops` 和 `chunkSteps` 得 `ncclProxyOp.nsteps`。方向任务运行时，`ncclProxySubArgs.nsteps` 保存这个总预算。 |
| `nchunksPerLoop: int` | `getLoopInfo` 填每通道本轮有几个逻辑块位置。Ring、RingTwice 取 `nRanks`，Tree 和 Pipeline 取 1，CollNet 取 `channels[0].collTree.nHeads`。 | Host 将它与 `nChannels`、`chunkEffectiveSize` 相乘得一轮容量，用于算 `nLoops`。AllGather 和 ReduceScatter 的这些位置分布在各 rank 段。 |
| `chunkSize: int` | 逐点路径由 `ncclProxyComputeP2p` 写入，本通道的 GPU 原语一次最多处理多少字节。例如 800 KiB 通道段取 64 KiB | 一份写入 `ncclWorkElemP2p.chunkSize`，GPU 用于裁切 `nelem`；一份写入 `ncclProxyOp.chunkSize`，Host 据此预算步数 |
| `channelId: int` | 逐点 `scheduleSend` / `scheduleRecv` 写入实际通道编号。例如第 2 段映射到通道 5 | `ncclProxyComputeP2p` 复制到 `proxyOp.channelId`。Host 用它定位 `channels[5].workFifo` 与对应对端连接，设备由 `blockIdx.x=5` 取通道 |

[定义](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/info.h#L83-L185) · [设备归约操作及标量结构](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/collectives.h#L51-L64) · [AllReduce 构造参数](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/all_reduce.cc#L42-L61) · [参数单位转换](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/misc/argcheck.cc#L169-L174) · [填充工作项](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1501-L1657) · [逐点分段后的参数](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/group.cc#L365-L432) · [逐点参数计算](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1233-L1289)

</details>

<details>
<summary>2.2 GPU 工作项 ncclWorkElem 与头字段</summary>

<a name="field-work"></a>

### 2.2 `ncclWorkElemHeader` 与 `ncclWorkElem` 的全部成员

[返回字段查阅区](#chapter14-reference) · [返回阅读目录](#chapter14-reading-directory)

普通集合通信把一个 `ncclWorkElem` 分配到一个实际通道。一次操作使用两个通道时，两份工作项可以共享应用地址、元素数与算法选择，各自的 `bid` 决定要处理哪个用户地址区间。

| `ncclWorkElemHeader` 成员 | 赋值 | GPU 如何读 |
| --- | --- | --- |
| `funcIndex: uint16_t` | 集合用 `FUNC_INDEX(coll, opFull.op, datatype, algorithm, protocol)` 编码。特殊单 rank 路径用 `1+datatype`，逐点用 `FUNC_INDEX_P2P=0` | `ncclKernel` 用它选择实例化的设备函数。一次启动里遇到不同编号时可转到设备函数表 |
| `type: ncclWorkElemType` | Host 写 `ncclWorkTypeColl`、`ncclWorkTypeRegColl` 或 `ncclWorkTypeP2p`。队列空闲时为 `ncclWorkTypeUnused` | GPU 用它判断工作记录应解释为哪种数组，兼用于队列槽复用。整个批次结束由 `isLast` 判断 |
| `nWarps: unsigned:5` | 集合是 `info->nThreads/32`。逐点头部预置为最大线程块所需 warp 数，实际逐点组大小另写在 `ncclWorkElemP2p.nWarps` | 集合 `RunWork` 用它限制有效 warp，进入算法乘回 32。逐点启动和分组分别读取两个字段 |
| `isLast: unsigned:1` | `setupLaunch` 给该实际通道本批最后一条记录置位。内联的首项由 Host 在准备参数时设置 | GPU 执行完该条记录后根据它退出本批循环 |

| `ncclWorkElem` 成员 | 赋值 | GPU 如何读 |
| --- | --- | --- |
| `header: ncclWorkElemHeader` | `computeColl` 与 Host 入队设置 | 用上述四个字段描述设备工作项 |
| `regUsed: uint8_t` | `enqueueSegOp` 成功附上注册缓冲的映射指针后置 1 | CollNet 和 Simple 原语通过它判断是否可用 `ncclWorkElemReg` 的对端用户地址 |
| `direct: uint8_t` | `computeColl` 在 CollNet + Simple 中按每通道字节量设置直接写或读标志，阈值为 1 MiB | Simple 原语结合连接标志、方向和 `regUsed` 使用。它表达工作项请求的方向，连接的地址能力另由 `ncclConnInfo.direct` 提供 |
| `redOpArgIsPtr: uint8_t` | 从 `info->opFull.scalarArgIsPtr` 复制 | `ncclRedopPtrDeref` 用它决定是否先解引用 `redOpArg` |
| `sendbuff: const void*` | 复制 `info->sendbuff` | 传给原语作应用输入基址，例如读 `sendbuff+offset` 对应的元素 |
| `recvbuff: void*` | 复制 `info->recvbuff` | 传给原语作应用输出基址，例如归约完成后写 `recvbuff+offset` 对应的元素 |
| `count: size_t` | 复制检查后的 `info->count` | `runRing` 等取为局部 `size`。决定 `gridOffset<size` 的循环边界，并用 `size-offset` 截尾 |
| `lastChunkSize: size_t` | `computeColl` 在适用分支将字节候选值换算为设备类型元素数 | Tree Simple、Tree LL128、CollNet Simple 用它作基准块长。部分 Ring 集合的 LL 用它作尾块长。Ring AllReduce 三种协议都自己算 `realChunkSize` |
| `root: uint32_t` | 复制 `info->root` | Broadcast 选源头，Reduce 选最后写结果的一端 |
| `bid: uint8_t` | `ncclEnqueueCollKernel` 为本次操作的每份通道工作项填逻辑序号 | Ring Simple 按 `bid*nranks+chunk` 定轮内位置。若实际通道 5 领到 `bid=1`，数据仍按逻辑通道 1 的地址公式取 |
| `nChannels: uint8_t` | 复制 `info->nChannels` | 决定一轮分几份。例如两通道、四 rank 的 Ring AllReduce 一轮有八个地址块 |
| `redOpArg: uint64_t` | 来自 `info->opFull.scalarArg` | 需要时先解引用，再给设备原语提供归约标量 |
| `pad: uint64_t` | 为设备集合工作项的布局保留 8 字节 | 记录大小固定，使用 `NCCL_WORK_SIZE/sizeof(ncclWorkElem)` 可以算一条记录能容纳几项。用户数据大小和地址由 `count`、缓冲指针及切分参数表达 |

[工作项定义](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L635-L725) · [Host 写入](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1501-L1657) · [通道与逻辑编号](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2999-L3069) · [设备分派和出队](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/common.h#L528-L630)

</details>

<details>
<summary>2.3 工作记录、队列和特殊工作项</summary>

### 2.3 工作记录、队列与特殊工作项

[返回字段查阅区](#chapter14-reference) · [返回阅读目录](#chapter14-reading-directory)

| 对象及成员 | 类型、来源 | 消费方式 |
| --- | --- | --- |
| `ncclQueueInfo.comm` | `ncclComm_t`，创建队列信息时关联本通信器 | Host 回调从这个句柄找到所属通道与代理状态 |
| `ncclQueueInfo.maxChannels` | `int`，准备 launch 时保存覆盖的实际通道上限 | Host 提交批次用它决定覆盖哪些通道。逐点有工作在实际通道 5 时，启动范围至少覆盖到通道 5 |
| `ncclQueueInfo.ret` | `ncclResult_t`，Host 设置回调写结果 | 同步提交路径在回调后检查错误 |
| `ncclQueueInfo.nRegBuffs` | `int`，准备注册集合项时累计已记录的映射数量 | 图清理路径据此检查是否要归还注册映射 |
| `ncclQueueInfo.elemList` | `ncclQueueElemList*`，可复用的 Host 暂存列表 | `ncclSetupCollKernel` / `ncclSetupP2pKernel` 申请项，`ncclEnqueueHostSetup` 遍历入队 |
| `ncclQueueElem.work` | `ncclWork`，Host 先填写工作参数 | 入队函数取其中的设备项并拷贝到实际通道的工作队列 |
| `ncclQueueElem.proxyOp` | `ncclProxyOp`，与 `work` 同时准备 | 根据实际通道和连接发布代理计划 |
| `ncclQueueElem.buffRegInfo` | `ncclBuffRegInfo`，需要用户缓冲注册时填充 | `enqueueSegOp` 取已映射的对端指针，生成 `ncclWorkElemReg` |
| `ncclBuffRegInfo.sendbuffsBase[]` | `void*[]`，对应本机 rank 的输入映射基址 | 归还映射资源时使用原基址 |
| `ncclBuffRegInfo.recvbuffsBase[]` | `void*[]`，对应本机 rank 的输出映射基址 | 归还映射资源时使用原基址 |
| `ncclBuffRegInfo.sendbuffs[]` | `void*[]`，输入映射基址加应用缓冲相对原分配的偏移 | 例如 `dnInputs[i]=sendbuffs[rankToLocalRank[collTree.down[i]]]` |
| `ncclBuffRegInfo.recvbuffs[]` | `void*[]`，输出映射基址加应用缓冲偏移 | 写给 `dnOutputs[i]` 或 `upOutputs[i]`，这一层下标是对应拓扑邻居位置 |
| `ncclBuffRegInfo.nBuffs` | `int`，成功记录的映射数量 | `enqueueSegOp` 用于判断本项是否附带可用注册缓冲 |
| `ncclWork.header` | `ncclWorkElemHeader`，与首项头部共用记录起点 | Host 与 GPU 在不解析整个数组前看类型、首项函数、是否批末 |
| `ncclWork.elems[]` | `ncclWorkElem[]`，普通集合工作项视图 | GPU 用 `RunWork` 读同条记录中的集合项 |
| `ncclWork.p2pElems[]` | `ncclWorkElemP2p[]`，逐点视图 | 设备读线程组对应的项，偶数槽接收、奇数槽发送 |
| `ncclWork.regElems[]` | `ncclWorkElemReg[]`，带映射指针的集合视图 | `ncclWorkElemReg.elem` 是常规集合项，扩展部分用于直接访问 |
| `ncclWork.pad[]` | `char[NCCL_WORK_SIZE]`，与上述视图共用存储 | 保证一条记录固定 512 字节 |

| `ncclWorkElemP2p` 成员 | 谁填入 | 谁读取 |
| --- | --- | --- |
| `header: ncclWorkElemHeader` | `computeP2pWorkElem` 写 `type=ncclWorkTypeP2p`、`funcIndex=0` 与头部 warp 数 | 设备选择逐点分派，Host 由头部预算组织一条记录 |
| `peer: int32_t` | 从分段后 `info.root` 复制对端 rank。空项由入队时置 -1 | GPU 查 `devPeers[peer]`，本 rank 在配对情况下走本地复制 |
| `buff: void*` | 从分段后 `info.recvbuff` 复制该通道段的用户起点 | `runSend` 作源基址，`runRecv` 作目的基址 |
| `count: size_t` | 从分段后 `info.count` 复制该段字节数 | `runSend` / `runRecv` 循环到此边界 |
| `chunkSize: int` | `computeP2pWorkElem` 从已计算的 `info.chunkSize` 复制 | 给设备每次原语设长度上限，尾片以剩余字节为准 |
| `ngroups: uint8_t` | `enqueueSegOp` 把已占槽范围向上圆整到 2 的幂 | GPU 根据本记录组数和当前 warp 算组号，再取 `p2pElems[group]` |
| `warpStart: uint8_t` | `enqueueSegOp` 写本项起始的 warp 编号 | 设备从块内 `tid` 减去 `warpStart×32`，得到本组局部索引 |
| `nWarps: uint8_t` | `enqueueSegOp` 写这项实际分配的 warp 个数，发送组可多给一个 | GPU 乘 32 控制该项参与的线程数 |
| `subType: ncclWorkElemSubType` | 由 `info.coll` 分成 Send、Recv | `getSegment` 把同方向工作项放对应奇偶槽，设备按槽位派发 |

| `ncclWorkElemReg` 成员 | 来源和读取 |
| --- | --- |
| `elem: ncclWorkElem` | 普通集合项拷贝到扩展记录开头，保留用户地址、逻辑通道、归约参数等 |
| `dnInputs[]: void*[]` | `enqueueSegOp` 按 `collTree.down[i]` 查本地 rank，再取其注册输入地址。直接拉取下方邻居输入时由 Simple 原语消费 |
| `dnOutputs[]: void*[]` | 同一 `down[i]` 对应的注册输出地址，发往下方邻居且走直接写时使用 |
| `upOutputs[]: void*[]` | 按 `collTree.up[i]` 找上方邻居的注册输出地址，直接收集时可读取 |

[Host 暂存结构和生命周期](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/enqueue.h#L110-L248) · [设备工作项布局](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L737-L862) · [GPU 工作项的构造](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2541-L2551) · [段选择和映射地址入队](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2475-L2510) · [线程组与对端地址](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2636-L2746) · [直接路径读取映射指针](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L1490-L1602)

<a name="example-work-record"></a>

#### 用一份工作记录理解 Host 字段为什么存在

沿用第 5 节的四 rank 算例。假设这次集合调度给两份工作项选择了**实际通道 2 和 3**，它们的实际通道号来自 Host 调度，设备工作项的逻辑 `bid` 分别为 0 和 1。取通道 3 的工作项，它带入 `count=4,197,804`、`nChannels=2`、`bid=1`、`header.nWarps=9`。两端用户缓冲地址仍是应用传入的地址。

| 字段 | 这个值告诉读者什么 | 为什么需要单独记录 |
| --- | --- | --- |
| `ncclInfo.count=4197804` | 应用声明有这么多个 `float` | GPU 用它检查元素下标；同一消息的 `nBytes=16791216` 用于 Host 估算传输规模 |
| `channels[3]` 与 `bid=1` | GPU 线程块 3 使用实际通道 3，工作项选择用户数组的逻辑第 1 份 | 通道标识决定连接和队列，任务中的逻辑序号决定用户地址。第 5 节首轮、`chunk=2` 时实际元素起点为 3,145,728 |
| `header.funcIndex` 与 `ncclKernel::FnIndex` | 前者是当前记录真正要求的设备函数，后者是这次已经启动的 kernel 的模板编号 | 二者相等可走该 kernel 对应实现，否则经 `ncclFuncs[funcIndex]` 调到记录所需实现。一批里可有不同设备函数 |
| `ncclWorkElem.header.type` 与 `header.isLast` | `type` 选择按集合、逐点或注册集合布局解释该记录；`isLast=1` 告诉本块执行完此记录就结束本轮读取 | 同一条记录可以打包兼容的多个工作项。队列维护者还用 `type=Unused` 表示该 Host 槽已可复用 |
| `workCount`、`workFifoTail`、`index` | 分别表示本批记录条数、Host 下一条记录序号、GPU 下次取记录的槽 | Host 新开记录时前两个值都加一，复用上一条记录的空项时不增记录条数；GPU 取完一条才把 `index` 移向下一槽 |

例如，此通道当前 `workFifoTail=40`、本批没有记录，Host 取得槽 `40 % 2048=40`，等待其类型成为 `Unused`，清零后写记录。此时 `workCount=1`、`workFifoTail=41`。若本批只此一条，`setupLaunch` 把槽 40 的 `isLast` 置 1。GPU 从 `index=40` 开始，把 `workFifoDev[40]` 复制进自己的 `ncclShmem.work`，然后将 Host 槽标成 `Unused`，把下一槽记为 41。**Host 槽已可复用只表示 GPU 已取到工作描述**，该条通信的数据是否完成，要沿连接控制量与网络请求继续看。通道 0 满足条件时可走 `first` 内联路径，`index` 仍要跨过已由内联描述替代的队列位置。

| 出队相关局部量 | 实际代表什么 |
| --- | --- |
| `getNextOp::opIndex`、`getNextOp::w` | 待写槽的数组下标与该槽地址。`typePtr` 是指向其头部类型字节的等待地址 |
| `setupLaunch::first`、`nelems`、`elem` | 可选的 GDRCopy 路径里，本批首槽、要复制的记录条数、循环当前实际槽。分别取 `(workFifoTail-workCount)%NCCL_MAX_OPS`、`workCount`、`(first+i)%NCCL_MAX_OPS` |
| `workFifoHost`、`workFifoDev` | GPU 手中的两种视图。读记录用后者，将 Host 槽标为空闲用前者 |
| `ncclKernel::first`、`workFifoIx` | 前者是 kernel 参数携带的候选内联工作项，后者是当前块要读的队列槽号 |
| `ncclKernel::turn` | 多线程向共享内存复制通信器、通道时传给下一次复制的起始轮转位置，作用于分摊复制线程 |
| `RunWork::e`、`inc`、`wid` | `e` 是正在执行的项位置；注册记录通过较大的 `inc` 跨过扩展地址区；`wid` 是块内 warp 编号，普通集合只让满足该项 warp 数的线程运行 |

[入队占槽](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L364-L392) · [记录批次与内联](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L456-L558) · [选择实际通道并写逻辑序号](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2999-L3068) · [GPU 取记录及分派](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/common.h#L528-L630) · [记录内工作项遍历](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/common.h#L265-L307)

</details>

<details>
<summary>2.4 通信器、通道、拓扑和对端连接</summary>

<a name="field-channel"></a>

<a name="24-通道拓扑和对端连接"></a>

### 2.4 通信器、通道、拓扑和对端连接

[返回字段查阅区](#chapter14-reference) · [返回阅读目录](#chapter14-reading-directory)

**实际通道 3 的 Ring 后继若是 rank 2**，Host 访问 `comm->channels[3].peers[2].send[0]`。GPU 的线程块 3 先加载通道，再访问 `ncclShmem.channel.devPeers[2].send[0].conn`。这里 3 选通道，2 选对端，`send` 选方向，0 选连接索引。该通道此次如果领到逻辑 `bid=1`，用户地址按逻辑通道 1 排。

| `ncclComm` 中和本章数据路径直接相连的字段 | 赋值或下标 | 如何使用 |
| --- | --- | --- |
| `rank: int` | 初始化传入本通信器 rank，例如 2 | 查自己的拓扑位置，判断逐点通信是否发给自己 |
| `nRanks: int` | 初始化指定参与者总数 | 用来给 `peers/devPeers` 分配空间、计算 Ring 每轮块数和分派单 rank 路径 |
| `node: int` | 拓扑规整时得到本节点编号 | 逐点用所在节点与对端节点的距离计算实际通道基号 |
| `nNodes: int` | 通信器节点总数 | Tree LL128 以它估算块长选择门槛，逐点调度用它做节点环绕 |
| `localRank: int` | 当前 rank 在本机 rank 表的位置 | 索引本机队列和代理池，逐点遍历本地位置 |
| `localRanks: int` | 本节点参与 rank 数 | 给本地进程关联的代理和节点 rank 映射分配容量 |
| `maxLocalRanks: int` | 各节点本地 rank 数的上界 | `ncclChannelComputeBase` 在节点内对齐发送、接收选通道时的位置差 |
| `rankToNode: int*` | 数组下标是通信器 rank，值是节点编号 | `ncclChannelComputeBase` 查 `rankToNode[peer]` |
| `rankToLocalRank: int*` | 数组下标是通信器 rank，值为该 rank 在所在节点内的序号 | 逐点通道映射和 CollNet 注册缓冲索引使用 |
| `localRankToRank: int*` | 下标是本机位置，值是通信器 rank | 找实际同机 rank 的地址信息与代理 |
| `nodeRanks: ncclNodeRanks*` | 下标是节点，项内 `localRanks` 是该节点有效本地 rank 数，`localRankToRank[j]` 给出第 `j` 个通信器 rank | `ncclGroupEnd` 校验候选本地位置后转换成 `sendPeer` / `recvPeer` |
| `channels[MAXCHANNELS]: ncclChannel[]` | 实际通道数组，初始化和拓扑连接写入各项 | `channels[channelId]` 让 Host 找队列、拓扑与连接 |
| `nChannels: int` | 通信器集合可用通道数 | 供 `getAlgoInfo` 及实际通道轮转。本操作的逻辑通道数由 `ncclInfo.nChannels` 给出 |
| `p2pnChannels: int` | `ncclTopoComputeP2pChannels` 求逐点实际通道总数 | 逐点 `channelId` 对它取模，设备初始化也据它考虑要复制的通道范围 |
| `p2pnChannelsPerPeer: int` | 初始化计划的单对端候选通道数 | 逐点的段号对该值取模得到 `channelInc` |
| `p2pChannels[MAXCHANNELS]: int[]` | 初始化构造的偏移表，下标为 `channelInc` | `ncclChannelComputeFromBase` 把表值加到通道基号 |
| `buffSizes[NCCL_NUM_PROTOCOLS]: int[]` | `computeBuffSizes` 按协议下标设置总字节数，同时写到 `hostDevComm.buffSizes[]` | Host 定候选块和代理步数，GPU 用复制后的同一容量计算协议槽。`buffSizes[SIMPLE]=4194304` 时八槽各 524,288 字节 |
| `threadThresholds[][]: ssize_t[][]` | 调优保存按算法、协议区别的线程门槛 | `getAlgoInfo` 比较消息字节数与通道、线程、门槛的乘积，以缩减通道或线程 |
| `maxThreads[][]: int[][]` | 调优保存每算法、协议的线程预算 | `getAlgoInfo` 取作 `nt` 初值 |
| `bandwidths[][][]: float[][][]` | 调优填通信函数、算法、协议对应的估算带宽，单位 GB/s | 估时并判断该组合是否有可用带宽 |
| `latencies[][][]: float[][][]` | 同样三个下标对应的估算延迟，单位微秒 | 估时与带宽一起用于选组合 |
| `peerInfo: ncclPeerInfo*` | 初始化收集各 rank 的端点资料，下标是通信器 rank | 连接建立时用本端与对端的进程、设备、拓扑资料判断传输能力 |
| `topo: ncclTopoSystem*` | 初始化构造硬件拓扑 | 选通道、网络设备、GPU 对等路径及直接访问能力 |
| `connect: int` | 逐点保存阶段有尚未建立的连接就置位 | 成组调度先预连接，然后清标志 |
| `connectSend: uint32_t*` | 每个对端的发送通道位图，位 `c` 表示实际通道 `c` 待连接 | `ncclTransportP2pSetup` 按位建立发送 connector |
| `connectRecv: uint32_t*` | 每个对端的接收通道位图 | 同样按位建立接收 connector |
| `p2pSends: ncclP2Plist**` | 下标是发送对端 rank，链表元素是原始应用消息的 `buff/nbytes` | `ncclGroupEnd` 逐条取出再切通道段 |
| `p2pRecvs: ncclP2Plist**` | 下标是接收对端 rank | 同样取接收调用，按本端输出起点切段 |
| `p2pSendCount: int` | `ncclSaveP2p` 累计待调度发送条数 | `ncclGroupEnd` 每取一条减少，控制是否继续安排 |
| `p2pRecvCount: int` | 累计待调度接收条数 | 与发送计数一起驱动逐点调度 |
| `asyncOps: ncclInfo*` | 成组时暂存集合调用参数 | `ncclSetupAsyncKernels` 将各项串成启动和队列计划 |
| `asyncOpCount: int` | Host 保存的待处理集合调用数 | 控制聚合规划的遍历范围 |
| `asyncTotalSize: size_t` | 聚合时累计的操作字节规模 | 用于估算每通道的负载和聚合策略 |
| `channelSize: ssize_t` | 聚合规划保存的目标通道负载量，字节 | 为各操作决定分配多少通道提供参考 |
| `lastChannel: int` | 普通轮转分配推进的实际通道游标 | `getNextChannel` 用它对 `nChannels` 取模 |
| `asyncAllocMode` | 通道聚合分配模式枚举 | 聚合时选择轮转或按较短队列分配 |
| `enqueueInfo: ncclQueueInfo*` | Host 当前提交队列信息 | `ncclEnqueueHostSetup` 取得待提交项并转换为通道记录 |
| `myParams: cudaLaunchParams*` | 本 rank 的内核启动参数。Host 准备函数写 `func`、`gridDim`、`blockDim` 和执行流 | `ncclLaunchKernel` 取来启动 GPU 内核。`gridDim.x` 覆盖最高使用通道，`blockDim.x` 为该次启动的线程块大小 |
| `userStream: cudaStream_t` | `checkSetStream` 保存用户流 | 发布内核或在内部流与用户流之间安排事件 |
| `userStreamSet: bool` | 记录本组是否已设定用户流，启动重置时清除 | `checkSetStream` 决定首项写入还是检查后续流一致 |
| `usingCudaGraph: int` | 捕获检测阶段记录图模式状态 | 决定由立即 Host 设置还是由图的 Host 节点执行，以及注册路径是否可用 |
| `args: ncclWorkElem` | Host 提交准备时可放入通道 0 的候选内联首项 | 作为 GPU 内核的 `first` 参数，内联有效时 GPU 跳过相应队列加载 |
| `argsptrs[2]: void*[]` | 内核参数值的两个地址，关联设备通信器指针和内联工作项 | CUDA 启动时从它们取得参数 |
| `devComm: ncclDevComm*` | `devCommSetup` 分配后指向设备通信器 | 作为内核参数传进 GPU |
| `hostDevComm: ncclDevComm` | Host 填设备需要的 rank、缓冲与设备通道地址 | `devCommSetup` 把它整体复制到 `devComm` |
| `abortFlag: volatile uint32_t*` | 初始化准备 CPU/GPU 可访问的中止标记 | GPU 等待通信或读工作项时可检查中止 |
| `collOpCount: uint64_t` | 每次集合工作入队时使用并推进的编号 | 写给这次各实际通道的 `proxyOp.opCount`。逐点代理从通道队列位置编号 |
| `opCount: uint64_t` | 提交阶段计数，`ncclProxyStart` 等路径使用 | 调试和提交顺序可读，集合代理分组取专门的 `collOpCount` |
| `collNetSupport: int` | 初始化判断是否支持集合网络 | Host 决定是否考虑 CollNet 算法 |
| `intraHighestTransportType: int` | 初始化得到本机所用的最高传输类型编号 | CUDA 图下注册用户缓冲时用于检查本机连接条件 |
| `proxyState: ncclProxyState` | 本地代理连接、服务与数据推进状态 | `ncclProxyStart` 和连接初始化经它发布任务或找共享资源，成员见第 3 节 |

[通信器字段](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/comm.h#L262-L653) · [设备通信器初始化](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/init.cc#L518-L536) · [复制设备通道](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/init.cc#L633-L663) · [协议缓冲大小](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/init.cc#L1111-L1148) · [聚合与工作项生成](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1909-L2260)

| `ncclChannel` 成员 | 谁准备、值是什么 | 后续用途 |
| --- | --- | --- |
| `ring: ncclRing` | Ring 拓扑建立并在初始化整理 | `runRing` 读取环内次序与前后邻居 |
| `tree: ncclTree` | 树拓扑建立时填父、子和深度 | Tree 设备算法找归约和分发边，Host 参考深度定块 |
| `collTree: ncclDirect` | CollNet 拓扑填写 head 与机内外邻居 | CollNet 算法在每通道内继续按 `headRank` 排地址 |
| `id: int` | `initChannel` 填实际下标，初始未初始化态为 -1 | Host 定位、诊断该通道 |
| `peers: ncclPeer*` | `initChannel` 在 Host 分配 `nRanks+1` 项 | `peers[rank]` 给出该对端两个方向的 connector。额外下标 `nRanks` 供 CollNet 虚拟网络端点 |
| `devPeers: ncclPeer*` | 同数目的设备数组；每条连接就绪后按方向和索引复制 connector | `Primitives` 用 `devPeers[peer].recv[connIndex]` 或 `send[connIndex]` 读设备可用地址 |
| `workFifo: ncclWork*` | `initChannel` 分配 Host 工作环 | Host 用 `workFifoTail%NCCL_MAX_OPS` 定写槽；GPU 读走记录后可清对应 Host 槽的类型 |
| `workCount: int` | 为当前待启动批次入队时累计记录数，启动后重置 | 判定是否可在上一条记录聚合、该通道是否需要占位记录 |
| `totalSize: size_t` | 集合入队时加估算的通道字节量，启动后重置 | 聚合分配找负载较短的实际通道 |
| `workFifoTail: uint64_t` | Host 产生记录时推进的写位置计数 | 取模选槽，逐点路径取 `workFifoTail-1` 关联代理操作编号 |
| `index: uint16_t` | GPU 保留的下一条记录槽号 | 下一次从 `workFifoDev[index]` 读，受 `NCCL_MAX_OPS` 循环约束 |
| `workFifoGdr: ncclWork*` | 启用 GDRCopy 工作队列时的 Host 映射地址 | `setupLaunch` 通过 `gdrMemDesc` 从 Host 记录复制到设备可见队列 |
| `workFifoDev: ncclWork*` | GPU 读工作记录的地址。普通路径与 Host 工作环共享视图 | `ncclKernel` 从这里加载下一条设备工作记录 |
| `gdrMemDesc: void*` | GDRCopy 队列分配返回的映射描述符 | 用于队列拷贝及释放资源 |
| `data[0x80]: int[]` | 联合体尺寸占位 | 维持通道对象固定的结构布局 |

#### 通信器中和工作提交、注册缓冲相连的字段

`ncclComm` 可以同时保存通信身份、启动方式和资源生命周期。下面这些字段影响工作何时进入 GPU、从哪里拿到设备地址，或何时可以销毁本批资源。

| 字段 | 实际代表什么，为什么要保留 |
| --- | --- |
| `bootstrap: void*` | 初始化控制通信的句柄。注册缓冲时用它在本节点交换 CUDA 进程间内存句柄，传输连接也经它交换连接信息 |
| `cudaDev: int` | 当前 rank 使用的 CUDA 设备编号。Host 设置设备或建立设备映射时据此选择哪个 GPU |
| `busId: int64_t` | 当前设备的 PCI 总线标识。拓扑代码用它查 GPU 与网卡、其他 GPU 的路径 |
| `cpuAffinity: cpu_set_t` | 与设备拓扑相关的 CPU 亲和集合。初始化和相关线程可用它选择 CPU 工作范围 |
| `launchMode` | 决定这一 rank 自己发起 kernel，还是使用组内协调启动等模式。组内最后到达的线程可代为提交整组 |
| `groupCudaStream: int` | 配置/运行标志，决定组模式下是否采用内部执行流 |
| `groupStream: cudaStream_t` | 组模式下 NCCL 的内部流。需要时 kernel 在它上面执行 |
| `doneEvent: cudaEvent_t` | 标记上一批 NCCL kernel 在实际执行流中的位置。用户流改变时，用它把新流接到上一批后面 |
| `intDoneEvent: cudaEvent_t` | 用户流和内部流之间的交接事件。提交前内部流等用户先前工作，提交后用户流等内部 NCCL 工作 |
| `checkPointers: bool` | 决定是否走缓冲指针等输入检查。影响发现无效输入的时点 |
| `fatalError: ncclResult_t` | 通信器记录的异步错误状态。与设备可读的中止标记配合，向调用者报告失败 |
| `intraRank / intraRanks: int` | 同进程协调启动范围内的本地位置和参加数量。每个参加者有自己的启动参数槽 |
| `intraBarrier: int*` | 同进程参与者共享的 Host 启动屏障计数数组 |
| `intraPhase: int` | 当前使用的屏障轮次槽。下一次协调可轮换槽，避免把本轮累计值误当成上一轮 |
| `intraParams: cudaLaunchParams*` | 同进程参与者的启动参数表。组模式下最后到达者可遍历这些参数启动多个设备 |
| `intraCudaDevs: int*` | 同进程参与者各自的 CUDA 设备号，与启动参数位置对应 |
| `intraCGMode: int*` | 同进程组共享的协调启动能力/模式状态，启动路径据此选 CUDA 调用 |
| `intraCC: int*` | 同进程组用于判断设备计算能力是否相同的状态，以便决定协调启动模式 |
| `intraThreads: pthread_t*` | 按同进程位置记录各 rank 的 Proxy 服务线程句柄，最终销毁时用来等待这些线程退出 |
| `pfnCuMemGetAddressRange` | 可选的驱动函数指针。注册用户缓冲时用它查询“给定地址属于哪段 CUDA 分配”，得到基址和分配大小 |
| `graphRegister: int` | 是否尝试 CUDA 图下的注册缓冲路径。最终设备项是否附带注册指针还要看 `regUsed` |
| `graphHelperThread: pthread_t` | 图映射清理辅助线程的句柄 |
| `graphHelperResources: ncclGraphHelperResources*` | 待关闭的映射基址、队列计数和线程同步状态 |
| `disableGraphHelper: int` | 选择是否启用映射清理线程的相关控制配置 |
| `lastCudaGraphId / lastSetupNode` | 最近捕获的 CUDA 图标识、最近加入的 Host 设置节点。继续捕获并组织 Host 入队依赖时需要区分图和节点 |
| `nQueueInfoCreated / nQueueInfoDestroyed` | 队列描述生命周期计数。CUDA 图可以保有自己的队列描述，创建与销毁的记录帮助跟踪它们 |
| `driverVersion: int` | CUDA 驱动版本，能力检查用它决定哪些捕获和注册路径可用 |
| `userRedOpCapacity: int` | 用户归约操作表已分配容量 |
| `userRedOpFreeHead: int` | 用户归约操作表的空闲链头 |
| `userRedOps: ncclUserRedOp*` | 用户归约句柄对应的本通信器归约描述表 |

`ncclGraphHelperResources.comm` 是要清理映射的通信器；`threadLock/threadCond` 用于保护并通知清理队列；`threadState` 表示线程运行/停止；`ipcBases[]` 保存要关闭的**映射基址**；`ipcTail`、`ipcHead` 分别数已登记与已拿走的队列位置。`ncclUserRedOp.freeNext` 表示空闲链的下一位置（-1 表示当前项已分配），`datatype` 约束这个用户操作适用的元素类型，`opFull` 则存设备要执行的操作和标量。举例，四 rank 的 `float` 平均值走预乘求和时，设备调用前的描述会带上数值 0.25 的位模式；整数平均值走先求和再除，标量数值为 rank 数 4。

[通信器与关联结构](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/comm.h#L184-L256) · [通信器字段](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/comm.h#L289-L701) · [启动流和事件交接](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L738-L779) · [完成事件](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L938-L953) · [图模式队列生命周期](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L982-L1007) · [归约标量的构造](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L3616-L3680) · [清理队列](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/enqueue.h#L354-L386)

| `cudaLaunchParams` 成员 | Host 来源与启动用途 |
| --- | --- |
| `func: void*` | 准备批次从 `ncclKerns[]` 选入口，同批其他工作项可由设备按 `funcIndex` 转派 |
| `gridDim: dim3` | `.x` 覆盖需要处理的实际通道范围，GPU 用 `blockIdx.x` 取通道 |
| `blockDim: dim3` | `.x` 由该批最大线程需求决定，单项有效线程数再由工作项控制 |
| `args: void**` | 指向参数地址数组，CUDA 启动取设备通信器指针与内联首项 |
| `sharedMem: size_t` | 启动传递的动态共享内存字节数 |
| `stream: cudaStream_t` | 按本批用户流或内部执行流安排，用来提交内核 |

[启动参数结构](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/comm.h#L23-L48) · [计算批次启动参数](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1928-L1958) · [GPU 启动](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L814-L837)

| 设备对象字段 | 赋值和用途 |
| --- | --- |
| `ncclDevComm.rank: int` | 初始化从本 rank 编号复制，设备用于判断对端是否自己或本 rank 的拓扑角色 |
| `ncclDevComm.nRanks: int` | 初始化复制参与者总数，Ring 公式由此得到 `nranks` |
| `ncclDevComm.buffSizes[]: int[]` | Host 按协议复制总字节容量，`Proto::calcBytePerStep` 读取 |
| `ncclDevComm.abortFlag: volatile uint32_t*` | Host 复制中止状态地址，GPU 等待路径据此检查退出 |
| `ncclDevComm.channels: ncclChannel*` | 指向设备分配中的通道数组 |
| `ncclDevCommAndChannels.comm: ncclDevComm` | 设备分配起点处的通信器正文，内核参数指向它 |
| `ncclDevCommAndChannels.channels[MAXCHANNELS]: ncclChannel[]` | 同一分配内紧随通信器的实际通道数组，`blockIdx.x` 选其中一项并载入共享内存 |

[通道分配](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/channel.cc#L66-L111) · [通道与设备通信器定义](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L880-L1018) · [连接镜像](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport.cc#L501-L533) · [准备队列](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L364-L392) · [同步可选队列镜像](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L456-L558)

| 拓扑成员 | 赋值来源、索引与消费 |
| --- | --- |
| `ncclRing.prev: int` | 拓扑构造本通道的前驱 rank，Ring 设备原语从这个对端接收，Host 在同一前驱边上保存接收代理任务 |
| `ncclRing.next: int` | 拓扑构造后继 rank，发送原语和发送代理从这个编号找对端 |
| `ncclRing.userRanks: int*` | `setupChannel` 将环旋转为从本 rank 开始的 Host rank 表。例如环顺序 0→2→1→3，本 rank 为 2 时表为 `[2,1,3,0]` |
| `ncclRing.devUserRanks: int*` | 设备初始化复制同一环序表。AllGather 与 ReduceScatter 可按表下标取得本次应访问的用户 rank 段 |
| `ncclRing.index: int` | `setupChannel` 计算本 rank 相对于 rank 0 的环上序号。上例 rank 2 对应 1，Ring AllReduce 用它选本轮的起发块与归约终块 |
| `ncclTree.depth: int` | 树拓扑计算的深度估计，Host 在 Tree Simple 缩块时用它乘门槛系数 |
| `ncclTree.up: int` | 父 rank，-1 是根。`runTreeSplit` 把它作为上行发送或下行接收连接的对端 |
| `ncclTree.down[]: int[NCCL_MAX_TREE_ARITY]` | 子 rank 列表，-1 终止。下标是本 rank 的子邻居位置 |
| `ncclDirect.depth: int` | CollNet 布置完成后据机内是否有上下邻居取 1 或 2，参与 Host 缩块门槛 |
| `ncclDirect.out: int` | head 的集合网络虚拟对端填 `nRanks`，普通叶端可为 -1。Proxy 通过这个索引找到插件边 |
| `ncclDirect.nHeads: int` | 拓扑选定的每节点 head 数 |
| `ncclDirect.headRank: int` | 若此 rank 是 head，记录它的序号；未分配初始为 -1。例中 head 1 处理本通道范围内的第 2 块 |
| `ncclDirect.shift: int` | 拓扑按节点内位置计算的邻居轮转量。用于机内 scatter/gather 错开访问次序 |
| `ncclDirect.up[]: int[NCCL_MAX_DIRECT_ARITY]` | 本机的上方 head 邻居，数组下标对应拓扑位置，可用于 `upOutputs[]` 等扩展地址索引 |
| `ncclDirect.down[]: int[NCCL_MAX_DIRECT_ARITY]` | 本 head 下方的机内 rank，作为机内原语的接收或发送集合；注册缓冲中同位置对应 `dnInputs[]`、`dnOutputs[]` |

`nHeads` 也进入 `loopSize=nChannels*nHeads*chunkSize`。以第 7 节的 2 个 head、每块 32,768 元素为例，head 0 起点是该通道的块组基址，head 1 再加 32,768 个元素。[拓扑字段定义](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L441-L539) · [环序装入](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/init.cc#L803-L837) · [树连接](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/graph/connect.cc#L512-L598) · [CollNet 拓扑](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/graph/connect.cc#L683-L771) · [GPU 的 head 寻址](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L1080-L1360)

| 连接对象成员 | 赋值、索引与读取 |
| --- | --- |
| `ncclPeer.send[NCCL_MAX_CONNS]: ncclConnector[]` | 向该 rank 发送的连接组。普通 Ring/Tree 用索引 0，逐点用 1，CollNet 虚拟发送用 1 |
| `ncclPeer.recv[NCCL_MAX_CONNS]: ncclConnector[]` | 从该 rank 接收的连接组。普通 Ring/Tree 用 0，逐点用 1，CollNet 虚拟接收用 0 |
| `ncclConnector.connected: int` | `ncclTransportP2pSetup` 完成 connect 后置 1。逐点入队时检查尚未连接的通道 |
| `ncclConnector.proxyConn: ncclProxyConnector` | 建立代理连接时填，Host 从中找到提供资源或推进数据的代理 |
| `ncclConnector.transportComm: ncclTransportComm*` | `selectTransport` 为当前发送或接收方向设置函数表。`SaveProxy` 检查 `proxyProgress` 是否存在 |
| `ncclConnector.transportResources: void*` | connector 一侧保存的传输资源，类型由传输实现解释，如普通网络映射对象或 P2P 资源 |
| `ncclConnector.conn: ncclConnInfo` | 传输 connect 阶段填缓冲、控制地址；随后复制到 `devPeers`，由 GPU 原语消费 |
| `ncclConnector.comm: ncclComm*` | `initChannel` 写回通信器。Host 释放、建立或登记代理任务时可沿它回到相关状态 |
| `ncclProxyConnector.rank: int` | `ncclProxyConnect` 选中的代理 rank，可以因为同机网络中转而与发起 rank 不同 |
| `ncclProxyConnector.localRank: int` | 上述代理在节点内的编号。`ncclLocalOpAppend` 通过它选择 `proxyOps[]` 的对应槽 |
| `ncclProxyConnector.connection: ncclProxyConnection*` | 代理初始化返回连接对象句柄。保存任务后，代理端用它找资源及方向回调 |
| `ncclProxyConnector.comm: ncclComm*` | 与该代理 connector 关联的本地通信器。Host 用它定位 `proxyState.proxyOps` |
| `ncclConnect.data[CONNECT_SIZE]: char[]` | 对端交换用的 128 字节载体。Setup 写本传输的连接信息，随后对端 connect 按其传输格式读取 |

[连接结构](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L369-L422) · [对端数组](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L545-L564) · [选择实现](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport.cc#L99-L146) · [映射到设备](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport.cc#L501-L533) · [代理连接](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L2356-L2420)

</details>

<details>
<summary>2.5 ncclConnInfo、缓冲地址和同步字段</summary>

<a name="field-conn-info"></a>

<a name="25-gpu-连接协议握手和共享内存"></a>

### 2.5 `ncclConnInfo`、控制内存、设备共享内存和 Simple 原语

[返回字段查阅区](#chapter14-reference) · [返回阅读目录](#chapter14-reading-directory)

| `ncclConnInfo` 成员 | 连接阶段给谁赋值 | 每片数据怎么使用 |
| --- | --- | --- |
| `buffs[NCCL_NUM_PROTOCOLS]: char*[]` | 传输 connect 按协议填 GPU 可访问的基址 | 原语取当前协议基址。专用 Simple 槽从这里加物理槽步距，共享路径则加 `offsFifo[slot]` |
| `head: uint64_t*` | connect 指向可用空间进度；同机一般能由收端原语写并由发端原语读 | Simple 发端等 `head+NCCL_STEPS >= step+StepPerSlice`。`step=8`、每片 1 step 时，`head` 到 1 后才能复用第 0 槽。网络连接按第 6 节的本端交接分别发布 |
| `tail: uint64_t*` | connect 指向该方向的写数据就绪进度 | Simple 在等待协议槽的接收路径上检查 `tail >= step+StepPerSlice`。发送者先写数据后发布 `tail` |
| `direct: int` | 连接初始化按能力及模式设定的标志位 | Simple 原语结合当前读写方向、注册工作项和指针可用性决定是否直接访问用户缓冲。CollNet 工作项自己的 `direct` 是另一层选择 |
| `shared: int` | 传输 setup 记录是否共享数据区 | NET connect 据映射设置是否提供 `offsFifo`，设备根据实际偏移指针进入共享地址路径 |
| `ptrExchange: void**` | P2P 连接指向交换用户地址的控制槽 | 直接写接收端公布输出起点，发送端取得并清槽。直接读则由提供方给出可读取的输入或输出基址 |
| `redOpArgExchange: uint64_t*` | P2P 连接指向交换标量的控制内存 | 直接读取对端输入并归约时，原语取对端预乘标量所需的位模式 |
| `sizesFifo: int*` | NET 等方向 connect 把长度数组地址交给 GPU；是否填由传输决定 | GPU 在 `sizesFifo[slot]` 登记请求的**字节数**。NET 发送 Proxy 用 -1 区分没有到达的长度，0 则可表示已登记的空片 |
| `offsFifo: int*` | 用共享缓冲时 connect 把共享偏移数组地址交给 GPU | Proxy 写相对于共享池的字节偏移，GPU 从 `connEltsFifo + offsFifo[slot]/sizeof(T)` 取地址 |
| `step: uint64_t` | 每条设备连接的持久步数；原语构造读旧值 | Simple 按 `SlicePerChunk*StepPerSlice` 对齐，等待/发布角色各推进，析构保存结束值以供下一工作项使用 |
| `llLastCleaning: uint64_t` | 已声明的低延迟清理相关成员 | 在本章核对的 Simple／LL／LL128 原语和 P2P、SHM、NET、CollNet 传输中未发现实际读写。当前 LL 清理比较的是 `sendStep[i]`、`sendConnHead` 与 `NCCL_LL_CLEAN_MASK`，命中时重写本槽剩余行 |

| 控制内存成员 | 值和实际读写位置 |
| --- | --- |
| `ncclSendMem.head: uint64_t` | 连接可复用步数的存储位置。普通 NET 发送侧通常由 Proxy 写给发送 GPU；普通 NET 接收侧由接收 GPU 写给接收 Proxy。同机 P2P/SHM 的两端映射同一个发送侧控制量 |
| `ncclSendMem.ptrExchange: void*` | 接收者或发送者按直接读写角色发布/取得的指针槽。`ncclConnInfo.ptrExchange` 指向该槽 |
| `ncclSendMem.redOpArgExchange[2]: uint64_t[2]` | 直接通信交换归约标量使用的两个存储字，原语在交换阶段读取并清回 |
| `ncclSendMem.offsFifo[NCCL_STEPS]: int[]` | 发送控制结构里声明的偏移存储。普通 NET、CollNet 共享数据路径里接给 GPU 的 `conn.offsFifo` 实际指向本地方向的 `recvMem->offsFifo`，共享槽的位置看后者 |
| `ncclRecvMem.tail: uint64_t` | 数据生产进度的存储位置。普通 NET 发端由 GPU 发布，本地收端由 Proxy 发布；传输可把设备端指针切到同步映射 |
| `ncclRecvMem.sizesFifo[NCCL_STEPS]: int[]` | 每个循环槽登记的请求字节数。正规 NET 发送按 `base+transmitted` 对 8 取模来读 |
| `ncclRecvMem.offsFifo[NCCL_STEPS]: int[]` | 共享数据池的地址索引。普通 NET Proxy 先填同槽的字节偏移，再推进允许使用此槽的进度 |
| `ncclRecvMem.flush: int` | 已声明的 GDRCopy 可见性字段。此 NET／CollNet 回调按后端完成结果与配置读 `resources->gdcFlush`，或等待后端 `Iflush`，再发布 `tail` |
| `ncclSendMem.pad1/pad2/pad3`、`ncclRecvMem.pad1/pad4` | `char[]`，做缓存线和控制内存布局保留。通信通过上面的实际字段交接 |

| GPU 共享内存成员 | 赋值和读法 |
| --- | --- |
| `ncclShmemData.comm: ncclDevComm` | `ncclKernel` 把设备通信器内容载入共享内存，供线程块内算法读取 |
| `ncclShmemData.channel: ncclChannel` | 按 `blockIdx.x` 加载实际通道副本，原语查其中的 `devPeers` |
| `ncclShmemData.work: ncclWork` | 当前工作记录，来自 `first` 或 `workFifoDev` |
| `ncclShmemData.groups[NCCL_MAX_GROUPS]: ncclShmemGroup[]` | Simple 原语的组内工作区，下标为原语的组号 |
| `ncclShmemData.ll128warp[][]: uint64_t[][]` | LL128 的 warp 装填临时缓冲，第一维是当前线程块的 warp，第二维以 64 位字计。它与 `groups[]` 共用存储 |
| `ncclShmemData.redOpArgs[]: uint64_t[]` | 阶段需要的归约标量，下标和输入地址列表对应 |
| `ncclShmemData.pad: uint64_t` | 使 `work` 保持 16 字节对齐 |
| `ncclShmemGroup.recvConns[]: ncclConnInfo*[]` | 接收等待线程按原语邻居列表位置存入。`setDataPtrs` 和结束时的进度写回取对应项 |
| `ncclShmemGroup.sendConns[]: ncclConnInfo*[]` | 发送方向的连接指针，按发送邻居列表位置存入并读取 |
| `ncclShmemGroup.srcs[]: void*[]` | `genericOp` 为本片准备的源地址。用户输入参与时占首项，其他项来自接收连接 |
| `ncclShmemGroup.dsts[]: void*[]` | 本片目标地址。存在用户输出时占首项，其他项是发送连接地址 |
| `ncclShmemGroup.totalSendSize[]: int[]` | scatter/gather 路径按片累计发送量。发送发布线程据其是否为正，决定是否需要系统内存栅栏 |

| Simple 特化的 `Primitives` 成员 | 初值与用途 |
| --- | --- |
| `tid: const int` | 构造时传入的线程组内编号。算法划出多个组时会先减去组首线程号 |
| `nthreads: int` | 构造函数传入该原语参与线程数，决定角色排布与同步范围 |
| `nworkers: int` | 通常等于 `nthreads`；有足够多线程且可能发送时留一 warp 给同步角色，使搬运线程数少 32 |
| `stepSize: const int` | 协议缓冲字节数除以 8 和 `sizeof(T)` 得出的**每物理槽元素数**，用于按 `T*` 前移 |
| `fan: Fan` | 构造函数扫描收发 peer 列表得到 `nrecv()`、`nsend()`，决定原语读几路、写几路 |
| `index: int` | 按角色将线程序号映射为邻居列表下标。同一个 peer 可以在拓扑列表的第 0 个位置，而它的全局 rank 是 2 |
| `flags: int` | 构造时分配等待、发布、输入、输出角色，加载连接时追加共享偏移、长度登记、直接读写标记 |
| `group: int` | 从构造参数低 16 位取，索引 `ncclShmem.groups[]`。高位的连接索引由构造函数另行解出 |
| `step: uint64_t` | 当前线程角色维护的绝对步。`waitPeer` / `postPeer` 分别推进该角色，最终发布或保存到持久连接 |
| `connOffsFifoPtr: int*` | 有共享偏移时从 `conn->offsFifo` 取得，按 `step%8` 查某片偏移 |
| `userBuff: T*` | 输入、输出角色从 `setDataPtrs` 得到用户缓冲基址 |
| `connEltsFifo: T*` | 与 `userBuff` 共用存储的连接角色指针，从 `conn->buffs[SIMPLE]` 得到 |
| `connSizesFifoPtr: volatile int*` | 发送等待角色在有长度通知时从 `conn->sizesFifo` 取得，登记该片发送字节数 |
| `directBuff: T*` | 与 `connSizesFifoPtr` 共用存储的直接地址，按直接通信模式从映射指针或交换槽取得 |
| `connStepPtr: volatile uint64_t*` | 接收等待取 `tail`、发送等待取 `head`、接收发布写 `head`、发送发布写 `tail` |
| `connStepCache: uint64_t` | 等待角色缓存的上一次看到的进度；等待条件不满足时重新读 `*connStepPtr` |

[连接和控制块定义](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L314-L363) · [控制块字段](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/comm.h#L92-L182) · [NET 设备指针映射](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L870-L971) · [共享内存对象](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/common.h#L319-L389) · [Simple 成员](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L56-L161) · [原语角色、指针和回写](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L1007-L1358) · [直接通信交换](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L1460-L1602)

#### GPU 等待、发布与搬运是不同的线程角色

`RoleWaitSend` 的职责是确认**可以写**，需要时写长度并给组内搬运线程准备目的指针。`RolePostSend` 的职责是在组内搬运和同步之后确认**已经写好**，再发布 `tail`。接收方向对应的是 `RoleWaitRecv` 等待 `tail`，`RolePostRecv` 写 `head` 归还空间。`RoleInput`、`RoleOutput` 分别负责把本片的用户源或目的指针写进共享地址表，其他搬运线程再按照表来读写。这个分工解释了为何 `nthreads`（参与整个原语）与 `nworkers`（参与数据搬运）可以不同。

| 标记 | 条件满足时改变什么 |
| --- | --- |
| `OffsFifoEnabled` | 用 `offsFifo[slot]` 给出的共享池位置算地址 |
| `SizesFifoEnabled` | 发送等待角色登记字节数。普通 NET 发送据此读取请求长度 |
| `DirectRead / DirectWrite` | 允许当前原语走对应的直接用户地址路径。是否跳过某些等待要看本次调用是否读写用户输入/输出 |
| `Aborted` | 通信等待检测到中止后记下状态，使后续检查知道已中止 |
| `ThreadsSynced` | 记录当前原语是否执行过组内同步，析构时据此补上必要同步 |

例：一个有本地输入、两路接收、并写本地输出的原语，`srcs[0]` 放本地输入、`srcs[1..2]` 放两条接收连接，`dsts[0]` 放本地输出。`index=0` 对等待线程表示邻居列表第一项，而有本地输入时它对应的接收地址在 `srcs[1]`。这样读 `srcs[i]` 时先看当前原语是否带本地源。`genericOp` 中的 `SrcBuf/DstBuf` 选择使用输入、输出还是未使用的数组，`Recv/Send` 选择是否包含接收或发送，`postOp` 控制这一阶段是否执行归约后处理。

[角色分组](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L1244-L1314) · [指针表的填充](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L318-L388) · [选源、选目标与同步](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L537-L698) · [原语退出](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L1344-L1358)

<a name="example-slot-controls"></a>

#### 用第 5 节的 1,712 字节尾片区分四种控制信息

尾片取用户数组的元素 `[4197376,4197804)`，共 428 个 `float`。当前方向的 GPU `step=24`，`StepPerSlice=2`，所以该片使用协议槽 0，从专用 Simple 缓冲起点写 `1,712` 字节。这个片的控制量各有职责：

| 看见的值 | 它在告诉另一方什么 | 少了它会缺哪条信息 |
| --- | --- | --- |
| `conn.buffs[NCCL_PROTO_SIMPLE]` | Simple 协议缓冲从哪个地址开始。专用模式加上 `slot×524288` 字节得到槽起点 | 仅有槽号无法找到实际缓冲 |
| `*conn.head=24`（例） | 较早的空间已消费到这个位置。发送者据 `head+8 >= 24+2` 判断当前片有空间 | 仅有 `tail` 能知道曾写到哪里，不能判断旧空间能否重新写 |
| `sizesFifo[0]=1712` | 此槽这一片准备提交的字节数，GPU 等到空间后先登记 | 物理槽的容量是上限，代理需要实际请求长度才能只发送 1,712 字节 |
| `*conn.tail=26` | GPU 已完成此前数据的发布。代理检查 `tail > 24` 后才消费槽 0 的长度和数据 | 长度登记早于搬运完成，单看 `sizesFifo[0]` 无法知道数据是否已经可用 |
| `offsFifo[slot]` | 若改用网络共享池，告诉 GPU 该片在池中的**字节偏移** | 共享池的空间由代理分配，不能仅用槽号乘专用槽大小推出地址 |
| `conn.step` | 结束本任务时保存在设备连接里的累计进度，下一个原语组从它继续 | 循环槽每八步重复，只有持久 step 能把多轮和多任务的进度衔接起来 |

`conn.head` 和 `conn.tail` 是**地址**，`*conn.head` 和 `*conn.tail` 才是两端共享的数值。在同机连接中，两端可映射到同一份控制内存；普通 NET 中，发送 GPU 与本地发送代理、接收 GPU 与本地接收代理，各有一套控制内存。`connStepPtr` 只是某个线程在自己的角色下选中的那个控制地址。`connStepCache` 是它刚才读取的值，等待未满足时再读。

尾片的第二片没有有效元素，但 `sizesFifo[2]=0` 是一个**已登记的空片**，它还要走协议进度。`sizesFifo[2]=-1` 则表示该槽没有给发送代理登记本次长度。应用数据可以全是零，长度也仍由本片的元素个数决定。[空片及等待、发布](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L318-L425) · [片循环](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L577-L698) · [发送长度消费](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2543-L2649)

</details>

## 3. Proxy 和后端的结构体及成员

[返回阅读目录](#chapter14-reading-directory)

Proxy 先通过 Setup / Connect 建立方向资源、映射和后端句柄。等到应用提交，`ncclProxyOp` 才关联这些资源，运行时展开为 `ncclProxyArgs` / `ncclProxySubArgs`。后端请求又晚一步创建，因为源地址、目的地址及本片长度要先确定。按申请顺序找缓冲可直接跳到 [第 10.1 节](#chapter14-connect-first)。

<details>
<summary>3.1 Proxy 计划、运行项和连接进度</summary>

<a name="field-proxy"></a>

### 3.1 `ncclProxyOp`、`ncclProxyArgs` 与 `ncclProxySubArgs`

[返回字段查阅区](#chapter14-reference) · [返回阅读目录](#chapter14-reading-directory)

`ncclProxyOp` 是准备发布的一条计划。转成运行状态后，`ncclProxyArgs` 保存公共参数和回调，`subs[i]` 记录第 `i` 条连接方向自己的步数、请求和资源。在两个字段同名时，先确认你看的是**一组任务**还是**组里的单个连接**。例如 `args->done=2` 意味两条子任务结束，`sub->done=2` 意味某一条连接已完成两个协议 step。

先用 [第 6.1.1 节从计划槽到 `subs[]`](#proxy-count-and-subs) 将一次逻辑操作、一条任务和一次协议片推进定位到三个层级，再按下表查类型和读写位置。

| `ncclProxyOp` 成员 | 写入及单位 | 谁读取 |
| --- | --- | --- |
| `connection: ncclProxyConnection*` | `ncclLocalOpAppend` 从所选 connector 的 `proxyConn.connection` 写入 | 运行态子任务取自身的传输资源，组取该连接的回调、追加指针 |
| `channelId: int` | 集合入队/逐点调度得到的实际通道号 | 保存任务时先找 `comm->channels[channelId]`，共享池分区也用它定位 |
| `nsteps: int` | 集合由 `nstepsPerLoop*nLoops*chunkSteps` 计算，逐点为至少一步的 `ceil(nbytes/chunkSize)` | `sub->nsteps` 是此连接方向的相对步数终点 |
| `nbytes: ssize_t` | 集合为 `stepSize*sliceSteps` 的物理片容量，逐点为整个通道段字节数 | `sub->nbytes` 参与 NET 接收容量限制。NET 发送的实际字节数另从 `sizesFifo` 读 |
| `root: int` | 复制 `info.root`，集合含根/默认根参数，逐点为对端 rank | 集合选根相关边时使用，转给 `sub->peer` 时保持该语义 |
| `next: int` | `ncclLocalOpAppend` 用任务池索引串链，-1 为尾 | Host 发布待处理链，代理按索引取各计划。它是池内索引 |
| `opCount: uint64_t` | 集合取 `comm->collOpCount`，逐点取 `channel->workFifoTail-1` | 共享连接追加任务时与已有组的编号比较，以便维持操作关系 |
| `sliceSteps: int` | Host 填每次收发推进的协议步数 | 某个协议片提交、完成、通知或消费时，相应阶段的计数按此加 |
| `chunkSteps: int` | Host 填块步宽 | 连接历史进度用它对齐，集合预算也乘它 |
| `chunkSize: int` | 集合 `computeColl` 计算的块字节数，逐点为本通道微块字节数 | CollNet 用作子项固定打包步距，逐点计算 `nsteps` |
| `dtype: ncclDataType_t` | 复制 `info.datatype` | CollNet 插件换算字节和元素并执行归约，公共参数一致性检查也读取 |
| `redOp: ncclRedOp_t` | 集合网络按插件操作设置。普通集合计划填 `ncclNumOps`，逐点计划先清零 | CollNet 将它传给插件。普通集合入队也用 `ncclNumOps` 判断工作项布局分支 |
| `pattern: ncclPattern_t` | 从集合形态复制或设为 `ncclPatternSend` / `ncclPatternRecv` | Host 据此选择真实边、对端和连接方向 |
| `protocol: uint8_t` | 复制集合调优结果，逐点固定 Simple | 代理据此取协议缓冲、判断就绪规则及数据字节上限 |
| `pad: uint16_t` | 布局字段 | 保持计划尺寸 64 字节 |

| `ncclProxyArgs` 成员 | 写入和用途 |
| --- | --- |
| `subs[NCCL_PROXY_MAX_SUBS]: ncclProxySubArgs[]` | `ncclProxyOpToArgs` 按 `subIndex` 填各连接方向的计划。普通 NET 接收可以把同一后端接收通信对象的项移到一起 |
| `progress: proxyProgressFunc_t` | 取首个连接的 `tcomm->proxyProgress`。活动代理线程以此调用具体传输的发送或接收推进函数 |
| `nsubs: int` | 填每项后为 `subIndex+1`，是有效子项的数量 |
| `done: int` | 首项初始化为 0。普通 NET 每当一个子任务结束就加 1，等于 `nsubs` 后整组结束 |
| `opCount: uint64_t` | 复制首项操作编号。共享连接后续计划按它匹配同组 |
| `sliceSteps: int` | 从首项复制，合并后检查一致。所有子项用同一片步宽推进 |
| `chunkSteps: int` | 从首项复制，合并后检查一致。每项用自己的旧连接进度向上对齐 |
| `chunkSize: int` | 从首项复制。CollNet 以此确定子项共享地址的间距和插件批量 |
| `dtype: ncclDataType_t` | 从首项复制，合并检查。CollNet 插件用相应元素类型 |
| `redOp: ncclRedOp_t` | 从首项复制，合并检查。CollNet 统一做该归约运算 |
| `pattern: ncclPattern_t` | 本组首项的通信形态，留给运行态记录和代理性能标记。实际推进函数在 `progress` 中，它从这条连接的 `tcomm->proxyProgress` 取 |
| `protocol: uint8_t` | 从首项复制，合并检查。回调据它查缓冲与就绪条件 |
| `state: int` | `ncclProxyOpToArgs` 设 `ncclProxyOpReady`，回调启动后转 `Progress`，完成设 `None`，供活动任务链回收 |
| `sharedBuff[NCCL_STEPS]: char*[]` | CollNet 按共享槽记打包缓冲起点。同一槽各子项在它之后放置 |
| `sharedSize[NCCL_STEPS]: int[]` | CollNet 按共享槽记每个子项预留的字节数；插件处理数量以它乘组内子项数得到 |
| `idle: int` | 回调进入先标空闲，有任何实际推进就清为 0，代理主循环据此判断是否有进展 |
| `next: ncclProxyArgs*` | 指向活动链的下一组 |
| `nextPeer: ncclProxyArgs*` | 同一代理追加位置之后等待的下一组。上一组结束后接替它 |
| `proxyAppendPtr: ncclProxyArgs**` | 指向该连接或共享资源槽保存的追加尾项。追加和回收时更新 |

| `ncclProxySubArgs` 成员 | 写入和用途 |
| --- | --- |
| `connection: ncclProxyConnection*` | 复制计划连接。回调通过 `sub->connection->transportResources` 找这一方向的协议缓冲、网络通信对象和历史进度 |
| `channelId: int` | 复制实际通道号，NET 共享池用它选通道分区 |
| `nsteps: int` | 需推进的总 step，作为相对计数的结束边界 |
| `nbytes: ssize_t` | 从计划复制。逐点是通道总字节数，集合一般是一片容量，接收用它设本次可接收上限 |
| `peer: int` | 从计划 `root` 复制。逐点是对端 rank；网络匹配 tag 还取传输资源里的本端或远端 rank |
| `groupSize: int` | 普通 NET 接收按相同 `netRecvComm`、`maxRecvs` 分组成相邻子项，记录这一组长度 |
| `base: uint64_t` | 从 `ROUNDUP(resources->step,args->chunkSteps)` 得出的任务绝对起点 |
| `posted: uint64_t` | 相对进度。发送表示已安排 GPU 可生产，接收表示已交给网络后端接收的范围 |
| `received: uint64_t` | 接收方向已见网络完成的相对进度。CollNet 发送回调也用此字段跟踪 GPU 生产并就绪的片 |
| `flushed: uint64_t` | CollNet 接收侧可见性处理完毕的相对进度 |
| `transmitted: uint64_t` | NET 发送侧已被 `Isend` 接受的范围；接收侧已向设备发布的数据范围。这个字段是由当前回调的方向解释的 |
| `done: uint64_t` | 已允许回收的相对进度。发送侧经网络完成，接收侧经 GPU `head` 消费确认。普通 NET 等于 `nsteps` 才完成该项 |
| `end: uint64_t` | 结构中有声明，NET／CollNet 主推进回调未用它作终点。判断这一方向是否做完，看 `sub->done == sub->nsteps`。本次绝对结束位置是 `sub->base + sub->nsteps` |
| `requests[NCCL_STEPS]: void*[]` | 每片或每批异步网络请求句柄。普通 NET 发送按绝对步槽存；成组接收时使用组首项的相对步槽并在收包、可见性阶段复用 |
| `profilingEvents[NCCL_STEPS]: void*[]` | 启用分析时，`ncclProfilingRecord` 按相对 `step%8` 存事件指针，后续阶段写时间戳，结束清空。用它可以看一片在哪个阶段耗时；真正传给后端来检查完成的是 `requests[]` |

若 `resources->step=13`、`chunkSteps=4`，本次 `base=16`。假设相对 `transmitted=4`，则 NET 发送下一数据槽是 `(16+4)%8=4`，绝对数据步为 20。若 `args->done=1`，意思是本组已经结束了一条连接方向，与编号 20 或槽 4 是独立的量。[代理结构定义](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/proxy.h#L59-L300) · [计划转运行态](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L611-L657) · [合并和追加](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L705-L755) · [NET 发送推进](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2411-L2710) · [NET 接收推进](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2976-L3513) · [CollNet 方向进度](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L1846-L2517)

<a name="example-proxy-progress"></a>

#### 用一片数据理解 Proxy 的相对进度和绝对槽号

设当前任务对齐后 `base=4`，采用两步一片的 Simple，下一片从绝对 step 4 开始。为便于观察，下面只跟踪两端各一个非共享的普通网络子任务，且两端当前任务的 `base` 都取 4。发送、接收各有自己的 `sub` 和计数。

| 事件 | 本端相对计数 | 交接中哪个值真正变化 |
| --- | --- | --- |
| 发送代理为本片推进出可处理范围 | 发 `posted: 0 → 2` | 对专用模式，`posted` 是代理允许进入下阶段的上界；GPU 仍根据本端 `head` 判断槽是否可写 |
| 接收代理预贴接收缓冲 | 收 `posted: 0 → 2` | 数据写入绝对槽 `(base+posted旧值)%8=4`。组首项的接收请求却存 `requests[posted旧值%8]=requests[0]` |
| GPU 写完本片，发送代理拿到网络请求 | 发 `transmitted: 0 → 2` | GPU 发布 `tail=6`；`Isend` 返回非空句柄后存 `sendSub.requests[4]`，并清 `sizesFifo[4]=-1` |
| 接收网络请求完成 | 收 `received: 0 → 2` | `Test` 取组首项的 `requests[0]`，随后可按配置处理 GPU 可见性 |
| 接收缓冲可交给 GPU | 收 `transmitted: 0 → 2` | 推进接收侧 `tail=base+transmitted=6` |
| GPU 已读并完成本片 | 收 `done: 0 → 2` | GPU 发布接收侧 `head=6`，代理读到后才回收范围 |
| 发送请求完成 | 发 `done: 0 → 2` | 发送代理等 `Test` 成功后发布发送侧的 `head=6`；这一端的完成和接收端 GPU 消费分开观察 |

这个例子里两个 `requests[]` 里的槽号分别是 **4 和 0**，而两端的协议数据槽号同为 4。原因是普通 NET 发送用绝对槽索引自己的请求，成组接收用组首项的相对步定位同一个批请求。`groupSize` 告诉回调要扫描几个共享同一 `netRecvComm` 的连续子项；`subCount` 是这次组内实际提交了几个还没结束的子项。举例一个组有两个子项，若第一项已到 `nsteps`、第二项仍可贴接收，`groupSize=2`，这次 `subCount` 可为 1。若待提交项的在途窗口已满，代码可跳过整组重试。

`args->state=ncclProxyOpReady` 表示还需初始化相对计数和起点；`ncclProxyOpProgress` 表示已进入推进；`ncclProxyOpNone` 表示整组完成可移除。`idle` 则仅回答“这一次回调有没有做成一步”，即使 `idle=1` 也可能有网络请求尚在等待。[发送计数和绝对槽](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2411-L2710) · [接收分组、相对请求槽和发布](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2976-L3513)

</details>

<details>
<summary>3.2 Proxy 连接、发布队列和共享资源</summary>

<a name="32-从代理连接找到协议缓冲和网络请求"></a>

### 3.2 代理连接、发布队列和共享资源

[返回字段查阅区](#chapter14-reference) · [返回阅读目录](#chapter14-reading-directory)

先看 [池的所有者、分配与回收图](#proxy-pool-lifetimes)，再用下表核对字段。如果在 `freeOps[peer]` 看到 `peer`，按计划池槽号解释为本机提交者；网络对端位于连接资源中。

| 对象成员 | 写入、编号空间与消费 |
| --- | --- |
| `ncclProxyConnection.send: int` | 代理连接初始化记录方向，发送与接收选择对应的 `tcomm` |
| `ncclProxyConnection.transport: int` | 记录 P2P、SHM、NET 或 CollNet 的传输编号，选传输函数表 |
| `ncclProxyConnection.shared: int` | 传输 setup 设置是否使用共享资源，供 `ProxyAppend` 决定是否尝试合并同操作项 |
| `ncclProxyConnection.localRank: int` | 连接关联的本机 rank 索引，可用于共享资源分区 |
| `ncclProxyConnection.sock: ncclSocket*` | 代理服务控制连接，设置、连接等消息使用它 |
| `ncclProxyConnection.tcomm: ncclTransportComm*` | 对应该方向的初始化和数据推进回调表 |
| `ncclProxyConnection.proxyAppend: ncclProxyArgs*` | 连接私有的追加末项存储 |
| `ncclProxyConnection.proxyAppendPtr: ncclProxyArgs**` | 追加位置的地址，可指向私有末项或传输设置的共享末项 |
| `ncclProxyConnection.transportResources: void*` | 代理侧 setup 得到发送或接收资源。运行时按传输类型转换，比如 NET `sendResources` |
| `ncclProxyOps.pool: ncclProxyOpsPool*` | Host 对该代理计划池的映射 |
| `ncclProxyOps.count: int` | Host 给一个目标代理暂存的计划条数。提前发布时减掉已发前缀，正常 `ncclProxyStart` 发布余下链后清零 |
| `ncclProxyOps.freeOp: int` | Host 可取的空闲计划槽索引 |
| `ncclProxyOps.nextOps: int` | Host 尚待发布链的首槽索引 |
| `ncclProxyOps.nextOpsEnd: int` | Host 尚待发布链的末槽索引 |
| `ncclProxyOpsPool.ops[]: ncclProxyOp[]` | Host 填计划、代理取计划的共享数组，索引是计划槽号 |
| `ncclProxyOpsPool.nextOps: volatile int` | 共享已发布链的首项。`ncclProxyPost` 负责入链 |
| `ncclProxyOpsPool.nextOpsEnd: volatile int` | 共享已发布链末项，追加时更新 |
| `ncclProxyOpsPool.freeOps[]: volatile int[]` | 按本机提交者 rank 分配的空闲槽链头 |
| `ncclProxyOpsPool.mutex: pthread_mutex_t` | 同步发布与等待队列 |
| `ncclProxyOpsPool.cond: pthread_cond_t` | 已发布链从空变为非空时 `ncclProxyPost` 发信号；进度线程可在这里等待 |
| `ncclProxyState.thread: pthread_t` | `ncclProxyCreate` 启动的服务线程句柄。处理 Setup、Connect 等控制消息 |
| `ncclProxyState.listenSock: ncclSocket*` | 服务线程接收其他本机 rank 控制连接的监听对象 |
| `ncclProxyState.stop: int` | 停止服务线程的标志，服务处理循环检查 |
| `ncclProxyState.peerAddresses: ncclSocketAddress*` | 下标为通信器 rank。`ncclProxyConnect` 从 `peerAddresses[rank]` 找负责代理的网络地址 |
| `ncclProxyState.peerSocks: ncclSocket*` | 下标为本地代理 rank。连接到同一台机器上的同一代理时复用此控制 socket |
| `ncclProxyState.proxyOps: ncclProxyOps*` | 按本机代理编号保存本地对计划池的映射、暂存链和空闲链 |
| `ncclProxyState.sharedDevMems: void**` | 缓存从其他代理取得的共享设备内存映射，本地视图按相应本机索引保存 |
| `ncclProxyState.progressState: ncclProxyProgressState` | 运行的数据推进状态。服务线程准备资源，数据线程用活动链推进任务 |
| `ncclProxyProgressState.opsPool: ncclProxyOpsPool*` | 数据推进线程消费的已发布共享计划池 |
| `ncclProxyProgressState.opsPoolShmSuffix[6]: char[]` | 本机进程映射代理计划池所用的共享内存名后缀，提交者据此打开同一份计划队列。数据槽在连接资源自己的映射里 |
| `ncclProxyProgressState.thread: pthread_t` | 建连检查到 `proxyProgress` 后按需创建的数据推进线程，回收代理时用它同步结束 |
| `ncclProxyProgressState.stop: bool` | 结束数据推进的标志 |
| `ncclProxyProgressState.localPeers: ncclProxyPeer**` | 按本机 rank 索引的共享资源指针数组，每项保存两方向的共享数据区 |
| `ncclProxyProgressState.netComms[]: ncclSharedNetComms*[]` | 首层下标为网络设备，再按对端/代理和实际通道找可共享的方向对象 |
| `ncclProxyProgressState.collNet: ncclProxySharedCollNet` | 集合网络共享数据区和可复用连接资源 |
| `ncclProxyProgressState.active: ncclProxyArgs*` | 目前在推进的运行组链头 |
| `ncclProxyProgressState.pool: ncclProxyArgs*` | 运行态任务节点的空闲链，已完成的组归还到这里 |
| `ncclProxyProgressState.pools: ncclProxyPool*` | 管理成批分配的运行态节点池，销毁代理时释放 |
| `ncclProxyProgressState.nextOps: int` | 拉取已发布计划后，下一待处理的计划槽索引 |
| `ncclProxyPeer.send: ncclProxySharedP2p` | 向该连接方向提供发送共享数据区和追加位置 |
| `ncclProxyPeer.recv: ncclProxySharedP2p` | 为接收方向维护独立的共享数据区和追加位置 |
| `ncclProxySharedP2p.refcount: int` | 使用这一共享缓冲的连接数，释放时减计数，最后一个引用负责回收 |
| `ncclProxySharedP2p.size: int` | 共享数据区总字节数，由通道数、共享窗和槽大小确定 |
| `ncclProxySharedP2p.cudaBuff: char*` | 使用 GPU 共享缓冲时的基址 |
| `ncclProxySharedP2p.hostBuff: char*` | 使用主机共享缓冲时的基址 |
| `ncclProxySharedP2p.ipc: cudaIpcMemHandle_t` | 跨进程打开共享 CUDA 数据区的句柄 |
| `ncclProxySharedP2p.proxyAppend[]: ncclProxyArgs*[]` | 单方向的待推进代理组追加末项，实际通道号为下标 |
| `ncclSharedNetComms.sendComm[]: void*[]` | 按实际通道共享的后端发送对象 |
| `ncclSharedNetComms.recvComm[]: void*[]` | 按实际通道共享的后端接收对象，合并接收组还比较该对象的地址 |
| `ncclSharedNetComms.sendRefCount[]: int[]` | 同通道发送对象的引用数 |
| `ncclSharedNetComms.recvRefCount[]: int[]` | 同通道接收对象的引用数 |
| `ncclProxySharedCollNet.size: int` | 集合网络共享协议区总字节数 |
| `ncclProxySharedCollNet.cudaBuff: char*` | GPU 视图可用的集合网络数据缓冲基址 |
| `ncclProxySharedCollNet.hostBuff: char*` | 选择主机内存路径时的集合网络缓冲基址 |
| `ncclProxySharedCollNet.proxyAppend[]: ncclProxyArgs*[]` | 按网络设备及方向选队列追加位置 |
| `ncclProxySharedCollNet.resources: void*` | 集合网络的私有共享连接资源，传输中解释为 `sharedResources` |

一条普通 NET 发送任务由 `ncclLocalOpAppend` 暂存于对应池的 `ops[opIndex]`。暂存链触及 `MAX_OPS_PER_PEER` 可以提前发布完整前缀，`ncclProxyStart` 在正常提交点发布余下链。两路均调用 `ncclProxyPost`，由已创建的数据推进线程取计划、形成 `args->subs[]`。 [发布和唤醒流程](#proxy-publication-and-progress)任务池索引、工作记录槽、协议槽分别用于计划、GPU 工作描述、实际协议数据。[代理池定义](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/proxy.h#L330-L621) · [Host 写计划](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L884-L991) · [发布](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1954-L1979) · [共享池分配](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1102-L1198)

#### 代理收到的控制消息和数据推进有何关系

Host 可以向代理发一条 **Setup / Connect** 控制请求，让它分配缓冲或建立后端连接；已经建好的连接则通过 `ncclProxyOp` 发布数据任务。两者都经过 Proxy，但用的是两套状态。即使某条同机 P2P 连接用过 `proxySetup` 分配协议内存，传输表里的 `proxyProgress` 仍可为空，实际数据由 GPU 直接推进。

| 声明或字段 | 它的值决定什么 |
| --- | --- |
| `ncclProxyLocalPeer.sock`、`localRank` | 控制端点及其本机身份。服务线程通过 socket 收请求，连接建立时保存本机编号 |
| `ncclProxyLocalPeer.asyncOps` | 该本机端点仍待处理的一个控制操作 |
| `ncclProxyAsyncOp.type` | 当前消息是 Setup 还是 Connect。回调完成后清 0，表示该控制操作已处理 |
| `ncclProxyAsyncOp.connection` | 指向要建立哪条代理连接的对象 |
| `reqSize / respSize` | 输入参数区和返回结果区各需要多少字节 |
| `reqBuff / respBuff` | 具体控制参数内存。传输回调按自己的结构解释，例如 NET setup 请求提供设备编号和共享缓冲标志 |
| `ncclProxyConnectionPool.pools / banks / offset` | 分批存放代理连接对象的数组、已建分区个数、当前分区内的分配位置。对象地址在控制消息完成前后都能被后续数据任务沿用 |
| `ncclProxyConnectionPool.ops` | 连接池中声明的异步控制操作指针；控制循环实际经 `peer->asyncOps` 取当前待处理请求 |
| `ncclProxyPool.elems[] / next` | 数据推进用的运行态 `ncclProxyArgs` 对象数组，以及所分配内存块的链。它对应活动任务本身；Host 计划另存在 `ncclProxyOpsPool.ops[]` |

例：普通网络发送 setup 时，控制消息里的 `reqBuff` 带 `netDev`、`channelId` 等，代理回调用它填发送资源。之后同一连接上反复排队多个传输任务，每项只要关联该 `connection`，就能得到已建好的 `netSendComm`、注册句柄和缓冲地址。是否采用共享模式的问题也在建连阶段决定，执行数据时用资源中的 `shared` 选择寻址方式。

[连接与异步控制结构](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L2078-L2154) · [控制请求读取和重试](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L2851-L2930) · [运行态任务节点池](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L96-L177) · [传输 setup 参数复制](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1374-L1388) · [同机 P2P 回调配置](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/p2p.cc#L1017-L1022)

</details>

<details>
<summary>3.3 普通 NET 映射及发送、接收资源</summary>

<a name="field-transport"></a>

### 3.3 传输选择、普通 NET 映射与发送接收资源

[返回字段查阅区](#chapter14-reference) · [返回阅读目录](#chapter14-reading-directory)

| 对象字段 | 类型、来源与消费者 |
| --- | --- |
| `ncclTransport.name[4]` | `const char[4]`，声明传输标识，日志可读 |
| `ncclTransport.canConnect` | 函数指针，传入拓扑和两端端点，返回此实现能否承载当前边 |
| `ncclTransport.send` | `ncclTransportComm`，此传输的发送函数表 |
| `ncclTransport.recv` | `ncclTransportComm`，此传输的接收函数表 |
| `ncclTransportComm.setup` | 准备本端资源与需发给对端的 `ncclConnect` |
| `ncclTransportComm.connect` | 取得对端资料并完成连接地址映射，填 `connector.conn` |
| `ncclTransportComm.free` | 回收本方向 connector 的资源 |
| `ncclTransportComm.proxySharedInit` | 初始化代理侧的共享资源 |
| `ncclTransportComm.proxySetup` | 服务线程处理设置请求，如分配缓冲或创建监听对象 |
| `ncclTransportComm.proxyConnect` | 服务线程建立或完成代理的后端连接，并返回连接结果 |
| `ncclTransportComm.proxyFree` | 回收代理侧资源 |
| `ncclTransportComm.proxyProgress` | CPU 数据推进回调。`SaveProxy` 只有看到此回调才发布该方向的数据任务 |
| `ncclPeerInfo.rank: int` | 端点的通信器 rank，与 `peers[]` 的索引语义一致 |
| `ncclPeerInfo.cudaDev: int` | 端点的 CUDA 设备号，设备互访或设置设备用 |
| `ncclPeerInfo.netDev: int` | 端点公布的本地网络设备选择信息，供网络拓扑和代理建立路径参考 |
| `ncclPeerInfo.gdrSupport: int` | 初始化得到的直接网卡访问 GPU 能力，供网络数据缓冲方案参考 |
| `ncclPeerInfo.hostHash: uint64_t` | 比较两端是否位于同一主机 |
| `ncclPeerInfo.pidHash: uint64_t` | 同机时用于区分进程，P2P 映射据此选本进程指针或跨进程句柄 |
| `ncclPeerInfo.shmDev: dev_t` | 主机共享内存设备标识，SHM 可用性检查会比较 |
| `ncclPeerInfo.busId: int64_t` | 设备总线标识，拓扑函数以此定位 GPU |
| `ncclPeerInfo.comm: ncclComm*` | 与端点关联的 Host 通信器指针，同进程相关路径可用 |
| `ncclPeerInfo.cudaCompCap: int` | 设备计算能力编码，用于拓扑和能力条件 |

普通 NET 的 `connectMap` 允许同一片协议内存在 GPU 视图和后端视图中各有适合的地址。`offsets` 编码含内存区编号、已使用标记及低位字节偏移。设某个区的两端视图分别为 `A_gpu` 与 `A_cpu`，协议区域低位偏移 4096，内核得到 `A_gpu+4096`，代理得到 `A_cpu+4096`，两者访问同一协议区域。

| 普通 NET 映射成员 | 写入或读取 |
| --- | --- |
| `connectMap.sameProcess: int` | 代理建图时按进程身份决定是否需要建立跨进程映射 |
| `connectMap.shared: int` | 表示此连接用共享池，影响区域编号与 `offsFifo` 指针赋值 |
| `connectMap.cudaDev: int` | 固定内存所在或构建映射时关联的 CUDA 设备 |
| `connectMap.mems[NCCL_NET_MAP_MEMS]: connectMapMem[]` | 区域表，按宏解出的内存区编号取地址 |
| `connectMap.offsets.sendMem: uint32_t` | 记录发送控制块的内存区与偏移 |
| `connectMap.offsets.recvMem: uint32_t` | 记录接收控制块的内存区与偏移 |
| `connectMap.offsets.buffs[]: uint32_t[]` | 按协议记录该协议数据区的位置。共享分配的单片偏移再由 `offsFifo` 提供 |
| `connectMapMem.gpuPtr: char*` | 供 GPU 的区域基址，设备 connector 从此构建协议地址 |
| `connectMapMem.cpuPtr: char*` | 供代理和后端的区域基址，GDR 时可以表示交给网卡的 GPU 地址 |
| `connectMapMem.size: int` | 该区分配或映射字节数，用于后续子区排列和释放 |
| `connectMapMem.shmPath[PATH_MAX]` | 跨进程主机映射路径，`char[]` |
| `connectMapMem.ipc: cudaIpcMemHandle_t` | 与 `shmPath` 共用存储的 CUDA 跨进程内存句柄，按区域类型解释 |

| 普通 NET `sendResources` / `recvResources` 成员 | 写入及每次取用 |
| --- | --- |
| `map: connectMap` | connect 阶段建立的控制与数据区地址表 |
| `netSendComm: void*` | 发送 connect 获得的后端通信对象，传给 `ncclNetIsend`、发送资源注销 |
| `netListenComm: void*` | 接收 setup 获得的网络监听对象，connect 时用于接受对端连接 |
| `netRecvComm: void*` | accept 返回的接收通信对象，接收提交与可见性处理传入 |
| `sendMem: ncclSendMem*` | 代理视图的发送控制块地址，可读取或发布 `head` |
| `recvMem: ncclRecvMem*` | 代理视图的接收控制块，提供 `tail/sizesFifo/offsFifo` |
| `rank: int` | 从 setup 请求复制的本端任务 rank。发送时作为后端 tag |
| `localRank: int` | 本机 rank 索引。共享数据区按此找到所属本机资源 |
| `remoteRank: int` | 连接对端的通信器 rank。接收请求使用它作 tag，与发送端 `rank` 匹配 |
| `proxyRank: int` | 接收连接请求给出的发送侧代理 rank，接收端共享后端对象时用它作实际网络对端索引 |
| `netDev: int` | 选中的后端网络设备号，监听、连接和共享资源池取用 |
| `useGdr: int` | 拓扑和后端配置决定此方向是否采用 GPU 直达的数据缓冲，接收还据此判断是否需要可见性处理 |
| `maxRecvs: int` | 后端属性返回的接收批量上限。接收回调按此与 `netRecvComm` 划组 |
| `gdcSync: uint64_t*` | 启用相应 GDRCopy 同步映射时的代理地址，代替普通发端 `head` 或收端 `tail` 的发布位置 |
| `gdcFlush: uint64_t*` | 接收可用的 GDRCopy 读取地址。启用时读它做可见性处理，否则按分支走后端 `Iflush` |
| `gdrDesc: void*` | 持有同步或可见性映射的资源描述，退出时释放 |
| `shared: int` | setup 复制是否采用共享数据池，回调据其选择 `localBuff+offset` 或 `localBuff+slot*stepSize` |
| `channelId: int` | setup 的实际通道号，用于共享网络通信对象和数据区组织 |
| `connIndex: int` | setup 记录的收发组内部连接索引，用于区分同一通道同一 peer 的不同 connector |
| `buffers[NCCL_NUM_PROTOCOLS]: char*[]` | 代理获得的各协议基址，用于注册及在释放时对应注销 |
| `buffSizes[NCCL_NUM_PROTOCOLS]: int[]` | 每协议总字节量，推进回调用 `/NCCL_STEPS` 得到专用物理槽步距 |
| `mhandles[NCCL_NUM_PROTOCOLS]: void*[]` | `ncclNetRegMr` 返回的注册句柄，实际网络请求带上它访问缓冲 |
| `step: uint64_t` | 本方向与任务跨界的历史进度。普通 NET 以 `base+nsteps` 更新到任务结束处 |
| `llLastCleaning: uint64_t` | 发送和接收资源各声明一个 LL 清理相关字段，NET 推进回调不读取或更新它。发端扫的是行内标记，清理轮由设备根据 `sendStep` 或 `sendConnHead` 判断 |

`setupReq` 是服务消息的参数载体，含上表的 `rank`、`localRank`、`remoteRank`、`shared`、`netDev`、`useGdr`、`channelId`、`connIndex`，均为 `int`。发送、接收 setup 把它们复制到各自的资源，接着再取得运行时通信对象、地址与注册句柄。[端点与传输函数表](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/transport.h#L67-L257) · [偏移解码](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L62-L116) · [NET 资源定义](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L122-L385) · [代理 setup 参数](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L449-L482) · [发送 setup](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1374-L1389) · [接收 setup](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1454-L1472) · [注册发送区](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1676-L1763) · [注册接收区](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1970-L2041)

<a name="example-address-views"></a>

#### 看同一块缓冲的三种地址计算

1. **应用偏移**。调用者可能从 CUDA 分配的中间开始传。例如 `baseAddr=0x10000000`、`info.sendbuff=0x10000100`，则 `sendBuffOffset=256` 字节。其他进程打开同一分配的 CUDA 进程间内存句柄后，自己的 `sendbuffsBase[peerLocalRank]` 可能是 `0x70000000`，故实际对应应用输入的 `sendbuffs[peerLocalRank]=0x70000100`。关闭映射传原基址 `0x70000000`。
2. **协议区的映射偏移**。普通 NET 的 `connectMap.offsets.buffs[p]` 可为 `0x60001000`。第 30～31 位选区域 1，即专用设备内存，已使用位为 1，掩码 `0x1fffffff` 取出低位字节偏移 `0x1000`，即 4,096。GPU 视图为 `mems[1].gpuPtr+4096`，代理给后端的视图为 `mems[1].cpuPtr+4096`。到这里才确定整个协议缓冲的起始地址。
3. **某片在协议缓冲中的位置**。对于上一步得到的专用 Simple 缓冲，槽 4 再前进 `4×524288=2097152` 字节。若该连接用共享池，具体片位置通过 `offsFifo[4]` 决定，不能从 `map.offsets.buffs[p]` 一步得到。共享区域的编码可只给区域基址，代理另发每槽的动态字节偏移。

| 名字 | 它解决哪种地址问题 |
| --- | --- |
| `ncclBuffRegHandle.sendBuffIpc`、`recvBuffIpc` | 让其他进程可以打开对应的整块 CUDA 分配 |
| `ncclBuffRegHandle.sendBuffOffset`、`recvBuffOffset` | 说明应用传入的子缓冲位于整块分配的第几个字节 |
| `ncclWorkElem.regUsed` | 表示当前记录附带可供直接访问的已注册用户地址 |
| `ncclWorkElem.direct` 与 `ncclConnInfo.direct` | 前者表达此工作项希望的方式，后者记录这条连接可用的直接能力。`loadRecvConn` / `loadSendConn` 合并这些条件后决定原语角色 |
| `ptrExchange` | 通知对端原语此时应访问的用户缓冲指针。直接写时接收者公布可写输出，发送者取得后以段内偏移寻址 |
| `useGdr`、`mhandle` | `useGdr` 选择网卡是否按 CUDA 地址访问协议内存；`mhandle` 是传给网络后端的注册句柄。普通 NET 的 CUDA 协议缓冲路径也要准备协议槽并经 CPU Proxy 提交请求 |

这里的应用映射示例用于 CUDA 图下交换用户缓冲的 CollNet 路径。若两个进程对同一分配的映射基址不同，保留应用的字节偏移才能得到同一用户子区间。P2P 或 SHM 也可以按自身连接规则取得协议缓冲。对等互访、跨进程映射、网卡直达是三种不同的地址取得过程。[用户地址的基址与偏移交换](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1703-L1847) · [直接原语的分支](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L1007-L1149) · [直接地址交换](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L1460-L1602) · [NET 映射编码](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L22-L116)

</details>

<details>
<summary>3.4 同机 P2P、SHM 与 CollNet 私有资源</summary>

### 3.4 同机 P2P、SHM 与 CollNet 私有资源

[返回字段查阅区](#chapter14-reference) · [返回阅读目录](#chapter14-reading-directory)

P2P 的数据路径完成后，两端 GPU 各有地址视图。如果两边用协议槽，写模式的实际物理区在接收侧，Simple 读模式可在发送侧。SHM 使用由接收方向创建的主机共享区，两个 GPU 用各自的映射地址读写。

| P2P 成员 | 含义、写入与方向 |
| --- | --- |
| `ncclP2pBuff.directPtr: void*` | `p2pProxySetup` 分配 GPU 缓冲得到的地址，同进程映射可直接使用 |
| `ncclP2pBuff.devIpc: cudaIpcMemHandle_t` | 为同一分配取得的跨进程 CUDA 句柄，对端跨进程时打开 |
| `p2pConnectInfo.rank: int` | 当前传输分配的拥有者 rank，可能等于本端或拓扑选出的中转 rank |
| `p2pConnectInfo.read: int` | P2P 协议内存放置选择；Simple 读模式使用发端协议缓冲 |
| `p2pConnectInfo.p2pBuff: ncclP2pBuff` | 随连接资料交换的分配描述，connect 端据此映射 |
| `p2pSendResources.devMem: ncclSendMem*` | 发送控制结构的本端视图，读模式时 Simple 区紧跟在此控制块后 |
| `p2pRecvResources.devMem: ncclRecvMem*` | 接收控制结构的本端视图，写模式时协议区从此控制块后开始 |
| `p2pSendResources.sendMemIpc` 和 `p2pRecvResources.sendMemIpc` | `void*`，发送侧控制分配的跨进程打开记录。前者来自发送 setup，后者来自接收 connect |
| `p2pSendResources.recvMemIpc` 和 `p2pRecvResources.recvMemIpc` | `void*`，接收侧控制分配的跨进程打开记录。前者来自发送 connect，后者来自接收 setup |

| SHM 成员 | 含义、写入与方向 |
| --- | --- |
| `shmConnectInfo.shmName[7]: char[]` | 本端创建共享对象后的短名，对端据此打开同一个对象 |
| `shmConnectInfo.shmSize: int` | 发送侧一般是 `sizeof(ncclSendMem)`；接收侧是 `sizeof(ncclRecvMem)+各协议容量` |
| `shmSendResources.shmSize: int` | 发送 setup 记录本端发送控制分配的字节数 |
| `shmSendResources.remShmSize: int` | 发送 connect 从接收方描述取得接收分配总字节数，用于打开与释放对端映射 |
| `shmSendResources.hostMem: ncclSendMem*` | 本端发送分配的 CPU 映射，用于初始化和释放 |
| `shmSendResources.devHostMem: ncclSendMem*` | 上述发送控制块的 GPU 视图，发送连接从其 `head` 判断已消费空间 |
| `shmSendResources.remHostMem: ncclRecvMem*` | 对端共享接收区在本进程 CPU 的基址 |
| `shmSendResources.devRemHostMem: ncclRecvMem*` | 对端接收共享区的 GPU 基址。发送原语写入它后面的协议数据缓冲，推进其中的 `tail` |
| `shmRecvResources.shmSize: int` | 接收 setup 计算本端接收控制块加协议数据区合计字节数 |
| `shmRecvResources.remShmSize: int` | 由发送方公布的共享分配字节数，用于打开和释放对端控制内存 |
| `shmRecvResources.hostMem: ncclRecvMem*` | 本地接收区 CPU 映射 |
| `shmRecvResources.devHostMem: ncclRecvMem*` | 本地接收区 GPU 映射。原语从控制块后的协议槽读数据，检查控制块中的 `tail` |
| `shmRecvResources.remHostMem: ncclSendMem*` | 发送控制块在本进程的 CPU 映射 |
| `shmRecvResources.devRemHostMem: ncclSendMem*` | 发送控制块在本 GPU 的地址，接收者读完协议槽后写它的 `head` |

| CollNet 对象或字段 | 含义与消费者 |
| --- | --- |
| `collNetRecvConnectInfo.rank / nranks` | 连接资料结构中声明的编号字段。本版实际调用插件 connect 使用 `collNetConnectArgs.rank`、`nranks`，并从 `collNetRecvConnectInfo` 取各端 `collNetHandle` |
| `collNetRecvConnectInfo.collNetHandle` | 插件监听出来的连接句柄，连接阶段汇总并交给后端 |
| `collNetSendConnectInfo.mhandles[]` | 按协议传递接收端已注册的句柄，发送侧用它提交目标地址 |
| `collNetSendConnectInfo.reqFifo` | 接收资源内 `reqFifo[][]` 的地址，发送代理用来找到接收目标 |
| `collNetConnectArgs.rank / nranks / connectInfos` | 提交给代理的插件 rank、插件规模和连接资料数组地址 |
| `setupReq.netDev / useGdr` | CollNet setup 给代理的两个选择值，确定设备与直接访问缓冲路径 |
| `connectMap.shared / mems[] / offsets` | 与 NET 同类的共享标志、区域数组、区内地址编码；`offsets` 的 `sendMem`、`recvMem`、`buffs[]` 分别定位两个控制块和各协议区域 |
| `connectMapMem.gpuPtr / cpuPtr / size` | CollNet 区域在 GPU、代理的视图基址及字节容积 |
| `sendResources.map / recvResources.map` | 各方向对应的地址映射表 |
| `sendResources.collNetComm / recvResources.collNetComm` | 后端插件通信对象。发送提交 `Iallreduce`，接收侧用它安排可见性等操作 |
| `sendResources.sendMem / recvResources.sendMem` | 本方向的发送控制块视图，映射空间回收进度 `head` |
| `sendResources.recvMem / recvResources.recvMem` | 本方向的接收控制块视图，映射 `tail`、片长和偏移 |
| `sendResources.rank / recvResources.rank` | 两个资源结构都声明该字段。本版调用插件 connect 用 `collNetConnectArgs.rank` 并存入 `resources.collNetRank`，插件团队中的编号从该参数追 |
| `sendResources.nranks / recvResources.nranks` | 两个资源结构都声明该字段。实际团队规模由 `collNetConnectArgs.nranks` 传给 `sharedConnect` / `collNetConnect` |
| `sendResources.netDev / recvResources.netDev` | setup 保存网络设备号，供连接池调用和释放 |
| `sendResources.useGdr / recvResources.useGdr` | GDR 路径开关，决定共享区位置及接收可见性处理 |
| `sendResources.gdcSync / recvResources.gdcSync` | 可选的进度发布映射，发端用于 `head`，收端用于 `tail` |
| `recvResources.gdcFlush` | 可选的接收可见性读取地址 |
| `sendResources.gdrDesc / recvResources.gdrDesc` | GDRCopy 映射描述符，用于释放 |
| `sendResources.sendMhandles[]` | 发送区注册句柄 |
| `sendResources.recvMhandles[]` | 自接收侧交换来的目标区域注册句柄 |
| `recvResources.mhandles[]` | 接收侧登记的协议区注册句柄，供交换和接收可见性使用 |
| `sendResources.step / recvResources.step` | 两方向各自的持久步，任务启动时据 `base+nsteps` 预留结束位置 |
| `sendResources.reqFifo` | 指向接收资源拥有的组通知数组 |
| `recvResources.reqFifo[COLLNET_MAX_GROUPS][NCCL_STEPS]` | 第一维是插件打包的子任务组，第二维是协议循环槽。由接收方向拥有、两侧代理协作 |
| `sendResources.collNetRank / recvResources.collNetRank` | 连接阶段从 `args->rank` 保留插件内部 rank |
| `reqSlot.recvBuff: volatile void*` | 接收 Proxy 发布插件结果目的地址，发送 Proxy 提交时读取。该请求完成后由发送 Proxy 清为 nullptr，接收 Proxy 观察此变化 |
| `reqSlot.size: volatile int` | 发送 Proxy 填每子项预留字节数，接收 Proxy 以组内子项个数乘它定处理大小 |
| `sharedResources.collNetListenComms[]` | `void*[]`，按网络设备复用监听对象 |
| `sharedResources.collNetComms[]` | `void*[]`，同下标保存已建立的插件通信对象 |
| `sharedResources.commRefCount[]` | `int[]`，连接使用计数，退出时控制何时释放共享通信对象 |

举例，两个 CollNet 子项各预留 131,072 字节且合进同一组。第 0 项从共享槽基址开始，第 1 项从基址加 131,072 开始。`reqSlot.size` 填 131,072，插件请求处理两项合计 262,144 字节，按 `float` 计为 65,536 个元素。GPU 原语自己的 `nelem` 则按各自用户区间裁尾。[P2P 资源定义与映射](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/p2p.cc#L21-L88) · [P2P 地址连接](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/p2p.cc#L733-L855) · [SHM 字段](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/shm.cc#L14-L86) · [SHM 分配和映射](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/shm.cc#L187-L449) · [CollNet 资源定义](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L165-L369) · [建立连接和共享状态](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L596-L609) · [共享插件对象](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L875-L926) · [发送打包](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L1931-L2090) · [接收发布](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L2318-L2517)

</details>

<details>
<summary>3.5 InfiniBand 匹配、请求和队列对</summary>

<a name="field-network-request"></a>

### 3.5 内置 InfiniBand 的匹配记录、请求和队列对

[返回字段查阅区](#chapter14-reference) · [返回阅读目录](#chapter14-reading-directory)

读网络后端时，先认清三种不同的内存地址。`ncclIbRequest.send.data` 是本次发送的本地数据起点，`ncclIbSendFifo.addr` 是接收端希望写入的远端数据起点，`ncclIbRemFifo.addr` 是发送端**控制记录数组**的远端地址。接收端先把目标数据描述写到对方控制数组，发送端取得描述后，才写入真正的数据。

| `ncclIbRequest` 成员 | 谁填入、读出和单位 |
| --- | --- |
| `verbs: ncclIbVerbs*` | 分配请求时关联后端状态，`ncclIbTest` 用它找到完成队列和请求池 |
| `type: int` | 发送、接收、可见性处理或空闲类型，决定完成项的解释 |
| `events: int` | 发送/接收请求初始化为队列对数，完成事件每到一个就减 1，归零才完成当前请求 |
| `addr: ncclSocketAddress*` | 指向对端控制 socket 的地址信息，用于请求定位与出错日志 |
| `nreqs: int` | 同一批包含几项，发送取对端发布的项数，接收用提交的数组长度 |
| `send.size: int` | 该发送请求总有效字节数，从代理 `Isend` 参数写入；它受对端公布的接收容量约束 |
| `send.data: void*` | 本地请求首地址，发送工作请求的本地散布聚集项从这里开始 |
| `send.lkey: uint32_t` | 从本地内存注册对象取得的本地内存键，供网卡读取缓冲 |
| `send.offset: int` | 从本发送请求首地址算的字节进度，初始 0；每过一个队列对加规划分块长度 |
| `recv.sizes[]: int[]` | 从完成通知回填。单项是发送总字节数；本版一次批接收多项时，拆立即数中各项是否有数据的标记，得到 0/1。此时逐项值用于识别有无数据 |

| `ncclIbSendFifo` 成员 | 发布方和读取方 |
| --- | --- |
| `addr: uint64_t` | 接收方发布目标数据地址，发送方用来构造远端写地址 |
| `size: int` | 接收方公布此地址最多接收多少字节，发送方校验自己的请求不超容量 |
| `rkey: uint32_t` | 接收方注册区的远端内存键，发送网卡经它访问目标区 |
| `nreqs: uint32_t` | 该批的条目总数，发送方等对应项匹配后一起提交 |
| `tag: uint32_t` | 接收计划的匹配标签，普通 NET 中与对应发送方的 rank 配对 |
| `idx: uint64_t` | 对端发布的队列序号，`fifoTail+1`。发送方期待 `fifoHead+1`，阻止把绕环前的旧记录当成新记录 |

| `ncclIbSendComm` 或共用状态成员 | 作用 |
| --- | --- |
| `ncclIbVerbs.dev: int` | 当前后端设备索引，选内存注册和设备资源 |
| `ncclIbVerbs.pd: ibv_pd*` | 设备保护域引用，分配与此连接匹配的队列对和内存权限 |
| `ncclIbVerbs.cq: ibv_cq*` | 网卡完成队列，`Test` 从此轮询完成记录 |
| `ncclIbVerbs.reqs[MAX_REQUESTS]: ncclIbRequest[]` | 请求池，完成记录里的 `wr_id` 编码了该数组下标 |
| `ncclIbVerbs.pad: uint64_t[1]` | 公共状态结构的布局保留。请求编号通过 `req - verbs.reqs` 得到，再编码到完成记录可反查的 `wr_id` |
| `ncclIbSendComm.verbs: ncclIbVerbs` | 此发送通信对象关联的后端状态 |
| `ncclIbSendComm.fifo[][]: ncclIbSendFifo[][]` | 接收端远程写入的匹配记录，第一维为请求组槽，第二维为组内项 |
| `ncclIbSendComm.fifoHead: uint64_t` | 已取到的控制组进度，用 `%MAX_REQUESTS` 找匹配槽 |
| `ncclIbSendComm.fifoReqs[][]: ncclIbRequest*[][]` | 已到达的本地发送请求与对端项按槽配对。一组齐备后调用 `ncclIbMultiSend` |
| `ncclIbSendComm.wrs[]: ibv_send_wr[]` | 本批用于提交到队列对的工作请求数组，携带远端地址、远端键以及完成通知参数 |
| `ncclIbSendComm.sges[]: ibv_sge[]` | 本地内存片描述，`addr`、`length`、`lkey` 分别指定本地地址、片长和本地键 |
| `ncclIbSendComm.sock: ncclSocket` | 控制连接及对端地址，供就绪检测和诊断 |
| `ncclIbSendComm.ready: int` | 后端连接是否完成，`Isend` 在未就绪时暂不接纳当前请求 |
| `ncclIbSendComm.qps[]: ibv_qp*[]` | 已建立的发送队列对，`ncclIbMultiSend` 按下标循环提交请求片 |
| `ncclIbSendComm.nqps: int` | 每连接实际队列对数，计算每队列对分片并初始化待完成事件数 |
| `ncclIbSendComm.fifoMr: ibv_mr*` | 本端控制队列的注册对象，接收方需要对应远端键才能发布匹配记录 |

| `ncclIbRecvComm` 及其子对象成员 | 作用 |
| --- | --- |
| `ncclIbRecvComm.verbs: ncclIbVerbs` | 接收方向的设备、保护域、完成队列及请求池 |
| `ncclIbRecvComm.remFifo: ncclIbRemFifo` | 接收 Proxy 构建及发布匹配记录所用状态 |
| `ncclIbRecvComm.sock: ncclSocket` | 接收方向的控制 socket |
| `ncclIbRecvComm.ready: int` | 接收连接就绪标记，`Irecv` 先检查 |
| `ncclIbRecvComm.qps[]: ibv_qp*[]` | 接收方向的队列对，接收完成通知按每队列对预投递 |
| `ncclIbRecvComm.nqps: int` | 接收方向的实际队列对数 |
| `ncclIbRecvComm.gpuFlush: ncclIbGpuFlush` | GPU 数据可见性所需的一组资源 |
| `ncclIbRemFifo.elems[][]: ncclIbSendFifo[][]` | 接收方本地构建供对端读取的匹配记录，组槽由 `fifoTail%MAX_REQUESTS` 决定 |
| `ncclIbRemFifo.fifoTail: uint64_t` | 接收方已发布控制组的累计进度 |
| `ncclIbRemFifo.addr: uint64_t` | 发送方控制匹配数组地址，发控制记录时在它上面再加槽偏移 |
| `ncclIbRemFifo.rkey: uint32_t` | 上述远端控制区的内存键 |
| `ncclIbRemFifo.flags: uint32_t` | 发布控制记录的工作请求标志，包含按配置选择的内联方式 |
| `ncclIbRemFifo.mr: ibv_mr*` | 接收方暂存匹配记录的本地注册对象 |
| `ncclIbRemFifo.sge: ibv_sge` | 描述从本地暂存记录读出的起点、长度和键 |
| `ncclIbGpuFlush.enabled: int` | 接收资源是否启用后端可见性操作 |
| `ncclIbGpuFlush.hostMem: int` | 可见性读取落到的一小块本地主机存储 |
| `ncclIbGpuFlush.hostMr: ibv_mr*` | 上述主机存储的注册对象 |
| `ncclIbGpuFlush.sge: ibv_sge` | 告诉网卡把读取数据写到哪段注册的主机地址 |
| `ncclIbGpuFlush.qp: ibv_qp*` | 可见性处理用的本地自连队列对 |

| 注册和连接参数成员 | 作用 |
| --- | --- |
| `ncclIbMr.addr: uintptr_t` | 按内存页向下对齐的本地地址，用来查注册缓存 |
| `ncclIbMr.pages: int` | 注册覆盖的内存页数，用来判断已有区域能否覆盖本次请求 |
| `ncclIbMr.refs: int` | 已复用此注册区的引用数，注销时减少 |
| `ncclIbMr.mr: ibv_mr*` | 真正的网卡内存注册对象，包含本地键和远端键 |
| `ncclIbMrCache.slots: ncclIbMr*` | 保存活动内存注册的槽数组 |
| `ncclIbMrCache.capacity: int` | 已分配槽数，用于判断是否扩容 |
| `ncclIbMrCache.population: int` | 当前有效注册条目数 |
| `ncclIbQpInfo.lid / ib_port / link_layer` | 建立队列对时交换的端口路径标识、端口号和链路类型 |
| `ncclIbQpInfo.qpn[]` | 每条对端队列对的硬件编号，按相同队列对下标设置 |
| `ncclIbQpInfo.spn / iid` | 全局地址的前缀和接口部分，用于需要全局寻址的连接 |
| `ncclIbQpInfo.mtu` | 建立路径需要的最大传输单元配置 |
| `ncclIbQpInfo.fifoRkey / fifoAddr` | **控制匹配数组**的远端键和首地址，用于初始化 `remFifo` |
| `ncclIbCommStage.state / offset` | 非阻塞建连阶段枚举，以及控制消息读写的字节进度 |
| `ncclIbCommStage.buffer / comm` | 建连过程中暂存的消息缓冲和尚未交付的后端通信对象 |
| `ncclIbHandle.connectAddr / stage` | 对端连接地址和本地亲自推进的建连阶段 |
| `ncclIbListenComm.dev / sock / stage` | 监听所用设备、控制 socket 及接受连接进度 |

工作请求里的 `wr_id` 和 `imm_data` 是两条不同的信息。前者帮助本地从完成记录反查请求池，后者被对端用来解释接收完成。队列对内分片示例见第 6.4 节。[InfiniBand 结构](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L63-L171) · [连接和请求定义](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L968-L1442) · [注册缓存](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L2616-L2770) · [构造和划分工作请求](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L2887-L3040) · [匹配与发布接收地址](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L3134-L3379) · [完成结果的单项与批量解释](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L3729-L3829)

</details>

<details>
<summary>3.6 Socket 请求与后端字节进度</summary>

### 3.6 Socket 后端的请求与字节进度

[返回字段查阅区](#chapter14-reference) · [返回阅读目录](#chapter14-reading-directory)

普通 NET 换成 Socket 后端时，设备仍按第 6 节通过协议槽和 Proxy 交接。同一个网络请求进入 Socket 之后，用已有连接的收发线程搬运 TCP 字节流。需要区别**请求层的进度**与**单 socket 子任务的进度**。

| Socket 对象成员 | 来源与读法 |
| --- | --- |
| `ncclSocketRequest.op: int` | `Isend` / `Irecv` 设置发送或接收方向 |
| `ncclSocketRequest.data: void*` | 当前普通 NET 请求在协议缓冲中的起点 |
| `ncclSocketRequest.size: int` | 发送时为请求字节数；接收先给容量，交换长度后取本请求实际字节数 |
| `ncclSocketRequest.ctrlSock: ncclSocket*` | 交换请求长度的控制 socket，零个数据 socket 时也能走此连接 |
| `ncclSocketRequest.offset: int` | 交换长度后清零，无数据 socket 的路径用它跟踪请求数据已搬字节。交换长度本身用 `ncclSocketTest` 的局部 `offset` |
| `ncclSocketRequest.used: int` | 请求在池中的占用或进度状态，`Test` 据它切换阶段并回收 |
| `ncclSocketRequest.comm: ncclSocketComm*` | 指向所属后端通信对象，找数据连接、辅助线程和队列 |
| `ncclSocketRequest.tasks[MAX_SOCKETS]: ncclSocketTask*[]` | 这条请求拆出的各 socket 传输任务 |
| `ncclSocketRequest.nSubs: int` | 实际拆出的任务数，检查这些子项是否均完成 |
| `ncclSocketTask.op: int` | 从请求复制发送/接收方向 |
| `ncclSocketTask.data: void*` | 请求基址加分给此数据 socket 的起始偏移 |
| `ncclSocketTask.size: int` | 该子任务需要搬运的字节数 |
| `ncclSocketTask.sock: ncclSocket*` | 本子任务使用的数据连接 |
| `ncclSocketTask.offset: int` | 此子任务已搬运的字节数，允许在后续进度调用接着发送或接收 |
| `ncclSocketTask.used: int` | 线程任务槽占用标记 |
| `ncclSocketTask.result: ncclResult_t` | 搬运结果，测试完成阶段检查 |
| `ncclSocketTaskQueue.next: int` | 下一次安排任务时的队列扫描索引 |
| `ncclSocketTaskQueue.len: int` | 辅助线程任务队列容量 |
| `ncclSocketTaskQueue.tasks: ncclSocketTask*` | 任务存储的起点，线程遍历其中已占用任务 |
| `ncclSocketThreadResources.threadTaskQueue: ncclSocketTaskQueue` | 每个辅助线程自己的转运任务队列 |
| `ncclSocketThreadResources.stop: int` | 通知辅助线程退出的标记 |
| `ncclSocketThreadResources.comm: ncclSocketComm*` | 该线程所属通信对象 |
| `ncclSocketThreadResources.threadLock: pthread_mutex_t` | 保护队列上新任务的发布和线程等待操作 |
| `ncclSocketThreadResources.threadCond: pthread_cond_t` | 唤醒等待任务的辅助线程 |
| `ncclSocketComm.ctrlSock: ncclSocket` | 控制 socket，先交换请求长度；无数据 socket 时也搬用户数据 |
| `ncclSocketComm.socks[MAX_SOCKETS]: ncclSocket[]` | 可并行搬运的数据 socket 数组 |
| `ncclSocketComm.dev: int` | 本通信对象的后端网络设备编号 |
| `ncclSocketComm.cudaDev: int` | 创建通信时所在 CUDA 设备号，辅助线程启动时沿用相应设备上下文 |
| `ncclSocketComm.nSocks: int` | 此连接的数据 socket 数。`Test` 用它把请求候选字节数均分 |
| `ncclSocketComm.nThreads: int` | 与数据 socket 配合的辅助线程数 |
| `ncclSocketComm.nextSock: int` | 下次分派数据任务选 socket 的轮转索引 |
| `ncclSocketComm.requests[]: ncclSocketRequest[]` | 后端请求池，`ncclSocketGetRequest` 找可用项 |
| `ncclSocketComm.helperThread[MAX_THREADS]: pthread_t[]` | 按线程索引保存辅助线程句柄 |
| `ncclSocketComm.threadResources[MAX_THREADS]: ncclSocketThreadResources[]` | 同一线程索引对应的任务队列与同步资源 |
| `ncclSocketCommStage.state: ncclSocketCommState` | 非阻塞控制连接的当前阶段 |
| `ncclSocketCommStage.iteration: uint8_t` | 正在建立第几个数据或控制 socket |
| `ncclSocketCommStage.sock: ncclSocket*` | 当前阶段正在建立的 socket |
| `ncclSocketCommStage.comm: ncclSocketComm*` | 暂未交付的后端通信对象 |
| `ncclSocketHandle.connectAddr: ncclSocketAddress` | 监听方公布给连接方的控制地址 |
| `ncclSocketHandle.nSocks: int` | 与对端交换的此连接数据 socket 数 |
| `ncclSocketHandle.nThreads: int` | 此连接的辅助线程配置 |
| `ncclSocketHandle.stage: ncclSocketCommStage` | 连接方持续推进、尚未完成的状态 |
| `ncclSocketListenComm.sock: ncclSocket` | 监听控制 socket |
| `ncclSocketListenComm.stage: ncclSocketCommStage` | 接入方记录的建连进度 |
| `ncclSocketListenComm.nSocks: int` | 监听方采用的数据 socket 配置 |
| `ncclSocketListenComm.nThreads: int` | 监听方采用的辅助线程配置 |
| `ncclSocketListenComm.dev: int` | 监听和接收所用的后端网络设备编号 |

| Socket 子任务计算量 | 来源与用途 |
| --- | --- |
| `ncclSocketTest::data: int` | 控制连接交换的实际请求长度，接收端检查是否超过本端容量 |
| `ncclSocketTest::offset: int` | 临时控制消息已经交换的字节数 |
| `ncclSocketTest::taskSize: int` | `max(MIN_CHUNKSIZE,ceil(request.size/nSocks))`，候选子任务大小 |
| `ncclSocketTest::chunkOffset: int` | 从单次网络请求起点开始的字节偏移 |
| `ncclSocketTest::chunkSize: int` | 候选子任务再按请求剩余字节裁剪 |
| `ncclSocketTest::nCompleted: int` | 已经完成的 socket 子任务数，达到 `nSubs` 后归还池中槽位 |

[Socket 结构](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_socket.cc#L391-L629) · [获得请求槽](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_socket.cc#L1344-L1385) · [测试并拆分请求](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_socket.cc#L1568-L1684) · [后端收发入口](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_socket.cc#L1747-L1800)

<a name="example-backend-requests"></a>

#### 用起点、键、长度和事件理解 NET 后端请求

**内置 InfiniBand。** 假设接收方公布控制组位置 `fifoTail=23`，发送侧已处理到相同的 `fifoHead=23`。双方期待编号 `idx=24`。接收方发布某项的 `addr`、`size`、`rkey` 和 `tag`，含义分别是“结果写到这个接收数据地址”“最多可写多少字节”“使用这份接收内存对应的远端访问键”“这是给谁发来的那一项”。发送方自己的 `req->send.data`、`send.size`、`send.lkey` 则告诉本端网卡“从哪里读、共读多少、用哪个本地键”。控制匹配数组自身的远端地址和键是 `ncclIbRemFifo.addr/rkey`，只用于公布这些接收描述。

| 字段 | 它解决的问题 |
| --- | --- |
| `fifoHead / fifoTail`、`idx` | 控制描述数组会循环使用，需要判断看到的是新一代记录还是上一次环绕时的值 |
| `tag`、`nreqs` | 一个控制组可以含多个接收项。用标签给本地请求找正确的项，用 `nreqs` 判断要等几项配齐 |
| `wrs[r].wr.rdma.remote_addr/rkey` | 第 `r` 个请求写往哪个远端地址，以及网卡据哪个键访问该内存 |
| `sges[r].addr/length/lkey` | 第 `r` 个请求此队列对读取哪个本地片、读多少字节、用哪个本地键 |
| `qps[q]`、`nqps` | 当前使用的硬件队列与总队列数，参与本请求的再分片 |
| `wr_id`、`events` | 前者让完成通知可以定位回 NCCL 请求池，后者记录还要等几份完成。四个队列对时，普通发送请求初值为 4 |
| `imm_data`、`recv.sizes[]` | 发给对端的接收完成信息。单项时携带发送总字节数；内置 InfiniBand 多项组中按项携带 0/1 是否有数据 |

**Socket。** 假定一笔协议请求的实际长度为 160 KiB，配置 3 个数据 socket。候选 `taskSize=max(64 KiB,ceil(160 KiB/3))=64 KiB`。于是 `ncclSocketRequest.size=160 KiB`，其三个 `ncclSocketTask.size` 分别是 64、64、32 KiB，`tasks[]` 保存它们，`nSubs=3`。第三个任务的 `data` 从请求起点加 128 KiB，自己的 `offset` 再从 0 数到 32 KiB。这解释了为什么请求和任务的 `size`、`data`、`offset` 都需要各保存一份。

**集合网络。** `reqFifo[group][buffSlot].recvBuff` 是接收代理给插件发布的结果写入地址；相邻的 `size` 是每个子项预留的字节数。两个子项各预留 131,072 字节时，`totalSize=262144`，转换为 65,536 个 `float` 才是 `collNetIallreduce` 需要的 `count`。`group` 选择一次插件请求的子项集合，`buffSlot` 区分该组当前循环槽，二者均不同于设备 `headRank`。插件完成后发送代理清 `recvBuff` 为 null，接收代理由此看到该组已完成，才进入可见性处理和向 GPU 公布 `tail` 的阶段。

[InfiniBand 对端描述](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L3317-L3379) · [InfiniBand 匹配并分发](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L3134-L3251) · [网络完成值](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L3729-L3830) · [Socket 分任务](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_socket.cc#L1568-L1684) · [CollNet 发布插件请求](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L1980-L2090) · [CollNet 接收和通知](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L2318-L2491)

</details>

## 4. 切分和地址变量索引

[返回阅读目录](#chapter14-reading-directory)

按每次坐标转换来查。Host 先用总字节数算连接预算；GPU 用用户元素数算轮和块，再在块内找片；最后连接计数把片定位到可复用的协议槽。表里的同名量须连同所属函数和单位一起看。

读地址公式时，先问偏移从哪个地址开始算。`gridOffset` 从用户数组起点算，Simple 的 `genericOp::offset` 从当前块起点算，`offsFifo[]` 从共享协议池起点算，`req->send.offset` 从当前网络请求起点算。四个起点分别用在不同代码层。以下 `ceil` 为向上取整，`roundUp(a,b)` 为把 `a` 向上对齐到 `b` 的倍数。

<details>
<summary>4.1 Host 的轮次和连接预算变量</summary>

### 4.1 Host 怎样计算连接预算

[返回字段查阅区](#chapter14-reference) · [返回阅读目录](#chapter14-reading-directory)

CPU 侧先用字节计算轮次和方向步数，GPU 才按元素计算实际块。逐点收发还在 CPU 上把用户地址范围切给实际通道。对照 [第 10.5 节的 CPU 与 GPU 切分总图](#chapter14-cpu-gpu-slicing)。

| `getAlgoInfo` 或聚合规划的变量 | 谁填入、单位和用途 |
| --- | --- |
| `collNetTypeSupport: int` | 参数，当前调用的数据类型、归约和插件是否支持 CollNet，等于 1 才保留此候选 |
| `numPipeOps: int` | 参数，估时考虑的流水操作量。聚合时可取 `perChannelOps` |
| `a: int` | 候选算法下标，胜出的值写入 `info.algorithm` |
| `p: int` | 候选协议下标，胜出的值写入 `info.protocol` |
| `time: float` | 当前组合估计耗时，单位微秒。负值表示候选不可用 |
| `minTime: float` | 当前最短的有效候选耗时，发现更短者时一起更新算法、协议 |
| `nc: int` | 从调用预设或通信器通道数起步。按消息大小缩减后写 `info.nChannels` |
| `nt: int` | 取该算法与协议的线程预算。缩减后若为 Simple 再补同步用 warp，写 `info.nThreads` |
| `threadThreshold: int` | 取预调优的规模门槛，和通道数、线程数等一起乘，比较消息字节量 |
| `ncSwitch: int` | CollNet 中阶段性的通道边界，从 16 逐档折半 |
| `flag: bool` | 当前消息规模满足继续缩减通道的条件，控制 CollNet 的门槛循环 |
| `ncclSetupAsyncKernels::channelSize: size_t` | 聚合路径的目标通道字节量，用 `ceil(info.nBytes/channelSize)` 初选本项通道数 |
| `channelUsed: int` | 聚合各项所需逻辑通道数之和，用来得到实际通道覆盖预算 |
| `homogeneous: int` | 各调用的类型、设备归约和数据类型是否相同，决定能否按 `total` 统筹估时 |
| `allCollNetSupport: int` | 聚合项对 CollNet 的支持检查结果，作为估时准入参数 |
| `total: ncclInfo` | 估时用临时描述，保存同类操作、总字节数和通道数 |
| `perChannelOps: int` | `ceil(channelUsed/total.nChannels)`，作为估计流水操作数 |

[算法和线程选择](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1143-L1249) · [聚合规模与通道预算](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2173-L2262) · [算法估时](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/graph/tuning.cc#L886-L918)

| 名字及类型 | 初值与单位 | 下一个使用者 |
| --- | --- | --- |
| `NCCL_STEPS` | 协议槽深度的编译期宏，等于 8 | `buffSizes[p]/8` 得到物理槽容量，连接绝对计数对 8 取模得到槽号 |
| `computeColl::stepSize: int` | `comm->buffSizes[info->protocol]/NCCL_STEPS`，字节/物理槽 | 乘 `chunkSteps` 得候选块字节数，乘 `sliceSteps` 得代理 `nbytes` |
| `computeColl::chunkSteps: int` | Ring Simple 用接口传入的块步宽。Ring AllReduce 为 4，其他算法协议通过条件选择 1 | 乘候选槽容量得到 `chunkSize`，并乘块的传递次数换算代理总 step |
| `computeColl::sliceSteps: int` | Ring Simple 采用接口片步宽，Ring AllReduce 为 2，其他组合通过条件取 1 | 进入代理；回调每推进一片时加相应步数 |
| `computeColl::chunkSize: int` | 物理候选块字节数，初值 `stepSize*chunkSteps`。Tree 和 CollNet 某些组合在门槛范围内反复减半 | 一部分分支换算成 `work->lastChunkSize`，同时进入 `proxyOp->chunkSize` 和有效块容量计算 |
| `computeColl::sliceSize: const ssize_t` | 只在 LL 分支，等于 `stepSize*sizeof(uint64_t)/sizeof(ncclLLFifoLine)`，即一槽有效用户字节数 | 用于 LL 路径的 Host `loopSize` |
| `computeColl::loopSize: const ssize_t` | 也只在 LL 分支声明。`info->nChannels*info->nchunksPerLoop*sliceSize`，单位字节 | 用总字节除该量求完整轮与余量，对余量平均后按 `nThreads*sizeof(uint64_t)` 对齐，最后换元素放 `lastChunkSize` |
| `computeColl::nNodes: int` | Tree LL128 读取通信器节点数 | 算平均每节点 rank 数和缩块门槛 |
| `computeColl::ppn: float` | Tree LL128 中 `nRanks/nNodes` | 与 `nstepsLL128` 一起计算两个缩块阈值 |
| `computeColl::nstepsLL128: float` | Tree LL128 的门槛估计量，`1+log2i(nNodes)+0.1*ppn` | 与通道候选块能覆盖的轮数比较，选择 `lastChunkSize` |
| `computeColl::chunkEffectiveSize: int` | 每块计入用户数据的字节数。Simple 保持候选量，LL 减半，LL128 扣掉每行标记字 | 放进总消息量除以每轮有效容量的分母 |
| `computeColl::nLoops: int` | 向上取整的 Host 轮数，分母是 `nChannels*nchunksPerLoop*chunkEffectiveSize` | 乘 `nstepsPerLoop` 与 `chunkSteps` 生成代理总步数 |
| `ncclEnqueueCollKernel::channelSize: size_t` | `elem->count*ncclTypeSize(proxyOp->dtype)/elem->nChannels`，估算该任务占用单实际通道的字节量 | 累加到 `channel->totalSize`，供较短队列分配使用 |
| `ncclEnqueueCollKernel::channelId: int` | `getNextChannel` 返回实际通道 | 选 `comm->channels[channelId]` 和代理的拓扑边 |
| `ncclEnqueueCollKernel::bid: int` | 本次操作遍历的逻辑通道序号，写到 `elem->bid` | GPU 用这个序号排列该操作的用户地址段 |
| `ncclEnqueueCollKernel::opIndex: int` | 聚合路径下，由 `(workFifoTail-1+NCCL_MAX_OPS)%NCCL_MAX_OPS` 求上一条记录槽 | 尝试在兼容的记录内拼工作项 |
| `ncclEnqueueCollKernel::segment: int` | 上一条可聚合记录的项下标，-1 表示要开新记录 | `enqueueSegOp` 把工作项写到该槽 |
| `getP2pChunkSize::size: size_t` | 逐点 Host 候选通道段字节数，按最小通道数均分、必要时增加通道，并按物理槽容量对齐 | 分别成为 `sendChunkSize` 和 `recvChunkSize`，给 `sendOffset/recvOffset` 步距 |
| `ncclProxyComputeP2p::stepSize: int` | 逐点原语上限的初值，`buffSizes[SIMPLE]/8/4`，单位字节 | 结合连接和本段长度变为 `info.chunkSize`，详细决策见第 8 节 |

[Host 计算和缩块分支](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1547-L1659) · [每轮计划](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L1348-L1367) · [集合入队](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/enqueue.cc#L2999-L3069) · [逐点通道段](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/group.cc#L510-L526) · [逐点微块和代理](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/proxy.cc#L1233-L1344)

</details>

<details>
<summary>4.2 GPU 用户数组地址与各层 offset</summary>

<a name="field-algorithm-offset"></a>

### 4.2 GPU 怎样算用户数组地址

[返回字段查阅区](#chapter14-reference) · [返回阅读目录](#chapter14-reading-directory)

| Ring AllReduce 的变量和类型 | 来源与单位 | 谁使用 |
| --- | --- | --- |
| `args: ncclWorkElem*` | `RunWork` 把本实际通道当前工作记录中的一个设备项传入 | 读用户地址、逻辑通道、元素数、线程数和标量。逐点设备函数使用另一种 `ncclWorkElemP2p*` |
| `tid: const int` | `threadIdx.x`，GPU 线程块内编号 | 创建原语时作为线程索引，决定同步和搬运角色 |
| `nthreads: const int` | `args->header.nWarps*WARP_SIZE` | 参与线程数，Ring Simple 用它计算对齐粒度 |
| `bid: const int` | `args->bid`，当前任务的逻辑通道序号 | `calcOffset` 用它排用户数组。`ncclKernel::bid=blockIdx.x` 是另一个实际通道索引 |
| `nChannels: const int` | `args->nChannels`，本操作参与逻辑通道数 | 用于 `loopSize`、尾轮均分和 LL 系列的排址 |
| `ring: ncclRing*` | 指向 `ncclShmem.channel.ring` | 从 `prev`、`next` 构建原语，从 `index` 得到环上角色 |
| `ringIx: int` | `ring->index`，本 rank 的环上位置 | 决定首发块、归约完成块和最后接收块 |
| `nranks: const int` | `ncclShmem.comm.nRanks` | 决定每轮每通道地址块数，以及两阶段循环次数 |
| `size: const ssize_t` | `args->count`，按设备 `T` 的元素数 | 循环总边界，局部读取长度用 `size-offset` 裁尾 |
| `runRing::chunkSize: const ssize_t` | 基准块**有效元素数**。先把 `Proto::calcBytePerStep()` 除 `sizeof(T)`，Simple 再乘 `ALLREDUCE_CHUNKSTEPS` | 用于基准轮跨度和本轮块步距上限。示例为 524,288 个 `float` |
| `loopSize: const ssize_t` | `nChannels*nranks*chunkSize`，一轮基准覆盖的用户元素数 | 轮末给 `gridOffset` 加它；示例第二轮从 4,194,304 开始 |
| `gridOffset: ssize_t` | 循环局部变量，从用户数组起点算，每轮加 `loopSize` | 作为本轮所有通道和地址块的共同基址 |
| `minChunkSize: int` | Ring LL、LL128 用线程数乘协议粒度，LL128 另除以 2；单位为有效元素数 | 对尾轮均分结果取整到协议粒度 |
| `realChunkSize: ssize_t` | 当轮排址步距。Simple 限定候选后向上对齐，用 `(nthreads-WARP_SIZE)*sizeof(uint64_t)/sizeof(T)` 定粒度；LL 系列做对应的对齐与上限处理 | `calcOffset` 用它当各块之间的间距，示例尾轮为 512 元素，末块可能只剩 428 |
| `chunk: int` | 环内地址块编号。首发为 `modRanks(ringIx+nranks-1)`，随算法阶段改变 | 交给 `calcOffset(chunk)`，决定本轮从哪个块发或收 |
| `j: int` | 两个环内部阶段各自的循环索引 | 与 `ringIx+nranks-j` 计算当前阶段要处理的块号 |
| `offset: ssize_t` | `calcOffset` 返回的**相对用户起点的元素下标**。Simple 用 `gridOffset+(bid*nranks+chunk)*realChunkSize`，LL/LL128 用 `gridOffset+(chunk*nChannels+bid)*realChunkSize` | 作为本轮某次原语的用户基准索引 |
| `nelem: int` | `min(realChunkSize,size-offset)`。尾轮的计划块如果越界，可能为负 | 设备原语入口按对应路径处理空长度。Simple `genericOp` 将负数钳为 0，并保留协议进度 |
| `prims` | `Primitives<T, RedOp, FanSymmetric<1>, 1, Proto, 0>`，从用户地址和环邻居构造 | `send`、接收归约、接收复制等调用用同一组连接和进度处理当前块 |

| 其他 GPU 算法变量 | 来源、单位和用途 |
| --- | --- |
| `runTreeUpDown / runTreeSplit::tree` | 当前实际通道的 `ncclTree*`。`up`、`down[]` 决定上行与下行分别访问哪些 peer |
| `Tree::chunkSize` | 基准元素数。Simple、LL128 在对应路径读 `args->lastChunkSize`，LL 从协议有效容量换算。消息小于基准轮跨度时按粒度重新算设备块长 |
| `Tree::minChunkSize` | 以元素计的对齐粒度，按协议和线程预算计算 |
| `Tree::loopSize` | 先按 `nChannels*chunkSize` 计算的基准轮跨度，供循环每轮增加 `gridOffset` |
| `Tree::nthreadsSplit` | 非根的上行和下行线程分界。比较 `tid` 后挑相应原语组 |
| `Tree::offset` | `gridOffset+bid*chunkSize`，每通道每轮一个地址块，上下行按同一位置做归约和分发 |
| `CollNet::tree` | 指向当前通道的 `collTree`，实际类型 `ncclDirect*` |
| `CollNet::chunkSize` | `args->lastChunkSize`，一个 head 的设备块元素数 |
| `CollNet::loopSize` | `nChannels*nHeads*chunkSize`，一轮同时覆盖所有通道、所有 head 的元素数 |
| `CollNet::hasUp` | 由 `tree->up[0]>=0` 得到，表示当前 rank 有需要机内发送、收集的上方 head，决定是否为 scatter / gather 分配任务和线程 |
| `CollNet::hasDn` | 由 `tree->down[0]>=0` 得到，表示该 head 有下方 rank 与它协作，决定归约还接收谁的贡献及结果返回后是否广播 |
| `nThreadsScatter` | 设备线程块内负责向机内 head 分发片段的线程数 |
| `nThreadsGather` | 处理机内结果收集的线程数 |
| `nThreadsBcast` | 将本 head 得到的结果广播到关联 rank 的线程数 |
| `nThreadsReduce` | 总线程预算减掉前三组后用于归约的线程数 |
| `tidStartBcast` | 等于 `nThreadsGather`，划定广播组起点 |
| `tidStartScatter` | 等于广播组起点加广播线程数 |
| `tidStartReduce` | 等于分发组起点加分发线程数 |
| `CollNet::offset` | head 单块起点为 `gridOffset+(bid*nHeads+headRank)*chunkSize`；机内分发/收集从 `gridOffset+bid*nHeads*chunkSize` 的整组位置开始 |
| `chunkOffset: ssize_t` | AllGather/ReduceScatter 的段内元素起点，由本轮和 `bid` 算 |
| `rankDest: int` | AllGather/ReduceScatter 由环序表取得用户 rank 编号，按 `rankDest*size` 定输入或输出的整段基址 |
| `runSend/runRecv::offset: ssize_t` | 当前逐点通道段内的循环偏移。由 0 逐次增加实际 `nelem`，本版逐点设备实例的 `T=int8_t`，所以是字节 |

[Ring 局部变量和阶段](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L142-L332) · [Tree 局部变量](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L696-L907) · [CollNet 线程和地址](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L1080-L1360) · [AllGather 段偏移](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_gather.h#L179-L256) · [ReduceScatter 段偏移](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/reduce_scatter.h#L162-L231) · [逐点 GPU 循环](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/sendrecv.h#L59-L189)

</details>

<details>
<summary>4.3 三种协议的片、控制槽与行内标记</summary>

[先看第 7 节三种协议放大图](#diagram-protocol-slicing-comparison)。

<a name="43-原语小片协议槽和网络请求"></a>

<a name="43-simple-的块片和缓冲槽"></a>

#### Simple 的块、片和缓冲槽

[返回字段查阅区](#chapter14-reference) · [返回阅读目录](#chapter14-reading-directory)

| 名字及类型 | 从哪里得到、单位 | 实际意义 |
| --- | --- | --- |
| `SlicePerChunk` | `ProtoSimple` 编译期常量，一次原语对一个块安排几片。Ring AllReduce Simple 为 2，逐点为 1 | `genericOp` 的片循环边界，尾部也会推进协议规定的片数 |
| `StepPerSlice` | `ProtoSimple` 编译期常量，一片占用几步。Ring AllReduce Simple 为 2，逐点为 1 | `waitPeer`、`postPeer` 以此为进度步宽 |
| `srcIx: intptr_t` | 原语调用给出的本地输入元素索引 | 局部用户起点加 `srcIx+片内offset`，得到本片读地址 |
| `dstIx: intptr_t` | 原语调用给出的本地输出元素索引 | 写 `userBuff+dstIx+片内offset`，直接写接收也以本地目标索引找已写入的片 |
| `remoteIx: intptr_t` | 直接收发接口传来的远端用户元素索引 | 直接路径把它与 `directBuff` 和片内偏移相加 |
| `genericOp::sliceSize: int` | 元素数，初始由每片槽容量及实际 `nelem` 取合理步幅，循环用剩余元素再裁切 | 传给复制或归约函数作为本片元素数 |
| `genericOp::slice: int` | 当前块内第几片，从 0 开始 | 控制片循环，在不足的情况下仍执行空片推进 |
| `genericOp::offset: int` | 当前块内已处理的元素偏移，由上次的 `sliceSize` 累加 | 在块起点后找到下一片。与算法给出的用户全局 `offset` 层次不同 |
| `waitPeer::nelts: int` | 本片有效元素数，来自裁切后的 `sliceSize` | 发送若有长度队列，登记 `nelts*sizeof(T)` |
| `step: uint64_t` | 线程角色维护的绝对连接进度 | 与 `head/tail` 作等待比较，并对 8 取模选槽 |
| `connStepCache` | 等待角色看到的 `head` 或 `tail` 缓存 | 进度未满足才再次读共享控制地址 |
| `sizesFifo[buffSlot]` | 请求数据长度的字节数 | 指定该片实际发送内容 |
| `offsFifo[buffSlot]` | 共享协议池的字节偏移 | 指定片放在池中哪里，设备用 `/sizeof(T)` 变成元素下标 |

例如逐点案例第二段在整条消息的 1,536 KiB 起，最后一块的原语索引是距段起点 768 KiB。把这次原语拆片时 `genericOp::offset` 还是从 0 起。对应绝对步若为 12，协议槽是 4。三个偏移分别回答**段在消息哪里、块在段哪里、字节放进哪一个协议槽**。[Simple 等槽和地址选择](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L318-L425) · [片循环及空片](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_simple.h#L542-L698) · [逐点尾块算例](#p2p-worked-example)

<a name="44-两种低延迟协议的行标记和搬运成员"></a>

#### LL、LL128 的协议行、标记与装填量

[返回字段查阅区](#chapter14-reference) · [返回阅读目录](#chapter14-reading-directory)

LL 使用 16 字节协议行。`ncclLLFifoLine.data1`、`data2` 是每行两个 32 位数据字，`flag1`、`flag2` 分别标记双方读取时所期待的进度，四个成员都有 `uint32_t` 类型。联合体的 `v[2]` 可把同一行看成两个 64 位字，`i4` 提供整个 16 字节读写的另一视图。LL128 使用 128 字节行，15 个 64 位数据字后接 1 个 64 位进度字。

| 原语成员名或局部量 | 类型、赋值与用途 |
| --- | --- |
| `redOp` | 归约函数对象，设备模板选定 |
| `tid` | 当前参与线程编号 |
| `nthreads` | 构造时传入的参与线程数；LL 按线程分布行，LL128 从中得到参与 warp 数 |
| `wid` | warp 内线程位置，用于协作读写与识别负责控制的线程 |
| `warp`（LL128） | 当前 warp 在一组中的编号，用来把首个装填单元分给本 warp |
| `group` | 原语线程组编号，用于组内同步与共享区 |
| `fan` | 原语连接扇入、扇出数量，用于控制每次访问的邻居范围 |
| `userBufs[2]` | `T*[]`，输入和输出角色各自的用户起始地址 |
| `stepLines`（LL） | 每个协议槽容纳几条 `ncclLLFifoLine`，由 LL 物理缓冲字节数换算得到 |
| `stepSize`（LL128） | 每个 LL128 物理槽容纳几个 `uint64_t`，用于设备协议槽偏移 |
| `recvConn` | 本线程角色需要的接收连接指针，保存接收进度时使用 |
| `recvConnHeadPtr` | 指向接收端应写的已消费进度 |
| `recvConnHead` | 当前接收消费的绝对步记录，发布时加 1 |
| `sendConn` | 对应发送连接指针 |
| `sendConnFifoPtr` | 发送长度数组地址，`waitSend` 登记线上的请求字节数 |
| `sendConnHeadPtr` | 指向发送端读取的可复用绝对进度 |
| `sendConnHead` | 当前本发送请求使用的绝对进度，`waitSend` 预算可用槽并推进 |
| `sendConnHeadCache` | 上一次看到的发送空间进度，等待时从指针刷新 |
| `sendConnTailPtr`（LL128） | LL128 发布发送就绪时使用的控制地址 |
| `sendConnTail`（LL128） | 当前发送发布进度，完成原语之后可推进对端可见的发送范围 |
| `recvStep[i]` | 第 `i` 个接收邻居的绝对步，原语以它算行标记并增长 |
| `sendStep[i]` | 第 `i` 个发送邻居的绝对步，写入相应标记。LL 每隔规定进度还用它判断清理余行 |
| `recvBuff[i]` | 第 `i` 个接收邻居的本协议基址，LL 为行指针，LL128 为 64 位字指针 |
| `sendBuff[i]` | 第 `i` 个发送邻居的本协议基址，指针类型同上 |
| `recvOffset(i)` | 当前接收槽的协议内偏移，`recvStep[i]%8` 乘 LL 行数或 LL128 字数 |
| `sendOffset(i)` | 对应发送槽按本方向进度计算的偏移 |
| `sendFlag(i)` / `recvFlag(i)` | 当前步写入或等待的标记。LL 用 `NCCL_LL_FLAG(step+1)`，LL128 直接用 `step+1` |
| `NCCL_LL_CLEAN_MASK` | LL 清理节奏掩码；命中时填充本槽其余行并可能按整个物理槽字节数登记 |
| `flagThread`（LL128） | 当前线程是否负责协议行末的标记 |
| `WireWordPerSlice`（LL128） | 一个 warp 装填单元含 256 个 64 位物理字 |
| `DataEltPerSlice`（LL128） | 上述单元扣标记后容纳的 `T` 元素数。对 `float` 为 480 个 |
| `wireOffset`（LL128） | 以 64 位字索引当前位置，受 warp 和 warp 内线程共同决定 |
| `eltInSlice`（LL128） | 当前 warp 装填单元内的有效元素数，尾部小于基准时按实际余量 |

以 LL128 的一个 warp 为例，480 个 `float` 的有效数据是 1,920 字节，协议单元包含标记共 2,048 字节；普通 NET 发送读取登记的数是后者。两种协议的标记携带连接步，设备可据此判断当前槽里的行是否属于这一步。[LL 线格式](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/include/devcomm.h#L137-L271) · [LL 成员和行步距](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_ll.h#L32-L199) · [LL 长度登记和清理](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_ll.h#L283-L381) · [LL128 成员](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_ll128.h#L32-L218) · [LL128 装填公式](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_ll128.h#L961-L1129)

<a name="example-protocol-fields"></a>

#### 用同样的 428 个元素理解协议字段的作用

这里固定一次发送原语的有效长度为 **428 个 `float`**，共 1,712 字节，只比较各协议怎样装填。单独切换实际 Ring 算法的协议后，`loopSize`、`realChunkSize` 与逻辑排址也会随之变化。

| 看哪个量 | Simple | LL | LL128 |
| --- | --- | --- | --- |
| 一次协议装填的小单位 | 第 5 节 Ring Simple 是一块安排两片，`SlicePerChunk=2`、`StepPerSlice=2` | 每 16 字节一行，`data1/data2` 共 8 字节用户数据，`flag1/flag2` 共 8 字节标记 | 每 128 字节一行。一个 warp 的装填单元有 16 行，即 `WireWordPerSlice=256` 个 64 位字；`DataEltPerSlice=480` 个 `float` |
| 428 个有效元素导致什么长度登记 | 第一片 1,712 B；第二片 0 B，分别推进两步 | 214 行，非清理步登记 3,424 B | 1 个 warp 装填单元，登记 2,048 B；该单元只有 428 个用户元素有效 |
| 根据谁判就绪 | `tail` 告诉消费者可见到哪个连接步 | `recvFlag(i)=NCCL_LL_FLAG(recvStep[i]+1)` 给出这一收方向期待的标记，检查对应行的双标记 | 接收侧看标记字，发端还按位置和传输条件发布 `tail`；普通 NET 的主机缓冲 LL128 发送会扫行标记 |

因此 `stepLines` 回答“一槽可以按多少条 LL 行前移”，`LL128::stepSize` 回答“一槽可以按多少个 64 位字前移”，Simple 的 `stepSize` 则供 `T*` 以元素前移。`recvStep[i]` 和 `sendStep[i]` 的 `i` 是邻居列表里的**第几条连接**。例如 Ring 只有一个前驱，前驱可能是 rank 3，`recvStep[0]` 仍表示这一条前驱连接的进度。

`wireOffset=WireWordPerSlice*warp+2*wid` 给 LL128 线程算当前装填单元里的线缆字位置。若 `warp=1`、`wid=7`，首项为 `256+14=270` 个 64 位字。`flagThread` 用 `(tid%8)==7` 选择负责标记的线程，`eltInSlice` 则限制实际从用户缓冲取多少元素，两者对应的职责不同。

Tree 的 `loopSize` 还有一个细节：`runTreeSplit` 先保存 `nChannels*chunkSize` 的基准跨度。消息连一整轮都不够时，后面的 `chunkSize` 可以缩短；此前算出的 `loopSize` 仍用来推进外层循环。算实际地址要看**缩短后的** `chunkSize`，判断是否再做一轮要看既有 `loopSize`。[LL 长度及清理](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_ll.h#L283-L381) · [LL128 每组数据和线缆字](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/prims_ll128.h#L961-L1129) · [Tree 小消息对齐](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/collectives/device/all_reduce.h#L727-L784)

</details>

<details>
<summary>4.5 Proxy 协议槽、后端请求和字节偏移</summary>

### 4.5 Proxy、本地协议槽和后端再次切分

[返回字段查阅区](#chapter14-reference) · [返回阅读目录](#chapter14-reading-directory)

| 局部变量 | 作用和量纲 |
| --- | --- |
| `p: int` | `args->protocol` 的局部副本，选缓冲位置、总容量和就绪规则 |
| `s: int` | `args->subs[]` 子任务索引，表示在本代理执行组中第几条连接方向 |
| `resources` | 由当下 `sub->connection->transportResources` 转成该方向的类型，决定物理地址和网络对象 |
| `maxDepth: int` | 普通 NET 窗口为 `min(8,16/nsubs)`，以相对协议进度限制在途片与共享槽使用 |
| `buffSlot: int` | 专用或共享两种情况下，本连接控制区的 0～7 槽号。普通 NET 对 `base+当前阶段进度` 取模 |
| `sharedBuffSlot: int` | 相对片进度在共享区内循环的位置。普通 NET 以相对计数对 `maxDepth` 取模，再与组内子项位置组合 |
| `slotSize: int` | 普通 NET `sharedBuffersGet` 的共享槽步距，字节。默认 Simple 4 MiB 配置时为 128 KiB |
| `globalSlot: int` | 普通 NET 共享池编号，`channel*NCCL_SHARED_STEPS+slot` |
| `sharedBuffersGet::offset` | 上述槽号乘共享槽步距，得到共享池字节偏移，交给 `offsFifo` |
| `net.cc 回调的 stepSize` | 专用槽的物理字节步距，`resources->buffSizes[p]/8`。不同于 `Primitives.stepSize` 的元素数单位 |
| `localBuff: char*` | 后端视图的当前协议基址。代理选出槽偏移后就能将位置传给后端 |
| `buff: char*` | 本片网络发送的实际数据地址，专用为基址加物理槽步距，或共享基址加 `offsFifo[buffSlot]` |
| `size: int`（普通 NET 发送） | 从 `sizesFifo[buffSlot]` 读出的实际发送字节数 |
| `subCount: int` | 本次后端批接收提交项数，随加入的子项增加 |
| `ptrs[]` | 各接收项指向的槽地址，数组下标是当前批中的下标 |
| `sizes[]` | 提交接收时为各目的容量，取 `min(stepSize*sliceSteps,sub->nbytes)`。完成时由后端回填，含义因后端而异 |
| `tags[]` | 批接收中各项的后端匹配标签，普通 NET 来源是资源中 `remoteRank` |
| `mhandles[]` | 各地址对应的已注册句柄，后端用它读写对应区域 |
| `requestPtr` | 普通 NET 成组接收时在组首项的请求数组里选的位置，由该组阶段的相对进度取模 |
| `done`（`Test` 输出） | 本次后端检查完成与否。它使代理增量更新持久的 `sub->done` 或中间阶段计数 |
| `totalSize`（NET 接收代理） | 汇总完成检查返回的值，主流程用大于 0 判断是否有数据需要进一步做可见性处理 |
| `CollNet::group` | 代理子项打包组号，`s/COLLNET_GROUP_NSUBS` |
| `CollNet::startChannel` | 当前打包组的起始子项位置，`group*COLLNET_GROUP_NSUBS` |
| `CollNet::totalSize` | 同组子项个数乘每项的固定打包字节量，除元素字节数后给插件计数 |
| `ncclIbMultiSend::slot` | 后端控制匹配记录的行号。该槽与 GPU 协议槽有各自的进度及数组深度 |
| `ncclIbMultiSend::q` | 当前发送队列对下标，遍历 `comm->nqps` |
| `ncclIbMultiSend::r` | 当前匹配批的请求项下标 |
| `ncclIbMultiSend::align` | 编译路径用 128 字节对齐队列对分片 |
| `ncclIbMultiSend::chunkSize` | 同一请求按队列对划分的候选字节块，`roundUp(ceil(send.size/nqps),128)` |
| `ncclIbMultiSend::length` | 本队列对实际需要读取的字节数，从剩余请求数据与候选块取小值 |
| `ncclIbMultiSend::wr_id` | 拼入各发送请求在请求池中的索引，完成队列用它找到须减少 `events` 的请求 |
| `ncclIbMultiSend::immData` | 单项发送时携带完整字节数，多项发送时每项标记是否有数据 |
| `req->send.offset` | 当前后端请求内部的字节进度，下一队列对从原首地址加它开始 |

[普通 NET 槽和请求](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2411-L2710) · [共享池位置](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L1184-L1198) · [组接收与发布](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2976-L3513) · [CollNet 组请求](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/coll_net.cc#L1980-L2049) · [InfiniBand 队列对分片](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net_ib.cc#L2887-L3040)

#### 看回调条件能判断哪个状态还差一步

| 局部变量或条件 | 读到的值代表什么 | 会改变下一步什么 |
| --- | --- | --- |
| `sendProxyProgress::buffSize` | 候选量，先取 `stepSize*sliceSteps`，再以 `sub->nbytes` 截短 | 本版此局部量计算后未被发送路径用作请求长度。真正在 `Isend` 使用的是 `size=sizesFifo[buffSlot]` |
| `recvProxyProgress::recvComm` | 当前正整理的后端接收通信对象 | 若后续子项持有相同 `netRecvComm`，可排进同一连续组。它与子任务里的 rank、`channelId` 是不同维度 |
| `recvProxyProgress::next / nextRes / temp` | 找到的下一候选子项下标、它的资源、交换两个子项的临时对象 | 把相同后端接收对象的任务组织到一起。组内位置可能变化，固定的对端、通道编号仍保存在各子项中 |
| `sendProxyProgress::recvTail` | 指向本地发送连接上由 GPU 写的生产进度地址 | 普通 Simple 分支要求值跨过要发送的绝对步，才取尺寸并准备提交 |
| `sendProxyProgress::ready` | 这次尝试提交的协议内容是否可用 | Simple 的实际就绪门槛先由 `sizesFifo/recvTail` 检查；LL/部分 LL128 还可能因行标记未到而把 `ready` 清零 |
| `nFifoLines` / `flag` | 需要验证的协议行数，以及这些行当前应有的步标记 | 代理遍历行。LL 的 `f1/f2` 是当前行两个标记位置，任何一个不匹配都等下一次推进 |
| `sendHead` | 发端发送回调写的是 GPU 可复用空间的进度位置；接收回调末段读同方向接收 GPU 发布的消费位置 | 发端专用缓冲在网络完成后更新 `head`。收端用 `head` 判断多少接收空间已经读走 |
| `recvProxyProgress::useGdr` | 接收完成后，在这一批子项里是否出现了 GPU 直达缓冲 | 和协议、数据有无一起决定是否需要进一步使数据对 GPU 可见 |
| `recvProxyProgress::request` | 向 GPU 发布前，对应位置是否仍有要等待的后端可见性请求 | 若有，`Test` 成功才写 `recvTail`；若为空，按源码可进入发布 |
| `recvProxyProgress::recvTail` | 接收 GPU 等待的数据就绪地址，可能选 GDRCopy 同步映射 | 写入绝对进度 `base+transmitted` 后，GPU 才能据此消费这片 Simple 数据 |
| `wc_store_fence()` | 进度地址若是 GDRCopy 映射，CPU 写后需要把写合并缓冲的更新提交 | 保证设备一侧可以看到这次进度通知 |
| `args->subs[sub].profilingEvents[step%8]` | 性能分析为一个子项的相对步保存事件位置 | 开始、等待网络、等待 GPU 或完成时填入各阶段时间戳。这个事件记录可帮助读日志，数据是否完成仍由真实请求和进度决定 |

[发送长度与协议就绪](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2471-L2649) · [接收分组](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L2976-L3063) · [接收完成、可见性与回收](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/transport/net.cc#L3259-L3513) · [性能事件保存的位置](https://github.com/maxiaoxuxu/nccl2.12.12.1/blob/ace0cc995277ceeeb48dc404073c561ba5630a45/src/misc/profiler.cc#L141-L171)

</details>

<a name="7-对照旧章节时先确认这几个场景"></a>

## 9. 源码阅读入口和变量查找顺序

[返回阅读目录](#chapter14-reading-directory)

下面按入口字段找它的写入点和下一位读取者。查到协议缓冲或网络请求时，可以接到 [第 10 节的端到端步骤](#chapter14-end-to-end)。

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

