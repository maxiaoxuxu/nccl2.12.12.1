# NCCL 2.12.12 的 Host Proxy、GPU 数据切分与传输

如果 GPU 要把一段数据发到另一台机器，**GPU kernel 先把这段数据写入协议缓冲，发送 Proxy 检查它何时可发，网络后端驱动 NIC 传输，接收 GPU 再从自己的协议缓冲读取。** 对 Ring 和 Tree，沿路径发生的归约和转发由 GPU 原语完成。CollNet 的跨节点归约由集合网络插件完成。

本页以指定分析分支的 `1afcc022ccfec3a65884f429401d34b3927d2a8a` 为源码定位点。NET 时序以本版内置 IB 后端为例。计算示例固定输入、channel 和线程数，结果由源码公式推导。

## 1. 一次调用怎样分给 GPU 和 Proxy

![Host 生成设备 work 与代理任务](proxy-data-diagrams/dispatch.svg)

| 参与者 | 读取什么 | 写入或执行什么 |
| --- | --- | --- |
| 应用 Host 线程 | API 参数、communicator、拓扑调优结果 | `computeColl` 生成 GPU 的 `ncclWorkElem` 和 CPU 的 `ncclProxyOp` |
| HostSetup | 两份描述、实际 channel 和连接 | 把 work 放进 `channel->workFifo`，为有 `proxyProgress` 的连接提交 ProxyOp |
| GPU kernel | `ncclWorkElem`、channel 拓扑、输入 GPU 指针 | 用 `funcIndex` 分派算法，算用户地址，执行复制、归约、读写协议缓冲 |
| Proxy service 线程 | Init、Setup、Connect 等控制消息 | 创建或连接后端资源，建立 CPU/GPU 地址映射，按需启动 progress 线程 |
| Proxy progress 线程 | 共享任务池、连接计数器、协议标记和后端请求 | 把 ProxyOp 变成 `ncclProxyArgs` / `ncclProxySubArgs`，反复运行 transport 的 progress 回调 |

普通非 Group、非 CUDA Graph 调用中，`ncclEnqueueCheck` 先执行 `ncclEnqueueHostSetup<0>`，该函数先准备工作队列，再通过 `ncclLaunchProxy → ncclProxyStart` 发布代理工作。应用线程随后走 LaunchBarrier / LaunchKernel。Proxy 可以先挂接收请求。它发送时仍要等到本地 GPU 按协议准备好数据。CUDA Graph capture 将 HostSetup 安排为图中的 Host 节点，replay 才执行该节点。Group 路径也进行批量准备和提交。

`bid` 是这项 collective 的逻辑分块号，从 0 到 `nChannels-1`。Host 把它写入 GPU 的 work。与此同时，`channelId` 用来定位真实的 `comm->channels[channelId]`，Proxy 通过该 channel 的 peer/connector 找连接。GPU 入口按 `blockIdx.x` 选实际 channel，取到 work 后用 `work->bid` 算本次张量地址。一个 channel 可以承载连续提交的多个 work。`funcIndex` 编码 collective、归约操作、数据类型、算法和协议，`header.nWarps*32` 给出该 work 使用的线程数。

