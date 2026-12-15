# NCCL 2.12.12 中的 GDRCopy 与 GPUDirect RDMA

NCCL 2.12.12 用 GDRCopy 给 CPU 建立一段 GPU 显存的映射，用于写入工作描述符、更新通信进度，以及在特定条件下做接收刷新。GPUDirect RDMA 则让网卡直接读取或写入 GPU 中的网络数据缓冲区。一次跨节点通信可以同时使用这两种机制。

本文以本仓库的 `nccl-2.12.12-codex` 分支为准。库侧用 [NVIDIA GDRCopy v2.4](https://github.com/NVIDIA/gdrcopy/tree/v2.4) 解释传统 `gdrdrv` 路径，并用 [用户仓库中固定的 GDRCopy 2.7 源码](https://github.com/maxiaoxuxu/gdrcopy/tree/0d85ee38d696495592c1d589ab42e021d35cda61) 核对新增接口和 DMA-BUF 后端。NCCL 2.12.12 运行时动态加载系统提供的 `libgdrapi.so`，自身要求库和驱动版本均至少为 2.1。

## 1. 先看是谁在访问 GPU 显存

![两条数据路径。上半图是 CPU 通过 GDRCopy 写工作描述符，GPU 从显存读取。下半图是发送网卡从显存读网络数据，接收网卡将数据写入显存。](visuals/gdr-data-paths.png)

| 比较项 | GDRCopy | GPUDirect RDMA（本文简称 GDR） |
| --- | --- | --- |
| 显存访问者 | CPU 使用映射后的 CPU 地址执行读写 | 网卡使用注册后的缓冲区执行直接内存访问 |
| NCCL 2.12.12 中的用途 | `ncclWork`、`head` / `tail`、可选的接收刷新读 | 网络通信的数据缓冲区 |
| 建立路径 | `gdr_pin_buffer` 固定页面，`gdr_map` 返回 CPU 可访问地址 | 内置 InfiniBand 后端声明 `NCCL_PTR_CUDA`，按方向和拓扑确定 `useGdr`，再注册缓冲区 |
| 内核组件 | 传统路径使用 `gdrdrv`，由它调用 NVIDIA 内核的对等内存接口 | 这版内置 InfiniBand 后端检查 `nv_peer_mem` 或 `nvidia-peermem` |
| 队列对（QP）与内存区域（MR） | `gdr_mh_t` 标识显存映射资源。建立映射无需创建网络队列对或注册网卡内存区域 | 网络连接管理队列对，网络后端通过 `ncclIbRegMr` 注册或复用内存区域 |

CPU Proxy 可以继续负责提交和检查网络请求。即使网卡无法直接访问显存，工作队列和符合条件的同步映射仍然可以使用 GDRCopy。反过来，网卡也可以独立使用 GPUDirect RDMA，接收刷新走适用的网络后端。内置 InfiniBand 的 `ncclIbAccept` 按自身能力判断和 `NCCL_GDR_FLUSH_DISABLE` 准备刷新队列对及主机内存区域。选择 CPU 读取 `gdcFlush` 只会跳过当次后端刷新调用。 [网卡能力和内存类型](../../src/transport/net_ib.cc#L864-L942) · [拓扑和方向检查](../../src/graph/paths.cc#L1138-L1225) · [网络缓冲区注册](../../src/transport/net_ib.cc#L2616-L2705) · [InfiniBand 刷新资源](../../src/transport/net_ib.cc#L2306-L2326)

## 2. NCCL 从初始化到释放的调用链

![四行调用图。进程初始化会加载库并查询版本，分配阶段通过 CUDA 运行时分配和清零，再通过 GDRCopy 固定和映射，CPU 与 GPU 使用各自的地址，释放时依次解除映射、解除固定和释放显存。](visuals/gdr-api-lifecycle.png)

1. **进程初始化。** `ncclInit()` 在初始化环境后调用 `initGdrCopy()`。`NCCL_GDRCOPY_ENABLE=1` 时，`ncclGdrInit()` 先调用 `wrap_gdr_symbols()`，再打开 GDRCopy 并查询两个版本。默认路径通过 `dlopen("libgdrapi.so", RTLD_NOW)` 和 `dlsym()` 获取第 3 节的 11 个符号。打开和检查成功后，进程级句柄保存在 `ncclGdrCopy`。加载或打开失败、版本低于 2.1 时，句柄为空，调用点据此使用普通路径。源码也保留 `GDR_DIRECT` 直接链接分支。 [初始化入口](../../src/init.cc#L97-L127) · [进程级调用点](../../src/init.cc#L183-L191) · [动态符号表](../../src/misc/gdrwrap.cc#L272-L335) · [初始化和失败处理](../../src/include/gdrwrap.h#L569-L620) · [直接链接分支](../../src/include/gdrwrap.h#L123)
2. **申请与映射。** `ncclGdrCudaCalloc()` 用 `ncclCudaCalloc()` 分配并清零显存，得到原始 GPU 地址 `devMem`。它从分配区间内取 64 KiB 对齐的 `alignedAddr`，再顺序调用 `gdr_pin_buffer(..., alignedAddr, mapSize, 0, 0, &mh)`、`gdr_map(..., mh, &gdrMap, mapSize)`、`gdr_get_info(..., mh, &info)`。第一个调用返回映射资源句柄 `mh`，第二个返回 CPU 映射基址 `gdrMap`，第三个查询设备地址和映射信息。 [页大小定义](../../src/include/gdrwrap.h#L360-L379) · [分配和映射](../../src/include/gdrwrap.h#L666-L745)
3. **交给调用者。** NCCL 计算 `align = alignedAddr - devMem` 和 `off = info.va - alignedAddr`。CPU 输出 `*ptr` 是 `gdrMap + off`，GPU 输出 `*devPtr` 是 `devMem + align + off`，两者对应同一块底层显存。描述符 `md` 通过 `*gdrHandle` 返回，记录原始分配地址 `gdrDevMem`、CPU 映射基址 `gdrMap`、映射长度 `gdrMapSize`、映射句柄 `gdrMh` 和诊断偏移 `gdrOffset`。 [输出指针和资源描述符](../../src/include/gdrwrap.h#L704-L745)
4. **使用与释放。** `ncclGdrCudaCopy()` 把 CPU 源缓冲区和 CPU 映射目的地址交给 `gdr_copy_to_mapping()`，复制字节数为 `nelem × sizeof(T)`。Proxy 也能直接读写映射地址。释放单份映射时，`ncclGdrCudaFree()` 依次执行 `gdr_unmap()`、`gdr_unpin_buffer()`、`cudaFree(md->gdrDevMem)`、`free(md)`。进程级的 `gdr_t` 句柄与单块内存的 `gdr_mh_t` 句柄分开管理。 [复制和释放](../../src/include/gdrwrap.h#L766-L804)

以发送 Proxy 的一个 `uint64_t` 进度字段为例，逻辑大小是 8 字节。NCCL 会将 `mapSize` 向上对齐到 65,536 字节，并向 `cudaMalloc` 请求 `65,536 + 65,536 - 1 = 131,071` 字节，以保证分配范围内留有足够空间放入一段 64 KiB 对齐的映射。固定与映射覆盖 65,536 字节，业务字段仍为 8 字节。 [大小与对齐计算](../../src/include/gdrwrap.h#L687-L717) · [发送端的单字段分配](../../src/transport/net.cc#L1723-L1741)

## 3. GDRCopy 接口和底层调用逐项对应

### 3.1 NCCL 2.12.12 解析的 11 个 GDRCopy 符号

表中的底层实现以传统 `gdrdrv` 后端为准。每一行的 `cuda*` 和 `cu*` 两列分别表示该 GDRCopy 函数是否直接或经自己的辅助函数调用 CUDA 运行时和用户态 CUDA 驱动接口。带 `nvidia_p2p_` 前缀的函数属于 NVIDIA **内核**驱动接口。 [NCCL 动态符号表](../../src/misc/gdrwrap.cc#L304-L315) · [GDRCopy v2.4 用户态实现](https://github.com/NVIDIA/gdrcopy/blob/v2.4/src/gdrapi.c) · [GDRCopy v2.4 内核实现](https://github.com/NVIDIA/gdrcopy/blob/v2.4/src/gdrdrv/gdrdrv.c)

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

### 3.2 哪些 CUDA 运行时接口由 NCCL 自己调用

| NCCL 中的位置 | `cuda*` 调用顺序 | 对应动作 |
| --- | --- | --- |
| `ncclGdrCudaCalloc` → `ncclCudaCallocDebug` | `cudaStreamCreateWithFlags` → `cudaMalloc` → `cudaMemsetAsync` → `cudaStreamSynchronize` → `cudaStreamDestroy` | 建立临时非阻塞流，申请并清零显存，等待清零结束，再进入 GDRCopy 固定和映射步骤 |
| `ncclGdrCudaFree` | `cudaFree(md->gdrDevMem)` | CPU 映射已撤销且页面已解除固定，随后释放 CUDA 原始分配地址 |
| `initChannel` → `ncclCudaHostCallocDebug` | `cudaHostAlloc(..., cudaHostAllocMapped)`，随后由 CPU 执行 `memset` | 申请 GPU 可访问的主机固定内存 `workFifo`。开启 GDRCopy 工作队列时，这里仍是 CPU 准备工作描述符的地方 |
| `freeChannel` → `ncclCudaHostFree` | `cudaFreeHost` | 释放主机固定内存 `workFifo` |
| `setupLaunch` → `ncclGdrCudaCopy` | 无 | `gdr_copy_to_mapping` 在 CPU 上复制描述符。GPU 内核启动是后续步骤，由 NCCL 的启动代码调用 `cudaLaunchKernel` 等接口 |

例如 `cudaMemsetAsync` 清零的是 NCCL 刚申请的显存，`gdr_copy_to_mapping` 复制的是后续准备好的工作描述符。传统 GDRCopy 的复制和 CPU 读写路径里没有 `cudaMemcpy`、`cudaMemcpyAsync`、`cuMemcpy` 或 `cuMemcpyAsync`。 [分配与清零](../../src/include/alloc.h#L204-L223) · [主机内存申请与释放](../../src/include/alloc.h#L47-L74) · [GPU 内核启动](../../src/enqueue.cc#L291-L316) · [传统库复制实现](https://github.com/NVIDIA/gdrcopy/blob/v2.4/src/gdrapi.c#L771-L794)

### 3.3 GDRCopy 2.7 新增公开接口和 CUDA 驱动调用

下表补齐本次核对的 GDRCopy 2.7 公开头文件。NCCL 2.12.12 的默认动态包装层仍解析第 3.1 节的旧符号。这份新库在 `gdr_open` 里优先尝试 `gdrdrv`，打不开时可以尝试 DMA-BUF，也可以通过 `GDRCOPY_USE_DMABUF_MMAP=1` 直接选择 DMA-BUF。该快照的代码要求 CUDA 驱动报告版本至少为 13.3，并检查设备支持。 **NCCL 2.12.12 仍调用面向 `gdrdrv` 的旧 `gdr_driver_get_version` 和 `gdr_get_info`。** 在这份新库的 DMA-BUF 分支，`gdr_open` 保留 `fd = -1`，旧 `gdr_driver_get_version` 却断言 `fd > 0` 并对其执行 `ioctl`。因此不能把新版库具备 DMA-BUF 后端理解为这版 NCCL 已支持该组合。 [后端选择](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/gdrapi.c#L166-L228) · [旧版本查询入口](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/gdrapi.c#L1483-L1500) · [CUDA 驱动版本门槛](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/cuda_wrapper.c#L32-L34)

| GDRCopy 2.7 公开接口 | 底层实现 | CUDA 驱动 `cu*` 调用 |
| --- | --- | --- |
| `gdr_open` 的 DMA-BUF 分支 | `gdr_open_dmabuf_internal` → 加载 `libcuda.so`，初始化驱动并枚举设备能力 | `cuDriverGetVersion`、`cuGetProcAddress`、`cuInit`、`cuDeviceGetCount`、`cuDeviceGet`、`cuDeviceGetAttribute`（`CU_DEVICE_ATTRIBUTE_DMA_BUF_MMAP_SUPPORTED`） |
| `gdr_pin_buffer`、`gdr_pin_buffer_v2` 的 DMA-BUF 分支 | 两者经 `gdr_pin_buffer_internal` 进入 `gdr_pin_buffer_dmabuf`。查询指针归属和设备能力，导出 DMA-BUF 文件描述符 | `cuPointerGetAttribute`（`CU_POINTER_ATTRIBUTE_DEVICE_ORDINAL`）、`cuDeviceGet`、`cuDeviceGetAttribute`（DMA-BUF 映射和主机页表属性）、`cuCtxGetCurrent`、`cuMemGetHandleForAddressRange`（`CU_MEM_RANGE_HANDLE_TYPE_DMA_BUF_FD`）。线程没有当前上下文时还调用 `cuDevicePrimaryCtxRetain`、`cuCtxSetCurrent`，结束时还原并调用 `cuDevicePrimaryCtxRelease`。CUDA 驱动调用失败时，包装宏可调用 `cuGetErrorString`、`cuGetErrorName` |
| `gdr_pin_buffer_v2` 的 `gdrdrv` 分支 | 按驱动版本和参数选择 `GDRDRV_IOC_PIN_BUFFER_V2` 或旧的固定页面控制命令。内核按条件使用 `nvidia_p2p_get_pages` 或 `nvidia_p2p_get_pages_persistent` | 无 |
| `gdr_map_v2`，以及该版本中转调它的 `gdr_map` | 支持选择映射类型。传统后端按驱动版本先尝试映射类型控制，再对驱动文件描述符 `mmap`。DMA-BUF 后端对导出的文件描述符 `mmap` | 无 |
| `gdr_get_info_v2`（公开头文件中的 `gdr_get_info` 别名） | 传统后端通过 `ioctl(GDRDRV_IOC_GET_INFO_V2)` 或旧查询获取信息。DMA-BUF 后端读取库内记录的映射信息 | 无 |
| `gdr_get_callback_flag` | 传统后端调用 `ioctl(GDRDRV_IOC_GET_CB_FLAG)`。DMA-BUF 路径返回标志值 0 | 无 |
| `gdr_copy_to_mapping_v2`、`gdr_copy_from_mapping_v2` | CPU 执行映射区复制，参数可控制相应内存栅栏行为 | 无 |
| `gdr_copy_fence` | 按标志和映射类型执行 CPU 内存栅栏 | 无 |
| `gdr_get_attribute` | 查询后端和映射能力。传统后端按能力通过 `GDRDRV_IOC_GET_ATTR` 查询，部分属性由库直接判断 | 无 |
| `gdr_get_mapping_type_string` | 在库内把映射类型转换为字符串 | 无 |

这两条新库路径也没有由 `gdr_*` 函数调用的 `cuda*` 运行时接口。DMA-BUF 模式下的 `gdr_unmap` 使用 `munmap`，`gdr_unpin_buffer` 关闭导出的文件描述符，`gdr_close` 清理内部 CUDA 符号表和库句柄。传统后端在使用持久页面固定时可调用 `nvidia_p2p_put_pages_persistent`。普通页面固定的失效回调中可调用 `nvidia_p2p_free_page_table`。 [GDRCopy 2.7 完整公开头文件](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/include/gdrapi.h#L65-L233) · [CUDA 符号加载和设备属性](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/cuda_wrapper.c#L53-L317) · [导出文件描述符和清理上下文](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/gdrapi.c#L284-L354) · [错误查询宏](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/cuda_wrapper.h#L79-L100) · [GDRCopy 内核驱动](https://github.com/maxiaoxuxu/gdrcopy/blob/0d85ee38d696495592c1d589ab42e021d35cda61/src/gdrdrv/gdrdrv.c#L567-L600)

GDRCopy 的测试程序也是调用者。比如 v2.4 测试的常规分配分支调用 `cuMemAlloc`，按条件用 `cuPointerSetAttribute(..., CU_POINTER_ATTRIBUTE_SYNC_MEMOPS, …)` 设置同步内存操作属性，最后用 `cuMemFree` 释放。`copylat` 的 `-c` 选项单独跑 `cuMemcpy` 作为对照。这些调用位于 `tests/`，与库内通过 CPU 复制的路径各自执行。 [测试中的显存分配](https://github.com/NVIDIA/gdrcopy/blob/v2.4/tests/common.cpp#L49-L88) · [测试中的复制对照](https://github.com/NVIDIA/gdrcopy/blob/v2.4/tests/copylat.cpp#L168-L209)

## 4. GDRCopy 在哪里进入 NCCL 的通信流程

### 4.1 Channel 工作队列

`initChannel()` 总会先申请主机固定内存 `workFifo`，CPU 在其中组织工作描述符。如果进程级 `ncclGdrCopy` 有效且 `NCCL_GDRCOPY_FIFO_ENABLE=1`，再分配一个 GPU 显存队列。CPU 通过 `workFifoGdr` 访问这个显存队列，GPU 通过 `workFifoDev` 访问它。关闭映射时，`workFifoDev = workFifo`，GPU 读取原来的主机固定内存。 [Channel 初始化与释放](../../src/channel.cc#L98-L107)

`setupLaunch()` 从 `first = (workFifoTail - workCount) % NCCL_MAX_OPS` 开始，对本轮的 `workCount` 个工作槽计算 `elem = (first + i) % NCCL_MAX_OPS`，逐个把 `workFifo[elem]` 复制到 `workFifoGdr[elem]`。每次复制的单位是一个 `ncclWork`。GPU 内核的队列读取路径将 `workFifoDev[workFifoIx]` 载入共享内存，并在主机队列槽位上写回 `ncclWorkTypeUnused`。当第一个工作项作为 `first` 内核参数且有效时，首个线程块可跳过这次队列加载。 [主机提交](../../src/enqueue.cc#L514-L554) · [GPU 内核加载和标记槽位](../../src/collectives/device/common.h#L565-L607)

### 4.2 NET 和 CollNet 的进度字段

| 阶段 | 发送连接 | 接收连接 |
| --- | --- | --- |
| Proxy 建立映射 | 申请一个 `uint64_t`，CPU 地址赋给 `resources->gdcSync` | 申请两个 `uint64_t`。同步开启时令 `gdcSync = cpuPtr`，刷新开启时令 `gdcFlush = cpuPtr + 1` |
| GPU 连接接收地址 | `sendConnect()` 从 `map->mems[NCCL_NET_MAP_GDCMEM].gpuPtr` 取 GPU 地址并赋给 `send->conn.head` | `recvConnect()` 同样取第一个字段的 GPU 地址并赋给 `recv->conn.tail`。第二个字段只供 CPU 刷新时读取 |
| Proxy 发布进度 | 写入 `gdcSync`，按共享或独占网络缓冲区的路径发布可用进度 | 写入 `gdcSync`，发布接收进度 |
| 没有同步映射 | 写 `sendMem->head` | 写 `recvMem->tail` |

NET 的发送映射还要求 `map->sameProcess`，根据 Proxy 所在 rank 与请求 rank 的 `pidHash` 判断。NET 接收路径直接拒绝跨进程 Proxy，并在 `ncclGdrCopy` 有效时申请两个字段。CollNet 的对应申请代码省去了 NET 的这个 `sameProcess` 判断。同步字段的写入使用 CPU 存储指令，走映射时紧随 `wc_store_fence()` 来发布写合并区域中的写入。GPU 的 Simple 原语从连接的 `head` 或 `tail` 取进度指针。 [NET 发送地址](../../src/transport/net.cc#L1668-L1742) · [NET 接收地址](../../src/transport/net.cc#L1962-L2029) · [NET 连接字段与发布](../../src/transport/net.cc#L869-L876) · [接收连接字段](../../src/transport/net.cc#L951-L960) · [GPU 原语读取指针](../../src/collectives/device/prims_simple.h#L1006-L1018) · [CollNet 发送映射](../../src/transport/coll_net.cc#L1369-L1387) · [CollNet 接收映射](../../src/transport/coll_net.cc#L1532-L1553)

释放发生在 `freeChannel()` 或连接的 `sendProxyFree()`、`recvProxyFree()`。源码细节是 NET 和 CollNet 接收端都由同步分支填充 `GDCMEM.cpuPtr`，而释放代码用该指针判断是否调用 `ncclGdrCudaFree`。按这版分支的代码，若关闭同步但成功申请了接收映射，即使开启刷新使 `gdcFlush` 有值，接收释放路径也会跳过这次 `gdrDesc` 的清理。 [NET 接收释放条件](../../src/transport/net.cc#L2222-L2223) · [CollNet 接收释放条件](../../src/transport/coll_net.cc#L1700-L1701)

### 4.3 GPUDirect RDMA 接收数据何时刷新

![接收刷新流程。Proxy 检查接收完成。满足刷新条件时，CPU 读取 gdcFlush，或调用网络后端刷新。随后发布接收进度。](visuals/gdr-recv-flush.png)

- **NET 进入条件。** `recvProxyProgress()` 确认接收后，`totalSize > 0 && p == NCCL_PROTO_SIMPLE && useGdr` 才进入刷新分支。若 `gdcFlush` 有值，x86-64 CPU 通过 `mov (%0), %%eax` 从这个映射地址读取 4 字节，以触发一次 PCIe 读。其他架构进入该分支时返回 `ncclInternalError`。若 `gdcFlush` 为空，调用 `ncclNetIflush`。如果后端返回刷新请求，则在发布新的 `recvTail` 前先用 `ncclNetTest` 检查该请求完成。 [NET 刷新和进度发布](../../src/transport/net.cc#L3308-L3440)
- **CollNet 进入条件。** 接收进度函数先限制协议为 Simple，随后在 `reqFifo[group][buffSlot].size > 0 && resources->useGdr` 时刷新。有 `gdcFlush` 时也使用 x86-64 的 CPU 映射读，否则调用集合网络后端的 `collNetIflush`。 [CollNet 协议检查](../../src/transport/coll_net.cc#L2241-L2252) · [CollNet 刷新条件和后端调用](../../src/transport/coll_net.cc#L2375-L2404)
- **内置 InfiniBand 后端。** `ncclNetIflush` 落到 `ncclIbIflush` 时，如果刷新已启用且存在有效缓冲区，就通过专用队列对对最后一个有效接收缓冲区提交 `IBV_WR_RDMA_READ`，目的地是已注册的主机临时位置，读取长度为 1 字节。这里的主动读取者是网卡，`gdcFlush` 路径的主动读取者是 CPU。 [专用资源和读长度](../../src/transport/net_ib.cc#L2306-L2326) · [提交刷新读取请求](../../src/transport/net_ib.cc#L3587-L3644)

## 5. 开关与运行日志

| 环境变量 | 默认值 | 在 NCCL 2.12.12 中控制什么 |
| --- | ---: | --- |
| `NCCL_GDRCOPY_ENABLE` | 0 | 设为 1 才尝试加载库和初始化 GDRCopy |
| `NCCL_GDRCOPY_FIFO_ENABLE` | 1 | 全局句柄有效时，Channel 可使用显存中的工作队列 |
| `NCCL_GDRCOPY_SYNC_ENABLE` | 1 | 在符合连接条件时，通过 CPU 映射发布发送和接收进度 |
| `NCCL_GDRCOPY_FLUSH_ENABLE` | 0 | 为接收刷新保留映射读地址，在相应的 GDR 接收条件下使用 |
| `NCCL_GDR_FLUSH_DISABLE` | 0 | 内置 InfiniBand 后端的刷新资源和请求开关 |

在进程启动前设置开关。使用 `NCCL_DEBUG=INFO` 与 `NCCL_DEBUG_SUBSYS=INIT,NET` 时，`GDRCOPY enabled library … driver …` 表示进程建立了 GDRCopy 句柄。网卡能力日志 `GPU Direct RDMA Disabled for HCA … (no module)` 来自内置 InfiniBand 后端。判断某条连接是否真正直连 GPU 显存，继续追踪 `req.useGdr` 和缓冲区注册时选择的 `NCCL_PTR_CUDA`。 [总开关](../../src/init.cc#L97-L127) · [工作队列开关](../../src/channel.cc#L17) · [同步和刷新开关](../../src/transport/net.cc#L579-L586) · [NCCL 初始化日志](../../src/include/gdrwrap.h#L603-L618) · [网络注册](../../src/transport/net.cc#L2032-L2043)
