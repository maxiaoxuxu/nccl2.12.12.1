# 初始化、调度与 GPU 执行

[返回总览](README.md) · [Proxy 与 RDMA](04_Proxy_RDMA与QP_MR资源核算.md)

原始源码基线为 `04832308d0885226169b9376c1ba4f17b0cb6484`。通道计算与行号按 [中文注释分支 235da7d](https://github.com/maxiaoxuxu/nccl2.12.12.1/tree/235da7de9c74cf0321555c0836eac9a6372154fe) 核对。以下调用链区分普通 collective、group、P2P 和 CUDA Graph 分支。“API 返回”“kernel 已提交”“网络完成”“GPU 可消费数据”是不同事件。

**按问题跳转**　[两机四卡完整推演](#channel-walkthrough) · [拓扑搜索从哪里得到条数](#channel-count) · [为什么复制和翻倍](#channel-global) · [一次集合操作用多少条](#channel-op) · [如何切分给 GPU](#channel-work) · [P2P 总数与每个对端的预算](#channel-p2p) · [128 个 rank 的发送算例](#channel-send-example) · [日志与断点](#channel-debug)

**按函数看图**　[递归逐步回放](#channel-replay) · [第二条为什么失败](#channel-retry) · [第三条退还哪一跳](#channel-rewind) · [调用总图](#topo-call-map) · [ncclTopoComputePaths](#topo-paths) · [三跳路径表](#topo-path-record) · [ncclTopoCompute](#topo-compute) · [递归搜索](#topo-recursion) · [扣减与回溯](#topo-path-budget) · [通道加一的位置](#channel-increment) · [各速率档的评分](#channel-score)

## 1. communicator 初始化的完整主线

从 [ncclCommInitRank](../../src/init.cc#L2549-L2558) 进入 [ncclCommInitRankDev](../../src/init.cc#L2489-L2527)，对比直接调用和 group 内延迟执行的两条路径。

![初始化的同步和 group 分支，标明 commAlloc、initTransportsRank、devCommSetup 的顺序](visuals/channel-init-calls.svg)

处于 group 时，`ncclCommInitRankDev` 调用 `ncclAsyncInit` 保存初始化任务；最外层 `ncclGroupEnd` 启动初始化线程并等待它们结束。这里的“异步”是在 group 内推迟执行，不是现代 nonblocking communicator API 的替代名称。

`ncclCommInitAll` 自己获取 unique ID、开始 group、遍历设备调用初始化、再结束 group。因此同进程多 GPU 可以一起参与握手，不会串行卡在第一个 GPU 等待其余参与者。

## 2. unique ID 与 bootstrap 为什么先于 RDMA

RDMA 建链前，两端要先交换地址和连接句柄。Bootstrap 用 TCP socket 完成初次会合和元数据交换。通常应用先调用 `ncclGetUniqueId`，分发返回的同一份 ID，各 rank 再调用 `ncclCommInitRank`。

`ncclGetUniqueId` 先调用 `ncclInit`。首次初始化时，`ncclInit → ncclNetInit → bootstrapNetInit` 选出本进程用于 bootstrap 的网卡及本地地址。然后 `ncclGetUniqueId` 调用 `bootstrapGetUniqueId`。是否设置 `NCCL_COMM_ID` 决定地址来自哪里、什么时候开始监听。

![NCCL_COMM_ID 决定由哪个进程在什么时候创建 root，随后各 rank 调用 bootstrapInit](visuals/channel-bootstrap-calls.svg)

| 情况 | `bootstrapNetIfAddr` 从哪里来 | 谁创建 root、其他 rank 怎样找到它 |
| --- | --- | --- |
| 未设置 `NCCL_COMM_ID` | `bootstrapNetInit` 调 `ncclFindInterfaces`。显式设置有效的 `NCCL_SOCKET_IFNAME` 时按它筛选。自动查找顺序为 `ib` 前缀、其他非 `docker`/非 `lo` 接口、`docker`、`lo`。这条分支也读取 `NCCL_SOCKET_FAMILY` | 调用 `ncclGetUniqueId` 的进程已经启动 root，通常由应用选该进程。监听端口由系统分配，实际监听地址写回 ID。其他 rank 从应用分发的 ID 读取地址 |
| 已设置 `NCCL_COMM_ID` | `bootstrapNetInit` 将配置地址解析到局部变量 `remoteAddr`，直接找同一子网的本地接口，把选中的本地地址写入 `bootstrapNetIfAddr`。匹配按地址族和接口子网进行 | 生成 ID 时只写预设会合地址。`ncclCommInitRankDev` 中满足 `env && myrank == 0` 的调用以传入的 `commId` 创建 root。各 rank 连接 ID 里的地址 |

`remoteAddr` 只在有环境变量的分支内声明和使用。`ncclFindInterfaces` 自己也有在某些调用场景下利用 `NCCL_COMM_ID` 提示的逻辑，但设置地址时 bootstrap 入口直接走同子网分支。建好 bootstrap 环以后，初始化还用 CPU 端的 bootstrap AllGather 和点对点消息交换设备、图和连接数据。公开的 `ncclAllGather` 则处理用户张量，底层数据连接另行建立。

[初始化与公开 ID 入口](../../src/init.cc#L183-L247) · [网络初始化](../../src/net.cc#L517-L529) · [网卡选择](../../src/bootstrap.cc#L85-L122) · [接口筛选](../../src/misc/socket.cc#L846-L906) · [创建 root 与生成 ID](../../src/bootstrap.cc#L468-L552) · [环境变量分支的 rank 0](../../src/init.cc#L2489-L2519)。

## 3. commAlloc 分配什么

`commAlloc` 建立 communicator 基本状态，包括：

- rank、GPU index、PCI busId。
- CUDA events 和设备可见 abortFlag。
- group 暂存操作、P2P 队列和 QueueInfo。
- connectSend/connectRecv 位图。
- stream、错误与图辅助状态。
- 将 channel 标记为未初始化。

此时还没有完成硬件图搜索或为所有可能 peer 建链。静态数组有 32 个 channel 槽位，不意味着全部创建并使用。

<a name="topo-call-map"></a>

## 4. initTransportsRank 的阶段分解

**`ncclTopoComputePaths()` 算设备之间的路，`ncclTopoCompute()` 用这些路拼出候选通道。** 例如从 GPU 0 走到网卡需要 3 跳，只说明这一段路经过 3 条链路。跨机 Ring 的本地部分还要选网络入口，按顺序走过参与的本地 GPU，再接到网络出口。满足整条路径的条件后，搜索才尝试把计数加一。

[`ncclCommInitRankSync`](../../src/init.cc#L2412-L2429) 调用 `initTransportsRank`。其中先由 [`bootstrapInit`、`fillInfo` 和 `bootstrapAllGather`](../../src/init.cc#L1579-L1608) 建立控制连接、收集各 rank 的元数据，再调用 `ncclTopoGetSystem` 建图。`peerInfo` 中的 `hostHash` 与 `pidHash` 帮助区分同主机、同进程。相同主机且相同 busId 的不同 rank 会触发重复 GPU 检查。

![initTransportsRank 中两次计算路径、裁剪、搜索三张图和跨 rank 拼接的调用顺序](visuals/channel-topology-overview.svg)

**两次算路径和三次搜图都是 `initTransportsRank` 发起的调用。** [建图、算路径、裁剪、重算、初始化搜索参数](../../src/init.cc#L1608-L1618) 结束后，[创建本地代理服务、依次搜三张图](../../src/init.cc#L1640-L1683)。`ncclTopoComputePaths` 与 `ncclTopoCompute` 通过 `comm->topo` 交接数据，两者没有直接调用关系。

| 读源码时提出的问题 | 去哪个函数 | 返回后检查哪个字段 |
| --- | --- | --- |
| GPU 到另一个 GPU 或网卡走哪几跳 | [`ncclTopoComputePaths`](#topo-paths) | `node->paths[目标类型][目标下标]` 的 `list[]、count、width、type` |
| 第一轮从哪个速率开始，何时可能提前停止 | `ncclTopoSearchInit` | `system->maxWidth` 和 `system->totalWidth` |
| 本机能拼出几条 Ring 或 Tree | [`ncclTopoCompute`](#topo-compute) | `ringGraph.nChannels`、`treeGraph.nChannels`，以及各自的 `intra[]、inter[]` |
| 多个 rank 最后共同使用几条 | [`initTransportsRank` 和 `ncclTopoPostset`](#channel-global) | 先看对齐后的共同条数 B，再看最终 `comm->nChannels` |
| 一次用户调用实际用几条 | [`getAlgoInfo`](#channel-op) 或 [`ncclGroupEnd` 的收发排程](#channel-send-example) | 集合操作看 `info->nChannels`，点对点操作看每段实际的 `channelId` |

图搜索返回后，依次看 [本地预排与信息交换](../../src/init.cc#L1785-L1810)、[全局对齐与拼接](../../src/init.cc#L1916-L1988)、[建立 Ring 和 Tree 连接](../../src/init.cc#L2033-L2067)、[调优与点对点通道计算](../../src/init.cc#L2216-L2224)。可选预连接等工作完成后，外层 `devCommSetup` 才把通信器的设备视图交给 GPU。

## 5. 硬件路径怎样影响选择

[paths.cc](../../src/graph/paths.cc) 把路径归类为 LOC、NVL、NVB、PIX、PXB、PXN、PHB、SYS 等：

| 路径 | 阅读含义 |
| --- | --- |
| LOC | 本地自身 |
| NVL | NVLink 路径 |
| NVB | 经过中间 GPU 的 NVLink 路径 |
| PIX/PXB | 单个/多个 PCIe bridge 层次 |
| PXN | GPU 经中间 GPU 使用网络设备 |
| PHB | 经 PCIe host bridge |
| SYS | 经 CPU/NUMA 互联 |

这些类别既影响可达性也影响策略。即使 GPU 和 NIC 物理上能通信，NCCL 还会考虑 GDR 支持、读写方向、环境限制和拓扑距离。

读路径表时先区分三个对象。`NIC` 代表网卡控制器，`NET` 代表可选的网络端点，同一控制器下可能有多个端点。一个 `ncclTopoGraph` 则记录某种通信算法在本机选择的 GPU 顺序和网络端点。PXN 可能改变发送时实际靠近网卡的 GPU 和代理 rank。

<a name="6-ringtree-搜索与全局拼接"></a>
<a name="channel-count"></a>

## 6. 从硬件路径算到集合通信通道数

<a name="channel-walkthrough"></a>

### 6.1 两机四卡，从单跳链路算出一条可用路径

**要回答的问题是，端口宽度为 50 GB/s，为什么 Ring 搜索只留下 2 条，每条 12 GB/s，初始化又得到 4 条集合通道？** 下面始终跟踪节点 A 上 rank 0 的计算，节点 B 用同一组参数，最后把两个局部结果接成全局环。通道从 0 编号。

![两台机器的 GPU、PCI 交换机、网卡控制器和网络端点，标出各方向初始宽度](visuals/channel-two-host-input.svg)

| 输入条件 | 本例取值 | 在哪一步使用 |
| --- | --- | --- |
| 本地 GPU 编号和全局 rank | A 的 GPU 0、1 对应 rank 0、1，B 的 GPU 0、1 对应 rank 2、3 | 查路径用本地下标，填 `intra[]` 用全局 rank |
| 每个方向的链路模型宽度，单位 GB/s | GPU 与 PCI 交换机各 50，交换机与 NIC 为 24，NIC 与 NET 为 50，GPU 之间直连 NVLink 为 22。另有宽度 32 的 CPU 分支 | 计算路径瓶颈，再按方向试扣共享链路 |
| 网络端点 | 每机一个 NET 0。[端口建图](../../src/graph/topo.cc#L1024-L1046) 用 `400000 Mb/s ÷ 8000 = 50 GB/s`，`net.maxChannels=32` | 端口额度与链路余额分别检查 |
| 搜索条件 | GPU 计算能力字段为 80。允许 GPU 直连与网卡直接访问显存，进程间可连接，无 CollNet 支持，无外部图文件，通道上下限取默认值 | 不触发 CPU 中转或额外反向扣费，自动搜索 Ring 和 Tree |

**这个例子追踪的是初始化时的搜索。** 每台机器分别模拟本地一段 Ring，先选网络入口，经过本机两块 GPU，再接网络出口。每次“扣 12”都是在 CPU 内存中临时修改拓扑对象，检查几条候选能否共存。此时没有发送数据，也没有向网卡下发限速命令。两机之间具体由谁接谁，要等第 6.5 节拼接。

**验证范围。** 用本分支的路径、裁剪、搜索、预排、拼接和点对点通道函数在 CPU 上运行了这个四 rank 模型。测试程序直接构建拓扑，固定设备能力判断，用进程内数组交换各 rank 的结果。下文给出模型中的实际取值。硬件发现、网络握手、GPU 执行及吞吐量没有实测。

<a name="topo-paths"></a>

#### 6.1.1 先建路径表，再按访问能力修正

从 [`paths.cc` 的函数入口](../../src/graph/paths.cc#L1572-L1600) 开始看。它先用 `ncclTopoRemovePathType` 清理旧表，再按 CPU、GPU、NET 的次序调用 `ncclTopoSetPaths`。每次传入的是**一个目标节点**。PCI 交换机和网卡控制器可以作为中间节点被访问。先算出通往 CPU 的路径，后面遇到不允许直达的情况才能经 CPU 重新拼接。

![ncclTopoComputePaths 依次处理 CPU、GPU 和 NET，检查直达、可达性与中转条件](visuals/channel-paths-calls.svg)

| 判断发生在哪里 | 具体检查 | 对路径表的修改 |
| --- | --- | --- |
| [GPU 间的访问策略](../../src/graph/paths.cc#L1591-L1623) | `ncclTopoCheckP2p` 判断从 GPU p 到 GPU g 能否走 GPU 间点对点路径 | 若不允许，用 [`getLocalCpu`](../../src/graph/paths.cc#L482-L518) 按跳数为目标 g 找本地 CPU，再用 `addInterStep` 拼接 p 到 CPU、CPU 到 g 两段 |
| [进程间能否连接](../../src/graph/paths.cc#L1625-L1661) | 提供 `peerInfos` 时，对不同 GPU 调用共享内存传输和点对点传输各自的 `canConnect` | 两项都不可用才将该方向的 `paths[GPU][g].count` 置零。即使不能 GPU 直达，也可能经主机共享内存通信 |
| [通过其他 GPU 接近网卡](../../src/graph/paths.cc#L1664-L1727) | 允许 PXN 且当前 GPU 到 NET 的路径类型大于 `PATH_PXB` 时，寻找靠近该网卡且与当前 GPU 有直接 NVLink 路径的 GPU。优先选把该网卡当作本地首选的候选 | 找到后只改 GPU 到 NET 方向，`addInterStep` 将经过中间 GPU 的路径标记为 `PATH_PXN` |
| [网卡能否直接访问显存](../../src/graph/paths.cc#L1728-L1749) | 接下来执行 `ncclTopoCheckGdr(..., 0, &gdr)` | `gdr==0` 时两次调用 `addInterStep`，把 NET 到 GPU、GPU 到 NET 两个方向都改经本地 CPU，前面选出的发送路径也可能被覆盖 |

[`addInterStep`](../../src/graph/paths.cc#L556-L591) 把两段的 `list[]` 顺序接起来，跳数相加，宽度取两段的较小值。局部变量虽然叫 `cpuNode`，实际取的是 `system->nodes[tx].nodes+ix`。当 `tx==GPU` 时，中间点就是 GPU。这一步修改的是拓扑模型，尚未为这些路径分配传输缓冲或建立网卡队列。

<a name="topo-path-record"></a>

#### 6.1.2 ncclTopoSetPaths 如何把三跳路径写到 GPU 节点上

先区分 [单跳连接与整段路径](../../src/graph/topo.h#L236-L282)。在 [`ncclTopoNode`](../../src/graph/topo.h#L434-L443) 中，`links[i]` 描述从当前节点直接连到哪个邻居，`paths[NET][n]` 描述从当前节点到第 n 个网络端点的整段走法。[`getPath`](../../src/graph/paths.cc#L55-L68) 先按节点类型和 `id` 找数组下标，再返回这条路径记录的地址。下标、设备 ID 和通信 rank 是不同的量。

![从 NET 0 反向扩展，构建 GPU 0 到 NET 0 的三跳路径并计算瓶颈宽度](visuals/channel-paths-data.svg)

1. **从目标出发。** [`ncclTopoSetPaths`](../../src/graph/paths.cc#L169-L215) 将 `baseNode` 放入 `nodeList`。目标到自身的初值是 `count=0`、`type=PATH_LOC`、[`width=LOC_WIDTH=5000`](../../src/graph/topo.h#L21)。这是搜索初值，不代表实际网卡有 5000 GB/s。
2. **逐层访问邻居。** 假设当前处理 NIC，它已经知道怎样到 NET 0。顺着一条宽度 24 的链路找到 PCI 交换机，计算 `width=min(50,24)=24`。[源码的更新条件](../../src/graph/paths.cc#L245-L251) 是 `(remPath->width == 0 || remPath->count > path->count) && remPath->width < width`。这里比较的是当前节点已有的跳数 `path->count`，新候选实际跳数为 `path->count+1`。同跳数但更宽的候选也能替换旧记录。
3. **写入的链路方向与寻找邻居的方向相反。** 从 NIC 找到 PCI 后，代码在 PCI 的邻接表中找回到 NIC 的链路，写入 `remPath->list[0]`，再复制 NIC 到目标的后续链路。[写入位置](../../src/graph/paths.cc#L252-L275) 解释了为什么从 NET 向外扩展，最终却能从 GPU 顺次走到 NET。
4. **记录类型并进入下一层。** [路径类型更新](../../src/graph/paths.cc#L277-L305) 将 `LINK_NET` 在分类时按本地处理，带宽计算仍包含这一跳。图中其余两条链路为 PCIe，只有一级 PCI 交换机，故最终 `type=PATH_PIX`、`count=3`、`width=24`。访问两个 PCI 交换机、经过 CPU 或经过中间 GPU 时还有专门的分类规则。

[逐层扩展](../../src/graph/paths.cc#L239-L305) 时，同一层发现的节点在 `nextNodeList` 中去重，当前层处理完再切换到下一层。普通 GPU 不能任意充当中转节点。处理非起点 GPU 时，只有允许 NVB、下一跳为 NVLink、对端也是 GPU 且当前路径不超过 1 跳时才继续向外扩展。

本例中 `PCI` 表示图中那台交换机。以下是建表并完成访问检查后的内容。`list[]` 中存放有向链路指针，下表用经过的节点表示这些指针。

| 起点上的记录 | 沿 `list[]` 依次前进 | `count` | `width` | `type` |
| --- | --- | ---: | ---: | --- |
| `GPU0.paths[NET][0]` | GPU 0 → PCI → NIC → NET 0 | 3 | min(50,24,50) = 24 | `PATH_PIX` |
| `NET0.paths[GPU][0]` | NET 0 → NIC → PCI → GPU 0 | 3 | 24 | `PATH_PIX` |
| `NET0.paths[GPU][1]` | NET 0 → NIC → PCI → GPU 1 | 3 | 24 | `PATH_PIX` |
| `GPU0.paths[GPU][1]` | GPU 0 → GPU 1 | 1 | 22 | `PATH_NVL` |
| `GPU1.paths[GPU][0]` | GPU 1 → GPU 0 | 1 | 22 | `PATH_NVL` |

**为什么不走两跳、宽度为 50 的 PCI 路径？** 以 GPU 1 为目标时，第一层就写入 GPU 0 直达 GPU 1 的记录，`count=1`。从交换机再考察 GPU 0 时，交换机到目标也已经是 1 跳。更新条件中的 `1 > 1` 不成立，即使新候选更宽也不会覆盖。因此后面 NVLink 余额不足时，搜索可以换 GPU 顺序，但不会自动把这条记录换成两跳 PCI 路径。

#### 6.1.3 为什么紧接着再调用一次 ncclTopoComputePaths

[`ncclTopoTrimSystem`](../../src/graph/paths.cc#L1814-L1900) 用第一次得到的 GPU 间路径判断可达域，找到当前 rank 所属的 `myDomain`，移除其他域的 GPU。若此时 `system->nodes[GPU].count == comm->nRanks`，还会移除全部 NET 端点。设备集合和数组下标可能变化，旧路径还保存了指向原链路的指针，因此 [下一次调用](../../src/init.cc#L1610-L1616) 先释放旧表，再以裁剪后的节点与链路重建。

本例两个本地 GPU 可互通，`2 != 4`，所以保留 NET，重算后上表不变。若通信器只含这两张本地卡，`2 == 2`，NET 被移除。[Ring 搜索](../../src/graph/search.cc#L1925-L1955) 就改为从 GPU 出发，最后接回首 GPU。

第二次算完后，路径表有两个主要用途。集合图搜索用它检查整条通道能否走通。稍后 [`ncclTopoGetNchannels`](../../src/graph/paths.cc#L1968-L2001) 还会直接读取 GPU 间的 `path->type` 和 `path->width`，为显式收发计算每个对端的候选数。两处使用同一份拓扑信息，计算规则各自独立。

<a name="topo-compute"></a>

### 6.2 ncclTopoCompute 按什么顺序搜索三张图

[`ncclTopoSearchInit`](../../src/graph/search.cc#L137-L163) 从重建的路径表和直接链路算出两个值。

| 字段 | 计算过程 | 本例 |
| --- | --- | --- |
| `maxWidth` | [`getMaxWidth`](../../src/graph/search.cc#L39-L64) 有 NET 时看 GPU 到 NET 的最大有效宽度，否则看 GPU 之间的路径。单 GPU 无 NET 时有单独分支 | 两张卡到 NET 都是 24，初始速率上界为 24 |
| `totalWidth` | [`getTotalWidth`](../../src/graph/search.cc#L89-L111) 对每张卡取 `max(PCI 宽度, 各直连 NVLink 宽度之和)`，再跨卡取最大值 | 每卡 `max(50,22)=50`，全机取 50。用于提前终止判断 |

[`ncclTopoCompute` 选择速率](../../src/graph/search.cc#L2699-L2747) 时，有 NET 使用 [`speedArrayInter`](../../src/graph/search.cc#L2426-L2432)，跳过 48、30，从 24 开始，先令 `speedIntra=speedInter`。24 只满足入口条件。走到两张 GPU 之间时，`22 < 24`，首档就无法完成 Ring。

[`initTransportsRank` 的三次 `ncclTopoCompute`](../../src/init.cc#L1651-L1692) 依次执行。下表给出普通自动搜索的输入。`MAXCHANNELS=32` 来自 [devcomm.h](../../src/include/devcomm.h#L178-L198)。

| 图 | `pattern` 初值 | `minChannels … maxChannels` | 本例 Ring 返回 2 |
| --- | --- | --- | --- |
| `ringGraph`，id 0 | `RING` | `1 … MAXCHANNELS/2` | 最多搜 16 条，给后面成对拼接留位置 |
| `treeGraph`，id 1 | `BALANCED_TREE` | `1 … ringGraph.nChannels` | 上限 2，实际找到 2 条 |
| `collNetGraph`，id 2 | `TREE` 且 `collNet=1` | 上下限都为 `ringGraph.nChannels` | 目标为 2，端点不支持，返回 0 |

本版本的 `BALANCED_TREE / SPLIT_TREE / TREE` 用来描述跨节点树的流量在本机如何安排，设备端 `runTreeSplit` 描述执行线程怎样分组。三次调用都发生在 [检查 CollNet 启用条件](../../src/init.cc#L1694-L1708) 之前。`NCCL_GRAPH_FILE` 是另一条入口，若 [成功读入通道数大于零的图](../../src/graph/search.cc#L2655-L2675)，该次调用直接返回，跳过下面的自动搜索和搜索末尾的高速复制。后续跨 rank 对齐和全局拼接仍会执行。

<a name="topo-recursion"></a>

### 6.3 跟进 12 GB/s 这一档，逐次看调用、扣减和回退

**先在脑中停住一行代码。** 第一条走通时，`ncclTopoSearchRecGpu` 在 [第 1424 行](../../src/graph/search.cc#L1417-L1427) 又调用 `ncclTopoSearchRec`。此时第一条还没有返回，沿途占用都留着。第二条就在这些余额上找路。等第二条的所有尝试结束，第一条才能继续执行下面的 `nChannels--`。这就是不同通道会争用同一条链路的原因。

<a name="channel-replay"></a>

**配合回放看。** 下载 [channel-recursion.html](visuals/channel-recursion.html) 后在浏览器打开。GitHub 文件页可用右上角的下载按钮。页面内置 SVG 和数据，离线可用。先按“下一关键步”，遇到不理解的地方用左右方向键逐步看。

| 先跳到 | 停下来观察 | 继续到 |
| --- | --- | --- |
| 29 | 第一条走完，工作图变 1，为什么保存图还是 `1×22` | 31，保留当前占用，开始下一条 |
| 46 | GPU 0 → 1 只剩 10，当前段一跳都没扣 | 55，外层已把到 GPU 0 的入口退完 |
| 78 | 为什么能重用 GPU 1，方向换了能用多少 | 105，保存两条 |
| 113 | 第三条只扣了第一跳，第二跳不够 | 115 退第一跳，136 再退端口 |
| 137 | 为什么计数减了，跳数还没变 | 171 链路归还完毕，506 端口也归还完毕 |

步骤号对应一次 `speedIntra=speedInter=12`、`typeIntra=PATH_NVL`、`typeInter=PATH_PIX`、`sameChannels=0` 的 Ring 搜索。在第 6.1 节的 CPU 模型中，对 rank 0 的函数调用、分支和变量写入设置观测点，按执行次序采集 507 条记录。图中省略部分重复步骤，回放保留了这些尝试。观测点序号、源文件行号和下面的 `step` 分别计数。

#### 6.3.1 先读调用栈，分清两种递归

![第一条 Ring 从 ncclTopoCompute 到下一次 ncclTopoSearchRec 的嵌套调用，每一行都在等待下一行返回](visuals/channel-search-recursion.svg)

| 哪种递归 | 谁在等谁 | 哪个值变了 |
| --- | --- | --- |
| 同一条通道内，继续访问下一张 GPU | [`ncclTopoSearchRecGpu`](../../src/graph/search.cc#L1512-L1539) 调 `ncclTopoSearchTryGpu`，后者在路径通过后 [再次调 `ncclTopoSearchRecGpu`](../../src/graph/search.cc#L1052-L1057) | `step` 从 0 到 1，当前通道编号 `c` 仍为 0 |
| 一条通道已完整，试下一条 | [`ncclTopoSearchRecGpu` 的结束分支](../../src/graph/search.cc#L1410-L1427) 调 `ncclTopoSearchRec`，有网时再进入 `ncclTopoSearchRecNet` 选入口 | 工作图的 `nChannels` 从 0 到 1，下一条从 `step=0` 开始 |

**三个相似的变量各数什么？** `ncclTopoSearchRecGpu` 的 `step` 是本地 GPU 的位置，0 和 1 表示两张卡，2 表示结束。`followPath` 的局部 `step` 是一段路径内的链路下标，输出 `*steps` 是已通过的跳数。`graph->nHops` 则随整段成功或撤销而加减。举例来说，第一张卡刚被访问时，GPU 位置为 0，入口已走完 3 跳，已完成的通道数仍为 0。

`ncclTopoCompute` 让 `tmpGraph` 尝试不同走法，`graph` 保存目前较优的结果。进入递归函数后，形参 `graph` 代表正在试的图，`saveGraph` 才是保存结果的地方。读到 `graph->nChannels--` 时要先分清这两个指针。

| 调用方进入哪个函数 | 参数、选择与返回位置 |
| --- | --- |
| [`ncclTopoCompute` → `ncclTopoSearchRec`](../../src/graph/search.cc#L2736-L2747) | 传 `&tmpGraph, graph, &time`。当前通道编号 `c=tmpGraph.nChannels=0` |
| [`ncclTopoSearchRec`](../../src/graph/search.cc#L1916-L1957) → [`ncclTopoSearchParams`](../../src/graph/search.cc#L1867-L1878) | 本例有 NET，Ring 令 `backToNet=ngpus-1=1`、`backToFirstRank=-1`，即访问第二张本地卡时检查出口 |
| [`ncclTopoSearchRecNet`](../../src/graph/search.cc#L1660-L1716) → [`ncclTopoSelectNets`](../../src/graph/search.cc#L1185-L1280) | 枚举满足路径要求的入口。检查 CollNet 能力、`net.width`、`net.maxChannels`。选 NET 0，写 `inter[2*c]=0`，保存网络延迟 |
| [`ncclTopoSearchRecNet` 选首卡](../../src/graph/search.cc#L1717-L1796) → `ncclTopoSearchTryGpu` | 第一条先试 `FORCED_ORDER_PCI`，从 GPU 0 开始。后续通道先用 `ncclTopoReplayGetGpu` 重放上一条。可换序时，再按入口路径最大宽度、最少跳数和 GPU 的 PCI 链路状态枚举 |
| [`ncclTopoSearchTryGpu`](../../src/graph/search.cc#L1040-L1058) → `ncclTopoFollowPath` → `followPath` | 尝试入口 NET 0 到 GPU 0。若返回有效 `gpu`，用 `gpu->used ^= 1ULL << c` 标记本通道已访问它，进入 `ncclTopoSearchRecGpu(step=0)`。返回后清标志并退还入口路径 |

`FORCED_ORDER_PCI` 只决定先试哪张 GPU。它不强制两张 GPU 之间走 PCI。本例第一条按本地下标 0、1 选卡，查到的卡间路径仍是 NVLink。

<a name="topo-path-budget"></a>

#### 6.3.2 端口和有向链路分别怎么扣

| 观察对象 | 谁修改它 | 通道 0 入口处的变化 |
| --- | --- | --- |
| 网络端点的 `net.width` 和 `net.maxChannels` | [`ncclTopoSearchRecNet`](../../src/graph/search.cc#L1660-L1716) 按整数 `speed=graph->speedInter` 预留。具有相同 `asic + port` 的端点一起减宽度，只有选中端点减一次条数 | `50→38`，`32→31`。到出口时仍需检查出口路径，但不会再执行一次入口预留 |
| 整段路径 `path->width` | `ncclTopoSetPaths` 建表时求最窄一跳，策略改路时可重算 | 搜索前后一直为 24 |
| 实际每跳 `path->list[i]->width` | [`ncclTopoFollowPath`](../../src/graph/search.cc#L398-L453) 取 `node1->paths[type2]+index2`，调用 [`followPath`](../../src/graph/search.cc#L277-L347) 修改指针所指的链路 | `[50,24,50] → [38,12,38]`，其他路径只要引用同一方向的同一条链路，就能看到新的余额 |

![NET 到 GPU 0 和 GPU 1 的路径共享前两跳，三幅图分别显示初始、第一条入口通过、第二条换序成功时的余额](visuals/channel-shared-links.svg)

**找出真正被写入的地址。** 令 `p0 = &net->paths[GPU][0]`，`p1 = &net->paths[GPU][1]`。在本例中，`p0 != p1`，但 `p0->list[1] == p1->list[1]`。两者指向同一个 NIC → PCI 链路对象。给 `p0->list[1]->width` 减 12 后，从 `p1->list[1]->width` 读出来也只有 12。反向 PCI → NIC 则指向另一个对象。

**一次路径检查和它的返回值。** 下面只保留本例会执行的逻辑，省略类型筛选、反向开销、舍入和错误处理。

```cpp
// ncclTopoFollowPath，调用者传 mult = +1 试占或 -1 退还
*node = NULL;
float speed = 12 * mult;
int passed = 0;
followPath(path, start, path->count, speed, &passed);
if (passed < path->count) {
  followPath(path, start, passed, -speed, &passed);
  return ncclSuccess;  // *node 仍为空，调用者不能沿此分支深入
}
graph->nHops += mult * path->count;
*node = destination;
return ncclSuccess;
```

第一条入口的 `followPath` 连续三次执行 [检查和扣减](../../src/graph/search.cc#L341-L347)，得到 `50−12=38`、`24−12=12`、`50−12=38`。此时 `passed=3`，上层才把 `nHops` 加 3。退还时仍沿**原方向**遍历同一组指针，`12−(−12)=24`。改走反方向和撤销原有占用是两件不同的事。

#### 6.3.3 走完通道 0，什么时候才算一条

| 递归中的动作 | 正在占用的有向链路 | 各跳余额变化，GB/s | `nHops` |
| --- | --- | --- | ---: |
| 入口通过，`step=0` 写 `intra[0]=0` | NET 0 → NIC → PCI → GPU 0 | `[50,24,50] → [38,12,38]` | 3 |
| 从 GPU 0 试 GPU 1，`step=1` 写 `intra[1]=1` | GPU 0 → GPU 1 | `22 → 10`，反方向仍有 22 | 4 |
| 在 GPU 1 检查同端口出口，写 `inter[1]=0` | GPU 1 → PCI → NIC → NET 0 | `[50,24,50] → [38,12,38]`，方向与入口相反 | 7 |

**第一次遇到 `step=1`，为什么还要再调两次自身？**

| 回放位置 | `ncclTopoSearchRecGpu` 收到什么 | 命中的分支 |
| --- | --- | --- |
| 19 | `step=1, backToNet=1` | [要接出口](../../src/graph/search.cc#L1435-L1503)。`getNetIndex` 找入口，`ncclTopoSelectNets` 选出口，检查是否允许跨网卡，直接调用 `ncclTopoFollowPath` 试 GPU 1 → NET 0 |
| 27 | `step=1, backToNet=-1` | 出口已通过，[第 1503 行](../../src/graph/search.cc#L1499-L1507) 保留 GPU 和 `step`，只改回网条件。同一位置再次写入相同 rank，不会再扣出口，也没有第三块卡要选 |
| 28～29 | [第 1562 行](../../src/graph/search.cc#L1540-L1563) 传 `step=ngpus=2` | 首先进入结束分支，不再写 `intra[2]`。此时才加通道数 |

<a name="channel-increment"></a>

[`search.cc:1410–1427`](../../src/graph/search.cc#L1410-L1427) 的核心逻辑如下，省略了错误检查和搜索预算的更新。

```cpp
if (step == ngpus) {
  int copy = 0;
  graph->nChannels++;
  ncclTopoCompareGraphs(graph, saveGraph, &copy);
  if (copy) memcpy(saveGraph, graph, sizeof(struct ncclTopoGraph));
  if (graph->nChannels < graph->maxChannels) {
    ncclTopoSearchRec(system, graph, saveGraph, time);
  }
  graph->nChannels--;
  return ncclSuccess;
}
```

第 29～31 步，通道 0 评分只有 `1×12=12`，比早先找到的 `1×22=22` 低，所以 `copy=0`。注意 `if (graph->nChannels < graph->maxChannels)` 在 `if (copy)` 外面。本例 `1 < 16`，即使单条不占优也会继续尝试第二条。这样才有机会找到 `2×12=24`。

<a name="channel-retry"></a>

#### 6.3.4 通道 1 先失败两次，谁让它从另一张卡开始？

![通道 1 在同一次端口预留中先重放 GPU 0，再普通枚举 GPU 0，最后换 GPU 1 成功](visuals/channel-two-host-ledger.svg)

**第一次为什么一定先试 GPU 0？** [`ncclTopoReplayGetGpu`](../../src/graph/search.cc#L975-L998) 按 `intra[(c-1)*ngpus+step+1]` 读取上一条顺序中的 rank，再转回本地 GPU 下标。本例 `c=1`。取首卡传 `step=-1`，即读 `intra[0]=0`。取下一卡传 `step=0`，即读 `intra[1]=1`。

**第 46 步停在内层，别把两次 `ncclTopoSearchTryGpu` 当成同一次。**

| 哪一层在执行 | 它占用了什么 | 返回后由谁处理 |
| --- | --- | --- |
| 外层 `ncclTopoSearchRecNet` | 第 33 步预留端口，`38→26`，名额 `31→30` | 还要试其他首卡，所以先不退端口 |
| 外层 `ncclTopoSearchTryGpu` 试 GPU 0 | 入口 `[38,12,38]→[26,0,26]`。GPU 0 的 `used` 从二进制 `001` 变为 `011` | 在 [第 1055 行](../../src/graph/search.cc#L1052-L1057) 等待 `ncclTopoSearchRecGpu(step=0)` 返回 |
| `ncclTopoSearchRecGpu(step=0)` | 记录首卡后，在 [第 1538 行](../../src/graph/search.cc#L1524-L1539) 调内层 `ncclTopoSearchTryGpu` | 强制重放只有一张下一卡可试，失败就返回外层 |
| 内层 `ncclTopoSearchTryGpu` 试 GPU 1 | GPU 0 → 1 余 10，`10 < 12`，`passed=0`，`rewind` 不退任何跳 | 目标指针为空，跳过 `if (gpu)`，没有进入 GPU 1 的下一层，也没有给 GPU 1 加标记 |
| 回到外层 `ncclTopoSearchTryGpu` | 第 50 步在源码第 1056 行清掉 GPU 0 的本通道位，`011→001`。第 1057 行传 `mult=-1` 退还入口三跳 | 第 55 步 `nHops` 从 10 回到 7，端口仍余 26。通道 0 的标记和扣减都保留 |

**同一张 GPU 为什么还能再用？** `flag=1ULL<<c`。通道 0 使用最低位 `001`，通道 1 用 `010`。按位与 `001 & 010` 的结果为零，所以通道 1 可以访问通道 0 已用过的 GPU。进入和离开时各做一次异或，`001 ^ 010 = 011`，`011 ^ 010 = 001`。位图记录访问关系，能否走通还要检查带宽。

**为什么会再失败一次？** [第 1719～1728 行](../../src/graph/search.cc#L1719-L1729) 是两个独立的 `if`。第一段尝试重放。第二段因 `sameChannels=0` 允许 [普通枚举](../../src/graph/search.cc#L1755-L1796)，从 GPU 0 开始，重复相同的失败和清理。若 `sameChannels=1` 且已有一条，第二段就不会执行。

**第三次换起点才成功。** 第 78 步枚举 GPU 1，前两跳共享，最后一跳 PCI → GPU 1 尚有 50，所以入口 `[38,12,50]→[26,0,38]`。第 91 步，GPU 1 → 0 的独立额度从 22 减到 10。GPU 0 → NET 0 出口也从 `[38,12,50]` 减到 `[26,0,38]`。两条路径共增加 14 跳，第 105 步保存 `intra=[0,1,1,0]`、`inter=[0,0,0,0]`。每两项一组，前者记录本地 GPU 对应的 rank 顺序，后者记录入口与出口的端点 ID。

<a name="channel-rewind"></a>

#### 6.3.5 第三条失败，为什么先退 1 跳，过一会儿才退端口？

![第三次预留、第一跳通过、第二跳失败、只退第一跳，再退端口。端口与网络链路的剩余宽度分列](visuals/channel-path-budget.svg)

上一条首卡为 GPU 1，所以第三条首先重放 NET → NIC → PCI → GPU 1。预留后端口为 14，第一跳扣完也恰好是 14。两个数相同，却在不同的对象里。

1. **第 113 步，第二跳失败。** [`followPath`](../../src/graph/search.cc#L341-L347) 发现 NIC → PCI 余额为 0。下标 `step=1`，已经完成 1 跳，返回 `*steps=1`。后面的 PCI → GPU 1 根本没有检查。
2. **第 114～116 步，只退这一段的前缀。** [`ncclTopoFollowPath` 的 `rewind`](../../src/graph/search.cc#L441-L453) 以 `maxSteps=1` 和 `speed=-12` 再调用 `followPath`。NET → NIC 恢复为 26。端口仍为 14，`nHops` 仍为 14，`*node=NULL`。
3. **第 136 步，端口才退。** 普通枚举 GPU 0 和 GPU 1 都要经过相同的第二跳。所有首卡尝试结束，[`ncclTopoSearchRecNet`](../../src/graph/search.cc#L1796-L1809) 将端口从 14 退到 26，名额从 29 退到 30。没有完成第三条，也就没有第三次 `nChannels++`。

#### 6.3.6 候选已经保存，为什么断点里条数又变成了 0？

| 步骤 | 刚返回或刚完成的动作 | 工作图条数 | `nHops` | 端口余量 | 保存图 |
| ---: | --- | ---: | ---: | ---: | --- |
| 136 | 第三条尝试耗尽，已退端口 | 2 | 14 | 26 | 2 × 12 |
| 137 | 通道 1 等待的第 1424 行返回，执行第 1426 行 | 1 | 14 | 26 | 2 × 12 |
| 143、147、153 | [退通道 1 出口](../../src/graph/search.cc#L1503-L1507)，再由两层 [`ncclTopoSearchTryGpu`](../../src/graph/search.cc#L1054-L1057) 依次退 GPU 间路径和入口 | 1 | 11、10、7 | 26 | 2 × 12 |
| 154 | 通道 1 的端口归还 | 1 | 7 | 38 | 2 × 12 |
| 155 | 通道 0 等待的第 1424 行返回，执行第 1426 行 | 0 | 7 | 38 | 2 × 12 |
| 161、165、171 | 依次退通道 0 的出口、GPU 间路径和入口 | 0 | 4、3、0 | 38 | 2 × 12 |
| 172～505 | 最外层还在同一个 NET 循环里，继续从不同首卡尝试，期间会重新扣减和恢复 | 随分支变化 | 随分支变化 | 随分支变化 | 2 × 12 |
| 506～507 | 最外层归还端口，返回 `ncclTopoCompute` | 0 | 0 | 50 | 2 × 12 |

第 137 步尤其值得停一下。`nChannels--` 只撤销工作图的计数。负责出口、卡间路径和入口的调用还没返回，所以这时跳数仍为 14。保存图只复制 GPU 顺序、端点、条数和速率等图字段，**没有复制或永久占用拓扑链路**。

#### 6.3.7 换成其他机器时，哪些条件要重新看？

**多张网卡怎么选？** `ncclTopoSelectNets` 从 0 到 `typeInter` 依次枚举路径类型。入口参数 `gpu=-1` 会看所有 GPU，出口传具体的 `g`。每张卡对同类端点按 `gpu.dev % localNetCount` 轮转，再合并去重。随后仍要逐条验证实际路径。本例只有一个 NET，轮转不改变顺序。

没有 NET 时，`ncclTopoSearchRec` 直接调用 `ncclTopoSearchTryGpu`，首卡没有前一跳。`ncclTopoFollowPath` 对 `type1==-1` 或 `path->count==0` 有提前返回分支，均不会逐跳扣带宽。上面的逐跳推演使用非空路径。

[`ncclTopoSearchRecGpu` 选择下一张卡](../../src/graph/search.cc#L1512-L1539) 时，强制顺序分支用指定下标或重放，普通分支调用 [`ncclTopoSearchNextGpuSort`](../../src/graph/search.cc#L820-L892)，再调用 `ncclTopoSearchTryGpu`。这里仍在构造同一条通道。

排序时先排除 `count==0` 或本通道已访问的 GPU。[`cmpScore`](../../src/graph/search.cc#L587-L609) 依次优先考虑较宽的网络路径、较大的 [双向 PCI 剩余宽度最小值](../../src/graph/search.cc#L483-L513)、较少的网络跳数、较宽的 GPU 间路径、较少的 GPU 间跳数，最后看枚举次序。仅在需要考虑网络时填入网络相关评分。`sortNet==-1` 且候选的本地宽度和跳数都相同时还会反转排序结果。本例每次选完第一张卡只剩一张可选。

**逐跳检查的顺序**如下。

1. GPU 到 GPU 取 `speedIntra/typeIntra`，其余取 `speedInter/typeInter`。尝试占用时若 `path->type` 超过本轮允许类型，直接放弃。`mult=1` 表示试占，`mult=-1` 表示撤销。
2. `followPath` 先扫描整段。若从 GPU 出发，路径为 `PATH_PHB` 且经过 Intel x86 CPU，PCI 链路按 `speed×6/5` 计。其他普通链路按原速率计。
3. 每跳求 `fwSpeed` 和 `revSpeed`。起点并非 GPU 且该跳到达计算能力字段小于 80 的 GPU 时，反向加 `fwSpeed/8`。NVLink 到 CPU 时反向加 `fwSpeed`。需要反向开销时通过 `findRevLink` 找到反向链路。本例两种条件均未触发。
4. 先检查正向余额及需要的反向余额，任一不足便返回已完成跳数 `steps`。都足够才执行 `SUB_ROUND`，新余额为 `roundf((原余额−需求)×1000)/1000`。整段成功后，上层才执行 `nHops += mult * path->count` 并返回目标指针。

<a name="channel-score"></a>

### 6.4 回到外层，为什么选 2 × 12，没选 4 × 6

[`ncclTopoCompareGraphs`](../../src/graph/search.cc#L1099-L1111) 在工作图达到 `minChannels` 后比较 `nChannels × speedIntra`，乘积大者优先。相等时，只有 `pattern` 和 `crossNic` 都相同且新图 `nHops` 更少，才替换旧图。下表按档位汇总本例 Ring 搜索，每行列出这一档走通的最大条数。每次重新试速率都从已还原的链路开始。

| 单条速率，GB/s | 条数 | 评分 | 为什么保留或跳过 |
| ---: | ---: | ---: | --- |
| 24 | 0 | — | 直达 NVLink 只有 22 |
| 22 | 1 | 22 | 保存第一张图，NIC → PCI 只余 2 |
| 18、15 | 各 1 | 18、15 | 入口最窄一跳为 24，无法再容纳同速第二条 |
| **12** | **2** | **24** | 同序仅能走一条，允许换序后两条共 14 跳，替换原图 |
| 10、9 | 各 2 | 20、18 | 入口宽度不够第三条，乘积下降 |
| 7 | 3 | 21 | 三条的乘积仍小于 24 |
| 6 | 4 | 24 | 同模式、同跨网卡设置，`4×7=28` 跳多于 14，保留两条 |
| 5 | 未尝试 | — | `5/12≈0.417` 不满足继续降档的条件，分母是已保存图的速率 |

这里的评分只用于比较候选。即使 `50/12` 向下取整是 4，入口的 `24/12` 也只能容纳 2 条，且同方向的 `22/12` 仅够 1 条。需要同时满足端口、逐跳链路和 GPU 访问顺序三类约束。

[第一次搜索](../../src/graph/search.cc#L2768-L2825) 先尝试相同顺序，再允许不同通道采用不同顺序，按条件放宽路径类型和跨网卡限制、降低速率档。有已保存结果时，继续降档要求 `下一档 / 已保存的 speedInter > 0.49`。达到通道上限并保存较优图时置 `time=-1`。若 `nChannels × speedInter >= totalWidth` 时进入结束阶段。这里和比较图时使用的速率字段不同。

`time` 是递归搜索预算，每进入一次有效的 `ncclTopoSearchRecGpu` 就减一。[相同顺序预算为 256，普通预算为 16384，全局预算初值为 262144](../../src/graph/search.cc#L916-L931)。另有一个例外，有 NET 的首条强制 PCI 顺序分支 [单独传入 `t=1<<10`](../../src/graph/search.cc#L1728-L1737)，即 1024。这里的预算按调用扣减，单位不是毫秒。[第二轮](../../src/graph/search.cc#L2827-L2849) 用已找到的条数作下限，非 Ring 图在条件满足时尝试提高 `speedIntra`。普通非 CollNet 图最终仍为 0 时，回退到简单顺序的 1 条路径，速率设为 0.1。

**同一张硬件图，Tree 为什么能用不同的内外速率？** [Balanced Tree 的回网分支](../../src/graph/search.cc#L1491-L1507) 在 `step=0` 回网后设置 `nextBackToNet=1`，第二块 GPU 还要接到同一出口。以节点 A 第一条为例，入口 NET → GPU 0 按 12 扣，GPU 0 → NET 按 6 扣，GPU 0 → GPU 1 按节点内速率扣，GPU 1 → NET 再扣 6。两段出口合计仍是 12。第二条交换 GPU 顺序，第一轮得到两条 `12/12`。

第二轮保持 `speedInter=12`、最少两条，`speedIntra` 依次提升到 15、18、22。再试 24 时直达 NVLink 不够，最终 Tree 留下两条 `22/12`。Ring 不参加这轮提速。两图的 `speedIntra` 都低于 25，均跳过搜索末尾的高速复制。CollNet 因 `net.collSupport=0` 找不到入口，保留 0 条。

**断点里的 `nHops` 应该怎么读？** 本例测试程序将图结构清零，所以第一轮 Ring 可以直接读到 7、14 和 28。分支源码的 [局部图声明](../../src/init.cc#L1651-L1682) 和 [自动搜索初始化](../../src/graph/search.cc#L2631-L2692) 没有显式将 [`nHops`](../../src/include/graph.h#L287) 置零。调试时先记下进入搜索的基值，用前后差值检查每次扣减和恢复。不能假定任意构建的初值必为 0。

还有一个可复现的差异。第一轮 Balanced Tree 每条走 `3+3+1+3=10` 跳，两条共 20。第二轮 [从保存图复制到工作图](../../src/graph/search.cc#L2827-L2845)，回到 [`search:` 标签](../../src/graph/search.cc#L2736-L2747) 只重置 `nChannels`。同一次 CPU 模型测试中，Tree 提速阶段以 20 为基值，再走 20 跳，保存字段读到 40。实际重新走的仍是 20 跳。

<a name="channel-global"></a>

### 6.5 把两台机器各自的 GPU 顺序拼成完整环

1. **先准备本地邻居。** [`initTransportsRank`](../../src/init.cc#L1785-L1810) 保存三张图各自的字段，令 `L=min(本地 Ring, 本地 Tree)`。随后 [`ncclTopoPreset`](../../src/graph/connect.cc#L109-L203) 对前 L 个槽写入邻居，复制到后 L 个槽。此时 `comm->nChannels` 仍是 L。本例 `L=2`。通道 0 在 A 上为 `[0,1]`，在 B 上为 `[2,3]`。此时 rank 0 的 `prev=-1, next=1`，rank 1 的 `prev=0, next=-1`。空位留给跨机边。
2. **交换后再收缩。** `bootstrapAllGather` 交换 `allGather3Data`。[逐 rank 合并](../../src/init.cc#L1916-L1955) 分别对 Ring 和 Tree 的条数、速率取最小值，对路径类型取较大值。最后把 `B=min(所有 rank 的 Ring 条数, 所有 rank 的 Tree 条数)` 同时写给 `comm->nChannels`、`ringGraph.nChannels`、`treeGraph.nChannels`。CollNet 图有自己的汇总值，不参与这个最小值。本例四个 rank 都给出 Ring 2、Tree 2，故 `B=2`，副本起点无需移动。
3. **再接跨机边。** [`connectRings`](../../src/graph/connect.cc#L304-L343) 将前一节点的出口接到本节点入口，本节点出口接到下一节点入口，两份使用相同环邻居。[`connectTrees`](../../src/graph/connect.cc#L560-L596) 给 `c` 和 `c+B` 分别填入两棵树的跨机父子关系。[`ncclGetDtree`](../../src/graph/trees.cc#L203-L243) 对偶数节点做镜像，对奇数节点做移位，能让不同节点分担树中的转发任务。

![从 rank 0 观察成对的全局 Ring，通道 0 与 2 正序，1 与 3 反序](visuals/channel-two-host-rings.svg)

从 rank 0 验算。通道 0 加上跨机边 `1→2` 和 `3→0` 后，`prev=3, next=1`。通道 1 的两个本地序列为 `[1,0]` 和 `[3,2]`，加上 `0→3` 和 `2→1` 后，`prev=1, next=3`。通道 0 和 2 虽然环相同，rank 0 在通道 0 的树中是根，子节点为 1、2，在通道 2 的树中父节点为 2，子节点为 1。

### 6.6 从共同条数 B 得到最终的 comm->nChannels

[`ncclTopoPostset`](../../src/graph/connect.cc#L1066-L1103) 先拼接，再确定有效槽数。下面用 C 表示每一步更新后的 `comm->nChannels`，除法按整数执行。

| 顺序 | 生效条件 | 本步算式 |
| --- | --- | --- |
| ① 使用两份拓扑 | 已完成上一节的拼接 | `C = min(32, 2*B)`。Preset 准备副本和这里更新数量共同完成**一次**翻倍 |
| ② 为 CollNet 增加通道 | `comm->collNetSupport == 1` 且 `collNetGraph.speedIntra > collNetGraph.speedInter` 且 `nRanks > nNodes` | `C = min(32, C + C/2)`。已支持 CollNet 时，即使不扩容也会调用 `connectCollNet` |
| ③ 应用上限 | 始终 | `C = min(C, ncclMaxNchannels())` |
| ④ 补到下限 | [`copyChannels`](../../src/graph/connect.cc#L918-L934) 从当前 C 开始复制，目标不大于当前值就不循环 | 数量等价于 `C = max(C, ncclMinNchannels())`，随后 `ncclBuildRings` 生成各通道的完整顺序 |

**代入本例。** `B=2`，成对后 `C=min(32,2×2)=4`。CollNet 关闭，上限 32、下限 0，最后 `comm->nChannels=4`。此时 `ringGraph.nChannels` 和 `treeGraph.nChannels` 仍为 2。

[`setupChannel`](../../src/init.cc#L803-L836) 调用 [`initChannel`](../../src/channel.cc#L66-L107)，为该编号初始化 `peers` 和 `workFifo`，并把完整环旋转到以本 rank 开头的 `userRanks`。`ring.index` 是本 rank 沿环相对 rank 0 的位置。即使两个槽的环顺序相同，也能各自排入不同数据片。

后续 [`ncclTopoComputeP2pChannels`](../../src/graph/paths.cc#L2096-L2165) 以 4 为初值。本地 NVLink 候选为 `2×max(1,int(22/22))=2`，远端默认候选也为 2。取最小值再分别向上取 2 的幂，得到 `p2pnChannels=4` 和 `p2pnChannelsPerPeer=2`。这次模型运行四个 rank 均为 **4 条集合通道、4 条点对点通道、每个对端 2 个候选偏移**。两种用途共享编号 0…3。

等到 [Ring 与 Tree 建链](../../src/init.cc#L2033-L2067)，才按实际邻接关系请求连接。增加通道可能增加队列和连接开销，瓶颈链路的物理带宽仍由硬件决定。[第 7 节](#channel-transport) 继续看选用哪种传输，[第 9 节](#channel-op) 看一次集合操作要用其中几条，[第 17 节](#channel-p2p) 看显式收发怎样共享编号。

### 6.7 改变条件后，哪些步骤会改变条数

以下是独立对照，分别改变速率、不同 rank 的图大小和环境参数，用于解读其他机器的日志。

#### 6.7.1 搜索结束前的高速复制

[搜索末尾的复制](../../src/graph/search.cc#L2851-L2876) 只在 `speedIntra >= 25.0` 时执行。把复制前的条数记为 `old`，以下按正条数计算。

```cpp
dupChannels = min(2 * old, graph->maxChannels);
divisor = DIVUP(dupChannels, old);  // 整数向上取整
graph->speedIntra /= divisor;
graph->speedInter /= divisor;
graph->nChannels = dupChannels;
```

| 复制前条数 × 节点内速率 | 上限 | 复制后 | 复制了什么 |
| --- | ---: | --- | --- |
| 4 × 30 | 16 | 8 × 15 | 把前 4 条 GPU 顺序和网络端点复制到后 4 条，两种速率都除以 2 |
| 3 × 30 | 4 | 4 × 15 | 只补第 4 条。`DIVUP(4,3)=2`，总评分也可能下降 |
| 4 × 30 | 4 | 4 × 30 | 已到上限，除数为 1 |
| 4 × 24 | 16 | 4 × 24 | 未到 25，不执行复制 |

此时 [`ncclTopoPrintGraph`](../../src/graph/search.cc#L2913-L2955) 打印的已经是返回值。只看到 `8 × 15`，还不能判断最初就是 8 条还是由 4 条复制而来。

#### 6.7.2 本地 8 条、全局只支持 6 条

**把副本移到正确的位置。** 本地 `L=8`，若其他 rank 最少只支持 `B=6`，就把旧槽 `8…13` 依次移到 `6…11`。后续代码按 `c+B` 寻找配对通道。若仍从 8 开始，通道 0 就会错配到旧的通道 6。

![8 条本地路径缩到 6 条后，副本起点从 8 移到 6，成对生成 12 个通道](visuals/channel-preset-pairs.svg)

[上下限解析](../../src/graph/connect.cc#L786-L891) 先读旧参数 `NCCL_MIN_NRINGS / NCCL_MAX_NRINGS`，再由对应的 `NCCL_MIN_NCHANNELS / NCCL_MAX_NCHANNELS` 覆盖，未指定的哨兵值是 `-2`。有效下限默认为 0，约束在 0…32，有效上限默认为 32，约束在 1…32。若人为设置下限 12、上限 8，代码先裁到最多 8，再补到 12。排查时要看两个设置及先后顺序。

| 假定各 rank 的图已返回 | B | 成对拼接 | CollNet 后 | 参数限制后 |
| --- | ---: | ---: | ---: | ---: |
| 对照，所有 rank 的 Ring 和 Tree 均为 8，关闭 CollNet | 8 | 16 | 16 | 默认 16 |
| 上图，某 rank 的 Tree 为 6，其他值至少为 6 | 6 | 12 | 12 | 默认 12 |
| 同上，满足 CollNet 扩容条件 | 6 | 12 | 18 | `NCCL_MAX_NCHANNELS=16` 时为 16 |
| 所有 rank 的较小值为 4，关闭 CollNet | 4 | 8 | 8 | `NCCL_MIN_NCHANNELS=16` 时复制到 16 |

CollNet 还要检查插件、显式启用、有效图、各 rank 的支持情况、[节点数阈值和单节点 rank 数](../../src/init.cc#L1958-L1980)。[默认节点阈值为 2](../../src/init.cc#L1156-L1162)，单节点最多 [`7+1` 个 rank](../../src/include/devcomm.h#L505)。后续 [建链失败也可能关闭 CollNet](../../src/init.cc#L2170-L2192)。仅凭最终通道数不能反推出使用了哪个算法。

#### 6.7.3 延伸到 16 条集合通道、4 条点对点通道

第 9 节和第 17 节使用下面这组条件说明调度。令所有 rank 对齐后 `B=8`，关闭 CollNet，另设 `NCCL_MAX_P2P_NCHANNELS=4`。

![从搜索结果到通信器，再分成集合通信与点对点两条路径](visuals/channel-count-stages.svg)

| 先找哪个变量 | 存在哪里、何时写入 | 本例中的含义 |
| --- | --- | --- |
| `graph->nChannels` | [ncclTopoGraph](../../src/include/graph.h#L229-L296) 保存一张通信图。搜索中有工作副本和已保存的较优图 | Ring、Tree 各算一次。假设对齐后各为 8 |
| `comm->nChannels` | [ncclComm](../../src/include/comm.h#L437-L454) 的集合通信通道数，初始化中会改写多次 | 全局拼接结束为 16，可用编号 0…15 |
| `comm->p2pnChannels` | 同一通信器中 Send/Recv 可用的编号范围 | 假设 `NCCL_MAX_P2P_NCHANNELS=4`，结果为 4 |
| `comm->p2pnChannelsPerPeer` | 本通信器在该 rank 上给各对端共用的偏移表长度 | 有远端 rank，且本例所有候选值至少为 2，默认网络候选为 2 |
| `info->nChannels` → `work->nChannels` | 本次集合操作的分片路数，复制到 [ncclWorkElem](../../src/include/devcomm.h#L707-L715) | [第 9 节](#channel-op) 的 160 KiB 例子会得到 5 |
| `channelId`、`bid` | 前者选 `comm->channels[]` 中的槽，后者给同一次集合操作的分片编号 | 分 5 路时 `bid=0…4`，对应的槽位取决于排队方式 |

**跟踪一个槽位。** [`comm->channels[3]`](../../src/include/comm.h#L293) 内有 [`ring`、`tree`、`peers` 和工作队列](../../src/include/devcomm.h#L880-L962)。运行 Ring 时用它的前驱和后继，运行 Tree 时用它的父子节点，向 rank 9 显式发送时可选它的 `peers[9].send[1]`。这些用途共享编号。通道数相加会重复计算，通道数也不能直接换算成物理链路条数或网卡队列对数。

<a name="channel-transport"></a>

## 7. transport 如何选，以及何时真正建链

见 [transport.cc](../../src/transport.cc)。

`ncclTransportP2pConnect` 的名字容易误导：它主要把待建连接写入位图。它并不承诺使用 GPU P2P，也不当场为每条边创建 QP。

后续 `ncclTransportP2pSetup` 按位图处理：

1. 对每个 channel/peer/方向调用 `selectTransport`。
2. 按 P2P、SHM、NET 等候选顺序执行 canConnect。
3. 对选中 transport 执行 setup，产生连接句柄。
4. 通过 bootstrap 交换句柄。
5. 调用 connect 完成本地映射或网络连接。
6. 标记 connected，将 connector 更新到设备 peer 表。

同机 P2P 映射在 [p2p.cc](../../src/transport/p2p.cc) 中处理。跨进程用 CUDA IPC handle 打开本地映射，不能直接把对端进程的裸虚拟地址当成自己的地址使用。SHM 则使用共享主机内存机制。

Ring 和 Tree 使用同一个 channel/peer/方向/索引 0 槽位时，已连接对象会被跳过，因此并非每搜索出一种算法就必然再复制完全独立的一套相同边。

## 8. 普通 AllReduce 从 API 到 kernel 的调用链

见 [all_reduce.cc](../../src/collectives/all_reduce.cc) 和 [enqueue.cc](../../src/enqueue.cc)。

![普通 AllReduce 的主机调用顺序、工作项、代理计划和 GPU 发射](visuals/channel-allreduce-calls.svg)

[应用入口](../../src/collectives/all_reduce.cc#L42-L60) · [参数和提交分支](../../src/enqueue.cc#L3758-L3827) · [填入队列和启动代理](../../src/enqueue.cc#L3142-L3160)

这里是普通非 group、非 CUDA Graph 的主线。group 保存操作后从 GroupEnd 统一提交；CUDA Graph 把相应 host setup 节点纳入图，不能把所有分支描述为立即调用同一段代码。

`ncclLaunchBarrier` 及 launch mode 还涉及同进程多个 GPU 的协调与 cooperative launch。并非所有配置都会在 `ncclLaunchKernel` 内走完全相同的一次 CUDA 调用。

<a name="9-算法和协议怎样选"></a>
<a name="channel-op"></a>

## 9. 通信器有 16 条，一次 AllReduce 用几条

一次普通、未聚合、多个 rank 的集合操作经过 [`ncclSetupCollKernel`](../../src/enqueue.cc#L1914-L1946) → [`computeColl`](../../src/enqueue.cc#L1501-L1528) → [`getAlgoInfo`](../../src/enqueue.cc#L1143-L1249)。先选算法和协议，再确定这次的通道数和每个线程块的线程数。单 rank 的内置归约有直接复制或无需复制的快捷路径。

### 9.1 调优模型用哪一个通道数

[`ncclTopoTuneModel`](../../src/graph/tuning.cc#L548-L599) 的起点是 `busBw = graphs[a]->nChannels × speed`。当节点数不超过 2 或算法为 CollNet 时取 `speedIntra`，其他情况取 `speedInter`。Ring 和 Tree 图在第 6.5 节被写成 B，第 6.6 节扩展的是 `comm->nChannels`。两机四卡例中，Ring 起始值为 `2×12=24 GB/s`，即使通信器已有 4 条，模型也不按 `4×12` 起算。第 6.7 节的 16 通道对照例若 Ring 速率为 15，起始值则为 `8×15=120 GB/s`。

代码还按架构、算法和协议修正带宽。例如 Ring AllReduce 用 `nRanks / (2*(nRanks-1))` 把总线带宽折算为算法带宽。非 AllReduce 的普通集合在这段建模代码中只为 Ring 建模。随后 [`ncclTopoGetAlgoTime`](../../src/graph/tuning.cc#L886-L917) 按下式估算耗时。

`time = lat * latCount + info->nBytes / (1000 * bw)`

`lat` 为模型延迟，`latCount` 取决于算法与聚合操作数，`bw` 为修正后的算法带宽。带宽为 0 的组合返回负值，被排除。若 `info->nChannels` 已有非零预算，带宽还会按 `info->nChannels / comm->nChannels` 的比例缩放。`getAlgoInfo` 选择非负耗时最小的组合，之后才进行下面的缩减。`NCCL_ALGO` 和 `NCCL_PROTO` 可筛选已有组合。

### 9.2 消息大小、线程数和阈值各从哪里来

[`ArgsCheck`](../../src/misc/argcheck.cc#L169-L174) 先算 `count × ncclTypeSize(datatype)`。AllGather 与 ReduceScatter 的接口参数给的是每个 rank 对应的份量，调度用的 `nBytes` 还要乘 `nRanks`。例如 8 个 rank，每份 32 KiB，调度时比较的是 256 KiB。AllReduce 的 32 KiB 输入直接按 32 KiB 比较。

[线程数初始化](../../src/graph/tuning.cc#L442-L451) 和 [阈值初始化](../../src/graph/tuning.cc#L776-L821) 给出以下默认值。`nt` 是调优循环开始时的线程数，`threadThreshold` 乘线程数后表示一条通道参与判断的字节门槛。

| 算法和协议 | 初始 `nt` | 默认 `threadThreshold` | 每条通道的比较值 |
| --- | ---: | ---: | --- |
| Ring + Simple | 图的 `speedIntra × nChannels ≤ PCI_WIDTH` 时 256，否则 512 | 64 | 16 KiB 或 32 KiB |
| Tree + Simple | 512 | 64 | 32 KiB |
| Ring + LL | 512 | `8 × nRanks` | `4 KiB × nRanks` |
| Tree + LL | 512 | 8 | 4 KiB |
| Ring 或 Tree + LL128 | 640 | 8 | 5 KiB |
| CollNet + Simple | 512 | 512 | 起始为 `256 KiB × nHeads`，分段调整 |

[`PCI_WIDTH` 在本版为 12](../../src/graph/topo.h#L26-L46)。[线程数常量](../../src/include/devcomm.h#L178-L255) 与 [阈值常量](../../src/include/comm.h#L72-L82) 可以对照阅读。`NCCL_NTHREADS`、`NCCL_LL128_NTHREADS` 和 `NCCL_THREAD_THRESHOLDS` 会影响对应设置，核对日志时优先使用实际值。

### 9.3 Ring 和 Tree 怎样逐条减少通道

[源码核心循环](../../src/enqueue.cc#L1203-L1249) 如下，`nc` 是本操作当前候选通道数，初值为已有正预算或 `comm->nChannels`。

```cpp
while (info->nBytes < nc*nt*threadThreshold) {
  if (nc >= 2) nc--;
  else if ((nt % 128) == 0) nt/=2;
  else break;
}
```

只要 `nc≥2`，每轮只减一条。减到 1 条仍过小时，才检查线程数能否减半。判断是严格小于，正好达到门槛就停止。默认正阈值且乘积在整数范围内时，可以用下面的等价式手算**通道数**，线程数仍要继续按循环判断。

`每条门槛 = 初始 nt × threadThreshold`

`本次通道数 = min(初始 nc, max(1, floor(nBytes / 每条门槛)))`

**16 通道对照例固定为 Ring + Simple，初始 nc=16、nt=512、阈值=64。** 这样可以单独观察消息大小的影响。若交给模型自动选择，小消息可能走 LL 或 Tree，需改用相应行。

| `nBytes` | 最后几次判断 | `info->nChannels` | `info->nThreads` |
| --- | --- | ---: | ---: |
| 512 KiB | `512 < 16×32` 不成立，保持原值 | 16 | 544 |
| 511 KiB | `511 < 512`，降到 15。`511 < 480` 不成立 | 15 | 544 |
| 160 KiB | 从 16 逐条减到 6。`160 < 192` 成立，`160 < 160` 不成立 | 5 | 544 |
| 8 KiB | 通道先降到 1。`nt` 依次从 512 降到 256、128，`128×64=8192` 字节 | 1 | 160 |

Simple 在循环结束后才加同步线程。Ring 加 1 个线程束，即 32 个线程。Tree 和 CollNet 再加 3 个线程束，合计加 128。LL、LL128 不执行这段加法。举例说，不能把日志中最终的 544 代回上面的初始门槛。`NCCL_MIN_NCHANNELS=16` 影响通信器，单次小消息仍然能降到 1 条。

**CollNet 单独计算。** [`ncSwitch` 分支](../../src/enqueue.cc#L1214-L1232) 按 16、8、4、2、1 逐档处理。消息小于 `nc × nt × nHeads × threadThreshold` 且 `nc > ncSwitch` 时可减一。减之前若 `nc == ncSwitch + ncSwitch/2` 则先把阈值减半。比如 `nc=12`、`ncSwitch=8` 时，满足减通道条件就会先把默认 512 降为 256，再把 12 降为 11。此分支没有 Ring/Tree 的线程减半循环。

### 9.4 聚合多次操作时怎样预分配通道

[`ncclSetupAsyncKernels`](../../src/enqueue.cc#L2154-L2262) 对同一通信器只有一个集合操作时，将 `info->nChannels` 清零再走普通流程。多操作聚合时，先估算每条通道应承载多少数据。

1. `channelSize` 优先取正的 `NCCL_AGG_CHANNEL_SIZE`。否则，支持 CollNet 且首个操作为 AllReduce 时取 256 KiB，其他情况取 [`2 MiB × min(16,nRanks)`](../../src/include/enqueue.h#L22-L27)。
2. 当 `asyncTotalSize < channelSize × comm->nChannels` 且 `channelSize > 512` 字节时，持续把 `channelSize` 减半。每个操作分到 `min(comm->nChannels, max(1, DIVUP(nBytes,channelSize)))` 条。这里按覆盖容量**向上**取整。
3. 操作类型、归约操作码和数据类型都相同，就给合成的 `total` 计算算法、协议、线程数，再将这三项写回各操作。每个操作保留自己的通道数。[`computeColl`](../../src/enqueue.cc#L1506-L1516) 看到通道和线程均已指定会跳过单独选择。异构操作则可从预分配通道数出发分别调优。

例如 4 个 rank、8 条集合通道、关闭 CollNet，聚合两次同类型的 AllReduce，输入各为 3 MiB 和 5 MiB。初始 `channelSize=8 MiB`，总量 8 MiB 不足以填满 8 条，依次减到 4、2、1 MiB。最终分给两个操作 3 条和 5 条。合成操作以 `min(3+5,8)=8` 条和 `DIVUP(8,8)=1` 个每通道操作参与选型。

## 10. step、slice、chunk、loop 怎样联系

见 `computeColl` 和 `prims_simple.h`。完整的张量地址、Proxy 进度和算法对照见 [Host 代理与 GPU 数据分片](14_Host代理_GPU数据传输与分片.md)。

| 单位 | 作用 |
| --- | --- |
| step | 协议循环缓冲区的进度单位 |
| Simple 的 slice | 算法块内单次处理的数据片，连接进度一次增加 sliceSteps。LL128 的 DataEltPerSlice 表示一个 warp 的协议装填单位 |
| chunk | 算法层分块，可跨 chunkSteps 个 step |
| loop | 覆盖一批 channel/rank 分块的一轮算法处理 |

本版本 `NCCL_STEPS=8`。在主机侧，基础 `stepSize` 为协议缓冲大小除以 8。Simple 的默认缓冲受主机 CPU 架构影响，见 [协议缓冲默认值与覆盖方式](../../src/init.cc#L1053-L1147)。LL/LL128 因为携带 flag，有效数据大小还要打折；不能直接按原始 buffer 字节数估算有效 payload。

对 Ring 而言，AllGather 和 ReduceScatter 每轮各有 `nRanks−1` 个算法步，AllReduce 合起来是 `2×(nRanks−1)`。设备原语中还包含本地读写，不能靠数调用行数推算网络传输步数。

**通道数怎样改变传输轮数？** 沿用两机四卡的 4 个 rank，每个 rank 输入 128 MiB，固定 Ring AllReduce、Simple 协议、4 MiB 缓冲区。第一行使用第 6.6 节得到的 4 条通道。后两行假设提高通道下限并且本次操作用满，便于比较。[`NCCL_STEPS=8`](../../src/include/devcomm.h#L124)，[`ALLREDUCE_CHUNKSTEPS=4`](../../src/include/collectives.h#L234)，所以 `stepSize=512 KiB`，`chunkSize=2 MiB`。[`getLoopInfo`](../../src/enqueue.cc#L1348-L1362) 给出每条通道每轮 4 块，归约分散和全收集各走 3 步，共 6 个算法步。

| 操作实际路数 | 所有通道一轮覆盖的用户数据 | `nLoops` | [每条相应 Proxy 操作的 `nsteps`](../../src/enqueue.cc#L1628-L1661) |
| ---: | --- | ---: | --- |
| 4（第 6.6 节，假定本次用满） | `4 × 4 × 2 MiB = 32 MiB` | 4 | `6 × 4 × 4 = 96` |
| 8 | `8 × 4 × 2 MiB = 64 MiB` | 2 | `6 × 2 × 4 = 48` |
| 16 | `16 × 4 × 2 MiB = 128 MiB` | 1 | `6 × 1 × 4 = 24` |

![Ring Simple 输入在 8 路与 16 路下的轮次和分片范围](visuals/channel-ring-split.svg)

上图对比表中后两行的通道预算，每格标记 `bid`。第二行的 `bid=3` 负责 `[24,32)` MiB。每条通道的工作减少，通信器的 rank 数和环上每轮的算法步数保持不变。实际需要 Proxy 推进的连接由传输方式决定。继续看 [第 14 章的数据切分图](14_Host代理_GPU数据传输与分片.md#diagram-slicing-hierarchy)。

**再看第 14 章为什么可以设为 2 条、288 个线程。** [该章的 4,197,804 个 float](14_Host代理_GPU数据传输与分片.md#51-先从物理缓冲换算到用户数组) 共 16,791,216 字节。一种满足算例的配置是通信器有 2 条集合通道，选中 Ring + Simple，初始 `nt=256`，阈值 64。总门槛只有 `2×256×64=32,768` 字节，不会减通道。再加 32 个同步线程，得到 288。首轮按 `2×4×2 MiB=16 MiB` 覆盖，还剩 14,000 字节，因此也有两轮、每条相应代理操作 48 步。这解释了示例的前提，不能仅由输入长度反推通信器有 2 条。

<a name="channel-work"></a>

## 11. FIFO 怎样把主机任务交给 GPU

| 位置 | 哪个数字被谁使用 |
| --- | --- |
| [`computeColl`](../../src/enqueue.cc#L1513-L1528) | 将 `info->nChannels` 写进 `work->nChannels`，线程数换算成 `header.nWarps` |
| [`ncclEnqueueHostSetup`](../../src/enqueue.cc#L3142-L3160) → [`ncclEnqueueCollKernel`](../../src/enqueue.cc#L2999-L3068) | 循环遍历本操作的 `bid`。用 `getNextChannel` 选实际 `channelId`，把它交给 `proxyOp`，把 `bid` 交给工作项，并入选中通道的队列 |
| [`getNextChannel`](../../src/enqueue.cc#L2006-L2069) | 普通轮转用 `lastChannel % comm->nChannels` 再自增。聚合默认按 `channel->totalSize` 最小者选，支持 [`NCCL_AGG_ALLOC_MODE=ROUND_ROBIN`](../../src/init.cc#L546-L555) |
| [`setupLaunch`](../../src/enqueue.cc#L456-L516) → [设备入口](../../src/collectives/device/common.h#L538-L562) | 非 CUDA Graph 模式按最大有任务通道号加一确定网格宽度，空洞补空操作。设备用 `blockIdx.x` 定位通道。第 0 个线程块还可能直接取内联的首个工作项 |
| [Ring AllReduce](../../src/collectives/device/all_reduce.h#L147-L249) | 设备入口的局部 `bid=blockIdx.x` 用于找通道。进入算法后，`args->bid` 才是操作内分片编号，`args->nChannels` 是本操作路数 |

例如同一批操作按轮转分配，前面的任务已占用 14 个位置，[本批结束才清零](../../src/enqueue.cc#L896-L906)。下一次轮转起点为 14，通信器有 16 条，当前操作分 5 路。其 `bid=0,1,2,3,4` 分别落在 `channelId=14,15,0,1,2`。其中通道 0 处理的是本操作第 3 路。Simple 的元素偏移按 `gridOffset + (bid*nranks + chunk)*realChunkSize` 计算，LL 与 LL128 则按 `gridOffset + (chunk*nChannels + bid)*realChunkSize` 计算。

聚合时，如果前一条 work 的 funcIndex、线程配置和剩余容量允许，可以把更多元素装在同一条 512 字节记录中。这样减少描述和发射开销，但不改变应用操作语义。

设备端按 `funcIndex` 选择算法和协议，处理当前记录后继续读队列，直至 `isLast` 或中止。通道 0 的首项满足内联条件时从内核参数 `first` 取出，其他工作从 `workFifoDev` 读取并更新队列消费进度。

FIFO 记录已被读入 GPU 与用户通信已经完成是不同概念。前者允许 CPU 复用工作描述槽，后者还需要实际数据计算和网络操作结束。

## 12. Ring AllReduce 的设备实现逐段解释

见 [all_reduce.h](../../src/collectives/device/all_reduce.h) 的 `runRing`。

以一个 channel、4 个 rank 和输入分成 A/B/C/D 四块为例。每个 rank 都有 A/B/C/D 的一份本地输入。不同 rank 从不同块开始沿环发送，使各条边形成流水线。

| 设备阶段 | 原语 | 对数据做什么 |
| --- | --- | --- |
| 起始发送 | send | 把一个本地输入块传给 next |
| 向前归约 | recvReduceSend | 收到前驱部分和，加上本地该块，再传给 next |
| 完成某块归约 | directRecvReduceCopySend | 加入最后贡献，把完整结果写本地输出并继续发送 |
| 传播完整结果 | directRecvCopySend | 收到已完成的块，保存后继续转发 |
| 收尾 | directRecv | 收到最后缺少的结果块 |

对 4 rank，每块获得完整归约需要沿环传递 3 轮，随后完整结果再传播 3 轮。实现把阶段交界处的归约、保存及向前发送融合，不能理解为先调用独立 ncclReduceScatter API，再调用独立 ncclAllGather API。

若各 rank 输入为：

| rank | A | B | C | D |
| --- | ---: | ---: | ---: | ---: |
| 0 | 1 | 2 | 3 | 4 |
| 1 | 10 | 20 | 30 | 40 |
| 2 | 100 | 200 | 300 | 400 |
| 3 | 1000 | 2000 | 3000 | 4000 |

求和后的每个 rank 输出都是 [1111, 2222, 3333, 4444]。中途各 rank 负责完成哪一个块由内部 ring index 决定，最终公开结果不依赖这项安排。

每 rank 的理想环发送量约为 `2*(N-1)/N * inputBytes`，接收量同阶。这是算法 payload 模型，不包含协议 flag、对齐和控制流量，也不直接给出连接数。

## 13. Tree AllReduce 的两种设备执行组织

`runTreeUpDown` 分成向上归约和向下广播。叶子发送本地输入；中间节点合并子节点与自己数据后继续上送；根形成结果，再向下传播。

`runTreeSplit` 把部分线程分给上行归约、部分线程分给下行传播，让同一个 block 可以更好地流水推进。根和非根使用不同原语组合。

两者使用初始化准备的 tree.up/down，不会在 GPU 运行时重新查询系统拓扑或搜索父节点。设备端融合归约能避免把数据搬回 CPU 逐元素求和。

## 14. Simple 协议怎样完成一次收发/归约

见 [prims_simple.h](../../src/collectives/device/prims_simple.h)。

`send`、`recvReduceSend` 等友好命名最终落入模板化 `genericOp`。模板参数控制是否 Recv/Send、是否访问本地 Input/Output、是否允许 direct 以及 fan-in/fan-out。

一次 slice 的主要工作是：

1. waitPeer：等待输入可用或发送位置有空位。
2. 为本次 slice 组装源和目标指针。
3. 多线程执行复制或融合归约/复制。
4. 按路径要求执行线程同步和内存 fence。
5. postPeer：发布新进度，使消费者读取或生产者复用空间。

direct 只是原语能够选择直接访问映射、输入或输出的一类能力。跨机路径中，directSend 名字不表示 GPU 在写 NIC doorbell；检查它使用的 connector、direct 标记与 Proxy 才能确定真实执行路径。

## 15. LL 与 LL128 为什么适合不同场景

见 [devcomm.h](../../src/include/devcomm.h) 和 [prims_ll.h](../../src/collectives/device/prims_ll.h)、[prims_ll128.h](../../src/collectives/device/prims_ll128.h)。

| 协议 | 数据/同步组织 | 有效载荷比例 | 主要取舍 |
| --- | --- | --- | --- |
| Simple | 较大数据段，独立进度和控制字段 | 不使用 LL 这类每行 flag 编码 | 面向吞吐与较大分块 |
| LL | 16B 行中两组 32bit 数据与 32bit flag | 8/16=50% | 细粒度可用性轮询，额外带宽开销较大 |
| LL128 | 128B 行中 15 个 64bit 数据与 1 个 flag | 120/128=93.75% | 减少 flag 开销，仍有平台和可见性要求 |

接收方必须观察到正确的 flag 才认为该粒度有效。flag 放置、序号推进、清理和 RDMA 写入粒度都属于正确性设计，不能只把它看成“多加几个状态字”。

网络 Proxy 对这些协议也有专门就绪判断。例如 LL 需要检查 flag；LL128 主机缓冲情形不能简单地在 tail 变化后立即发送所有内容。

## 16. ncclSend/ncclRecv 和 group 的真实流程

见 [sendrecv.cc](../../src/collectives/sendrecv.cc)、[group.cc](../../src/group.cc)、[enqueue.cc](../../src/enqueue.cc)。

Send/Recv 内部各包一层 GroupStart/End，外部 group 可以继续嵌套。只有最外层 End 提交，适合把彼此依赖的多对收发一起排队。

![Send 和 Recv 从候选通道预连接到分段选择 channelId，再提交工作](visuals/channel-sendrecv-calls.svg)

[保存点对点任务](../../src/enqueue.cc#L3777-L3791) · [启动预连接线程](../../src/group.cc#L933-L951) · [建立连接](../../src/group.cc#L454-L467) · [实际收发切段](../../src/group.cc#L1158-L1216) · [主机提交](../../src/group.cc#L1294-L1333)

group 的节点调度和分块使互相匹配的收发能够推进，减少某些 channel 过载。单 peer 本次实际分配的 channel 数可因大小和整体负载低于上限。

[device/sendrecv.h](../../src/collectives/device/sendrecv.h) 把 P2P 工作分给不同 warp group，使用 Simple 协议和连接索引 1。向 self 的匹配通信可以执行本地复制。

显式 0 字节发送/接收被保留为同步操作，因此不能一律认为 count=0 就没有协议或连接行为。另一方面，没有调用对应 peer 的操作也不等于框架会自动补一个空发送；要看应用生成了哪些 API 调用。

<a name="17-8-p2p-channels2-per-peer的精确读法"></a>
<a name="channel-p2p"></a>

## 17. 点对点通道总数、每个对端的候选数和实际编号

### 17.1 为什么 16 条集合通道可以配 4 条点对点通道

[`initTransportsRank`](../../src/init.cc#L2216-L2224) 在调优模型之后调用 [`ncclTopoComputeP2pChannels`](../../src/graph/paths.cc#L2096-L2165)。此处 P2P 表示显式 `ncclSend/ncclRecv` 的调度，跨机走 NET 也用这套编号。下文用 P 表示 `comm->p2pnChannels`，K 表示 `comm->p2pnChannelsPerPeer`。

| 步骤 | 源码运算 | 16 通道对照例 |
| --- | --- | --- |
| ① 求总数初值 P₀ | `min(comm->nChannels, NCCL_MAX_P2P_NCHANNELS)` 后再与 `NCCL_MIN_P2P_NCHANNELS` 取最大值。[默认上限 32、下限 1](../../src/graph/paths.cc#L2009-L2015) | `max(1,min(16,4))=4`。若两个参数都未设置，此例为 16 |
| ② 求每个对端的预算初值 | 先令 `minChannels=P₀`。遍历本地拓扑的**每块 GPU** 和通信器的**每个 rank**，把非负的候选值一起取最小值 | 有远端 rank，网络候选默认 2，本例没有更小候选，结果为 2 |
| ③ 分别向上取 2 的幂 | `K=nextPow2(minChannels)`，`P=nextPow2(P₀)`。函数[从 1 开始左移](../../src/graph/paths.cc#L2034-L2042) | `P=4, K=2`。若 P₀ 为 6，P 会变成 8，即使之前写了上限 6 |
| ④ 补齐通道 | 只对 `comm->nChannels ≤ c < P` 调用 `initChannel`。[`devCommSetup`](../../src/init.cc#L648-L649) 复制 `max(comm->nChannels,P)` 个通道结构 | 对照例复用 0…3，仍复制 16 个。若集合为 6、P 为 8，才会补 6、7 两个编号 |

[`ncclTopoGetNchannels`](../../src/graph/paths.cc#L1968-L2001) 每次返回一个候选值。最终的 K 是遍历后得到的一个字段，通信器中各个 peer 都使用同一个 K。

| 对端关系 | 返回值 | 例子 |
| --- | --- | --- |
| 本地拓扑能找到该 rank，且 `g==peer` | `-1`，外层跳过 | 自身不会把最小值降至 0 |
| 本地 `path->type == PATH_NVL` | `2 × max(1, int(path->width / nvlWidth))`，先截断再乘 2 | [计算能力 80 的模型宽度为 22](../../src/graph/topo.h#L640-L646)。路径宽度 44 得 4，66 得 6 |
| 本地其他路径，包括 `PATH_NVB` | 2 | 即使其他路径都得到 6，一条此类路径也能把最小值降至 2 |
| 本地 GPU 表中找不到该 rank | [`NCCL_NCHANNELS_PER_NET_PEER`](../../src/graph/paths.cc#L1932)，默认 2 | 多机有远端 rank 时常见这一项。设为 4 后，本地仍有候选 2 就仍取 2 |

例如 P₀ 为 16、所有非自身候选最小值为 6，最后 K 为 8。若同一组里加入默认网络候选 2，K 就变成 2，P 仍为 16。参数排查要分清 `NCCL_MAX_P2P_NCHANNELS` 改的是总编号范围，`NCCL_NCHANNELS_PER_NET_PEER` 只改网络那一项。总数和候选数都要考虑最后的向上取整，配置时应确保结果在 [32 个静态槽位](../../src/include/comm.h#L293) 内。

<a name="channel-map"></a>

### 17.2 同一条消息的两端怎么算到同一个 channelId

[构造偏移表](../../src/graph/paths.cc#L2142-L2164) 时，按总数 P 的二进制编号位宽逐位反转索引。P=8 时用 3 位，索引 1 的 `001` 翻为 `100`，得到 4。K=2 就只生成前两个偏移 `[0,4]`。若 P=4 则只用 2 位，前两个偏移是 `[0,2]`。

[`ncclChannelComputeBase` 与 `ncclChannelComputeFromBase`](../../src/include/channel.h#L63-L161) 还需要知道双方的节点编号和节点内位置。统一按“接收方减发送方”书写如下。发送端用 peer 减自己，接收端用自己减 peer。

`step  = (maxLocalRanks + 接收方本地序号 - 发送方本地序号) % maxLocalRanks`

`delta = (nNodes + 接收方节点号 - 发送方节点号) % nNodes`

`p2pGroupSize = NCCL_MAX_WORK_ELEMENTS_P2P / 2`

`base = 单节点时取 step，多节点时取 delta + floor(step / p2pGroupSize)`

`channelInc = chunk % K`

`channelId  = (base + comm->p2pChannels[channelInc]) % P`

这里的 `step` 描述节点内位置差，`chunk` 从 0 开始数本次发送或接收的通道段。`p2pGroupSize` 来源见 [工作项大小](../../src/include/devcomm.h#L737-L775) 与 [工作项容量](../../src/include/devcomm.h#L805-L816)。对照例 P=4、K=2、base=1 时，候选通道为 1、3。换成 P=8、K=2、base=1 时，候选通道为 1、5。

<a name="channel-send-example"></a>

### 17.3 候选数为 2，为什么发大消息也可能只用 1 条

[`ncclSaveP2p`](../../src/enqueue.cc#L2370-L2419) 先遍历 K 个偏移，为非自身且未连接的 `send[1]` 或 `recv[1]` 设置预连接位。排程时 [`ncclGroupEnd`](../../src/group.cc#L1020-L1035) 独立计算本次能怎样切段。源码使用整个通信器的 `nRanks`，即使这次只给一个 peer 发消息也用这个数。

```cpp
int nChannelsMin = K, nChannelsMax = K;
while (nChannelsMin*nRanks > P   && nChannelsMin > 1) nChannelsMin /= 2;
while (nChannelsMax*nRanks > P*4 && nChannelsMax > 1) nChannelsMax /= 2;
```

[`getP2pChunkSize`](../../src/group.cc#L510-L526) 从 `nChannelsMin` 开始均分。令 `S=buffSizes[SIMPLE]/NCCL_STEPS`，取 `size=max(S,DIVUP(totalSize,nChannelsMin))`。当 `size > 4*S` 且候选通道数还能在 `nChannelsMax` 范围内翻倍时，翻倍后重新向上均分，最后将 `size` 向上对齐到 S 的整数倍。`4*S` 是继续尝试翻倍的门槛，通道不足时允许最终段长超过它。

[切段循环](../../src/group.cc#L1158-L1216) 截断尾段，[`scheduleSend`](../../src/group.cc#L379-L382) 和 [`scheduleRecv`](../../src/group.cc#L427-L430) 用段号映射通道。对正长度的一条消息，实际段数是 `DIVUP(totalSize, 对齐后的段长)`。显式 0 字节按同步操作处理。下面固定 Simple 缓冲为 [非 ARM 默认 4 MiB](../../src/init.cc#L1053-L1140)，S 为 512 KiB，翻倍门槛为 [4 倍 S](../../src/include/collectives.h#L279)，即 2 MiB。

![同样 8 MiB 的一次跨节点发送，128 个 rank 和 8 个 rank 的取值、候选通道与实际切段对比](visuals/channel-p2p-selection.svg)

**本节的 16 通道对照例采用 16 台机器，每台 8 块 GPU，一个通信器覆盖 128 个 rank。** 假设按节点连续编号，rank 0 发给 rank 8，两端的本地序号均为 0。`step=0`、`delta=1`，所以 `base=1`。

| 追踪量 | 128 个 rank，P=4，K=2 | 改用 2 台 × 4 卡，8 个 rank，P=8，K=2，rank 0 发给 rank 4 |
| --- | --- | --- |
| 预连接候选 | 1、3 | 1、5 |
| `nChannelsMin` | `2×128>4`，降至 1 | `2×8>8`，降至 1 |
| `nChannelsMax` | `2×128>4×4`，降至 1 | `2×8≤8×4`，保持 2 |
| 发送 8 MiB | 初分 8 MiB，无法再翻倍，最后一段 8 MiB | 初分 8 MiB，可以再翻倍一次，最后两段各 4 MiB |
| 实际传数据的编号 | 只有 `channelId=1` | `channelId=1,5` |

128 个 rank 的例子中，8 MiB 仍会在通道内部拆成更小的传输块。向多个对端发送时，其他 peer 可有不同的 `base`。例如 rank 0 同时发给 rank 8、16、24、32，各自第一段分别落在 1、2、3、0。一个对端仅用一条与多个对端合起来用满四条可以同时成立。若只启动编号 1、5 的工作，普通非 Graph 发射可能包含 6 个线程块，其中 0、2、3、4 对应空操作。

<a name="channel-p2p-2336"></a>

### 17.4 接回第 14 章的 2,336 KiB 算例

[第 14 章](14_Host代理_GPU数据传输与分片.md#p2p-channel-id) 设定 2 台 × 4 卡、P=8、K=4。要在普通跨机配置下得到这组预算，可以令 `comm->nChannels=8`、点对点总数采用默认设置、`NCCL_NCHANNELS_PER_NET_PEER=4`，同时保证本地所有非自身候选至少为 4。多机默认的网络候选 2 无法直接给出 K=4。

- rank 1 发给 rank 6。节点内序号分别为 1、2，`step=1`、`delta=1`，通常 64 位构建下 `p2pGroupSize=8`，得到 `base=1`。偏移 `[0,4,2,6]` 对应候选 `[1,5,3,7]`。
- `nChannelsMin` 从 4 降到 2 再降到 1，`nChannelsMax` 因 `4×8=8×4` 保持 4。初分 2,336 KiB 超过 2,048 KiB，试用 2 条后每段 1,168 KiB，已不超过门槛。
- 1,168 KiB 向上对齐到 1,536 KiB，尾段剩 800 KiB。实际只用 1、5 两条。若其他条件不变、K 改成默认网络限制下的 2，这条消息仍会切成相同的两段，但预连接候选从 4 个减为 2 个。

`NCCL_IB_QPS_PER_CONNECTION` 在 [内置 InfiniBand 后端](../../src/transport/net_ib.cc#L1966) 决定每个相应连接的队列对数量，不进入以上通道计算。估算实际资源还需追踪 peer、方向、连接索引、网络连接复用和注册缓存，见 [第 04 章](04_Proxy_RDMA与QP_MR资源核算.md)。

<a name="channel-debug"></a>

### 17.5 在自己的机器上复核这些数字

运行已有 NCCL 程序前可先打开初始化和拓扑日志。多进程分别写文件时可用主机名和进程号区分。

```bash
export NCCL_DEBUG=INFO
export NCCL_DEBUG_SUBSYS=INIT,GRAPH,COLL
export NCCL_DEBUG_FILE=/tmp/nccl.%h.%p.log
export NCCL_GRAPH_DUMP_FILE=/tmp/nccl-graph.xml
export NCCL_GRAPH_DUMP_FILE_RANK=0
```

| 要核对的问题 | 看哪个输出或断点 | 如何判断 |
| --- | --- | --- |
| 每条路径的数据从哪里来 | 在 `init.cc:1610` 和 `1614` 调用后，查看源节点的 `paths[目标类型][下标]` | 对照两次的 GPU 和 NET 数量、目标 ID、跳数和宽度，裁剪后重新确认下标 |
| 端口是否还占用 | `search.cc:1716` 和 `1806` 附近 | 同时看 `net->net.width` 和 `net->net.maxChannels`。本例第二条换起点时仍为 26 和 30，第三条试占时变成 14 和 29 |
| 哪一跳不满足要求 | `search.cc:341`、`443`、`452` | 检查 `link->width`、`fwSpeed`、`revSpeed` 和 `step`，观察回滚 |
| 哪一条图被保存 | `search.cc:1417`、`1420`、`1426` | 比较 `graph->nChannels`、`saveGraph->nChannels` 和 `copy` |
| 本机搜到几条 | [`Pattern … nChannels … speed …`](../../src/graph/search.cc#L2913-L2914)，或[指定 rank 导出的图](../../src/init.cc#L1685-L1692) | 依次看 Ring、Tree、CollNet。此时还没跨 rank 对齐。确认高速复制前的数量要在 `search.cc:2864` 看 `graph->nChannels` |
| 哪一步从 8 变 6、又从 6 变 12 | `init.cc:1947` 执行后，`connect.cc:1081` 和 `1100` 执行后 | 依次记录共同条数、成对条数、最终条数。检查 CollNet 条件以及新旧环境变量 |
| 通信器最终给多少 | [`coll channels, … p2p channels, … p2p channels per peer`](../../src/graph/paths.cc#L2164) | 依次记录 C、P、K，不要把第 3 项乘上 peer 数作为总通道数 |
| 单次集合到底用了多少 | [`getAlgoInfo` 的算法日志](../../src/enqueue.cc#L1196) 和 [`computeColl` 的 `nchannels / nthreads / nloops / nsteps`](../../src/enqueue.cc#L1659-L1661) | 需要编译时 [`TRACE=1`](../../makefiles/common.mk#L86-L87)，运行时 `NCCL_DEBUG=TRACE` 并包含 `COLL`。未开启 [`ENABLE_TRACE`](../../src/include/debug.h#L76-L91) 的构建可用调试器看 `info->nChannels` |
| 给某个对端的哪一段走哪条 | `group.cc:1035` 后看上下界，在 `group.cc:381/429` 看 `peer, chunk, channelId` | 对比 `enqueue.cc:2392/2415` 的候选编号。候选多、实际少可先检查 `nRanks` 和对齐后的段长 |

**排查顺序**　先确认正在看的通信器包含多少 rank，再核对图、C、P、K，最后对照单次操作的通道数与编号。16 台机器各 8 卡的集群上，一个只含 8 个 rank 的通信器应代入 8。不同通信器需要分别计算。

## 18. AllGather、ReduceScatter、Broadcast、Reduce 的差别

| 操作 | 输入/输出语义 | 主要执行特征 |
| --- | --- | --- |
| AllGather | 每 rank 提供一份贡献，每 rank 得到所有贡献 | 沿 Ring 传播，输出保持用户 rank 顺序 |
| ReduceScatter | 每 rank 提供所有分块，每 rank 只保留自己分块的归约结果 | Ring 归约并分发，不再传播所有结果 |
| AllReduce | 每 rank 输入相同形状，所有 rank 得到归约结果 | Ring 的 RS+AG 语义或 Tree/CollNet 路径 |
| Broadcast | root 提供数据，各 rank 得到同一内容 | 数据传播，无跨 rank 归约 |
| Reduce | 各 rank 提供输入，root 得到归约结果 | 结果只要求 root 有效 |
| Send/Recv | 两个 peer 之间传递数据 | group 调度、Simple、连接索引 1 |

不能把 “AllGather+ReduceScatter” 在任意模型后端的出现，直接等价为一次 NCCL AllReduce 的同一资源行为。API 调用顺序、communicator、驻留连接和算法可能不同。

## 19. CUDA Graph 与内存注册术语

`ncclGetCudaGraph` 检查捕获状态，`ncclCudaGraphHostSetup` 把相应 host 工作纳入 CUDA Graph，QueueInfo 等对象需要活到重放所需时刻。

`NCCL_GRAPH_REGISTER`、IPC buffer exchange 以及工作类型 RegColl 涉及图和特定直接缓冲路径。看到“Register”不能自动认定它等于 IB `ibv_reg_mr`。是否创建网络 MR，要沿 NET 后端的 regMr 调用继续查。

本导读描述普通协议缓冲路径；CUDA Graph、CollNet 或外部插件的特殊资源需要逐分支另计。

## 20. 返回、完成和销毁的时间关系

| 时刻 | 可以说明什么 | 不能直接说明什么 |
| --- | --- | --- |
| NCCL API 返回成功 | 本次主机路径已按 API 语义处理/提交 | GPU 和远端结果已经全部完成 |
| 最外层 GroupEnd 返回 | group 已按当前模式完成主机提交阶段 | 所有 CUDA 工作已经完成 |
| 某个网络 request done | 该后端请求的要求完成事件已收齐 | 所有 peer 的 collective 已结束 |
| GPU 通信 stream 完成 | 该流中对应已提交工作完成 | communicator 的持久 QP/MR 已释放 |
| communicator 销毁完成 | 其连接、缓冲和代理等走完相应释放路径 | 其他 communicator/进程的资源也释放 |

跨机 deadlock 调试时，应定位具体等待阶段：初始化 bootstrap、transport connect、GPU waitPeer、Proxy 等 GPU 就绪、IB 等接收方 FIFO、CQ 完成，还是 GPU 等消费/flush 发布。只看到 CPU 停在 API 或 GPU 利用率很高，无法区分这些情况。
