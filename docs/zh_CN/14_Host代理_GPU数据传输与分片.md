# NCCL 2.12.12 的 Host 提交、GPU 数据切分与 Proxy 传输

先跟着 Ring AllReduce + Simple 切一段真实长度的输入，算完地址后再看这些参数怎样从 Host 传进 GPU，数据怎样从 GPU 交给网络。第 4 节在同一份输入上换算法和协议。各节的展开项对应进一步追源码时要看的图和细节。

想查这里用到的协议缓冲由谁申请、申请几个、如何注册及设备如何获得地址，见 [第 15 章 四种 Transport 的中转缓冲区与 GPU 接收](15_四种Transport中转缓冲区与GPU接收.md)。

本页以指定分析分支的 `1afcc022ccfec3a65884f429401d34b3927d2a8a` 为源码定位点。数值依据源码推导，算法、协议、通道与线程数是为对照而固定的示例条件。普通 NET 时序以本版内置 IB 后端为例。

## 1. 从整段输入看到每块、每片

每个 rank 输入 **4,197,804 个 float（16,791,216 字节）**。设有 4 个 rank、2 个通道，使用 x86-64 主机上默认的 4 MiB Simple 协议缓冲和 288 个设备线程。图中的区间 [0, 262,144) 从第 0 个元素起取 262,144 个元素，右边界留给下一段。

![Ring Simple 的首轮八块、首块两片与尾块有效区间](proxy-data-diagrams/data-ring-simple.svg)

| 看图中的哪一层 | 源码变量 | 代入这一份数据 |
| --- | --- | --- |
| 整段输入 | `args->sendbuff`、`args->count` | 输入张量地址，从这里起有 4,197,804 个 float |
| 一轮该从哪里开始 | `loopSize`、`gridOffset` | 2 个通道 × 4 个块 × 524,288 = 4,194,304 个元素。两轮的起点依次为 0、4,194,304 |
| 一轮给每个通道哪些块 | `bid`、`chunk` | `bid` 选这一操作的第几个通道，`chunk` 选环内第几个块。Simple 的首轮把逻辑通道 0 的四块放在前面，逻辑通道 1 的四块接在后面 |
| 某个块的地址区间 | `chunkSize`、`realChunkSize`、`offset`、`nelem` | 基准块长是 524,288。第一轮实际用于排地址的块长仍为 524,288，第二轮是 512。`offset` 是该块在用户张量里的起点，`nelem` 再按输入末尾截取有效元素 |
| 这块数据按几次处理 | `SlicePerChunk`、`StepPerSlice`、`sliceSize` | 每个块安排两片，各推进 2 个连接 step。原语用 sliceSize 计算每片长度，再按块内剩余元素截短。首块两片各取 262,144 个元素 |

设备先把缓冲容量换成元素数。一槽是 4 MiB ÷ 8 = 524,288 字节，也就是 131,072 个 float。一次块传递预留 4 个 step，所以 `chunkSize = 131,072 × 4 = 524,288` 个元素。Ring Simple 用 `offset = gridOffset + (bid × nranks + chunk) × realChunkSize` 找这块的首地址。

**读第一轮。** 4 个 rank 让每个通道排 4 个环内块。通道逻辑编号 0 对应前四块，通道逻辑编号 1 对应后四块。以通道逻辑编号 1、环内块号 2 为例，首轮块起点是 `(1 × 4 + 2) × 524,288 = 3,145,728`。

**读第二轮。** `gridOffset` 按第一轮基准跨度移到 4,194,304，剩 3,500 个元素。均分给 8 个块后向上取整得 438，再按 512 个元素对齐，`realChunkSize` 变成 512。这里的 512 来自 `(nthreads - 32) × 8 ÷ 每元素字节数`，其中 32 是一个 warp 的线程数。第二轮的第七块是 `bid=1, chunk=2`，起点为 4,197,376，实际还剩 428 个元素。原语先把 `sliceSize` 算成 8,192 个元素（协议给出的最小初值），到第一片时再按剩余的 428 裁短。第二片已经没有剩余元素。两片实际分别登记 1,712 和 0 字节，各推进 2 step。第八块起点已经超出输入，两片的有效数据都为 0，同样按两片推进。

<details>
<summary>沿源码追踪末轮的 428 个元素</summary>

![跟源码计算第二轮首发块并追踪 428 个元素怎样到发送 Proxy](proxy-data-diagrams/ring-simple-tail-flow.svg)

这张尾块图取 rank 3 的发送路径。选它是因为本例 `runRing` 在每轮就用 `modRanks(ringIx + nranks - 1)` 计算首发块号，rank 3 算出的正是环内块号 2。处理到第二轮之前，这个方向已推进 24 step。对 8 取余后，第二轮的首个 slice 又落在槽 0。GPU 在 `waitPeer` 里先检查发送空间，再登记长度。有效数据写完后，`postPeer` 推进 `tail` 使代理可以发。第二片登记长度为 0 后仍按协议走进度，和槽尚未登记时的 -1 有不同含义。

</details>

