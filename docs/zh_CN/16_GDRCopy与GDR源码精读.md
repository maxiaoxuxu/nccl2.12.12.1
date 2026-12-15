# NCCL 2.12.12：GDRCopy 使用流程与 GDR 的区别

> 分析对象：本仓库 NCCL 2.12.12，代码分析分支 **nccl-2.12.12-codex**。  
> 本文按实际源码调用关系整理，不把 GDRCopy、GPUDirect RDMA、CUDA Host Mapping 和 verbs MR 混为一谈。

## 先看结论

NCCL 2.12.12 中，GDRCopy 不是网络数据传输协议，也不是 GPUDirect RDMA 的另一个名字。它主要让 **CPU 获得 GPU 显存的一份 CPU 可访问映射地址**，从而让 CPU 能低延迟地读写少量 GPU 内存。

本版本中能明确追到三类用途：

1. **Channel 工作队列**：CPU 把本次通信的 ncclWork 工作描述符写入 GPU 显存中的 work FIFO，GPU Kernel 再读取。
2. **NET Proxy 同步**：CPU Proxy 通过映射地址更新 GPU 可见的 head、tail 进度值。
3. **NET / CollNet 接收刷新**：在启用相应选项时，CPU 对映射地址执行 PCIe Read，帮助确保网卡通过 GDR DMA 写入 GPU 的数据对 GPU 可见。

而 GDR（这里指 GPUDirect RDMA）解决的是另一件事：**让 NIC 直接 DMA 访问 GPU 显存，避免网络数据先经过普通 Host Buffer**。

| 对比 | GDR / GPUDirect RDMA | GDRCopy |
| --- | --- | --- |
| 谁访问 GPU 显存 | NIC 网卡 | CPU |
| 主要目的 | 网络 Payload 直接进出 GPU 显存 | CPU 低延迟访问 GPU 显存中的小块数据 |
| 主要机制 | Peer Memory、verbs 内存注册、RDMA | GPU 显存 Pin、CPU Map、GDRCopy API |
| 典型数据 | AllReduce、AlltoAll 等通信数据片 | 工作描述符、head/tail、flush 控制访问 |
| 是否创建 IB QP | 由网络连接创建，与 GDR 能力配合 | GDRCopy 本身不创建 QP |
| 是否创建 verbs MR | NIC 访问的缓冲区需要注册 MR | GDRCopy 的 gdr_pin_buffer 不是 ibv_reg_mr |
| 是否必须同时启用 | 不要求 GDRCopy | 不要求 NIC GDR |

**最重要的判断：GDRCopy 可以在 NIC GDR 不可用时用于工作队列和同步优化；NIC GDR 也可以在没有 GDRCopy 时工作，只是使用普通同步路径和网络后端的 flush 路径。**

---

## 1. 先把两条访问路径分开

### 1.1 GDR：网卡直接访问 GPU 显存

例如 rank 0 向 rank 1 发送一块 GPU 数据。开启 GDR 后，发送端 NIC 可以直接读取本地 GPU 显存，接收端 NIC 可以直接写入对端 GPU 显存。

~~~mermaid
flowchart LR
  A["GPU 0 HBM"] -->|"NIC DMA 读取"| B["NIC 0"]
  B --> C["网络"]
  C --> D["NIC 1"]
  D -->|"NIC DMA 写入"| E["GPU 1 HBM"]
  P["CPU Proxy"] -.->|"提交 verbs 请求、检查完成"| B
  P -.->|"管理接收进度"| D
~~~

CPU Proxy 仍然可能负责提交网络请求和检查完成状态。GDR 省掉的是网络 Payload 经普通 Host Buffer 中转的步骤，不代表 CPU Proxy 一定消失。

源码入口：

