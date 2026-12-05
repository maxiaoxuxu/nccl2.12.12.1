# NCCL 2.12.12 四种 Transport 的中转缓冲区与 GPU 接收

这篇只先回答三个问题。**一片数据放在哪儿？这些数字怎么来的？GPU 怎么知道何时去读？** 全文先用 A 发给 B 的一个例子。想查某个结构体的完整字段和源码位置，可以直接打开 [源码查阅页](15_传输缓冲区源码查阅.md)。

| 想先弄懂什么 | 从这里读 |
| --- | --- |
| 一片数据从 A 到 B 的过程 | [1. 先看发生了什么](#slice-example) |
| 哪些数字是代码给的，哪些是算出来的 | [2. 数字从哪里来](#sizes) |
| `buffs`、`head`、`tail`、`step` 和两个 FIFO 是干嘛的 | [3. GPU 靠哪些字段收发](#connector-fields) |
| 换一种 Transport，数据放到哪里 | [4. P2P](#p2p) · [5. SHM](#shm) · [6. NET](#net) · [7. CollNet](#collnet) |
| 换协议以后，GPU 怎么知道已经收到 | [8. Simple、LL、LL128](#primitives) |

本文对应 [NCCL 2.12.12](../../makefiles/version.mk)。主例使用 x86-64 主机、默认协议容量、一个通道上的 A→B 单向 P2P Write，协议选 Simple。主例省略用户缓冲直达的优化，先看经过中转内存的路径。

<a name="slice-example"></a>
## 1. 先看发生了什么

应用已经给了 A 的输入数组 `sendbuff` 和 B 的输出数组 `recvbuff`。**算例给定**本次搬运下标 1024 到 1279 的 256 个 `float`。每个 4 字节，所以这一片大小是 `256 × 4 = 1,024 B`。

1. **A 先写中转内存。** 这里中转内存在 B 的显存里。A 从输入数组取出 1,024 B，写进 B 的第 2 号槽。槽就是这块中转区中一个可以反复使用的位置。
2. **A 写完才通知 B。** A 把共享的进度值 `tail` 更新为 3，表示第 2 步的数据已经写好。B 一直读这个值，看到 3 才读槽 2。
3. **B 读完才归还这个位置。** B 把槽里的 1,024 B 复制到自己的输出数组，再把 `head` 更新为 3。A 之后再次转到槽 2，可以通过这个值确认上一轮已读完。

![同一片 1,024 B 经过 A 的用户输入、B 的中转槽和 B 的用户输出](transport-buffer-diagrams/01-simple-slice.svg)

图里 **1,024 B** 是本片实际搬的数据，**槽 2** 是这次用的位置，**3** 是写完或读完后的进度。这三个数字分别解决大小、地址和时机的问题。下一节单算大小，第三节再讲程序怎么找位置和同步。

<a name="sizes"></a>
## 2. 数字从哪里来

### 2.1 先把代码明写的值找出来

以下四种来源贯穿示例。**算例给定**是本文选的具体输入。**源码定义**是代码里直接写好的字面值或默认表达式。**代码计算**需要把定义代入公式执行，`sizeof` 也属于这一类。**运行时更新**来自这次收发的实际进度。

| 来源 | 在哪里看到这个数 | 这个数拿来干什么 |
| --- | --- | --- |
| 算例给定 | 256 个 `float`，例子从 `step=2` 看 | 256 决定本片搬多少。`2` 指我们观察连接的哪一步 |
| 源码定义 | `#define NCCL_STEPS 8` | 每个独占协议区有 8 个可以轮转的位置。地址用 `step % 8` 选位置 |
| 源码定义 | `#define DEFAULT_BUFFSIZE (1 << 22)` | x86-64 默认情况下，Simple 的整块数据区使用这个表达式。计算结果是 4,194,304 B |
| 源码定义 | `#define MEM_ALIGN 4096` | 两个控制结构都含一个 4,096 字节的 union 成员，用来保证控制结构至少占这么多空间 |
| 源码定义 | `#define CUDA_IPC_MIN 2097152UL` | 此版本 P2P 申请显存时，用 2,097,152 B 作向上对齐单位 |
| 源码定义 | LL 的 `NCCL_LL_LINES_PER_THREAD=8`、`NCCL_LL_MAX_NTHREADS=512` | 用这两个定值算 LL 每步预留多少行 |
| 源码定义 | LL128 的 `NCCL_LL128_ELEMS_PER_THREAD=120`、`NCCL_LL128_MAX_NTHREADS=640` | 用这两个定值算 LL128 每步预留多少个 64 位存储单位 |

源码见 [Simple 的默认表达式及覆盖规则](../../src/init.cc#L1053)、[MEM_ALIGN 和 CUDA_IPC_MIN](../../src/include/comm.h#L55)、[NCCL_STEPS](../../src/include/devcomm.h#L124)、[LL 的两个常量](../../src/include/devcomm.h#L198)、[LL128 的两个常量](../../src/include/devcomm.h#L255)。

### 2.2 再用这些定义手算三种数据区

先算 Simple。`1 << 22` 就是 `2^22`，等于 **4,194,304 B = 4 MiB**。除以代码定义的 8 槽，得到 **524,288 B/槽 = 512 KiB/槽**。GPU 里面 `connEltsFifo` 是 `float*`，加 1 走 4 B，所以代码的 `stepSize` 再除以 `sizeof(float)=4`，存的是 **131,072 个元素/槽**。

然后算 LL、LL128。这两行用到的两个 sizeof 结果分别由各自类型得到。LL 的一行是由四个 32 位字段组成的 union 视图，`sizeof(ncclLLFifoLine)=16 B`。LL128 的公式用 `sizeof(uint64_t)=8 B`。代入顺序如下。

| 代码计算的量 | 第一步 | 第二步 | 结果 |
| --- | --- | --- | ---: |
| LL 的总容量 | `8 行 × 512 = 4,096 行/step` | `4,096 × 16 B × 8 step` | **524,288 B** |
| LL128 的总容量 | `120 个 64 位单位 × 640 = 76,800 个单位/step` | `76,800 × 8 B × 8 step` | **4,915,200 B** |
| Simple 的总容量 | `1 << 22 = 4,194,304 B` | 整块分 8 槽供原语轮转 | **4,194,304 B** |

这三个**容量**最后通过 `computeBuffSizes()` 写入 `comm->buffSizes[]`。索引 0、1、2 依次对应 LL、LL128、Simple。这个例子在运行时用 Simple，只写槽 2 的 **1,024 B**。**4 MiB 是整个 Simple 区，512 KiB 是相邻两个槽首地址之间的距离，1 KiB 是本次实际写入。**

![把 Simple 的 4 MiB 分成八槽，再放大槽 2，比较 512 KiB 预留和 1 KiB 实际写入](transport-buffer-diagrams/02-simple-slots.svg)

源码见 [默认公式和 buffSizes 写入](../../src/init.cc#L1053)、[LL 行格式](../../src/include/devcomm.h#L137)、[Simple 设备构造函数计算 stepSize](../../src/collectives/device/prims_simple.h#L1245)。

<a name="p2p-size"></a>
### 2.3 最后算 A 申请 2 MiB、B 申请 10 MiB

**先算控制结构。** 源码直接定义的是 `MEM_ALIGN=4096`。`ncclSendMem` 和 `ncclRecvMem` 的 union 各有一个 4,096 B 数组，其余同 union 的成员占用更小。按本例的 64 位布局，**由 `sizeof` 得出的结果**才是两个结构各 4,096 B。源码见 [两个控制结构](../../src/include/comm.h#L92)。

**再顺着 P2P Write 的 setup 算。** A 只申请发送控制结构，B 的接收结构后面把三个协议区都留出来。下面是 B 的 `recvSize` 在几条语句执行之后的值。

| 代码做到哪一步 | 代入 | 得到的当前大小 |
| --- | --- | ---: |
| A 初始化 `sendSize` | `sizeof(ncclSendMem)`，Write 这条分支不在发送控制结构后追加 Simple | 4,096 B |
| B 初始化 `recvSize` | `sizeof(ncclRecvMem)` | 4,096 B |
| B 加上 LL | `4,096 + 524,288` | 528,384 B |
| B 再加 LL128 | `528,384 + 4,915,200` | 5,443,584 B |
| B 再加 Simple | `5,443,584 + 4,194,304` | 9,637,888 B |

**最后两边分别对齐。** `ALIGN_SIZE(size, CUDA_IPC_MIN)` 等价于向上选到能放下该块的最小 2 MiB 整数倍。A 的 4,096 B 用 **1 个 2 MiB** 单位。B 的 9,637,888 B 大于 8 MiB、小于 10 MiB，用 **5 个 2 MiB** 单位。因此 A 申请 **2,097,152 B**，B 申请 **10,485,760 B**。这两个值才是交给分配器的请求量，一条方向的两端合计 **12,582,912 B = 12 MiB**。

![P2P Write 的两块分配，紫色是控制区，斜纹是按 2 MiB 对齐产生的余量](transport-buffer-diagrams/03-p2p-allocation.svg)

**同一个数字还能拿来定位数据。** 上表里 `5,443,584 B` 是 B 加入 Simple 以前已经占用的字节数，所以它就是 Simple 的起点。槽 2 比这个起点晚 `2 × 524,288 = 1,048,576 B`，本片因此从 B 分配块的 `6,492,160 B` 开始。再加本片的 1,024 B，得到右端点 `6,493,184 B`。

源码见 [sendSize 的赋值和对齐](../../src/transport/p2p.cc#L552)、[recvSize 的累加和对齐](../../src/transport/p2p.cc#L671)、[ALIGN_SIZE 宏](../../src/include/align.h#L32)、[将 size 交给分配器](../../src/transport/p2p.cc#L961)。

### 2.4 为什么别的机器上可能得到别的数

`computeBuffSizes()` 先按主机架构选默认值，再检查 `NCCL_LL_BUFFSIZE`、`NCCL_LL128_BUFFSIZE` 和 `NCCL_BUFFSIZE`。例如在 x86-64 手动设 `NCCL_BUFFSIZE=2097152`，Simple 整块变为 2 MiB，每槽变为 262,144 B。B 对齐前的容量变为 `4,096 + 524,288 + 4,915,200 + 2,097,152 = 7,540,736 B`，所以 B 申请 **8 MiB**。如果应用仍搬同样 256 个 float，本片仍为 1,024 B。ARM 的默认 Simple 值是源码定义的 `1 << 20`，同样可以沿这条链重算。[配置与其他分配验算](#allocation-reference)

<a name="publication"></a>
## 3. GPU 靠哪些字段收发

CPU 初始化连接时先准备好两边要用的内存。CPU 端有一张连接表 `peers`，其中每个 `ncclConnector` 像一条连接记录。它里面负责告诉 GPU **去哪里读写、什么时候读写**的成员叫 `conn`，类型是 `ncclConnInfo`。建链完成后，CPU 把连接描述复制到设备侧的 `devPeers`。运行时 GPU 从这张设备表里取地址和进度指针。

在例子里，A 查自己的 `devPeers[B].send[0].conn`，B 查自己的 `devPeers[A].recv[0].conn`。这个 `0` 是在该对端下面所选的**连接条目**。第 1 节运行时用的 **槽 2** 是数据区里的位置。

![从 B 申请内存到 A 的 GPU 使用该地址，从上往下看初始化，最后再看 GPU 写入](transport-buffer-diagrams/04-host-to-gpu.svg)

<a name="connector-fields"></a>
### 3.1 把每个成员读成一个问题

| 你想知道什么 | 源码成员 | 用这次收发解释 |
| --- | --- | --- |
| 这条连接的 Simple 数据区从哪里开始？ | `conn.buffs[NCCL_PROTO_SIMPLE]` | A、B 各自的 P2P `connect()` 把 B 显存里 Simple 的基址放在这里。GPU 读这个地址，再加槽 2 的距离 |
| 这一片写完了吗？ | `conn.tail` 指向一个进度数，读值写作 `*conn.tail` | 这次 A 写完第 2 步，就把这个数更新为 3。B 读到 3 才去看槽 2 的数据 |
| 这个位置能给下一片再用了吗？ | `conn.head` 指向一个进度数，读值写作 `*conn.head` | 这次 B 读完第 2 步，才把进度更新为 3。A 转到第 10 步仍用槽 2，凭这个进度可以覆盖先前的数据 |
| 上一个工作结束后，这条连接用到了哪一步？ | `conn.step` | 设备原语保存下次要接着使用的步数。`step % 8` 算的是槽的位置 |
| CPU 要发多少字节到网络？ | NET 的 `conn.sizesFifo[slot]` | 发送 GPU 给 CPU 发送线程留一个本片长度。例如 Simple 的槽 2 写 1,024，CPU 发送时用这个长度 |
| 这次分到的是共享内存中的哪个位置？ | 共享 NET 和 CollNet 的 `conn.offsFifo[slot]` | CPU 写一个**相对数据区起点的字节偏移**，GPU 把它加到 `buffs[SIMPLE]` 上找数据。这个数组的项是距离，`sizesFifo` 的项是长度 |

因此 `head` 和 `tail` 两个字段本身保存**地址**。GPU 通过该地址读写的 2、3，才是**运行时更新**的进度。可以顺着代码的这四个动作看。

| 在源码里看到的动作 | 本片做了什么 |
| --- | --- |
| 发送端 `waitPeer()` 读 `*head` | 这片起始为 `step=2`，每片推进一步。已知 `head=2` 及 `NCCL_STEPS=8`，`2+8 >= 2+1`，可以写。假设下次打算以 `step=10` 覆盖槽 2，必须等到 `head>=3` |
| A 写数据并 `postPeer()` | 写完这 1,024 B，并完成对应的内存顺序操作后，A 发布 `tail=3` |
| 接收端 `waitPeer()` 读 `*tail` | `tail=2` 时继续等，`tail>=3` 才以槽 2 的地址作为数据源 |
| B 处理完再 `postPeer()` | B 将 `head` 发布为 3，A 后续可以复用槽 2 |

**控制数和数据区各在哪里？** 在 P2P Write 这个例子里，`ncclSendMem` 是 A 的发送控制区，`head` 实际存在 A 的这里。`ncclRecvMem` 是 B 的接收控制区，`tail` 实际存在 B 的这里。B 的 LL、LL128、Simple 数据区接在这个控制结构之后。换成 NET 时，GPU 和它所在机器的 CPU 线程之间也使用这些字段交接，详见第 6 节。

源码见 [字段定义](../../src/include/devcomm.h#L314)、[接收线程取地址和 tail](../../src/collectives/device/prims_simple.h#L1000)、[发送线程取 head](../../src/collectives/device/prims_simple.h#L1104)、[等待判断](../../src/collectives/device/prims_simple.h#L347)、[推进进度](../../src/collectives/device/prims_simple.h#L415)。[查各成员的完整类型、赋值位置与读取位置](15_传输缓冲区源码查阅.md#connector-fields)

<a name="p2p"></a>
## 4. P2P · 两张 GPU 访问同一块显存

**数据放哪儿。** P2P Write：A 写 B 的显存，B 读自己的这块显存。P2P Read：Simple 区移到 A 的显存，B 从 A 的显存读；LL 和 LL128 仍放在接收侧。两种方式都先让本端拿到能访问对方显存的地址。

<a name="p2p-simple-code"></a>
**用哪几个字段找地址。** `p2pSendSetup()/p2pRecvSetup()` 拿到显存地址后，用 `resources->devMem` 保存**本方向申请的块**在本进程能用的地址。`p2pSendConnect()/p2pRecvConnect()` 再从收到的对端信息得到 `remDevMem`。Write 中，A 从 `remDevMem` 找到 B 的 Simple 区，B 从本地 `resources->devMem` 找到同一区域，两边分别给自己的 `conn.buffs[SIMPLE]` 赋值。这里的 `p2pBuff.directPtr` 是分配方给的地址，`p2pBuff.devIpc` 是跨进程打开同一分配的凭据。

**运行时怎么用。** A 和 B 的原语都从连接里取 Simple 基址，加 `slot × 524,288 B`。第 2 槽的增量是 1,048,576 B。A 写完发布 `tail`，B 读完更新 `head`，回到第 1 节的四步。若是 Read 的 Simple 路径，区起点换成 A 发送控制结构之后，槽号和进度概念相同。

<a name="p2p-exchange"></a>
### 用户缓冲直接读写时，两个交换字段还做什么

- **`ptrExchange` 用来告诉对方用户数组在哪儿。** 在直接写 B 的用户输出的路径里，B 先发布自己的输出地址，A 取到地址后把数据写过去。在直接从 A 拉取的路径里，换成 A 发布可读取的地址。连接里的 `conn.ptrExchange` 指向用于交换的那个字段。
- **`redOpArgExchange` 用来告诉接收方计算该用哪个参数。** 例如直接读取 A 的输入并做带系数的求和，B 还需要 A 的系数。该字段指向两个 64 位存储位置，A 发布系数，B 读取并还原。第 1 节的普通中转收发不使用这个参数交换。

<a name="p2p-member-reference"></a>
源码见 [P2P 资源定义](../../src/transport/p2p.cc#L21)、[发送 connect](../../src/transport/p2p.cc#L733)、[接收 connect](../../src/transport/p2p.cc#L813)、[用户地址与参数交换](../../src/collectives/device/prims_simple.h#L1460)。[查 P2P 的字段类型、分配顺序和直达细节](15_传输缓冲区源码查阅.md#p2p-member-reference)

<a name="shm"></a>
## 5. SHM · 两张 GPU 访问同一段主机内存

**数据放哪儿。** A 写入 B 创建的主机共享内存，B 再从这段主机内存读。CPU 通过 `mmap()` 打开共享段，再调用 `cudaHostRegister()` 和 `cudaHostGetDevicePointer()`，让 GPU 也能用对应地址访问它。

![A 和 B 各有一个 GPU 地址，两者访问同一个主机共享内存里的槽 2](transport-buffer-diagrams/05-shm-shared-page.svg)

**用哪几个字段。** B 用 `devHostMem` 记住自己创建的这段内存供 GPU 使用的地址。A 打开 B 的段，用 `devRemHostMem` 记住 A 的 GPU 能用的地址。两边都有 CPU 可用的 `hostMem/remHostMem`。`shmName` 用于打开同一个共享对象，`shmSize` 告诉对方应映射多少字节。建链之后 GPU 直接使用从这些字段生成的 `conn.buffs[]`，数据阶段仍用 `tail/head` 配合。

**大小怎么算。** 本例 A 只创建 4,096 B 的发送控制段。B 创建 `4,096 + 524,288 + 4,915,200 + 4,194,304 = 9,637,888 B` 的接收段。两端一共创建两个对象，请求长度合计 **9,641,984 B**。P2P 的 2 MiB 向上对齐只出现在 P2P 的分配代码中，这里直接把算好的长度交给共享内存打开函数。

<a name="shm-member-reference"></a>
源码见 [SHM 申请与建立连接](../../src/transport/shm.cc#L187)、[主机共享页如何映射给 GPU](../../src/misc/shmutils.cc#L180)。[查 SHM 结构、字段类型和两边的实际取值](15_传输缓冲区源码查阅.md#shm-member-reference)

<a name="net"></a>
## 6. NET · 两台机器各有一个本地中转区

**数据放哪儿。** 以独占缓冲、未用 GDR 的情况举例。GPU A 写 A 本地能被 GPU 访问的主机内存。CPU 侧的 **Proxy** 是推进网络发送和接收的线程。A 的 Proxy 把这片交给网络后端，网络后端把数据写入 B 的本地中转区，GPU B 再从 B 的本地槽读。如果使用 GPUDirect RDMA，符合条件的协议数据区可以分配在显存里，网卡可以访问注册好的显存。

![A 和 B 各有本地槽，网络在两槽间搬 1,024 B](transport-buffer-diagrams/06-net-two-buffers.svg)

**用哪几个字段。** 分配的地址和长度先记在 `connectMap` 里。一份记录描述一块分配，里面有 CPU 侧提交网络操作时使用的地址 `cpuPtr`、GPU 使用的地址 `gpuPtr` 和分配长度 `size`。Proxy 用注册接口将缓冲地址和长度交给后端，再把后端返回的注册凭据保存在 `mhandles[p]`。传输时需要一起给后端当前片地址、当前片长度和覆盖这片的注册凭据。GPU 那边按 `gpuPtr` 得到 `conn.buffs[p]`。

- **`sizesFifo` 回答这次发多少。** 发送 GPU 写入本片的 1,024 B 和写完进度。发送 Proxy 看到后从本地槽发出这 1,024 B。
- **`tail` 回答收端何时能读。** B 的 Proxy 先给后端一块接收地址，收到并确认必要的可见性操作完成之后，再更新 B 本地的 `tail`。B 的 GPU 收到这个信号后读取，读完更新本地 `head`。
- **独占缓冲的大小。** 每侧都是自己的三个协议区 `9,633,792 B` 加两个控制结构 `2 × 4,096 B`。上面的无 GDR 例子，因此 A 和 B 各申请 **9,641,984 B**，分别计各自的主机内存。

<a name="net-offset-example"></a>
### NET 共用一块大内存时，为什么还要一个 offsFifo？

固定槽距可以用 `buffs + 槽号 × 槽距` 算地址。共享模式下一块大内存由多个连接使用，Proxy 选定本次要用的位置，所以必须把**离大块内存起点多远**告诉 GPU。它写的位置就是 `offsFifo[本连接槽号]`。例如它给槽 2 写了 `6,553,600`，GPU 就从 `conn.buffs[SIMPLE] + 6,553,600 B` 开始访问。`sizesFifo[2]=1,024` 则描述从这里实际读写多少。这两个数可以同时存在，解决的是不同问题。

这个偏移的来源是**代码计算**。展开仍用默认 Simple 容量，`slotSize=4,194,304/(8×4)=131,072 B`。这里的 `4` 是代码定义的 `SENDRECV_SLICEFACTOR`。每个 channel 预留的位置数 `NCCL_SHARED_STEPS=16` 也是代码定义。**算例给定** `channelId=3`、该 channel 里的池内位置是 `2`，于是全池编号为 `3×16+2=50`，乘槽距得到 `50×131,072=6,553,600 B`。这个例子里的 channel 3 专门用来讲共享模式；第 1 节的 P2P 仍用 channel 0。

<a name="net-member-reference"></a>
源码见 [NET 记录结构](../../src/transport/net.cc#L122)、[内存登记](../../src/transport/net.cc#L1755)、[共享槽下标与字节偏移](../../src/transport/net.cc#L1184)、[GPU 用 offsFifo 算地址](../../src/collectives/device/prims_simple.h#L354)。[查 NET 的分配记录、注册和 Proxy 进度成员](15_传输缓冲区源码查阅.md#net-member-reference)

<a name="collnet"></a>
## 7. CollNet · GPU 要读的是已经求和或归约的一片结果

**数据放哪儿。** 本机负责对接网络的 GPU 先把准备好的数据写到发送区。集合网络插件按操作要求处理各节点的数据，把结果写到接收区。负责对接的 GPU 随后从接收区读自己的那一片。

**用哪几个字段。** 接收 Proxy 把一组结果应该写去的地址放进 `reqFifo[group][slot].recvBuff`。发送 Proxy 发起集合网络操作时把这个地址传给插件。操作完成后，接收 Proxy 再给 GPU 写 `offsFifo[slot]` 和 `tail`。此处 `reqFifo` 用于两侧 Proxy 交接， `offsFifo` 用于把设备实际读取的位置交给 GPU。

<a name="collnet-example"></a>
**图里的数字怎么算。** 这是独立的算例，给定 `nChannels=8`、这组有四片、每片 262,144 B。使用默认 Simple 容量时，`4,194,304/8 = 524,288 B` 是每个预留位置的跨度。接收数据在池的后半部分，接收半区槽 2 的组起点为 `(8+2)×8×524,288 = 41,943,040 B`。第 4 片从组起点再走三片，得到 `41,943,040 + 3×262,144 = 42,729,472 B`。这里组起点供插件写一整组，最后这个偏移才是该 GPU 读的地址。

![插件写入四片结果，GPU 的 offsFifo 指向其中第 4 片](transport-buffer-diagrams/07-collnet-group.svg)

<a name="collnet-member-reference"></a>
源码见 [CollNet 池的偏移公式](../../src/transport/coll_net.cc#L1138)、[写入请求目标地址](../../src/transport/coll_net.cc#L2345)、[把分片偏移交给 GPU](../../src/transport/coll_net.cc#L2465)。[查 CollNet 请求、字段类型和收发细节](15_传输缓冲区源码查阅.md#collnet-member-reference)

<a name="primitives"></a>
## 8. Simple、LL、LL128 怎样知道“已经收到”

| 协议 | GPU 看哪里 | 为什么要看这里 |
| --- | --- | --- |
| Simple | 等连接的 `tail` 更新，再去数据区加载 | 发送方先完成写入，再发布进度。第 1 节的例子中，看到 `tail>=3` 表示第 2 步可读 |
| LL | GPU 读取一行数据的同时，检查里面的 `flag1` 和 `flag2` | 两个标记都得和 `recvStep+1` 对应的预期值一致。这样继续用同一个槽时，可以辨认本轮数据 |
| LL128 | GPU 读取数据行，并检查每行末尾的就绪标记 | 每行 128 B，其中前 120 B 传数据、末 8 B 放标记，接收程序按这些行判断新数据是否到齐 |

<a name="wire-size-example"></a>
**用户数据大小与发送登记长度。** 仍用 256 个 float 举例，用户有效数据都是 1,024 B。Simple 按 1,024 B 登记；LL 的普通非清理步和 LL128 要按自身行格式登记，本文的同量示例各为 2,048 B。初始化时留出的协议区和槽容量仍按第 2 节算。每一乘、除的来源见[三种协议的登记长度公式](15_传输缓冲区源码查阅.md#wire-size-example)。[LL 检查标记](../../src/collectives/device/prims_ll.h#L422) · [LL128 接收原语](../../src/collectives/device/prims_ll128.h#L774)

<a name="allocation-reference"></a>
## 附表 · 按一个方向查默认申请量

| 路径 | 默认算例怎么算 |
| --- | --- |
| P2P Write | A 的控制区向上对齐为 2 MiB，B 的控制区加三个协议区向上对齐为 10 MiB |
| P2P Read | A 的控制结构加 Simple 后向上对齐为 6 MiB，B 的控制结构加 LL、LL128 后也向上对齐为 6 MiB |
| SHM | A 创建 4,096 B，B 创建 9,637,888 B |
| NET 独占、无 GDR | A、B 各申请 9,641,984 B，其中各自的 8,192 B 为两个控制结构 |
| NET 共享、`p2pnChannels=8` 算例 | 一套方向与内存类型的池为 `8 × 16 × 131,072 B = 16 MiB`，每个方向连接另有一份本地控制区 |
| CollNet、`nChannels=8` 算例 | 一套内存类型的池为两个半区，`2 × 8 × 4,194,304 B = 64 MiB`，每个方向连接另有一份本地控制区 |

[四种 Transport 的完整算式，包括 GDR 和网络注册](15_传输缓冲区源码查阅.md#allocation-reference)