源码：[基准块长、每轮起点、实际块长与地址](../../src/collectives/device/all_reduce.h#L168-L250) · [首发块的选择](../../src/collectives/device/all_reduce.h#L271-L284) · [块内分片与空片推进](../../src/collectives/device/prims_simple.h#L577-L698)。

## 2. Host 怎样把任务交给 GPU

![Host 工作项字段、设备取队列与内联路径](proxy-data-diagrams/host-work-to-device.svg)

**Host 先提交任务描述，GPU 读到描述后再访问原来的输入缓冲。** 以 Ring AllReduce + Simple 为例，`ncclAllReduce` 把应用传入的指针和元素数放进 `ncclInfo`。`computeColl` 把指针与元素数写进设备工作项 `ncclWorkElem`，也写入为本操作选好的通道数、线程数对应的 `header.nWarps`，以及用于分派算法和协议的 `header.funcIndex`。本例中的 `sendbuff` 已指向应用准备的 GPU 数据，工作项携带的是这个地址。

`ncclEnqueueCollKernel` 为每个逻辑编号 `bid` 选实际 `channelId`，把工作项写到对应的 `workFifo`。设备上 `ncclKernel` 用 `blockIdx.x` 选通道，经 `workFifoDev` 把工作项读进共享内存 `ncclShmem.work`。通道 0 的首个工作项满足内联条件时，设备可从 kernel 参数 `first` 读到它。两条路径最终都按 `funcIndex` 分派，`RunWork` 再把一个设备工作项作为 `args` 送给相应的算法实现。

本次选中的通道与通信器是两份来源。设备算法从 `args->nChannels` 和 `args->bid` 读本次操作的分块信息，从 `ncclShmem.comm.nRanks` 得到局部变量 `nranks`，同时读取初始化准备的协议缓冲容量和当前通道的邻居。对普通 NET 连接，Host 还按实际 `channelId` 单独发布代理任务，代理的 `nsteps` 和随后的 GPU 读地址各有自己的来源。

源码：[Host 组装工作项](../../src/enqueue.cc#L1501-L1534) · [准备内联首项](../../src/enqueue.cc#L1923-L1958) · [通道号和任务入队](../../src/enqueue.cc#L2978-L3069) · [GPU 工作项取出和分派](../../src/collectives/device/common.h#L528-L628) · [GPU 算法接收 work 元素](../../src/collectives/device/common.h#L284-L306) · [初始化设备通道和通信器](../../src/init.cc#L633-L663)。

| Host 算出的信息 | 传到哪里 | 之后用来做什么 |
| --- | --- | --- |
| `info->count`、`info->nBytes` | `info->count` 成为 `work->count`，GPU 在 `args->count` 看到。`info->nBytes` 留给 Host 做规划 | GPU 按元素定输入边界。Host 按字节估算需要多少轮 |
| `nChannels`、`bid`、`header.funcIndex` | `computeColl` 填通道数和函数编号，`ncclEnqueueCollKernel` 给每个 work 填逻辑编号 | GPU 用 `funcIndex` 进入对应算法和协议，用 `nChannels` 和 `bid` 确定本次操作的地址分区 |
| `proxyOp->channelId`、`proxyOp->nsteps` | 在实际通道的连接上登记，由 Proxy 接收 | 第一个字段定位收发连接。第二个字段给出一条连接的一个方向需要推进多少 step |

本例 Host 按字节算出两轮。每轮一个发送方向有 6 次块传递，一个接收方向也有 6 次。一次块传递用 4 个 step，因此在有 Proxy 的该连接方向上预算为 **2 × 6 × 4 = 48 step**。GPU 自己用元素数算第 1 节的地址和边界。

<details>
<summary>展开 Host、GPU、Proxy 总流程图</summary>

![从 Host 算计划、GPU 算地址到 Proxy 读协议状态的实际执行流程](proxy-data-diagrams/split-levels.svg)

Host 提交时为每个逻辑分块选一个真实通道。`ncclEnqueueCollKernel` 用 `channelId` 找连接，按传输类型保存代理任务，并把带 `bid` 的设备任务入队。`ncclEnqueueHostSetup` 先通过 `ncclProxyStart` 发布代理任务，应用线程接着调用 `ncclLaunchKernel`。设备端和代理端各按自己的进度执行，跨机发送在协议缓冲、字节数和就绪标记处交接。

源码：[API 入口和普通调用顺序](../../src/enqueue.cc#L3748-L3827) · [Host 生成两份参数](../../src/enqueue.cc#L1909-L1925) · [Host 选通道及发布](../../src/enqueue.cc#L2978-L3166) · [GPU 选择工作项和分派](../../src/collectives/device/common.h#L528-L628)。

</details>

## 3. GPU 怎样把用户分片写进协议缓冲

![GPU 从用户缓冲读取两个分片，再写到协议缓冲的槽 0 和槽 2](proxy-data-diagrams/device-slices-to-fifo.svg)

**看 GPU 从哪里读和往哪里写。** `prims.send(offset, nelem)` 进入 `genericOp`。以首轮第一块为例，两片分别读输入张量的 `[0, 262,144)` 和 `[262,144, 524,288)`。若环顺序为 0、1、2、3，rank 1 第一个发送的就是通道内块号 0。张量的下标用于从用户缓冲读取。写进协议缓冲的起点则按连接进度 `step % NCCL_STEPS` 选槽。本例从 step 0 开始，两片分别从槽 0 和槽 2 写入。

每片真正处理的顺序是先由 `waitPeer` 等到发送空间并登记 `sizesFifo`，GPU 再搬数据，最后由 `postPeer` 更新发送连接的 `tail`。第一片写完发布 `tail=2`，第二片写完发布 `tail=4`。接收端使用的是自己的接收连接。普通 NET 的 Simple 接收要等对应的 `tail` 到达所需进度，GPU 才读对应槽，完成后更新接收连接的 `head`。

源码：[GPU 等槽、登记长度和选缓冲](../../src/collectives/device/prims_simple.h#L318-L388) · [处理 slice 并推进连接](../../src/collectives/device/prims_simple.h#L577-L698) · [发送端加载 head 和 tail](../../src/collectives/device/prims_simple.h#L1104-L1127) · [接收端使用的 head 和 tail](../../src/collectives/device/prims_simple.h#L1007-L1039)。

这一节涉及三个不同的单位。用户张量的地址用 float 元素编号。专用协议缓冲用 `step % NCCL_STEPS` 选槽，槽内地址按协议槽容量计算。`sizesFifo[slot]` 填字节数。共享模式则用 `offsFifo[slot]` 给出的字节偏移定位共享区。

<details>
<summary>展开两端 Simple 的发送、接收与回收时序</summary>

![Simple NET 收发时序](proxy-data-diagrams/simple-sequence.svg)

以下以一条专用 NET 连接为例。发送端和接收端各有自己的 `sendMem`、`recvMem` 和进度。图中的绿线表示 NIC 搬运 payload。虚线表示请求、`head` 或 `tail` 通知。

| 所在端 | 谁读取 | 谁更新 | 变量含义 |
| --- | --- | --- | --- |
| 发送端 | GPU 的 `RoleWaitSend` | 发送 Proxy | `head` 表示已有多少旧发送空间可以复用。GPU 等 `head+8 >= step+StepPerSlice` |
| 发送端 | 发送 Proxy | GPU 的 `RoleWaitSend` | `sizesFifo[slot]` 给本次请求的字节数，可能是 0。它在 GPU 搬数据前写入，所以 Proxy 还要等 Simple 的 tail。值 `-1` 表示待发布。请求成功接受后 Proxy 将它清回 `-1` |
| 发送端 | 发送 Proxy | GPU 的 `RolePostSend` | `tail` 表示 GPU 生产到的绝对 step。GPU 走搬运、屏障和必要的 system fence 后，由 Post 角色发布 |
| 接收端 | GPU 的 `RoleWaitRecv` | 接收 Proxy | `tail` 表示多少数据已发布给 GPU。Simple 等 `tail >= step+StepPerSlice` |
| 接收端 | 接收 Proxy | GPU 的 `RolePostRecv` | `head` 表示 GPU 已完成消费的绝对进度，可推进接收缓冲回收 |

每次运行任务，Proxy 以 `base=ROUNDUP(resources->step, chunkSteps)` 对齐连接的历史进度。GPU Simple 原语用相同的 chunk 步宽对 `conn->step` 向上对齐。对普通数据槽，物理地址为 `buffer + (base+relativeStep)%8 * stepSizeBytes`。共享模式在数据槽下标处取 `offsFifo`，再用偏移定位共享池。`step` 是连接的累计进度，`slot` 是循环数组下标。发送请求数组用绝对 step 取模，接收的成组请求数组用组首项的相对 step 取模。把这两个下标混用会读错 request。

</details>

## 4. 换算法或协议后，同一段输入怎么切

继续用 4,197,804 个 float、4 个 rank、2 个通道。这里假设两个节点各有两个 rank，Ring LL 用 512 个设备线程，Ring LL128 用 640 个设备线程，Tree 的深度为 2，CollNet 机内有两个负责集合网络通信的 head。各组合的基准块长、地址布局和连接步数可直接对照。

| AllReduce 组合 | 首轮通道 0 的第一块有效元素数 | 设备基准轮跨度（元素） | Host 预算轮数 | 每条有效代理连接方向的总 step |
| --- | ---: | ---: | ---: | ---: |
| Ring + Simple | 524,288 | 4,194,304 | 2 | 48 |
| Ring + LL | 8,192 | 65,536 | 65 | 390 |
| Ring + LL128 | 144,000 | 1,152,000 | 4 | 24 |
| Tree + Simple | 131,072 | 262,144 | 17 | 17 |
| Tree + LL | 8,192 | 16,384 | 257 | 257 |
| Tree + LL128 | 18,000 | 36,000 | 117 | 117 |
| CollNet + Simple | 32,768 | 131,072 | 33 | 33 |

表里的“通道 0”是图中的通道逻辑编号 `bid=0`。这版源码只有 AllReduce 可选 Tree 或 CollNet，CollNet 数据面只支持 Simple。下面各图沿用同一个读法：先看一轮跨度，再看通道和块号，最后看块内的分片或协议装填。

源码：[算法与协议支持组合](../../src/graph/tuning.cc#L546-L591) · [方向与连接选择](../../src/proxy.cc#L1109-L1163)。

<details>
<summary>Ring AllReduce 的 LL 与 LL128 数据切分图</summary>

![Ring LL 的通道交错地址、协议行和尾块有效区间](proxy-data-diagrams/data-ring-ll.svg)

一个 65,536 字节的物理槽只能容纳 32,768 字节有效数据，因为每个 16 字节行要放两个标记。把有效数据容量除以 4，得到首轮每块 8,192 个 float。通道逻辑编号 0 和 1 先分别拿环内块号 0 的两段，再拿环内块号 1 的两段。对同一份输入，这与 Ring Simple 按通道连续排列的顺序不同。

末轮从 4,194,304 开始。Ring LL 用 `nthreads × (8 ÷ 每元素字节数)` 算对齐粒度，本例是 1,024 个元素。末轮 `realChunkSize=1,024`，前三块各搬 1,024 个元素，第四块搬 428 个，后四块为空。Ring AllReduce 设备当场算出这个值。Host 的 LL 分支虽然还会写 `work->lastChunkSize`，此处的 Ring AllReduce 并不读它。

源码：[Ring LL 对齐与地址排列](../../src/collectives/device/all_reduce.h#L168-L250) · [LL 行长度和发送登记](../../src/collectives/device/prims_ll.h#L283-L305) · [LL 原语换算行数](../../src/collectives/device/prims_ll.h#L980)。

![Ring LL128 的通道交错地址、协议分组和尾块有效区间](proxy-data-diagrams/data-ring-ll128.svg)

地址排列与 Ring LL 相同，各块有效容量变成 144,000 个 float。第一块分给多个 warp 处理，它们共用本次连接的那个协议 step。图中的 `DataEltPerSlice` 和 `WireWordPerSlice` 只是在描述 warp 的装填单位。首块有 300 组，每组传 2,048 字节，其中包含行末标记。发送 Proxy 看到的是一个 614,400 字节的请求。

末轮从 3,456,000 开始。对齐粒度为 `nthreads × (60 ÷ 每元素字节数) ÷ 2`，本例是 4,800 个元素。实际排块时采用 96,000 个元素，末块只能取 69,804 个。同一个公式里的 `min` 让首轮仍用基准块长 144,000。

源码：[Ring LL128 对齐与地址排列](../../src/collectives/device/all_reduce.h#L168-L250) · [warp 装填与登记请求字节数](../../src/collectives/device/prims_ll128.h#L961-L1129)。

</details>

<details>
<summary>Tree AllReduce 的 Simple、LL 与 LL128 数据切分图</summary>

![Tree Simple 每通道一块与尾轮截断](proxy-data-diagrams/data-tree-simple.svg)

本例 `tree.depth=2`。Host 从 524,288 字节候选块开始算，消息字节数除以“2 个通道乘候选块字节数”后取整数为 16，正好达到第一层缩减门槛 `tree.depth × 8`。候选块因此保留，除以 4 转成 131,072 个元素，写给设备的 `work->lastChunkSize`。同一个字段在此表示 Tree 的基准块长。这个例子总输入大于一轮跨度，因此未触发设备给极小消息另对齐块长的分支。

对同一个通道，各 rank 按同样的 `offset` 拿输入。上行合并该地址的各 rank 贡献，下行把同一个地址的最终结果传回。用 `tree.up` 找父节点、用 `tree.down[]` 找孩子。有 NET 的树边才交给普通网络 Proxy。根、叶、中间 rank 的操作不同。`runTreeSplit` 中 `nthreadsSplit` 是非根的 GPU 线程块里，上行和下行线程组的分界。源码在特定 CUDA 版本及目标架构上为 Simple 选 `runTreeUpDown`，先跑完整个上行循环，再跑下行循环。

源码：[树深度](../../src/graph/connect.cc#L512-L598) · [Host 块长缩减](../../src/enqueue.cc#L1567-L1575) · [TreeSplit](../../src/collectives/device/all_reduce.h#L696-L907) · [Simple 设备入口](../../src/collectives/device/all_reduce.h#L936-L957)。

![Tree LL 每通道一块、协议行及尾轮截断](proxy-data-diagrams/data-tree-ll.svg)

首轮两个通道分别处理 8,192 个元素。Tree 仍是每通道一块，所以首轮整个张量只覆盖 16,384 个元素。每条有效树边的同一方向，每轮处理一个块。在本例中总共 257 轮，代理每条有效连接方向推进 257 step。

设备使用 LL 每个 step 的有效容量确定块长。最后一轮，通道逻辑编号 0 仍从 4,194,304 开始，实际只有 3,500 个元素。通道逻辑编号 1 的预定起点已越过输入末端。

源码：[TreeSplit 中 LL 基准块长和地址](../../src/collectives/device/all_reduce.h#L696-L799) · [LL 行装填](../../src/collectives/device/prims_ll.h#L980-L1060)。

![Tree LL128 设备块长、协议分组和尾轮截断](proxy-data-diagrams/data-tree-ll128.svg)

Host 依据节点数 `nNodes=2` 和每节点 rank 数 `ppn=2` 计算缩减门槛。候选块从 614,400 字节依次减半到 307,200、153,600、76,800。扣行标记后，得到 72,000 字节有效容量，写给 GPU 的 `lastChunkSize` 是 18,000 个元素。它决定各通道在张量里从哪里访问下一块。`stepSize` 在普通 NET 上仍为 614,400 字节物理槽容量。

装填 18,000 个 float 时，要用 38 个 warp 分组。最后一组只用一部分，协议仍按整组登记，所以发送登记是 77,824 字节，落在该 614,400 字节槽内。这里能分别看到 **Host 候选块 76,800 字节、实际用户数据 72,000 字节、发送登记 77,824 字节，以及物理槽容量 614,400 字节**。

源码：[Tree LL128 块长](../../src/enqueue.cc#L1599-L1618) · [设备使用 lastChunkSize](../../src/collectives/device/all_reduce.h#L696-L744) · [LL128 发送字节向上取整](../../src/collectives/device/prims_ll128.h#L1083-L1092)。

</details>

<details>
<summary>CollNet AllReduce 的 Simple 数据切分图和插件请求</summary>

![CollNet Simple 按通道与 head 排列的用户块及尾轮](proxy-data-diagrams/data-collnet-simple.svg)

两个 head 让每个通道排两段。Host 的 `chunkSize` 从 524,288 字节缩成 131,072 字节，设备的 `lastChunkSize` 得到 32,768 个元素。机内 `headRank=0` 处理通道块的前一段，`headRank=1` 处理后一段。通道逻辑编号 1 的首段起点是 65,536。每个节点的对应 head 对同一段地址做机内归约。

设备原语用 `up[]` 找本机其他 head，用 `down[]` 找当前 head 下挂的本机 rank。`shift` 改变机内遍历顺序。`collTree.out` 是连接集合网络插件的虚拟 peer。机内线程组分发分片，head 归约后把本段交给集合网络。发送方向使用该虚拟 peer 的 connector 索引 1，接收方向使用索引 0。

CollNet 接收 Proxy 先在 `reqFifo` 登记返回结果的地址。发送 Proxy 看到 GPU 侧 `sizesFifo` 与 `tail` 就绪后，将同一组的子项按 `args->chunkSize` 排成连续空间，由 `collNetIallreduce` 提交给集合网络插件。一子项在本例预留 131,072 字节，插件可能把多个子项放在一次调用里。节点收到结果后，机内再向 GPU 回送并按原地址拼好输出。

![跨两个节点的同一 head 分片如何经插件归约](proxy-data-diagrams/collnet.svg)

源码：[head 及深度定义](../../src/graph/connect.cc#L689-L771) · [Host 块长缩减](../../src/enqueue.cc#L1576-L1584) · [GPU CollNet 地址与线程组](../../src/collectives/device/all_reduce.h#L1080-L1360) · [代理提交插件请求](../../src/transport/coll_net.cc#L1931-L2074)。

</details>

<details>
<summary>Ring 与 Tree 如何沿拓扑传递同一块</summary>

每个通道的一轮有 6 次发送和 6 次接收，分别算各方向的进度。图只跟通道逻辑编号 0、环内块号 0。假设环顺序为 rank 0、1、2、3、再回到 rank 0，rank 1 首先拿自己的输入贡献发出，随后三个 rank 依次加本地贡献，最后再把完整结果传回其他 rank。`ring.index` 使不同 rank 按不同块起发，`ring.prev` 和 `ring.next` 给出收发邻居。

![通道0的环内块0怎样沿环归约和分发](proxy-data-diagrams/ring-chunk.svg)

![同一个 Tree 块如何上行归约和下行分发](proxy-data-diagrams/tree.svg)

</details>

## 5. Proxy 怎样拿到发送长度并发给网络

普通 NET 的发送 Proxy 从连接槽位取登记字节数，按协议判断就绪，再尝试提交给后端。下表把协议缓冲的物理大小与真正容纳的输入数据分开。LL 和 LL128 在缓冲里还要给标记留空间。CollNet 的 Simple 路径在第 4 节另有图示。

**ARM 指主机 CPU 架构。** 例如 NVIDIA Grace 是 ARM64 主机 CPU，常见的 Intel Xeon 和 AMD EPYC 服务器使用 x86-64 主机 CPU。GPU 型号和 GPU 的 CUDA 计算能力另外判断。这版 NCCL 的 `computeBuffSizes` 通过 `ncclTopoCpuType` 读取拓扑里的 CPU 类型。类型为 `NCCL_TOPO_CPU_ARCH_ARM` 时，Simple 默认缓冲为 1 MiB，其余类型走 4 MiB 的默认分支。`NCCL_BUFFSIZE` 可以覆盖 Simple 的默认值。这个分支只修改 Simple 的默认值，LL 和 LL128 的默认值各自独立。

因此，一个 Simple 缓冲按 8 个物理槽计算时，x86-64 默认每槽 512 KiB，ARM64 默认每槽 128 KiB。第 1 节按 x86-64 默认值演算。连接最终使用哪块内存、是否共享缓冲，还要看 transport 的分支。[默认值与环境变量](../../src/init.cc#L1053-L1145) · [从拓扑取 CPU 类型](../../src/graph/topo.cc#L2177-L2182) · [XML 的 CPU 架构名称映射](../../src/graph/topo.cc#L1342-L1345)。

| 项目 | Simple | LL | LL128 |
| --- | --- | --- | --- |
| 默认协议缓冲容量（用于计算槽大小） | 非 ARM 主机 4 MiB，ARM64 主机 1 MiB | 512 KiB | 4,800 KiB |
| 一物理 step 的容量 | 非 ARM 主机 512 KiB，ARM64 主机 128 KiB | 64 KiB | 600 KiB |
| 一 step 的用户 payload 容量 | 与物理容量相同 | 32 KiB | 562.5 KiB |
| 缓冲内容 | 连续用户数据 | 每 16 B 是 `data1, flag1, data2, flag2`，每项 4 B | 每 128 B 行有 15 个 64-bit 数据字和 1 个 64-bit flag |
| 发送 Proxy 看什么 | `size != -1` 且 `tail > base+transmitted` | `size != -1` 且扫描涉及的行，两个 flag 都须等于 `NCCL_LL_FLAG(base+transmitted+1)`。此分支不要求 tail | `size != -1` 且 tail 已推进；发送缓冲在 host 时再检查每行末 flag 等于 `base+transmitted+1`。GDR 时 Proxy 省去该 CPU 扫描 |
| 接收 GPU 看什么 | 由接收 Proxy 发布的 tail | 每个待读行的两个 flag 都匹配 `NCCL_LL_FLAG(recvStep+1)` | 负责 flag 的线程比较本轮标记，warp 用 `__any_sync` 判断是否重读 |
| 通常写入 `sizesFifo` 的字节数 | `有效元素数*sizeof(T)` | 按 8 B payload 行向上取整，再乘每行 16 B。标记清理轮可登记整物理 step | 按 warp 的 1,920 B payload 分组向上取整，再乘每组 2,048 B wire 空间 |

`flag` 携带当前连接的 step 代号，用来区分循环缓冲上一圈的旧数据。`head` 继续负责空间复用。LL/LL128 的接收 GPU 看到网络写入的正确行标记后就可以开始消费。接收 Proxy 仍会跟踪请求和回收槽位。LL128 内部的 `DataEltPerSlice`、`WireWordPerSlice` 描述 **单个 warp 每次处理的载荷与连同标记的空间**。一个协议 step 可有多个这样的 warp 单位，整个 Primitive 调用仍对本方向连接推进 1 step。

源码：[默认缓冲大小](../../src/init.cc#L1053-L1142) · [常量与行结构](../../src/include/devcomm.h#L124-L271) · [协议 payload 与 grain](../../src/collectives/device/primitives.h#L42-L215) · [LL](../../src/collectives/device/prims_ll.h#L283-L338) · [LL128](../../src/collectives/device/prims_ll128.h#L961-L1129) · [发送代理协议判定](../../src/transport/net.cc#L2543-L2649)。

CollNet 也看 `sizesFifo` 和 `tail` 来判断 GPU 是否准备好。插件调用的 `totalSize` 按本组子项数 × `args->chunkSize` 计算。以图中的尾轮子项为例，GPU 有效读取 3,500 个 float，代理仍用每子项 131,072 字节的固定块长组批。

<details>
<summary>展开协议缓冲位置、发送和接收 Proxy 的推进字段</summary>

![NET 数据经过协议缓冲，Proxy 负责网络请求](proxy-data-diagrams/buffers.svg)

| 路径 | 发送缓冲和接收缓冲在哪里 | payload 怎样移动 |
| --- | --- | --- |
| 普通 NET，GDR 关闭 | 两端各自的 GPU 可访问 host memory | 发送 GPU 写本机 host 协议缓冲；IB NIC 从该缓冲 DMA 读，经网络写到远端 host 协议缓冲；远端 GPU 读缓冲 |
| 普通 NET，GDR 开启 | 按发送和接收方向分别判断。Simple、LL128 的专用发送缓冲可在 GPU 内存；LL 专用发送缓冲固定在 host memory。接收端 `useGdr` 为真时，专用协议缓冲可在 GPU 内存 | GPU 写入本端协议缓冲，NIC 按注册地址 DMA 读写；两端落点可分别为 host 或 GPU memory |
| NET 共享缓冲 | 常见于无拓扑 graph 的普通跨机 Send/Recv。根据 `useGdr` 取 host 或 GPU 共享区，普通共享池只给 Simple 分配数据缓冲 | Proxy 分配共享位置并写 `offsFifo[slot]`，GPU 原语按这个字节偏移访问 |
| 同机 GPU P2P / SHM | 对端 GPU 可访问的映射 / 两端 GPU 可访问的共享主机页 | GPU 原语直接访问相应缓冲。普通 P2P/SHM transport 的数据推进回调为空，初始化仍可能用服务线程设置资源 |
| NET/Socket | 后端使用可供 CPU 访问的缓冲 | CPU 执行 socket 的收发推进，按照 TCP 字节流搬运。这个后端没有 verbs QP 和 IB WQE |

`sendbuff` 和 `recvbuff` 是应用交给 GPU 的用户张量指针。`conn->buffs[protocol]` 是当前连接的协议缓冲。`connectMap` 让 GPU 和 CPU/后端得到适用自己的地址。`mhandles[protocol]` 是这段协议缓冲的网络注册句柄，既用于提交请求，也让后端确定访问权限。普通 NET 的 GDR 指 NIC 能直接访问 GPU **协议缓冲**，在这条路径里仍由 CPU 调用网络后端发请求。Simple 函数名里的 `direct` 则表示设备原语可尝试直接指针路径，由实际连接标志决定。PXN 可以让发送请求交给同机另一 rank 的 Proxy，并用它对应的网络出口与缓冲映射。

源码：[NET setup](../../src/transport/net.cc#L535-L567) · [连接控制字段](../../src/transport/net.cc#L876-L889) · [发送缓冲位置与注册](../../src/transport/net.cc#L1676-L1763) · [接收缓冲位置与注册](../../src/transport/net.cc#L1970-L2041) · [P2P](../../src/transport/p2p.cc#L1017) · [SHM](../../src/transport/shm.cc#L514) · [Socket progress](../../src/transport/net_socket.cc#L1590-L1684)。

| 推进方向 | 字段 | 在哪一步增加 `sliceSteps` |
| --- | --- | --- |
| 发送 | `sub->posted` | 许可发送侧使用一个 slice。共享模式先写 `offsFifo`，更新 `head=base+posted-8` 交给 GPU；专用模式先记代理窗口 |
| 发送 | `sub->transmitted` | GPU 就绪后 `ncclNetIsend` 真正返回了非空 request |
| 发送 | `sub->done` | `ncclNetTest` 确认发送 request 完成。专用模式此时推进发送端的 head |
| 接收 | `sub->posted` | `ncclNetIrecv` 已返回非空 request，接收端的接收地址已交给后端 |
| 接收 | `sub->received` | 接收 request 完成；Simple + GDR 且该批实际长度大于 0 时执行可见性处理 |
| 接收 | `sub->transmitted` | 必要的 flush 已完成，发布接收端的 tail，GPU 可以通过 Simple 等待 |
| 接收 | `sub->done` | 观察到 GPU 消费后更新的 head，才能释放该片接收空间 |

`maxDepth=min(8, 16/nsubs)` 控制普通 NET 代理的在途窗口。`nsubs` 是同一 ProxyArgs 中的子任务数。`groupSize` 是同一 `netRecvComm` 且不超过后端 `maxRecvs` 的批接收项数。它们的单位都是子任务个数。`args->done` 累加已结束的子任务，`sub->done` 则累计该子任务的 FIFO step。`args->idle` 表示本轮回调有没有推进，`requests[]` 存异步请求句柄，`opCount` 用于关联操作和队列顺序。每个子任务完成后，`resources->step` 更新为 `base+nsteps`，留给连接上的下一项工作。

IB 内部的 `ncclIbIrecv` 提交接收完成通知所需的 WR，再把目标地址、rkey、长度和 tag 发布到发送侧 IB FIFO。`ncclIbIsend` 对上匹配项后，经过 `ncclIbMultiSend` 提交 RDMA Write，最后的 WR 带 Immediate。接收侧 Simple GDR 的可见性有两条路。配置了 `gdcFlush` 时读映射地址，否则调用 `ncclNetIflush` 等后端完成。内置 IB 的可选 flush 使用本地自连 QP 发 RDMA Read。接收完成、GPU 可见、GPU 已消费分别对应三个不同事件。图中发送和接收两端的 Test 属于独立路径，完成先后由实际运行决定。

源码：[GPU waitPeer 与 sizesFifo](../../src/collectives/device/prims_simple.h#L318-L388) · [GPU 搬运与发布](../../src/collectives/device/prims_simple.h#L577-L695) · [NET sendProxyProgress](../../src/transport/net.cc#L2411-L2710) · [NET recvProxyProgress](../../src/transport/net.cc#L2976-L3513) · [IB MultiSend](../../src/transport/net_ib.cc#L2837-L3039) · [IB Irecv 与 flush](../../src/transport/net_ib.cc#L3484-L3644)。

</details>

<details>
<summary>展开同一片数据如何被内置 IB 分给 4 个队列对</summary>

**读第一片到网络。** 首轮第一块中的前 262,144 个 float 是第一个 slice，登记到发送连接的 `sizesFifo[0]`。下面以 4 个队列对为例，继续跟同一片数据。后端先将请求字节数除以队列对数并向上取整，然后按 128 字节对齐；最后一个有数据的队列对只取实际剩余字节。

![同一片数据从0号FIFO槽进入内置IB并分给4个队列对](proxy-data-diagrams/ib-request.svg)

这里划分的是一次网络请求的**字节区间**。它的起点相对当前请求，以 `req->send.offset` 表示。

</details>

## 6. 其他集合通信与 Send/Recv 的切分入口

Ring AllGather、ReduceScatter、Broadcast 和 Reduce 使用同一套协议原语，但其用户输入、输出和地址含义不同。把上例的 4,197,804 个 float 看作 4 段，每段 1,049,451 个 float，可以对照下面这张表。

| 集合通信 | 调用者传的 count，GPU 看到的 count | 每轮怎么切，最终写哪里 |
| --- | --- | --- |
| AllGather | `sendcount=1,049,451` 个 float。`ArgsCheck` 将设备类型改成 Int8，设备 `work->count=4,197,804` 字节，是一个 rank 的输入段 | 各通道从每个用户段的同一位置取一片，`chunkOffset=gridOffset+bid×realChunkSize`。输出地址加 `rankDest×work->count`，按贡献者的 rank 号拼成 4 段 |
| ReduceScatter | `recvcount=1,049,451` 个 float，设备的 `work->count` 保持该元素数，是一个 rank 的输出段 | 输入地址在段内偏移上加 `rankDest×work->count`，把各 rank 提供的同一段归约。最终只写到本 rank 的短输出 `recvbuff+chunkOffset` |
| Broadcast | `count=4,197,804` 个 float。设备 `work->count=16,791,216` 字节，类型为 Int8 | 用 `gridOffset+bid×realChunkSize` 取同一段。root 发出，沿环保存和转发，到 root 前驱停止 |
| Reduce | `count=4,197,804` 个 float，设备的 `work->count` 保持该元素数 | 用 `gridOffset+bid×realChunkSize` 取同一段。从 root 后继开始收发并逐跳加本地贡献，root 把完整结果写到该段 |

![四种 Ring 集合通信首轮怎样选输入地址、输出段和协议分片](proxy-data-diagrams/ring-other-collectives.svg)

AllGather 和 ReduceScatter 的设备循环都以**一个用户段**为范围，一轮跨度是“通道数 × 设备基准块长”。两者的 Host `info->nBytes` 都表示 4 段的总规模，预算中还用每通道 4 个块抵消这 4 段。在 Broadcast 和 Reduce 中，每个通道一轮只需取一个块，走 Ring 的单向链。

源码：[输入 count 与类型转换](../../src/misc/argcheck.cc#L169-L174) · [AllGather](../../src/collectives/device/all_gather.h#L101-L258) · [ReduceScatter](../../src/collectives/device/reduce_scatter.h#L94-L232) · [Broadcast](../../src/collectives/device/broadcast.h#L81-L213) · [Reduce](../../src/collectives/device/reduce.h#L90-L269)。

<details>
<summary>展开 Send/Recv 怎样分给通道与单次传输</summary>

`ncclGroupEnd` 的 P2P 调度按 peer 取待发送和接收任务，先用 `getP2pChunkSize` 求如何分给各 channel，再为每个 channel 的一段生成 `ncclWorkElemP2p`。第一个层次的 `sendChunkSize/recvChunkSize` 是字节，逻辑起点用 `sendOffset/recvOffset` 递增。此处 `stepSize = buffSizes[SIMPLE]/8`，初始以 per-peer channel 下限分摊。每段过大时在上限内倍增估算 channel 数，最后按物理 step 字节数对齐。

分给一个 channel 的 `info->count` 是该段字节数。`ncclProxyComputeP2p` 用 `buffSizes[SIMPLE]/8/4` 作设备微块初值。经 Proxy 的连接在小段时可按阈值再除以 4 或 2，`NCCL_CHUNK_SIZE` 也可覆盖这个值。GPU `runSend/runRecv` 在这段内部按设备 `chunkSize` 循环，每次以 `ProtoSimple<1,1>` 推进。普通 NET 代理使用 `max(1,ceil(nbytes/chunkSize))` 计算该 channel、该方向的步数。该方向的零字节 Send/Recv 仍走一次设备 do-while 以及一次步进；无此收发任务在调度里用不同的状态表示。同 rank 匹配走本地复制。

源码：[每 channel 分段大小](../../src/group.cc#L510-L526) · [peer 分发](../../src/group.cc#L1017-L1216) · [P2P Proxy 切分](../../src/proxy.cc#L1233-L1341) · [GPU P2P](../../src/collectives/device/sendrecv.h#L69-L190)。

</details>

## 7. 对照旧章节时先确认这几个场景

| 旧图或术语 | 读图时应对应到的源码行为 |
| --- | --- |
| [通信原语图解里的 16 KiB 案例](01_通信原语与算法图解.md) | 教学时主动缩小了 Simple 缓冲，并选了 96 个线程。本页用 x86-64 主机默认的 4 MiB 和 288 线程演算，所以两页的槽容量、块长与尾轮对齐数不同 |
| [五类 Ring 集合通信的流程图](02_Ring五类集合通信_源码精读.md) | 图限定 Ring AllReduce + Simple。该路径在 GPU 上计算每轮的实际块长。部分其他 Ring 集合通信的 LL 路径读取 `lastChunkSize`，Tree 的 Simple/LL128 和 CollNet Simple 用它确定基准块长 |
| [Host 提交与 GPU 取 FIFO](03_初始化_Channel生成与Kernel执行.md) | `blockIdx.x` 选实际 channel；设备工作项的 `args->bid` 决定用户张量分块。队列记录已被读入 GPU 后，仍要执行该工作项 |
| [Proxy 与 RDMA](04_Proxy_RDMA与QP_MR资源核算.md) | 普通 NET 使用 `sizesFifo` 记录的请求长度。CollNet 用固定块长按组提交。IB QP 在 NET 请求内再按字节切分 |
