# NCCL 2.12.12 的 Host Proxy、GPU 数据切分与传输

如果 GPU 要把一段数据发到另一台机器，**GPU kernel 先把这段数据写入协议缓冲，发送 Proxy 检查它何时可发，网络后端驱动 NIC 传输，接收 GPU 再从自己的协议缓冲读取。** 对 Ring 和 Tree，沿路径发生的归约和转发由 GPU 原语完成。CollNet 的跨节点归约由集合网络插件完成。

本页以指定分析分支的 `1afcc022ccfec3a65884f429401d34b3927d2a8a` 为源码定位点。NET 时序以本版内置 IB 后端为例。想先看数据怎么切，可以从第 5 节读起。第 5 节先用一张字段交接图说明 GPU 怎样拿到任务。第 6 节用同一份输入画出各算法和协议的数据长条，把首轮、末轮、每个块及切片或协议布局标在数据本身上。每组数据图后都有对应的源码流程图。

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
| 发送端 | GPU 的 `RoleWaitSend` | 发送 Proxy | `head` 表示已有多少旧发送空间可以复用。GPU 等 `head+8 >= step+StepPerSlice` |
| 发送端 | 发送 Proxy | GPU 的 `RoleWaitSend` | `sizesFifo[slot]` 给本次请求的字节数，可能是 0。它在 GPU 搬数据前写入，所以 Proxy 还要等 Simple 的 tail。值 `-1` 表示待发布。请求成功接受后 Proxy 将它清回 `-1` |
| 发送端 | 发送 Proxy | GPU 的 `RolePostSend` | `tail` 表示 GPU 生产到的绝对 step。GPU 走搬运、屏障和必要的 system fence 后，由 Post 角色发布 |
| 接收端 | GPU 的 `RoleWaitRecv` | 接收 Proxy | `tail` 表示多少数据已发布给 GPU。Simple 等 `tail >= step+StepPerSlice` |
| 接收端 | 接收 Proxy | GPU 的 `RolePostRecv` | `head` 表示 GPU 已完成消费的绝对进度，可推进接收缓冲回收 |

每次运行任务，Proxy 以 `base=ROUNDUP(resources->step, chunkSteps)` 对齐连接的历史进度。GPU Simple 原语用相同的 chunk 步宽对 `conn->step` 向上对齐。对普通数据槽，物理地址为 `buffer + (base+relativeStep)%8 * stepSizeBytes`。共享模式在数据槽下标处取 `offsFifo`，再用偏移定位共享池。`step` 是连接的累计进度，`slot` 是循环数组下标。发送请求数组用绝对 step 取模，接收的成组请求数组用组首项的相对 step 取模。把这两个下标混用会读错 request。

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

## 5. 按源码顺序看谁算地址，谁拿长度去发

![Host 工作项字段、设备取队列与内联路径](proxy-data-diagrams/host-work-to-device.svg)

**Host 先提交任务描述，GPU 读到描述后再访问原来的输入缓冲。** 以 Ring AllReduce + Simple 为例，`ncclAllReduce` 把应用传入的指针和元素数放进 `ncclInfo`。`computeColl` 把指针与元素数写进设备工作项 `ncclWorkElem`，也写入为本操作选好的通道数、线程数对应的 `header.nWarps`，以及用于分派算法和协议的 `header.funcIndex`。本例中的 `sendbuff` 已指向应用准备的 GPU 数据，工作项携带的是这个地址。

`ncclEnqueueCollKernel` 为每个逻辑编号 `bid` 选实际 `channelId`，把工作项写到对应的 `workFifo`。设备上 `ncclKernel` 用 `blockIdx.x` 选通道，经 `workFifoDev` 把工作项读进共享内存 `ncclShmem.work`。通道 0 的首个工作项满足内联条件时，设备可从 kernel 参数 `first` 读到它。两条路径最终都按 `funcIndex` 分派，`RunWork` 再把一个设备工作项作为 `args` 送给相应的算法实现。

