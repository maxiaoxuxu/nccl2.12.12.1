# 第三章　从创建通信器到四块 GPU 完成一次求和

[返回总览](README.md) · [Proxy 与 RDMA](04_Proxy_RDMA与QP_MR资源核算.md)

**先看两张图。** [单机四卡，无 NET](#local-search-figure) 看同一条通道如何递归选卡。再看 [两机各四卡，有 NET](#net-search-figure)，观察网口怎样影响同一组 GPU 的连接顺序。第 4.6 节切回两机各两卡，与后面四个 rank 的求和例子衔接。

[算路径](#topo-paths) · [函数调用](#topo-recursion) · [带宽扣减](#topo-path-budget) · [逐步回放与逐通道查询](visuals/channel-search-lab.html) · [其他接法](#topo-matrix) · [24 和 70 的来源](#two-host-numbers) · [实际选通道](#channel-op) · [显式收发](#channel-p2p) · [断点](#channel-debug)

原始源码基线为 `04832308d0885226169b9376c1ba4f17b0cb6484`。通道计算与行号按 [中文注释分支 804f7f7](https://github.com/maxiaoxuxu/nccl2.12.12.1/tree/804f7f742372794b9f2f71995721255cde0c518f) 核对。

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

<a name="channel-walkthrough"></a>
<a name="6-ringtree-搜索与全局拼接"></a>
<a name="channel-count"></a>

## 4. 从本地接线到每条 Channel 的路径

先想一个具体问题。**GPU 0 到 GPU 2 的 NVLink 有 22 GB/s，第一条通道用了 12。再搜第二条时，为什么 0 → 2 走不了，2 → 0 还能走？** 两个方向各有一个 `ncclTopoLink`。第一条的调用还在递归栈上，0 → 2 只剩 10，反向仍有 22。第二条会遇到一次失败，换候选，最终可能反向使用同一对卡。

| 问题 | 源码中的边界 |
| --- | --- |
| 会到另一台机器上递归试路吗？ | 每个 rank 在 CPU 上搜索自己构建的 `comm->topo`。多机时本机网口也参加搜索，远端机器的内部链路由那边的 rank 自己处理。后续交换结果再拼接 |
| 和本机其他设备有关吗？ | 有关。另一张 GPU 是候选目标，交换机等设备是路径上的中间节点。不同 GPU 对可以共用同一条有向链路 |
| 什么时候需要知道 Ring、Tree？ | 建表和逐跳减法共用。初始化就在 [`initTransportsRank`](../../src/init.cc#L1651-L1683) 中传入 `pattern`，它约束怎样才算完成一条。具体一次 AllReduce 用哪个算法、几条通道，留到[第 7 节](#channel-op)决定 |

| 主例 | 搜索看到的本机设备 | Ring 保存图 | Tree 保存图 | 拼接后的集合通道 |
| --- | --- | --- | --- | --- |
| A　单机四卡 | 4 GPU，共用 PCIe 交换机 P，另有两对 NVLink | 2 条，每条 12 | 2 条，每条 12 | 0、1、2、3 |
| B　两机各四卡 | 每机沿用 A 的接线，另有网卡控制器 C0 和 NET 端点 N0 | 2 条，每条 12 | 2 条，每条 7 | 0、1、2、3 |

**怎样看回放。** 下载 [channel-search-lab.html](visuals/channel-search-lab.html) 后用浏览器离线打开。选择第 1 或第 2 组，再选 Ring 或 Tree。先点“看失败”，再逐步向后，注意哪一行余额真的变了。页面下方可选任意通道查看所有有向边。文中“第 48 轮”等按一次 `ncclTopoCompute` 内第 2747 行的调用次数计。图中 `#197` 等是该轮内从 1 起的记录序号，切换图或拓扑后重新编号。

<a name="topo-call-map"></a>
<a name="topo-paths"></a>
<a name="topo-path-record"></a>

### 4.1　先弄清楚每个 GPU 对之间能走哪条路

**固定输入。** 每卡一个 rank。单机或机器 A 的本地编号 0、1、2、3 等于全局 rank。机器 B 上依次为 4、5、6、7。下文带宽均为模型中的单向 GB/s。

| 两端 | 每方向宽度 | 有哪些连接 |
| --- | ---: | --- |
| GPU ↔ GPU | 22 | 仅 0 ↔ 2、1 ↔ 3 直连 NVLink |
| GPU ↔ P | 12 | 四张卡各有自己的 PCIe 端口 |
| P ↔ CPU | 24 | 保留主机桥。主例允许卡间直接访问，机内数据无需经 CPU |
| P ↔ C0 ↔ N0 | 每段 24 | 仅 B 有。前一段为 PCIe，后一段为 `LINK_NET`。N0 另有 `net.width=24` 和 `maxChannels=32` |

本例 `cudaCompCap=80`，允许网卡直接访问显存，不导入预制图，不启用 CollNet，不额外限制通道数。这里为方便手算给定了拓扑参数。机器上的所有网口、卡和链路需要从实际拓扑读取。

**第一步，确定范围。** [initTransportsRank](../../src/init.cc#L1608-L1616) 依次调用 `ncclTopoComputePaths → ncclTopoTrimSystem → ncclTopoComputePaths → ncclTopoSearchInit`。第一次建表供裁剪使用。[裁剪](../../src/graph/paths.cc#L1814-L1897) 后若本地域的 GPU 数等于 `comm->nRanks`，移除 NET。A 满足 4 = 4，B 的每机只有 4 < 8，需要保留 NET。物理机装有网卡也可能走无 NET 分支。第二次建表使用裁剪后的节点和下标。

**第二步，给每个目的节点建表。** [ncclTopoComputePaths](../../src/graph/paths.cc#L1572-L1747) 对 CPU、GPU 和 NET 调 [ncclTopoSetPaths](../../src/graph/paths.cc#L169-L305)。从目的节点向外逐层扩展，在邻居端保存指向目的地的反向链路指针。以 `GPU 1` 为目的地演算一遍。

| 当前扩展点 | 更新谁的路径表 | 怎样得到结果 |
| --- | --- | --- |
| GPU 1 | P 到 1、3 到 1 | P 保存 `P → 1`，宽度 12。3 保存 `3 → 1`，宽度 22 |
| P | 0 到 1 | 把 `0 → P` 放进 `list[0]`，再接 P 已知的 `P → 1`。于是 `count=2`、`width=min(12,12)=12`、`type=PATH_PIX` |
| P | 3 到 1 | 经 P 只有 12，已有一跳 NVLink 宽 22，保留直连 |
| C0（仅 B） | N0 到 1 | 反向串出 `N0 → C0 → P → 1`，3 跳，瓶颈 `min(24,24,12)=12` |

[更新条件](../../src/graph/paths.cc#L239-L305) 是 `(remPath->width == 0 || remPath->count > path->count) && remPath->width < width`。其中 `path` 尚未加上当前这一跳。中间 GPU 只能在允许的 NVLink 中转条件下继续扩展。之后还会检查 GPU 互访、共享内存可达性、经近端 GPU 使用网卡和直接访问显存等条件，必要时改写路径。

**记住两种宽度。** [ncclTopoLinkList](../../src/graph/topo.h#L236-L282) 的 `path->width` 是建表瓶颈，用于筛选和排序。`path->list[i]` 指向[节点上的有向链路](../../src/graph/topo.h#L434-L443)。搜索实际修改 `path->list[i]->width`。例如 0 → 1 和 0 → 3 共用 `0 → P`，前者占满后，后者建表宽度仍为 12，试走首跳却会失败。搜索在已有路径表上换下一张卡，不会为同一对端点重新跑一遍建表。

<a name="topo-compute"></a>
<a name="local-patterns"></a>

**第三步，给搜索指定要找的形状。** [init.cc](../../src/init.cc#L1651-L1683) 先计算 `ringGraph`，最少 1 条，最多 `MAXCHANNELS/2=16`。再计算 `treeGraph`，模式是 `BALANCED_TREE`，上限取 Ring 已找到的条数。`collNetGraph` 使用 `TREE`，最少和最多都取 Ring 条数，并要求端点支持 CollNet。三次计算使用各自的图，链路会恢复后再用。

| [ncclTopoSearchParams](../../src/graph/search.cc#L1867-L1878) 的模式 | 无 NET | 有 NET，先从入口走到首卡 | 四卡时何时完成 |
| --- | --- | --- | --- |
| `RING` | `backToFirstRank=3` | `backToNet=3` | 末卡先连回首卡或回到 NET，再进入 `step=4` |
| `BALANCED_TREE` | 不回首卡 | `backToNet=0`，首卡接出口后改为 1，次卡也接同一出口，各用一半 | 两次回网都成功后，继续填满四个位置 |
| `SPLIT_TREE` | 不回首卡 | 位置 1 按全速接出口 | 填满四个位置。源码支持此模式，常规初始化的 Tree 从上一行开始 |
| `TREE` | 不回首卡 | 位置 0 按全速接回入口同一 NET | 填满四个位置。每机单卡的非 Ring 图也会改用此模式 |

`-1` 表示跳过该返回条件。`step` 从 0 起，表示**当前顺序里的位置**。例如顺序 `0,2,3,1` 的位置 1 是 GPU 2。回网成功后，[同一张 GPU、同一 step 再进一次函数](../../src/graph/search.cc#L1491-L1507)，只改 `backToNet`。所以回放里同一位置可能写两次，GPU 数量没有增加。

<a name="topo-recursion"></a>

### 4.2　看懂两层递归和两处归还

| 调用位置 | 这层决定什么 | 成功后谁继续 |
| --- | --- | --- |
| [ncclTopoCompute](../../src/graph/search.cc#L2705-L2747) | 本轮速率、路径类型上限、是否要求相同顺序和预算 | `ncclTopoSearchRec` 准备一条新通道 |
| [ncclTopoSearchRec](../../src/graph/search.cc#L1916-L1957) | 取上表两个返回位置 | 无 NET 直接试首卡。有 NET 先进入 `ncclTopoSearchRecNet` |
| [ncclTopoSearchRecNet](../../src/graph/search.cc#L1660-L1809) | 选择端点，检查并预留端口宽度和名额 | `ncclTopoSearchTryGpu` 试 NET 到首卡 |
| [ncclTopoSearchTryGpu](../../src/graph/search.cc#L1040-L1059) | 调 `ncclTopoFollowPath`，检查到候选 GPU 的整段路 | 通过才设访问位，调用 `ncclTopoSearchRecGpu` |
| [ncclTopoSearchRecGpu](../../src/graph/search.cc#L1401-L1563) | 记当前位置，按顺序处理回网、下一张卡、闭环或结束 | 试下一张卡又回到 `ncclTopoSearchTryGpu`。完成一条后，才可能回到 `ncclTopoSearchRec` 开下一条 |

下文表格用 `TryGpu`、`RecGpu`、`SearchRec` 分别简写 `ncclTopoSearchTryGpu`、`ncclTopoSearchRecGpu`、`ncclTopoSearchRec`。每次调用带着自己的 `step`，所有调用共用同一套链路余额。

在 [`search:` 标签](../../src/graph/search.cc#L2736-L2747) 处，先确定这次搜索的预算，再从第一条开始。中间的预算维护略去。

```cpp
tmpGraph.nChannels = 0;
NCCLCHECK(ncclTopoSearchRec(system, &tmpGraph, graph, &time)); // 第 2747 行
```

| 传进去的对象 | 递归函数怎么称呼它 | 谁会改它 |
| --- | --- | --- |
| `system = comm->topo` | `system` | 所有层共用同一套拓扑。各层共享 GPU 访问位和 `link->width` |
| `&tmpGraph` | `graph`，工作图 | 记录当前尝试的 GPU、网口、完整通道数和跳数 |
| 以 Ring 为例，`graph = &ringGraph` | `saveGraph`，保存图 | 只有比较胜出才复制工作图。即使本轮工作图从 0 开始，这里仍可保留上一轮的结果 |
| `&time` | `time` | 限制继续深入的次数。[每次有效进入 `ncclTopoSearchRecGpu` 减一](../../src/graph/search.cc#L1401-L1403) |

**第 2747 行和第 1424 行都会调 `ncclTopoSearchRec`，区别在调用前。** 第 2747 行调用前把工作图条数归零，从第一条起步。第 1424 行调用前刚把条数加一，沿用当前速度、顺序限制和其余链路余额，尝试下一条。只有从第 2747 行返回，外层才会调整这些搜索参数。

**候选的先后顺序。** 固定顺序 `FORCED_ORDER_PCI` 依次试设备下标 0、1、2、3。它只约束卡序，两张卡间仍查路径表。预算允许时第一条还会试普通候选。第二条起先调 [ncclTopoReplayGetGpu](../../src/graph/search.cc#L975-L1000) 重放上一条，`sameChannels=0` 时还可单独枚举。无 NET 可以轮流换首卡。有 NET 时普通首卡先匹配入口路径最大宽度和相应最少跳数，再优先尝试 PCIe 双向仍有余额的卡。

对后续位置，[ncclTopoSearchNextGpuSort](../../src/graph/search.cc#L820-L899) 从当前卡的下一个下标循环枚举，排除 `count==0` 和本条已用的卡。若考虑网口，[cmpScore](../../src/graph/search.cc#L587-L609) 先比较网口路径宽度、[PCIe 双向余额的较小值](../../src/graph/search.cc#L483-L509)、网口跳数，再比机内路径宽度、跳数和循环次序。宽度优先大，跳数优先少。`sortNet==-1` 且机内评分相同时反序尝试。**排序只决定先试谁，能否到达要逐跳扣过才知道。**

**接下来只需跟住两个函数。** [`ncclTopoSearchTryGpu`](../../src/graph/search.cc#L1040-L1059) 负责试走从上一站到第 `g` 张 GPU 的整段路径。`ncclTopoSearchRecGpu` 记录位置、决定下一张卡或处理结束条件。先看前者的核心代码。

```cpp
  const uint64_t flag = 1ULL<<(graph->nChannels);
  struct ncclTopoNode* gpu;
  NCCLCHECK(ncclTopoFollowPath(system, graph, type, index, GPU, g, 1, &gpu));
  if (gpu) {
    gpu->used ^= flag;
    NCCLCHECK(ncclTopoSearchRecGpu(system, graph, saveGraph, gpu, step,
                                  backToNet, backToFirstRank, forcedOrder, time));
    gpu->used ^= flag;
    NCCLCHECK(ncclTopoFollowPath(system, graph, type, index, GPU, g, -1, &gpu));
  }
```

把这个函数想成一次“试着到达 GPU `g`”的调用。每次进入这个函数都有自己的 `g`、`step`、`flag` 和局部指针 `gpu`，共享拓扑与工作图。

| 源码位置 | 本层的动作 | 下一层看到什么 |
| --- | --- | --- |
| 1052～1053 | `mult=+1` 尝试走到目标。若 `gpu==NULL`，跳过整个 `if`，返回调用者的循环 | 这条路走不通，不写访问位，不会生成子调用 |
| 1054～1055 | `flag=1ULL<<c`，异或置位，进入 `ncclTopoSearchRecGpu` | 当前卡已使用，来路的带宽已经扣着。**第 1056 行还没执行** |
| 1056～1057 | 子调用返回，异或同一位清掉标记。传原来的起点和终点，`mult=-1` | 把本层来路完整归还，然后调用者才有机会尝试下一个候选 |

[`ncclTopoSearchRecGpu`](../../src/graph/search.cc#L1401-L1435) 先检查剩余预算。到达普通 GPU 位置时写 `intra[c*ngpus+step]=gpu->gpu.rank`。若本层无需先回网且尚未到末卡，[第 1538 行](../../src/graph/search.cc#L1512-L1539) 把 `step+1` 交给新一层 `ncclTopoSearchTryGpu`。这就是**同一条通道内的递归**。

<a name="topo-path-budget"></a>

**扣多少？** [ncclTopoFollowPath](../../src/graph/search.cc#L398-L453) 对无 NET 首卡的 `type1==-1` 直接给出目标。普通 GPU → GPU 取 `speedIntra`，涉及 NET 取 `speedInter`。正向试走时先检查路径类型上限，再乘 `mult`。接下来 [followPath](../../src/graph/search.cc#L277-L347) 遍历整段路径。以下摘取判断和修改余额的部分。

```cpp
// 在 for (int step = 0; step < maxSteps; step++) 中
struct ncclTopoLink* link = path->list[step];
// 此处省略 fwSpeed、revSpeed 和 revLink 的平台相关计算
if (link->width < fwSpeed || (revSpeed && revLink->width < revSpeed)) {
  *steps = step;          // 已经扣成功的跳数，失败这一跳没有动
  return ncclSuccess;
}
SUB_ROUND(link->width, fwSpeed);              // 第 342 行修改正向余额
if (revSpeed) SUB_ROUND(revLink->width, revSpeed);
```

`SUB_ROUND(a,b)` 用 [roundf((a-b)*1000)/1000](../../src/graph/search.cc#L213) 保留三位小数。串联两跳、请求 12，每一跳都扣 12。不会平分成每跳 6。两跳的余额同时占用，路径可用速率仍由最窄处限制。主例 `revSpeed=0`，其他平台的额外扣减见第 4.5 节。

<a name="channel-unwind"></a>

**第一种归还，整段没走到。** 假设 `0 → P` 有 12，`P → 3` 已空。试走时第一跳扣到 0，第二跳失败，`followPath` 返回成功跳数 1。这里的 `step` 是这段路走通了几跳，和上层的 GPU 位置是两个局部变量。

在 [`ncclTopoFollowPath` 的末尾](../../src/graph/search.cc#L441-L453) 对照下面几行，可以看出这里为什么退 1 跳。这里的 `step` 接收 `followPath` 写回的成功跳数。

```cpp
  int step = 0;
  NCCLCHECK(followPath(path, node1, path->count, speed, &step));
  if (step < path->count) goto rewind;
  graph->nHops += mult*path->count;
  *node = system->nodes[type2].nodes+index2;
  return ncclSuccess;
rewind:
  NCCLCHECK(followPath(path, node1, step, -speed, &step));
  return ncclSuccess;
```

失败路径的 `step=1`，第二次调用拿它当 `maxSteps`，只处理 `list[0]`。`goto rewind` 跳过了 `nHops` 更新和目标指针赋值，所以无需再减跳数，调用者读到 `NULL`。`ncclSuccess` 只表示函数正常执行完毕。

**第二种归还，走通后从更深层返回。** 第 1056 行清掉本条访问位，第 1057 行按**原来的方向**传 `mult=-1`，减去负数，将整段归还。闭环段和回网段由各自的调用处在 [1558](../../src/graph/search.cc#L1543-L1563) 和 [1506](../../src/graph/search.cc#L1491-L1507) 附近归还。端口名额和端口宽度则在 `ncclTopoSearchRecNet` 退出本次端口尝试时才恢复。

<a name="channel-increment"></a>

**一条何时算完成？** [第 1415～1427 行](../../src/graph/search.cc#L1415-L1427) 执行下面这段时，前面的函数调用都没返回，选过的卡和扣过的链路还在。

```cpp
if (step == ngpus) {
  int copy = 0;
  graph->nChannels++;                       // 第 1417 行，完整条数 0 → 1
  NCCLCHECK(ncclTopoCompareGraphs(graph, saveGraph, &copy));
  if (copy) {
    memcpy(saveGraph, graph, sizeof(struct ncclTopoGraph));
    if (graph->nChannels == graph->maxChannels) *time = -1;
  }
  if (graph->nChannels < graph->maxChannels) {
    NCCLCHECK(ncclTopoSearchRec(system, graph, saveGraph, time)); // 第 1424 行
  }
  graph->nChannels--;                       // 第 1426 行，等下一条全部试完
  return ncclSuccess;
}
```

[比较函数](../../src/graph/search.cc#L1099-L1111) 先检查 `minChannels`，再比 `nChannels × speedIntra`。相同得分、相同模式且 `crossNic` 一致时，跳数更少才替换。复制的是图里的卡序、端点、条数和速率等信息。**第 1426 行只减工作图条数**，随后各层才退带宽。搜索退出后，拓扑余额恢复，`saveGraph` 依然可读。


<a name="local-search-figure"></a>

### 4.3　主例 A，无 NET。先走一次 Ring，再看同一台机器的 Tree

![单机四卡，显示接线、Ring 两条的占用和回退、Tree 换首卡以及尚未返回的调用层](visuals/channel-search-local.svg)

**从哪一档开始？** [ncclTopoSearchInit](../../src/graph/search.cc#L137-L163) 在无 NET 时取卡间最大路径宽度 22。每卡 [getTotalWidth](../../src/graph/search.cc#L75-L115) 取 `max(PCIe 宽度, NVLink 宽度之和)=max(12,22)=22`，全机再取最大值 22。前一个 `maxWidth` 选起点，后一个 `totalWidth` 用作提前结束的判断值。

[机内速度表](../../src/graph/search.cc#L2426-L2432) 从 44、30、22、18、15、12 往下排。跳过大于 22 的档位。两对 NVLink 之间必须靠 PCIe 相连，22、18、15 都过不了 12 的链路。还没找到图时，每档 `typeIntra` 从 1 到 7，每个上限先试 `sameChannels=1` 再试 0，合计 14 次。到了 12，前两个上限 NVL、NVB 都不能跨对。第 47 轮放到 PIX 且要求重放，第 48 轮允许换序。即 `3 × 14 + 3 × 2 = 48`。两张图各自从第 1 轮开始计数。

**Ring，为什么先放得下一条，第二条要换序？**

第 47 轮固定顺序 `0 → 1 → 2 → 3 → 0` 全走 PCIe，4 段共 8 跳。普通候选优先选宽 22 的 GPU 2，再从 2 的循环次序中选 3，节省两跳，留下 6 跳的一条。第 48 轮开始时保存图已有 1 条，工作图为 0 条。下面从最终保留分支开始读。先前尝试的固定顺序可在回放的“起点”查看。

| 事件 | 当前调用和位置 | 本次实际占用 | 扣完后的状态 |
| --- | --- | --- | --- |
| #169–170 | `TryGpu` 选 0，`step=0` | 无来路 | `gpu[0].used` 从 0 到 1 |
| #171–175 | 0 选 2，`step=1` | `0 → 2` NVLink | 22 − 12 = 10，累计 1 跳 |
| #176–181 | 2 选 3，`step=2` | `2 → P → 3` PCIe | 两跳各 12 − 12 = 0，累计 3 跳 |
| #182–186 | 3 选 1，`step=3` | `3 → 1` NVLink | 22 − 12 = 10，累计 4 跳 |
| #187–191 | 回首卡，`step=4` | `1 → P → 0` PCIe | 两跳各余 0。完成第 0 条，共 6 跳 |
| #192–198 | 第 1424 行开第 1 条，先重放 | 同一个 0 可以再进，`gpu[0].used=1 XOR 2=3`，再试 0 → 2 | 10 < 12。通过 0 跳，不进 GPU 2 的子调用 |
| #199–211 | 退出重放，普通枚举从 0 再试 2，失败后选 1 | `0 → P → 1` | 第 0 条用的是 `P → 0` 和 `1 → P`。现在两个方向都有 12，各扣到 0 |
| #212–222 | 1 选 3，再选 2 | `1 → 3` 和 `3 → P → 2` | NVLink 余 10，两跳 PCIe 各余 0 |
| #223–227 | 2 回到 0，完成第二条 | `2 → 0` NVLink | 22 − 12 = 10。保存 2 条、12 跳，评分 24 |

**再开一条会怎样？** #228 起试第 2 条。四条有向 NVLink 各余 10，八条 GPU 与 P 间的有向链路都余 0。任何首卡都找不到下一张卡。#296 在第 1426 行将完整数从 2 减为 1，此刻 `nHops` 仍为 12。#297–299 才归还闭环的 `2 → 0`，恢复到 22，跳数变为 11。其它调用继续退栈。稍后 #320–323 就是第 4.2 节演算的 `0 → P → 3` 只退第一跳。整轮返回工作图 0 条、保存图 2 条。外层 [检查](../../src/graph/search.cc#L2768-L2769) `2 × speedInter = 24 ≥ totalWidth = 22`，Ring 结束。本地模式这两个速度字段最初填入同一档。

**Tree，为什么保留第 0 条看起来更慢的顺序？** 复用恢复后的拓扑，Tree 上限是刚才 Ring 的 2 条。第 48 轮这一分支按固定顺序走，末卡无需闭环。

| 事件 | 发生了什么 | 决定下一步的余额 |
| --- | --- | --- |
| #3–23 | `0 → P → 1 → P → 2 → P → 3` 完成第 0 条 | 6 跳各占 12。GPU 侧只剩 `3 → P` 和 `P → 0` 两个 PCIe 方向未用 |
| #24–58 | 第二条重放 0 → 1 失败。另试 0 → 2 成功，但 2 到 3、1 都失败，归还 0 → 2 | `0 → P` 和 `2 → P` 均已空。继续从 0 也走不通 |
| #60–79 | 换首卡 1，走 `1 → 3 → P → 0 → 2` | 两段 NVLink 分别余 10。中间恰好需要剩下的两个 PCIe 方向。共 6 + 4 = 10 跳 |

两条 × 12 的得分胜过先前一条 × 12。保存时已达到 Tree 上限，`*time=-1`。第二阶段尝试机内 15，仍受 PCIe 12 限制。这里得到的是在搜索预算与停止条件下留下的解，不能据此推断遍历过所有排列。

**怎样读最终的 4 条？** [ncclTopoPreset](../../src/graph/connect.cc#L147-L203) 根据 `intra[]` 给每个 rank 写 Ring 前驱、后继和 Tree 父、子，并准备后一组副本。[交换和对齐](../../src/init.cc#L1785-L1810) 后 [取共同条数](../../src/init.cc#L1916-L1955) `B=min(2,2)=2`。[ncclTopoPostset](../../src/graph/connect.cc#L1066-L1103) 完成环和双树，启用 `c`、`c+B`。两个编号可处理不同数据片，共用同一组物理路径。每个编号同时有 Ring 和 Tree 的邻居。

下表 `—PCIe→` 表示经过 P 的两跳，`—NVLink→` 是一跳直连。Tree 按广播方向读，归约沿相反方向读。

| channelId | Ring 的完整一圈 | Tree 的根和本地链 |
| --- | --- | --- |
| 0 和 2 | 0 —NVLink→ 2 —PCIe→ 3 —NVLink→ 1 —PCIe→ 0 | 0 —PCIe→ 1 —PCIe→ 2 —PCIe→ 3 |
| 1 和 3 | 0 —PCIe→ 1 —NVLink→ 3 —PCIe→ 2 —NVLink→ 0 | 1 —NVLink→ 3 —PCIe→ 0 —NVLink→ 2 |

<a name="net-search-figure"></a>

### 4.4　主例 B，有 NET。入口、出口和卡间路径怎样争同一条链路？

![两机各四卡，入口失败只退两跳、Tree 半速回网争用同一跳，最后画出两棵树](visuals/channel-search-net.svg)

现在两机内部保持相同接线。**先只看机器 A 的 rank 0**。每条 GPU → NET 路径的瓶颈是 `min(12,24,24)=12`，因此 `maxWidth=12`，`totalWidth` 仍为 22。切换到 `speedArrayInter` 后从 12 起步。此时 `typeInter=PIX`，机内类型放宽到 PIX 且允许换序为第 `3 × 2 = 6` 轮。

**入口先扣两类资源。** [ncclTopoSearchRecNet](../../src/graph/search.cc#L1660-L1809) 先查端口是否支持、`net.width` 是否够、`net.maxChannels` 是否为 0。选中后把入口写入 `inter[2*c]`，同一 `asic + port` 下的所有端点一起扣宽度，选中端点的通道名额减一。然后 `TryGpu` 才沿 `N0 → C0 → P → GPU` 逐跳扣链路。出口写到 `inter[2*c+1]`，只走对应的有向链路。端口额度不会因为走出口再扣一份。本版端口局部变量 `const int speed = graph->speedInter` 对正小数截去小数部分，路径计算仍使用浮点数。主例的端口请求均为整数。

**Ring 第 0 条。** 第 6 轮开始先试固定顺序，随后来到 #106。选 0 后优先选直连的 2。2 的剩余候选 3、1 都要走两跳 PCIe，机内得分相同。此时还未到回网前一位，`sortNet=-1`，反序先试 1，最后 1 直连 3。这就是它和单机例选卡顺序不同的地方。

| 事件 | 动作 | 余额变化 |
| --- | --- | --- |
| #3 | 预留 N0，随后同一端口内可反复试首卡 | 端口 24 → 12，名额 32 → 31 |
| #106–112 | `N0 → C0 → P → 0` | 前两跳 24 → 12，`P → 0` 从 12 到 0 |
| #113–117 | `0 → 2` | NVLink 22 → 10 |
| #118–123 | `2 → P → 1` | 这两跳 12 → 0 |
| #124–128 | `1 → 3` | NVLink 22 → 10 |
| #129–135 | `3 → P → C0 → N0` | `3 → P` 从 12 到 0，其余两跳 24 → 12。`3+1+2+1+3=10` 跳完成 |

**Ring 第 1 条。** 第 0 条的 10 跳仍在占用。以下每行都是执行该动作后的余额。注意第一次失败后，什么保留、什么被归还。

| 事件 | 端口 | N0 → C0 | C0 → P | P → 0 | P → 1 | P → 2 | 发生的事 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| #135 | 12 | 12 | 12 | 0 | 0 | 12 | 第 0 条已完成 |
| #137 | 0 | 12 | 12 | 0 | 0 | 12 | 再扣一次端口。名额还剩 30 |
| #140 | 0 | 0 | 12 | 0 | 0 | 12 | 向首卡 0 重放，第一跳成功 |
| #141 | 0 | 0 | 0 | 0 | 0 | 12 | 第二跳成功 |
| #142–143 | 0 | 0 | 0 | 0 | 0 | 12 | `P → 0` 不够，`step=2`，进入 `rewind` |
| #144–145 | 0 | 12 | 12 | 0 | 0 | 12 | 退前两跳。第 0 条的 `P → 0` 和本条的端口预留都不动 |
| #146–161 | 0 | 12 | 12 | 0 | 0 | 12 | 普通候选再试 0、1，分别卡在 `P → 0`、`P → 1` |
| #162–168 | 0 | 0 | 0 | 0 | 0 | 0 | 改试 2，三跳全通，进入首卡递归 |

#169–192 从 2 走 `2 —NVLink→ 0 —PCIe→ P —PCIe→ 3 —NVLink→ 1`，再由 `1 → P → C0 → N0` 出口完成。两段 NVLink 都用反方向，各余 10。`0 → P`、`P → 3`、`1 → P` 恰好都还有 12。保存两条共 20 跳。下一条连入口的 12 都拿不到。退出本轮后各项恢复。

**Balanced Tree 为什么降到 7？** 首卡和次卡各用 `speedInter/2` 接回同一个出口。四张卡只有两对 NVLink。前两步卡间移动不可能连续两次走直连，否则会回到已经使用的卡。因此首卡或次卡至少有一张还要经 P 去下一张卡。这张卡的 `GPU → P` 要同时容纳一次回网和一次卡间移动。

| 尝试的 `speedIntra / speedInter` | 同一方向合计要扣 | 相对于 GPU → P 的 12 |
| --- | ---: | --- |
| 12 / 12 | 12 + 6 = 18 | 超出 6 |
| 10 / 10 | 10 + 5 = 15 | 超出 3 |
| 9 / 9 | 9 + 4.5 = 13.5 | 超出 1.5 |
| 7 / 7 | 7 + 3.5 = 10.5 | 可以通过，余 1.5 |
| 第二阶段 9 / 7 | 9 + 3.5 = 12.5 | 超出 0.5，保留 7 / 7 |

每个无解档位都按[放宽条件](../../src/graph/search.cc#L2771-L2820) 从 `typeInter=3` 到 7，对每个上限 `j` 尝试 `typeIntra=1…j` 和两种 `sameChannels`。一个端口无需换网卡，因此每档 `2 × (3+4+5+6+7)=50` 轮。前三档共 150 轮，7 档再走 6 轮，图上记录的是第 **156** 轮。第 157 轮是[只提高机内速率](../../src/graph/search.cc#L2827-L2845)的尝试。

**现在只追踪为什么 3 去 0 失败，改去 2 就成功。**

| 事件 | 当前调用 | 逐跳计算 |
| --- | --- | --- |
| #117–129 | 第 0 条由 N0 入 0，0 回网 | 入口三跳扣 7，`P → 0` 余 5。出口三跳扣 3.5，`0 → P` 余 8.5 |
| #130–140 | 0 直连 2，2 再回网 | `0 → 2` 余 15。`2 → P` 余 8.5，`P → C0` 和 `C0 → N0` 合计各扣了 7 |
| #141–152 | 2 经 P 去 3，3 直连 1 | `2 → P` 再扣 7 余 1.5，`P → 3` 余 5。`3 → 1` 余 15。得到候选顺序 `0,2,3,1` |
| #153–177 | 第 1 条重放首卡 0 失败，改选 1 | 端口两次各扣 7，余 10。`P → 0` 只剩 5，`P → 1` 足够，扣完余 5 |
| #178–194 | 1 回网，1 直连 3，3 回网 | `1 → P`、`3 → P` 各余 8.5，`1 → 3` 余 15 |
| #195–200 | 试 `3 → P → 0` | 第一跳 8.5 − 7 = 1.5。第二跳只有 5，失败。只退 7 给 `3 → P`，回到 8.5。先前回网的 3.5 仍然占着 |
| #201–206 | 改试 `3 → P → 2` | 第一跳再从 8.5 到 1.5。`P → 2` 有 12，扣 7 余 5。第 0 条走的是反向 `2 → P` |
| #207–213 | `2 → 0`，完成 `1,3,2,0` | NVLink 余 15。保存 2 条。每条入口 3 跳、两个出口各 3 跳、机内 4 跳，总计 `2×(3+3+3+4)=26` 跳 |

**最后拼到八张卡。** 机器 B 对称地把本地编号加 4。[connectRings](../../src/graph/connect.cc#L304-L343) 把每台末卡接到下一台首卡。[connectTrees](../../src/graph/connect.cc#L549-L596) 按 [ncclGetDtree](../../src/graph/trees.cc#L203-L243) 的父子方向决定跨机边。Balanced Tree 的 `treeToParent`、`treeToChild0`、`treeToChild1` 分别来自位置 0、1、0。本例两机的实际跨机边用到两端的位置 0。**搜索时预留两段半速出口，拼接后没有两根独立跨机线。**

- `—PCIe→` 展开为 `GPU —PCIe→ P —PCIe→ GPU`，每台使用自己的 P。
- `3 —NET→ 4` 展开为 `3 —PCIe→ A.P —PCIe→ A.C0 —NET→ A.N0 —跨机网络→ B.N0 —NET→ B.C0 —PCIe→ B.P —PCIe→ 4`。其他跨机边按各自起终点展开。
- 下面的环从各自的本机入口开始写。环形顺序可以旋转，回放页统一从 rank 0 开始。

| channelId | Ring 从入口走回入口 |
| --- | --- |
| 0、2 | 0 —NVLink→ 2 —PCIe→ 1 —NVLink→ 3 —NET→ 4 —NVLink→ 6 —PCIe→ 5 —NVLink→ 7 —NET→ 0 |
| 1、3 | 2 —NVLink→ 0 —PCIe→ 3 —NVLink→ 1 —NET→ 6 —NVLink→ 4 —PCIe→ 7 —NVLink→ 5 —NET→ 2 |

| channelId | Tree 根 | A 内部父 → 子 | B 内部父 → 子 | 跨机父 → 子 |
| --- | ---: | --- | --- | --- |
| 0 | 0 | 0 —NVLink→ 2 —PCIe→ 3 —NVLink→ 1 | 4 —NVLink→ 6 —PCIe→ 7 —NVLink→ 5 | 0 —NET→ 4 |
| 1 | 1 | 1 —NVLink→ 3 —PCIe→ 2 —NVLink→ 0 | 5 —NVLink→ 7 —PCIe→ 6 —NVLink→ 4 | 1 —NET→ 5 |
| 2 | 4 | 0 —NVLink→ 2 —PCIe→ 3 —NVLink→ 1 | 4 —NVLink→ 6 —PCIe→ 7 —NVLink→ 5 | 4 —NET→ 0 |
| 3 | 5 | 1 —NVLink→ 3 —PCIe→ 2 —NVLink→ 0 | 5 —NVLink→ 7 —PCIe→ 6 —NVLink→ 4 | 5 —NET→ 1 |

以通道 0 为例，根 0 同时有两个子节点 2 和 4。广播时本地走向 2，跨机走向 4。归约时 2 和 4 把结果交给 0。切到通道 2 后根变成 4。**两张图各保留两条，取共同条数 2，成对展开得到 4 个编号。** 两张图分别在完整的链路额度上搜索。通道数相同也不保证顺序、速率或父子方向相同。


<a name="topo-matrix"></a>

### 4.5　换一种接线，哪一步会发生变化？

先区分三个层面。`LINK_*` 表示单跳连接，`PATH_*` 是整段路径的分类，`P2P / SHM / NET / CollNet` 是后续传输模块。下表按本版 [topo.h](../../src/graph/topo.h#L140-L222) 的类型与 [paths.cc](../../src/graph/paths.cc#L1572-L1747) 的改路分支举例。点击 [离线查询页](visuals/channel-search-lab.html) 顶部选择相同序号，可逐个查看每个通道的环、树和中间设备。第 1、2 组是前两节的主例。

表中 `2×12` 表示搜索返回两条、每条机内速率 12。`2×22/12` 表示两条、机内 22、涉及 NET 的速率 12。最后一列是这组输入下拼接后的 `comm->nChannels`。

| 序号与条件 | 具体路径或检查点 | Ring | Tree | 拼接后 |
| --- | --- | --- | --- | ---: |
| 3　单层 PCIe，PIX | 四卡同接 P，无 NVLink。0 → P → 1。每跳 12 | 1×12 | 1×12 | 2 |
| 4　多级 PCIe，PXB | 0、2 接 P，1、3 接 Q。0 → P → Q → 1 占满 P → Q 后，2 再去 3 会失败。换序为 0、2、3、1。[单独看共享链路图](visuals/channel-local-search.svg)，图中 A、B 对应 P、Q | 1×12 | 1×12 | 2 |
| 5　直连 NVLink，NVL | 0 → 1 与 1 → 0 各 22。单机双卡 Ring 两个方向都要过 | 1×22 | 1×22 | 2 |
| 6　NVSwitch，NVL | 四卡接 S。0 —NVLink→ S —NVLink→ 1，两条 22 分别扣 | 1×22 | 1×22 | 2 |
| 7　另一张 GPU 中转，NVB | 0、1、2 成链。Ring 闭环 2 —NVLink→ 1 —NVLink→ 0。中间经过 1 不增加 `intra[]` 位置 | 1×22 | 1×22 | 2 |
| 8　经主机桥，PHB | 0 → P → CPU H → Q → 1，PCIe 瓶颈 12 | 1×12 | 1×12 | 2 |
| 9　Intel x86 主机桥 | 同上，GPU 起点且满足 PHB 平台条件，PCIe 按 6/5 扣。12 要扣 14.4，10 刚好扣 12 | 1×10 | 1×10 | 2 |
| 10　跨 CPU，SYS | 0 → P → H —CPU 互连→ J → Q → 1。中间互连也扣 12 | 1×12 | 1×12 | 2 |
| 11　GPU 直连检查失败 | 保留共享内存可达，原直连改为 0 → P → H → P → 1。P → H 和 H → P 独立 | 1×12 | 1×12 | 2 |
| 12　近端 GPU 代发，PXN | GPU 1 发往 N0 经 1 —NVLink→ 0 → P → C0 → N0。逆向查表经 H、Q 到 1，不能把发送路径机械反转 | 1×12 | 1×22/12 | 2 |
| 13　网卡不能直接访问显存 | 0 → P → H → P → C0 → N0。接收方向也经 CPU | 1×12 | 1×22/12 | 2 |
| 14　GPU 计算能力字段 70 | 从非 GPU 出发到达旧 GPU，最后一跳 P → 0 扣 12，反向 0 → P 另扣 1.5 | 1×12 | 1×22/12 | 2 |
| 15　两个独立端口 | 每口 12，GPU PCIe 24。Ring 两条分别 N0 入 N0 出、N1 入 N1 出 | 2×12 | 2×22/12 | 4 |
| 16　两个端点共用端口 | 同样接线，`asic + port` 相同。N0 入、N1 出仍共享同一份 12 | 1×12 | 1×22/12 | 2 |
| 17　允许跨网卡 | 两卡和两口分接 P、Q，`CROSS_NIC=1`。Ring 依次 N0 入 N1 出、N1 入 N0 出。Tree 保存同口进出 | 2×12 | 2×15/12 | 4 |
| 18　两机各一卡 | 入口 → 唯一 GPU → 出口，Tree 使用 `TREE`。没有卡间跳，机内速率字段不能当实测速率 | 1×12 | 1×24/12 | 2 |
| 19　高速图复制 | 双卡 NVLink 44。搜索末尾先由 1 条 44 复制为 2 条 22，之后再做通道配对 | 2×22 | 2×22 | 4 |
| 20　CollNet 扩容 | 两机各两卡。独立 CollNet 图为 1×22/12，机内 1 ↔ 0、3 ↔ 2 经 NVLink，头节点 0 和 2 分别接本机 N0。配对 2 条后按条件加 1 条 | 1×12 | 1×22/12 | 3 |
| 21　NVLink 连接 CPU | 0 —NVLink→ H —NVLink→ 1。进入 H 时还扣反向全额。Ring 闭环要重复占用同一方向，22 可容纳两次 10 档，不能容纳两次 12 档。Tree 单程可走 22 | 1×10 | 1×22 | 2 |
| 22　两机各两卡，网口 50 | GPU 侧 PCIe 50，P ↔ C0 为 24，直连 NVLink 22。详见第 4.6 节 | 2×12 | 2×22/12 | 4 |
| 23　单机单卡，LOC | 单独调用图函数，零跳自环。用于检查边界，不代表应用真的执行 32 路传输 | 16×44 | 16×44 | 32 |

**额外扣减在哪里发生？** 第 9、14、21 组对应 [followPath](../../src/graph/search.cc#L277-L347) 中 `pciSpeed`、`revSpeed += fwSpeed/8` 和 `revSpeed += fwSpeed`。一跳同时检查正向和必要的反向。任一不足，该跳的两边都不改。已经通过的前缀按相同规则传入负速率撤销。

**多网卡怎么选？** [ncclTopoSelectNets](../../src/graph/search.cc#L1185-L1280) 先按路径类型筛选，入口考虑所有 GPU，出口只考虑当前 GPU。同类端点按设备下标轮转并去重。[出口检查](../../src/graph/search.cc#L1481-L1507) 在 `crossNic!=1` 时限制同一物理端口，`TREE` 要求端点编号相同，`BALANCED_TREE` 的两个半速出口也必须同一编号。图确定后，[ncclTopoGetNetDev](../../src/graph/search.cc#L3090-L3109) 用 `channelId % graph->nChannels` 找基础通道。本地第一张卡取 `inter[2*c]`，其余取 `inter[2*c+1]`。回放页以此展开跨机两端。

**同样的硬件，若改变树模式呢？** 为了单独核对 [SPLIT_TREE 到 TREE 的分支](../../src/graph/search.cc#L2810-L2815)，另做了直接指定 `graph.pattern` 的函数测试。常规初始化依旧按第 4.1 节选模式。

| 传给搜索的树模式 | 主例 A，无 NET | 主例 B，有 NET |
| --- | --- | --- |
| `BALANCED_TREE` | 两条 12，卡序 0123、1302 | 两条 7，卡序 0231、1320，两个半速出口 |
| `SPLIT_TREE` | 同上，末卡无需闭环 | 先找到一条 12，顺序 0132，GPU 1 全速回网，1 → 3 走 NVLink。随后切到 `TREE`，得到两条 12，保存的模式已变 |
| `TREE` | 两条 12，卡序 0123、1302 | 两条 12，卡序 0231、1320。首卡全速回网，首段卡间走 NVLink，第二张卡的 PCIe 留给下一段 |

**结果边界。** 有效的 [NCCL_GRAPH_FILE](../../src/graph/search.cc#L2631-L2699) 可以使函数读入图后直接返回。普通图无解时有[单条简单顺序回退与高速复制](../../src/graph/search.cc#L2846-L2897)。搜索还受迭代预算、路径类型、跨网卡设置和降档条件限制。第一阶段在可用条件下先放开顺序和类型，再尝试跨网卡及降低速度。已有结果时还要满足 `下一档速度 / 已保存的 speedInter > 0.49` 才继续降档。`ncclTopoCompute` 最终返回条数与递归过程中一度达到的最多条数可能不同。

**核对方法。** 使用本分支的路径、搜索和拼接函数在 CPU 上构造拓扑，显式清零图结构，给定设备能力检查结果。多机按对称输入在同一进程传递各 rank 的拓扑结果。对照了 23 组输入下的环是否闭合、父子是否互指、树是否只有一个根，检查 Ring 和 Tree 搜索返回时链路、网口额度和访问位是否恢复。4 轮主例记录了 13,954 个事件。覆盖的是本版路径类型和代表性分支，设备数量、线宽、网卡亲和、插件和环境变量仍有其他组合。图示表示搜索和拼接结果。真实建链还要经过[第 5 节](#channel-transport)，这里没有实测 GPU、网络或插件吞吐量。

<a name="two-host-numbers"></a>

### 4.6　两机各两卡，复核 24 GB/s 和第 70 次，再接到后文的求和

这是回放页第 22 组。下面改用每机两卡，机器 A 为 rank 0、1，机器 B 为 rank 2、3。每台本地 2 张卡少于 `comm->nRanks=4`，保留 NET。以下外层序号只数机器 A 上 rank 0 的 Ring 搜索。这组例子的回放单独从 1 编号。

**两台机器怎样连接？** 跨机通过网络通信，两台配置相同。每台有一个网口 `NET 0`、一个网卡控制器 `NIC`、一台 PCIe 交换机（图中写 PCI）和两张 GPU。两张卡都接到这台交换机，卡间还直连 NVLink。所有宽度按**单方向 GB/s** 记录。

| 本例固定的输入 | 数字从哪里来 | 为什么需要这个条件 |
| --- | --- | --- |
| 网口与 NET ↔ NIC | [400000 Mb/s ÷ 8000](../../src/graph/topo.cc#L1024-L1046) 得 50 GB/s。端口初始 `net.maxChannels=32` | 先选端口，再检查每一跳。端口额度与第一跳分开记 |
| NIC ↔ PCI 交换机 | 每个方向 24 | 两张卡接收都经过 NIC → PCI，两张卡发送都经过 PCI → NIC |
| PCI 交换机 ↔ 每张 GPU | 各方向 50 | 两张卡接在不同分支，互不扣减这一跳 |
| GPU 0 ↔ GPU 1 | NVLink 每方向 22 | 同方向不够时可以试另一个方向 |
| 设备与策略 | GPU 计算能力字段 80，支持 GPU 直连和网卡直接访问显存，进程可连接 | 不经宽度为 32 的 CPU 分支，本例各跳只扣正向 |
| 搜索方式 | 未导入外部图，端点不支持 CollNet，集合通道上下限取默认值 | 自动搜索 Ring 和 Tree，再跨 rank 对齐 |

**验证范围。** 用本分支的路径、裁剪、搜索、预排、拼接和点对点通道函数在 CPU 上运行了这个四 rank 模型。测试程序直接构建拓扑，固定设备能力判断，用进程内数组交换各 rank 的结果。24、22 等链路宽度是为展示两种失败原因设定的输入。硬件发现、网络握手、GPU 执行及吞吐量没有实测。

**24 的来源是 GPU 到 NET 的路径瓶颈和源码档位。** 端口 50 来自 400 Gb/s 换算，交换机到网卡控制器的 24 和卡间 NVLink 的 22 是此模型设定的输入。

| 机器 A 上的动作 | 路径上的每一跳 | 每跳的初始宽度，GB/s | 整段最多能走多少 |
| --- | --- | --- | --- |
| ① 从网卡接收 | NET → NIC → PCI 交换机 → GPU 0 | 50、24、50 | 24 |
| ② 本机传给下一张卡 | GPU 0 → GPU 1，走 NVLink | 22 | 22 |
| ③ 通过网卡发送 | GPU 1 → PCI 交换机 → NIC → NET | 50、24、50 | 24 |

有 NET 时，[`ncclTopoSearchInit` 第 159 行](../../src/graph/search.cc#L137-L163) 取每张 GPU **到本地 NET** 的最大路径宽度，再在本机 GPU 之间取最大值。两张卡到 NET 都是 `min(50,24,50)=24`，所以 `maxWidth=max(24,24)=24`。此处还没验证 GPU 间的 22。

[`ncclTopoCompute` 第 2705～2723 行](../../src/graph/search.cc#L2705-L2723) 使用 [`speedArrayInter`](../../src/graph/search.cc#L2426-L2432)，跳过 48、30，第一项不超过 24 的就是 24。若只把网卡到交换机改为 23，其他条件相同，则从 22 起试。**纯本机使用另一张表 `speedArrayIntra`，其中没有 24 这一档。**

**70 是按执行位置计数得出的序号。** 只数 [第 2747 行](../../src/graph/search.cc#L2736-L2747) 对 `ncclTopoSearchRec` 的外层调用，排除第 1424 行的嵌套调用。每次对应一组速率、路径类型限制和 `sameChannels`，同一组内可递归许多次。

1. **24 档共 50 次。** [第 2775～2800 行](../../src/graph/search.cc#L2775-L2800) 先试相同顺序再允许换序。卡间直连 22 不够，始终无解。按[类型编号](../../src/graph/topo.h#L171-L220)，`typeInter` 从 PIX 的 3 放宽至 SYS 的 7。每个上限 `j` 下，`typeIntra` 从 1 试到 `j`，每对类型试两种 `sameChannels`。合计 `2×(3+4+5+6+7)=50`。
2. **22、18、15 各 6 次。** 第 51 次已经保存一条 NVL/PIX 的路线。此后 `tmpGraph.typeIntra < graph->typeIntra` 在 1 处不成立，节点内上限保持 1。节点间仍按 `tmpGraph.typeInter < PATH_PXN` 从 3 试到 5，每档 `3×2=6` 次。本机仅一个网口，不另试跨网卡。第 68 次结束时最优仍为 `1×22`。
3. **12 档前两次。** [降档判断](../../src/graph/search.cc#L2817-L2819) 中 `12/22 > 0.49`，允许降到 12。第 69 次要求后续通道重放，`22−12=10`，同方向放不下第二条。第 70 次允许另外枚举，换为反向 NVLink，两条都成功。

所以第 70 次的具体含义为 **`50 + 3×6 + 2 = 70`，第一次在 12 档允许第二条换序**。更早的第 2 次在 24 档就已允许后续通道换序，但连第一条都没走完。该序号随拓扑、路径类型和搜索条件改变。

<a name="channel-replay"></a>
<a name="channel-ring-walkthrough"></a>

[核对这次模型的全部 98 条外层记录](visuals/channel-ring-outer.csv) · [单独看两机例 SVG](visuals/channel-ring-walkthrough.svg) · [下载第 70 次内部的 507 个回放点](visuals/channel-recursion.html)（用浏览器打开）。各行的 `peakChannels` 是该次调用内达到的最多完整条数，`savedChannels` 和 `savedSpeedIntra` 是返回时保存图的结果。

<details>
<summary>两机例的路径建表、访问策略和初始化输入</summary>

**入口方向的路径。** `ncclTopoGetSystem` 建立设备和直接连接。[`ncclTopoComputePaths`](../../src/graph/paths.cc#L1572-L1600) 逐个指定目标，调用 [`ncclTopoSetPaths`](../../src/graph/paths.cc#L169-L215) 从目标向外逐层找邻居。要查网口怎样到 GPU 0，就把 GPU 0 当目标。每发现一个邻居，取回指向当前节点的链路，放在已有路径前面。

| 从 GPU 0 向外找到谁 | 新写入的“到 GPU 0”路径 | `count` | `width` 的计算 |
| --- | --- | ---: | --- |
| GPU 0 自身 | 自身，不用过链路 | 0 | [`LOC_WIDTH=5000`](../../src/graph/topo.h#L21)，作为起始上界 |
| PCI 交换机 | PCI → GPU 0 | 1 | `min(5000,50)=50` |
| NIC | NIC → PCI → GPU 0 | 2 | `min(50,24)=24` |
| NET 0 | NET → NIC → PCI → GPU 0 | 3 | `min(24,50)=24` |

表里只列通向网口的分支。读 `net->paths[GPU][0]` 就能按发送方向依次访问 `list[0]`、`list[1]`、`list[2]`。路径的 `width=24` 记录建表时的瓶颈，实际试走会改每个 `list[i]->width`。

先区分 [单跳连接与整段路径](../../src/graph/topo.h#L236-L282)。在 [`ncclTopoNode`](../../src/graph/topo.h#L434-L443) 中，`links[i]` 描述从当前节点直接连到哪个邻居，`paths[NET][n]` 描述从当前节点到第 n 个网络端点的整段走法。[`getPath`](../../src/graph/paths.cc#L55-L68) 先按节点类型和 `id` 找数组下标，再返回这条路径记录的地址。下标、设备 ID 和通信 rank 是不同的量。

从 [`paths.cc` 的函数入口](../../src/graph/paths.cc#L1572-L1600) 开始看。它先用 `ncclTopoRemovePathType` 清理旧表，再按 CPU、GPU、NET 的次序调用 `ncclTopoSetPaths`。每次传入的是**一个目标节点**。PCI 交换机和网卡控制器可以作为中间节点被访问。先算出通往 CPU 的路径，后面遇到不允许直达的情况才能经 CPU 重新拼接。

1. **换到出口方向，以 NET 0 为目标。** 假设当前处理 NIC，它已经知道怎样到 NET 0。顺着一条宽度 24 的链路找到 PCI 交换机，计算 `width=min(50,24)=24`。[源码的更新条件](../../src/graph/paths.cc#L245-L251) 是 `(remPath->width == 0 || remPath->count > path->count) && remPath->width < width`。这里比较的是当前节点已有的跳数 `path->count`，新候选实际跳数为 `path->count+1`。同跳数但更宽的候选也能替换旧记录。
2. **写入的链路方向与寻找邻居的方向相反。** 从 NIC 找到 PCI 后，代码在 PCI 的邻接表中找回到 NIC 的链路，写入 `remPath->list[0]`，再复制 NIC 到目标的后续链路。[写入位置](../../src/graph/paths.cc#L252-L275) 解释了为什么从 NET 向外扩展，最终却能从 GPU 顺次走到 NET。
3. **记录类型并进入下一层。** [路径类型更新](../../src/graph/paths.cc#L277-L305) 将 `LINK_NET` 在分类时按本地处理，带宽计算仍包含这一跳。这段路径其余两条链路为 PCIe，只有一级 PCI 交换机，故最终 `type=PATH_PIX`、`count=3`、`width=24`。访问两个 PCI 交换机、经过 CPU 或经过中间 GPU 时还有专门的分类规则。

[逐层扩展](../../src/graph/paths.cc#L239-L305) 时，同一层发现的节点在 `nextNodeList` 中去重，当前层处理完再切换到下一层。普通 GPU 不能任意充当中转节点。处理非起点 GPU 时，只有允许 NVB、下一跳为 NVLink、对端也是 GPU 且当前路径不超过 1 跳时才继续向外扩展。

**为什么不走两跳、宽度为 50 的 PCI 路径？** 以 GPU 1 为目标时，第一层就写入 GPU 0 直达 GPU 1 的记录，`count=1`。从交换机再考察 GPU 0 时，交换机到目标也已经是 1 跳。更新条件中的 `1 > 1` 不成立，即使新候选更宽也不会覆盖。因此后面 NVLink 余额不足时，搜索可以换 GPU 顺序，但不会自动把这条记录换成两跳 PCI 路径。

| 判断发生在哪里 | 具体检查 | 对路径表的修改 |
| --- | --- | --- |
| [GPU 间的访问策略](../../src/graph/paths.cc#L1591-L1623) | `ncclTopoCheckP2p` 判断从 GPU p 到 GPU g 能否走 GPU 间点对点路径 | 若不允许，用 [`getLocalCpu`](../../src/graph/paths.cc#L482-L518) 按跳数为目标 g 找本地 CPU，再用 `addInterStep` 拼接 p 到 CPU、CPU 到 g 两段 |
| [进程间能否连接](../../src/graph/paths.cc#L1625-L1661) | 提供 `peerInfos` 时，对不同 GPU 调用共享内存传输和点对点传输各自的 `canConnect` | 两项都不可用才将该方向的 `paths[GPU][g].count` 置零。即使不能 GPU 直达，也可能经主机共享内存通信 |
| [通过其他 GPU 接近网卡](../../src/graph/paths.cc#L1664-L1727) | 允许 PXN 且当前 GPU 到 NET 的路径类型大于 `PATH_PXB` 时，寻找靠近该网卡且与当前 GPU 有直接 NVLink 路径的 GPU。优先选把该网卡当作本地首选的候选 | 找到后只改 GPU 到 NET 方向，`addInterStep` 将经过中间 GPU 的路径标记为 `PATH_PXN` |
| [网卡能否直接访问显存](../../src/graph/paths.cc#L1728-L1749) | 接下来执行 `ncclTopoCheckGdr(..., 0, &gdr)` | `gdr==0` 时两次调用 `addInterStep`，把 NET 到 GPU、GPU 到 NET 两个方向都改经本地 CPU，前面选出的发送路径也可能被覆盖 |

[`addInterStep`](../../src/graph/paths.cc#L556-L591) 把两段的 `list[]` 顺序接起来，跳数相加，宽度取两段的较小值。局部变量虽然叫 `cpuNode`，实际取的是 `system->nodes[tx].nodes+ix`。当 `tx==GPU` 时，中间点就是 GPU。这一步修改的是拓扑模型，尚未为这些路径分配传输缓冲或建立网卡队列。

[`ncclTopoTrimSystem`](../../src/graph/paths.cc#L1814-L1900) 用第一次得到的 GPU 间路径判断可达域，找到当前 rank 所属的 `myDomain`，移除其他域的 GPU。若此时 `system->nodes[GPU].count == comm->nRanks`，还会移除全部 NET 端点。设备集合和数组下标可能变化，旧路径还保存了指向原链路的指针，因此 [下一次调用](../../src/init.cc#L1610-L1616) 先释放旧表，再以裁剪后的节点与链路重建。

第二次算完后，路径表有两个主要用途。集合图搜索用它检查整条通道能否走通。稍后 [`ncclTopoGetNchannels`](../../src/graph/paths.cc#L1968-L2001) 还会直接读取 GPU 间的 `path->type` 和 `path->width`，为显式收发计算每个对端的候选数。两处使用同一份拓扑信息，计算规则各自独立。

[出口建表细节](visuals/channel-paths-data.svg) · [直达和中转条件](visuals/channel-paths-calls.svg)

[`ncclCommInitRankSync`](../../src/init.cc#L2412-L2429) 调用 `initTransportsRank`。其中先由 [`bootstrapInit`、`fillInfo` 和 `bootstrapAllGather`](../../src/init.cc#L1579-L1608) 建立控制连接、收集各 rank 的元数据，再调用 `ncclTopoGetSystem` 建图。`peerInfo` 中的 `hostHash` 与 `pidHash` 帮助区分同主机、同进程。相同主机且相同 busId 的不同 rank 会触发重复 GPU 检查。

[`ncclTopoSearchInit`](../../src/graph/search.cc#L137-L163) 从重建的路径表和直接链路算出两个值。

| 字段 | 计算过程 | 本例 |
| --- | --- | --- |
| `maxWidth` | [`getMaxWidth`](../../src/graph/search.cc#L39-L64) 有 NET 时看 GPU 到 NET 的最大有效宽度，否则看 GPU 之间的路径。单 GPU 无 NET 时有单独分支 | 两张卡到 NET 都是 24，初始速率上界为 24 |
| `totalWidth` | [`getTotalWidth`](../../src/graph/search.cc#L89-L111) 对每张卡取 `max(PCI 宽度, 各直连 NVLink 宽度之和)`，再跨卡取最大值 | 每卡 `max(50,22)=50`，全机取 50。用于提前终止判断 |

[`initTransportsRank` 的三次 `ncclTopoCompute`](../../src/init.cc#L1651-L1692) 依次执行。下表给出普通自动搜索的输入。`MAXCHANNELS=32` 来自 [devcomm.h](../../src/include/devcomm.h#L178-L198)。

| 图 | `pattern` 初值 | `minChannels … maxChannels` | 本例 Ring 返回 2 |
| --- | --- | --- | --- |
| `ringGraph`，id 0 | `RING` | `1 … MAXCHANNELS/2` | 最多搜 16 条，给后面成对拼接留位置 |
| `treeGraph`，id 1 | `BALANCED_TREE` | `1 … ringGraph.nChannels` | 上限 2，实际找到 2 条 |
| `collNetGraph`，id 2 | `TREE` 且 `collNet=1` | 上下限都为 `ringGraph.nChannels` | 目标为 2，端点不支持，返回 0 |

本版本的 `BALANCED_TREE / SPLIT_TREE / TREE` 用来描述跨节点树的流量在本机如何安排，设备端 `runTreeSplit` 描述执行线程怎样分组。三次调用都发生在 [检查 CollNet 启用条件](../../src/init.cc#L1694-L1708) 之前。`NCCL_GRAPH_FILE` 是另一条入口，若 [成功读入通道数大于零的图](../../src/graph/search.cc#L2655-L2675)，该次调用直接返回，跳过下面的自动搜索和搜索末尾的高速复制。后续跨 rank 对齐和全局拼接仍会执行。

图搜索返回后，依次看 [本地预排与信息交换](../../src/init.cc#L1785-L1810)、[全局对齐与拼接](../../src/init.cc#L1916-L1988)、[建立 Ring 和 Tree 连接](../../src/init.cc#L2033-L2067)、[调优与点对点通道计算](../../src/init.cc#L2216-L2224)。可选预连接等工作完成后，外层 `devCommSetup` 才把通信器的设备视图交给 GPU。

[初始化调用图](visuals/channel-topology-overview.svg) · [完整硬件连接](visuals/channel-two-host-input.svg)

</details>

[端口与调用栈](visuals/channel-search-recursion.svg) · [共享链路](visuals/channel-shared-links.svg)

<details>
<summary>如何对照源码复核外层次数、速率档和搜索预算？</summary>

调试时在 [第 2747 行](../../src/graph/search.cc#L2736-L2747) 只记录一个 rank 的 `tmpGraph.id==0`，打印 `speedInter`、`typeIntra`、`typeInter`、`sameChannels`。在第 2768 行读返回的 `graph->nChannels`、`graph->speedIntra`。不要在 `ncclTopoSearchRec` 函数入口直接累计，那里还包含尝试下一条的调用。

最内层只负责报告“这一段走不通”。选 GPU 的循环还会试别的卡，选网口的循环还会试别的网口。它们都返回以后，才轮到 [`ncclTopoCompute` 的第 2768～2825 行](../../src/graph/search.cc#L2768-L2825) 调整参数，跳回 `search:`。

1. 先检查是否已经停止，例如 `time==-1` 或保存图的 `nChannels×speedInter >= totalWidth`。这里初始保存图为 0 条，尚不能停。
2. 本轮 `sameChannels=1` 时，先改为 0，用相同速率再试。前者要求后续通道重放前一条的 GPU 顺序，后者还可以枚举其他顺序。
3. 再按条件放宽 `typeIntra`、`typeInter` 和跨网卡限制。上限放宽只改变哪些已有路径能通过检查。**GPU 0 → 1 的表项仍是原来的单跳 NVLink**，不会因 22 不够就改走两跳 PCIe。本例只有一个 NET，无需另试跨网卡。
4. 最后判断降档。还有下一档，且保存图为空或 `下一档 / 保存图的 speedInter > 0.49` 时，两种速率一起降一档再搜。

`time` 是递归搜索预算，[`ncclTopoSearchRecGpu` 入口](../../src/graph/search.cc#L1401-L1403) 先判断 `*time <= 0`，耗尽就直接返回，否则减一。[相同顺序预算为 256，普通预算为 16384，全局预算初值为 262144](../../src/graph/search.cc#L916-L931)。另有一个例外，有 NET 的首条强制 PCI 顺序分支 [单独传入 `t=1<<10`](../../src/graph/search.cc#L1728-L1737)，即 1024。本例第 70 次外层搜索中，点 4～171 这条首卡强制顺序分支向下传的就是这个局部预算。它返回后，普通首卡枚举再用外层预算。这里的预算按调用扣减，单位不是毫秒。[第二轮](../../src/graph/search.cc#L2827-L2849) 用已找到的条数作下限，非 Ring 图在条件满足时尝试提高 `speedIntra`。普通非 CollNet 图最终仍为 0 时，回退到简单顺序的 1 条路径，速率设为 0.1。

</details>

**进一步查看两机搜索的具体回放。** 以下序号均为第 70 次调用内部的回放点。

<details>
<summary>点 1～31 · 选端口，经过两张 GPU，接回网口</summary>

现在固定 `typeIntra=PATH_NVL`、`typeInter=PATH_PIX`、`sameChannels=0`。刚才退完的路径可重新使用。下面沿同样的代码走到第一次成功。

| 回放点 | 谁调用谁，为什么 | 这一层刚做完的事 | 累计 `nHops` |
| ---: | --- | --- | ---: |
| 1～2 | [`ncclTopoCompute` 调 `ncclTopoSearchRec`](../../src/graph/search.cc#L2736-L2747)，后者[调用](../../src/graph/search.cc#L1916-L1957) [`ncclTopoSearchParams`](../../src/graph/search.cc#L1867-L1878) | 本机 `ngpus=2`。有 NET，令 `backToNet=1`，即第二张卡负责发回网口。`backToFirstRank=-1`，本机不用再绕回首卡 | 0 |
| 3 | [`ncclTopoSearchRecNet`](../../src/graph/search.cc#L1660-L1716) 调 [`ncclTopoSelectNets`](../../src/graph/search.cc#L1185-L1280) 选 NET 0 | 写 `inter[0]=0`。端口 `net.width` 从 50 到 38，名额 `maxChannels` 从 32 到 31。选择出口时不再预留一遍 | 0 |
| 4～12 | 外层 [`ncclTopoSearchTryGpu`](../../src/graph/search.cc#L1051-L1057) 按 `FORCED_ORDER_PCI` 从 NET 先试 GPU 0，成功后调 `ncclTopoSearchRecGpu(step=0)` | 入口三跳 `[50,24,50] → [38,12,38]`。标记 GPU 0 已访问，写 `intra[0]=0` | 3 |
| 13～19 | [`ncclTopoSearchRecGpu` 调内层 `ncclTopoSearchTryGpu`](../../src/graph/search.cc#L1512-L1539)，再进入 `ncclTopoSearchRecGpu(step=1)` | GPU 0 → 1 从 22 到 10，GPU 1 → 0 仍有 22。写 `intra[1]=1` | 4 |
| 20～25 | [`ncclTopoSearchRecGpu` 检查出口](../../src/graph/search.cc#L1499-L1507)，用 `getNetIndex` 找到入口，再经 `ncclTopoSelectNets` 选定同一网口，再调 `ncclTopoFollowPath` 走 GPU 1 → NET | 出口三跳 `[50,24,50] → [38,12,38]`。这里走的是 PCI → NIC，与入口方向相反 | 7 |

**出口已扣完，为什么还会再进两次 `ncclTopoSearchRecGpu`？** 点 19 的 `step=1, backToNet=1` 表明第二张卡负责回网。点 26～27 [第一次调自身](../../src/graph/search.cc#L1499-L1507)，仍在 GPU 1，保留 `step=1`，把 `backToNet` 改为 `-1`，避免再次扣出口。已经没有下一张卡，点 28 [第二次调自身](../../src/graph/search.cc#L1540-L1563) 传 `step=ngpus=2`，命中结束条件，不再写 `intra[2]`。

**看清出口是谁在等待。** [第 1499、1503、1506 行](../../src/graph/search.cc#L1499-L1507) 依次是试占出口、递归、归还出口。点 26 进入第 1503 行后，只要下层没返回，出口的占用就留着。前面的两层 `ncclTopoSearchTryGpu` 也都停在各自的第 1055 行。此时三段恰好同时有效。

回放点 29～31，通道 0 评分只有 `1×12=12`，比早先找到的 `1×22=22` 低，所以 `copy=0`。注意 `if (graph->nChannels < graph->maxChannels)` 在 `if (copy)` 外面。本例 `1 < 16`，即使单条不占优也会继续尝试第二条。这样才有机会找到 `2×12=24`。 **先记住第 1424 行。第一条在点 31 调进去，要等到点 155 才执行减一。**

这次第 1424 行仍传入同一个拓扑、工作图和保存图。完整条数 `c=1`，下一条从 `intra[1×2+0]` 和 `inter[2×1]` 开始写，前一条的 `intra[0..1]` 可以用来重放。**这是通道之间的递归。**

</details>

<a name="channel-retry"></a>

<details>
<summary>点 33～106 · 重放与普通枚举，第二条换序成功</summary>

第一条还占着入口、正向 NVLink 和出口。第二条进入新的 `ncclTopoSearchRecNet`，在点 33 预留同一网口，额度 `38 → 26`，名额 `31 → 30`。接下来三次尝试都在这一次预留之内。

**上一条是 GPU 0 → 1，代码怎样重放？** [`ncclTopoReplayGetGpu`](../../src/graph/search.cc#L975-L998) 按 `intra[(c-1)*ngpus+step+1]` 读取上一条顺序中的 rank，再转回本地 GPU 下标。本例 `c=1`。取首卡传 `step=-1`，即读 `intra[0]=0`。取下一卡传 `step=0`，即读 `intra[1]=1`。

**第一次，重放上一条。** 先沿用 GPU 0 → 1。点 40 入口刚好够用，三跳从 `[38,12,38]` 变成 `[26,0,26]`，累计从 7 跳变成 10 跳。点 46 内层函数要走 GPU 0 → 1，只剩 `22−12=10`，不够 12。

| 停在哪个调用里 | 接下来执行什么 | 为什么只退这些 |
| --- | --- | --- |
| 点 46～49，内层 `ncclTopoSearchTryGpu` 试 GPU 1 | 第一跳就失败，已通过 0 跳，目标 `gpu=NULL`，跳过 `if (gpu)` | 没扣到卡间带宽，也没有给 GPU 1 加标记 |
| 回到 [`ncclTopoSearchRecGpu(step=0)`](../../src/graph/search.cc#L1524-L1539) | 重放指定的下一张卡只有 GPU 1，试完就返回 | 回到选择 GPU 0 的那一层 |
| 点 50～55，外层 [`ncclTopoSearchTryGpu`](../../src/graph/search.cc#L1054-L1057) | 清掉本通道在 GPU 0 上的标记。传 `mult=-1`，入口恢复为 `[38,12,38]`，跳数 `10 → 7` | 它只拥有第二条入口的三跳。第一条占用不变，选网口的外层仍在等待 |

**第二次，为什么又试 GPU 0？** [第 1719 行和第 1728 行](../../src/graph/search.cc#L1719-L1729) 是两个独立的 `if`。前者重放。后者在 `c==0 || sameChannels==0` 时另外做普通枚举。现在 `c=1` 且 `sameChannels=0`，两段都执行。

[普通首卡筛选](../../src/graph/search.cc#L1755-L1796) 先找 NET 到 GPU 的最大建表宽度，再取同宽路径最少的跳数。两张卡都是 24、3 跳。再由 [`gpuPciWidth`](../../src/graph/search.cc#L483-L514) 看各卡直连 PCI 两个方向的剩余宽度，优先试两方向都有余量的卡。两张卡都满足，按下标先 0 后 1。点 56～77 又试一次 GPU 0，仍在 0 → 1 失败并退还入口。**能成为候选，不代表每一跳都有足够余额。**

**第三次，选 GPU 1 作首卡。** 此时网口仍有 26。交换顺序不改变共享入口，却能用上尚未占用的 GPU 1 → 0。

| 回放点 | 这次走哪一段 | 逐跳余额，GB/s | 累计跳数 |
| ---: | --- | --- | ---: |
| 78～84 | NET → NIC → PCI → GPU 1 | `[38,12,50] → [26,0,38]`。前两跳共用，最后一跳之前没走过 | 10 |
| 85～91 | GPU 1 → GPU 0 | `22 → 10`。正反两个方向现在各只剩 10 | 11 |
| 92～99 | GPU 0 → PCI → NIC → NET | `[50,12,38] → [38,0,26]`。换了发送端 GPU，第一跳之前没走过 | 14 |
| 100～106 | 走到 `step=2`，再执行同一段结束代码 | 点 103 条数变为 2，点 104 比较 `2×12 > 1×22`，点 105 复制，点 106 调用第 1424 行试第三条 | 14 |

点 105 的 `saveGraph->intra=[0,1,1,0]` 每两项是一个本地顺序，即 `[0,1]` 和 `[1,0]`。`inter=[0,0,0,0]` 每两项是入口和出口，都用本机 NET 0。两条用同一个网口，方向相反的是两张 GPU 之间那一跳。

点 50 执行 `gpu->used ^= flag` 时只清掉通道 1 的位，GPU 0 的标记 `011 → 001`。

[第二条的调用顺序](visuals/channel-two-host-ledger.svg)

</details>

<a name="channel-rewind"></a>

<details>
<summary>点 108～136 · 第三条失败，入口只退第一跳</summary>

点 106 之后，第一条和第二条的结束分支都停在第 1424 行。最深的一层正在试第三条。先跟着上一条，从 GPU 1 开始。这里有三个独立的数，端口 `net.width` 和第一跳 NET → NIC 都还剩 26，第二跳 NIC → PCI 却已经是 `24−12−12=0`。

1. **点 108，预留端口。** `ncclTopoSearchRecNet` 检查 `26 ≥ 12`，端口变成 14，名额 `30 → 29`。现在入口三跳仍为 `[26,0,38]`。
2. **点 112，第一跳成功。** `followPath` 扣 NET → NIC，入口变成 `[14,0,38]`。这段还没走完，`nHops` 仍为 14。
3. **点 113，第二跳失败。** NIC → PCI 只剩 0，无法扣 12。第三跳 PCI → GPU 1 还没检查。[`followPath`](../../src/graph/search.cc#L341-L347) 返回已通过的跳数 `steps=1`。
4. **点 114～117，只撤销成功的一跳。** [`ncclTopoFollowPath` 的 `rewind` 分支](../../src/graph/search.cc#L441-L453) 再调 `followPath`，限制只走前 1 跳，速率取 `-12`。所以 `14−(−12)=26`，入口恢复到 `[26,0,38]`。函数正常返回 `ncclSuccess`，目标指针仍为空，调用者不会进入 GPU 1。
5. **点 118～136，换卡也走不通。** 普通枚举先试 GPU 0，再试 GPU 1，在点 122、131 都卡在 NIC → PCI。所有首卡试完，[`ncclTopoSearchRecNet` 才退端口](../../src/graph/search.cc#L1796-L1809)，端口从 14 回到 26，名额从 29 回到 30。

**把两次失败放在一起看。** 点 46 失败的是一段新的单跳路径，已通过 0 跳。前面成功的入口由外层函数退 3 跳。点 113 失败在三跳入口的中间，已通过 1 跳，当前函数当场退 1 跳。前者换方向能绕开不足的 NVLink，后者无论选谁都要经过同一条 NIC → PCI。

</details>

<details>
<summary>点 137～507 · 已保存方案，逐层退还带宽</summary>

| 负责这份状态的函数 | 进入时 | 深入执行时停在哪里 | 返回后 |
| --- | --- | --- | --- |
| `ncclTopoSearchRecNet` | 1713、1716 扣端口与名额 | 1726、1736 或 1790 试首卡 | 1798、1806 归还名额与端口 |
| `ncclTopoSearchTryGpu`，每选一张卡各有一层 | 1052 占路径，1054 标记 GPU | 1055 等待后面的 GPU 和通道 | 1056 清位，1057 退整段 |
| `ncclTopoSearchRecGpu` 的回网分支 | 1499 占出口 | 1503 进入同一位置的下一次调用 | 1506 归还出口 |
| `ncclTopoSearchRecGpu` 的完成分支 | 1417 加一，择优复制 | 1424 等下一条的所有尝试 | 1426 只把工作图条数减一 |

按表从下往上读，就是点 136 之后的执行顺序。每一层只能恢复自己实际占用的那部分。

| 回放点 | 刚返回或刚完成的动作 | 工作图条数 | `nHops` | 端口余量 | 保存图 |
| ---: | --- | ---: | ---: | ---: | --- |
| 136 | 第三条尝试耗尽，已退端口 | 2 | 14 | 26 | 2 × 12 |
| 137 | 通道 1 等待的第 1424 行返回，执行第 1426 行减一 | 1 | 14 | 26 | 2 × 12 |
| 143、147、153 | [退通道 1 出口](../../src/graph/search.cc#L1503-L1507)，再由两层 [`ncclTopoSearchTryGpu`](../../src/graph/search.cc#L1054-L1057) 依次退 GPU 间路径和入口 | 1 | 11、10、7 | 26 | 2 × 12 |
| 154 | 通道 1 的端口归还 | 1 | 7 | 38 | 2 × 12 |
| 155 | 通道 0 等待的第 1424 行返回，执行第 1426 行减一 | 0 | 7 | 38 | 2 × 12 |
| 161、165、171 | 依次退通道 0 的出口、GPU 间路径和入口 | 0 | 4、3、0 | 38 | 2 × 12 |
| 172～505 | 最外层还在同一个 NET 循环里，继续从不同首卡尝试，期间会重新扣减和恢复 | 随分支变化 | 随分支变化 | 随分支变化 | 2 × 12 |
| 506～507 | 最外层归还端口，返回 `ncclTopoCompute` | 0 | 0 | 50 | 2 × 12 |

对照两机图第 5 部分，从点 137 读到 154。第 1426 行只做 `graph->nChannels--`，所以点 137 同时看到 **1 条、14 跳**。退出接回网口的调用，退 3 跳，剩 11。退出选择 GPU 0 的调用，退反向 NVLink 的 1 跳，剩 10。退出选择 GPU 1 的调用，退入口 3 跳，剩 7。最后才退端口，它不计入跳数。此刻只剩第一条仍在占用。

点 155 回到了点 31 暂停的位置。第一条也依次退完，点 171 共享入口已经从 0 经 12 回到 24。端口要等最外层其他候选都试完才恢复到 50。**点 507 看工作图得到 0，查看保存图得到 2。调用者拿走的是后者。**

**断点里的 `nHops` 应该怎么读？** 本例测试程序将图结构清零，所以第一轮 Ring 可以直接读到 7、14 和 28。分支源码的 [局部图声明](../../src/init.cc#L1651-L1682) 和 [自动搜索初始化](../../src/graph/search.cc#L2631-L2692) 没有显式将 [`nHops`](../../src/include/graph.h#L287) 置零。调试时先记下进入搜索的基值，用前后差值检查每次扣减和恢复。不能假定任意构建的初值必为 0。

[单独查看失败的入口](visuals/channel-path-budget.svg)

</details>

<a name="channel-score"></a>
<a name="channel-global"></a>

**保留哪两条，为什么最后有四个通道？**

[`ncclTopoCompareGraphs`](../../src/graph/search.cc#L1099-L1111) 只比较已达到 `minChannels` 的候选方案。本例 Ring 的评分是 `条数 × 每条的节点内速率`。

| 方案 | 评分 | 是否留下 |
| --- | ---: | --- |
| 1 条，每条 22 | 22 | 先存下 |
| 2 条，每条 12 | 24 | 超过 22，替换前一方案 |
| 4 条，每条 6 | 24 | 同分、同模式、同跨网卡设置，比较跳数。每条有 `3+1+3=7` 跳，四条要走 28 跳，两条只走 14 跳，所以保留两条 |

回到外层后，第 71～74 次还在试 12，第 75～98 次继续降档。10 和 9 各能放两条，7 能放三条，评分分别为 20、18、21。第 94 次首次走通四条。试完 6 以后，下一档 `5/12≈0.417`，不再满足降档条件。这组评分用于选择图，不能当作 AllReduce 的实测吞吐量。

**先在每台机器上准备两份邻居。** 机器 B 的本地 GPU 0、1 对应 rank 2、3，得到 `[2,3]` 和 `[3,2]`。Ring 和 Tree 分开搜索，本例各得 2 条。各 rank 先由 [`ncclTopoPreset`](../../src/graph/connect.cc#L109-L203) 记下本地邻居，预备一份副本供第二棵树使用。随后通过 [`bootstrapAllGather`](../../src/init.cc#L1785-L1810) 交换结果，[跨 rank 和两种图取共同支持的条数](../../src/init.cc#L1916-L1955)，记作 `B=2`。

**再把出口接到下一台的入口。** [`ncclTopoPostset`](../../src/graph/connect.cc#L1066-L1103) 中由 [`connectRings`](../../src/graph/connect.cc#L304-L343) 补足跨机边。沿每一行从 rank 0 走一圈，就能检查主图第 6 部分的箭头。

| 通道编号 | 机器 A 本地 | 机器 B 本地 | 补上的跨机边 | 从 rank 0 开始读 |
| --- | --- | --- | --- | --- |
| 0 和 2 | 0 → 1 | 2 → 3 | 1 → 2，3 → 0 | 0 → 1 → 2 → 3 → 0 |
| 1 和 3 | 1 → 0 | 3 → 2 | 0 → 3，2 → 1 | 0 → 3 → 2 → 1 → 0 |

**最后启用配对通道。** 每个通道同时保存 Ring 的前驱后继与 Tree 的父子关系。`ncclTopoPostset` 启用 `c` 和 `c+B` 这两份，本例关闭 CollNet、上下限默认，`comm->nChannels=2×B=4`。这一步没有再扣两份 12 GB/s，`ringGraph.nChannels` 仍为 2。

例如通道 0 和 2 上的 rank 0 都从 rank 3 收、往 rank 1 发。换成树形算法，rank 0 在通道 0 是根，在通道 2 却有父节点 rank 2。[`connectTrees`](../../src/graph/connect.cc#L560-L596) 会分别填写两棵树的关系。

[`setupChannel`](../../src/init.cc#L803-L836) 调用 [`initChannel`](../../src/channel.cc#L66-L107)，为该编号初始化 `peers` 和 `workFifo`，并把完整环旋转到以本 rank 开头的 `userRanks`。`ring.index` 是本 rank 沿环相对 rank 0 的位置。即使两个槽的环顺序相同，也能各自排入不同数据片。

<details>
<summary>展开 Tree 的搜索结果与配对规则</summary>

**同一张硬件图，Tree 为什么能用不同的内外速率？** [Balanced Tree 的回网分支](../../src/graph/search.cc#L1491-L1507) 在 `step=0` 回网后设置 `nextBackToNet=1`，第二块 GPU 还要接到同一出口。以节点 A 第一条为例，入口 NET → GPU 0 按 12 扣，GPU 0 → NET 按 6 扣，GPU 0 → GPU 1 按节点内速率扣，GPU 1 → NET 再扣 6。两段出口合计仍是 12。第二条交换 GPU 顺序，第一轮得到两条 `12/12`。

第二轮保持 `speedInter=12`、最少两条，`speedIntra` 依次提升到 15、18、22。再试 24 时直达 NVLink 不够，最终 Tree 留下两条 `22/12`。Ring 不参加这轮提速。两图的 `speedIntra` 都低于 25，均跳过搜索末尾的高速复制。CollNet 因 `net.collSupport=0` 找不到入口，保留 0 条。

还有一个可复现的差异。第一轮 Balanced Tree 每条走 `3+3+1+3=10` 跳，两条共 20。第二轮 [从保存图复制到工作图](../../src/graph/search.cc#L2827-L2845)，回到 [`search:` 标签](../../src/graph/search.cc#L2736-L2747) 只重置 `nChannels`。同一次 CPU 模型测试中，Tree 提速阶段以 20 为基值，再走 20 跳，保存字段读到 40。实际重新走的仍是 20 跳。

[`ncclGetDtree`](../../src/graph/trees.cc#L203-L243) 对偶数节点做镜像，对奇数节点做移位。树的两份关系分别写入 `c` 和 `c+B`。

</details>

<details>
<summary>展开其他配置　高速复制、不同 rank 条数不一致、CollNet 和通道上下限</summary>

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

**把副本移到正确的位置。** 本地 `L=8`，若其他 rank 最少只支持 `B=6`，就把旧槽 `8…13` 依次移到 `6…11`。后续代码按 `c+B` 寻找配对通道。若仍从 8 开始，通道 0 就会错配到旧的通道 6。

[跨 rank 缩减后怎样移动副本](visuals/channel-preset-pairs.svg)

[`ncclTopoPostset`](../../src/graph/connect.cc#L1066-L1103) 先拼接，再确定有效槽数。下面用 C 表示每一步更新后的 `comm->nChannels`，除法按整数执行。

| 顺序 | 生效条件 | 本步算式 |
| --- | --- | --- |
| ① 使用两份拓扑 | 已完成本地与全局的拼接 | `C = min(32, 2*B)`。Preset 准备副本和这里更新数量共同完成**一次**翻倍 |
| ② 为 CollNet 增加通道 | `comm->collNetSupport == 1` 且 `collNetGraph.speedIntra > collNetGraph.speedInter` 且 `nRanks > nNodes` | `C = min(32, C + C/2)`。已支持 CollNet 时，即使不扩容也会调用 `connectCollNet` |
| ③ 应用上限 | 始终 | `C = min(C, ncclMaxNchannels())` |
| ④ 补到下限 | [`copyChannels`](../../src/graph/connect.cc#L918-L934) 从当前 C 开始复制，目标不大于当前值就不循环 | 数量等价于 `C = max(C, ncclMinNchannels())`，随后 `ncclBuildRings` 生成各通道的完整顺序 |

[上下限解析](../../src/graph/connect.cc#L786-L891) 先读旧参数 `NCCL_MIN_NRINGS / NCCL_MAX_NRINGS`，再由对应的 `NCCL_MIN_NCHANNELS / NCCL_MAX_NCHANNELS` 覆盖，未指定的哨兵值是 `-2`。有效下限默认为 0，约束在 0…32，有效上限默认为 32，约束在 1…32。若人为设置下限 12、上限 8，代码先裁到最多 8，再补到 12。排查时要看两个设置及先后顺序。

| 假定各 rank 的图已返回 | B | 成对拼接 | CollNet 后 | 参数限制后 |
| --- | ---: | ---: | ---: | ---: |
| 对照，所有 rank 的 Ring 和 Tree 均为 8，关闭 CollNet | 8 | 16 | 16 | 默认 16 |
| 某 rank 的 Tree 为 6，其他值至少为 6 | 6 | 12 | 12 | 默认 12 |
| 同上，满足 CollNet 扩容条件 | 6 | 12 | 18 | `NCCL_MAX_NCHANNELS=16` 时为 16 |
| 所有 rank 的较小值为 4，关闭 CollNet | 4 | 8 | 8 | `NCCL_MIN_NCHANNELS=16` 时复制到 16 |

CollNet 还要检查插件、显式启用、有效图、各 rank 的支持情况、[节点数阈值和单节点 rank 数](../../src/init.cc#L1958-L1980)。[默认节点阈值为 2](../../src/init.cc#L1156-L1162)，单节点最多 [`7+1` 个 rank](../../src/include/devcomm.h#L505)。后续 [建链失败也可能关闭 CollNet](../../src/init.cc#L2170-L2192)。仅凭最终通道数不能反推出使用了哪个算法。

</details>

**把两机例接到一次实际的求和操作。** 下面沿用刚才拼好的 4 个通道。

假设你在两台机器上做一次 `ncclAllReduce` 求和。每块 GPU 上都有一个 128 MiB 的 `float` 数组。只看每个数组的第一个元素，四块卡上的值分别是 1、10、100、1000。调用结束并完成同步后，**每块卡在这个位置都应得到 1111**。

| 机器 | 本机 GPU 0 | 本机 GPU 1 |
| --- | --- | --- |
| A | rank 0，输入 1 | rank 1，输入 10 |
| B | rank 2，输入 100 | rank 3，输入 1000 |

这里每块卡对应一个参与者。`rank` 是它在四个参与者中的编号，GPU 编号只在本机有效。为了看懂选路，假定这次操作使用环形算法 Ring。

至此，通信器准备好了编号 0、1、2、3 的四个通道。接下来要让邻居真正建立连接。等应用提交那份 128 MiB 数组，再判断这一次用几条、每条负责哪一部分。

<a name="channel-transport"></a>

## 5. transport 如何选，以及何时真正建链

沿用通道 0。rank 0 需要从另一台机器的 rank 3 收，再发给同机的 rank 1。按照本例的硬件和访问条件，前一段使用网络传输 NET，后一段可以走 GPU 直连 P2P。下面看 [transport.cc](../../src/transport.cc) 如何给这两个邻居各选一种传输方式。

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

## 6. 普通 AllReduce 从 API 到 kernel 的调用链

通信器已创建，四个 rank 现在各提交一次相同的求和操作。每个 `float` 占 4 字节，所以 [`ncclAllReduce`](../../src/collectives/all_reduce.cc#L42-L60) 的 `count` 是 `128 × 1024 × 1024 ÷ 4 = 33,554,432` 个元素。四个 rank 的调用都使用 `ncclFloat32`、`ncclSum` 和各自的缓冲区。

![普通 AllReduce 的主机调用顺序、工作项、代理计划和 GPU 发射](visuals/channel-allreduce-calls.svg)

[应用入口](../../src/collectives/all_reduce.cc#L42-L60) · [参数和提交分支](../../src/enqueue.cc#L3758-L3827) · [填入队列和启动代理](../../src/enqueue.cc#L3142-L3160)

这里是普通非 group、非 CUDA Graph 的主线。group 保存操作后从 GroupEnd 统一提交；CUDA Graph 把相应 host setup 节点纳入图，不能把所有分支描述为立即调用同一段代码。

`ncclLaunchBarrier` 及 launch mode 还涉及同进程多个 GPU 的协调与 cooperative launch。并非所有配置都会在 `ncclLaunchKernel` 内走完全相同的一次 CUDA 调用。

<a name="9-算法和协议怎样选"></a>
<a name="channel-op"></a>

## 7. 这次 128 MiB 的求和，会用满四条通道吗？

回到机器 A 上的 rank 0。它已有 4 条集合通道。为了单独观察通道数，下面固定 Ring 和 Simple 协议，使用默认线程与阈值设置，一次只提交一个 AllReduce。其他算法和协议的选择见本节对照表。

一次普通、未聚合、多个 rank 的集合操作经过 [`ncclSetupCollKernel`](../../src/enqueue.cc#L1914-L1946) → [`computeColl`](../../src/enqueue.cc#L1501-L1528) → [`getAlgoInfo`](../../src/enqueue.cc#L1143-L1249)。先选算法和协议，再确定这次的通道数和每个线程块的线程数。单 rank 的内置归约有直接复制或无需复制的快捷路径。

### 7.1 调优模型用哪一个通道数

[`ncclTopoTuneModel`](../../src/graph/tuning.cc#L548-L599) 的起点是 `busBw = graphs[a]->nChannels × speed`。当节点数不超过 2 或算法为 CollNet 时取 `speedIntra`，其他情况取 `speedInter`。Ring 和 Tree 图在第 4.6 节对齐到 B，同一节成对启用通道时扩展的是 `comm->nChannels`。两机四卡例中，Ring 起始值为 `2×12=24 GB/s`，即使通信器已有 4 条，模型也不按 `4×12` 起算。

代码还按架构、算法和协议修正带宽。例如 Ring AllReduce 用 `nRanks / (2*(nRanks-1))` 把总线带宽折算为算法带宽。非 AllReduce 的普通集合在这段建模代码中只为 Ring 建模。随后 [`ncclTopoGetAlgoTime`](../../src/graph/tuning.cc#L886-L917) 按下式估算耗时。

`time = lat * latCount + info->nBytes / (1000 * bw)`

`lat` 为模型延迟，`latCount` 取决于算法与聚合操作数，`bw` 为修正后的算法带宽。带宽为 0 的组合返回负值，被排除。若 `info->nChannels` 已有非零预算，带宽还会按 `info->nChannels / comm->nChannels` 的比例缩放。`getAlgoInfo` 选择非负耗时最小的组合，之后才进行下面的缩减。`NCCL_ALGO` 和 `NCCL_PROTO` 可筛选已有组合。

### 7.2 消息大小、线程数和阈值各从哪里来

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

### 7.3 Ring 和 Tree 怎样逐条减少通道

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

**代入第 4.6 节的结果。** Ring 图的 `speedIntra × nChannels = 12 × 2 = 24`，大于 `PCI_WIDTH=12`，初始 `nt=512`。每条门槛 `512 × 64 = 32768` 字节，即 32 KiB。用通信器的 4 条作为初值，总门槛是 128 KiB。

每块卡输入 128 MiB，远大于 128 KiB，所以 `info->nChannels=4`。如果只把输入改成 80 KiB，同一通信器会依次检查 128、96、64 KiB，减到 2 条时停止。

Simple 在循环结束后才加同步线程。Ring 加 1 个线程束，即 32 个线程。Tree 和 CollNet 再加 3 个线程束，合计加 128。LL、LL128 不执行这段加法。举例说，不能把日志中最终的 544 代回上面的初始门槛。`NCCL_MIN_NCHANNELS=16` 影响通信器，单次小消息仍然能降到 1 条。

<details>
<summary>展开 16 通道对照与 CollNet 的不同算法</summary>

**16 通道对照例固定为 Ring + Simple，初始 nc=16、nt=512、阈值=64。** 这样可以单独观察消息大小的影响。若交给模型自动选择，小消息可能走 LL 或 Tree，需改用相应行。

| `nBytes` | 最后几次判断 | `info->nChannels` | `info->nThreads` |
| --- | --- | ---: | ---: |
| 512 KiB | `512 < 16×32` 不成立，保持原值 | 16 | 544 |
| 511 KiB | `511 < 512`，降到 15。`511 < 480` 不成立 | 15 | 544 |
| 160 KiB | 从 16 逐条减到 6。`160 < 192` 成立，`160 < 160` 不成立 | 5 | 544 |
| 8 KiB | 通道先降到 1。`nt` 依次从 512 降到 256、128，`128×64=8192` 字节 | 1 | 160 |

**CollNet 单独计算。** [`ncSwitch` 分支](../../src/enqueue.cc#L1214-L1232) 按 16、8、4、2、1 逐档处理。消息小于 `nc × nt × nHeads × threadThreshold` 且 `nc > ncSwitch` 时可减一。减之前若 `nc == ncSwitch + ncSwitch/2` 则先把阈值减半。比如 `nc=12`、`ncSwitch=8` 时，满足减通道条件就会先把默认 512 降为 256，再把 12 降为 11。此分支没有 Ring/Tree 的线程减半循环。

</details>

<details>
<summary>展开同一批有多次集合操作时的预分配</summary>

[`ncclSetupAsyncKernels`](../../src/enqueue.cc#L2154-L2262) 对同一通信器只有一个集合操作时，将 `info->nChannels` 清零再走普通流程。多操作聚合时，先估算每条通道应承载多少数据。

1. `channelSize` 优先取正的 `NCCL_AGG_CHANNEL_SIZE`。否则，支持 CollNet 且首个操作为 AllReduce 时取 256 KiB，其他情况取 [`2 MiB × min(16,nRanks)`](../../src/include/enqueue.h#L22-L27)。
2. 当 `asyncTotalSize < channelSize × comm->nChannels` 且 `channelSize > 512` 字节时，持续把 `channelSize` 减半。每个操作分到 `min(comm->nChannels, max(1, DIVUP(nBytes,channelSize)))` 条。这里按覆盖容量**向上**取整。
3. 操作类型、归约操作码和数据类型都相同，就给合成的 `total` 计算算法、协议、线程数，再将这三项写回各操作。每个操作保留自己的通道数。[`computeColl`](../../src/enqueue.cc#L1506-L1516) 看到通道和线程均已指定会跳过单独选择。异构操作则可从预分配通道数出发分别调优。

例如 4 个 rank、8 条集合通道、关闭 CollNet，聚合两次同类型的 AllReduce，输入各为 3 MiB 和 5 MiB。初始 `channelSize=8 MiB`，总量 8 MiB 不足以填满 8 条，依次减到 4、2、1 MiB。最终分给两个操作 3 条和 5 条。合成操作以 `min(3+5,8)=8` 条和 `DIVUP(8,8)=1` 个每通道操作参与选型。

</details>

## 8. step、slice、chunk、loop 怎样联系

见 `computeColl` 和 `prims_simple.h`。完整的张量地址、Proxy 进度和算法对照见 [Host 代理与 GPU 数据分片](14_Host代理_GPU数据传输与分片.md)。

| 单位 | 作用 |
| --- | --- |
| step | 协议循环缓冲区的进度单位 |
| Simple 的 slice | 算法块内单次处理的数据片，连接进度一次增加 sliceSteps。LL128 的 DataEltPerSlice 表示一个 warp 的协议装填单位 |
| chunk | 算法层分块，可跨 chunkSteps 个 step |
| loop | 覆盖一批 channel/rank 分块的一轮算法处理 |

本版本 `NCCL_STEPS=8`。在主机侧，基础 `stepSize` 为协议缓冲大小除以 8。Simple 的默认缓冲受主机 CPU 架构影响，见 [协议缓冲默认值与覆盖方式](../../src/init.cc#L1053-L1147)。LL/LL128 因为携带 flag，有效数据大小还要打折；不能直接按原始 buffer 字节数估算有效 payload。

对 Ring 而言，AllGather 和 ReduceScatter 每轮各有 `nRanks−1` 个算法步，AllReduce 合起来是 `2×(nRanks−1)`。设备原语中还包含本地读写，不能靠数调用行数推算网络传输步数。

**四条通道各处理哪里？** 假设 Simple 缓冲区是 4 MiB。[`NCCL_STEPS=8`](../../src/include/devcomm.h#L124)，故 `stepSize=4 MiB ÷ 8=512 KiB`。[`ALLREDUCE_CHUNKSTEPS=4`](../../src/include/collectives.h#L234) 使每块 `chunkSize=4 × 512 KiB=2 MiB`。Ring AllReduce 在本例中 [每条通道每轮处理四个块](../../src/enqueue.cc#L1348-L1362)，对应 4 个 rank。

| 本次分片编号 `bid` | 每块卡上的第一轮数组范围 | 第二轮数组范围 |
| ---: | --- | --- |
| 0 | 0～8 MiB | 32～40 MiB |
| 1 | 8～16 MiB | 40～48 MiB |
| 2 | 16～24 MiB | 48～56 MiB |
| 3 | 24～32 MiB | 56～64 MiB |

范围含左端、不含右端。四条合计一轮覆盖 `4 × 4 × 2 MiB=32 MiB`，128 MiB 刚好四轮。开头的 1、10、100、1000 都在各自数组的起始位置。下面只跟踪第一轮、`bid=0` 的第一个块。

[对应代理任务的进度](../../src/enqueue.cc#L1628-L1661) 为 `nsteps=6 × 4 × 4=96`。三个因子依次是每轮的 6 个算法步、4 轮、每块 4 个缓冲区步。这里的进度单位与第 4.2 节搜索时表示 GPU 位置的 `step` 无关。

<details>
<summary>展开对照　如果通道上限或消息大小改变</summary>

以下对照只调整可用路数，8 路和 16 路假设提高通道下限且本次用满。

| 操作实际路数 | 所有通道一轮覆盖的用户数据 | `nLoops` | [每条相应 Proxy 操作的 `nsteps`](../../src/enqueue.cc#L1628-L1661) |
| ---: | --- | ---: | --- |
| 4（第 4.6 节，假定本次用满） | `4 × 4 × 2 MiB = 32 MiB` | 4 | `6 × 4 × 4 = 96` |
| 8 | `8 × 4 × 2 MiB = 64 MiB` | 2 | `6 × 2 × 4 = 48` |
| 16 | `16 × 4 × 2 MiB = 128 MiB` | 1 | `6 × 1 × 4 = 24` |

![Ring Simple 输入在 8 路与 16 路下的轮次和分片范围](visuals/channel-ring-split.svg)

上图对比表中后两行的通道预算，每格标记 `bid`。第二行的 `bid=3` 负责 `[24,32)` MiB。每条通道的工作减少，通信器的 rank 数和环上每轮的算法步数保持不变。实际需要 Proxy 推进的连接由传输方式决定。继续看 [第 14 章的数据切分图](14_Host代理_GPU数据传输与分片.md#diagram-slicing-hierarchy)。

**再看第 14 章为什么可以设为 2 条、288 个线程。** [该章的 4,197,804 个 float](14_Host代理_GPU数据传输与分片.md#51-先从物理缓冲换算到用户数组) 共 16,791,216 字节。一种满足算例的配置是通信器有 2 条集合通道，选中 Ring + Simple，初始 `nt=256`，阈值 64。总门槛只有 `2×256×64=32,768` 字节，不会减通道。再加 32 个同步线程，得到 288。首轮按 `2×4×2 MiB=16 MiB` 覆盖，还剩 14,000 字节，因此也有两轮、每条相应代理操作 48 步。这解释了示例的前提，不能仅由输入长度反推通信器有 2 条。

</details>

<a name="channel-work"></a>

## 9. FIFO 怎样把主机任务交给 GPU

| 位置 | 哪个数字被谁使用 |
| --- | --- |
| [`computeColl`](../../src/enqueue.cc#L1513-L1528) | 将 `info->nChannels` 写进 `work->nChannels`，线程数换算成 `header.nWarps` |
| [`ncclEnqueueHostSetup`](../../src/enqueue.cc#L3142-L3160) → [`ncclEnqueueCollKernel`](../../src/enqueue.cc#L2999-L3068) | 循环遍历本操作的 `bid`。用 `getNextChannel` 选实际 `channelId`，把它交给 `proxyOp`，把 `bid` 交给工作项，并入选中通道的队列 |
| [`getNextChannel`](../../src/enqueue.cc#L2006-L2069) | 普通轮转用 `lastChannel % comm->nChannels` 再自增。聚合默认按 `channel->totalSize` 最小者选，支持 [`NCCL_AGG_ALLOC_MODE=ROUND_ROBIN`](../../src/init.cc#L546-L555) |
| [`setupLaunch`](../../src/enqueue.cc#L456-L516) → [设备入口](../../src/collectives/device/common.h#L538-L562) | 非 CUDA Graph 模式按最大有任务通道号加一确定网格宽度，空洞补空操作。设备用 `blockIdx.x` 定位通道。第 0 个线程块还可能直接取内联的首个工作项 |
| [Ring AllReduce](../../src/collectives/device/all_reduce.h#L147-L249) | 设备入口的局部 `bid=blockIdx.x` 用于找通道。进入算法后，`args->bid` 才是操作内分片编号，`args->nChannels` 是本操作路数 |

本例从空队列开始普通轮转，`bid=0` 分配到 `channelId=0`。第一个元素就由通道 0 的工作项处理。通道 2 虽与通道 0 有相同邻居，但处理另一段数组。

<details>
<summary>展开轮转越界和三种协议的偏移公式</summary>

例如同一批操作按轮转分配，前面的任务已占用 14 个位置，[本批结束才清零](../../src/enqueue.cc#L896-L906)。下一次轮转起点为 14，通信器有 16 条，当前操作分 5 路。其 `bid=0,1,2,3,4` 分别落在 `channelId=14,15,0,1,2`。其中通道 0 处理的是本操作第 3 路。Simple 的元素偏移按 `gridOffset + (bid*nranks + chunk)*realChunkSize` 计算，LL 与 LL128 则按 `gridOffset + (chunk*nChannels + bid)*realChunkSize` 计算。

</details>

聚合时，如果前一条 work 的 funcIndex、线程配置和剩余容量允许，可以把更多元素装在同一条 512 字节记录中。这样减少描述和发射开销，但不改变应用操作语义。

设备端按 `funcIndex` 选择算法和协议，处理当前记录后继续读队列，直至 `isLast` 或中止。通道 0 的首项满足内联条件时从内核参数 `first` 取出，其他工作从 `workFifoDev` 读取并更新队列消费进度。

FIFO 记录已被读入 GPU 与用户通信已经完成是不同概念。前者允许 CPU 复用工作描述槽，后者还需要实际数据计算和网络操作结束。

<a name="ring-sum"></a>

## 10. 沿通道 0 看第一个元素怎样变成 1111

通道 0 的环顺序是 `0 → 1 → 2 → 3 → 0`，每个 rank 都能同时发送。**环没有固定的起点。** 对第一个块而言，[`runRing` 的首发公式](../../src/collectives/device/all_reduce.h#L280-L283) 是 `chunk=(ringIx+nranks−1) % nranks`。在这条环中 `ringIx` 恰好等于 rank，所以先发送第 0 块的是 rank 1，`(1+4−1)%4=0`。

| 这一个元素走到哪里 | 哪个函数在处理 | 元素的值 |
| --- | --- | --- |
| rank 1 发给 rank 2 | `send` | 发出本地的 10 |
| rank 2 收到，发给 rank 3 | [`recvReduceSend`](../../src/collectives/device/all_reduce.h#L291-L294) | `10+100=110` |
| rank 3 收到，发给 rank 0 | `recvReduceSend` | `110+1000=1110` |
| rank 0 收到，写入结果并发给 rank 1 | [`directRecvReduceCopySend`](../../src/collectives/device/all_reduce.h#L306-L309) | `1110+1=1111` |
| rank 1 写入并发给 rank 2 | [`directRecvCopySend`](../../src/collectives/device/all_reduce.h#L321-L324) | 转发 1111，不再累加 |
| rank 2 写入并发给 rank 3 | `directRecvCopySend` | 转发 1111 |
| rank 3 收到，写入结果 | [`directRecv`](../../src/collectives/device/all_reduce.h#L328-L331) | 最后一块卡也拿到 1111 |

这张表有七行处理动作，其中前六行各发送一次，最后一行只接收。前三次传递完成求和，后三次分发完整结果。其他块有各自的首发 rank，沿环并行推进。

每 rank 的理想环发送量约为 `2*(N-1)/N * inputBytes`，接收量同阶。代入本例，每块卡合计约发送 192 MiB、接收 192 MiB。这里统计的是算法有效载荷，不包含协议 flag、对齐和控制流量，也不直接给出连接数。

## 11. Tree AllReduce 的两种设备执行组织

`runTreeUpDown` 分成向上归约和向下广播。叶子发送本地输入；中间节点合并子节点与自己数据后继续上送；根形成结果，再向下传播。

`runTreeSplit` 把部分线程分给上行归约、部分线程分给下行传播，让同一个 block 可以更好地流水推进。根和非根使用不同原语组合。

两者使用初始化准备的 tree.up/down，不会在 GPU 运行时重新查询系统拓扑或搜索父节点。设备端融合归约能避免把数据搬回 CPU 逐元素求和。

## 12. Simple 协议怎样完成一次收发/归约

见 [prims_simple.h](../../src/collectives/device/prims_simple.h)。

`send`、`recvReduceSend` 等友好命名最终落入模板化 `genericOp`。模板参数控制是否 Recv/Send、是否访问本地 Input/Output、是否允许 direct 以及 fan-in/fan-out。

一次 slice 的主要工作是：

1. waitPeer：等待输入可用或发送位置有空位。
2. 为本次 slice 组装源和目标指针。
3. 多线程执行复制或融合归约/复制。
4. 按路径要求执行线程同步和内存 fence。
5. postPeer：发布新进度，使消费者读取或生产者复用空间。

direct 只是原语能够选择直接访问映射、输入或输出的一类能力。跨机路径中，directSend 名字不表示 GPU 在写 NIC doorbell；检查它使用的 connector、direct 标记与 Proxy 才能确定真实执行路径。

## 13. LL 与 LL128 为什么适合不同场景

见 [devcomm.h](../../src/include/devcomm.h) 和 [prims_ll.h](../../src/collectives/device/prims_ll.h)、[prims_ll128.h](../../src/collectives/device/prims_ll128.h)。

| 协议 | 数据/同步组织 | 有效载荷比例 | 主要取舍 |
| --- | --- | --- | --- |
| Simple | 较大数据段，独立进度和控制字段 | 不使用 LL 这类每行 flag 编码 | 面向吞吐与较大分块 |
| LL | 16B 行中两组 32bit 数据与 32bit flag | 8/16=50% | 细粒度可用性轮询，额外带宽开销较大 |
| LL128 | 128B 行中 15 个 64bit 数据与 1 个 flag | 120/128=93.75% | 减少 flag 开销，仍有平台和可见性要求 |

接收方必须观察到正确的 flag 才认为该粒度有效。flag 放置、序号推进、清理和 RDMA 写入粒度都属于正确性设计，不能只把它看成“多加几个状态字”。

网络 Proxy 对这些协议也有专门就绪判断。例如 LL 需要检查 flag；LL128 主机缓冲情形不能简单地在 tail 变化后立即发送所有内容。

## 14. ncclSend/ncclRecv 和 group 的真实流程

见 [sendrecv.cc](../../src/collectives/sendrecv.cc)、[group.cc](../../src/group.cc)、[enqueue.cc](../../src/enqueue.cc)。

Send/Recv 内部各包一层 GroupStart/End，外部 group 可以继续嵌套。只有最外层 End 提交，适合把彼此依赖的多对收发一起排队。

![Send 和 Recv 从候选通道预连接到分段选择 channelId，再提交工作](visuals/channel-sendrecv-calls.svg)

[保存点对点任务](../../src/enqueue.cc#L3777-L3791) · [启动预连接线程](../../src/group.cc#L933-L951) · [建立连接](../../src/group.cc#L454-L467) · [实际收发切段](../../src/group.cc#L1158-L1216) · [主机提交](../../src/group.cc#L1294-L1333)

group 的节点调度和分块使互相匹配的收发能够推进，减少某些 channel 过载。单 peer 本次实际分配的 channel 数可因大小和整体负载低于上限。

[device/sendrecv.h](../../src/collectives/device/sendrecv.h) 把 P2P 工作分给不同 warp group，使用 Simple 协议和连接索引 1。向 self 的匹配通信可以执行本地复制。

显式 0 字节发送/接收被保留为同步操作，因此不能一律认为 count=0 就没有协议或连接行为。另一方面，没有调用对应 peer 的操作也不等于框架会自动补一个空发送；要看应用生成了哪些 API 调用。

<a name="17-8-p2p-channels2-per-peer的精确读法"></a>
<a name="channel-p2p"></a>

## 15. 点对点通道总数、每个对端的候选数和实际编号

### 15.1 显式收发怎样使用已有的四个编号？

[`initTransportsRank`](../../src/init.cc#L2216-L2224) 在调优模型之后调用 [`ncclTopoComputeP2pChannels`](../../src/graph/paths.cc#L2096-L2165)。此处 P2P 表示显式 `ncclSend/ncclRecv` 的调度，跨机走 NET 也用这套编号。下文用 P 表示 `comm->p2pnChannels`，K 表示 `comm->p2pnChannelsPerPeer`。

两机四卡例中，总数初值沿用集合通道数 4。本地 NVLink 候选为 `2×max(1,int(22/22))=2`，远端默认候选也为 2。取最小值再分别向上取 2 的幂，得到 `p2pnChannels=4` 和 `p2pnChannelsPerPeer=2`。这次模型运行四个 rank 均为 **4 条集合通道、4 条点对点通道、每个对端 2 个候选偏移**。两种用途共享编号 0…3。

<details>
<summary>展开独立对照　16 条集合通道和 4 条点对点通道怎样共用编号</summary>

这里只用来对比另一组初始化日志。假设各 rank 对齐后 `B=8`，关闭 CollNet，另设 `NCCL_MAX_P2P_NCHANNELS=4`。

[单独查看通道数与实际编号](visuals/channel-count-stages.svg)

| 先找哪个变量 | 存在哪里、何时写入 | 本例中的含义 |
| --- | --- | --- |
| `graph->nChannels` | [ncclTopoGraph](../../src/include/graph.h#L229-L296) 保存一张通信图。搜索中有工作副本和已保存的较优图 | Ring、Tree 各算一次。假设对齐后各为 8 |
| `comm->nChannels` | [ncclComm](../../src/include/comm.h#L437-L454) 的集合通信通道数，初始化中会改写多次 | 全局拼接结束为 16，可用编号 0…15 |
| `comm->p2pnChannels` | 同一通信器中 Send/Recv 可用的编号范围 | 假设 `NCCL_MAX_P2P_NCHANNELS=4`，结果为 4 |
| `comm->p2pnChannelsPerPeer` | 本通信器在该 rank 上给各对端共用的偏移表长度 | 有远端 rank，且本例所有候选值至少为 2，默认网络候选为 2 |
| `info->nChannels` → `work->nChannels` | 本次集合操作的分片路数，复制到 [ncclWorkElem](../../src/include/devcomm.h#L707-L715) | [第 7 节](#channel-op) 的 160 KiB 例子会得到 5 |
| `channelId`、`bid` | 前者选 `comm->channels[]` 中的槽，后者给同一次集合操作的分片编号 | 分 5 路时 `bid=0…4`，对应的槽位取决于排队方式 |

**跟踪一个槽位。** [`comm->channels[3]`](../../src/include/comm.h#L293) 内有 [`ring`、`tree`、`peers` 和工作队列](../../src/include/devcomm.h#L880-L962)。运行 Ring 时用它的前驱和后继，运行 Tree 时用它的父子节点，向 rank 9 显式发送时可选它的 `peers[9].send[1]`。这些用途共享编号。通道数相加会重复计算，通道数也不能直接换算成物理链路条数或网卡队列对数。

**其中 4 个点对点通道如何得到？**

| 步骤 | 源码运算 | 16 通道对照例 |
| --- | --- | --- |
| ① 求总数初值 P₀ | `min(comm->nChannels, NCCL_MAX_P2P_NCHANNELS)` 后再与 `NCCL_MIN_P2P_NCHANNELS` 取最大值。[默认上限 32、下限 1](../../src/graph/paths.cc#L2009-L2015) | `max(1,min(16,4))=4`。若两个参数都未设置，此例为 16 |
| ② 求每个对端的预算初值 | 先令 `minChannels=P₀`。遍历本地拓扑的**每块 GPU** 和通信器的**每个 rank**，把非负的候选值一起取最小值 | 有远端 rank，网络候选默认 2，本例没有更小候选，结果为 2 |
| ③ 分别向上取 2 的幂 | `K=nextPow2(minChannels)`，`P=nextPow2(P₀)`。函数[从 1 开始左移](../../src/graph/paths.cc#L2034-L2042) | `P=4, K=2`。若 P₀ 为 6，P 会变成 8，即使之前写了上限 6 |
| ④ 补齐通道 | 只对 `comm->nChannels ≤ c < P` 调用 `initChannel`。[`devCommSetup`](../../src/init.cc#L648-L649) 复制 `max(comm->nChannels,P)` 个通道结构 | 对照例复用 0…3，仍复制 16 个。若集合为 6、P 为 8，才会补 6、7 两个编号 |

</details>

[`ncclTopoGetNchannels`](../../src/graph/paths.cc#L1968-L2001) 每次返回一个候选值。最终的 K 是遍历后得到的一个字段，通信器中各个 peer 都使用同一个 K。

| 对端关系 | 返回值 | 例子 |
| --- | --- | --- |
| 本地拓扑能找到该 rank，且 `g==peer` | `-1`，外层跳过 | 自身不会把最小值降至 0 |
| 本地 `path->type == PATH_NVL` | `2 × max(1, int(path->width / nvlWidth))`，先截断再乘 2 | [计算能力 80 的模型宽度为 22](../../src/graph/topo.h#L640-L646)。路径宽度 44 得 4，66 得 6 |
| 本地其他路径，包括 `PATH_NVB` | 2 | 即使其他路径都得到 6，一条此类路径也能把最小值降至 2 |
| 本地 GPU 表中找不到该 rank | [`NCCL_NCHANNELS_PER_NET_PEER`](../../src/graph/paths.cc#L1932)，默认 2 | 多机有远端 rank 时常见这一项。设为 4 后，本地仍有候选 2 就仍取 2 |

例如 P₀ 为 16、所有非自身候选最小值为 6，最后 K 为 8。若同一组里加入默认网络候选 2，K 就变成 2，P 仍为 16。参数排查要分清 `NCCL_MAX_P2P_NCHANNELS` 改的是总编号范围，`NCCL_NCHANNELS_PER_NET_PEER` 只改网络那一项。总数和候选数都要考虑最后的向上取整，配置时应确保结果在 [32 个静态槽位](../../src/include/comm.h#L293) 内。

<a name="channel-map"></a>

### 15.2 同一条消息的两端怎么算到同一个 channelId

[构造偏移表](../../src/graph/paths.cc#L2142-L2164) 时，按总数 P 的二进制编号位宽逐位反转索引。P=8 时用 3 位，索引 1 的 `001` 翻为 `100`，得到 4。K=2 就只生成前两个偏移 `[0,4]`。若 P=4 则只用 2 位，前两个偏移是 `[0,2]`。

[`ncclChannelComputeBase` 与 `ncclChannelComputeFromBase`](../../src/include/channel.h#L63-L161) 还需要知道双方的节点编号和节点内位置。统一按“接收方减发送方”书写如下。发送端用 peer 减自己，接收端用自己减 peer。

`step  = (maxLocalRanks + 接收方本地序号 - 发送方本地序号) % maxLocalRanks`

`delta = (nNodes + 接收方节点号 - 发送方节点号) % nNodes`

`p2pGroupSize = NCCL_MAX_WORK_ELEMENTS_P2P / 2`

`base = 单节点时取 step，多节点时取 delta + floor(step / p2pGroupSize)`

`channelInc = chunk % K`

`channelId  = (base + comm->p2pChannels[channelInc]) % P`

这里的 `step` 描述节点内位置差，`chunk` 从 0 开始数本次发送或接收的通道段。`p2pGroupSize` 来源见 [工作项大小](../../src/include/devcomm.h#L737-L775) 与 [工作项容量](../../src/include/devcomm.h#L805-L816)。沿用两机四卡，假设 rank 0 单独给 rank 2 发消息。两者的本机编号都是 0，所以 `step=0`。发送方在机器 A，接收方在机器 B，`delta=1`，得到 `base=1`。`P=4`、`K=2` 时偏移是 0 和 2，所以候选编号为 1、3。一次发送是否用到两个编号，还要看切段。

<a name="channel-send-example"></a>

### 15.3 候选数为 2，为什么发大消息也可能只用 1 条

[`ncclSaveP2p`](../../src/enqueue.cc#L2370-L2419) 先遍历 K 个偏移，为非自身且未连接的 `send[1]` 或 `recv[1]` 设置预连接位。排程时 [`ncclGroupEnd`](../../src/group.cc#L1020-L1035) 独立计算本次能怎样切段。源码使用整个通信器的 `nRanks`，即使这次只给一个 peer 发消息也用这个数。

```cpp
int nChannelsMin = K, nChannelsMax = K;
while (nChannelsMin*nRanks > P   && nChannelsMin > 1) nChannelsMin /= 2;
while (nChannelsMax*nRanks > P*4 && nChannelsMax > 1) nChannelsMax /= 2;
```

[`getP2pChunkSize`](../../src/group.cc#L510-L526) 从 `nChannelsMin` 开始均分。令 `S=buffSizes[SIMPLE]/NCCL_STEPS`，取 `size=max(S,DIVUP(totalSize,nChannelsMin))`。当 `size > 4*S` 且候选通道数还能在 `nChannelsMax` 范围内翻倍时，翻倍后重新向上均分，最后将 `size` 向上对齐到 S 的整数倍。`4*S` 是继续尝试翻倍的门槛，通道不足时允许最终段长超过它。

[切段循环](../../src/group.cc#L1158-L1216) 截断尾段，[`scheduleSend`](../../src/group.cc#L379-L382) 和 [`scheduleRecv`](../../src/group.cc#L427-L430) 用段号映射通道。对正长度的一条消息，实际段数是 `DIVUP(totalSize, 对齐后的段长)`。显式 0 字节按同步操作处理。下面固定 Simple 缓冲为 [非 ARM 默认 4 MiB](../../src/init.cc#L1053-L1140)，S 为 512 KiB，翻倍门槛为 [4 倍 S](../../src/include/collectives.h#L279)，即 2 MiB。

![同样 8 MiB 的一次跨节点发送，128 个 rank 和 8 个 rank 的取值、候选通道与实际切段对比](visuals/channel-p2p-selection.svg)

**下面切换到独立的 16 通道对照例，采用 16 台机器，每台 8 块 GPU，一个通信器覆盖 128 个 rank。** 假设按节点连续编号，rank 0 发给 rank 8，两端的本地序号均为 0。`step=0`、`delta=1`，所以 `base=1`。

| 追踪量 | 128 个 rank，P=4，K=2 | 改用 2 台 × 4 卡，8 个 rank，P=8，K=2，rank 0 发给 rank 4 |
| --- | --- | --- |
| 预连接候选 | 1、3 | 1、5 |
| `nChannelsMin` | `2×128>4`，降至 1 | `2×8>8`，降至 1 |
| `nChannelsMax` | `2×128>4×4`，降至 1 | `2×8≤8×4`，保持 2 |
| 发送 8 MiB | 初分 8 MiB，无法再翻倍，最后一段 8 MiB | 初分 8 MiB，可以再翻倍一次，最后两段各 4 MiB |
| 实际传数据的编号 | 只有 `channelId=1` | `channelId=1,5` |

128 个 rank 的例子中，8 MiB 仍会在通道内部拆成更小的传输块。向多个对端发送时，其他 peer 可有不同的 `base`。例如 rank 0 同时发给 rank 8、16、24、32，各自第一段分别落在 1、2、3、0。一个对端仅用一条与多个对端合起来用满四条可以同时成立。若只启动编号 1、5 的工作，普通非 Graph 发射可能包含 6 个线程块，其中 0、2、3、4 对应空操作。

<a name="channel-p2p-2336"></a>

### 15.4 接回第 14 章的 2,336 KiB 算例

[第 14 章](14_Host代理_GPU数据传输与分片.md#p2p-channel-id) 设定 2 台 × 4 卡、P=8、K=4。要在普通跨机配置下得到这组预算，可以令 `comm->nChannels=8`、点对点总数采用默认设置、`NCCL_NCHANNELS_PER_NET_PEER=4`，同时保证本地所有非自身候选至少为 4。多机默认的网络候选 2 无法直接给出 K=4。

- rank 1 发给 rank 6。节点内序号分别为 1、2，`step=1`、`delta=1`，通常 64 位构建下 `p2pGroupSize=8`，得到 `base=1`。偏移 `[0,4,2,6]` 对应候选 `[1,5,3,7]`。
- `nChannelsMin` 从 4 降到 2 再降到 1，`nChannelsMax` 因 `4×8=8×4` 保持 4。初分 2,336 KiB 超过 2,048 KiB，试用 2 条后每段 1,168 KiB，已不超过门槛。
- 1,168 KiB 向上对齐到 1,536 KiB，尾段剩 800 KiB。实际只用 1、5 两条。若其他条件不变、K 改成默认网络限制下的 2，这条消息仍会切成相同的两段，但预连接候选从 4 个减为 2 个。

`NCCL_IB_QPS_PER_CONNECTION` 在 [内置 InfiniBand 后端](../../src/transport/net_ib.cc#L1966) 决定每个相应连接的队列对数量，不进入以上通道计算。估算实际资源还需追踪 peer、方向、连接索引、网络连接复用和注册缓存，见 [第 04 章](04_Proxy_RDMA与QP_MR资源核算.md)。

<a name="channel-debug"></a>

### 15.5 在自己的机器上复核这些数字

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

## 16. AllGather、ReduceScatter、Broadcast、Reduce 的差别

| 操作 | 输入/输出语义 | 主要执行特征 |
| --- | --- | --- |
| AllGather | 每 rank 提供一份贡献，每 rank 得到所有贡献 | 沿 Ring 传播，输出保持用户 rank 顺序 |
| ReduceScatter | 每 rank 提供所有分块，每 rank 只保留自己分块的归约结果 | Ring 归约并分发，不再传播所有结果 |
| AllReduce | 每 rank 输入相同形状，所有 rank 得到归约结果 | Ring 的 RS+AG 语义或 Tree/CollNet 路径 |
| Broadcast | root 提供数据，各 rank 得到同一内容 | 数据传播，无跨 rank 归约 |
| Reduce | 各 rank 提供输入，root 得到归约结果 | 结果只要求 root 有效 |
| Send/Recv | 两个 peer 之间传递数据 | group 调度、Simple、连接索引 1 |

不能把 “AllGather+ReduceScatter” 在任意模型后端的出现，直接等价为一次 NCCL AllReduce 的同一资源行为。API 调用顺序、communicator、驻留连接和算法可能不同。

## 17. CUDA Graph 与内存注册术语

`ncclGetCudaGraph` 检查捕获状态，`ncclCudaGraphHostSetup` 把相应 host 工作纳入 CUDA Graph，QueueInfo 等对象需要活到重放所需时刻。

`NCCL_GRAPH_REGISTER`、IPC buffer exchange 以及工作类型 RegColl 涉及图和特定直接缓冲路径。看到“Register”不能自动认定它等于 IB `ibv_reg_mr`。是否创建网络 MR，要沿 NET 后端的 regMr 调用继续查。

本导读描述普通协议缓冲路径；CUDA Graph、CollNet 或外部插件的特殊资源需要逐分支另计。

## 18. 返回、完成和销毁的时间关系

| 时刻 | 可以说明什么 | 不能直接说明什么 |
| --- | --- | --- |
| NCCL API 返回成功 | 本次主机路径已按 API 语义处理/提交 | GPU 和远端结果已经全部完成 |
| 最外层 GroupEnd 返回 | group 已按当前模式完成主机提交阶段 | 所有 CUDA 工作已经完成 |
| 某个网络 request done | 该后端请求的要求完成事件已收齐 | 所有 peer 的 collective 已结束 |
| GPU 通信 stream 完成 | 该流中对应已提交工作完成 | communicator 的持久 QP/MR 已释放 |
| communicator 销毁完成 | 其连接、缓冲和代理等走完相应释放路径 | 其他 communicator/进程的资源也释放 |

跨机 deadlock 调试时，应定位具体等待阶段：初始化 bootstrap、transport connect、GPU waitPeer、Proxy 等 GPU 就绪、IB 等接收方 FIFO、CQ 完成，还是 GPU 等消费/flush 发布。只看到 CPU 停在 API 或 GPU 利用率很高，无法区分这些情况。
