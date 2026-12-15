# NCCL 2.12.12 中的 GDRCopy 与 GPUDirect RDMA

GDRCopy 为**本机 CPU** 建立显存映射，由 CPU 指令读写映射后的显存。GPUDirect RDMA 的网络数据由**网卡**直接从显存读取或向显存写入。在 NCCL 2.12.12 中，GDRCopy 可辅助写工作描述符、发布进度或刷新接收可见性。网卡注册和传输通信数据有独立的调用链。 [GDRCopy 项目说明](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/README.md#L5-L24) · [NVIDIA GPUDirect RDMA 文档](https://docs.nvidia.com/cuda/gpudirect-rdma/)

[1. 版本和术语](#gdr-versions) → [2. 传统映射与发送端实例](#gdr-traditional-flow) → [3. NCCL 使用位置](#gdr-nccl-usage) → [4. DMA-BUF 与兼容性](#gdrcopy-dmabuf) → [5. 接口速查](#gdr-api-reference) → [6. 开关和日志](#gdr-settings)

## 1. 版本和术语

<a name="gdr-versions"></a>

### 1.1 本文用哪些版本读源码

**NCCL 2.12.12、GDRCopy 2.6、CUDA 13.3 是三个不同组件的版本。** 本章第 2、3 节用本仓库的 `nccl-2.12.12-codex` 分支追 NCCL，用 GDRCopy **v2.4** 追传统 `gdrdrv` 实现。NCCL 动态包装层自带的是从 GDRCopy **v2.1** 提取的接口定义，运行时要求 GDRCopy 用户库和 `gdrdrv` 版本均至少为 2.1。v2.4 是本文阅读传统实现的参照版本。 [NCCL 内置接口定义](../../src/include/gdrwrap.h#L358-L426) · [NCCL 版本检查](../../src/include/gdrwrap.h#L590-L613) · [GDRCopy v2.4 源码](https://github.com/NVIDIA/gdrcopy/tree/v2.4)

![GDRCopy 接口与后端的版本图。2.0 和 2.1 已有传统接口，2.4 和 2.5 扩展查询、固定和映射，2.6 加入 DMA-BUF 映射后端，2.7 更新能力检测并扩展复制接口。](visuals/gdr-version-timeline.png)

| 核对过的版本 | 这一阶段的接口和实现 | 本文用它说明什么 |
| --- | --- | --- |
| GDRCopy **2.0 / 2.1** | 已有 `gdr_open()`、`gdr_pin_buffer()`、`gdr_map()`、`gdr_get_info()`、复制、解除映射和版本查询等传统接口 | 确认 NCCL 2.12.12 动态查找的 11 个符号在 2.6 之前就已存在。NCCL 自带的定义取自 2.1 |
| GDRCopy **2.4 / 2.4.1** | 2.4 引入 `gdr_get_info_v2()`，并保留旧 `gdr_get_info` 动态符号。2.4.1 另增持久映射支持 | 用 v2.4 讲 `/dev/gdrdrv`、`ioctl()`、`mmap()` 的传统调用链 |
| GDRCopy **2.5** | 新增 `gdr_pin_buffer_v2()` 和 `gdr_get_attribute()`。v2.5 头文件也已包含 `gdr_map_v2()`、`gdr_get_mapping_type_string()` 和 `GDR_PIN_FLAG_FORCE_PCIE` | 固定、映射和属性查询的扩展接口在 DMA-BUF 映射后端出现之前就已存在 |
| GDRCopy **2.6** | 引入 **DMA-BUF CPU 映射后端**，沿用 `gdr_open()`、`gdr_pin_buffer()`、`gdr_map()` 等公开入口。增加 `GDRCOPY_USE_DMABUF_MMAP` 环境变量和 `GDR_ATTR_USING_DMA_BUF_MMAP` 查询项 | 确认新增的是库内部的后端，以及选择和查询该后端的方式 |
| GDRCopy **2.7** | 明确检查 `CU_DEVICE_ATTRIBUTE_DMA_BUF_MMAP_SUPPORTED`。新增 `gdr_copy_to_mapping_v2()`、`gdr_copy_from_mapping_v2()`、`gdr_copy_fence()` | 第 4.1 节按用户仓库固定的 2.7 提交追 CUDA 调用链，第 5.3 节列新增接口 |
| NCCL **2.27.7-1** | 较新的 NCCL 网络后端可将 DMA-BUF 文件描述符用于网卡内存注册 | 仅用作第 4.2 节的网卡注册对照 |

版本依据来自各版本的头文件和发布记录。 [2.0 头文件](https://github.com/NVIDIA/gdrcopy/blob/v2.0/include/gdrapi.h#L68-L132) · [2.1 头文件](https://github.com/NVIDIA/gdrcopy/blob/v2.1/include/gdrapi.h#L68-L137) · [2.5 头文件](https://github.com/NVIDIA/gdrcopy/blob/v2.5/include/gdrapi.h#L81-L198) · [2.6 头文件](https://github.com/NVIDIA/gdrcopy/blob/v2.6/include/gdrapi.h#L181-L203) · [2.4 至 2.7 发布记录](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/CHANGELOG.md#L7-L92) · [本文核对的 2.7 固定提交](https://github.com/maxiaoxuxu/gdrcopy/tree/0d85ee38d696495592c1d589ab42e021d35cda61)

### 1.2 CPU 映射和网卡直连各解决什么问题

![两条数据路径。上半图是 CPU 通过 GDRCopy 写工作描述符，GPU 从显存读取。下半图是发送网卡从显存读网络数据，接收网卡将数据写入显存。](visuals/gdr-data-paths.png)

| 比较项 | GDRCopy | GPUDirect RDMA（本文简称 GDR） |
| --- | --- | --- |
| 显存访问者 | CPU 使用映射后的 CPU 地址执行读写 | 网卡使用注册后的缓冲区执行直接内存访问 |
| NCCL 2.12.12 中的用途 | `ncclWork`、`head` / `tail`、可选的接收刷新读 | 网络通信的数据缓冲区 |
| 建立路径 | `gdr_pin_buffer` 固定页面，`gdr_map` 返回 CPU 可访问地址 | 内置 InfiniBand 后端声明 `NCCL_PTR_CUDA`，按方向和拓扑确定 `useGdr`，再注册缓冲区 |
| 内核组件 | 传统路径使用 `gdrdrv`，由它调用 NVIDIA 内核的对等内存接口。GDRCopy 2.6 起还提供 [DMA-BUF 映射方式](#gdrcopy-dmabuf) | 这版内置 InfiniBand 后端检查 `nv_peer_mem` 或 `nvidia-peermem` |
| 队列对（QP）与内存区域（MR） | `gdr_mh_t` 标识显存映射资源。建立映射无需创建网络队列对或注册网卡内存区域 | 网络连接管理队列对，网络后端通过 `ncclIbRegMr` 注册或复用内存区域 |

CPU Proxy 负责提交和检查网络请求。网卡启用 GPUDirect RDMA 后可直接访问通信缓冲区。GDRCopy 开关控制本机工作队列、进度字段或可选刷新地址能否走 CPU 映射。比如在同一条发送连接上，CPU 写入的是 `gdcSync` 对应的 8 字节，网卡读取的是 `resources->buffers[p]` 中的数据。内置 InfiniBand 的 `ncclIbAccept` 按自身能力判断和 `NCCL_GDR_FLUSH_DISABLE` 准备刷新队列对及主机内存区域。选择 CPU 读取 `gdcFlush` 只会跳过当次后端刷新调用。 [网卡能力和内存类型](../../src/transport/net_ib.cc#L864-L942) · [拓扑和方向检查](../../src/graph/paths.cc#L1138-L1225) · [网络缓冲区注册](../../src/transport/net_ib.cc#L2616-L2705) · [InfiniBand 刷新资源](../../src/transport/net_ib.cc#L2306-L2326)

<a name="gdr-traditional-flow"></a>

## 2. NCCL 从初始化到释放的调用链

### 2.1 传统路径怎样建立 CPU 映射

![NCCL 2.12.12 和 GDRCopy v2.4 传统后端的四阶段调用。初始化加载库并查询版本，分配和映射返回 CPU 与 GPU 各自的地址，使用结束后依次解除映射、解除固定和释放显存。](visuals/gdr-api-lifecycle.png)

传统路径涉及三层。NCCL 调用 `libgdrapi.so`，这是 GDRCopy 的用户态库。库打开 `/dev/gdrdrv`，这是 Linux 暴露的设备文件。设备文件的控制和映射操作交给 GDRCopy 仓库 `src/gdrdrv/` 下的内核模块处理，模块调用 NVIDIA 内核驱动接口获取显存页面。 [GDRCopy 用户态实现](https://github.com/NVIDIA/gdrcopy/blob/v2.4/src/gdrapi.c) · [GDRCopy 内核模块](https://github.com/NVIDIA/gdrcopy/blob/v2.4/src/gdrdrv/gdrdrv.c#L1338-L1369)

1. **进程初始化。** `ncclInit()` 调用 `initGdrCopy()`。`NCCL_GDRCOPY_ENABLE=1` 时，`ncclGdrInit()` 先调用 `wrap_gdr_symbols()`，由默认动态包装层用 `dlopen("libgdrapi.so", RTLD_NOW)` 和 `dlsym()` 获取第 5.1 节的 11 个符号。`gdr_open()` 打开设备文件，库将文件描述符保存为 `g->fd`。NCCL 查询用户库与 `gdrdrv` 版本，检查通过后把进程级 `gdr_t` 句柄保存到 `ncclGdrCopy`。加载或打开失败、版本低于 2.1 时，调用点依据空句柄使用普通路径。源码也保留 `GDR_DIRECT` 直接链接分支。 [初始化入口](../../src/init.cc#L97-L127) · [动态符号表](../../src/misc/gdrwrap.cc#L272-L335) · [初始化与版本检查](../../src/include/gdrwrap.h#L569-L620)
2. **申请显存并固定页面。** `ncclGdrCudaCalloc()` 通过 `ncclCudaCalloc()` 分配并清零显存，得到原始 GPU 地址 `devMem`，再计算对齐后的 `alignedAddr` 和映射长度 `mapSize`。`gdr_pin_buffer()` 接收这两个值，在 `g->fd` 上执行 `ioctl(GDRDRV_IOC_PIN_BUFFER)`。`gdrdrv` 调用 `nvidia_p2p_get_pages()` 取得页面信息，并返回驱动侧缓冲区标识。GDRCopy 将它放入内部记录，经 `&mh` 把用户态 `gdr_mh_t` 句柄交回 NCCL。 [NCCL 分配与固定](../../src/include/gdrwrap.h#L666-L713) · [GDRCopy 固定接口](https://github.com/NVIDIA/gdrcopy/blob/v2.4/src/gdrapi.c#L215-L249) · [内核页面查询](https://github.com/NVIDIA/gdrcopy/blob/v2.4/src/gdrdrv/gdrdrv.c#L687-L712)
3. **映射并交出两个地址。** `gdr_map()` 根据 `mh` 找到缓冲区标识，把它编码成 `mmap()` 的偏移参数。Linux 根据 `g->fd` 调用 `gdrdrv_mmap()`，返回 CPU 映射基址 `gdrMap`。NCCL 用 `gdr_get_info()` 查映射起点 `info.va`，算出 `align = alignedAddr - devMem` 和 `off = info.va - alignedAddr`，再通过 `*ptr = gdrMap + off`、`*devPtr = devMem + align + off` 交出同一块显存的 CPU 和 GPU 地址。`*gdrHandle` 另外返回资源描述符 `md`，保存原始分配地址、映射基址、长度、句柄和偏移。 [GDRCopy 用户态映射](https://github.com/NVIDIA/gdrcopy/blob/v2.4/src/gdrapi.c#L338-L365) · [内核映射入口](https://github.com/NVIDIA/gdrcopy/blob/v2.4/src/gdrdrv/gdrdrv.c#L1167) · [NCCL 输出地址](../../src/include/gdrwrap.h#L704-L745)
4. **使用与释放。** `ncclGdrCudaCopy()` 把 CPU 源缓冲区与 CPU 映射目的地址交给 `gdr_copy_to_mapping()`，复制字节数为 `nelem × sizeof(T)`。Proxy 也可以直接对映射地址执行读写。释放时由 `ncclGdrCudaFree()` 依次执行 `gdr_unmap()`、`gdr_unpin_buffer()`、`cudaFree(md->gdrDevMem)`、`free(md)`。 [复制和释放](../../src/include/gdrwrap.h#L766-L804)

<a name="send-progress-example"></a>

### 2.2 实例追踪发送端的 8 字节进度字段

![同一字段的两条地址赋值链。CPU 通过 gdcSync 写入进度，GPU 通过 send->conn.head 读取。网卡另外通过已注册的 resources->buffers[p] 读取通信数据。](visuals/gdr-send-progress-addresses.png)

以同进程的 NET 发送连接为例。`sendProxyConnect()` 在 `ncclGdrCopy` 有效、`map->sameProcess` 为真且同步选项开启时，调用 `ncclGdrCudaCalloc(&cpuPtr, &gpuPtr, 1, &resources->gdrDesc)`。模板类型是 `uint64_t`，参数 `1` 表示只申请一个业务字段。函数把 `mapSize` 向上对齐到 65,536 字节，并向 `cudaMalloc` 请求 `65,536 + 65,536 - 1 = 131,071` 字节，在分配范围内留出一段可以按 64 KiB 对齐的区域。业务进度值占 8 字节，固定和映射覆盖整段 65,536 字节。 [大小与对齐计算](../../src/include/gdrwrap.h#L687-L717) · [发送连接分配](../../src/transport/net.cc#L1723-L1742)

| 去向 | 地址或句柄按什么顺序交接 | 谁在什么时候使用 |
| --- | --- | --- |
| CPU 进度地址 | `gdrMap + off` → `cpuPtr` → `resources->gdcSync`，同时保存到 `map->mems[NCCL_NET_MAP_GDCMEM].cpuPtr` | `sendProxyProgress()` 用 `gdcSync` 选出 `sendHead`。独占缓冲区路径在 `ncclNetTest()` 确认请求完成并推进 `sub->done` 后，执行 `*sendHead = sub->base + sub->done`，随后执行 `wc_store_fence()` |
| GPU 进度地址 | `devMem + align + off` → `gpuPtr` → `map->mems[NCCL_NET_MAP_GDCMEM].gpuPtr` → `sendConnect()` → `send->conn.head` | GPU 的 Simple 原语在发送等待角色读取 `conn->head`，经 `connStepPtr` 反复取进度，判断何时可以继续使用发送槽位 |
| 网卡数据缓冲区 | 协议缓冲区 `resources->buffers[p]` → `ncclNetRegMr()` → `resources->mhandles[p]` | 网络后端用注册结果发起数据传输。启用 GPUDirect RDMA 且该协议缓冲区在显存中时，网卡直接读取这块缓冲区 |

举例来说，独占缓冲区路径在一次完成检查之后，如果 `sub->base = 16`、推进后的 `sub->done = 4`，CPU 就把进度值 `20` 写到 `gdcSync` 指向的 8 字节字段。GPU 下一次读取同一字段时，可以通过 `send->conn.head` 看到已发布的进度。对于共享缓冲区，源码在发布槽位时使用 `sub->base + sub->posted - NCCL_STEPS`，对应第 3.2 节的共享路径。 [CPU 地址赋值和网络内存注册](../../src/transport/net.cc#L1723-L1764) · [连接取 GPU 地址](../../src/transport/net.cc#L863-L877) · [独占缓冲区进度发布](../../src/transport/net.cc#L2665-L2697) · [共享缓冲区进度发布](../../src/transport/net.cc#L2499-L2525) · [GPU 获取发送进度地址](../../src/collectives/device/prims_simple.h#L1116-L1120) · [GPU 等待发送槽](../../src/collectives/device/prims_simple.h#L341-L353)

<a name="gdr-nccl-usage"></a>

## 3. NCCL 2.12.12 在哪里使用传统映射

### 3.1 Channel 工作队列

`initChannel()` 总会先申请主机固定内存 `workFifo`，CPU 在其中组织工作描述符。如果进程级 `ncclGdrCopy` 有效且 `NCCL_GDRCOPY_FIFO_ENABLE=1`，再分配一个 GPU 显存队列。CPU 通过 `workFifoGdr` 访问这个显存队列，GPU 通过 `workFifoDev` 访问它。关闭映射时，`workFifoDev = workFifo`，GPU 读取原来的主机固定内存。 [Channel 初始化与释放](../../src/channel.cc#L98-L107)

`setupLaunch()` 从 `first = (workFifoTail - workCount) % NCCL_MAX_OPS` 开始，对本轮的 `workCount` 个工作槽计算 `elem = (first + i) % NCCL_MAX_OPS`，逐个把 `workFifo[elem]` 复制到 `workFifoGdr[elem]`。每次复制的单位是一个 `ncclWork`。GPU 内核的队列读取路径将 `workFifoDev[workFifoIx]` 载入共享内存，并在主机队列槽位上写回 `ncclWorkTypeUnused`。当第一个工作项作为 `first` 内核参数且有效时，首个线程块可跳过这次队列加载。 [主机提交](../../src/enqueue.cc#L514-L554) · [GPU 内核加载和标记槽位](../../src/collectives/device/common.h#L565-L607)

### 3.2 NET 和 CollNet 的进度字段

第 2.2 节按单条 NET 发送连接追踪了地址和值。这里对照发送、接收以及 CollNet 的连接条件。

| 阶段 | 发送连接 | 接收连接 |
| --- | --- | --- |
| Proxy 建立映射 | 申请一个 `uint64_t`，CPU 地址赋给 `resources->gdcSync` | 申请两个 `uint64_t`。同步开启时令 `gdcSync = cpuPtr`，刷新开启时令 `gdcFlush = cpuPtr + 1` |
| GPU 连接接收地址 | `sendConnect()` 从 `map->mems[NCCL_NET_MAP_GDCMEM].gpuPtr` 取 GPU 地址并赋给 `send->conn.head` | `recvConnect()` 同样取第一个字段的 GPU 地址并赋给 `recv->conn.tail`。第二个字段只供 CPU 刷新时读取 |
| Proxy 发布进度 | 写入 `gdcSync`，按共享或独占网络缓冲区的路径发布可用进度 | 写入 `gdcSync`，发布接收进度 |
| 没有同步映射 | 写 `sendMem->head` | 写 `recvMem->tail` |

NET 的发送映射还要求 `map->sameProcess`，根据 Proxy 所在 rank 与请求 rank 的 `pidHash` 判断。NET 接收路径直接拒绝跨进程 Proxy，并在 `ncclGdrCopy` 有效时申请两个字段。CollNet 的对应申请代码省去了 NET 的这个 `sameProcess` 判断。同步字段的写入使用 CPU 存储指令，走映射时紧随 `wc_store_fence()` 来发布写合并区域中的写入。GPU 的 Simple 原语从连接的 `head` 或 `tail` 取进度指针。 [NET 发送地址](../../src/transport/net.cc#L1668-L1742) · [NET 接收地址](../../src/transport/net.cc#L1962-L2029) · [NET 连接字段与发布](../../src/transport/net.cc#L869-L876) · [接收连接字段](../../src/transport/net.cc#L951-L960) · [GPU 原语读取指针](../../src/collectives/device/prims_simple.h#L1006-L1018) · [CollNet 发送映射](../../src/transport/coll_net.cc#L1369-L1387) · [CollNet 接收映射](../../src/transport/coll_net.cc#L1532-L1553)

释放发生在 `freeChannel()` 或连接的 `sendProxyFree()`、`recvProxyFree()`。源码细节是 NET 和 CollNet 接收端都由同步分支填充 `GDCMEM.cpuPtr`，而释放代码用该指针判断是否调用 `ncclGdrCudaFree`。按这版分支的代码，若关闭同步但成功申请了接收映射，即使开启刷新使 `gdcFlush` 有值，接收释放路径也会跳过这次 `gdrDesc` 的清理。 [NET 接收释放条件](../../src/transport/net.cc#L2222-L2223) · [CollNet 接收释放条件](../../src/transport/coll_net.cc#L1700-L1701)

### 3.3 GPUDirect RDMA 接收数据何时刷新

![接收刷新流程。Proxy 检查接收完成。满足刷新条件时，CPU 读取 gdcFlush，或调用网络后端刷新。随后发布接收进度。](visuals/gdr-recv-flush.png)

- **NET 进入条件。** `recvProxyProgress()` 确认接收后，`totalSize > 0 && p == NCCL_PROTO_SIMPLE && useGdr` 才进入刷新分支。若 `gdcFlush` 有值，x86-64 CPU 通过 `mov (%0), %%eax` 从这个映射地址读取 4 字节，以触发一次 PCIe 读。其他架构进入该分支时返回 `ncclInternalError`。若 `gdcFlush` 为空，调用 `ncclNetIflush`。如果后端返回刷新请求，则在发布新的 `recvTail` 前先用 `ncclNetTest` 检查该请求完成。 [NET 刷新和进度发布](../../src/transport/net.cc#L3308-L3440)
- **CollNet 进入条件。** 接收进度函数先限制协议为 Simple，随后在 `reqFifo[group][buffSlot].size > 0 && resources->useGdr` 时刷新。有 `gdcFlush` 时也使用 x86-64 的 CPU 映射读，否则调用集合网络后端的 `collNetIflush`。 [CollNet 协议检查](../../src/transport/coll_net.cc#L2241-L2252) · [CollNet 刷新条件和后端调用](../../src/transport/coll_net.cc#L2375-L2404)
- **内置 InfiniBand 后端。** `ncclNetIflush` 落到 `ncclIbIflush` 时，如果刷新已启用且存在有效缓冲区，就通过专用队列对对最后一个有效接收缓冲区提交 `IBV_WR_RDMA_READ`，目的地是已注册的主机临时位置，读取长度为 1 字节。这里的主动读取者是网卡，`gdcFlush` 路径的主动读取者是 CPU。 [专用资源和读长度](../../src/transport/net_ib.cc#L2306-L2326) · [提交刷新读取请求](../../src/transport/net_ib.cc#L3587-L3644)

## 4. GDRCopy 2.6 起的 DMA-BUF 映射

<a name="gdrcopy-dmabuf"></a>

### 4.1 GDRCopy 怎么用 CUDA 驱动导出显存

DMA-BUF 是 Linux 的缓冲区共享机制。CUDA 驱动可以把**已经分配的一段显存**导出为 DMA-BUF 文件描述符。这个整数是进程内对缓冲区的引用。接收这个引用的调用方再决定如何使用显存，例如建立 CPU 映射，或在网卡上注册为内存区域。 [Linux DMA-BUF](https://docs.kernel.org/driver-api/dma-buf.html) · [CUDA 驱动导出接口](https://docs.nvidia.com/cuda/cuda-driver-api/group__CUDA__MEM.html#group__CUDA__MEM)

![按 GDRCopy 2.7 源码对照两种 CPU 映射路径。传统后端在 2.6 之前已有，使用 gdrdrv 设备文件。2.6 新增的 DMA-BUF 后端使用 CUDA 为单块显存导出的文件描述符。](visuals/gdr-mmap-backends.png)

图和下表按 GDRCopy **2.7** 的实现追调用。`gdr_open()` 默认先打开 `/dev/gdrdrv`，失败时尝试 DMA-BUF。设置自 **2.6** 起可用的 `GDRCOPY_USE_DMABUF_MMAP=1` 时，跳过设备文件并直接尝试 DMA-BUF。DMA-BUF 后端要求 CUDA 驱动报告至少 13.3 的接口版本，并在打开时检查是否有可见设备通过能力检测。打开成功后，`gdr_pin_buffer_dmabuf()` 再针对本次显存实际所属的设备做检查。后端打开失败时 `gdr_open()` 返回空句柄。 [后端选择](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/gdrapi.c#L166-L228) · [分配所属设备的检查](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/gdrapi.c#L303-L316)

同一处设备能力检测在两个版本使用不同的 CUDA 属性。**2.6** 的 `gdr_cuda_device_supports_dmabuf_mmap()` 查询 `CU_DEVICE_ATTRIBUTE_DMA_BUF_SUPPORTED`，检测设备能否导出 DMA-BUF。**2.7** 将它改为 `CU_DEVICE_ATTRIBUTE_DMA_BUF_MMAP_SUPPORTED`，直接检查能否建立 CPU 映射。两个版本都在初始化 CUDA 函数表时用 `cuDriverGetVersion()` 检查 `13030` 这个门槛。 [2.6 驱动版本判断](https://github.com/NVIDIA/gdrcopy/blob/v2.6/src/cuda_wrapper.c#L124-L141) · [2.6 设备属性](https://github.com/NVIDIA/gdrcopy/blob/v2.6/src/cuda_wrapper.c#L268-L285) · [2.7 驱动版本判断](https://github.com/NVIDIA/gdrcopy/blob/v2.7/src/cuda_wrapper.c#L124-L141) · [2.7 设备属性](https://github.com/NVIDIA/gdrcopy/blob/v2.7/src/cuda_wrapper.c#L268-L285)

| 阶段 | 谁调用谁 | 取得的值交给谁 |
| --- | --- | --- |
| ① 加载 CUDA 驱动 | `gdr_open()` → `gdr_open_dmabuf_internal()` → `gdr_cuda_init()`。`libgdrapi.so` 用 `dlopen("libcuda.so")` 打开驱动库，经 `dlsym()` 找到 `cuDriverGetVersion()` 和 `cuGetProcAddress()`。随后用 `cuGetProcAddress()` 查询导出等函数的地址 | 取得的是**函数地址**，例如存到 `gdr_cuMemGetHandleForAddressRange` 这个函数指针，供下一步调用 |
| ② 导出显存 | `gdr_pin_buffer()` 和 `gdr_pin_buffer_v2()` 都经 `gdr_pin_buffer_internal()` 进入 `gdr_pin_buffer_dmabuf()`。库按主机页对齐已有的 GPU 地址和长度，再通过第 ① 步的函数指针调用 `cuMemGetHandleForAddressRange()` | CUDA 驱动通过输出参数 `&dma_buf_fd` 写入**文件描述符**。库把它存到 `mh->backend.dmabuf_memh.dma_buf_fd`。调用者只需保留 `gdr_mh_t` 句柄 |
| ③ 映射给 CPU | `gdr_map()` → `gdr_map_v2()` → `gdr_map_dmabuf()`。从 `mh` 取出 `dma_buf_fd`，交给 Linux `mmap()` | `mmap()` 返回**CPU 虚拟地址**，经 `*ptr_va` 交给调用者。CPU 通过此地址执行实际读写 |
| ④ 释放 | `gdr_unmap()` 用 `munmap()` 撤销 CPU 映射。`gdr_unpin_buffer()` 关闭该缓冲区的 `dma_buf_fd` | CPU 映射和文件描述符分别回收。`gdr_close()` 在清理实例时释放它对 CUDA 函数表的引用 |

第 ② 步调用 CUDA 驱动时，`aligned_ptr` 和 `aligned_size` 指定已经存在的显存范围，`CU_MEM_RANGE_HANDLE_TYPE_DMA_BUF_FD` 指定输出为 DMA-BUF 文件描述符，`dmabuf_flags` 传入所需的映射属性。两种后端都会调用 `mmap()`，文件描述符的来源不同。传统方式传 `g->fd`，即打开 `/dev/gdrdrv` 得到的设备文件描述符，偏移参数指出要映射哪块缓冲区。DMA-BUF 方式传本次导出的 `dma_buf_fd`，它本身就引用这段显存，库再带上对应的偏移和长度完成映射。 [导出参数与记录](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/gdrapi.c#L284-L347) · [传统后端的 mmap](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/gdrapi.c#L570-L600) · [DMA-BUF 后端的 mmap](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/gdrapi.c#L637-L654)

第 ① 步用 `cuInit()`、`cuDeviceGetCount()`、`cuDeviceGet()` 和 `cuDeviceGetAttribute()` 初始化并枚举支持映射的设备。第 ② 步用 `cuPointerGetAttribute()` 查显存地址归属的设备，再用 `cuDeviceGet()` 和 `cuDeviceGetAttribute()` 检查该设备的映射能力及主机页表属性。若 `cuCtxGetCurrent()` 查不到当前线程的 CUDA 上下文，库用 `cuDevicePrimaryCtxRetain()`、`cuCtxSetCurrent()` 临时设置主上下文，结束时恢复并调用 `cuDevicePrimaryCtxRelease()`。失败时可通过 `cuGetErrorString()`、`cuGetErrorName()` 取错误信息。实际读写由第 ③ 步返回的 CPU 地址承载。 [CUDA 函数地址加载与设备探测](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/cuda_wrapper.c#L53-L317) · [显存地址对齐及导出](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/gdrapi.c#L284-L354) · [映射函数](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/gdrapi.c#L637-L722) · [解除固定](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/gdrapi.c#L443-L454) · [错误查询宏](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/cuda_wrapper.h#L79-L100)

<a name="dmabuf-rdma"></a>

### 4.2 DMA-BUF 怎么用于 GPUDirect RDMA

**DMA-BUF 是 Linux 的缓冲区共享机制。GDRCopy 和 NCCL 网络后端分别调用 CUDA 驱动导出各自要访问的显存。** 两条路径都使用 `cuMemGetHandleForAddressRange()`，共用的是 CUDA 导出接口。GDRCopy 将文件描述符交给 `mmap()` 来建立本机 CPU 映射。NCCL 的网络 Proxy 直接调用 `cuMemGetHandleForAddressRange()`，把结果传给 `regMrDmaBuf()`，这个网卡注册分支不调用 `gdr_pin_buffer()`、`gdr_map()` 或 `gdr_copy_to_mapping()`。 [GDRCopy 的显存导出](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/gdrapi.c#L326-L347) · [NCCL 发送注册分支](https://github.com/NVIDIA/nccl/blob/v2.27.7-1/src/transport/net.cc#L839-L855)

![两条独立路径各自导出本地显存。左侧由 GDRCopy 把文件描述符交给 mmap 建立 CPU 映射。右侧由 NCCL 网络 Proxy 直接导出，并把文件描述符交给 regMrDmaBuf 注册网卡内存区域。](visuals/gdr-dmabuf-consumers.png)

以两台机器之间的 GPU 数据传输为例，发送端网卡读取发送 GPU 的显存，数据经过网络，由接收端网卡写入接收 GPU 的显存。两端的 DMA-BUF 文件描述符分别用于本地内存注册。右侧这条数据路径由网卡执行。 [NVIDIA GPUDirect RDMA 文档](https://docs.nvidia.com/cuda/gpudirect-rdma/) · [NCCL 发送注册](https://github.com/NVIDIA/nccl/blob/v2.27.7-1/src/transport/net.cc#L839-L855) · [NCCL 接收注册](https://github.com/NVIDIA/nccl/blob/v2.27.7-1/src/transport/net.cc#L990-L1006)

| 追踪项 | GDRCopy 2.7 的 DMA-BUF 映射 | NCCL 2.27.7 的 GPUDirect RDMA 注册示例 |
| --- | --- | --- |
| 谁调用 `cuMemGetHandleForAddressRange()` | GDRCopy 用户态库里的 `gdr_pin_buffer_dmabuf()` | NCCL 网络传输的发送或接收 Proxy，在注册 GPU 缓冲区时调用 |
| 文件描述符传给谁 | `gdr_map_dmabuf()` 把 `dma_buf_fd` 传给 `mmap()` | 把 `dmabuf_fd` 传给 `ncclNet->regMrDmaBuf()`。内置 InfiniBand 后端在注册缓存未命中时，经 `ncclIbRegMrDmaBuf()` 和 `ncclIbRegMrDmaBufInternal()`，通常调用 `wrap_ibv_reg_dmabuf_mr()`，有相应能力时可走 `wrap_mlx5dv_reg_dmabuf_mr()` |
| 得到什么 | 进程内的 CPU 虚拟地址，供 CPU 读写那段显存 | 网卡可用的内存区域，注册结果通过 `resources->mhandles[p]` 保存，供后续网络请求使用 |
| 文件描述符保留多久 | GDRCopy 保留到 `gdr_unpin_buffer()` | Proxy 成功注册后调用 `close(dmabuf_fd)`，后续网络请求使用已注册的内存区域 |

NCCL 2.27.7 的这段网络逻辑要求编译时 `CUDA_VERSION >= 11070`、缓冲区类型为 `NCCL_PTR_CUDA`，并且 `resources->useDmaBuf` 为真。该标志由 `resources->useGdr`、Proxy 的 DMA-BUF 支持和网络后端的 `NCCL_PTR_DMABUF` 能力共同决定。同一函数里对 `ncclGdrCopy` 的检查用于建立 `gdcSync` 的 CPU 映射，与 `resources->buffers[p]` 的网卡注册使用各自的条件。 [同一发送连接中的两段代码](https://github.com/NVIDIA/nccl/blob/v2.27.7-1/src/transport/net.cc#L820-L855)

第 4.1 节的 CUDA 13.3 门槛是 **GDRCopy 2.6 和 2.7 的 CPU 映射后端在运行时检查的条件**。 [网络支持条件](https://github.com/NVIDIA/nccl/blob/v2.27.7-1/src/transport/net.cc#L619-L669) · [发送注册](https://github.com/NVIDIA/nccl/blob/v2.27.7-1/src/transport/net.cc#L839-L855) · [接收注册](https://github.com/NVIDIA/nccl/blob/v2.27.7-1/src/transport/net.cc#L990-L1006) · [内置 InfiniBand 注册实现](https://github.com/NVIDIA/nccl/blob/v2.27.7-1/src/transport/net_ib.cc#L1853-L1893)

回到 **NCCL 2.12.12**，[8 字节进度示例](#send-progress-example) 中的网络数据缓冲区走 `ncclNetRegMr()` → `ncclIbRegMr()`。这版内置 InfiniBand 后端依靠 `nv_peer_mem` 或 `nvidia-peermem` 支持显存注册，底层走 `ibv_reg_mr()` 或 `ibv_reg_mr_iova2()`。因此，同样是网卡直接访问显存，2.12.12 的内置后端走显存地址注册，2.27.7 的上述分支走 DMA-BUF 文件描述符注册。 [旧版网卡能力检查](../../src/transport/net_ib.cc#L864-L878) · [旧版 InfiniBand 内存注册](../../src/transport/net_ib.cc#L2616-L2705)

<a name="gdrcopy-compatibility"></a>

### 4.3 NCCL 2.12.12 为什么不能直接切换到新映射方式

NCCL 2.12.12 可以找到新版库保留的 `gdr_open()`、`gdr_pin_buffer()` 和 `gdr_map()` 符号。实际兼容性还取决于它在打开后和映射后调用的两个旧接口。

| 发生阶段 | NCCL 2.12.12 调用 | 核对 GDRCopy 2.6 和 2.7 选中 DMA-BUF 后的行为 |
| --- | --- | --- |
| `ncclGdrInit()` 打开库后 | `wrap_gdr_driver_get_version()` → `gdr_driver_get_version()` | DMA-BUF 实例把 `g->fd` 留为 `-1`，每块显存的 `dma_buf_fd` 另行保存。旧版本接口要用 `g->fd` 向 `gdrdrv` 查询版本。开启断言时会在 `assert(g->fd > 0)` 中止，发生在任何缓冲区固定和映射之前 |
| `ncclGdrCudaCalloc()` 映射后 | `wrap_gdr_get_info()` → 动态符号 `"gdr_get_info"` | 即便单独绕过版本查询，旧查询符号仍以 `g->fd` 调用 `ioctl(GDRDRV_IOC_GET_INFO)`。支持 DMA-BUF 的是 `gdr_get_info_v2()`，它会从库内部读取映射记录 |

关闭断言时，第一步仍会用 `-1` 执行 `ioctl()`。旧 NCCL 动态包装层把对应函数指针声明成返回 `void`，调用后直接返回 `ncclSuccess`，无法把新版库的查询错误正确传回上层。**因此，仅替换 `libgdrapi.so` 或设置 `GDRCOPY_USE_DMABUF_MMAP=1`，无法让这份 NCCL 2.12.12 正常使用 GDRCopy 的 DMA-BUF 映射后端。** 上表为源码核对结果。 [NCCL 版本检查](../../src/include/gdrwrap.h#L590-L613) · [NCCL 动态包装层](../../src/misc/gdrwrap.cc#L671-L677) · [GDRCopy 旧版本查询](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/gdrapi.c#L1483-L1500) · [旧映射查询](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/gdrapi.c#L1586-L1612) · [支持 DMA-BUF 的映射查询](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/gdrapi.c#L557-L568)

同样的两个旧接口在 2.6 源码中也使用 `g->fd`。 [2.6 的旧版本查询](https://github.com/NVIDIA/gdrcopy/blob/v2.6/src/gdrapi.c#L1523-L1537) · [2.6 的旧映射查询](https://github.com/NVIDIA/gdrcopy/blob/v2.6/src/gdrapi.c#L1620-L1645)

<a name="gdr-api-reference"></a>

## 5. 按用途查接口和版本

### 5.1 NCCL 2.12.12 解析的 11 个 GDRCopy 符号

**这 11 个符号在 GDRCopy v2.1 中都已存在。** 表中的底层实现按 **GDRCopy v2.4 传统 `gdrdrv` 后端**核对。`cuda*` 和 `cu*` 两列分别表示该 GDRCopy 函数是否直接或经自己的辅助函数调用 CUDA 运行时和用户态 CUDA 驱动接口。带 `nvidia_p2p_` 前缀的函数属于 NVIDIA **内核**驱动接口。`gdr_open()`、`gdr_pin_buffer()` 在 **2.6 起的 DMA-BUF 后端**中的 `cu*` 调用见第 4.1 节。 [NCCL 动态符号表](../../src/misc/gdrwrap.cc#L304-L315) · [GDRCopy v2.1 头文件](https://github.com/NVIDIA/gdrcopy/blob/v2.1/include/gdrapi.h#L68-L137) · [GDRCopy v2.4 用户态实现](https://github.com/NVIDIA/gdrcopy/blob/v2.4/src/gdrapi.c) · [GDRCopy v2.4 内核实现](https://github.com/NVIDIA/gdrcopy/blob/v2.4/src/gdrdrv/gdrdrv.c)

| GDRCopy 符号 | NCCL 调用位置 | 传统后端调用或动作 | `cuda*` | `cu*` |
| --- | --- | --- | --- | --- |
| `gdr_open` | `ncclGdrInit` | `open("/dev/gdrdrv", …)` → `ioctl(GDRDRV_IOC_GET_VERSION)`，返回 `gdr_t` | 无 | 无 |
| `gdr_close` | `ncclGdrInit` 错误处理 | 解除遗留页面固定，调用 `close(fd)`，释放库上下文 | 无 | 无 |
| `gdr_runtime_get_version` | `ncclGdrInit` | 返回编译进 GDRCopy 的库主次版本号 | 无 | 无 |
| `gdr_driver_get_version` | `ncclGdrInit` | `ioctl(GDRDRV_IOC_GET_VERSION)`，返回 `gdrdrv` 版本 | 无 | 无 |
| `gdr_pin_buffer` | `ncclGdrCudaCalloc` | `ioctl(GDRDRV_IOC_PIN_BUFFER)` → `gdrdrv` → `nvidia_p2p_get_pages`，返回 `gdr_mh_t` | 无 | 无 |
| `gdr_map` | `ncclGdrCudaCalloc` | `mmap()` → `gdrdrv_mmap`，建立 CPU 页表映射，返回 CPU 地址 | 无 | 无 |
| `gdr_get_info` | `ncclGdrCudaCalloc` | 旧二进制接口通过 `ioctl(GDRDRV_IOC_GET_INFO)` 返回 `va`、映射长度、页大小等信息 | 无 | 无 |
| `gdr_copy_to_mapping` | `ncclGdrCudaCopy`，由工作队列提交路径调用 | CPU 从主机指针读取，并向 GPU 显存的 CPU 映射地址写入。按架构和映射类型选择 CPU 复制实现 | 无 | 无 |
| `gdr_copy_from_mapping` | 该版 NCCL 动态解析并提供包装函数，实际工作路径中没有调用点 | CPU 从 GPU 显存的 CPU 映射地址读到主机缓冲区 | 无 | 无 |
| `gdr_unmap` | `ncclGdrCudaFree` | `munmap()` 撤销 CPU 地址映射 | 无 | 无 |
| `gdr_unpin_buffer` | `ncclGdrCudaFree` | `ioctl(GDRDRV_IOC_UNPIN_BUFFER)` → `gdrdrv` → `nvidia_p2p_put_pages`，解除页面固定 | 无 | 无 |

`gdr_copy_from_mapping` 也是默认动态加载路径的必需符号。即使工作路径没有调用，符号缺失仍会使库加载阶段失败。接收刷新的 CPU 读使用 `gdcFlush` 上的汇编读取。另一个名称细节是 `gdr_get_info`。NCCL 直接查找旧符号 `"gdr_get_info"`，而 GDRCopy 的公开头文件用宏把源代码中的 `gdr_get_info` 指向 `gdr_get_info_v2`。库保留两个实现供不同调用者使用。 [必需符号加载](../../src/misc/gdrwrap.cc#L179-L186) · [反向复制包装](../../src/misc/gdrwrap.cc#L751-L767) · [公开头文件](https://github.com/NVIDIA/gdrcopy/blob/v2.4/include/gdrapi.h#L94-L119) · [旧二进制兼容入口](https://github.com/NVIDIA/gdrcopy/blob/v2.4/src/gdrapi.c#L823-L861)

### 5.2 哪些 CUDA 运行时接口由 NCCL 自己调用

| NCCL 中的位置 | `cuda*` 调用顺序 | 对应动作 |
| --- | --- | --- |
| `ncclGdrCudaCalloc` → `ncclCudaCallocDebug` | `cudaStreamCreateWithFlags` → `cudaMalloc` → `cudaMemsetAsync` → `cudaStreamSynchronize` → `cudaStreamDestroy` | 建立临时非阻塞流，申请并清零显存，等待清零结束，再进入 GDRCopy 固定和映射步骤 |
| `ncclGdrCudaFree` | `cudaFree(md->gdrDevMem)` | CPU 映射已撤销且页面已解除固定，随后释放 CUDA 原始分配地址 |
| `initChannel` → `ncclCudaHostCallocDebug` | `cudaHostAlloc(..., cudaHostAllocMapped)`，随后由 CPU 执行 `memset` | 申请 GPU 可访问的主机固定内存 `workFifo`。开启 GDRCopy 工作队列时，这里仍是 CPU 准备工作描述符的地方 |
| `freeChannel` → `ncclCudaHostFree` | `cudaFreeHost` | 释放主机固定内存 `workFifo` |
| `setupLaunch` → `ncclGdrCudaCopy` | 无 | `gdr_copy_to_mapping` 在 CPU 上复制描述符。GPU 内核启动是后续步骤，由 NCCL 的启动代码调用 `cudaLaunchKernel` 等接口 |

例如 `cudaMemsetAsync` 清零的是 NCCL 刚申请的显存，`gdr_copy_to_mapping` 复制的是后续准备好的工作描述符。传统 GDRCopy 的复制和 CPU 读写路径里没有 `cudaMemcpy`、`cudaMemcpyAsync`、`cuMemcpy` 或 `cuMemcpyAsync`。 [分配与清零](../../src/include/alloc.h#L204-L223) · [主机内存申请与释放](../../src/include/alloc.h#L47-L74) · [GPU 内核启动](../../src/enqueue.cc#L291-L316) · [传统库复制实现](https://github.com/NVIDIA/gdrcopy/blob/v2.4/src/gdrapi.c#L771-L794)

### 5.3 各版本扩展的 GDRCopy 接口和选项

| 确认版本 | 接口或选项 | 作用和后续变化 |
| --- | --- | --- |
| **2.1 已有** | `gdr_get_callback_flag()` | 传统后端通过 `ioctl()` 查询失效回调状态。2.6 起的 DMA-BUF 后端返回标志值 0 |
| **2.4 新增** | `gdr_get_info_v2()` | 在旧信息接口基础上提供映射类型等信息。2.6 起可按后端读取传统内核驱动返回值或 DMA-BUF 内部记录 |
| **2.5 新增** | `gdr_pin_buffer_v2()`、`GDR_PIN_FLAG_FORCE_PCIE` | 固定缓冲区时允许传标志。传统后端按驱动版本和参数选择 `GDRDRV_IOC_PIN_BUFFER_V2` 或旧命令，可调用普通或持久的 NVIDIA 页面固定接口。2.6 起该公开接口也能进入 DMA-BUF 导出路径 |
| **2.5 已有** | `gdr_map_v2()`、`gdr_get_mapping_type_string()` | 前者按标志请求映射类型，后者把类型转为可读文字。2.6 起 DMA-BUF 后端核对请求的类型与导出时确定的类型是否一致 |
| **2.5 新增** | `gdr_get_attribute()` | 查询库和内核模块的能力。2.5 已能查询持久映射、强制 PCIe 固定等属性 |
| **2.6 新增** | `GDR_ATTR_USING_DMA_BUF_MMAP`、`GDRCOPY_USE_DMABUF_MMAP` | 前者是传给已有 `gdr_get_attribute()` 的新枚举值，用来查询当前后端。后者是 `gdr_open()` 读取的环境变量，用来主动选择 DMA-BUF 后端 |
| **2.7 新增** | `gdr_copy_to_mapping_v2()`、`gdr_copy_from_mapping_v2()`、`gdr_copy_fence()` | 执行 CPU 复制或内存栅栏，参数可控制相应的栅栏行为 |

传统后端的持久页面固定可用 `nvidia_p2p_put_pages_persistent()` 解除，普通页面固定的失效回调可用 `nvidia_p2p_free_page_table()` 回收页表。这两项属于 NVIDIA 内核驱动接口。 [GDRCopy 2.5 公开头文件](https://github.com/NVIDIA/gdrcopy/blob/v2.5/include/gdrapi.h#L81-L198) · [GDRCopy 2.6 公开头文件](https://github.com/NVIDIA/gdrcopy/blob/v2.6/include/gdrapi.h#L181-L203) · [GDRCopy 2.7 公开头文件](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/include/gdrapi.h#L65-L233) · [内核驱动实现](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/gdrdrv/gdrdrv.c)

GDRCopy 的测试程序也是调用者。比如 v2.4 测试的常规分配分支调用 `cuMemAlloc`，按条件用 `cuPointerSetAttribute(..., CU_POINTER_ATTRIBUTE_SYNC_MEMOPS, …)` 设置同步内存操作属性，最后用 `cuMemFree` 释放。`copylat` 的 `-c` 选项单独跑 `cuMemcpy` 作为对照。这些调用位于 `tests/`，与库内通过 CPU 复制的路径各自执行。 [测试中的显存分配](https://github.com/NVIDIA/gdrcopy/blob/v2.4/tests/common.cpp#L49-L88) · [测试中的复制对照](https://github.com/NVIDIA/gdrcopy/blob/v2.4/tests/copylat.cpp#L168-L209)

<a name="gdr-settings"></a>

## 6. 开关与运行日志

| 环境变量 | 默认值 | 在 NCCL 2.12.12 中控制什么 |
| --- | ---: | --- |
| `NCCL_GDRCOPY_ENABLE` | 0 | 设为 1 才尝试加载库和初始化 GDRCopy |
| `NCCL_GDRCOPY_FIFO_ENABLE` | 1 | 全局句柄有效时，Channel 可使用显存中的工作队列 |
| `NCCL_GDRCOPY_SYNC_ENABLE` | 1 | 在符合连接条件时，通过 CPU 映射发布发送和接收进度 |
| `NCCL_GDRCOPY_FLUSH_ENABLE` | 0 | 为接收刷新保留映射读地址，在相应的 GDR 接收条件下使用 |
| `NCCL_GDR_FLUSH_DISABLE` | 0 | 内置 InfiniBand 后端的刷新资源和请求开关 |

在进程启动前设置开关。使用 `NCCL_DEBUG=INFO` 与 `NCCL_DEBUG_SUBSYS=INIT,NET` 时，`GDRCOPY enabled library … driver …` 表示进程建立了 GDRCopy 句柄。网卡能力日志 `GPU Direct RDMA Disabled for HCA … (no module)` 来自内置 InfiniBand 后端。判断某条连接是否真正直连 GPU 显存，继续追踪 `req.useGdr` 和缓冲区注册时选择的 `NCCL_PTR_CUDA`。 [总开关](../../src/init.cc#L97-L127) · [工作队列开关](../../src/channel.cc#L17) · [同步和刷新开关](../../src/transport/net.cc#L579-L586) · [NCCL 初始化日志](../../src/include/gdrwrap.h#L603-L618) · [网络注册](../../src/transport/net.cc#L2032-L2043)