本次选中的通道与通信器是两份来源。设备算法从 `args->nChannels` 和 `args->bid` 读本次操作的分块信息，从初始化已经准备好的 `ncclShmem.comm` 和当前通道读取 `nRanks`、协议缓冲容量及邻居等信息。对普通 NET 连接，Host 还按实际 `channelId` 单独发布代理任务，代理的 `nsteps` 和随后的 GPU 读地址各有自己的来源。

源码：[Host 组装工作项](../../src/enqueue.cc#L1501-L1534) · [准备内联首项](../../src/enqueue.cc#L1923-L1958) · [通道号和任务入队](../../src/enqueue.cc#L2978-L3069) · [GPU 工作项取出和分派](../../src/collectives/device/common.h#L528-L628) · [GPU 算法接收 work 元素](../../src/collectives/device/common.h#L284-L306) · [初始化设备通道和通信器](../../src/init.cc#L633-L663)。

![从 Host 算计划、GPU 算地址到 Proxy 读协议状态的实际执行流程](proxy-data-diagrams/split-levels.svg)

图中先看 Host，接着分别看 GPU 与代理两条路径。普通提交时，应用线程调用 `ArgsCheck` 计算 `info->nBytes`，再经 `ncclSetupCollKernel` 调用 `computeColl`。这一阶段把用户缓冲和计数填到 `work`，给 Proxy 填 `nsteps`、`chunkSteps`、`sliceSteps` 等进度参数。GPU 的用户地址是在 kernel 内用工作项和算法计算的。

Host 提交时为每个逻辑分块选一个真实通道。`ncclEnqueueCollKernel` 用 `channelId` 找连接，按传输类型保存代理任务，并把带 `bid` 的设备任务入队。`ncclEnqueueHostSetup` 先通过 `ncclProxyStart` 发布代理任务，应用线程接着调用 `ncclLaunchKernel`。设备端和代理端各按自己的进度执行，跨机发送在协议缓冲、字节数和就绪标记处交接。

源码：[API 入口和普通调用顺序](../../src/enqueue.cc#L3748-L3827) · [Host 生成两份参数](../../src/enqueue.cc#L1909-L1925) · [Host 选通道及发布](../../src/enqueue.cc#L2978-L3166) · [GPU 选择工作项和分派](../../src/collectives/device/common.h#L528-L628)。

下面七个组合都用**每个 rank 输入 4,197,804 个 `float`，也就是 16,791,216 字节**。4 个 rank 分布在 2 个节点，每节点 2 个 rank。每次操作选 2 个 channel（通道）。都用本版非 ARM 平台默认的协议缓冲尺寸。Ring 例中 Simple、LL、LL128 分别固定为 288、512、640 个设备线程，用于算对齐。Tree 用本例拓扑算得的深度 2。CollNet 假设机内选了 2 个 head，也就是负责对外做集合通信的 GPU。各组合单独算，启用哪个组合仍由实际拓扑、调优和后端支持决定。

图中的 **`[0, 8,192)` 表示从第 0 个元素开始，取 8,192 个元素**。第 8,192 个元素留给下一个区间。图从首轮的第一个块继续追踪到网络，再标出末轮怎样截短。普通 NET 的图只跟踪使用网络传输的一条连接，假定开始时 `base=0`，便于看清槽位。

| 看图时要找什么 | 源码变量 | 用一句话理解 |
| --- | --- | --- |
| 用户交给 GPU 的原始数据 | `sendbuff`、`work->count` | 指向输入张量的起始地址，和从这个地址算起有多少元素。本例元素类型为 float，每个 4 字节 |
| Host 用来规划多少通信工作 | `info->nBytes`、`algorithm`、`protocol` | 本例是 16,791,216 字节。算法决定谁和谁交换以及每轮有几块，协议决定每块怎样放进连接缓冲 |
| 要跨多少个 rank、用多少个通道 | `nRanks`、`nChannels` | 本例分别为 4 和 2。Ring AllReduce 用 rank 数给每通道分块，Tree AllReduce 每通道只有一个地址块 |
| 本次切分的通道编号与真实连接表位置 | `work->bid`、`proxyOp->channelId` | `bid` 取 0 或 1，决定读张量哪一段。`channelId` 选 communicator 的实际通道，决定使用哪组邻居及连接 |
| 一轮从哪里开始，能覆盖多少数据 | `gridOffset`、`loopSize` | 两个变量都以元素计。`gridOffset` 第一轮是 0，每过一轮加一次 `loopSize`。直到轮起点超过数据末尾 |
| 一轮内哪一个块 | `nchunksPerLoop`、`chunk`、`headRank` | 第一项是**每通道**一轮有几个块。Ring 用 `chunk` 选环内逻辑块。CollNet 用 `headRank` 选本节点哪个 head 的地址段 |
| 读哪一块，读几个元素 | `chunkSize`、`realChunkSize`、`offset`、`nelem` | 设备的 `chunkSize` 是基准块长。Ring 的 `realChunkSize` 是这一轮为了排地址实际采用的块长，尾轮可重新对齐。`offset` 是这一个块的起点，`nelem` 是该块还有多少有效元素，超过输入末尾的部分会截掉 |
| Simple 的一个块搬几次 | `SlicePerChunk`、`StepPerSlice`、`sliceSize` | 每块有几片、每片使连接进度加几步、当前片实际搬几个元素。尾片可能只有几十个元素，也可能为空 |
| LL 或 LL128 需要向网络发多少字节 | `EltPerLine`、`DataEltPerSlice`、`WireWordPerSlice` | LL 按行放数据和标记，`EltPerLine` 是一行能装几个用户元素。LL128 按 warp 分组，`DataEltPerSlice` 是每组能装几个用户元素，`WireWordPerSlice` 是该组在缓冲中占几个 64 位字 |
| 一片写进哪个槽 | `step`、`base`、`buffSlot`、`offsFifo` | `step` 是连接累计的进度。代理用 `base` 记本任务在这条连接上的起始进度，`buffSlot` 对 8 取余得到数组下标。共享缓冲再读 `offsFifo` 定位共享区的字节地址 |
| Proxy 要推进多少，以及一次发多少 | `proxyOp->nsteps`、`sizesFifo[buffSlot]` | 前者是整个任务在一条连接方向上的累计进度预算。后者是 GPU 给本次发送登记的字节数，协议标记和补齐空间按协议计入 |
| IB 后端怎样再分一次 | `req->send.size`、`comm->nqps`、`req->send.offset` | NET 请求的总字节数、该 IB 连接使用的队列对（QP）数、当前 QP 从请求的哪个字节开始搬 |

| 在实际代码里跟哪个值 | 在哪里产生 | 交给下一步后做什么 |
| --- | --- | --- |
| `work->count` → `args->count` | Host `computeColl` 从 `info->count` 复制到设备工作项 | `args` 是 GPU 接到的工作项。Ring AllReduce 用这个值判断是否还有下一轮，也用它截断末块 |
| `work->bid` 和 `proxyOp->channelId` | Host `ncclEnqueueCollKernel` 为每次逻辑分块选真实通道 | GPU 用 `bid` 决定张量哪一段，代理按 `channelId` 找本次使用的连接 |
| `work->lastChunkSize` → 设备的 `chunkSize` | Host `computeColl` 在 Tree Simple、Tree LL128 和 CollNet Simple 分支把调整后的块长换成元素数 | 这三个分支直接用它决定设备上相邻块的基准间距。Ring AllReduce 和 Tree LL 用各自的协议规则另算设备块长 |
| 算法局部变量 `offset`、`nelem` | GPU 的 Ring、Tree、CollNet 循环为本次原语算出 | 以 Ring 的首个 `prims.send(offset, nelem)` 为例，原语以第一个参数选用户张量的读位置，以第二个参数算要搬几个有效元素 |
| GPU 局部 `step` 与代理的 `sub->base + sub->transmitted` | GPU 用连接的历史 `conn->step` 开始，代理从自己的连接资源和提交进度计算 | 普通 NET 发送双方各自对 8 取余找到同一槽。`nelem` 决定装多少数据，连接进度决定放在哪个槽 |
| `sizesFifo[buffSlot]` 与 `tail` 或行标记 | GPU 原语在搬运前登记长度，执行写入后使协议就绪 | 代理把长度作为提交字节数，同时按协议检查数据是否已经写好。Simple 中只看见长度时还要继续等 `tail` |
| `proxyOp->nsteps` → `sub->nsteps` | Host 提前算总进度预算，Proxy 将任务转为连接子项时拿到 | 发送提交被接受后推进 `transmitted`。网络完成后推进 `done`，达到该子项的预算才算结束 |

**三个叫法容易混在一起。**

- 在 Host 的 `computeColl` 里，`stepSize` 和 `chunkSize` 以**字节**计。先用 `buffSizes[protocol] ÷ 8` 算一物理槽容量，再乘 `chunkSteps`。Tree、CollNet 的对应分支还可能缩减 Host 块尺寸。LL 和 LL128 再从计划块里扣标记开销，得到 `chunkEffectiveSize`。GPU 地址计算的 `chunkSize` 则以 **float 元素**计。
- `gridOffset` 是当前轮在输入张量的起点。各算法算出块的 `offset` 后，Simple 原语内部还有一个同名的局部 `offset`，从 0 开始累计本块已经搬过的元素数。找用户地址时，两个层级的偏移都要看。
- `nstepsPerLoop` 是算法层一轮经过同一连接方向的块传递次数。`chunkSteps` 是一次块传递占用的连接进度量。`nLoops` 是 Host 算出的张量轮数。三项相乘才是 `proxyOp->nsteps`。实际请求的字节数由发送时的 `sizesFifo` 给出。

源码：[输入单位转换](../../src/misc/argcheck.cc#L169-L174) · [算法轮预算](../../src/enqueue.cc#L1348-L1361) · [Host 尺寸和进度计算](../../src/enqueue.cc#L1547-L1657) · [Simple 原语分片](../../src/collectives/device/prims_simple.h#L577-L698)。

## 6. 同一份数据依次用七种组合切

每组先看**数据长条**。第一段图显示 `loopSize` 怎样划轮，第二段显示 `bid` 和块号怎样分首轮地址，第三段用橙色标出末轮中一个实际缩短的块。长条下标按输入张量的 float 元素编号。放大某个块后，斜线部分表示超出输入末尾的位置。

随后再看**源码处理流程**。它解释 Host 怎样提交参数、GPU 怎样计算那些边界，以及协议怎样根据有效数据的长度填缓冲、登记发送字节数。

| AllReduce 组合 | 首轮通道 0 的第一块有效元素数 | 一轮覆盖输入元素数 | 输入轮数 | 每条有效代理连接方向的总 step |
| --- | ---: | ---: | ---: | ---: |
| Ring + Simple | 524,288 | 4,194,304 | 2 | 48 |
| Ring + LL | 8,192 | 65,536 | 65 | 390 |
| Ring + LL128 | 144,000 | 1,152,000 | 4 | 24 |
| Tree + Simple | 131,072 | 262,144 | 17 | 17 |
| Tree + LL | 8,192 | 16,384 | 257 | 257 |
| Tree + LL128 | 18,000 | 36,000 | 117 | 117 |
| CollNet + Simple | 32,768 | 131,072 | 33 | 33 |

表里的“通道 0”是图中的通道逻辑编号 `bid=0`。这版源码只有 AllReduce 可选 Tree 或 CollNet，CollNet 数据面只支持 Simple。表中均为源码计算示例。

源码：[算法与协议支持组合](../../src/graph/tuning.cc#L546-L591) · [方向与连接选择](../../src/proxy.cc#L1109-L1163)。

### 6.1 Ring + Simple，一个块再切两个 slice

![Ring Simple 的首轮八块、首块两片与尾块有效区间](proxy-data-diagrams/data-ring-simple.svg)

![Ring Simple 同一输入从每轮、各通道数据区间、两个 slice 到 Proxy 请求](proxy-data-diagrams/cut-ring-simple.svg)

**读第一轮。** 4 个 rank 让每个通道排 4 个环内块。通道逻辑编号 0 先取前四块，通道逻辑编号 1 取后四块。以通道逻辑编号 1、环内块号 2 为例，首轮块起点是 `(1 × 4 + 2) × 524,288 = 3,145,728`。

**读第二轮。** `gridOffset` 按第一轮基准跨度移到 4,194,304，剩 3,500 个元素。均分给 8 个块后向上取整得 438，再按 512 个元素对齐，`realChunkSize` 变成 512。这里的 512 来自 `(nthreads - 32) × 8 ÷ 每元素字节数`，其中 32 是一个 warp 的线程数。第二轮的第七块是 `bid=1, chunk=2`，起点为 4,197,376，实际还剩 428 个元素。两个 Simple slice 分别登记 1,712 和 0 字节，各推进 2 step。第八块起点已经超出输入，两片的有效数据都为 0，同样按两片推进。整个 collective 的 `count=0` 时，外层从一开始就没有任何一轮。

![跟源码计算第二轮首发块并追踪 428 个元素怎样到发送 Proxy](proxy-data-diagrams/ring-simple-tail-flow.svg)

这张尾块图取 rank 3 的发送路径。选它是因为本例 `runRing` 在每轮就用 `modRanks(ringIx + nranks - 1)` 计算首发块号，rank 3 算出的正是环内块号 2。处理到第二轮之前，这个方向已推进 24 step。对 8 取余后，第二轮的首个 slice 又落在槽 0。GPU 在 `waitPeer` 里先检查发送空间，再登记长度。有效数据写完后，`postPeer` 推进 `tail` 使代理可以发。第二片登记长度为 0 后仍按协议走进度，和槽尚未登记时的 -1 有不同含义。

**看 GPU 从哪里读和往哪里写。** `prims.send(offset, nelem)` 进入 `genericOp`。以首轮第一块为例，两片分别读输入张量的 `[0, 262,144)` 和 `[262,144, 524,288)`。若环顺序为 0、1、2、3，rank 1 第一个发送的就是通道内块号 0。张量的下标用于从用户缓冲读取。写进协议缓冲的起点则按连接进度 `step % NCCL_STEPS` 选槽。本例从 step 0 开始，两片分别从槽 0 和槽 2 写入。

![GPU 从用户缓冲读取两个分片，再写到协议缓冲的槽 0 和槽 2](proxy-data-diagrams/device-slices-to-fifo.svg)

每片真正处理的顺序是先由 `waitPeer` 等到发送空间并登记 `sizesFifo`，GPU 再搬数据，最后由 `postPeer` 更新发送连接的 `tail`。第一片写完发布 `tail=2`，第二片写完发布 `tail=4`。接收端使用的是自己的接收连接。普通 NET 的 Simple 接收要等对应的 `tail` 到达所需进度，GPU 才读对应槽，完成后更新接收连接的 `head`。

源码：[GPU 等槽、登记长度和选缓冲](../../src/collectives/device/prims_simple.h#L318-L388) · [处理 slice 并推进连接](../../src/collectives/device/prims_simple.h#L577-L698) · [发送端加载 head 和 tail](../../src/collectives/device/prims_simple.h#L1104-L1127) · [接收端使用的 head 和 tail](../../src/collectives/device/prims_simple.h#L1007-L1039)。

**读第一片到网络。** 首轮第一块中的前 262,144 个 float 是第一个 slice，登记到发送连接的 `sizesFifo[0]`。下面以 4 个队列对为例，继续跟同一片数据。后端先将请求字节数除以队列对数并向上取整，然后按 128 字节对齐；最后一个有数据的队列对只取实际剩余字节。

![同一片数据从0号FIFO槽进入内置IB并分给4个队列对](proxy-data-diagrams/ib-request.svg)

每个通道的一轮有 6 次发送和 6 次接收，分别算各方向的进度。图只跟通道逻辑编号 0、环内块号 0。假设环顺序为 rank 0、1、2、3、再回到 rank 0，rank 1 首先拿自己的输入贡献发出，随后三个 rank 依次加本地贡献，最后再把完整结果传回其他 rank。`ring.index` 使不同 rank 按不同块起发，`ring.prev` 和 `ring.next` 给出收发邻居。

![通道0的环内块0怎样沿环归约和分发](proxy-data-diagrams/ring-chunk.svg)

源码：[Ring 轮起点、实际块长及地址](../../src/collectives/device/all_reduce.h#L205-L250) · [选首发块](../../src/collectives/device/all_reduce.h#L271-L284) · [Simple 等槽与登记](../../src/collectives/device/prims_simple.h#L318-L388) · [分片、写入及发布](../../src/collectives/device/prims_simple.h#L577-L698) · [Proxy 找槽、等就绪和提交](../../src/transport/net.cc#L2543-L2648) · [IB 按队列对切分](../../src/transport/net_ib.cc#L2986-L3035)。

### 6.2 Ring + LL，同一块号在通道间交错

![Ring LL 的通道交错地址、协议行和尾块有效区间](proxy-data-diagrams/data-ring-ll.svg)

![Ring LL 从首轮交错地址到行标记和 Proxy 请求](proxy-data-diagrams/cut-ring-ll.svg)

一个 65,536 字节的物理槽只能容纳 32,768 字节有效数据，因为每个 16 字节行要放两个标记。把有效数据容量除以 4，得到首轮每块 8,192 个 float。通道逻辑编号 0 和 1 先分别拿环内块号 0 的两段，再拿环内块号 1 的两段。对同一份输入，这与 Ring Simple 按通道连续排列的顺序不同。

末轮从 4,194,304 开始。Ring LL 用 `nthreads × (8 ÷ 每元素字节数)` 算对齐粒度，本例是 1,024 个元素。末轮 `realChunkSize=1,024`，前三块各搬 1,024 个元素，第四块搬 428 个，后四块为空。Ring AllReduce 设备当场算出这个值。Host 的 LL 分支虽然还会写 `work->lastChunkSize`，此处的 Ring AllReduce 并不读它。

源码：[Ring LL 对齐与地址排列](../../src/collectives/device/all_reduce.h#L168-L250) · [LL 行长度和发送登记](../../src/collectives/device/prims_ll.h#L283-L305) · [LL 原语换算行数](../../src/collectives/device/prims_ll.h#L980)。

### 6.3 Ring + LL128，按 warp 分组填协议缓冲

![Ring LL128 的通道交错地址、协议分组和尾块有效区间](proxy-data-diagrams/data-ring-ll128.svg)

![Ring LL128 从首轮交错地址到 warp 分组、连接进度和 Proxy 请求](proxy-data-diagrams/cut-ring-ll128.svg)

地址排列与 Ring LL 相同，各块有效容量变成 144,000 个 float。第一块分给多个 warp 处理，它们共用本次连接的那个协议 step。图中的 `DataEltPerSlice` 和 `WireWordPerSlice` 只是在描述 warp 的装填单位。首块有 300 组，每组传 2,048 字节，其中包含行末标记。发送 Proxy 看到的是一个 614,400 字节的请求。

末轮从 3,456,000 开始。对齐粒度为 `nthreads × (60 ÷ 每元素字节数) ÷ 2`，本例是 4,800 个元素。实际排块时采用 96,000 个元素，末块只能取 69,804 个。同一个公式里的 `min` 让首轮仍用基准块长 144,000。

![三个 Ring 协议的首轮前四块地址对照](proxy-data-diagrams/ring-layout.svg)

源码：[Ring LL128 对齐与地址排列](../../src/collectives/device/all_reduce.h#L168-L250) · [warp 装填与登记请求字节数](../../src/collectives/device/prims_ll128.h#L961-L1129)。

### 6.4 Tree + Simple，每通道一块，按原地址上行再下行

![Tree Simple 每通道一块与尾轮截断](proxy-data-diagrams/data-tree-simple.svg)

![Tree Simple 从一通道一块到单片与单个连接 step](proxy-data-diagrams/cut-tree-simple.svg)

本例 `tree.depth=2`。Host 从 524,288 字节候选块开始算，消息字节数除以“2 个通道乘候选块字节数”后取整数为 16，正好达到第一层缩减门槛 `tree.depth × 8`。候选块因此保留，除以 4 转成 131,072 个元素，写给设备的 `work->lastChunkSize`。同一个字段在此表示 Tree 的基准块长。这个例子总输入大于一轮跨度，因此未触发设备给极小消息另对齐块长的分支。

对同一个通道，各 rank 按同样的 `offset` 拿输入。上行合并该地址的各 rank 贡献，下行把同一个地址的最终结果传回。用 `tree.up` 找父节点、用 `tree.down[]` 找孩子。有 NET 的树边才交给普通网络 Proxy。根、叶、中间 rank 的操作不同。`runTreeSplit` 中 `nthreadsSplit` 是非根的 GPU 线程块里，上行和下行线程组的分界。源码在特定 CUDA 版本及目标架构上为 Simple 选 `runTreeUpDown`，先跑完整个上行循环，再跑下行循环。

![同一个 Tree 块如何上行归约和下行分发](proxy-data-diagrams/tree.svg)

源码：[树深度](../../src/graph/connect.cc#L512-L598) · [Host 块长缩减](../../src/enqueue.cc#L1567-L1575) · [TreeSplit](../../src/collectives/device/all_reduce.h#L696-L907) · [Simple 设备入口](../../src/collectives/device/all_reduce.h#L936-L957)。

### 6.5 Tree + LL，块容量与 Ring LL 相同，每轮块数不同

![Tree LL 每通道一块、协议行及尾轮截断](proxy-data-diagrams/data-tree-ll.svg)

![Tree LL 从每通道一个地址块到行标记、槽位和网络请求](proxy-data-diagrams/cut-tree-ll.svg)

首轮两个通道分别处理 8,192 个元素。Tree 仍是每通道一块，所以首轮整个张量只覆盖 16,384 个元素。每条有效树边的同一方向，每轮处理一个块。在本例中总共 257 轮，代理每条有效连接方向推进 257 step。

设备使用 LL 每个 step 的有效容量确定块长。最后一轮，通道逻辑编号 0 仍从 4,194,304 开始，实际只有 3,500 个元素。通道逻辑编号 1 的预定起点已越过输入末端。

源码：[TreeSplit 中 LL 基准块长和地址](../../src/collectives/device/all_reduce.h#L696-L799) · [LL 行装填](../../src/collectives/device/prims_ll.h#L980-L1060)。

### 6.6 Tree + LL128，Host 缩减块长，设备仍按 warp 分组

![Tree LL128 设备块长、协议分组和尾轮截断](proxy-data-diagrams/data-tree-ll128.svg)

![Tree LL128 从缩减后的18,000个元素到77,824字节请求](proxy-data-diagrams/cut-tree-ll128.svg)

Host 依据节点数 `nNodes=2` 和每节点 rank 数 `ppn=2` 计算缩减门槛。候选块从 614,400 字节依次减半到 307,200、153,600、76,800。扣行标记后，得到 72,000 字节有效容量，写给 GPU 的 `lastChunkSize` 是 18,000 个元素。它决定各通道在张量里从哪里访问下一块。`stepSize` 在普通 NET 上仍为 614,400 字节物理槽容量。

装填 18,000 个 float 时，要用 38 个 warp 分组。最后一组只用一部分，协议仍按整组登记，所以发送登记是 77,824 字节，落在该 614,400 字节槽内。这里能分别看到 **Host 候选块 76,800 字节、实际用户数据 72,000 字节、发送登记 77,824 字节，以及物理槽容量 614,400 字节**。

源码：[Tree LL128 块长](../../src/enqueue.cc#L1599-L1618) · [设备使用 lastChunkSize](../../src/collectives/device/all_reduce.h#L696-L744) · [LL128 发送字节向上取整](../../src/collectives/device/prims_ll128.h#L1083-L1092)。

### 6.7 CollNet + Simple，每通道按 head 再拆两块

![CollNet Simple 按通道与 head 排列的用户块及尾轮](proxy-data-diagrams/data-collnet-simple.svg)

![CollNet Simple 从通道分片、head分片、设备原语到插件请求](proxy-data-diagrams/cut-collnet-simple.svg)

两个 head 让每个通道排两段。Host 的 `chunkSize` 从 524,288 字节缩成 131,072 字节，设备的 `lastChunkSize` 得到 32,768 个元素。机内 `headRank=0` 处理通道块的前一段，`headRank=1` 处理后一段。通道逻辑编号 1 的首段起点是 65,536。每个节点的对应 head 对同一段地址做机内归约。

设备原语用 `up[]` 找本机其他 head，用 `down[]` 找当前 head 下挂的本机 rank。`shift` 改变机内遍历顺序。`collTree.out` 是连接集合网络插件的虚拟 peer。机内线程组分发分片，head 归约后把本段交给集合网络。发送方向使用该虚拟 peer 的 connector 索引 1，接收方向使用索引 0。

CollNet 接收 Proxy 先在 `reqFifo` 登记返回结果的地址。发送 Proxy 看到 GPU 侧 `sizesFifo` 与 `tail` 就绪后，将同一组的子项按 `args->chunkSize` 排成连续空间，由 `collNetIallreduce` 提交给集合网络插件。一子项在本例预留 131,072 字节，插件可能把多个子项放在一次调用里。节点收到结果后，机内再向 GPU 回送并按原地址拼好输出。

![跨两个节点的同一 head 分片如何经插件归约](proxy-data-diagrams/collnet.svg)

源码：[head 及深度定义](../../src/graph/connect.cc#L689-L771) · [Host 块长缩减](../../src/enqueue.cc#L1576-L1584) · [GPU CollNet 地址与线程组](../../src/collectives/device/all_reduce.h#L1080-L1360) · [代理提交插件请求](../../src/transport/coll_net.cc#L1931-L2074)。

## 7. 同一总数据量，其他集合通信的 count 怎么读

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

## 8. Send/Recv 的切法与 collective 有什么区别

`ncclGroupEnd` 的 P2P 调度按 peer 取待发送和接收任务，先用 `getP2pChunkSize` 求如何分给各 channel，再为每个 channel 的一段生成 `ncclWorkElemP2p`。第一个层次的 `sendChunkSize/recvChunkSize` 是字节，逻辑起点用 `sendOffset/recvOffset` 递增。此处 `stepSize = buffSizes[SIMPLE]/8`，初始以 per-peer channel 下限分摊。每段过大时在上限内倍增估算 channel 数，最后按物理 step 字节数对齐。

分给一个 channel 的 `info->count` 是该段字节数。`ncclProxyComputeP2p` 用 `buffSizes[SIMPLE]/8/4` 作设备微块初值。经 Proxy 的连接在小段时可按阈值再除以 4 或 2，`NCCL_CHUNK_SIZE` 也可覆盖这个值。GPU `runSend/runRecv` 在这段内部按设备 `chunkSize` 循环，每次以 `ProtoSimple<1,1>` 推进。普通 NET 代理使用 `max(1,ceil(nbytes/chunkSize))` 计算该 channel、该方向的步数。该方向的零字节 Send/Recv 仍走一次设备 do-while 以及一次步进；无此收发任务在调度里用不同的状态表示。同 rank 匹配走本地复制。

源码：[每 channel 分段大小](../../src/group.cc#L510-L526) · [peer 分发](../../src/group.cc#L1017-L1216) · [P2P Proxy 切分](../../src/proxy.cc#L1233-L1341) · [GPU P2P](../../src/collectives/device/sendrecv.h#L69-L190)。