- [ncclIbGdrSupport](../../src/transport/net_ib.cc#L864)：检查 GDR 所需的 Peer Memory 内核模块。
- [ncclIbGetProperties](../../src/transport/net_ib.cc#L927)：成功时把 NCCL_PTR_CUDA 加入网卡的 ptrSupport。
- [ncclIbRegMr](../../src/transport/net_ib.cc#L2616)：网络后端注册后续要让 NIC 访问的内存。
- [ncclTopoCheckGdr](../../src/transport/net.cc#L553)：进一步结合 GPU/NIC 能力、拓扑距离和方向策略，决定这条连接的 req.useGdr。

注意：ncclIbGdrSupport() 只是 Peer Memory 模块存在性检查，不代表每条连接一定使用 GDR；实际是否使用还要经过 ncclTopoCheckGdr() 等后续判断。

### 1.2 GDRCopy：CPU 直接访问 GPU 显存映射

GDRCopy 建立的是 CPU 地址和 GPU 显存之间的映射关系。CPU 得到一个可以访问该 GPU 内存区域的地址；GPU 仍然使用自己的设备地址访问同一块底层显存。

~~~mermaid
flowchart TB
  A["CPU Proxy / NCCL Host"] -->|"CPU load / store 或 GDRCopy copy API"| B["CPU 映射地址：cpuPtr"]
  B <-->|"映射到同一块底层显存"| C["GPU 显存"]
  C -->|"GPU 设备地址：gpuPtr"| D["GPU Kernel"]
~~~

这里的 cpuPtr 和 gpuPtr 是**两个地址视图**，不是两份内容不同的缓冲区：

- CPU 通过 cpuPtr 访问。
- GPU Kernel 通过 gpuPtr 访问。
- 两个地址最终对应同一块 GPU 显存区域。

GDRCopy 不会因此让 CPU 执行 GPU Kernel，也不意味着 CPU 能像访问普通 Host DRAM 一样访问整张 GPU 的全部显存。它针对的是经过 Pin 和 Map 的指定区域。

源码入口：[gdrwrap.h](../../src/include/gdrwrap.h#L569)。

---

## 2. GDRCopy 怎样初始化：从 ncclInit 到 libgdrapi.so

### 2.1 初始化调用顺序

NCCL 2.12.12 在进程级初始化时尝试初始化 GDRCopy，而不是每创建一个 communicator 都重新加载一次。

~~~mermaid
flowchart TD
  A["ncclInit()"] --> B["initEnv()"]
  B --> C["initGdrCopy()"]
  C --> D{"NCCL_GDRCOPY_ENABLE == 1 ?"}
  D -->|"否：默认路径"| E["ncclGdrCopy 保持 NULL"]
  D -->|"是"| F["ncclGdrInit()"]
  F --> G["wrap_gdr_symbols()"]
  G --> H["dlopen libgdrapi.so"]
  H --> I["dlsym 加载 gdr_* 函数"]
  I --> J["gdr_open()"]
  J --> K["检查 libgdrapi 和 gdrdrv 版本"]
  K --> L{"版本均不低于 2.1 ?"}
  L -->|"是"| M["ncclGdrCopy 保存 gdr_t 句柄"]
  L -->|"否 / 初始化失败"| N["返回 NULL，后续使用普通回退路径"]
~~~

源码依据：

- [NCCL_GDRCOPY_ENABLE 与 ncclGdrCopy](../../src/init.cc#L97-L127)
- [ncclInit 调用 initGdrCopy](../../src/init.cc#L180-L190)
- [ncclGdrInit 版本检查](../../src/include/gdrwrap.h#L569-L600)

### 2.2 NCCL_GDRCOPY_ENABLE 默认为什么没有生效

源码定义：

~~~cpp
NCCL_PARAM(GdrCopyEnable, "GDRCOPY_ENABLE", 0);
gdr_t ncclGdrCopy = NULL;

ncclResult_t initGdrCopy() {
  if (ncclParamGdrCopyEnable() == 1) {
    ncclGdrCopy = ncclGdrInit();
  }
  return ncclSuccess;
}
~~~

这里有三个容易混淆的点：

1. NCCL_GDRCOPY_ENABLE 默认值为 0，所以默认不初始化 GDRCopy。
2. 即使设置为 1，仍然要成功加载库、打开驱动并通过版本检查，ncclGdrCopy 才会变成有效句柄。
3. initGdrCopy() 最后仍返回 ncclSuccess。GDRCopy 是可选优化；初始化失败时 ncclGdrCopy 保持 NULL，调用位置通过判断这个指针决定是否走普通路径。

因此，**NCCL 初始化成功不等于 GDRCopy 已经启用**。

### 2.3 libgdrapi.so 和 gdrdrv 分别是什么

默认编译路径在 [src/misc/gdrwrap.cc](../../src/misc/gdrwrap.cc#L173-L370) 中动态加载 GDRCopy API：

1. dlopen("libgdrapi.so", RTLD_NOW) 打开用户态 GDRCopy 库。
2. dlsym() 找到 gdr_open、gdr_close、gdr_pin_buffer、gdr_unpin_buffer、gdr_get_info、gdr_map、gdr_unmap、版本查询和 copy 函数。
3. gdr_open() 打开 GDRCopy 驱动接口，得到 gdr_t 句柄。
4. ncclGdrInit() 分别查询 GDRCopy 用户态库版本和 gdrdrv 驱动版本。
5. 本版本要求两者都不低于 2.1。

这些接口由 wrap_gdr_* 函数包装，并通过 gdrLock 串行化 GDRCopy API 调用。源码默认使用动态加载方式；gdrwrap.h 中的 GDR_DIRECT 是可选的直接链接编译路径。

**不要把这两个驱动体系混为一谈：**

- GDRCopy 侧：libgdrapi.so + gdrdrv。
- 内置 IB 的 GPUDirect RDMA 侧：ncclIbGdrSupport() 检查 nv_peer_mem 或 nvidia-peermem。

---

## 3. GDRCopy 怎样申请一块 GPU 显存并映射给 CPU

这是理解 GDRCopy 的核心。重点看 ncclGdrCudaCalloc()。

源码：[src/include/gdrwrap.h](../../src/include/gdrwrap.h#L360-L804)。

### 3.1 ncclGdrCudaCalloc 的输入和输出

函数原型：

~~~cpp
template <typename T>
static ncclResult_t ncclGdrCudaCalloc(
    T** ptr, T** devPtr, size_t nelem, void** gdrHandle);
~~~

| 参数 | 谁传入 | 函数返回后代表什么 |
| --- | --- | --- |
| ptr | CPU 侧输出指针地址 | CPU 可访问的 GDRCopy 映射地址 |
| devPtr | GPU 侧输出指针地址；可以为空 | GPU Kernel 使用的设备地址 |
| nelem | 申请的 T 类型元素数量 | 决定逻辑申请字节数，计算为 sizeof(T) × nelem |
| gdrHandle | 描述符输出地址 | 保存本次显存分配、Pin、Map 的资源信息，释放时使用 |

注意：ptr 和 devPtr 都是输出参数。传入的是它们的地址，函数内部负责把真正的 CPU 地址和 GPU 地址写回去。

### 3.2 申请和映射的完整步骤

~~~mermaid
flowchart TD
  A["输入 nelem、T"] --> B["mapSize = sizeof(T) * nelem"]
  B --> C["向上对齐到 GPU_PAGE_SIZE"]
  C --> D["ncclCudaCalloc 分配 GPU 显存"]
  D --> E["计算 64 KiB 对齐的 alignedAddr"]
  E --> F["gdr_pin_buffer：固定 GPU 显存区域"]
  F --> G["gdr_map：建立 CPU 映射"]
  G --> H["gdr_get_info：查询映射信息"]
  H --> I["计算 off，修正映射起始偏移"]
  I --> J["创建 gdr_mem_desc_t"]
  J --> K["输出 ptr = CPU 映射地址"]
  J --> L["输出 devPtr = GPU 设备地址"]
  J --> M["输出 gdrHandle = 资源描述符"]
~~~

逐步解释：

**第一步：计算申请大小**

~~~cpp
mapSize = sizeof(T) * nelem;
ALIGN_SIZE(mapSize, GPU_PAGE_SIZE);
~~~

源码定义 GPU_PAGE_SHIFT = 16，因此：

\[
GPU\_PAGE\_SIZE = 2^{16} = 65536\ \text{Bytes}
\]

也就是 64 KiB。

即使业务只需要一个 uint64_t（8 Bytes），GDRCopy 映射长度也至少按 64 KiB 对齐。

**第二步：分配 GPU 显存**

~~~cpp
ncclCudaCalloc(&devMem, mapSize + GPU_PAGE_SIZE - 1);
~~~

ncclCudaCalloc 最终使用 cudaMalloc 分配 GPU 显存，并完成清零。

为什么要额外申请 GPU_PAGE_SIZE - 1？

因为 cudaMalloc 返回的 devMem 不一定正好满足这里要求的 64 KiB 对齐。多申请一些空间后，代码才能在这段分配范围内找到 64 KiB 对齐的起始地址。

**第三步：计算对齐地址**

~~~cpp
uint64_t alignedAddr =
    (((uint64_t)devMem) + GPU_PAGE_OFFSET) & GPU_PAGE_MASK;
size_t align = alignedAddr - (uint64_t)devMem;
~~~

- devMem：cudaMalloc 返回的原始 GPU 地址。
- alignedAddr：向上对齐后的 GPU 地址。
- align：原始地址到对齐地址之间的偏移。

**第四步：固定 GPU 显存区域**

~~~cpp
wrap_gdr_pin_buffer(
    ncclGdrCopy, alignedAddr, mapSize, 0, 0, &mh);
~~~

gdr_pin_buffer() 将指定 GPU 地址范围交给 GDRCopy 驱动固定，并返回 gdr_mh_t 句柄 mh。

这里的 Pin 是 GDRCopy 的显存映射准备步骤，**不是 verbs 的 ibv_reg_mr()**。

**第五步：建立 CPU 映射**

~~~cpp
wrap_gdr_map(ncclGdrCopy, mh, &gdrMap, mapSize);
wrap_gdr_get_info(ncclGdrCopy, mh, &info);
ssize_t off = info.va - alignedAddr;
~~~

- gdrMap：GDRCopy 返回的 CPU 映射基地址。
- info.va：驱动查询到的映射虚拟地址信息。
- off：映射地址需要修正的偏移。

**第六步：记录资源并返回两个地址**

~~~cpp
*ptr = (T *)((char *)gdrMap + off);
if (devPtr)
  *devPtr = (T *)(devMem + off + align);
*gdrHandle = md;
~~~

此时得到两个访问入口：

| 地址 | 谁使用 | 作用 |
| --- | --- | --- |
| ptr | CPU | CPU 访问映射区域 |
| devPtr | GPU | GPU Kernel 访问设备显存 |
| gdrHandle | 释放逻辑 | 记录如何解除映射、Pin 和释放原始显存 |

### 3.3 gdr_mem_desc_t 为什么需要保存这些字段

源码定义：

~~~cpp
typedef struct gdr_mem_desc {
  void *gdrDevMem;
  void *gdrMap;
  size_t gdrOffset;
  size_t gdrMapSize;
  gdr_mh_t gdrMh;
} gdr_mem_desc_t;
~~~

| 字段 | 含义 | 为什么需要保存 |
| --- | --- | --- |
| gdrDevMem | cudaMalloc 返回的原始 GPU 地址 | 最后调用 cudaFree 时必须释放原始分配地址，不能拿对齐后的地址替代 |
| gdrMap | GDRCopy 返回的 CPU 映射基地址 | gdr_unmap() 需要知道当初建立的映射 |
| gdrOffset | 映射偏移与对齐偏移的组合 | 记录 CPU/GPU 地址修正关系，便于诊断 |
| gdrMapSize | 实际 Pin、Map 的长度 | 解除映射时必须使用对应长度 |
| gdrMh | gdr_pin_buffer 返回的句柄 | gdr_unmap、gdr_unpin_buffer 都需要这个句柄 |

**举一个实际大小的例子：**

假设 T = uint64_t、nelem = 1：

- 业务逻辑只需要 8 Bytes。
- mapSize 对齐后是 64 KiB。
- cudaMalloc 申请量为 64 KiB + 64 KiB - 1，即 131071 Bytes。
- GDRCopy Pin、Map 的范围是对齐后的 64 KiB。

因此不能简单地把 GDRCopy 的显存占用理解成业务字段本身的 8 Bytes。实际还存在页对齐和额外分配空间。

### 3.4 ncclGdrCudaCopy 和 ncclGdrCudaFree

复制函数：

~~~cpp
static ncclResult_t ncclGdrCudaCopy(
    void *gdrHandle, T* dst, T* src, size_t nelem) {
  gdr_mem_desc_t *md = (gdr_mem_desc_t*)gdrHandle;
  NCCLCHECK(wrap_gdr_copy_to_mapping(
      md->gdrMh, dst, src, nelem * sizeof(T)));
  return ncclSuccess;
}
~~~

这里：

- dst：CPU 可访问的 GDRCopy 映射地址。
- src：普通 CPU 源地址。
- nelem × sizeof(T)：本次复制的字节数。

这不是 NIC RDMA，也不是 cudaMemcpyAsync。它通过 GDRCopy 的 copy_to_mapping 接口，把 CPU 数据写入映射的 GPU 显存。

释放函数：

~~~cpp
static ncclResult_t ncclGdrCudaFree(void* gdrHandle) {
  gdr_mem_desc_t *md = (gdr_mem_desc_t*)gdrHandle;
  NCCLCHECK(wrap_gdr_unmap(ncclGdrCopy, md->gdrMh, md->gdrMap, md->gdrMapSize));
  NCCLCHECK(wrap_gdr_unpin_buffer(ncclGdrCopy, md->gdrMh));
  CUDACHECK(cudaFree(md->gdrDevMem));
  free(md);
  return ncclSuccess;
}
~~~

释放顺序：

1. gdr_unmap：撤销 CPU 映射。
2. gdr_unpin_buffer：解除显存 Pin。
3. cudaFree：释放原始 GPU 显存。
4. free：释放资源描述符。

每次 ncclGdrCudaFree() 释放的是这一份映射分配；它不等于关闭进程级的 ncclGdrCopy 全局句柄。

---

## 4. 用途一：GDRCopy 怎样优化 Channel 的 work FIFO

这是 NCCL 2.12.12 中非常重要的一条路径。

### 4.1 先理解 work FIFO 保存什么

work FIFO 保存的是 NCCL 要交给 GPU Kernel 执行的工作描述符，例如本次操作的类型、用户输入地址、用户输出地址和数据量。

它不是 AllReduce 或 AlltoAll 的完整 Payload 缓冲区。

### 4.2 initChannel 怎样申请两份内存

源码：[src/channel.cc](../../src/channel.cc#L66-L110)。

初始化时首先执行：

~~~cpp
ncclCudaHostCalloc(&channel->workFifo, NCCL_MAX_OPS);
~~~

这份 workFifo 是 CPU 填写工作的 Host Buffer，并且通过 cudaHostAllocMapped 申请为 GPU 可访问的固定主机内存。

然后判断：

~~~cpp
if (ncclGdrCopy != NULL &&
    ncclParamGdrCopyFifoEnable() == 1) {
  ncclGdrCudaCalloc(
      &channel->workFifoGdr,
      &channel->workFifoDev,
      NCCL_MAX_OPS,
      &channel->gdrMemDesc);
} else {
  channel->workFifoDev = channel->workFifo;
}
~~~

| 变量 | 指向哪里 | 谁使用 |
| --- | --- | --- |
| workFifo | Host 固定内存 | CPU 填写 ncclWork |
| workFifoGdr | GPU 显存的 CPU 映射地址 | CPU 通过 GDRCopy 把工作描述符写入 GPU 显存 |
| workFifoDev | GPU 设备地址 | GPU Kernel 从这里读取工作描述符 |
| gdrMemDesc | GDRCopy 资源描述符 | freeChannel 释放映射和显存 |

为什么启用 GDRCopy 后仍然保留 workFifo？

因为 CPU 仍然先在 workFifo 中组织工作描述符，再把本轮需要提交的工作项复制到 GPU 显存中的 FIFO。它是 Host 侧的工作准备区，不是多余的网络 Payload 缓冲区。

### 4.3 setupLaunch 怎样把工作描述符复制到 GPU 显存

源码：[src/enqueue.cc](../../src/enqueue.cc#L456-L560)。

setupLaunch() 在提交 GPU 工作前检查 channel->gdrMemDesc：

~~~cpp
if (channel->gdrMemDesc) {
  uint64_t first =
      (channel->workFifoTail - channel->workCount) % NCCL_MAX_OPS;
  uint64_t nelems = channel->workCount;

  for (int i = 0; i < nelems; i++) {
    int elem = (first + i) % NCCL_MAX_OPS;
    ncclGdrCudaCopy(
        channel->gdrMemDesc,
        channel->workFifoGdr + elem,
        channel->workFifo + elem,
        1);
  }
}
~~~

逐项解释：

1. first：本轮工作队列的第一个有效槽位。
2. nelems：本轮实际要提交的工作项数量，也就是 workCount。
3. elem：把单调递增的工作序号折回 NCCL_MAX_OPS 深度的环形队列下标。
4. dst：workFifoGdr + elem，GPU 显存对应的 CPU 映射地址。
5. src：workFifo + elem，CPU 刚刚填写的工作描述符。
6. nelem 参数为 1：每次复制一个 ncclWork，而不是复制整个 Payload。

~~~mermaid
sequenceDiagram
  participant CPU as Host / CPU
  participant HF as workFifo（Host 固定内存）
  participant GM as workFifoGdr（GPU 显存的 CPU 映射）
  participant GPU as GPU Kernel
  CPU->>HF: 写入 ncclWork 工作描述符
  CPU->>CPU: setupLaunch 计算 first、workCount、elem
  CPU->>GM: ncclGdrCudaCopy / gdr_copy_to_mapping
  GM->>GPU: 同一块显存通过 GPU 设备地址可见
  GPU->>GPU: 从 workFifoDev 读取工作描述符
  GPU->>GPU: 根据描述符执行通信任务
~~~

如果 GDRCopy 没有启用，channel->workFifoDev = channel->workFifo，GPU 直接从 GPU 可访问的 Host 固定内存读取工作描述符。

如果启用了 GDRCopy FIFO，GPU 则从 GPU 显存中的工作队列读取。

**因此这条路径优化的是 CPU 向 GPU 提交工作描述符的方式，不是把用户张量数据通过 GDRCopy 搬运。**

---

## 5. 用途二：GDRCopy 怎样优化 NET Proxy 的 head / tail 同步

这一部分需要把 Proxy 侧的 CPU 地址和 GPU 侧的连接地址放在一起看。

### 5.1 先认识三个资源字段

源码：[src/transport/net.cc](../../src/transport/net.cc#L203-L352)。

| 字段 | 所属结构体 | 作用 |
| --- | --- | --- |
| gdcSync | sendResources / recvResources | CPU Proxy 更新 GPU 可见进度值时使用的 CPU 映射地址 |
| gdcFlush | recvResources | CPU 执行 PCIe Read 时使用的第二个映射地址 |
| gdrDesc | sendResources / recvResources | 记录这一份 GDRCopy 分配的资源描述符，释放时传给 ncclGdrCudaFree |

另外，connectMapMem 中保存：

- cpuPtr：CPU 访问地址。
- gpuPtr：GPU 访问地址。
- size：这项映射要交给连接视图的字节数。

NCCL_NET_MAP_GDCMEM = 4，是 connectMap.mems 数组中的 GDRCopy 映射槽位；它不是网络 Payload 缓冲区，也不是 MR 数组。

### 5.2 发送方向：Proxy 更新 send head

源码：[sendProxyConnect](../../src/transport/net.cc#L1607-L1740)。

当满足以下条件时，发送 Proxy 建立 GDRCopy 同步区域：

- ncclGdrCopy 不为空。
- map->sameProcess 为真。
- NCCL_GDRCOPY_SYNC_ENABLE 为真。

map->sameProcess 不是随意设置的开关：源码根据本端 rank 与 peer rank 的 pidHash 是否相同来计算。只有同一进程内，返回的 CPU 映射地址才可由当前 Proxy 直接使用。计算位置见 [sendProxyConnect](../../src/transport/net.cc#L1668)。

关键代码：

~~~cpp
uint64_t *cpuPtr, *gpuPtr;
ncclGdrCudaCalloc(&cpuPtr, &gpuPtr, 1, &resources->gdrDesc);

resources->gdcSync = cpuPtr;

struct connectMapMem* gdcMem =
    map->mems + NCCL_NET_MAP_GDCMEM;
gdcMem->cpuPtr = (char*)cpuPtr;
gdcMem->gpuPtr = (char*)gpuPtr;
gdcMem->size = sizeof(uint64_t);
~~~

这里分配一个 uint64_t 逻辑控制字段：

- CPU Proxy 保存 cpuPtr 到 resources->gdcSync。
- GPU 地址 gpuPtr 放进 connectMap 的 GDCMEM 槽位。
- connectMap 返回给 rank 侧后，sendConnect() 将 GPU 地址设置到 send->conn.head。

源码：[sendConnect](../../src/transport/net.cc#L815-L885)。

连接建立后，GPU Kernel 访问的是 send->conn.head 指向的 GPU 地址；CPU Proxy 访问的是 resources->gdcSync 指向的 CPU 映射地址。

发送 Proxy 推进时：

~~~cpp
volatile uint64_t* sendHead =
    resources->gdcSync
      ? resources->gdcSync
      : &resources->sendMem->head;

*sendHead = sub->base + sub->posted - NCCL_STEPS;

if (resources->gdcSync)
  wc_store_fence();
~~~

源码位置：[sendProxyProgress](../../src/transport/net.cc#L2411-L2510)。

含义：

1. 如果有 gdcSync，就不再通过普通 sendMem->head 地址发布这个进度值。
2. CPU 直接写 GDRCopy 映射地址。
3. wc_store_fence() 确保写合并内存中的写入按要求发布。
4. GPU 通过 send->conn.head 观察同一块 GPU 显存中的进度值。

### 5.3 接收方向：Proxy 更新 recv tail

源码：[recvProxyConnect](../../src/transport/net.cc#L1898-L2030)。

接收方向在 GDRCopy 可用且 map->sameProcess 为真时，申请两个 uint64_t：

~~~cpp
uint64_t *cpuPtr, *gpuPtr;
ncclGdrCudaCalloc(&cpuPtr, &gpuPtr, 2, &resources->gdrDesc);

if (ncclParamGdrCopySyncEnable()) {
  resources->gdcSync = cpuPtr;

  struct connectMapMem* gdcMem =
      map->mems + NCCL_NET_MAP_GDCMEM;
  gdcMem->cpuPtr = (char*)cpuPtr;
  gdcMem->gpuPtr = (char*)gpuPtr;
  gdcMem->size = sizeof(uint64_t);
}

if (ncclParamGdrCopyFlushEnable())
  resources->gdcFlush = cpuPtr + 1;
~~~

这里有一个非常关键的细节：

| 位置 | 用途 | 是否交给 GPU 连接 |
| --- | --- | --- |
| cpuPtr[0] | gdcSync，同步进度 | 是，gpuPtr 对应地址被交给 recv->conn.tail |
| cpuPtr[1] | gdcFlush，接收刷新 | 否，只供 CPU Proxy 访问 |

为什么只把第一个 uint64_t 放进 GDCMEM？

因为 GPU Kernel 需要的是接收进度 tail；第二个字段只是 CPU 为了触发 PCIe Read 而准备的刷新位置，GPU 连接结构不需要它。

rank 侧 recvConnect() 选择：

~~~cpp
void* gdcMem =
    map->mems[NCCL_NET_MAP_GDCMEM].gpuPtr;

recv->conn.tail =
    gdcMem ? (uint64_t*)gdcMem : &recvMem->tail;
~~~

源码：[recvConnect](../../src/transport/net.cc#L927-L967)。

接收 Proxy 推进时：

~~~cpp
volatile uint64_t* recvTail =
    resources->gdcSync
      ? resources->gdcSync
      : &resources->recvMem->tail;

*recvTail = sub->base + sub->transmitted;

if (resources->gdcSync)
  wc_store_fence();
~~~

源码：[recvProxyProgress](../../src/transport/net.cc#L2976-L3410)。

这与发送方向是同一类优化：CPU Proxy 通过 CPU 映射地址更新 GPU 可见的进度字段，GPU Kernel 通过 GPU 地址读取。

---

## 6. 用途三：GDRCopy 怎样参与接收数据的可见性刷新

这部分特别容易与 GDR 本身混淆。

### 6.1 为什么 NIC 接收完成后还要考虑 flush

在 GDR 接收路径中，NIC 直接把数据 DMA 写进 GPU 显存。

但是，网络后端报告接收请求完成，与 GPU 后续读取数据之间还涉及设备内存可见性和写入顺序问题。NCCL 在特定路径上会执行 flush，确保 GPU 后续读取时看到已经接收的数据。

这不是重新复制整个 Payload，而是为了建立正确的可见性条件。

### 6.2 GDRCopy flush 的执行方式

接收 Proxy 建链时，如果：

- NCCL_GDRCOPY_ENABLE 已经成功初始化；
- NCCL_GDRCOPY_FLUSH_ENABLE 为 1；

就会把第二个 uint64_t 的 CPU 映射地址保存到 resources->gdcFlush。

接收进度推进时，源码在满足：

- totalSize > 0；
- p == NCCL_PROTO_SIMPLE；
- useGdr 为真；

的情况下执行：

~~~cpp
if (resources->gdcFlush) {
#if defined (__x86_64__)
  asm volatile (
      "mov (%0), %%eax"
      :: "l"(resources->gdcFlush) : "%eax");
#else
  WARN("NET: GDR Flush only supported on x86_64");
  return ncclInternalError;
#endif
} else {
  // 调用网络后端 ncclNetIflush()
}
~~~

源码：[recvProxyProgress 的 GDR Flush 分支](../../src/transport/net.cc#L3274-L3345)。

这条汇编指令从 CPU 的 GDRCopy 映射地址读取一个值。它不是为了得到业务数据，而是强制发起一次对 GPU 显存映射区域的 PCIe Read，以实现源码要求的刷新动作。

注意：这个 GDRCopy flush 分支在本版本中只支持 x86-64；其他架构进入该分支会返回 ncclInternalError。

### 6.3 不使用 GDRCopy flush 时怎么办

如果 resources->gdcFlush 为空，NCCL 仍然可以调用网络后端的 ncclNetIflush()。

内置 IB 后端的 ncclIbIflush() 会使用专门的 gpuFlush 资源：

1. ncclIbAccept() 在支持 GDR 且没有禁用 IB GDR Flush 时，准备一个 Host dummy buffer。
2. 为 dummy buffer 注册 host MR。
3. 建立专用 flush QP。
4. ncclIbIflush() 对最后一个有效接收缓冲提交 IBV_WR_RDMA_READ。
5. RDMA Read 从接收 GPU 缓冲读取少量数据到 dummy Host Buffer，借此完成后端需要的刷新动作。

源码：

- [ncclIbAccept 中的 gpuFlush 初始化](../../src/transport/net_ib.cc#L2306-L2340)
- [ncclIbIflush](../../src/transport/net_ib.cc#L3587-L3630)

所以有两条不同的刷新路线：

~~~mermaid
flowchart TD
  A["NIC 通过 GDR DMA 写入 GPU 显存"] --> B["Proxy 检测接收请求完成"]
  B --> C{"GDRCopy gdcFlush 可用？"}
  C -->|"是"| D["CPU 读取 gdcFlush 映射地址"]
  D --> E["触发 PCIe Read"]
  C -->|"否"| F["调用 ncclNetIflush"]
  F --> G["内置 IB：专用 QP 提交 RDMA READ"]
  E --> H["继续发布接收进度"]
  G --> H
~~~

### 6.4 两种 flush 不要混为一谈

| 项目 | GDRCopy flush | IB backend flush |
| --- | --- | --- |
| 触发者 | CPU Proxy | NIC / IB verbs |
| 使用的资源 | GDRCopy CPU 映射地址 gdcFlush | gpuFlush QP、dummy Host MR、接收缓冲 MR |
| 核心动作 | CPU 对 GPU 映射区域执行 PCIe Read | NIC 提交 RDMA READ |
| 对应开关 | NCCL_GDRCOPY_FLUSH_ENABLE | NCCL_GDR_FLUSH_DISABLE 控制 IB flush |
| 是否创建额外 IB QP | 不需要 | 需要专用 flush QP |

---

## 7. CollNet 也使用 GDRCopy

GDRCopy 不只出现在普通 NET Transport。NCCL 2.12.12 的 CollNet Proxy 也复用了相同的 GDRCopy 内存分配机制。

源码：

- [coll_net.cc sendProxyConnect](../../src/transport/coll_net.cc#L1318-L1385)
- [coll_net.cc recvProxyConnect](../../src/transport/coll_net.cc#L1491-L1560)
- [coll_net.cc sendProxyProgress](../../src/transport/coll_net.cc#L1846-L1955)
- [coll_net.cc recvProxyProgress](../../src/transport/coll_net.cc#L2241-L2395)

对应关系：

| CollNet 位置 | GDRCopy 使用方式 |
| --- | --- |
| sendProxyConnect | 在同步开关开启时分配一个 uint64_t，保存 gdcSync |
| recvProxyConnect | GDRCopy 可用时分配两个 uint64_t；第一个可用于 gdcSync，第二个可用于 gdcFlush |
| sendProxyProgress | 通过 gdcSync 更新发送进度 |
| recvProxyProgress | 通过 gdcSync 更新接收进度；需要刷新时优先使用 gdcFlush，否则调用 collNetIflush |
| sendProxyFree / recvProxyFree | 释放对应 gdrDesc |

CollNet 与 NET 的差别在于网络后端接口和集合通信请求不同，但 GDRCopy 的核心机制仍然是 CPU 映射地址与 GPU 设备地址指向同一份 GPU 内存。

---

## 8. GDRCopy 相关环境变量与默认值

以下默认值直接来自本版本源码。

| 环境变量 | 默认值 | 控制什么 | 关闭或开启后的影响 |
| --- | ---: | --- | --- |
| NCCL_GDRCOPY_ENABLE | 0 | 是否初始化整个 GDRCopy 支持 | 默认不加载 GDRCopy；设为 1 后仍需库、驱动和版本检查成功 |
| NCCL_GDRCOPY_FIFO_ENABLE | 1 | Channel 的 work FIFO 是否使用 GDRCopy GPU 显存映射 | 只控制工作描述符队列，不控制网络 Payload |
| NCCL_GDRCOPY_SYNC_ENABLE | 1 | NET / CollNet 是否用 GDRCopy 映射地址发布同步进度 | 关闭后回退到普通 head/tail 控制字段 |
| NCCL_GDRCOPY_FLUSH_ENABLE | 0 | 接收 GDR 路径是否优先用 GDRCopy PCIe Read 刷新 | 默认关闭；关闭时走网络后端 Iflush |

源码位置：

- [NCCL_GDRCOPY_ENABLE](../../src/init.cc#L97)
- [NCCL_GDRCOPY_FIFO_ENABLE](../../src/channel.cc#L17)
- [NCCL_GDRCOPY_SYNC_ENABLE、NCCL_GDRCOPY_FLUSH_ENABLE](../../src/transport/net.cc#L579-L586)

这些参数由 NCCL_PARAM 生成 getter，第一次读取后会缓存。应在进程启动和 NCCL 初始化之前设置环境变量，不要在 communicator 已经创建后再修改并期待路径切换。

### 8.1 常见配置组合

| 配置 | 实际效果 |
| --- | --- |
| 全部默认 | GDRCopy 总开关为 0，后续三个子开关不会单独让 GDRCopy 生效 |
| GDRCOPY_ENABLE=1 | 尝试加载 GDRCopy；如果初始化失败，ncclGdrCopy 仍为空，调用点回退 |
| ENABLE=1、FIFO_ENABLE=1 | Channel 工作描述符 FIFO 可以使用 GDRCopy GPU 显存映射 |
| ENABLE=1、SYNC_ENABLE=1 | 满足连接条件时，NET / CollNet Proxy 可以通过映射地址更新进度 |
| ENABLE=1、FLUSH_ENABLE=1 | 接收 GDR 路径可以选择 GDRCopy PCIe Read 刷新；本版本相关汇编路径要求 x86-64 |
| ENABLE=1、SYNC_ENABLE=0、FLUSH_ENABLE=1 | 接收方向仍可使用第二个映射字段做 flush；同步字段则回退到普通 head/tail |

---

## 9. GDRCopy 和 GDR 的源码边界

### 9.1 两套初始化与能力判断完全不同

| 检查内容 | GDRCopy | GDR / GPUDirect RDMA |
| --- | --- | --- |
| 初始化入口 | initGdrCopy → ncclGdrInit | ncclIbGdrSupport / ncclIbGetProperties |
| 用户态库 | libgdrapi.so | libibverbs / 网络 Provider |
| 内核支持 | gdrdrv | nv_peer_mem 或 nvidia-peermem |
| 关键能力 | gdr_pin_buffer、gdr_map | 网卡能否注册并访问 GPU 内存 |
| NCCL 侧结果 | ncclGdrCopy 是否非空 | 网卡 ptrSupport 是否含 NCCL_PTR_CUDA |

### 9.2 它们可以独立存在

| 场景 | 结果 |
| --- | --- |
| NIC GDR 可用，GDRCopy 不可用 | NIC 仍可以直接 DMA GPU 显存；CPU Proxy 使用普通同步字段，接收刷新走网络后端 Iflush |
| GDRCopy 可用，NIC GDR 不可用 | Channel FIFO 和部分 CPU/GPU 同步仍可使用 GDRCopy；网络 Payload 不能因此变成 NIC 直达 GPU |
| 两者都可用 | NIC 负责 Payload 的 GDR DMA，CPU 通过 GDRCopy 优化工作描述符、进度和可选 flush |
| 两者都不可用 | 使用普通 Host/GPU 映射、Proxy 同步和网络后端可用的回退路径 |

### 9.3 对 QP / MR 资源核算的影响

这点与你之前分析的 QP、MR 预算直接相关：

- ncclGdrCudaCalloc() 使用 cudaMalloc、gdr_pin_buffer、gdr_map。
- 它没有调用 ncclIbCreateQp()。
- 它没有调用 ibv_reg_mr()。
- 它不会因为每次 GDRCopy 映射就增加一个 NCCL IB QP 或 verbs MR。

但是，NET 的真实 Payload 如果走 GDR，仍然要按网卡后端的注册逻辑申请或复用 MR；GDRCopy 不能替代这个注册过程。

**因此，统计 QP/MR 时不要把 GDRCopy 的 gdr_mh_t 当成 IB MR，也不要把 gdr_pin_buffer 次数当成 QP 数。**

---

## 10. 资源释放与生命周期

| 使用位置 | 创建位置 | 释放位置 |
| --- | --- | --- |
| Channel work FIFO | initChannel | freeChannel |
| NET 发送同步映射 | sendProxyConnect | sendProxyFree |
| NET 接收同步 / flush 映射 | recvProxyConnect | recvProxyFree |
| CollNet 发送映射 | collNet sendProxyConnect | collNet sendProxyFree |
| CollNet 接收映射 | collNet recvProxyConnect | collNet recvProxyFree |

Channel 的释放逻辑会先释放 Host workFifo，再检查 gdrMemDesc 是否存在，存在才调用 ncclGdrCudaFree。

NET 和 CollNet 的 Proxy Free 会检查 GDCMEM 槽是否建立，并使用 resources->gdrDesc 释放对应映射。

这说明 GDRCopy 分配的资源不是每次 collective 调用都重新创建，而是随 Channel 或 Proxy 连接建立，供后续操作复用，连接释放时再回收。

---

## 11. 在源码中怎样验证自己看到的是哪条路径

建议先在运行前设置环境变量，再打开日志：

~~~bash
export NCCL_DEBUG=INFO
export NCCL_DEBUG_SUBSYS=INIT,NET

# 启用 GDRCopy
export NCCL_GDRCOPY_ENABLE=1

# 默认已经为 1，这里显式写出便于实验记录
export NCCL_GDRCOPY_FIFO_ENABLE=1
export NCCL_GDRCOPY_SYNC_ENABLE=1

# 第一轮先不启用 GDRCopy flush，观察网络后端 Iflush
export NCCL_GDRCOPY_FLUSH_ENABLE=0
~~~

观察时区分两类日志：

- GDRCopy 初始化成功会输出 GDRCOPY enabled library ... driver ...，其中包含用户态库和驱动版本。
- 内置 IB 的 GDR 能力不可用时，会输出 GPU Direct RDMA Disabled for HCA ... (no module)。

不要只凭其中一条日志判断另一项技术是否启用。

推荐按这个顺序阅读源码：

1. [src/init.cc](../../src/init.cc#L97-L190)：GDRCopy 是否初始化。
2. [src/misc/gdrwrap.cc](../../src/misc/gdrwrap.cc#L173-L370)：怎样加载 GDRCopy API。
3. [src/include/gdrwrap.h](../../src/include/gdrwrap.h#L360-L804)：怎样分配、Pin、Map、Copy 和 Free。
4. [src/channel.cc](../../src/channel.cc#L66-L170)：Channel 怎样建立和释放 GDRCopy FIFO。
5. [src/enqueue.cc](../../src/enqueue.cc#L456-L560)：工作描述符怎样复制到 GPU 显存。
6. [src/transport/net.cc](../../src/transport/net.cc#L1607-L2030)：NET Proxy 怎样建立同步和 flush 映射。
7. [src/transport/net.cc](../../src/transport/net.cc#L2411-L3410)：NET Proxy 怎样推进同步与刷新。
8. [src/transport/coll_net.cc](../../src/transport/coll_net.cc#L1318-L2395)：CollNet 如何复用。
9. [src/transport/net_ib.cc](../../src/transport/net_ib.cc#L864-L941)：最后对照真正的 NIC GDR 能力判断。

## 12. 最后用三句话记住

1. **GDR**：网卡直接访问 GPU 显存，解决网络 Payload 的传输路径。
2. **GDRCopy**：CPU 通过映射地址访问 GPU 显存，解决工作描述符、同步字段和可选刷新操作。
3. **两者可以协同，但 GDRCopy 不创建 IB QP/MR，也不能代替 NIC 的 GPUDirect RDMA。**
