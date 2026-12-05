# NCCL 2.12.12 四种 Transport 的中转缓冲区与 GPU 接收

先看一片实际数据从 GPU A 到 GPU B 的全过程。弄清图里的 **1 KiB、512 KiB、4 MiB、10 MiB** 分别在哪里后，再看源码怎样申请和传递地址，以及换一种 Transport 时数据会落在哪儿。

| 现在想弄懂什么 | 从这里开始 |
| --- | --- |
| 一片数据走了哪些位置，槽什么时候可读和可复用 | [1. 跟着一片数据走](#slice-example) |
| 4 MiB、512 KiB、2 MiB、10 MiB 是从哪些源码常量算出来的 | [2. 每个数字的来源](#sizes) |
| 谁申请缓冲，GPU 怎样得到地址，各字段装什么 | [3. 从申请到 GPU 读取连接描述](#publication) |
| 换一种传输方式后，数据落在哪儿 | [4. P2P](#p2p) · [5. SHM](#shm) · [6. NET](#net) · [7. CollNet](#collnet) |
| LL 和 LL128 怎样判断收到新数据 | [8. GPU 的协议接收](#primitives) |
| 已经懂流程，只想查分配和注册数量 | [附表 · 四种 Transport 的容量速查](#allocation-reference) |

版本为 [NCCL 2.12.12，PKG_REVISION=1](../../makefiles/version.mk)。源码行号以分析分支的 [6a44fae](https://github.com/maxiaoxuxu/nccl2.12.12.1/tree/6a44fae37dcdeca8ff27803bd0b0c6bf64166e10) 为准。字节数和进度值为源码推导的例子。带字节区间的图可以在 GitHub 查看，也可以随仓库下载后单独打开。

<a name="slice-example"></a>
## 1. 先跟着 256 个 float 走一遍

固定 A→B 单向通信，`channelId=0`、`connIndex=0`。两张卡在同机，使用 **P2P Write** 和 **Simple 协议**，经过 NCCL 的中转缓冲。应用提供 A 的发送张量 `sendbuff` 和 B 的接收张量 `recvbuff`。假设本片取 A 的元素 `[1024,1280)`，最后写到 B 的同一元素区间。这个区间有 `1280 - 1024 = 256` 个 `float`，每个 4 字节，合计 **1,024 B**。

![A 用户输入、B 显存中转槽、B 用户输出的实际数据区间，底部给出写入、发布、读取和归还的顺序](transport-buffer-diagrams/01-simple-slice.svg)

1. **先看图上半部分的蓝色箭头。** GPU A 从自己的输入张量加载这一片，通过 GPU P2P 写到 **B 显存的 Simple 槽 2**。GPU B 从这个槽读，再写到自己的用户输出张量。图上的三个区间里，标出来的都是这一片 1,024 B。用户张量用元素下标，图中央的 `[6,492,160, 6,493,184)` 用的是相对 B 显存分配块起点的字节偏移。
2. **再看图下半部分的信号。** 假定 `step=2`，一片推进一步，前两步已发布也已消费。发送侧读到 `head=2` 后写槽，写完把 `tail` 更新为 `3`。B 看到后读取，消费完成再把 `head` 更新为 `3`。下一轮 A 可凭这个进度复用原槽。
3. **最后分清“写了多少”和“留了多少”。** 本片只写 1,024 B，中转槽预留 524,288 B，整个 Simple 区还包括其他 7 个槽。下一节先求协议区和槽的容量，再算 B 的整块显存分配。

`slot=step % 8`。因此 `step=2` 和 `step=10` 都定位到槽 2。`head` 记录的消费进度决定后一轮何时可覆盖同一个槽。详见 [4.1 用真实变量算槽 2 的地址](#p2p-simple-code)。

<a name="sizes"></a>
## 2. 逐层解释每个容量数字的来源

### 2.1 Simple 的 4 MiB 和 512 KiB

`computeBuffSizes()` 是容量入口。默认值来自源码常量，同一个结果写到 Host 的 `comm->buffSizes[p]` 和之后交给 GPU 的 `comm->hostDevComm.buffSizes[p]`。本例使用 x86-64 主机默认配置，Simple 取 `DEFAULT_BUFFSIZE = 1 << 22`，即 **4,194,304 B**。ARM 主机分支默认取 `1 << 20 = 1,048,576 B`。若 `NCCL_BUFFSIZE` 解析结果为 `-2`，代码使用默认值。显式指定本节例子中的正整数字节数会覆盖默认值。

`NCCL_STEPS = 8`。Simple 原语将整个协议区按八个槽轮转，所以一个槽的存储量是 `4,194,304 / 8 = 524,288 B`。源码中的 `connEltsFifo` 是 `T*`，计算地址时还除以 `sizeof(T)`。本例 `T=float`，因此 `stepSize = 4,194,304 / 8 / 4 = 131,072` **个元素**。

~~~cpp
// Host 默认值与设备端步数
#define DEFAULT_BUFFSIZE (1 << 22)
#define NCCL_STEPS 8
// Simple 原语构造函数的成员初始化
stepSize(ncclShmem.comm.buffSizes[NCCL_PROTO_SIMPLE] / NCCL_STEPS / sizeof(T))
~~~

本片读写的数据量来自本次原语实际处理的 `nelts`，即 `256 × sizeof(float) = 1,024 B`。`stepSize` 则决定相邻槽的首地址相隔多少元素。图把 1 KiB 在槽内占的范围放大，两级区间的右端点都不包含。

![先把 4 MiB 的 Simple 区分为 8 槽，再放大槽 2，区分 512 KiB 预留容量和 1 KiB 本片占用](transport-buffer-diagrams/02-simple-slots.svg)

源码：[Simple 默认值](../../src/init.cc#L1063) · [覆盖并写入 buffSizes](../../src/init.cc#L1111) · [NCCL_STEPS](../../src/include/devcomm.h#L124) · [设备 stepSize](../../src/collectives/device/prims_simple.h#L1245) · [片内元素数截短](../../src/collectives/device/prims_simple.h#L620)

### 2.2 LL、LL128 的容量，以及 B 为什么要加上三种协议

P2P Write 的接收 setup 先为 B 留出控制头 `ncclRecvMem`，再遍历三个协议并加入各自容量。建链在工作项运行前完成，所以即使本片只用 Simple，建立连接时也为 LL、LL128 预留空间。

| 协议 | 一个 step 的存储量 | 整个协议区 `buffSizes[p]` |
| --- | --- | --- |
| LL，编号 0 | `NCCL_LL_LINES_PER_THREAD=8` × `NCCL_LL_MAX_NTHREADS=512` × `sizeof(ncclLLFifoLine)=16 B` = **65,536 B** | `65,536 × NCCL_STEPS` = **524,288 B** |
| LL128，编号 1 | `NCCL_LL128_ELEMS_PER_THREAD=120` × `NCCL_LL128_MAX_NTHREADS=640` × `sizeof(uint64_t)=8 B` = **614,400 B** | `614,400 × NCCL_STEPS` = **4,915,200 B** |
| Simple，编号 2 | `4,194,304 / NCCL_STEPS` = **524,288 B** | 源码先给整个区 `1 << 22`，再由设备切成 8 槽 |

LL 行的 16 B 来自四个 32 位字段，顺序为 `data1、flag1、data2、flag2`，其中 8 B 是用户数据。LL128 的协议行是 128 B，前 120 B 放数据，末尾 8 B 放标志。**公式中的 120** 是 `DEFAULT_LL128_BUFFSIZE` 使用的 `NCCL_LL128_ELEMS_PER_THREAD`，单位是 64 位存储项；**一行的 120 B** 是行内有效载荷。512 与 640 是默认容量公式使用的线程上限常量。

源码：[三个协议的默认公式](../../src/init.cc#L1053) · [LL 的 16 B 布局](../../src/include/devcomm.h#L137) · [LL 的 8 与 512](../../src/include/devcomm.h#L198) · [LL128 的行与容量常量](../../src/include/devcomm.h#L239) · [接收端累加三协议](../../src/transport/p2p.cc#L671)

<a name="p2p-size"></a>
### 2.3 把容量代入 P2P Write 的分配调用

下面只算 `channelId=0`、`connIndex=0`、A→B 的 **P2P Write**，无中间 GPU，x86-64 默认容量。A 运行发送 setup，B 运行接收 setup。先算需要的字节数，再对**每个分配块**执行一次 `ALIGN_SIZE`。

1. **为什么控制区是 4,096 B？** `ncclSendMem` 与 `ncclRecvMem` 都把控制字段和一个长度为 `MEM_ALIGN` 的字节数组放在 union 中。发送控制区的 `head`、`ptrExchange` 等字段共用这段 union 的存储布局，接收控制区则放 `tail`、`sizesFifo` 等。`MEM_ALIGN=4096`，控制字段部分小于这个长度，4,096 B 也满足常用 64 位 ABI 对齐，所以本例两者的 `sizeof` 都是 4,096 B。
2. **A 只需要发送控制区。** P2P Write 时 `info->read=0`，`p2pSendSetup()` 的 `if (info->read)` 不成立。`sendSize = sizeof(ncclSendMem) = 4,096 B`。A 在发送过程中用这块区域的 `head` 观察槽位回收，Simple 协议数据写到 B 的缓冲。
3. **B 把三个协议区域接在接收控制区后面。** `p2pRecvSetup()` 从 `recvSize = sizeof(ncclRecvMem)` 开始，按协议编号加上三种容量。`recvSize = 4,096 + 524,288 + 4,915,200 + 4,194,304 = 9,637,888 B`。三种区域在建链时预留，运行一条操作时 GPU 根据该工作项的协议选择对应区域。
4. **各向上取到 2 MiB 的整倍数。** `CUDA_IPC_MIN = 2097152UL`，即 2,097,152 B。`ALIGN_SIZE(size, align)` 实际为 `size = ((size + align - 1) / align) * align`，这里是整数除法。A 的 4,096 B 落在 0 与 2 MiB 之间，所以请求 2 MiB。B 的 9,637,888 B 大于 4 个单位（8,388,608 B），小于 5 个单位（10,485,760 B），所以请求 5 个单位，即 10 MiB。
5. **把两端传给分配器的请求量相加。** `2,097,152 + 10,485,760 = 12,582,912 B = 12 MiB`。A、B 共有两个分配块。B 的 LL、LL128、Simple 是一块分配中相邻的三个区域。这 12 MiB 对应一条方向的两端合计，按 GPU 算时 A 记 2 MiB，B 记 10 MiB。若 B→A 也建立同样的 P2P Write，另有一对分配块。

| 分配位置 | 对齐前 | 对齐后传给 Proxy 的 size | 对齐后多出的字节 |
| --- | ---: | ---: | ---: |
| A 的 `sendSize` | 4,096 B | 2,097,152 B（2 MiB） | 2,093,056 B |
| B 的 `recvSize` | 9,637,888 B | 10,485,760 B（10 MiB） | 847,872 B |
| A→B 合计 | 9,641,984 B | 12,582,912 B（12 MiB） | 2,940,928 B |

![对照 A 与 B 的两块分配。标出实际结构的字节区间，再看 A 向上对齐到 2 MiB，B 对齐到 10 MiB](transport-buffer-diagrams/03-p2p-allocation.svg)

图中的灰色斜纹是对齐余量，紫色细线标出控制区所在的位置。B 的三个数据区域都在同一块显存中，下面的区间表用字节标出各区边界。

**改用中转式 P2P Read 再算一次。** A 追加 Simple，`4,096 + 4,194,304 = 4,198,400 B`，刚超过 4 MiB。所以 A 向上取到 6 MiB。B 只放 LL 和 LL128，`4,096 + 524,288 + 4,915,200 = 5,443,584 B`，也向上取到 6 MiB。改变的是 Simple 的位置以及两张卡各自占用。若改变 `NCCL_BUFFSIZE` 或主机架构，就从未对齐字节数重新计算。

发送和接收 setup 各自先算对齐后的 `sendSize` 或 `recvSize`，把该整数放进 `ncclProxyMsgSetup` 的请求。`p2pProxySetup()` 从请求取出 `size`，调用 `ncclCudaCalloc(..., size)`。因此图中 2 MiB 和 10 MiB 对应两次代码可追踪的显存分配请求。显存驱动内部如何分配物理页，由运行环境决定。

源码：[两种控制结构](../../src/include/comm.h#L92) · [CUDA_IPC_MIN](../../src/include/comm.h#L65) · [ALIGN_SIZE 定义](../../src/include/align.h#L32) · [sendSize](../../src/transport/p2p.cc#L552) · [recvSize](../../src/transport/p2p.cc#L671) · [发送分配请求](../../src/transport/p2p.cc#L575) · [接收分配请求](../../src/transport/p2p.cc#L691) · [Proxy 调用分配器](../../src/transport/p2p.cc#L961)

### 2.4 改一个配置，重新算一遍

例如在 x86-64 上设 `NCCL_BUFFSIZE=2097152`，把 Simple 区从 4 MiB 改成 2 MiB。槽距变成 `2,097,152 / 8 = 262,144 B`。P2P Write 的 B 端对齐前为 `4,096 + 524,288 + 4,915,200 + 2,097,152 = 7,540,736 B`，向上对齐到 **8 MiB**，A 仍为 **2 MiB**。如果用户数据范围仍是 256 个 float，这片仍然只传 **1,024 B**。默认的 12 MiB 是特定配置下对两个分配请求的求和。

后面的示例恢复使用默认 4 MiB Simple。

<a name="publication"></a>
## 3. 从 Host 申请缓冲到 GPU 拿到指针

`struct ncclTransport` 有 `name`、`canConnect`、`send` 和 `recv`。后两者是回调表 `ncclTransportComm`，分别定义分配、连接、释放和可选的 Proxy 回调。普通 rank 边由 `selectTransport()` 对当前方向选取可连接的 transport，表顺序为 P2P、SHM、NET、CollNet。一般的跨机连接会由 NET 接受。源码的 CollNet `canConnect()` 直接置 1，数组扫描也包含它。集合网络正常建链走独立的 `ncclTransportCollNetSetup()`，建立到 `nRanks` 号伪 peer 的连接。

建链和收发发生在不同时间。`setup()` 准备连接信息或让 Proxy 分配资源，`connect()` 得到可用地址并填入 Host 连接描述。Host 把描述交给 GPU，运行时 GPU 再按指针找到原来的缓冲。

| 阶段 | 数据赋给谁 | 源码 |
| --- | --- | --- |
| 建连接表 | `initChannel()` 分配 Host `channel->peers[nRanks+1]`、GPU `channel->devPeers[nRanks+1]`，为 CollNet 网络端点留出最后一个 peer | [channel.cc](../../src/channel.cc#L58) |
| `setup()` | 先给 `connector->transportComm` 赋回调表，再由回调填资源和小结构 `ncclConnect`。经 bootstrap 收发的是连接信息，例如文件名或句柄 | [transport.cc](../../src/transport.cc#L99) · [bootstrap 交换](../../src/transport.cc#L487) |
| `connect()` | 打开映射、建立后端连接，再填 Host `channel->peers[peer].send/recv[connIndex].conn` | [transport.cc](../../src/transport.cc#L512) |
| 把连接复制到 GPU | 普通连接各执行一次 `cudaMemcpyAsync(..., sizeof(ncclConnector), cudaMemcpyHostToDevice, transportSetupStream)`，最后同步该 stream；CollNet 把 connector 同步拷贝到 `channel->devPeers[nRanks]` 的相应方向槽位 | [普通连接复制](../../src/transport.cc#L512) · [CollNet 连接复制](../../src/transport.cc#L809) |
| 把表入口交给 kernel | `devCommSetup()` 分配 `ncclDevCommAndChannels`，复制 channel 和 `hostDevComm`。channel 中的 `devPeers` 指向此前分配的显存。`argsptrs[0]` 指向 Host 保存的 `comm->devComm` 参数值 | [devCommSetup](../../src/init.cc#L633) · [kernel 参数](../../src/init.cc#L539) · [发射处](../../src/enqueue.cc#L834) |
| 设备取地址 | `ncclKernel()` 按 `blockIdx.x` 取 channel，把 device comm 和 channel 描述符放入 CUDA shared memory `ncclShmem`。原语取 `ncclShmem.channel.devPeers[peer].recv[connIndex].conn` 等字段，实际数据仍从这些字段指向的内存读取 | [kernel](../../src/collectives/device/common.h#L528) · [Simple 原语构造](../../src/collectives/device/prims_simple.h#L1245) |

P2P 操作也可在预连接阶段补建 connector，直接更新设备 `devPeers` 表内的对应条目。`conn.buffs[]` 装的是 GPU 可用的地址值。Host 的 `transportComm`、`transportResources`、`proxyConn` 随整条 connector 复制，但 GPU 原语消费的是其中的 `conn` 子结构。用户张量地址另由工作项传入，`ncclShmem` 内也只有工作和连接描述等设备执行需要的元数据。

![从 Host 的分配和映射结果生成 connector，复制到设备 devPeers，再由 GPU 原语在运行时访问数据区](transport-buffer-diagrams/04-host-to-gpu.svg)

<a name="connector-fields"></a>
### 3.1 查字段的赋值和读法

<details>
<summary>展开字段表 · ncclConnector、ncclConnInfo、buffs、head、tail、step 和 FIFO</summary>

先固定 `channelId=0`、`connIndex=0`、A 为 rank 0、B 为 rank 1。**同一个 A→B 数据方向**在 A 的连接表是 `channels[0].peers[1].send[0]`，在 B 的连接表是 `channels[0].peers[0].recv[0]`。GPU 有相同索引规则的 `devPeers` 表。若还要 B→A，再查看另外两个方向条目。

| 结构体和字段 | 何时赋值，赋什么 | 后续由谁用 |
| --- | --- | --- |
| `ncclTransport.send / recv` | 源码静态定义，内含各方向的 `ncclTransportComm` 回调表 | Host 调对应方向的 `setup/connect/free`，Proxy 按需调用本 transport 的 Proxy 回调 |
| `ncclConnector.transportComm` | `selectTransport()` 赋选中的方向回调表地址 | Host 用它调各 transport 的连接函数 |
| `ncclConnector.transportResources` | P2P/SHM setup 保存本方向 Host 资源对象地址，NET connect 保存返回并重建的 `connectMap*` | Host 查原始分配和映射，释放时查对应资源。同名的 `ncclProxyConnection.transportResources` 在 Proxy 侧独立保存自己的资源 |
| `ncclConnector.proxyConn` | `ncclProxyConnect()` 填目标 Proxy 相关信息 | Host 给 Proxy 调用 `Setup/Connect`，网络数据阶段通过这条关联查 Proxy 的连接资源 |
| `ncclConnect` | `setup()` 填某种建链记录，比如 P2P 的 `p2pConnectInfo` 或 SHM 的 `shmConnectInfo` | bootstrap 把对方的记录交给本端 `connect()` |
| `ncclConnector.conn` | `connect()` 填 `ncclConnInfo` 的地址字段，setup 可先填 `direct/shared` 等标志 | 作为 connector 的一部分拷入 `devPeers`。GPU 原语从它取协议基址、同步字段及之前的设备进度 |
| `ncclConnInfo.buffs[p]` | protocol 编号 `p` 对应 GPU 可访问的数据区基址，例如 `buffs[NCCL_PROTO_SIMPLE]` 指向 Simple 的整个协议区或共享池开头 | GPU 原语在这个指针基础上加槽内偏移，形成实际读写地址 |
| `ncclConnInfo.head / tail` | 指向两个 `uint64_t` 进度字段。P2P/SHM 的 `head` 在发送控制块、`tail` 在接收控制块。NET/CollNet 每一端都在本端 GPU 与 Proxy 之间使用这对进度指针 | Simple 接收者读 `*tail` 判断是否可读，完成后写 `*head` 归还槽位。发送者读 `*head` 判断能否继续写 |
| `ncclConnInfo.step` | 设备原语启动时从连接取上次进度，本次处理完成后写回。Proxy 的 `resources->step` 属于对应 Host 状态机 | 两者分别保存下次开始的位置。用取模得到槽号，用原值比较进度 |
| `ncclConnInfo.sizesFifo` | NET/CollNet 发送 connector 指向 `ncclRecvMem.sizesFifo[8]`。发送 GPU 给对应槽写 `nelts * sizeof(T)` | 发送 Proxy 等长度和协议就绪条件，知道本次应提交多少字节。`-1` 是发送侧的空槽标记 |
| `ncclConnInfo.offsFifo` | NET 共享模式和 CollNet 指向 `ncclRecvMem.offsFifo[8]`。Proxy 写每槽在共享池中的字节偏移 | Simple GPU 读它定位池中的实际地址。独占 NET、P2P 和 SHM 的数据区使用固定槽距 |
| `ncclConnInfo.ptrExchange / redOpArgExchange` | P2P connect 分别指向发送控制块的一个指针槽及两个 `uint64_t` 槽 | 启用用户缓冲直达时，GPU 在槽里发布本次操作可用的地址和归约标量。[见具体握手](#p2p-exchange) |

`conn.head` 的值是地址，`*conn.head` 才是一个如 `2` 或 `3` 的数字。`conn.offsFifo` 同样是数组地址，`conn.offsFifo[2]` 才可能是如 `6,553,600` 的字节偏移。`buffs[p]` 和 `offsFifo` 合起来回答「数据在哪里」，`head/tail` 回答「什么时候可以读写」，`sizesFifo` 回答「这一片有多长」。

源码：[回调表定义](../../src/include/transport.h#L140) · [ncclConnInfo 与 ncclConnector](../../src/include/devcomm.h#L314) · [设备保存 step](../../src/collectives/device/prims_simple.h#L1343) · [发送线程绑定字段](../../src/collectives/device/prims_simple.h#L1104) · [接收线程绑定字段](../../src/collectives/device/prims_simple.h#L1000)

</details>

<a name="p2p"></a>
## 4. P2P (Peer-to-Peer) · 两个 GPU 访问同一块协议缓冲

[第 1 节](#slice-example)先看了数据怎么写到 B。现在把图里的字节区间还原成设备实际使用的变量。

<a name="p2p-simple-code"></a>
### 4.1 用真实变量算槽 2 的地址

固定 `step=2`、`StepPerSlice=1`、`SlicePerChunk=1`，此片传 256 个 `float`，即 1,024 B。假设 B 已消费完前两步，A 的 `*head=2`，B 的 `*tail=2`。发送工作项的用户源地址假设为 `sendbuff + 1024` 个 `float`，接收工作项的目标地址假设为 `recvbuff + 1024` 个 `float`。这两个张量偏移由示例工作指定。

| 算到哪一步 | 表达式与结果 |
| --- | --- |
| 选协议区域 | P2P Write 的 Simple 基址为 B 分配块的起点加 `4,096 + 524,288 + 4,915,200 = 5,443,584 B` |
| 选循环槽 | `step % NCCL_STEPS = 2 % 8 = 2` |
| 算槽相对 Simple 的偏移 | `2 × (4,194,304 / 8) = 1,048,576 B` |
| 算数据区间 | `5,443,584 + 1,048,576 = 6,492,160 B`。本片只写 B 分配块的 `[6,492,160, 6,493,184)` |
| A 判定可写 | 发送端 `waitPeer()` 检查 `head + NCCL_STEPS >= step + StepPerSlice`。`2 + 8 >= 3`，A 可写 |
| B 判定可读 | 接收端 `waitPeer()` 检查 `tail >= step + StepPerSlice`。`tail=2` 时等，A 写完并发布 `tail=3` 后才读 |
| 归还槽位 | B 消费后写 `head=3`。当 A 到 `step=10` 时再次选槽 2，`3 + 8 >= 11`，所以前一轮的槽可复用 |

**按代码看 GPU 的接法。** 接收构造函数把 `recv[0].conn.buffs[SIMPLE]` 转成 `T* connEltsFifo`。`waitPeer()` 选出 `connEltsFifo + 2 * 131072`（单位是 `float` 元素），给 `ncclShmem.groups[group].srcs[]` 填源地址。`subBarrier()` 之后，`ReduceOrCopyMulti()` 才从该地址搬这一片。若改用 P2P Read 的协议缓冲，Simple 基址改为 A 分配块的 `4,096 B` 处，所以槽 2 从 A 分配块的 `1,052,672 B` 处开始。`head`、`tail` 的归属和发布者按前面的连接字段表理解。`conn.step` 在原语结束时保留给下次工作。

源码：[等待与地址选择](../../src/collectives/device/prims_simple.h#L347) · [写数据后的同步与发布](../../src/collectives/device/prims_simple.h#L620) · [接收端取连接项](../../src/collectives/device/prims_simple.h#L1000) · [保存设备进度](../../src/collectives/device/prims_simple.h#L1343)

### 4.2 P2P Write 与 P2P Read 的指针差别

下面以无中间 rank 且经过协议缓冲为例。`resources->devMem+1` 使用结构体指针运算，跨过 4 KiB 的控制区再转成字节指针。连续协议段按 LL、LL128、Simple 顺序摆放，Read 的接收块没有 Simple 段。

| 字段 | A 端 `send->conn` | B 端 `recv->conn` |
| --- | --- | --- |
| `buffs[LL/LL128]` | 对端 `remDevMem+1` 起按协议累加 | 本端 `resources->devMem+1` 起按协议累加 |
| `buffs[Simple]`，Write | B 的接收块中，在 LL 和 LL128 后面 | B 的同一个接收块 |
| `buffs[Simple]`，Read | A 的 `resources->devMem+1` | 对端发送块 `remDevMem+1` |
| `tail` | `&remDevMem->tail` | `&resources->devMem->tail` |
| `head / ptrExchange / redOpArgExchange` | 来自本端发送控制区 | 来自对端发送控制区的映射 |

~~~mermaid
flowchart LR
  A["GPU A · 发送原语"] -->|"P2P Write · 写入 B 显存"| W["B 的接收块 · LL / LL128 / Simple"]
  W -->|"同一缓冲 · 本地读"| B["GPU B · 接收原语"]
  A -->|"P2P Read · 本地写 Simple"| R["A 的发送块 · Simple"]
  R -->|"同一缓冲 · GPU B 发起 peer load"| B
~~~

源码：[Send Connect](../../src/transport/p2p.cc#L733) · [Recv Connect](../../src/transport/p2p.cc#L813)

### 4.3 P2P 初始化、映射和资源生命周期

<details>
<summary>展开源码顺序 · setup、CUDA IPC、devMem、remDevMem 和释放</summary>

1. `p2pCanConnect()` 先检查 `hostHash`、`shmDev`，再查拓扑和 CUDA peer access。`p2pGetInfo()` 返回 `useRead` 与 `intermediateRank`。拓扑对 `PATH_NVL` 且两端 compute capability 均为 80 的路径默认选择 Read，`NCCL_P2P_READ_ENABLE` 可覆盖。`graph && connIndex == 1` 时，setup 两端将 `info->read` 设为 0。
2. `p2pSendSetup()` 把一份 `p2pSendResources` 挂在 `send->transportResources`。基础 `sendSize = sizeof(ncclSendMem)`，仅 Read 模式追加 `buffSizes[NCCL_PROTO_SIMPLE]`。`p2pRecvSetup()` 同样创建 `p2pRecvResources`，从 `sizeof(ncclRecvMem)` 起累加协议容量，Read 时排除 Simple。两端都用 `ALIGN_SIZE(size, CUDA_IPC_MIN)` 向上对齐到 **2 MiB**。
3. `info->rank` 为当前 connector 所在 rank，存在 `intermediateRank` 时改为中间 GPU 所在 rank。`ncclProxyConnect(..., TRANSPORT_P2P, 方向, info->rank, ...)` 把 Setup 请求和字节数交给相应 Proxy。`p2pProxySetup()` 调 `ncclCudaCalloc()`，内部分配 `cudaMalloc` 并清零；`p2pBuff.directPtr` 返回分配地址、`p2pBuff.devIpc` 保存 `cudaIpcGetMemHandle()` 的结果，Proxy 的 `connection->transportResources` 保存所有者地址以供释放。
4. `p2pMap()` 把 setup 得到的本端资源映射到 `resources->devMem`。`connect()` 再拿对端 `p2pConnectInfo`，将对端资源映射为本进程的 `remDevMem`。同进程时异卡先 `cudaDeviceEnablePeerAccess()`，随后使用 `directPtr`。跨进程时用 `cudaIpcOpenMemHandle(..., cudaIpcMemLazyEnablePeerAccess)`，得到当前进程有效的 device 指针及待关闭的 IPC 映射。间接 P2P 走同一个映射逻辑，分配位置由 `info->rank` 决定，可以在第三张卡上。P2P 回调表没有 `proxyProgress`，建链时由 Proxy 申请显存，数据阶段由 GPU 原语推进。

**这里的 P2P 是一种 transport。** 例如 Ring AllReduce 同机的一条边也可以使用它。用户调用 `ncclSend()/ncclRecv()` 时，这条边能否使用 P2P transport 仍由建链判断，也可能走 SHM 或 NET。

源码：[能力检查](../../src/transport/p2p.cc#L227) · [拓扑默认 Read 条件](../../src/graph/paths.cc#L1030) · [选择 Read 与地址映射](../../src/transport/p2p.cc#L370) · [Send Setup](../../src/transport/p2p.cc#L513) · [Recv Setup](../../src/transport/p2p.cc#L637) · [分配与 IPC 导出](../../src/transport/p2p.cc#L961) · [CUDA 分配助手](../../src/include/alloc.h#L212)

~~~mermaid
sequenceDiagram
  participant A as A Host
  participant PA as A Proxy
  participant PB as B Proxy
  participant B as B Host
  A->>PA: Setup 发送块字节数
  PA->>PA: cudaMalloc、清零、导出 IPC 句柄
  PA-->>A: p2pBuff.directPtr 和 devIpc
  B->>PB: Setup 接收块字节数
  PB->>PB: cudaMalloc、清零、导出 IPC 句柄
  PB-->>B: p2pBuff.directPtr 和 devIpc
  A->>A: p2pMap 填本端 send resources.devMem
  B->>B: p2pMap 填本端 recv resources.devMem
  A->>B: bootstrap 发送 A 的 p2pConnectInfo
  B->>A: bootstrap 发送 B 的 p2pConnectInfo
  A->>A: p2pSendConnect · 映射 B 的接收块
  B->>B: p2pRecvConnect · 映射 A 的发送块
~~~

| P2P 变量 | 这个值从哪里来 | 后面拿去做什么 |
| --- | --- | --- |
| `p2pConnectInfo.rank` | 本端 rank。有 `intermediateRank` 时保存实际分配所在的 rank | 选择分配 Proxy，映射时查资源拥有方的 `peerInfo` |
| `p2pConnectInfo.read` | `p2pGetInfo()` 给出的 Read 选择结果，再按 graph/连接槽规则处理 | 决定哪一侧为 Simple 留空间，也决定 connect 阶段给 `buffs[SIMPLE]` 赋哪个地址 |
| `p2pBuff.directPtr`、`p2pBuff.devIpc` | `p2pProxySetup()` 分别保存 `cudaMalloc` 返回的显存指针和从该指针取得的 IPC 句柄 | 同进程按可访问指针直接使用，跨进程由 CUDA 打开 IPC 句柄得到本进程可用的 GPU 指针 |
| `resources->devMem` | 本方向 Host 资源对象里，`p2pMap(..., &resources->devMem, ...)` 的输出。A 的类型是 `ncclSendMem*`，B 的类型是 `ncclRecvMem*` | A 取 `&resources->devMem->head` 等发送控制字段，B 取 `&resources->devMem->tail` 和接收块后的协议区 |
| `remDevMem` | `connect()` 内的局部指针，由**收到的对端** `p2pBuff` 映射而来。A 看见 B 的 `ncclRecvMem*`，B 看见 A 的 `ncclSendMem*` | 生成 GPU 使用的对端协议地址或同步字段地址。函数结束后，生成的地址保存在 `conn` 中 |
| `sendMemIpc / recvMemIpc` | `p2pMap()` 跨进程打开句柄时额外记下映射基址，同进程记录为空 | Host 释放 connector 时关闭相应的 IPC 映射 |

例如把 A 的发送块基址写成 `sendBaseOnA`，把 B 的同一块映射写成 `sendBaseSeenByB`。`p2pSendConnect()` 在 A 端赋 `conn.head = &resources->devMem->head`，`p2pRecvConnect()` 在 B 端赋 `conn.head = &remDevMem->head`。这两个视图来自同一发送块，跨进程时虚拟地址可以不同。B 写 `*conn.head`，A 能从自己的视图读到同一存储位置的值。

释放时 connector 的 `p2pSendFree/p2pRecvFree` 关闭其打开的 IPC 映射，`p2pProxyFree` 在分配侧释放原始显存。

源码：[Send Connect](../../src/transport/p2p.cc#L733) · [Recv Connect](../../src/transport/p2p.cc#L813) · [释放回调](../../src/transport/p2p.cc#L879) · [用户缓冲注册](../../src/enqueue.cc#L1774) · [Simple 的地址选择](../../src/collectives/device/prims_simple.h#L354)

</details>

<a name="p2p-exchange"></a>
### 4.4 进阶 · 用户缓冲直达和标量交换

<details>
<summary>展开 ptrExchange、redOpArgExchange 与 directBuff 的读写握手</summary>

在 [4.1 的中转例子](#p2p-simple-code)里，`buffs[SIMPLE]` 指向 NCCL 协议区。Simple 原语有些调用还可以选择 **直接读写用户缓冲**。建链时分配协议区的公式仍由 `info->read` 决定。运行时能否绕过这片协议区，再由原语模板 `Direct`、调用方是否请求 direct、`conn.direct`、`regUsed`、`connIndex` 等决定。`loadRecvConn()/loadSendConn()` 先设置 `DirectRead/DirectWrite` 角色标志，`setDataPtrs()` 处理交换，`waitPeer()` 再选择实际地址。带 `offsFifo` 的路径优先用共享池槽位。

| 字段 | 建链时赋给连接的值 | kernel 运行时，该位置里面放什么 |
| --- | --- | --- |
| `ncclSendMem.ptrExchange` 与 `ncclConnInfo.ptrExchange` | 前者是发送控制块里的一个 `void*` 槽，后者保存它的地址（`void**`）。A 指向自己的发送控制块，B 指向同一块的对端映射 | 空为 `nullptr`。提供地址的一方把用户缓冲指针与槽自身地址做 XOR 后写进去，消费方读取，再清为 `nullptr` |
| `ncclSendMem.redOpArgExchange[2]` 与 `ncclConnInfo.redOpArgExchange` | 前者是发送控制块内连着的两个 `uint64_t` 槽，后者指向 `[0]` | Direct Read 的发送方先发布 `redOpArg` 的低 32 位和高 32 位，每槽都附一个就绪位。需要远端标量的接收线程读两槽、重组数值，随后清零 |
| `directBuff` | Simple 原语对象里运行时设置的 `T*` | Direct Write 时选对端输出的视图，Direct Read 时选要读的输入或输出的视图，随后在 `waitPeer()` 加上元素偏移 |
| `redOpArg` 与 `ncclShmem.redOpArgs[]` | `ncclWorkElem.redOpArg` 来自操作参数。若原参数是指针，内核先取值。`setDataPtrs()` 将本地参数放在 `[0]`，接收 Direct Read 归约线程把还原的远端参数放进 `[1+index]` | `ReduceOrCopyMulti()` 按归约类型拿它处理输入。例如 PreMulSum 需要对各输入乘对应系数再求和 |

**控制区里槽的位置也可以直接数。** 以常用 64 位 ABI 为例，`ncclSendMem.head` 位于发送块起点，后面的填充使 `ptrExchange` 位于偏移 128 B，接下来的两个 `uint64_t` 参数槽位于偏移 136 B 和 144 B。`ncclCudaCalloc()` 把分配区清零，所以刚分配好时，交换位置是空的。若同进程的发送块基址为 `0x10000000`，两边 `conn.ptrExchange` 指向 `0x10000080`。在 Direct Write 握手中，如果 B 的 `outputBuf` 是 `0x40000000`，B 在该位置填 `0x50000080`（两个地址 XOR），A 读到它后 XOR 回 `0x40000000`。这些是假设地址，用来区分「指向槽的地址」与「当前发布在槽里的值」。

**Direct Write，看谁把目标地址告诉谁。** A 是数据发送者，B 是用户输出地址的提供者。B 在 `setDataPtrs()` 的 `recvProvider` 分支挂出 `outputBuf`。A 在 `sendAcceptor` 分支得到可用目标并清空指针槽。若本次发送原语请求直达写，A 用 `directBuff + remoteIx + offset` 做目的地址。若调用的接收原语已有同一个本地输出地址，可省去从中转槽复制到输出的步骤。

~~~mermaid
sequenceDiagram
  participant A as GPU A 发数据
  participant X as A 发送控制块的 ptrExchange
  participant B as GPU B 提供用户输出
  B->>X: 等待空槽，发布编码后的 outputBuf
  A->>X: 等非空，读取并清槽
  A->>A: 选择可访问的 B 输出地址作为 directBuff
  A->>B: 将本片写到用户输出的目标区间
  B->>B: 直达接收与本地输出同址时省去复制
~~~

**Direct Read，看谁提供源地址和标量。** A 是源地址提供者，`MaxRecv == 0` 时提供 `inputBuf`，否则提供 `outputBuf`。A 先等指针槽和两个参数槽都空，再写两个参数槽和指针槽。B 从对端映射取得源，归约组（`MaxSend != 0`）还会等两个标量槽都非零并重组。Gather 一侧只用数据地址，仍清空槽以便下次握手。设备在 Direct Read 调用中可让 A 做空发送并由 B 发起 load。

~~~mermaid
sequenceDiagram
  participant A as GPU A 提供源
  participant X as A 发送控制块的交换槽
  participant B as GPU B 拉取和处理
  A->>X: 等指针槽和两参数槽都空
  A->>X: 写带就绪位的 redOpArg 低半和高半
  A->>X: 发布编码后的 inputBuf 或 outputBuf
  B->>X: 看到非空指针并读取
  opt 接收归约组
    B->>X: 等参数两槽就绪并重组标量
    B->>B: 保存到 ncclShmem.redOpArgs 对应输入项
  end
  B->>X: 两参数槽写 0，指针槽写 nullptr
  B->>A: 用 directBuff 读取源 GPU 数据
~~~

例如演示一个 `redOpArg = 0x0000000040000000` 的 64 位参数，低 32 位可以表示 `float 2.0` 的位模式。A 写 `redOpArgExchange[0] = 0x0000000140000000`，`redOpArgExchange[1] = 0x0000000100000000`。第二槽虽然携带的 32 位数值是 0，仍然有 `1 << 32` 这一就绪位。B 检查两槽非零后，把各槽低 32 位取出，再拼回原来的 64 位参数。这里交换的是**处理张量用的标量**。读到的 256 个 `float` 数据仍来自源缓冲。

**同进程指针与已注册用户指针。** 同进程可用 `ptr ^ slotAddress` 解码。A 取得 B 的输出地址、B 取得 A 的源地址时，若 `regUsed` 生效，接收侧应使用工作项中已经映射到当前进程的地址。Direct Write 的 A 取 `dnOutputs[index]`，Direct Read 的 B 按归约或 Gather 取 `dnInputs[index]` 或 `upOutputs[index]`。这时交换槽仍用于配合握手。Host 的 `ncclRegBuffAndExchange()` 先交换用户缓冲 IPC handle 与相对分配基址的偏移，打开对端映射后加回偏移，再把有效地址放到 `ncclWorkElemReg`。本版入队处对这条用户缓冲注册路径有 CUDA Graph、CollNet、机内 P2P 条件和多进程等检查。

源码：[发送控制块布局](../../src/include/comm.h#L92) · [Direct 模式选择](../../src/collectives/device/prims_simple.h#L1017) · [运行时地址与参数交换](../../src/collectives/device/prims_simple.h#L1460) · [工作项标量取值](../../src/collectives/device/common.h#L418) · [用户缓冲 IPC](../../src/enqueue.cc#L1774) · [注册路径条件](../../src/enqueue.cc#L1960) · [工作项的远端地址赋值](../../src/enqueue.cc#L2718)

</details>

<a name="shm"></a>
## 5. SHM (Shared Memory) · 两个 GPU 访问同一份主机共享页

第 1 节的槽在 B 的显存。这一节换成 **B 创建的主机共享页**，A 和 B 的 GPU 仍然读写同一个槽。两个进程各自保存一套地址。先看图中两条地址箭头为什么指向同一片字节，再顺着源码看这些地址如何取得。

![SHM 中 B 创建的同一个主机共享段，分别映射给 A 和 B 的 GPU](transport-buffer-diagrams/05-shm-shared-page.svg)

`shmCanConnect()` 要求 `NCCL_SHM_DISABLE` 未禁用、两端 `hostHash` 相同且 `shmDev` 相同。发送端 `shmSendSetup()` 只申请 `sizeof(ncclSendMem)`，接收端 `shmRecvSetup()` 申请 `sizeof(ncclRecvMem) + sum(buffSizes[p])`。默认两段合计 **9,641,984 B**。每个方向的 bootstrap 信息 `shmConnectInfo` 只需文件名后缀和 `shmSize`。

1. `ncclShmOpen(..., create=1)` 创建 `/dev/shm/nccl-XXXXXX` 临时文件。此分支 `ncclShmSetup()` 实际用 `mkstemp()`、`ftruncate()`、`mmap(..., MAP_SHARED)`、`close()`，创建时再清零。
2. `cudaHostRegister(ptr, shmSize, cudaHostRegisterMapped)` 注册已经映射的主机地址，`cudaHostGetDevicePointer()` 返回 GPU 能解引用的地址。两个视图分别赋给 `resources->hostMem` 和 `resources->devHostMem`。
3. `connect()` 用对端给的名字和长度重新 `open + mmap + register`，保存 `remHostMem / devRemHostMem`，随后 `ncclShmUnlink()` 删除文件名。当时两端已打开的映射仍有效。创建与打开的是同一份物理共享页，每端有自己的地址视图。
4. A 的 `send->conn.buffs[p]` 取 `(char*)(devRemHostMem+1)+offset`，B 的 `recv->conn.buffs[p]` 取 `(char*)(devHostMem+1)+offset`，各自按 `buffSizes[p]` 递增。`head` 指向 A 的发送段，`tail` 指向 B 的接收段。公共建链流程把 connector 复制进 `devPeers`。
5. A 的 GPU store 直接写入 B 的共享主机页，B 的 GPU load 从映射后的同一页读。Simple 按 `tail/head` 周转，LL/LL128 按行内标志接收。SHM 的回调表没有 Proxy 数据推进。释放时 `ncclShmClose()` 做 `cudaHostUnregister()` 和 `munmap()`。

### 5.1 从同一份共享页追两个进程里的指针

| 变量 | A 发送侧保存什么 | B 接收侧保存什么 |
| --- | --- | --- |
| `shmSize / remShmSize` | 本端创建 4,096 B，打开对端段时记 9,637,888 B | 本端创建 9,637,888 B，打开对端段时记 4,096 B |
| `hostMem / devHostMem` | `ncclShmOpen(create=1)` 给出 A 的发送共享段的 CPU 视图和 A GPU 视图 | 同一调用给出 B 的接收共享段的 CPU 视图和 B GPU 视图 |
| `remHostMem / devRemHostMem` | `ncclShmOpen(create=0)` 给出 B 的接收共享段在 A 进程里的 CPU/GPU 视图 | 同一调用给出 A 的发送共享段在 B 进程里的 CPU/GPU 视图 |
| `shmConnectInfo.shmName / shmSize` | 发送给 B 的建链记录含 A 共享文件的名字后缀和长度 | 发送给 A 的建链记录含 B 共享文件的名字后缀和长度 |
| `conn.buffs[SIMPLE]` | `(char*)(devRemHostMem+1) + 524288 + 4915200` | `(char*)(devHostMem+1) + 524288 + 4915200` |

~~~mermaid
sequenceDiagram
  participant A as A 进程
  participant S as B 创建的接收共享段
  participant B as B 进程
  B->>S: 创建并扩展到 9,637,888 B
  B->>S: mmap、CUDA 注册、取得 devHostMem
  B-->>A: bootstrap 传 shmName 和 shmSize
  A->>S: 按名称打开同一段并映射
  A->>S: CUDA 注册并取得 devRemHostMem，随后 unlink 文件名
  A->>S: GPU A 对 devRemHostMem 对应的 Simple 槽写数据
  B->>S: GPU B 待 tail 达标，从 devHostMem 对应的同一槽读取
~~~

沿用 `step=2`、`256 float` 的示例。B 的共享段里，`4,096 B` 的控制区之后依次是 LL、LL128、Simple，槽 2 相对该段的偏移仍是 `6,492,160 B`。因此 A 通过 `(char*)devRemHostMem + 该字节偏移` 所代表的地址写，B 通过 `(char*)devHostMem + 该字节偏移` 所代表的地址读。做实际 C/C++ 加法前要转成 `char*`。两个 GPU 地址可以不同，它们映射同一份共享页。A 的发送共享段按镜像过程打开，B 消费后由该段的 `head` 通知 A。

源码：[SHM 选择](../../src/transport/shm.cc#L131) · [创建两端资源](../../src/transport/shm.cc#L187) · [映射和注册](../../src/misc/shmutils.cc#L108) · [发送端赋值](../../src/transport/shm.cc#L333) · [接收端赋值](../../src/transport/shm.cc#L410) · [释放](../../src/misc/shmutils.cc#L258)

<a name="net"></a>
## 6. NET (Network) · 两端分别申请本地缓冲，由网络搬运数据

NET 是 `struct ncclTransport` 的一种。内置 IB、内置 Socket 与外部插件是 `ncclNet` 函数表的后端选择，共用本节的 `netTransport` 建链和设备交接逻辑。`ncclTopoCheckGdr()` 分开判定发送侧能否让 NIC 读显存、接收侧能否让 NIC 写显存。两端可以得到不同的 `useGdr`。

### 6.1 先看 1,024 B 跨机经过哪里

A、B 各有一个本地 Simple 缓冲。以**独占、无 GDR 的 NET**为开场例子，两个缓冲都在各自主机的映射页中。GPU A 把片写进 A 的本地槽，网络把这片送进 B 的本地槽，GPU B 再加载。图中假定两端各自算出的本地槽号都为 2，两端的地址和进度来自各自的连接。`useGdr` 可让支持的网络路径将相应协议区放在 GPU 显存，数据仍经这两端的缓冲交接。

![NET 跨机数据路径。A 与 B 各用本地槽，两个 Proxy 分别与本地 GPU 交接进度](transport-buffer-diagrams/06-net-two-buffers.svg)

先看图上半部分的 1,024 B，再看为什么 GPU B 要等。B 的 Proxy 先向后端投递目标地址，收到完成并做所需可见性处理后，更新 B 本地的 `tail`。GPU B 依据这个信号读自己的本地槽。

### 6.2 Setup 选模式，Proxy Connect 才分配和注册数据区

1. `sendSetup()/recvSetup()` 选网卡、计算 `req.shared`、`req.useGdr`、`netDev`、`channelId` 等，再连接 Proxy。`graph != NULL` 时采用独占缓冲，`graph == NULL` 时 `NCCL_NET_SHARED_BUFFERS` 可覆盖，默认共享。普通 Ring/Tree 建图连接走独占缓冲，未传图的 Send/Recv 预连接通常用共享缓冲。
2. 发送侧 `ncclTopoGetNetDev()` 可选本地其他 `proxyRank`，例如 PXN（由另一张 GPU 所在的本地 Proxy 使用其邻近 NIC）。接收侧选本 rank 的 Proxy。`sendProxySetup()` 保存 `sendResources`，`recvProxySetup()` 保存 `recvResources` 并调用 `ncclNetListen()`。bootstrap 将接收侧 `ncclNetHandle_t` 交给发送端、将发送侧 `proxyRank` 交给接收端。
3. `sendProxyConnect()` 调用 `ncclNetConnect()`，`recvProxyConnect()` 调用 `ncclNetAccept()`。后端尚未返回有效连接时，`done=0` 以后续推进再试，缓冲布局在连接就绪后构造。满足 `shared`、`maxRecvs > 1` 和 `NCCL_NET_SHARED_COMMS` 等条件时可复用后端连接。共享后端连接和共享数据池各自有作用域。
4. `NCCL_NET_MAP_ADD_POINTER()` 先把每个区域编码成 **bank 编号和字节偏移**，同时累加独占 bank 请求量。`NCCL_NET_MAP_GET_POINTER(map, cpu/gpu, ...)` 用相应的 `cpuPtr` 或 `gpuPtr` 加偏移来恢复地址。对于显存，Proxy 侧的 `cpuPtr` 字段可以保存用于向注册/网络 API 传参的 CUDA 地址，CPU 并不因此可以直接解引用该显存。
5. 独占 device bank 用 `ncclCudaCalloc()`。同进程的 host bank 用 `ncclCudaHostCalloc()`，内部使用 `cudaHostAllocMapped` 并清零。发送侧跨进程 Proxy 的独占 device bank 先按 `CUDA_IPC_MIN` 对齐，再导出 CUDA IPC 句柄，host bank 用 `netCreateShm()` 建共享文件。Host connector 收到 map 后，通过 `netMapShm()` 恢复 CPU/GPU 地址，通过 `cudaIpcOpenMemHandle()` 打开独占或共享显存。共享显存映射在 `comm->proxyState.sharedDevMems[]` 缓存。使用主机数据共享池的跨进程 Proxy 在 `sharedBuffersInit()` 被拒绝。接收侧要求 `map->sameProcess`。
6. 为每个非空 `resources->buffers[p]` 调用 `ncclNetRegMr(netSendComm/netRecvComm, ptr, buffSizes[p], NCCL_PTR_HOST 或 NCCL_PTR_CUDA, &mhandles[p])`。Proxy 保存这组地址、长度和注册句柄。注册成功后回传 `connectMap`，Host connector 用 GPU 视图填连接。

源码：[NET 后端选择](../../src/net.cc#L526) · [两端 Setup](../../src/transport/net.cc#L534) · [接收 Proxy Listen](../../src/transport/net.cc#L1438) · [bank 宏](../../src/transport/net.cc#L74) · [Send Proxy Connect](../../src/transport/net.cc#L1607) · [Recv Proxy Connect](../../src/transport/net.cc#L1898) · [主机页分配助手](../../src/include/alloc.h#L48)

<details>
<summary>展开 connectMap、地址编码与 Proxy 字段</summary>

#### NET 的分配记录怎样变成两个地址视图

| 字段 | 赋值时机和内容 | 谁继续使用 |
| --- | --- | --- |
| `setupReq.rank / localRank / remoteRank` | 保存本 rank、节点内编号、对端 rank。`channelId / connIndex` 保存这条 connector 的通道与索引 | Proxy 用 `localRank` 找共享池、用对端 rank 做连接和接收匹配 |
| `setupReq.shared / useGdr / netDev` | 从 graph 与参数决定是否共享，拓扑函数决定可用的 GDR 与网卡 | Proxy connect 决定放主机还是显存、用哪个网络设备建链 |
| `connectMap.mems[bank]` | 每类分配一个记录，含 `size`、`cpuPtr`、`gpuPtr`。跨进程用到共享文件路径或 IPC 句柄 | Proxy 用注册侧视图，Host connector 用 GPU 视图。`bank` 是分配记录下标 |
| `connectMap.offsets.buffs[p]` | 高位编码是否已设置及 bank 编号，低 29 位是该区域在 bank 里的起点。独占区先记偏移再累加 `mems[bank].size`，共享池的这个区域起点为 0 | `NCCL_NET_MAP_GET_POINTER()` 解码。运行时每个槽的偏移另从 `offsFifo[]` 取 |
| `resources->sendMem / recvMem` | 每个本端 Proxy connector 都从 map 得到两块控制区的视图 | Proxy 更新本端的可读或可写进度，交换 `sizesFifo[]`、`offsFifo[]` |
| `resources->buffers[p] / buffSizes[p] / mhandles[p]` | 依次代表注册起点、注册覆盖长度、网络后端返回的注册句柄 | Proxy 用同一个协议索引取地址、长度和句柄；`ncclNetIsend/Irecv` 传该片地址及对应句柄 |
| `ncclProxySubArgs.posted / received / transmitted / done` | 当前操作从 `base` 起各阶段推进的 step 数，接收端由投递、网络完成、通知 GPU、GPU 消费几个阶段分别更新 | Proxy 用这些值决定处理哪个槽、是否允许重新投递。`requests[]` 按槽保留后端进度对象 |

以无 GDR 的 NET 独占接收侧为例，Proxy 先依次记录 LL、LL128、Simple 的位置，再把两个控制结构追加到同一个 host bank。Simple 的起点是 `524,288 + 4,915,200 = 5,439,488 B`，发送控制区的起点是 `9,633,792 B`，接收控制区的起点是 `9,637,888 B`。源码由这些记录计算出一个 `9,641,984 B` 的主机分配。P2P/SHM 的协议区从控制头之后开始，NET 这条路径的控制区排在协议区之后。

~~~mermaid
flowchart TD
  A["recvProxyConnect · 记录协议段与控制段"]
  A --> M["connectMap · host bank 9,641,984 B"]
  M --> C["cpuPtr + 5,439,488 B · 协议注册地址"]
  M --> G["gpuPtr + 5,439,488 B · GPU 可访问地址"]
  C --> R["ncclNetRegMr · 保存 mhandles Simple"]
  G --> D["recvConnect · 写 conn.buffs Simple"]
  R --> N["接收 Proxy 用于网络请求"]
  D --> K["设备原语用来计算槽地址"]
~~~

源码：[bank 编码与解码](../../src/transport/net.cc#L53) · [connectMap 布局](../../src/transport/net.cc#L122) · [Recv Proxy 分配顺序](../../src/transport/net.cc#L1967) · [Proxy 各子操作字段](../../src/include/proxy.h#L139)

</details>

### 6.3 独占 bank 的精确公式

两端各有自己的 `sizeof(ncclSendMem) + sizeof(ncclRecvMem) = 8,192 B` 控制区，始终放在本端 host bank。普通连接两边的 `conn.buffs[p]` 指向各自本地 Proxy 提供的可访问区域。

| 方向 | `useGdr` | Host bank 组成 | Device bank 组成 |
| --- | --- | --- | --- |
| Send | 0 | LL + LL128 + Simple + 两个控制结构 | 0 |
| Send | 1 | **LL** + 两个控制结构 | LL128 + Simple |
| Recv | 0 | LL + LL128 + Simple + 两个控制结构 | 0 |
| Recv | 1 | 两个控制结构 | **LL + LL128 + Simple** |

发送端 LL 始终放在主机页，`sendProxyProgress()` 会直接检查每行的两个标志。发送 LL128 在主机页时也会检查行尾标志，GDR 显存模式则走已有的发布条件。每端可以是一块主机分配，也可以是一块主机分配加一块显存分配。三个协议段各注册一次，和 `cudaMalloc` 的调用次数是两件事。

### 6.4 共享池的槽位、长度和赋值

`sharedBuffersInit()` 根据 `progressState.localPeers[localRank]->send / recv` 取状态，并增加 `refcount`。每个状态在实际用到时申请 `cudaBuff` 或 `hostBuff`。本版 `NCCL_SHARED_STEPS = 16`、`NCCL_STEPS = 8`、`SENDRECV_SLICEFACTOR = 4`。

~~~text
每个共享槽的字节数 = comm->buffSizes[NCCL_PROTO_SIMPLE] / (NCCL_STEPS * SENDRECV_SLICEFACTOR)
共享池字节数 = p2pnChannels * (NCCL_SHARED_STEPS / NCCL_STEPS)
              * comm->buffSizes[NCCL_PROTO_SIMPLE] / SENDRECV_SLICEFACTOR
协议槽偏移 = (channelId * NCCL_SHARED_STEPS + slot) * 每个共享槽的字节数
~~~

默认 4 MiB Simple 下，共享槽 **128 KiB**，每个 P2P channel 对池容量贡献 **2 MiB**。例如 `p2pnChannels=8` 时，一个方向的一种内存类型申请 **16 MiB**，含 128 个池槽。独立的连接只保存一份 Simple 池地址并按整个池注册，LL 和 LL128 地址为空。运行中每条连接的 `offsFifo[step % 8]` 保存 **当前片在池里的字节偏移**。Proxy 按 `maxDepth = min(8, 16 / args->nsubs)` 管理在途深度，再用 `sharedBuffSlot * args->nsubs + subIndex` 一类索引划分池槽。以 `channelId=3`、池内通道槽号 2 为例，偏移是 `(3 × 16 + 2) × 131,072 = 6,553,600 B`。

~~~mermaid
flowchart TD
  M["本端 Proxy connectMap"] --> H["独占 Host bank · sendMem 和 recvMem"]
  M --> D["协议数据 · 独占段或共享 Simple 池"]
  H --> C["Host connector 填 head / tail / FIFO 指针"]
  D -->|"GPU 地址视图"| C
  D -->|"注册用地址和覆盖长度"| R["Proxy 持有 buffers 和 mhandles"]
  C -->|"复制 connector"| G["设备 devPeers"]
~~~

`sendConnect()/recvConnect()` 把 `NCCL_NET_MAP_GET_POINTER(map, gpu, buffs[p])` 写入 `conn.buffs[p]`，把 GPU 可用的 `recvMem->sizesFifo` 写入 `conn.sizesFifo`，仅共享路径配置 `conn.offsFifo`。发送 connector 的 `head` 由本地发送 Proxy 更新，`tail` 由本地 GPU 发布。接收 connector 的 `tail` 由本地接收 Proxy 更新，`head` 由本地 GPU 消费后返回。两端的这些指针都来自各自本地的连接资源。独占区 `offsFifo` 为空，GPU 使用固定槽距。

**可选 GDRCopy 控制区。** 同进程发送侧在 `ncclGdrCopy` 可用且同步开关开启时，额外映射一个 `uint64_t` 作 `head`。接收侧在 `ncclGdrCopy` 可用时申请两个 `uint64_t`，可分别用于 `tail` 和 flush 所用的 CPU 读地址。`ncclGdrCudaCalloc()` 会把映射量对齐到 64 KiB，并申请对齐余量。1 或 2 个字段的这两种情形，底层传给显存分配器的请求均为 `65,536 + 65,535 = 131,071 B`，映射 64 KiB。这是同步/可见性资源，与 `useGdr` 控制的协议数据位置分别判断。

源码：[共享池大小和地址](../../src/transport/net.cc#L1102) · [发送 connector 赋值](../../src/transport/net.cc#L818) · [接收 connector 赋值](../../src/transport/net.cc#L930) · [GDRCopy 分配](../../src/include/gdrwrap.h#L666)

<a name="net-offset-example"></a>
#### 例子：offsFifo[2] 到底填了什么

固定默认 `NCCL_BUFFSIZE=4 MiB`、`p2pnChannels=8`、`channelId=3`，并假定只有一个 sub，`base=0`、`posted=2`。这里的 sub 是 Proxy 当前这项工作中的一条连接子任务。这一片仍举 256 个 `float`（1,024 B）。

| 计算项 | 代入结果 |
| --- | --- |
| 当前 connector 的 FIFO 索引 | `buffSlot = (base + posted) % NCCL_STEPS = 2`。`offsFifo` 只有 8 项 |
| 该 channel 的共享池子槽号 | `maxDepth = min(8,16/1) = 8`，`sharedBuffSlot = posted % maxDepth = 2`。单 sub 的索引为 `2*1+0=2` |
| 共享池的全局槽号 | `globalSlot = 3*16 + 2 = 50`。这里每个 channel 在池里预留 16 槽 |
| 每个共享槽预留的字节数 | `slotSize = 4,194,304 / (8*4) = 131,072 B` |
| `offsFifo[2]` 的内容 | Proxy 写 `50 * 131,072 = 6,553,600`。这是相对协议池基址的**字节偏移** |
| GPU 处理时的地址 | `connEltsFifo` 是 `float*`，GPU 读 `offsFifo[2] / sizeof(float) = 1,638,400`，加到指针上。对应的字节地址就是 `conn.buffs[SIMPLE] + 6,553,600` |
| `sizesFifo[2]` 的内容 | 在发送方向，GPU 在 `waitPeer()` 中写 `256 * 4 = 1,024`。这给发送 Proxy 描述本次负载；Simple 还要等 `tail` 发布 |

~~~mermaid
sequenceDiagram
  participant P as 接收 Proxy
  participant Q as 本地 offsFifo 和 tail
  participant N as 网络后端
  participant G as 接收 GPU
  P->>Q: offsFifo 槽 2 写 6,553,600
  P->>N: irecv 用本地池基址加该偏移
  N-->>P: 数据落槽，test 完成
  P->>P: 如需 GDR 可见性处理，先 flush
  P->>Q: 发布可读的 tail
  G->>Q: tail 到位后读 offsFifo 槽 2
  G->>G: 从设备池基址加 6,553,600 处加载此片
  G-->>P: 更新 head，允许回收
~~~

发送方向也由它的 Proxy 先写本地 `offsFifo[2]`，再发布可写 `head`。发送 GPU 等可写后查偏移，写数据并发布 `tail`，由发送 Proxy 提交网络。A 的发送池基址与 B 的接收池基址各自独立，同样的槽号或偏移值只表示各自池里的位置。在独占模式中 `conn.offsFifo == NULL`，本例同一个槽 2 直接用 `2 * 524,288 = 1,048,576 B` 的固定协议内偏移。

源码：[发送 Proxy 写 offset](../../src/transport/net.cc#L2494) · [接收 Proxy 写 offset 和投递](../../src/transport/net.cc#L3143) · [GPU 写长度、读字节偏移](../../src/collectives/device/prims_simple.h#L354)

### 6.5 注册到底注册给谁

网络操作把缓冲地址交给后端。对于内置 IB，注册也会得到描述这段可用内存的句柄。GPU 在自己的地址空间里按指针加载数据，网络后端则查注册句柄。

<details>
<summary>展开 IB 注册缓存、Socket 与外部插件的差别</summary>

| 后端 | 注册回调和返回结果 | 运行时如何接收 |
| --- | --- | --- |
| 内置 IB | `ncclNetRegMr() → ncclIbRegMr()` 按系统页计算起点和页数，在同一网络设备的缓存里按相同页起点与页数匹配。缓存未命中调用 `ibv_reg_mr` 或支持 Relaxed Ordering 时的 `ibv_reg_mr_iova2` 封装，返回 `ibv_mr*` 并保存到 `mhandles[p]` | `ncclIbIrecv()` 向接收 QP 投递用于完成通知的 receive WR，并由 `ncclIbPostFifo()` 把目标地址、大小、tag、`rkey` 等发布到发送端。发送 `ncclIbIsend()/ncclIbMultiSend()` 用本地 `lkey` 和对端 `rkey` 提交 RDMA Write，最后的 Write with Immediate 配合接收完成。`ncclIbTest()` 轮询 CQ |
| 内置 Socket | `ncclSocketRegMr()` 只检查 `NCCL_PTR_HOST`，接受主机指针。此回调没有 verbs MR | `ncclSocketIrecv()` 存下目标 host 地址和上限，`ncclSocketTest()` 推进 socket 头部及负载，将数据收进该地址。GPU 随后读映射页 |
| 外部 `ncclNet` 插件 | NCCL 传入指针、字节数、地址类型和输出句柄位置，具体注册由插件实现 | NCCL 通过插件 `irecv/test/iflush` 等推进，数据面的内部实现由插件决定 |

NCCL 的注册调用次数和 IB 新建 MR 的数量是两个指标。共享池用同一页范围时可命中缓存，增加引用数。IB 后端为地址发布 FIFO、接收 flush 等准备的内部 MR 也应单独统计。连接释放在 Proxy free 回调里按协议注销句柄，释放独占 bank 或归还共享池引用。IB `ncclIbDeregMr()` 引用归零时才注销缓存 MR。

源码：[NET 注册封装](../../src/include/net.h#L147) · [IB 注册缓存](../../src/transport/net_ib.cc#L2616) · [IB 数据发送](../../src/transport/net_ib.cc#L2887) · [IB 接收](../../src/transport/net_ib.cc#L3470) · [IB CQ](../../src/transport/net_ib.cc#L3729) · [Socket 接收](../../src/transport/net_socket.cc#L1781) · [Socket 注册](../../src/transport/net_socket.cc#L1710) · [NET Proxy 释放](../../src/transport/net.cc#L2099)

</details>

### 6.6 逐项对应 Proxy 运行代码

~~~mermaid
sequenceDiagram
  participant A as GPU A
  participant S as 发送 Proxy
  participant N as 网络后端
  participant R as 接收 Proxy
  participant B as GPU B
  R->>N: irecv 发布 B 端槽地址和句柄
  opt 共享池
    S->>A: 写 offsFifo，再发布可写进度 head
  end
  A->>S: 写 A 端槽和 sizesFifo，发布 tail
  S->>N: isend 提交 A 端地址和句柄
  N->>R: 把数据写入 B 端槽，test 报告完成
  opt Simple 接收 GDR 且有数据
    R->>N: iflush 或 GDRCopy 读，确认设备可见
  end
  R->>B: 发布 B 端 tail
  B->>B: waitPeer 定位槽，GPU load / copy / reduce
  B->>R: 消费后推进 B 端 head
~~~

- **发送端** `sendProxyProgress()` 给共享连接发可写额度，等 `sizesFifo[buffSlot] != -1`。Simple 还等 `recvTail > base + transmitted`。选出独占槽或共享池地址后，用 `mhandles[p]` 调 `ncclNetIsend()`，成功提交才清回 `sizesFifo`。等待 `ncclNetTest()` 完成，随后回收槽位。独占路径通过推进 `sendHead` 放行 GPU。
- **接收端** `recvProxyProgress()` 用 `ptrs[]/sizes[]/tags[]/mhandles[]` 提交 `ncclNetIrecv()`。独占地址是 `localBuff + buffSlot * stepSize`。共享地址是 `localBuff + offset`，同一 `offset` 先写到 `offsFifo`。`ncclNetTest()` 完成后，只有总长度大于 0、Simple 且该组启用 GDR 时进入可见性处理。若有 `gdcFlush`，源码仅在 x86-64 通过 CPU 的 PCIe 读做 flush，其他架构返回错误。若未配置这个地址，调用 `ncclNetIflush()` 并在有待完成请求时继续等 `test`。随后才向 GPU 发布 `recvTail`。
- **GPU B** 从 `devPeers[A].recv[connIndex].conn` 取 B 本地的 `buffs[p]`。Simple 读 `tail`，按槽地址加载数据。无 GDR 时它直接从映射的主机页加载，有 GDR 时从 GPU 可访问的显存加载。LL/LL128 用行内标志确认数据就绪。CPU Proxy 检查 B 的 `head` 后回收 slot。

源码：[NET Send Proxy 进度](../../src/transport/net.cc#L2411) · [NET Recv Proxy 进度](../../src/transport/net.cc#L2976) · [接收投递](../../src/transport/net.cc#L3143) · [可见性处理](../../src/transport/net.cc#L3308) · [发布 tail](../../src/transport/net.cc#L3425)

<a name="collnet"></a>
## 7. CollNet (Collective Network) · 插件直接接收归约结果

CollNet transport 是节点内 head GPU 通往集合网络的边。本版由插件提供 `ncclCollNet`，需要初始化判定支持并启用 `NCCL_COLLNET_ENABLE=1` 等条件。下文只讲 head 与网络的连接。本机 GPU 之间的 scatter/reduce、broadcast/gather 用的是各自建立的普通连接，也可能走 P2P/SHM。

### 7.1 先看 GPU 要读哪一片归约结果

CollNet 例子换成集合操作。head GPU 把机内处理过的数据写到发送半区，插件读取参与节点的数据并将归约结果放入接收半区。下面的 **262,144 B** 是四个子任务例子中**每个子任务**的块长，这个例子用于讲如何定位结果。图中高亮的是第 4 片。[查看本例算式](#collnet-example)。

![CollNet 的发送区、插件归约与接收区。放大接收区四片结果，分别标出组起点和第 4 片起点](transport-buffer-diagrams/07-collnet-group.svg)

### 7.2 谁负责 setup，如何分配、注册和回传

1. `initTransportsRank()` 为各 channel 的 head 调用 `ncclTransportCollNetSetup()`，先 Recv 再 Send。网络伪 peer 的索引是 `nRanks`。本版枚举 `collNetRecv=0`、`collNetSend=1`，因此主要对应设备 `devPeers[nRanks].recv[0]` 和 `devPeers[nRanks].send[1]`。参与者用 bootstrap 聚合 CollNet handle，失败通过 `ncclTransportCollNetCheck()` 等路径禁用 CollNet 并使用可用的普通算法。
2. `recvSetup()/sendSetup()` 选 `netDev`、分别判定 `useGdr`，把请求发给本 rank 的 Proxy。`recvProxySetup()` 获取 `sharedListen()` 的集合网络句柄，`sendProxySetup()` 保存发送参数。`recvProxyConnect()/sendProxyConnect()` 用 `sharedConnect()` 获取或复用 `collNetComm`。
3. 成功连接后，两个方向各调用一次 `ncclCudaHostCalloc()` 创建 **8,192 B** 控制 bank，各包含 `ncclSendMem` 与 `ncclRecvMem`。`sharedBuffersInit()` 使用 `comm->proxyState.progressState.collNet`。实际启用 GDR 时取 `cudaBuff`（`ncclCudaCalloc`），否则取 `hostBuff`（`ncclCudaHostCalloc`）。同一类型按需只分配一次，每个物理池的请求量是 `2 * comm->nChannels * comm->buffSizes[NCCL_PROTO_SIMPLE]`。如果收发判定选了不同的内存类型，两种池都可能分配，各自仍按完整公式申请。`nChannels=8`、默认 Simple 时，每个池 **64 MiB**。
4. 两端各自把 `map->offsets.buffs[SIMPLE]` 绑定到共享 bank，调用 `collNetRegMr(collNetComm, poolBase, poolSize, HOST 或 CUDA, &handle)` 对整个池注册。Recv 句柄写入 `resources->mhandles[SIMPLE]`，Send 自己的句柄写入 `resources->sendMhandles[SIMPLE]`。`recvProxyConnect()` 把接收侧的 `reqFifo` 和 `mhandles[]` 经 `collNetSendConnectInfo` 回传给发送侧，发送侧保存为 `reqFifo`、`recvMhandles[]`，供 `collNetIallreduce()` 同时使用源和目的注册句柄。`reqFifo` 是 Recv Proxy 资源对象内的数组，传的是 Host 请求槽地址。
5. CollNet Host/Proxy 同进程，Proxy connect 返回 `&resources->map`。Host `sendConnect()/recvConnect()` 从 map 生成 GPU `conn.buffs[SIMPLE]`、`head`、`tail`、`offsFifo`，发送端还填 `sizesFifo` 并初始化为 `-1`。连接复制进 `channel->devPeers[nRanks]`。可选 GDRCopy 与普通 NET 的同步路径一样，发送侧申请 1 个或接收侧申请 2 个控制字段。Proxy free 调用 `collNetDeregMr()`，共享池的销毁由 `sharedBuffersDestroy()` 用 `state->size` 避免重复执行。

源码：[CollNet 初始化](../../src/init.cc#L2070) · [虚拟网络 peer 与连接复制](../../src/transport.cc#L739) · [发送注册](../../src/transport/coll_net.cc#L1318) · [接收注册和句柄交接](../../src/transport/coll_net.cc#L1491) · [GDRCopy 控制字段](../../src/transport/coll_net.cc#L1369) · [插件注册接口](../../src/include/coll_net.h#L134)

### 7.3 共享池如何分区，GPU 怎样接收归约结果

CollNet 只支持 Simple。每池有发送和接收两个半区，半区各有 8 个 step，每个 step 给 `nChannels` 个通道预留空间。`sharedBuffersGet()` 计算 `slotSize = buffSizes[SIMPLE] / 8`，`offset = ((type * 8 + slot) * nChannels + channel) * slotSize`。`type=0` 是发送，`type=1` 是接收。实际进度按每组最多 **8 个 sub** 处理。组起点 + `subInGroup * args->chunkSize` 取得组内紧凑地址。**池预留槽容量与实际 group 里每份结果的字节跨度要分别看。**

~~~mermaid
flowchart TD
  P["Simple 池 · 2 × nChannels × buffSizes[SIMPLE]"] --> S["发送半区 · type 0 · 8 个 step"]
  P --> R["接收半区 · type 1 · 8 个 step"]
  S -->|"GPU 用 offsFifo 写本地归约数据"| I["插件 iallreduce · 同时接收两个地址和注册句柄"]
  I -->|"结果写入 reqFifo 指定位置"| R
  R -->|"Proxy 发布 offsFifo 和 tail"| G["GPU head 用 Simple 原语读取结果"]
~~~

接收这一片的完整次序如下。

1. **Recv Proxy 安排结果地址。** `recvProxyProgress()` 在接收半区计算组起点，把 `localBuff + offset` 放进 `reqFifo[group][buffSlot].recvBuff`。为防止覆盖前一片，按 group 和 step 管理可同时使用的槽位。
2. **Send Proxy 让本地 GPU 写入。** `sendProxyProgress()` 写发送侧 `offsFifo[buffSlot]`，发布 `head`，等待 GPU 写好该片的 `sizesFifo` 和 `tail`，然后检查 Recv Proxy 是否发布了 `recvBuff`。
3. **集合网络归约并写回。** 每组最后一个 sub 提交 `collNetIallreduce(collNetComm, sendAddress, recvBuff, count, dtype, redOp, sendMhandle, recvMhandle, request)`。`count` 由该组字节数除以元素字节数得出。完成时 `collNetTest()` 后清空 `reqFifo[group][buffSlot].recvBuff`，以此通知 Recv Proxy。
4. **Recv Proxy 把已完成槽交给 GPU。** 观察到 `recvBuff == NULL` 后，对非空 GDR 结果走可见性处理（`collNetIflush()` 或 GDRCopy 读）。结果可读后写 `offsFifo[buffSlot]`，执行同步屏障并推进 `tail`。GPU 用 `head` 反馈消费进度。
5. **GPU 原语从网络伪 peer 读取。** `RunWork<ncclFuncAllReduce, ..., NCCL_ALGO_COLLNET, NCCL_PROTO_SIMPLE>` 使用 `tree->out` 指向网络伪 peer。在 broadcast 线程组用连接号 0。若有下行 peer，`recvCopyDirectSend()` 从网络结果缓冲取数据，复制到本地输出并向机内后继发送。无下行 peer 则用 `recv()` 将结果写入本地输出。网络结果缓冲由 Simple 原语 `waitPeer()` 以 `buffs[SIMPLE] + offsFifo[step % 8]` 的字节地址读取。

源码：[池大小与分区](../../src/transport/coll_net.cc#L1097) · [Send Proxy 提交归约](../../src/transport/coll_net.cc#L2008) · [Recv Proxy 给插件结果地址](../../src/transport/coll_net.cc#L2317) · [Recv Proxy 发布结果给 GPU](../../src/transport/coll_net.cc#L2445) · [tree->out 赋值](../../src/graph/connect.cc#L733) · [CollNet 设备 AllReduce](../../src/collectives/device/all_reduce.h#L1302) · [插件接口](../../src/include/coll_net.h#L172)

<a name="collnet-example"></a>
### 7.4 同一组的四片数据怎样找到各自的结果

先认清这里有两个数组。`reqFifo[group][buffSlot]` 是**两个 CPU Proxy** 的交接槽，`offsFifo[buffSlot]` 是**一个 Proxy 和它的 GPU** 的交接表。两个数组可以在同一个 step 使用相同的 `buffSlot`，内容和使用者不同。

| 结构体和变量 | 谁赋值，值是什么 | 下一步谁使用 |
| --- | --- | --- |
| `ncclDirect.out`，设备代码的 `tree->out` | 初始化对网络 head 设置为 `comm->nRanks`。这是网络伪 peer 编号 | GPU 的 reduce/broadcast 线程组按此编号查 `devPeers[nRanks].send[1]` 或 `recv[0]`。这里的 head GPU 指机内负责接入网络的 rank |
| `collNetSendConnectInfo.reqFifo` | Recv Proxy 在建链时填写，值是它自己资源里 `reqFifo` 数组的地址 | Send Proxy 建链时保存这个地址，运行中用它查看或更新相同请求槽 |
| `reqSlot.recvBuff` | Recv Proxy 先填该组结果区的**基址** | Send Proxy 把它传给 `collNetIallreduce()`。请求完成后，Send Proxy 把它写成 `NULL`，通知 Recv Proxy |
| `reqSlot.size` | Send Proxy 填 `args->sharedSize[sharedBuffSlot]`，即该组每个 sub 对应的字节跨度 | Recv Proxy 按组内 sub 数算可见性处理的总长度 |
| `sendMhandles[SIMPLE] / recvMhandles[SIMPLE]` | 前者来自 Send Proxy 注册的池，后者来自 Recv Proxy 注册并交换的句柄 | 发送侧提交插件 AllReduce 时把输入和结果两侧的句柄一起传入 |
| `args->chunkSize` | 由 Host 工作信息传给 Proxy，当前集体操作中每个 sub 的分块字节数 | Proxy 用它把组内数据紧凑排放，并给每个 GPU connector 填各自的 `offsFifo` |

假定 `nChannels=8`、`base=0`、`sharedBuffSlot=2`、`buffSlot=2`，group 0 有四个正在处理的 sub，编号 0～3，`args->chunkSize=262,144 B`。默认 Simple 槽容量 `slotSize=4,194,304/8=524,288 B`，每个发送或接收半区 `8 * 8 * 524,288 = 33,554,432 B`。

| 计算位置 | 本例的结果 |
| --- | --- |
| Send Proxy 放置 group 0 的起点 | `((0*8+2)*8+0)*524,288 = 8,388,608 B`，相对发送侧池基址 |
| Recv Proxy 给插件发布的 group 0 结果起点 | `((1*8+2)*8+0)*524,288 = 41,943,040 B`，相对接收侧池基址 |
| 插件处理的整组数据 | `4 * 262,144 = 1,048,576 B`。以 `float` 为例，传 `count=262,144` 个元素 |
| sub 3 的这片结果 | Recv Proxy 给 sub 3 的设备连接写 `offsFifo[2] = 41,943,040 + 3*262,144 = 42,729,472`。GPU 用这个偏移取结果的第 4 片 |

~~~mermaid
sequenceDiagram
  participant S as Send Proxy
  participant F as Host reqFifo 的槽
  participant N as CollNet 插件
  participant R as Recv Proxy
  participant G as head GPU
  R->>F: recvBuff 指向接收池中整组起点
  S->>N: 提交 iallreduce，四片作为一组
  N-->>S: test 完成，结果已写入该组缓冲
  S->>F: recvBuff 写 NULL，通知结果完成
  R->>F: 读 size 并判断这一组是否已完成
  R->>G: 可读后写 sub 3 的 offsFifo[2]，发布 tail
  G->>G: recv[0].conn 取池基址，加 42,729,472 B 读取
  G-->>R: 更新 head
~~~

假设两方向使用同一种内存，发送与接收半区可以在同一物理池里。若二者选择不同类型，公式仍从各自的池基址计算。图里的插件操作可以覆盖整组，设备 connector 最后仍按自己的 `offsFifo` 只处理自己的结果。

源码：[reqSlot 定义](../../src/transport/coll_net.cc#L223) · [建链传 reqFifo](../../src/transport/coll_net.cc#L1574) · [组内源与目标地址](../../src/transport/coll_net.cc#L2024) · [接收区偏移写给 GPU](../../src/transport/coll_net.cc#L2465)

<a name="primitives"></a>
## 8. GPU 到底用什么接收

**接收方有两个层次。** NET 的网络接收由 CPU Proxy 调后端 API，CollNet 的网络结果由插件的 `iallreduce` 写入目标槽。GPU 看到的是 `ncclConnInfo` 中的 GPU 地址，使用 kernel 内的设备原语执行 load/copy/reduce。P2P 和 SHM 的数据流直接发生在 GPU 发起的内存访问之间。

| GPU 使用的协议 | 连接从哪取 | 槽地址如何算 | 何时实际读取与处理 |
| --- | --- | --- | --- |
| Simple | `loadRecvConn(&ncclShmem.channel.devPeers[peer], connIndex, e)`，取 `recv[connIndex].conn` | 独占是 `buffs[SIMPLE] + (step % 8) * (buffSizes[SIMPLE] / 8)`，有 `offsFifo` 时用其中的字节偏移。P2P 用户缓冲直达可选 `directBuff` | `RoleWaitRecv` 等 `tail >= step + StepPerSlice`，`waitPeer()` 将源地址放进 `ncclShmem.groups[group].srcs[]`。线程同步后 `ReduceOrCopyMulti()` 让 worker 做加载、复制或归约。对齐的批量数据路径可用 `Fetch128` 向量加载。`postPeer()` 推进 `head` |
| LL | 构造器用 `devPeers[peer].recv[0].conn`，`loadRecvConn()` 把 `buffs[LL]` 转成 `ncclLLFifoLine*` | `recvOffset(i) = (recvStep[i] % 8) * stepLines`，单位是 16 B 的行，再加线程负责的行偏移 | `readLL()` 用 `ld.volatile.global.v4.u32` 加载 `data1, flag1, data2, flag2`。两个标志都等于 `NCCL_LL_FLAG(recvStep[i]+1)` 才取出数据，完成后更新接收 step 和 `head` |
| LL128 | 构造器用 `devPeers[peer].recv[0].conn`，`loadRecvConn()` 把 `buffs[LL128]` 转成 `uint64_t*` | `recvOffset(i) = (recvStep[i] % 8) * stepSize`，LL128 的 `stepSize` 以 `uint64_t` 为单位，再加各 lane 的地址偏移 | `load128()` 用 `ld.volatile.global.v2.u64` 取一对 64 位值。每组 8 个 lane 中负责标志的线程比对 `recvStep[i]+1`，`__any_sync()` 让同一 warp 一起等待，之后在寄存器做复制/归约并推进 `head` |

上表 Simple 的两个地址公式都以字节为单位。原语中 `connEltsFifo` 是 `T*`，因此共享偏移用 `offsFifo[slot] / sizeof(T)` 转成元素数，独占公式里的 `stepSize` 也先除以 `sizeof(T)`。例如一个占 4 B 的 `float`，默认 Simple 独占槽地址每次增长 131,072 个元素，对应 524,288 B。

~~~mermaid
flowchart TD
  C["GPU 从 conn 取协议缓冲地址"] --> P{"本次工作项的协议"}
  P -->|"Simple"| S["等 tail · 用固定槽距或 offsFifo 找源地址"]
  P -->|"LL"| L["加载 16 B 行 · 检查两个 32 位标志"]
  P -->|"LL128"| W["warp 加载 128 B 行 · 检查行尾 64 位标志"]
  S --> O["复制或归约，再返回 head"]
  L --> O
  W --> O
~~~

Simple 的发送 GPU 在写数据的线程组经过 barrier 后执行 `__threadfence_system()` 并发布 `tail`。NET 和 CollNet 则由接收 Proxy 在网络完成及所需 flush 后发布 `tail`。此后，从 kernel 角度看，等待 `tail` 和决定目标槽地址走同一套 Simple 模板。CollNet 网络边和 NET 共享池只肩负 Simple，独占路径能容纳三种协议，是否选到 LL128 仍由算法与协议调优决定。

接收到了也不一定立即写 `recvbuff`。例如 Ring AllReduce 的 Simple 原语中，`recvReduceSend()` 可以加载槽数据、和本地输入做归约并送下一跳，`directRecvReduceCopySend()` 会归约并同时写用户输出及下一跳，最终的 `directRecv()` 负责接收最后一块。在直达地址已经是本地输出地址的条件下，`genericOp()` 可以省去这次本地复制。

源码：[Simple 等待与地址选择](../../src/collectives/device/prims_simple.h#L347) · [Simple 数据处理与进度发布](../../src/collectives/device/prims_simple.h#L620) · [向量化复制或归约](../../src/collectives/device/common_kernel.h#L2353) · [LL 加载与标志检查](../../src/collectives/device/prims_ll.h#L422) · [LL128 warp 等待](../../src/collectives/device/prims_ll128.h#L774) · [LL128 加载指令](../../src/collectives/device/op128.h#L33)

### 三种协议怎样认出这是第 2 步的新数据

对于协议缓冲模式，还是选 `step=2`，假设这次 Simple 每片推进 1 step。每个协议都定位到自己缓冲的第 2 槽，接收端用不同的就绪信息来识别本轮。

| 协议 | 第 2 槽相对本协议基址 | 判断第 2 步数据可读时，GPU 具体观察什么 |
| --- | ---: | --- |
| Simple | `2 * 524,288 = 1,048,576 B`（独占例） | 先看到 `*tail >= 3`，然后才由 worker 加载槽区数据 |
| LL | `2 * 65,536 = 131,072 B` | 看接收行里的 `flag1` 和 `flag2`，两个都要与 `NCCL_LL_FLAG(3)` 一致 |
| LL128 | `2 * 614,400 = 1,228,800 B` | 接收 warp 的标志线程要求行尾 64 位标志为 `3`，warp 仍有线程报告未就绪就继续加载 |

~~~mermaid
flowchart TD
  C["接收原语按协议取 buffs，按进度找槽"]
  C --> S["Simple · 查控制区 tail"]
  C --> L["LL · 16 B 行排布 data1 / flag1 / data2 / flag2"]
  C --> Q["LL128 · 128 B 行前 120 B 数据，末尾 8 B 标志"]
  S -->|"tail 达到 3"| W["worker 读取并复制或归约"]
  L -->|"两个 flag 均达到该步期望值"| W
  Q -->|"warp 判定需要的标志均匹配"| W
  W --> H["推进 head，供之后的发送或 Proxy 复用槽"]
~~~

LL 和 LL128 的老槽可能还留着上一轮的数据。同一个槽在下一轮要核对新的接收 step 期望标志，因而可以区分这次要读的片。设备到该槽的实际 load 仍使用 `conn.buffs[协议]` 加上行号、线程偏移等信息。

源码：[LL 的行地址和期望标志](../../src/collectives/device/prims_ll.h#L120) · [LL128 的行地址](../../src/collectives/device/prims_ll128.h#L153) · [LL128 的 warp 检查](../../src/collectives/device/prims_ll128.h#L774)

### 在源码里跟踪某一个缓冲时

先记录 `channelId`、`peer`、`connIndex`、`send/recv` 四项，定位 `peers[]` 里恰好一条 Host connector。沿该 transport 的 `connect()` 找到 `conn.buffs[protocol]`，反查 `resources->devMem`、`devHostMem` 或 `connectMap` 对应 bank 的原始分配与注册。最后在 `devPeers[]` 取同一条连接，把运行中的 `step % 8` 代入所在协议的地址公式。`sizesFifo` 回答本片写了多少字节，`offsFifo` 回答共享池里的本片从哪里开始，`tail/head` 回答什么时候能读、什么时候可复用。

本文记录的是对目标分支的静态源码追踪和容量计算。

<a name="allocation-reference"></a>
## 附表 · 四种 Transport 的容量速查

下表按 **A→B 一条已建逻辑边**，采用 x86-64 默认协议容量。`MiB = 1,048,576 B`。表中的分配量是代码传入 allocator 的请求量，页和驱动内部额外开销由运行环境决定。网络额外的 GDRCopy 同步分配单列在对应章节。

| 路径 | 申请几个物理块，申请多大 | 申请后的注册或映射 |
| --- | --- | --- |
| P2P Write | A 一块 **2 MiB**（发送控制区对齐），B 一块 **10 MiB**（接收控制区和三个协议）。合计 **12 MiB** | `cudaMalloc`，导出 CUDA IPC 句柄。同进程直接使用 peer 可访问地址，跨进程打开句柄 |
| P2P Read | A 一块 **6 MiB**（发送控制区和 Simple），B 一块 **6 MiB**（接收控制区和 LL、LL128）。合计 **12 MiB** | 同上。Simple 数据区改由发送侧拥有 |
| SHM | A 一个 **4,096 B** 的共享段，B 一个 **9,637,888 B** 的共享段。两个 GPU 映射各自打开的共享段 | `mmap` → `cudaHostRegister(..., cudaHostRegisterMapped)` → `cudaHostGetDevicePointer` |
| NET 独占，无 GDR | A、B 各一个 **9,641,984 B** 的主机 bank，各含两块控制区与三个协议区域 | `cudaHostAllocMapped`，每端对三个区域各调用一次 `ncclNetRegMr()` |
| NET 独占，两侧均用 GDR | A 一块 **532,480 B** 的主机 bank（含 LL）和一块 **9,109,504 B** 显存；B 一块 **8,192 B** 主机 bank 和一块 **9,633,792 B** 显存 | 按协议地址的内存类型分别注册。示例以各自 Proxy 与 rank 同进程为前提 |
| NET 共享 | 每端每连接一个 **8,192 B** 控制 bank。每个 Proxy 上按本地 rank、发送或接收方向共享一个 Simple 池，每种实际用到的内存类型按需分配，**每池 `p2pnChannels × 2 MiB`** | 每连接对所用的整个共享池调用一次 `ncclNetRegMr()` |
| CollNet | 每个已建的网络方向一个 **8,192 B** 控制 bank。每个 Proxy communicator 按实际内存类型分配共享 Simple 池，**每池 `nChannels × 8 MiB`**，内含发送半区及接收半区 | 每方向对所用的整个池调用一次 `collNetRegMr()`，结果由插件解释 |

P2P Write 和 Read 的总量在这个默认例子里碰巧相同，两个端点的占用却不同。SHM 以 4 KiB 控制结构相加，P2P 则在相加后按 2 MiB 对齐，不能把这两种布局用同一公式。实际的 IB Memory Region 数还受注册缓存复用、设备和连接内部控制区影响。