源码：[computeColl](../../src/enqueue.cc#L1501-L1658) · [ncclEnqueueCollKernel](../../src/enqueue.cc#L2978-L3069) · [HostSetup](../../src/enqueue.cc#L3120-L3166) · [普通提交](../../src/enqueue.cc#L3810-L3827) · [GPU 取 work](../../src/collectives/device/common.h#L543) · [SaveProxy](../../src/proxy.cc#L1031-L1054) · [Progress 线程](../../src/proxy.cc#L1840-L2009)。

## 2. 数据在什么内存里，谁搬 payload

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

## 3. Simple 的一片数据从发送到接收

![Simple NET 收发时序](proxy-data-diagrams/simple-sequence.svg)

以下以一条专用 NET 连接为例。发送端和接收端各有自己的 `sendMem`、`recvMem` 和进度。图中的绿线表示 NIC 搬运 payload。虚线表示请求、`head` 或 `tail` 通知。

| 所在端 | 谁读取 | 谁更新 | 变量含义 |
| --- | --- | --- | --- |
| A 发送 | GPU 的 `RoleWaitSend` | A 发送 Proxy | `head` 表示已有多少旧发送空间可以复用。GPU 等 `head+8 >= step+StepPerSlice` |
| A 发送 | A 发送 Proxy | GPU 的 `RoleWaitSend` | `sizesFifo[slot]` 给本次请求的字节数，可能是 0。它在 GPU 搬数据前写入，所以 Proxy 还要等 Simple 的 tail。值 `-1` 表示待发布。请求成功接受后 Proxy 将它清回 `-1` |
| A 发送 | A 发送 Proxy | GPU 的 `RolePostSend` | `tail` 表示 GPU 生产到的绝对 step。GPU 走搬运、屏障和必要的 system fence 后，由 Post 角色发布 |
| B 接收 | GPU 的 `RoleWaitRecv` | B 接收 Proxy | `tail` 表示多少数据已发布给 GPU。Simple 等 `tail >= step+StepPerSlice` |
| B 接收 | B 接收 Proxy | GPU 的 `RolePostRecv` | `head` 表示 GPU 已完成消费的绝对进度，可推进接收缓冲回收 |

每次运行任务，Proxy 以 `base=ROUNDUP(resources->step, chunkSteps)` 对齐连接的历史进度。GPU Simple 原语用相同的 chunk 步宽对 `conn->step` 向上对齐。对普通数据槽，物理地址为 `buffer + (base+relativeStep)%8 * stepSizeBytes`。共享模式在数据槽下标处取 `offsFifo`，再用偏移定位共享池。`step` 是连接的累计进度，`slot` 是循环数组下标。发送请求数组用绝对 step 取模，接收的成组请求数组用组首项的相对 step 取模。把这两个下标混用会读错 request。

| 推进方向 | 字段 | 在哪一步增加 `sliceSteps` |
| --- | --- | --- |
| 发送 | `sub->posted` | 许可发送侧使用一个 slice。共享模式先写 `offsFifo`，更新 `head=base+posted-8` 交给 GPU；专用模式先记代理窗口 |
| 发送 | `sub->transmitted` | GPU 就绪后 `ncclNetIsend` 真正返回了非空 request |
| 发送 | `sub->done` | `ncclNetTest` 确认发送 request 完成。专用模式此时推进 A 的 head |
| 接收 | `sub->posted` | `ncclNetIrecv` 已返回非空 request，B 的接收地址已交给后端 |
| 接收 | `sub->received` | 接收 request 完成；Simple + GDR 且该批实际长度大于 0 时执行可见性处理 |
| 接收 | `sub->transmitted` | 必要的 flush 已完成，发布 B 的 tail，GPU 可以通过 Simple 等待 |
| 接收 | `sub->done` | 观察到 GPU 消费后更新的 head，才能释放该片接收空间 |

`maxDepth=min(8, 16/nsubs)` 控制普通 NET 代理的在途窗口。`nsubs` 是同一 ProxyArgs 中的子任务数。`groupSize` 是同一 `netRecvComm` 且不超过后端 `maxRecvs` 的批接收项数。它们的单位都是子任务个数。`args->done` 累加已结束的子任务，`sub->done` 则累计该子任务的 FIFO step。`args->idle` 表示本轮回调有没有推进，`requests[]` 存异步请求句柄，`opCount` 用于关联操作和队列顺序。每个子任务完成后，`resources->step` 更新为 `base+nsteps`，留给连接上的下一项工作。

IB 内部的 `ncclIbIrecv` 提交接收完成通知所需的 WR，再把目标地址、rkey、长度和 tag 发布到发送侧 IB FIFO。`ncclIbIsend` 对上匹配项后，经过 `ncclIbMultiSend` 提交 RDMA Write，最后的 WR 带 Immediate。接收侧 Simple GDR 的可见性有两条路。配置了 `gdcFlush` 时读映射地址，否则调用 `ncclNetIflush` 等后端完成。内置 IB 的可选 flush 使用本地自连 QP 发 RDMA Read。接收完成、GPU 可见、GPU 已消费分别对应三个不同事件。图中发送和接收两端的 Test 属于独立路径，完成先后由实际运行决定。

源码：[GPU waitPeer 与 sizesFifo](../../src/collectives/device/prims_simple.h#L318-L388) · [GPU 搬运与发布](../../src/collectives/device/prims_simple.h#L577-L695) · [NET sendProxyProgress](../../src/transport/net.cc#L2411-L2710) · [NET recvProxyProgress](../../src/transport/net.cc#L2976-L3513) · [IB MultiSend](../../src/transport/net_ib.cc#L2837-L3039) · [IB Irecv 与 flush](../../src/transport/net_ib.cc#L3484-L3644)。

## 4. 三种协议怎样改变有效长度和就绪判定

![Simple、LL 与 LL128 的缓冲布局](proxy-data-diagrams/protocols.svg)

所有协议的物理 step 容量是 `buffSizes[protocol]/8`。表中大小来自本版默认常量。Simple 的 ARM 默认值有单独分支，环境变量可覆盖这些容量。

| 项目 | Simple | LL | LL128 |
| --- | --- | --- | --- |
| 默认单连接协议缓冲 | 非 ARM 4 MiB，ARM 1 MiB | 512 KiB | 4,800 KiB |
| 一物理 step 的容量 | 非 ARM 512 KiB，ARM 128 KiB | 64 KiB | 600 KiB |
| 一 step 的用户 payload 容量 | 与物理容量相同 | 32 KiB | 562.5 KiB |
| 缓冲内容 | 连续用户数据 | 每 16 B 是 `data1, flag1, data2, flag2`，每项 4 B | 每 128 B 行有 15 个 64-bit 数据字和 1 个 64-bit flag |
| 发送 Proxy 看什么 | `size != -1` 且 `tail > base+transmitted` | `size != -1` 且扫描涉及的行，两个 flag 都须等于 `NCCL_LL_FLAG(base+transmitted+1)`。此分支不要求 tail | `size != -1` 且 tail 已推进；发送缓冲在 host 时再检查每行末 flag 等于 `base+transmitted+1`。GDR 时 Proxy 省去该 CPU 扫描 |
| 接收 GPU 看什么 | 由接收 Proxy 发布的 tail | 每个待读行的两个 flag 都匹配 `NCCL_LL_FLAG(recvStep+1)` | 负责 flag 的线程比较本轮标记，warp 用 `__any_sync` 判断是否重读 |
| 通常写入 `sizesFifo` 的字节数 | `有效元素数*sizeof(T)` | 按 8 B payload 行向上取整，再乘每行 16 B。标记清理轮可登记整物理 step | 按 warp 的 1,920 B payload 分组向上取整，再乘每组 2,048 B wire 空间 |

`flag` 携带当前连接的 step 代号，用来区分循环缓冲上一圈的旧数据。`head` 继续负责空间复用。LL/LL128 在 GPU 上可以随经网络写入的正确行标记开始消费，接收 Proxy 仍跟踪有关请求并处理槽位回收。LL128 内部的 `DataEltPerSlice`、`WireWordPerSlice` 描述 **单个 warp 每次处理的载荷与连同标记的空间**。一个协议 step 可有多个这样的 warp 单位，整个 Primitive 调用仍对本方向连接推进 1 step。

源码：[默认缓冲大小](../../src/init.cc#L1053-L1142) · [常量与行结构](../../src/include/devcomm.h#L124-L271) · [协议 payload 与 grain](../../src/collectives/device/primitives.h#L42-L215) · [LL](../../src/collectives/device/prims_ll.h#L283-L338) · [LL128](../../src/collectives/device/prims_ll128.h#L961-L1129) · [发送代理协议判定](../../src/transport/net.cc#L2543-L2649)。

## 5. 一次 collective 的数据到底分几层

![从张量地址到连接 FIFO，再到 IB QP](proxy-data-diagrams/split-levels.svg)

下文用 `P = nRanks`、`C = work->nChannels`、`N = work->count`、`T = GPU 实际元素类型`。下标均从零开始，范围写成左含右不含。

| 层次 | 变量 | 单位和含义 |
| --- | --- | --- |
| API | `count`、`datatype` | 公开 API 的元素数和元素类型。AG 的 count 是发送段长度，RS 的 count 是接收段长度 |
| Host 调度 | `info->nBytes` | 字节。AG/RS 用 `P*公开count*sizeof(公开类型)`，其他 collective 用公开 count 对应的字节数 |
| 设备输入 | `work->count`、`T` | AR/RS/Reduce 保持原类型元素数。AG/Broadcast 在 `ArgsCheck` 变成 Int8 和字节 count |
| Channel | `nChannels`、`bid`、`channelId` | 工作用几个 channel、当前工作逻辑分块号、实际连接表编号 |
| 算法外层 | `chunkSize`、`loopSize`、`gridOffset` | 在设备的单位是 T 元素。分别表示基准块长、外层每轮覆盖范围、本轮的用户地址起点 |
| 算法内层 | `chunk` / `rankDest` / `headRank` | AR 环内逻辑块号、AG/RS 用户段的 rank、CollNet 的机内 head 序号 |
| 本轮实际地址 | `realChunkSize`、`offset`、`nelem` | 对齐后的本轮块长、块起点、截断后的有效元素数。越界块由原语按 0 元素处理 |
| GPU 原语 | `SlicePerChunk`、`StepPerSlice`、`sliceSize` | Simple 模板的每块 slice 数、每 slice 协议 step 数、本片调用的 T 元素数 |
| Proxy 预算 | `stepSize`、`chunkSize`、`chunkEffectiveSize` | 在 `computeColl` 中全以字节计，依次为物理槽容量、Host 计划块容量、扣除标记开销后的有效载荷 |
| NET 调用 | `sub->nbytes`、`sizesFifo[slot]` | collective 的 `nbytes` 为一片物理容量上限，Send/Recv 的为该 channel 工作总字节。发送代理用 `sizesFifo` 取得实际发多少字节 |
| IB 后端 | `req->send.size`、`comm->nqps`、`send.offset` | 本次 NET 请求的字节数、同一连接的 QP 数、同一请求已分到前面 QP 的字节偏移 |

Host 的工作量预算如下，`chunkSize` 使用 Tree/CollNet 在 `computeColl` 中可能调整后的值。Proxy 模型里的算法传递次数按该连接方向理解。

```text
stepSizeBytes = buffSizes[protocol] / 8
chunkSizeBytes = stepSizeBytes * chunkSteps         # 然后应用算法分支的尺寸调整
effectiveBytes = chunkSizeBytes                    # Simple
                 chunkSizeBytes / 2                # LL
                 (chunkSizeBytes / 16) * 15        # LL128，整数除法

nLoops = ceil(info.nBytes / (C * nchunksPerLoop * effectiveBytes))
proxyOp.nsteps = nstepsPerLoop * nLoops * chunkSteps
proxyOp.nbytes = stepSizeBytes * sliceSteps
```

例如 `chunkSteps=4, sliceSteps=2` 表示每块有两次 slice 推进，每次增加两个 step。一次网络请求可以覆盖一个 slice 的数据。内置 IB 还可对该请求按 `ceil(ceil(size/nqps)/128)*128` 分配每个 QP 的跨度，尾 QP 用剩余字节截断。这里的 128 B 对齐是后端的请求拆分，与前面协议的 LL128 行格式属于不同的位置，均独立于 NIC 按 MTU 分包。

源码：[ArgsCheck](../../src/misc/argcheck.cc#L169-L174) · [getLoopInfo 与 computeColl](../../src/enqueue.cc#L1348-L1657) · [chunk/slice 常量](../../src/include/collectives.h#L229-L279) · [IB 按 QP 切请求](../../src/transport/net_ib.cc#L2986-L3035)。

## 6. Ring、Tree、CollNet 实际怎样切

| Collective | 可用算法和协议 | 每 channel 一轮的块数 | 每启用方向的算法传递次数 | 每块 step / 每 slice step |
| --- | --- | ---: | ---: | --- |
| AllReduce | Ring + Simple / LL / LL128 | P | 2(P−1) | Simple 4 / 2，LL 与 LL128 为 1 / 1 |
| AllGather、ReduceScatter | Ring + Simple / LL / LL128 | P，分别来自 P 个用户段 | P−1 | Simple 4 / 2，LL 与 LL128 为 1 / 1 |
| Broadcast、Reduce | Ring 的单向链 + Simple / LL / LL128 | 1 | 1 | 1 / 1 |
| AllReduce | Tree + Simple / LL / LL128 | 1 | 每条有效方向 1 | 1 / 1 |
| AllReduce | CollNet + Simple | `nHeads` | 每条有效出口方向 1 | 1 / 1 |

表中是这个版本的实现组合。实际调用按拓扑和调优模型启用子集。Tree 和 CollNet 的上行与下行使用不同的 connector 方向。表中的 1 是单方向对一个块的预算，整棵树的传递深度可以超过 1。对小消息，`getAlgoInfo` 还可以减少使用的 channel 和线程。

源码：[组合筛选](../../src/graph/tuning.cc#L565-L591) · [协议和算法开关](../../src/graph/tuning.cc#L648-L708) · [loop 预算](../../src/enqueue.cc#L1348-L1361) · [方向与连接选择](../../src/proxy.cc#L1109-L1163)。

### 6.1 Ring AllReduce，先算地址，再选本次原语搬哪块

![Ring AllReduce 同一轮的 Simple 与 LL 地址排列](proxy-data-diagrams/ring-layout.svg)

`ring.prev/next` 给出该 channel 的收发邻居。`ring.index` 是当前 rank 按环顺序从用户 rank 0 走到自己的距离。算法的块号按这个 index 旋转。图里设环顺序为 0→1→2→3→0，逻辑块 C0 在 rank 0 完成归约，随后继续向其他 rank 传播。实际环顺序可以不同。

```text
B = Proto::calcBytePerStep() / sizeof(T) * (Simple ? 4 : 1)
loopSize = C * P * B
gridOffset = 0, loopSize, 2*loopSize, ... < N
R = N - gridOffset

Simple: r = roundUp(min(B, ceil(R/(C*P))), (nthreads-32)*8/sizeof(T))
LL:     g = nthreads*(8/sizeof(T))
LL128:  g = nthreads*(60/sizeof(T))/2     # 先执行括号内整数除法
LL/LL128: r = min(B, ceil(R/(C*P*g))*g)

Simple offset = gridOffset + (bid*P + chunk)*r
LL/LL128 offset = gridOffset + (chunk*C + bid)*r
nelem = min(r, N-offset)
```

Simple 一次把同一 channel 的 P 块连续放在张量中。LL/LL128 先按 chunk 号排，再在每个 chunk 号下交错各 channel。`r` 决定本轮两个地址之间的距离，`nelem` 决定实际搬几个元素。Ring AR 的 LL 分支现场算 `r`，`work->lastChunkSize` 在这里未被读取。

对 rank 0，以一个 channel 的本轮块序号为例，GPU 的原语顺序如下。首调用只有发送，末调用只有接收。

| 调用 | 收到 | 当前 GPU 做什么 | 发出 |
| --- | --- | --- | --- |
| 0 | 无 | 读本地 C3 | 本地 C3 |
| 1 | C2 部分和 | 加本地 C2 | C2 部分和 |
| 2 | C1 部分和 | 加本地 C1 | C1 部分和 |
| 3 | C0 部分和 | 加本地 C0，把最终值写 `recvbuff` | 完整 C0 |
| 4 | 完整 C3 | 写 `recvbuff` | 完整 C3 |
| 5 | 完整 C2 | 写 `recvbuff` | 完整 C2 |
| 6 | 完整 C1 | 写 `recvbuff` | 无 |

![Ring 中 C0 的归约与分发](proxy-data-diagrams/ring-chunk.svg)

只跟 C0 看，rank 1 发自己的 C0，rank 2 加自己的贡献，rank 3 再加，rank 0 加最后一份并写结果。完整 C0 再经过 rank 1、2、3。前 3 跳归约，后 3 跳分发。每跳把相同地址的 chunk 带到下一 rank，处理的是不同 rank 的输入数据。

源码：[ring index 的建立](../../src/init.cc#L803-L841) · [Ring AR 主循环](../../src/collectives/device/all_reduce.h#L132-L332)。

### 6.2 Ring AllGather、ReduceScatter、Broadcast 和 Reduce

| Collective | `N` 指什么 | 外层跨度 | 当前 channel 的地址和数据动作 |
| --- | --- | --- | --- |
| AllGather | 一个 rank 的输入段字节数 | `C*B` | `chunkOffset=gridOffset+bid*r`。从本地段读 `chunkOffset`，其他 rank 的段保存在 `rankDest*N+chunkOffset`，可以边保存边转发。纯复制 |
| ReduceScatter | 每个 rank 最终接收的段长，单位 T 元素 | `C*B` | `chunkOffset=gridOffset+bid*r`。归约输入从 `rankDest*N+chunkOffset` 取，最终只把本 rank 的完整段写到 `recvbuff+chunkOffset` |
| Broadcast | root 要广播的字节数 | `C*B` | `offset=gridOffset+bid*r`。root 向后继发送，下游保存转发，root 前驱只接收 |
| Reduce | 每个 rank 要归约的元素数 | `C*B` | 同一 offset 由 root 后继发起，中间逐跳合并，root 完成归约并写输出 |

本表的 `B = Proto::calcBytePerStep()/sizeof(T) * chunkSteps`。Simple 以 `C` 重算并对齐尾块 `r`。LL 在尾轮读取 `work->lastChunkSize`。LL128 按 `nthreads * (60/sizeof(T))` 对齐有效元素，AG/RS 再把这一粒度除以 2。AG/RS 每个用户段内独立切 channel，在设备端求 `r` 时用 C。主机以所有 P 个段计算 `nBytes`，预算式分母也含 P，因此对齐到同一个外层轮数。

固定公开 count 为 8、datatype 为 float、P 为 4。AllGather 在每个 rank 接收 4 个 32 B 段，设备的 N 为 32。ReduceScatter 从包含 32 个 float 的输入读取，设备的 N 为 8，输出只有 8 个 float。两者的 Host `nBytes` 同为 128 B。

源码：[AllGather](../../src/collectives/device/all_gather.h#L101-L258) · [ReduceScatter](../../src/collectives/device/reduce_scatter.h#L94-L232) · [Broadcast](../../src/collectives/device/broadcast.h#L81-L213) · [Reduce](../../src/collectives/device/reduce.h#L90-L269)。

### 6.3 Tree AllReduce，上行与下行各处理同一个地址块

![同一个 Tree chunk 怎样上行归约、下行分发](proxy-data-diagrams/tree.svg)

同一 channel 在各 rank 处理相同的张量地址区间。基准块长为 `B` 时，`loopSize=C*B`，当前块地址为 `gridOffset+bid*B`，没有 P 个块的环内旋转。`tree.up` 是父节点，`tree.down[]` 是孩子，`-1` 表示该邻居不存在，`tree.depth` 参与 Host 对 Simple 块长的缩减。若整个张量小于基准 `loopSize`，设备先用原块长固定循环步幅，再按协议对小消息重新对齐本轮块长。此时地址式里的 B 应换成调整后的块长。

| 协议 / 实现 | B 从哪里来 | 数据与线程组 |
| --- | --- | --- |
| Simple | Host 按树深度和消息大小缩减其字节版 `chunkSize`，元素数写入 `work->lastChunkSize` | 常规走 `runTreeSplit`。CUDA Runtime 11.2 ≤ 版本 < 11.4 且目标架构 SM80 或更高时，编译为 `runTreeUpDown` |
| LL | 设备按 LL payload step 换算成元素数 | `runTreeSplit` |
| LL128 | Host 依据节点数、每节点 rank 数调整块长后，扣除标记并转成元素数写入 `lastChunkSize` | `runTreeSplit` |

`runTreeSplit` 的非根 rank 将线程拆成两组，`nthreadsSplit` 以前做上行，剩余做下行，前一块的下行可以与后续块的上行重叠。根用合并原语接收孩子结果、加本地输入、写本地输出并发给孩子。`runTreeUpDown` 则先走完上行循环再走下行循环。Simple 小消息 grain 为 `(nthreads-2*32)*8*(8/sizeof(T))` 个元素。Split 的 LL 使用 `nthreads*(8/sizeof(T))`，LL128 使用 `nthreads*(60/sizeof(T))/8`。只有在这棵树实际选择到 NET 的边上，才由普通 NET Proxy 推进网络。

源码：[Host Tree 尺寸选择](../../src/enqueue.cc#L1567-L1618) · [TreeUpDown](../../src/collectives/device/all_reduce.h#L416-L607) · [TreeSplit](../../src/collectives/device/all_reduce.h#L696-L907) · [协议入口](../../src/collectives/device/all_reduce.h#L936-L957)。

### 6.4 CollNet AllReduce，每个 head 负责一个块

![CollNet 机内分发、插件归约与结果回填](proxy-data-diagrams/collnet.svg)

`nHeads` 表示该 channel 的 CollNet 布局里，每节点有几个负责出口的 rank。`headRank` 是当前 GPU 在 head 列表中的序号，普通非 head GPU 的值为 `-1`。`up[]` 指向其他本机 head，`down[]` 是当前 head 收集或回送数据的本机 GPU。`out=comm->nRanks` 表示用于集合网络的一条虚拟 peer，实际参与者的 rank 编号只到 `comm->nRanks-1`。`shift` 调整 Scatter 使用的 peer 遍历顺序，块的逻辑归属仍按 head 索引计算。

```text
B = work->lastChunkSize                      # T 元素数
H = collTree.nHeads
loopSize = C * H * B
channelStart = gridOffset + bid*H*B
headOffset   = channelStart + headRank*B
```

1. 同一节点的每个 GPU 按 head 把输入切片。Scatter 原语将片段送往相应 head，并跳过自己的 head 段。
2. 每个 head 对 `headOffset` 处的同一地址范围做机内归约。没有本机输入邻居时直接发本地片段。Device 的 Reduce 组发到 `out`，发送 connector 索引为 1。
3. CollNet 接收 Proxy 先在 `reqFifo[group][slot]` 登记结果地址。发送 Proxy 等本地 GPU 数据和结果地址都就绪后，调用 `collNetIallreduce`，传入 payload 元素数、`dtype`、`redOp` 和两端注册句柄。它可把成组 channel 的连续空间拼为一次插件调用。
4. 插件产生同一 head 片段的跨节点结果。代理处理完成和所需可见性，GPU 的 Broadcast 组从 `out` 的接收 connector 0 取结果，同时向下送。Gather 组收齐各 head 的结果，按原全局偏移拼入 GPU 输出。

例如 C=2、H=2 时，一轮逻辑上有四块，channel 0 负责 `[0,B)` 和 `[B,2B)`，channel 1 负责 `[2B,3B)` 和 `[3B,4B)`。每个节点里的 head 1 在 channel 0 都负责第二块。源码中的四组线程分别用于 Scatter、Reduce、Broadcast 和 Gather，各节点 head 是否能直接访问本机用户地址由实际连接和 `regUsed` 决定。

源码：[topo 生成 head 和 out](../../src/graph/connect.cc#L724-L771) · [GPU CollNet](../../src/collectives/device/all_reduce.h#L1080-L1360) · [代理发送](../../src/transport/coll_net.cc#L1931-L2074) · [代理接收](../../src/transport/coll_net.cc#L2318-L2410)。

## 7. 用一组数字从用户地址手算到网络请求

条件固定为非 ARM 默认 Simple 缓冲、Ring AllReduce、4 rank、2 channel、`T=float`、`nthreads=288`，每个 rank 输入 `N=4,197,804 float`。假设跟踪的边走专用 NET，每条跟踪连接的历史进度都从 0 开始。实际运行时调优可以为相同消息选择别的组合。

| 量 | 源码计算 | 结果 |
| --- | --- | --- |
| 一物理 step | 4 MiB / 8 | 512 KiB = 131,072 float |
| 基准块 B | 4 step | 2 MiB = 524,288 float |
| Simple 对齐粒度 | (288−32)×8/4 | 512 float |
| 外层步幅 | 2×4×524,288 | 4,194,304 float |
| 第 0 轮 | `gridOffset=0`，`r=B` | 每 channel 4 个满 chunk，每个满 chunk 是两个 1 MiB slice |
| 第 1 轮 | 剩余 3,500 float，`ceil(3500/8)=438` 后对齐 | `r=512 float`，前 6 块满，第 7 块 428 float，第 8 块为空 |
| 每方向 Proxy 预算 | 2 轮 × 6 次传递 × 4 step | 48 个 FIFO step，共 24 次 slice 推进 |

**跟一条边。** 第 0 轮 channel 逻辑分块 0 的 C0 是用户地址 `sendbuff[0:524288]`。按示例环顺序，这是 rank 1 的首发块。发送 GPU 先将 `[0:262144]` 写入第一个协议 slice，`sizesFifo[0]=1,048,576`，发布 `tail=2`。发端 Proxy 在数据就绪后调用 Isend。第二个 slice 对应用户区间 `[262144:524288]`，从物理槽 2 起，发布 `tail=4`。两次请求的物理槽起点分别为 0 和 2。

接收 rank 2 从自己的两个 slice 读取 rank 1 的贡献，同时从自己的 `sendbuff` 读同样的逻辑地址并相加，再写下一条发送连接的协议缓冲。这个融合操作同时推进前驱接收方向的 step 和后继发送方向的 step，两者属于不同 connector。假设这个请求走 4 个 IB QP，第一个 1 MiB 请求按后端公式分别由四个 QP 搬 256 KiB。这仍是一个 NET 请求。

**跟尾块。** 第 1 轮的第 7 个块是 `bid=1, chunk=2`，起点 `4,194,304+6×512=4,197,376`，有效数据为 428 float。Simple 设备的 `genericOp` 先算

```text
sliceSize = max(ceil(nelem/(16*SlicePerChunk))*16, stepSize*StepPerSlice/32)
          = max(224, 8192) = 8192 float
```

再按剩余元素截断，实际两片是 428 和 0 float，分别登记 1,712 B 与 0 B，各推进 2 step。第 8 块起点超出 N，两个 slice 都为 0，并保持该轮双方进度匹配。如果整个 collective 的输入数是 0，`gridOffset<N` 从一开始就不成立，Host 的 Proxy 预算也为 0，行为和有尾空片不同。

若为同一输入大小和 C、P 分别代入默认协议容量，LL 每步有效 32 KiB、Host 得到 65 轮 / 每方向 390 step。LL128 每步有效 576,000 B、Host 得到 4 轮 / 每方向 24 step。此处只比较固定组合的预算。两种低延迟协议在网络上还有行 flag 和分组补齐，因此需要分别看每条实际请求的 `sizesFifo`。

源码：[Ring AR 块与地址](../../src/collectives/device/all_reduce.h#L168-L250) · [Simple genericOp](../../src/collectives/device/prims_simple.h#L577-L698) · [发送实际长度](../../src/transport/net.cc#L2553-L2649)。

## 8. Send/Recv 的切法与 collective 有什么区别

`ncclGroupEnd` 的 P2P 调度按 peer 取待发送和接收任务，先用 `getP2pChunkSize` 求如何分给各 channel，再为每个 channel 的一段生成 `ncclWorkElemP2p`。第一个层次的 `sendChunkSize/recvChunkSize` 是字节，逻辑起点用 `sendOffset/recvOffset` 递增。此处 `stepSize = buffSizes[SIMPLE]/8`，初始以 per-peer channel 下限分摊。每段过大时在上限内倍增估算 channel 数，最后按物理 step 字节数对齐。

分给一个 channel 的 `info->count` 是该段字节数。`ncclProxyComputeP2p` 用 `buffSizes[SIMPLE]/8/4` 作设备微块初值。经 Proxy 的连接在小段时可按阈值再除以 4 或 2，`NCCL_CHUNK_SIZE` 也可覆盖这个值。GPU `runSend/runRecv` 在这段内部按设备 `chunkSize` 循环，每次以 `ProtoSimple<1,1>` 推进。普通 NET 代理使用 `max(1,ceil(nbytes/chunkSize))` 计算该 channel、该方向的步数。该方向的零字节 Send/Recv 仍走一次设备 do-while 以及一次步进；无此收发任务在调度里用不同的状态表示。同 rank 匹配走本地复制。

源码：[每 channel 分段大小](../../src/group.cc#L510-L526) · [peer 分发](../../src/group.cc#L1017-L1216) · [P2P Proxy 切分](../../src/proxy.cc#L1233-L1341) · [GPU P2P](../../src/collectives/device/sendrecv.h#L69-L190)。
