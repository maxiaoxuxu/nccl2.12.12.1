# NCCL 2.12.12 四种 Transport 的中转缓冲区与 GPU 接收

**第一次按 1 → 2 → 3 → 4 读。** 先跟同一片 256 个 float，逐步看 Host 填哪些字段、GPU 用这些字段做什么、最后再算容量。熟悉这条主线以后，第 5 节起对照其他传输方式。详细字段表和源码仍在本章各节的折叠区。

| 顺序 | 先回答的问题 | 重点看哪些名字 |
| --- | --- | --- |
| [1. 跟一片数据](#slice-example) | A 的输入怎样变成 B 的输出？ | `sendbuff`、`recvbuff`、`count` |
| [2. Host 把连接接好](#publication) | 谁申请显存，GPU 怎样得到这些地址？ | `ncclConnector`、`transportResources`、`ncclConnInfo`、`devPeers` |
| [3. GPU 用连接收发](#connector-fields) | 谁读写 `head/tail`，谁真正搬数据？ | `connStepPtr`、`step`、`connEltsFifo`、`srcs[]/dsts[]` |
| [4. 算容量](#sizes) | 1 KiB、512 KiB、4 MiB、10 MiB 分别怎么算？ | `buffSizes[]`、`NCCL_STEPS`、`sendSize`、`recvSize` |
| [5. P2P 的其他走法](#p2p-exchange) · [6. SHM](#shm) · [7. NET](#net) · [8. CollNet](#collnet) · [9. 协议对照](#primitives) | 换了路径，谁提供地址、谁发布进度？ | `devRemHostMem`、`sizesFifo`、`offsFifo`、`reqFifo` |

本文对应 [NCCL 2.12.12](../../makefiles/version.mk)，源码行号以分析分支的 [6a44fae](https://github.com/maxiaoxuxu/nccl2.12.12.1/tree/6a44fae37dcdeca8ff27803bd0b0c6bf64166e10) 为准。

<a name="slice-example"></a>
## 1. 先跟一片数据

两个 rank 做 `ncclBroadcast()`，A 是 rank 0 和 root，B 是 rank 1。**算例给定**此次选择 Ring + Simple，只用通道 0。这条 A→B 的边走 P2P Write，且由两端直接访问显存。A 传给 API 的输入指针已经指到原数组下标 1024，B 的输出指针也指到自己的下标 1024，`count=256`、`datatype=ncclFloat32`。所以 kernel 从相对 API 指针的偏移 0 开始，实际搬原数组的 `[1024,1280)`。再给定前两步已完成，本片进入时 `step=2`。

A 写 256 个 float 到 B 显存里的中转槽 2，再把 `tail` 更新为 3。B 看到 3 后从槽 2 复制到输出，读完把 `head` 更新为 3。这里先记住这三个问题：**去哪儿搬、何时能搬、本次搬多少**。后面再分别找到保存这些信息的字段。

![同一片 1,024 B 经过 A 的用户输入、B 的中转槽和 B 的用户输出](transport-buffer-diagrams/01-simple-slice.svg)

用户输入和输出由应用给出。图里的中转槽由 NCCL 建链时准备。源码见 [Broadcast 入口](../../src/collectives/broadcast.cc#L43)和[设备端发送与接收分支](../../src/collectives/device/broadcast.h#L186)。

<a name="publication"></a>
<a name="p2p"></a>
## 2. Host 怎样把地址和进度字段接到 GPU

### 2.1 先定位要填写的连接条目

`initChannel()` 给每个通道分配 Host 表 `peers` 和设备表 `devPeers`。用对端 rank 找到表项 `ncclPeer`，再从里面选 `send[]` 或 `recv[]`。同一条 A→B 的边，在 A 是 `channels[0].peers[1].send[0]`，在 B 是 `channels[0].peers[0].recv[0]`。最后的 `0` 是 `connIndex`，它选的是**连接条目**。数据区里的**槽 2** 要到 kernel 运行时才算。

这两个条目都是 `ncclConnector`。`selectTransport()` 选择 `p2pTransport.send` 或 `p2pTransport.recv`，先执行 `connector->transportComm = transportComm`，再调该表的 `setup()`。这时要分清四份记录。

| 源码里的名字 | 这个阶段需要它做什么 | 谁随后使用 |
| --- | --- | --- |
| `connector->transportComm` | 记住本方向用哪组 `setup/connect/free` 函数 | Host 后面建链和释放时由它找到对应函数 |
| `connector->transportResources` | P2P setup 把创建的方向资源对象挂在这里。它保存本地显存地址和需关闭的 IPC 映射等信息 | Host 的 connect 和 free 用它取回本地资源记录 |
| `ncclConnect* connect` | 保存需要告诉对端的信息。P2P 按 `p2pConnectInfo` 填 `rank`、`read`、`p2pBuff` | bootstrap 把这份记录交给对端，供对端 connect 恢复地址 |
| `connector->conn` | 里面是类型为 `ncclConnInfo` 的收发描述。connect 将 GPU 要读的基址、进度指针填在这里 | 整项 connector 复制到设备后，GPU 从 `devPeers` 找到它 |

源码见 [两张表的分配](../../src/channel.cc#L66)、[选择并填写方向条目](../../src/transport.cc#L99)、[P2P 的资源和交换信息](../../src/transport/p2p.cc#L21)。

### 2.2 setup 先拿到本端地址，connect 再找到对端地址

1. A 的 `p2pSendSetup()` 算 `sendSize`，B 的 `p2pRecvSetup()` 算 `recvSize`。本例选 Write，`info->read=0`，三个协议的数据区都留在 B 的接收块。具体字节数见 [第 4 节](#sizes)。
2. 两端都以 `ncclProxyMsgSetup` 把申请大小交给 Proxy。`p2pProxySetup()` 从 `reqBuff` 取出 `size`，调用 `ncclCudaCalloc((char**)&p2pBuff->directPtr, size)`，再以 `cudaIpcGetMemHandle()` 把句柄存到 `p2pBuff->devIpc`。回到各自进程，`p2pMap(..., &resources->devMem, ...)` 把本端能用的 GPU 地址放进资源记录。A 的 `devMem` 指向 `ncclSendMem`，B 的 `devMem` 指向 `ncclRecvMem`。
3. bootstrap 交换双方的 `p2pConnectInfo`。A 的 `p2pSendConnect()` 用收到的 **B** 的信息调用 `p2pMap()`，把结果放到 `remDevMem`，因此 A 的 `remDevMem` 指向 B 的接收块。反过来，B 的 `p2pRecvConnect()` 令自己的 `remDevMem` 指向 A 的发送块。同进程时使用可访问的 peer 地址，跨进程时用 IPC 句柄取得当前进程的映射地址。

读资源变量时还要辨认它属于哪个对象。`p2pSendSetup()` 的 `send->transportResources` 是 Host connector 保存的 `p2pSendResources*`。`p2pProxySetup()` 的 `connection->transportResources = p2pBuff->directPtr` 属于 Proxy 的连接对象，保存的是**原始显存分配地址**，之后的 Proxy free 用它释放分配。名字相同，拿到的对象类型和后续用途各有明确来源。

源码见 [发送 setup](../../src/transport/p2p.cc#L513)、[接收 setup](../../src/transport/p2p.cc#L637)、[Proxy 申请和导出句柄](../../src/transport/p2p.cc#L961)、[p2pMap 填地址](../../src/transport/p2p.cc#L430)、[bootstrap 交换记录](../../src/transport.cc#L487)。

### 2.3 把 A、B 的 connect 放在一起看

以下是主例实际走到的 Write 分支，省略读路径和校验。

~~~cpp
// A：p2pSendConnect
char* buff = (char*)(remDevMem+1);
for (int p=0; p<NCCL_NUM_PROTOCOLS; p++) {
  send->conn.buffs[p] = buff;
  buff += send->comm->buffSizes[p];
}
send->conn.tail = &remDevMem->tail;
send->conn.head = &resources->devMem->head;
~~~

~~~cpp
// B：p2pRecvConnect
char* buff = (char*)(resources->devMem+1);
for (int p=0; p<NCCL_NUM_PROTOCOLS; p++) {
  recv->conn.buffs[p] = buff;
  buff += recv->comm->buffSizes[p];
}
recv->conn.tail = &resources->devMem->tail;
recv->conn.head = &remDevMem->head;
~~~

| 填入的字段 | A 从哪得到它 | B 从哪得到它 | 最终两边访问的地方 |
| --- | --- | --- | --- |
| `buffs[SIMPLE]` | B 显存的对端视图 `remDevMem`，先过控制结构再跳过 LL 和 LL128 | B 显存的本地视图 `devMem`，用相同的布局 | **B 的 Simple 区起点**，还要加本次槽的距离 |
| `tail` | `&remDevMem->tail` | `&resources->devMem->tail` | **B 控制区的数值**，由 A 写完后更新，B 等这个值 |
| `head` | `&resources->devMem->head` | `&remDevMem->head` | **A 控制区的数值**，由 B 读完后更新，A 等这个值 |

`remDevMem+1` 此时还是结构体指针，跨过一个 `ncclRecvMem`。转成 `char* buff` 之后，`buff += buffSizes[p]` 每次走指定的字节数。这两种加法决定了 `buffs[SIMPLE]` 为什么正好落在 B 数据块里的 Simple 起点。源码见 [A 怎么填 conn](../../src/transport/p2p.cc#L733) 与 [B 怎么填 conn](../../src/transport/p2p.cc#L813)。

### 2.4 从 Host 表复制到设备表

`ncclTransportP2pSetup()` 调完 `connect()` 后设 `connected=1`，再用 `cudaMemcpyAsync(..., sizeof(struct ncclConnector), cudaMemcpyHostToDevice, ...)` 将本条记录复制到 `devPeers`。至此 A 的设备表有 `devPeers[1].send[0].conn`，B 的设备表有 `devPeers[0].recv[0].conn`。这一步复制连接记录，其中的 `buffs/head/tail` 仍指向已经分配的内存。用户的 256 个 float 由第 3 节的 kernel 收发。

![从 B 申请内存到 A 的 GPU 使用该地址，从上往下看初始化，最后再看 GPU 写入](transport-buffer-diagrams/04-host-to-gpu.svg)

源码见 [connect 和复制到 devPeers](../../src/transport.cc#L511)、[建链 stream 同步](../../src/transport.cc#L536)、[kernel 取当前通道描述](../../src/collectives/device/common.h#L549)。

<a name="connector-fields"></a>
<a name="p2p-simple-code"></a>
## 3. GPU 按字段做四件事：选数据、等进度、复制、通知

### 3.1 工作项选用户数据，连接表选中转区

`ncclBroadcast()` 把 `sendbuff/recvbuff/count/root` 存进 `ncclInfo`，`computeColl()` 再将这些信息写进 `ncclWorkElem`。设备的 `runRing()` 取 `inputBuf/outputBuf`、`size=args->count` 和 `root`。A 在例子里就地广播，`inputBuf==outputBuf`，因此执行 `prims.send(offset, nelem)`。两卡时 B 的 `nextRank==root`，执行 `prims.recv(offset, nelem)`。

主例 `bid=0`、第一轮 `gridOffset=0`，于是 `offset=0`。`nelem=min(realChunkSize, size-offset)` 在这里限制为 256。所以 **工作项**决定用户数组里取哪 256 个元素，**连接记录**决定中转时要去哪个槽。源码见 [Host 填工作项](../../src/enqueue.cc#L1519)、[Broadcast 计算 offset 和 nelem](../../src/collectives/device/broadcast.h#L166)、[调用 send/recv](../../src/collectives/device/broadcast.h#L200) 与 [每片一步的常量](../../src/include/collectives.h#L259)。

### 3.2 loadSendConn 和 loadRecvConn 给不同线程绑定进度地址

构造原语时从 `ring->prev/next` 得到对端。Broadcast 调用构造函数时用默认 `group=0`，所以 `connIndex=group >> 16=0`。随后 `loadSendConn()/loadRecvConn()` 找设备表里的方向条目，从 `conn->step` 恢复本次开始步数，把 `conn->buffs[SIMPLE]` 转成 `T* connEltsFifo`。

接着看 `connStepPtr`，它在不同角色的线程里会指向不同位置。`connStepCache` 则保存等待线程上次从该指针读出的**数值**。

| 线程角色 | 在 load 阶段拿到的 `connStepPtr` | 运行时用它做什么 |
| --- | --- | --- |
| A 的 `RoleWaitSend` | `conn->head` | 读 B 已消费到哪里，判断能否写当前槽 |
| A 的 `RolePostSend` | `conn->tail` | A 搬完以后把 3 写到 B 控制区 |
| B 的 `RoleWaitRecv` | `conn->tail` | 等 A 发布到 3，再把该片地址交给搬运线程 |
| B 的 `RolePostRecv` | `conn->head` | B 搬完以后把 3 写到 A 控制区 |

源码见 [原语构造、连接号与角色分配](../../src/collectives/device/prims_simple.h#L1245)、[loadSendConn](../../src/collectives/device/prims_simple.h#L1104)与 [loadRecvConn](../../src/collectives/device/prims_simple.h#L1000)。

### 3.3 waitPeer 找槽，worker 搬运，postPeer 发布进度

1. **等进度。** `waitPeer()` 比较 `connStepCache + (isSendNotRecv ? NCCL_STEPS : 0)` 和 `step + StepPerSlice`。在这片上，目标是 `2+1=3`。A 比较 `head+8`，B 比较 `tail`。假设 A 下次到第 10 步还要用槽 2，`head>=3` 才满足 `head+8>=11`，此时才可覆盖旧数据。
2. **算地址。** 普通中转走 `ptrs[index] = connEltsFifo + (step%NCCL_STEPS)*stepSize`。`stepSize=131,072` 个 float，`step%8=2`，所以指针增加 262,144 个 float，对应 `1,048,576 B`。`ptrs` 指向块内共享的 `srcs[]` 或 `dsts[]`，专门给搬运线程传地址。
3. **搬数据。** `subBarrier()` 之后，负责搬运的线程通过 `ReduceOrCopyMulti()` 读写地址列表。A 调普通 `send()`，把工作项来的输入地址放 `srcs[0]`，`waitPeer()` 把槽地址放在 `dsts[0]`。B 调普通 `recv()`，地址恰好反过来，`srcs[0]` 指槽，`dsts[0]` 指本地用户输出。worker 从源复制 256 个元素到目标。
4. **通知。** 完成搬运与相应的线程同步后，发送侧发布前还有 `__threadfence_system()`。`postPeer()` 执行 `step += StepPerSlice` 和 `*connStepPtr = step`，所以 A 发布 `tail=3`，B 发布 `head=3`。原语结束时，发布进度线程还会把本角色的 `step` 写回设备连接，供下一个工作项继续。

源码见 [等待和选槽](../../src/collectives/device/prims_simple.h#L318)、[等待线程与搬运线程如何交接地址](../../src/collectives/device/prims_simple.h#L620)、[postPeer 写进度](../../src/collectives/device/prims_simple.h#L420)、[原语结束时保存 step](../../src/collectives/device/prims_simple.h#L1342)。

读到网络路径时，再区分两个 FIFO 字段。`sizesFifo[slot]` 回答“本片有多少字节”，`offsFifo[slot]` 回答“共享池中的这片从哪里开始”。它们在 [第 7 节](#net) 随发送和接收代码出现。

<details>
<summary>展开公共结构体、字段和连接复制顺序</summary>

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

#### 公共结构体 · 先通过一个字段找到它实际指的内存

固定 `channelId=0`、`connIndex=0`、A 为 rank 0、B 为 rank 1。A 查 `channels[0].peers[1].send[0]`，B 查 `channels[0].peers[0].recv[0]`。`ncclPeer` 每个方向有 `NCCL_MAX_CONNS=2` 个 connector。`connIndex` 选的是这里的条目，和缓冲区内用 `step % NCCL_STEPS` 选出的槽号无关。

假设同一进程里 A 的发送块从 `0x10000000` 开始，B 的接收块从 `0x20000000` 开始。沿 P2P Write 建链和运行时依次读这几项。

| 源码里的表达式 | 本例中的值 | 从这个值能得到什么 |
| --- | --- | --- |
| A 的 `p2pSendResources.devMem` | `0x10000000`，类型是 `ncclSendMem*` | A 自己的发送控制结构起点 |
| A 的 `send->conn.buffs[NCCL_PROTO_SIMPLE]` | `0x20000000 + 0x531000 = 0x20531000` | B 接收块内 **整个 Simple 区**的 GPU 基址，来自 A 对 B 显存的映射 |
| A 的发送线程算出的目的地址 | `0x20531000 + 0x100000 = 0x20631000` | A 在槽 2 写本片的第一个字节。`0x100000` 就是 `2 × 524,288 B` |
| B 的 `recv->conn.buffs[NCCL_PROTO_SIMPLE]` | `0x20531000` | B 自己看到的 Simple 基址。本例选了同进程可直接使用地址的情况，跨进程两侧的虚拟地址可以不同 |
| A 的 `send->conn.head` / B 的 `recv->conn.head` | 都指向 A 发端的 `0x10000000` | `*head` 才是进度。前两步已消费时为 2，B 消费完本片后写 3 |
| A 的 `send->conn.tail` / B 的 `recv->conn.tail` | 都指向 B 收端的 `0x20000000` | `*tail` 才是进度。本片开始前该字段为 2，A 写完后把字段值更新到 3 |
| A 与 B 的 `conn.offsFifo` / `conn.sizesFifo` | 本例保持初始化的空指针 | 固定槽距 P2P 直接算地址，Simple 的进度由两端 GPU 通过 `head/tail` 协调 |

##### ncclConnInfo · GPU 原语用的连接描述

| 成员和类型 | 谁在什么时候写，存什么 | 谁读，有什么效果 |
| --- | --- | --- |
| `char* buffs[NCCL_NUM_PROTOCOLS]` | 各 Transport 的 `connect()` 填 GPU 可访问的协议区基址。四种路径的基址来源和物理位置分别见第 4–7 节 | `loadRecvConn()/loadSendConn()` 按协议编号取。如 Simple 转成 `T* connEltsFifo`，再用固定槽距或 `offsFifo` 找本片 |
| `uint64_t* head` | `connect()` 先绑定到发送侧控制字段或本地方向对应的同步字段 | Simple 的 `RoleWaitSend` 读 `*head`，检查可写额度。`RolePostRecv` 用 `*head=step` 发布消费进度。NET/CollNet 的相应一方是本地 Proxy |
| `uint64_t* tail` | `connect()` 绑定到接收控制字段，某些 NET/CollNet 路径改用 `gdcSync` 的 GPU 视图 | `RoleWaitRecv` 读 `*tail` 等待已发布的数据。`RolePostSend` 或接收 Proxy 在数据就绪后更新它 |
| `int direct` | Setup 写位标记，如 `NCCL_DIRECT_WRITE/READ`、`NCCL_IPC_WRITE/READ` 或 `NCCL_DIRECT_NIC` | Simple 装载连接时结合模板参数、工作项标记和连接号决定能否用用户缓冲直达。`DIRECT_NIC` 标记 NIC 数据路径的能力 |
| `int shared` | NET setup 把 `req.shared` 与 `conn.shared` 一起设置 | Host 用于该连接的共享模式处理。设备选择动态地址时检查 `conn.offsFifo` 是否为空 |
| `void** ptrExchange` | P2P connect 填 `&ncclSendMem.ptrExchange`，是指向一个地址槽的指针 | `setDataPtrs()` 的提供方写入地址编码，消费方取地址后清空。见 [用户缓冲直达](#p2p-exchange) |
| `uint64_t* redOpArgExchange` | P2P connect 填发送控制区两个标量槽的首地址 | Direct Read 提供者写带就绪位的高低两半，接收归约线程重组到 `ncclShmem.redOpArgs[1+index]` |
| `int* sizesFifo` | NET send/recv connect 及 CollNet send connect 绑定到相应接收控制结构的数组 | 发送 GPU 写槽的字节数，发送 Proxy 据此发请求。NET 发送侧 `-1` 表示待 GPU 填写 |
| `int* offsFifo` | 共享 NET 或 CollNet connect 绑定到相应接收控制结构的偏移数组 | Proxy 写相对池基址的字节偏移，Simple GPU 原语取 `offsFifo[step % 8]`。`T*` 加法需将偏移除以 `sizeof(T)` |
| `uint64_t step` | 已清零的连接从 0 起步，GPU 原语构造时读取，并按 chunk 的步数规则对齐。原语写回连接时保存下一次的进度 | 下一个设备操作继续同一连接的序号。NET 另有 Proxy 侧 `resources->step`，两方经共享控制区协调 |
| `uint64_t llLastCleaning` | 这一版本保留的连接成员。当前本文所追踪的原语没有通过这个成员推进清理 | LL 普通路径由 `sendStep/sendConnHead` 和 `NCCL_LL_CLEAN_MASK` 判断清理条件 |

源码：[连接描述](../../src/include/devcomm.h#L314) · [接收线程读 conn](../../src/collectives/device/prims_simple.h#L1000) · [发送线程读 conn](../../src/collectives/device/prims_simple.h#L1104) · [设备保存 step](../../src/collectives/device/prims_simple.h#L1343) · [LL 清理条件](../../src/collectives/device/prims_ll.h#L294)

##### ncclSendMem、ncclRecvMem · conn 里指针指向的实际字段

##### 展开两个控制结构的成员、偏移和 4,096 B 来源

两个结构都用了 union。按常见 64 位 ABI，`sizeof(uint64_t)=8`、`sizeof(void*)=8`、`sizeof(int)=4`。取 `CACHE_LINE_SIZE=128`、`NCCL_STEPS=8`、`MEM_ALIGN=4096`。同一 union 中的布局视图共享存储，`pad3/pad4` 的 4,096 B 决定最终 `sizeof`。

| 结构与成员 | 偏移与长度 | 运行时含义 |
| --- | --- | --- |
| `ncclSendMem.head` | 偏移 0，8 B | 消费进度或发送额度，连接的 `head` 指向这里时，读写双方通过这个值配合 |
| `ncclSendMem.pad1` | `128 - 8 = 120 B` | 填满第一段 128 B，让指针交换从偏移 128 B 开始 |
| `ncclSendMem.ptrExchange` | 128，8 B | 直达路径发布的地址槽。`conn.ptrExchange` 保存这个槽的地址 |
| `ncclSendMem.redOpArgExchange[2]` | 两槽分别从 136、144 开始，各 8 B | Direct Read 交换归约标量低半和高半，GPU 利用各槽的非零标记等待 |
| `ncclSendMem.pad2` | `128 - 8 - 2×8 = 104 B` | 填满第二段 128 B |
| `ncclSendMem.offsFifo[8]` | 256，32 B | 结构中保留此成员。当前 NET/CollNet 连接实际绑定的是 `ncclRecvMem.offsFifo[]` |
| `ncclSendMem.pad3` | union 偏移 0，4,096 B | 发送控制区的长度下限，覆盖了前面的 288 B 布局 |
| `ncclRecvMem.tail`、`pad1` | `tail` 在 0，8 B，补齐 120 B | 数据发布进度。可选 GDRCopy 时设备的 `conn.tail` 可以转用独立的同步区 |
| `ncclRecvMem.sizesFifo[8]` | 128，32 B | 发送侧本地 GPU 给发送 Proxy 写的每槽长度。发送 Proxy 使用它与 `tail` 判定并提交传输 |
| `ncclRecvMem.offsFifo[8]` | 160，32 B | Proxy 给 GPU 写的共享池偏移。可代入 [NET 槽 2 算例](#net-offset-example) |
| `ncclRecvMem.flush`、`pad4` | `flush` 在 192，4 B。`pad4` 从 0 覆盖 4,096 B | `flush` 是结构里保留的字段。本文追踪到的可选 GDRCopy flush 使用 Proxy 的 `gdcFlush` 指针。`pad4` 决定接收控制区长度下限 |

算出来的发送控制字段末尾为 `256 + 8 × 4 = 288 B`，接收控制字段末尾为 `192 + 4 = 196 B`。两边都小于各自 union 的 4,096 B 数组，因此本例 `sizeof(ncclSendMem) = sizeof(ncclRecvMem) = 4,096 B`。

源码：[发送结构](../../src/include/comm.h#L92) · [接收结构](../../src/include/comm.h#L144) · [NET 绑定 FIFO](../../src/transport/net.cc#L870) · [NET 单独设置 GDRCopy flush](../../src/transport/net.cc#L2007)


##### 从 communicator、channel 到工作项与连接回调

##### 展开对象层级，以及 ncclTransport、ncclConnector、ncclProxyConnector 和工作项各成员的职责

| 对象或成员 | 值从哪里来 | 这次追踪中怎么用 |
| --- | --- | --- |
| `ncclComm.rank/nRanks`、`channels[]` | communicator 初始化保存当前 rank 和总数，按拓扑初始化各 channel | 用 `channelId` 得到本 rank 的 channel，`nRanks` 同时用于给 CollNet 留伪 peer 索引 |
| `ncclComm.buffSizes[p]`、`hostDevComm.buffSizes[p]` | `computeBuffSizes()` 同时写两份。以 Simple 为例各存 4,194,304 B | Host 分配/注册按 `comm` 值计算，device 的 `ncclShmem.comm.buffSizes[p]` 按同一值算槽距 |
| `ncclChannel.id`、`ring/tree/collTree` | channel 初始化及拓扑连接填 channel 编号与各算法的邻接关系 | 算法决定这一步从哪一 rank 收、向哪一 rank 发。`collTree.out` 在 CollNet head 图中可指 `nRanks` |
| `ncclChannel.peers/devPeers`、`ncclPeer.send[]/recv[]` | `initChannel()` 分配 Host/设备 peer 表，各自 `nRanks+1` 项。每项有两个发送与两个接收条目 | 根据 `peer`、方向、`connIndex` 找 `ncclConnector`。初始化时先填 CPU 项，再拷到设备项 |
| `ncclChannel.workFifo/workFifoDev` | 初始化建立工作队列及设备可读视图。启用相应 GDRCopy 时另用 `workFifoGdr/gdrMemDesc` | 存的是工作描述。`workFifoTail` 由 CPU 入队推进，`index` 是 GPU 消费位置，`workCount` 与 `totalSize` 支持聚合分配和 launch |
| `ncclDevComm.rank/nRanks/buffSizes/abortFlag/channels` | `devCommSetup()` 将 Host 设备描述和 channel 复制到设备视图 | kernel 拿到 `ncclDevComm*`，可检查 abort 标志，并取得通道描述和协议容量 |
| `ncclWorkElem.sendbuff/recvbuff/count` | `computeColl()` 从 `ncclInfo` 保存用户指针和元素数 | 算法从这两个用户指针取或写数据。用户元素下标、连接槽字节偏移分别相加 |
| `ncclWorkElem.header.funcIndex/type/nWarps/isLast` | 入队及工作聚合代码填定设备函数索引、工作类型、参与 warp 数与队列结束标记 | GPU 据此选算法/协议函数、读取正确工作结构和处理队列 |
| `ncclWorkElem.lastChunkSize/bid/nChannels/root` | Host 按算法和协议计算并写入 | 设备据此推导当前通道的张量范围。例如 `lastChunkSize` 在相关集合工作项中按元素数传入，不能直接当作协议槽的字节数 |
| `ncclWorkElem.regUsed/direct/redOpArgIsPtr/redOpArg` | Host 根据注册路径、操作描述和参数来源填这些字段 | GPU 据此查注册的用户地址、选择直达能力，必要时先加载设备标量再传给归约原语 |
| `ncclWorkElemReg.elem/dnInputs/dnOutputs/upOutputs` | 注册路径中将普通工作项与已映射的邻居用户输入或输出地址一起保存 | `setDataPtrs()` 在 `regUsed` 时取得当前进程可访问的远端地址 |

| 回调对象或成员 | 赋值和使用 |
| --- | --- |
| `ncclTransport.name[4]/canConnect/send/recv` | 四种 transport 静态定义名字、可行性检查函数及两个方向的回调表。`selectTransport()` 选定某个方向的表 |
| `ncclTransportComm.setup/connect/free` | Host 依次准备或解释协商信息、生成运行时指针、最后释放或关闭映射。P2P、SHM、NET、CollNet 使用不同实现 |
| `ncclTransportComm.proxySharedInit/proxySetup/proxyConnect/proxyFree/proxyProgress` | Proxy 调用的可选函数指针，依次服务于共享资源预初始化、协商资源、完成连接、释放、推进每片数据。P2P 的 Proxy 回调可申请显存，运行时数据路径走 GPU 原语 |
| `ncclConnect.data[CONNECT_SIZE]` | 本版是 **128 B** 固定大小的协商载体。大多数路径把自己的 setup 信息写入，再由 bootstrap 交给对端 connect。例如 SHM 放文件名后缀、P2P 放资源拥有方和 CUDA IPC 信息 |
| `ncclConnector.connected/comm` | `initChannel()` 将 owner communicator 指针写入 Host 条目。普通 transport 建链成功将 `connected` 置 1。连接位图准备逻辑用它识别已建连接 |
| `ncclConnector.transportComm/transportResources/conn/proxyConn` | `transportComm` 保存选定的回调表。`transportResources` 保存此条目自己的 Host 资源指针，如 P2P 的 `p2pSendResources*`。`conn` 保存 GPU 运行字段，`proxyConn` 保存 Host 与本地某个 Proxy 的关联 |
| `ncclProxyConnector.rank/localRank/comm/connection` | `ncclProxyConnect()` 保存目标 Proxy 的 rank 及节点内索引，`comm` 是发起侧 communicator。`connection` 是 Proxy 返回的连接标识。在跨进程场景它作为值传回 Proxy，发起侧通过 socket 和它定位服务对象 |
| `ncclProxyConnection.transport/send/localRank/sock/tcomm` | Proxy 服务线程读取建链请求并保存 transport 编号、方向、节点内索引、套接字。`tcomm` 指向 `ncclTransports[transport]` 中该方向的回调 |
| `ncclProxyConnection.transportResources/shared/proxyAppend/proxyAppendPtr` | Proxy 的 Setup/Connect 填自己的资源对象、是否共享及后续 Proxy 工作的追加位置。与 Host connector 同名的 `transportResources` 各有独立用途 |

源码：[初始化 peer 表](../../src/channel.cc#L66) · [Host 与 device 的工作结构](../../src/include/devcomm.h#L635) · [Host 填工作项](../../src/enqueue.cc#L1519) · [Transport 与协商结构](../../src/include/transport.h#L114) · [Proxy 连接字段](../../src/include/proxy.h#L590) · [Host 连接 Proxy](../../src/proxy.cc#L2356) · [Proxy 绑定方向回调](../../src/proxy.cc#L2726)

</details>

<a name="sizes"></a>
## 4. 数字从哪里来

### 4.1 先把代码明写的值找出来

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

### 4.2 再用这些定义手算三种数据区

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
### 4.3 最后算 A 申请 2 MiB、B 申请 10 MiB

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

### 4.4 为什么别的机器上可能得到别的数

`computeBuffSizes()` 先按主机架构选默认值，再检查 `NCCL_LL_BUFFSIZE`、`NCCL_LL128_BUFFSIZE` 和 `NCCL_BUFFSIZE`。例如在 x86-64 手动设 `NCCL_BUFFSIZE=2097152`，Simple 整块变为 2 MiB，每槽变为 262,144 B。B 对齐前的容量变为 `4,096 + 524,288 + 4,915,200 + 2,097,152 = 7,540,736 B`，所以 B 申请 **8 MiB**。如果应用仍搬同样 256 个 float，本片仍为 1,024 B。ARM 的默认 Simple 值是源码定义的 `1 << 20`，同样可以沿这条链重算。[配置与其他分配验算](#allocation-reference)

## 5. P2P Read 和用户缓冲直达

**数据放哪儿。** P2P Write：A 写 B 的显存，B 读自己的这块显存。P2P Read：Simple 区移到 A 的显存，B 从 A 的显存读；LL 和 LL128 仍放在接收侧。两种方式都先让本端拿到能访问对方显存的地址。

<a name="p2p-exchange"></a>
### 用户缓冲直接读写时，两个交换字段还做什么

- **`ptrExchange` 用来告诉对方用户数组在哪儿。** 在直接写 B 的用户输出的路径里，B 先发布自己的输出地址，A 取到地址后把数据写过去。在直接从 A 拉取的路径里，换成 A 发布可读取的地址。连接里的 `conn.ptrExchange` 指向用于交换的那个字段。
- **`redOpArgExchange` 用来告诉接收方计算该用哪个参数。** 例如直接读取 A 的输入并做带系数的求和，B 还需要 A 的系数。该字段指向两个 64 位存储位置，A 发布系数，B 读取并还原。第 1 节的普通中转收发不使用这个参数交换。

<a name="p2p-member-reference"></a>
源码见 [P2P 资源定义](../../src/transport/p2p.cc#L21)、[发送 connect](../../src/transport/p2p.cc#L733)、[接收 connect](../../src/transport/p2p.cc#L813)、[用户地址与参数交换](../../src/collectives/device/prims_simple.h#L1460)。

<details>
<summary>展开 P2P 分配、映射、指针交换和字段</summary>

#### 用真实变量算槽 2 的地址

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

#### P2P Write 与 P2P Read 的指针差别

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

#### P2P 初始化、映射和资源生命周期

##### 展开源码顺序 · setup、CUDA IPC、devMem、remDevMem 和释放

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


#### 进阶 · 用户缓冲直达和标量交换

##### 展开 ptrExchange、redOpArgExchange 与 directBuff 的读写握手

在 [第 3 节的中转例子](#p2p-simple-code)里，`buffs[SIMPLE]` 指向 NCCL 协议区。Simple 原语有些调用还可以选择 **直接读写用户缓冲**。建链时分配协议区的公式仍由 `info->read` 决定。运行时能否绕过这片协议区，再由原语模板 `Direct`、调用方是否请求 direct、`conn.direct`、`regUsed`、`connIndex` 等决定。`loadRecvConn()/loadSendConn()` 先设置 `DirectRead/DirectWrite` 角色标志，`setDataPtrs()` 处理交换，`waitPeer()` 再选择实际地址。带 `offsFifo` 的路径优先用共享池槽位。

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


#### P2P 字段查阅 · 资格、资源归属和映射地址

##### 展开 ncclPeerInfo、p2pConnectInfo、ncclP2pBuff 和方向资源

| 字段 | 源码赋值与判断 | 用途 |
| --- | --- | --- |
| `ncclPeerInfo.rank/cudaDev/busId` | `fillInfo()` 填 communicator rank、当前 CUDA 设备序号与 GPU 的总线 ID | rank 定位 peer；设备序号用于本进程中的 peer access；`busId` 用于定位拓扑和把对端 GPU 转换成本地可见设备编号 |
| `ncclPeerInfo.hostHash/pidHash/shmDev` | 初始化写入节点哈希、进程哈希和 `stat("/dev/shm").st_dev` | P2P/SHM 用 `hostHash/shmDev` 过滤主机及共享目录设备，`p2pMap()` 用 `pidHash` 选择直接使用指针或打开 IPC 句柄 |
| `ncclPeerInfo.gdrSupport/cudaCompCap/comm` | `fillInfo()` 记录 GPU GDR 能力、计算能力及本地 communicator 指针 | GDR 能力供拓扑判断；计算能力用于架构判断；共享进程的初始化路径可使用已有的本地 communicator。这一记录中的 `netDev` 不是 NET setup 最终选中的 `setupReq.netDev` |
| `p2pGetInfo()` 的 `useRead/intermediateRank` | 拓扑提供默认读写方向和可选中间 rank。运行参数可覆盖 Read 选择。源码还会在 `graph && connIndex==1` 时令 `info->read=0` | 决定 Simple 放到哪一边，及由哪个 rank 的 Proxy 申请物理显存 |
| `p2pConnectInfo.rank/read/p2pBuff` | Source 或 destination 的 setup 分别准备本侧记录。`rank` 是实际分配资源的 rank，`read` 是协议缓冲布局所用的读写选择，`p2pBuff` 是分配结果 | bootstrap 交换后，对端 `connect()` 按记录恢复映射并按 `read` 接线 |
| `ncclP2pBuff.directPtr` | `p2pProxySetup()` 令 `ncclCudaCalloc` 将分配结果写在此处 | 同进程 `p2pMap()` 直接使用这个 GPU 地址；Proxy 也用原始基址管理分配生命周期 |
| `ncclP2pBuff.devIpc` | `cudaIpcGetMemHandle()` 从显存分配导出句柄 | 跨进程接收这个句柄，再通过 `cudaIpcOpenMemHandle()` 得到当前进程的 GPU 可用地址 |
| `p2pSendResources.devMem` | A 的 `setup()` 调 `p2pMap()` 得到发送块的本地视图，类型 `ncclSendMem*` | `p2pSendConnect()` 用它绑定 `head/ptrExchange/redOpArgExchange`。P2P Read 时 Simple 紧接它后面 |
| `p2pRecvResources.devMem` | B 的 `setup()` 得到接收块的本地视图，类型 `ncclRecvMem*` | `p2pRecvConnect()` 用它绑定本地 `tail`，从 `devMem+1` 起按各协议累加字节偏移 |
| `sendMemIpc / recvMemIpc` | 两种方向资源都分别记住打开的发送块与接收块的 IPC 映射地址，同进程直接映射的这些输出为空 | Host free 只关闭本连接打开过的 IPC 映射，分配侧真正的 `cudaFree` 在 `p2pProxyFree()` |
| `remDevMem` 与 `buff` | connect 的局部变量。`remDevMem` 指对端控制块的本地映射，`buff` 是按协议遍历时的当前 `char*` 段首 | 管理起点与游标。`buff += comm->buffSizes[p]` 每次加字节，结果保存到 `conn.buffs[p]` |

例子里的 `p2pBuff.directPtr`、`devMem`、`remDevMem` 可以关联到同一块物理显存。前者是分配方返回的基址，后两者在不同 Host connector 中表示各进程成功映射后的视图。访问时用哪个地址，要从**当前这端**的 `conn` 往上追。

源码：[peer 信息填写](../../src/init.cc#L732) · [P2P 连接与资源结构](../../src/transport/p2p.cc#L21) · [地址映射](../../src/transport/p2p.cc#L430) · [A 侧填 conn](../../src/transport/p2p.cc#L733) · [B 侧填 conn](../../src/transport/p2p.cc#L813)

</details>

<a name="shm"></a>
## 6. SHM · 两张 GPU 访问同一段主机内存

**数据放哪儿。** A 写入 B 创建的主机共享内存，B 再从这段主机内存读。CPU 通过 `mmap()` 打开共享段，再调用 `cudaHostRegister()` 和 `cudaHostGetDevicePointer()`，让 GPU 也能用对应地址访问它。

![A 和 B 各有一个 GPU 地址，两者访问同一个主机共享内存里的槽 2](transport-buffer-diagrams/05-shm-shared-page.svg)

**用哪几个字段。** B 用 `devHostMem` 记住自己创建的这段内存供 GPU 使用的地址。A 打开 B 的段，用 `devRemHostMem` 记住 A 的 GPU 能用的地址。两边都有 CPU 可用的 `hostMem/remHostMem`。`shmName` 用于打开同一个共享对象，`shmSize` 告诉对方应映射多少字节。建链之后 GPU 直接使用从这些字段生成的 `conn.buffs[]`，数据阶段仍用 `tail/head` 配合。

**大小怎么算。** 本例 A 只创建 4,096 B 的发送控制段。B 创建 `4,096 + 524,288 + 4,915,200 + 4,194,304 = 9,637,888 B` 的接收段。两端一共创建两个对象，请求长度合计 **9,641,984 B**。P2P 的 2 MiB 向上对齐只出现在 P2P 的分配代码中，这里直接把算好的长度交给共享内存打开函数。

#### 回到 connect 函数，比较两侧赋值

| 读哪句 | 这句把什么接到了运行时 |
| --- | --- |
| A 调 `ncclShmOpen(..., &resources->remHostMem, &resources->devRemHostMem, 0)` | 用对端告诉 A 的名字与长度，把 **B 的接收共享段** 打开。第一个输出给 CPU 用，第二个输出给 GPU 用 |
| A 执行 `send->conn.buffs[p] = (char*)(resources->devRemHostMem+1) + offset` | 把 A 的 GPU 所见的 B 端协议区起点交给 Simple。`+1` 先跨过 B 的接收控制结构，然后按协议加字节偏移 |
| B 执行 `recv->conn.buffs[p] = (char*)(resources->devHostMem+1) + offset` | B 用自己创建的接收段的 GPU 映射找到同一个协议区 |
| A 的 `conn.tail = &devRemHostMem->tail`，B 的 `conn.tail = &devHostMem->tail` | 这两个地址指向 B 创建的共享段中的同一个进度值。A 写完，B 才能看到进度 |
| A 的 `conn.head = &devHostMem->head`，B 的 `conn.head = &devRemHostMem->head` | 两个地址指向 A 创建的发送共享段中的同一个消费进度。B 读完后更新它 |

因此第 3 节的 `connEltsFifo` 算槽、等 `tail`、更新 `head` 都能沿用。变化发生在 Host 填表时，填的是映射后的主机内存地址。源码见 [shmSendConnect](../../src/transport/shm.cc#L333) 和 [shmRecvConnect](../../src/transport/shm.cc#L410)。

<a name="shm-member-reference"></a>
源码见 [SHM 申请与建立连接](../../src/transport/shm.cc#L187)、[主机共享页如何映射给 GPU](../../src/misc/shmutils.cc#L180)。

<details>
<summary>展开 SHM 建链、两套地址和字段</summary>

#### 从同一份共享页追两个进程里的指针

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

#### SHM 字段查阅 · 一个段，两个地址视图

| 源码成员及类型 | 赋值来源 | 用法和读者 |
| --- | --- | --- |
| `shmConnectInfo.shmName[7]` | Setup 在创建 `/dev/shm/nccl-XXXXXX` 后复制名称后缀 | 对端 `shmSendConnect()/shmRecvConnect()` 用名称重建路径来打开同一段 |
| `shmConnectInfo.shmSize`、`resources->shmSize`、`resources->remShmSize` | Setup 同时填协商记录与本端长度，connect 从对端记录保存远端长度。A 的 `shmSize=4,096`、`remShmSize=9,637,888`，B 刚好互换 | 传给 `mmap/cudaHostRegister` 及释放流程的 `ncclShmClose()` |
| `shmSendResources.hostMem/devHostMem` | A 创建的本端发送共享段，`ncclShmOpen()` 分别返回 CPU `ncclSendMem*` 视图和 GPU 视图 | GPU 端 `send->conn.head=&devHostMem->head`，CPU 视图同时用于关闭映射 |
| `shmSendResources.remHostMem/devRemHostMem` | A 打开 B 的接收段，保存 CPU `ncclRecvMem*` 视图及 GPU 视图 | A 的 GPU 通过 `devRemHostMem+1` 计算三个协议的基址。`tail` 取 `&devRemHostMem->tail` |
| `shmRecvResources.hostMem/devHostMem` | B 创建的接收段，类型为 `ncclRecvMem*` 的两套视图 | B 的 `buffs[p]` 来自 `devHostMem+1` 后逐段划分，`tail` 绑定本地控制结构 |
| `shmRecvResources.remHostMem/devRemHostMem` | B 打开 A 的发送段，类型为 `ncclSendMem*` 的两套视图 | B 的 `recv->conn.head=&devRemHostMem->head`，消费后使用它归还 A 的槽 |

`hostMem` 是 CPU 虚拟地址。`devHostMem` 是 `cudaHostGetDevicePointer()` 给出的可由 GPU 访问的对应地址。二者引用同一个 `mmap` 段。读源码时，先用变量中的 `rem` 判断段由谁创建，再用 `dev` 判断地址视图。

源码：[SHM 结构定义](../../src/transport/shm.cc#L14) · [两种地址如何返回](../../src/misc/shmutils.cc#L180) · [发送端打开对方段](../../src/transport/shm.cc#L333) · [接收端打开对方段](../../src/transport/shm.cc#L410)

</details>

<a name="net"></a>
## 7. NET · 两台机器各有一个本地中转区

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

#### 用 NET 的几句源码把 GPU 和 CPU 接上

看普通 NET + Simple 的 A→B。同一片数据在 A 和 B **各有一个本地中转槽**。每一侧各有自己的 `head/tail`，互相联系两台机器的是网卡发送/接收请求。

| 阶段 | 源码怎样用字段 | 现在谁可以继续 |
| --- | --- | --- |
| Host 注册协议区 | `sendProxyConnect()/recvProxyConnect()` 把每个已用协议的 `resources->buffers[p]` 和 `resources->buffSizes[p]` 传给 `ncclNetRegMr()`，输出写 `resources->mhandles[p]`。`sendConnect()/recvConnect()` 则从 `connectMap` 取 GPU 视图填 `conn.buffs[p]` | GPU 用 `conn.buffs[p]` 算地址，Proxy 以后提交网络请求时拿同一注册范围的句柄 |
| A 的 GPU 写本地槽 | `waitPeer()` 在启用 `sizesFifo` 时执行 `connSizesFifoPtr[step%NCCL_STEPS] = nelts*sizeof(T)`，随后数据线程写槽，发布线程写 A 本地的 `tail` | A 的 Proxy 看到 `sizesFifo[buffSlot] != -1` 且 `*recvTail > base+transmitted`，从本地槽调用 `ncclNetIsend(..., buff, size, ..., mhandle, ...)`。此处变量名 `recvTail` 指 A 本地控制结构的字段 |
| B 的 Proxy 准备和完成接收 | 在收到数据前用 `ptrs[subCount]` 装 B 本地目标槽、`sizes[subCount]` 装可接收上限、`mhandles[subCount]` 装这个区的注册句柄，然后调用 `ncclNetIrecv()`。接收和必要的可见性操作完成后，写 `*recvTail = sub->base + sub->transmitted` | B 的 GPU 从本地 `tail` 获知本槽可读，再从自己的 `buffs[SIMPLE]` 取这一片 |
| B 的 GPU 消费完 | `postPeer()` 写 B 的本地 `head`，接收 Proxy 用 `done = *sendHead` 读取这个进度 | B 的 Proxy 知道 GPU 已消费，可按状态机重新使用位置 |

在共享模式里，接收 CPU 还先执行 `offsFifo[buffSlot] = offset`，并把 `localBuff+offset` 作为本机接收地址。GPU 在 `waitPeer()` 里从自己的 `conn.offsFifo` 读到相同的字节距离，转为元素偏移后访问同一片数据。这就是前面 `6,553,600` 的实际用途。

源码见 [NET 发送侧注册](../../src/transport/net.cc#L1755)、[设备登记长度](../../src/collectives/device/prims_simple.h#L354)、[CPU 发送等待与请求](../../src/transport/net.cc#L2553)、[CPU 填接收请求](../../src/transport/net.cc#L3143)与[接收进度发布](../../src/transport/net.cc#L3425)。

<a name="net-member-reference"></a>
源码见 [NET 记录结构](../../src/transport/net.cc#L122)、[内存登记](../../src/transport/net.cc#L1755)、[共享槽下标与字节偏移](../../src/transport/net.cc#L1184)、[GPU 用 offsFifo 算地址](../../src/collectives/device/prims_simple.h#L354)。

<details>
<summary>展开 NET 分配、注册、Proxy 进度和字段</summary>

#### Setup 选模式，Proxy Connect 才分配和注册数据区

1. `sendSetup()/recvSetup()` 选网卡、计算 `req.shared`、`req.useGdr`、`netDev`、`channelId` 等，再连接 Proxy。`graph != NULL` 时采用独占缓冲，`graph == NULL` 时 `NCCL_NET_SHARED_BUFFERS` 可覆盖，默认共享。普通 Ring/Tree 建图连接走独占缓冲，未传图的 Send/Recv 预连接通常用共享缓冲。
2. 发送侧 `ncclTopoGetNetDev()` 可选本地其他 `proxyRank`，例如 PXN（由另一张 GPU 所在的本地 Proxy 使用其邻近 NIC）。接收侧选本 rank 的 Proxy。`sendProxySetup()` 保存 `sendResources`，`recvProxySetup()` 保存 `recvResources` 并调用 `ncclNetListen()`。bootstrap 将接收侧 `ncclNetHandle_t` 交给发送端、将发送侧 `proxyRank` 交给接收端。
3. `sendProxyConnect()` 调用 `ncclNetConnect()`，`recvProxyConnect()` 调用 `ncclNetAccept()`。后端尚未返回有效连接时，`done=0` 以后续推进再试，缓冲布局在连接就绪后构造。满足 `shared`、`maxRecvs > 1` 和 `NCCL_NET_SHARED_COMMS` 等条件时可复用后端连接。共享后端连接和共享数据池各自有作用域。
4. `NCCL_NET_MAP_ADD_POINTER()` 先把每个区域编码成 **bank 编号和字节偏移**，同时累加独占 bank 请求量。`NCCL_NET_MAP_GET_POINTER(map, cpu/gpu, ...)` 用相应的 `cpuPtr` 或 `gpuPtr` 加偏移来恢复地址。对于显存，Proxy 侧的 `cpuPtr` 字段可以保存用于向注册/网络 API 传参的 CUDA 地址，CPU 并不因此可以直接解引用该显存。
5. 独占 device bank 用 `ncclCudaCalloc()`。同进程的 host bank 用 `ncclCudaHostCalloc()`，内部使用 `cudaHostAllocMapped` 并清零。发送侧跨进程 Proxy 的独占 device bank 先按 `CUDA_IPC_MIN` 对齐，再导出 CUDA IPC 句柄，host bank 用 `netCreateShm()` 建共享文件。Host connector 收到 map 后，通过 `netMapShm()` 恢复 CPU/GPU 地址，通过 `cudaIpcOpenMemHandle()` 打开独占或共享显存。共享显存映射在 `comm->proxyState.sharedDevMems[]` 缓存。使用主机数据共享池的跨进程 Proxy 在 `sharedBuffersInit()` 被拒绝。接收侧要求 `map->sameProcess`。
6. 为每个非空 `resources->buffers[p]` 调用 `ncclNetRegMr(netSendComm/netRecvComm, ptr, buffSizes[p], NCCL_PTR_HOST 或 NCCL_PTR_CUDA, &mhandles[p])`。Proxy 保存这组地址、长度和注册句柄。注册成功后回传 `connectMap`，Host connector 用 GPU 视图填连接。

源码：[NET 后端选择](../../src/net.cc#L526) · [两端 Setup](../../src/transport/net.cc#L534) · [接收 Proxy Listen](../../src/transport/net.cc#L1438) · [bank 宏](../../src/transport/net.cc#L74) · [Send Proxy Connect](../../src/transport/net.cc#L1607) · [Recv Proxy Connect](../../src/transport/net.cc#L1898) · [主机页分配助手](../../src/include/alloc.h#L48)

##### 展开 connectMap、地址编码与 Proxy 字段

##### NET 的分配记录怎样变成两个地址视图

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


#### 独占 bank 的精确公式

两端各有自己的 `sizeof(ncclSendMem) + sizeof(ncclRecvMem) = 8,192 B` 控制区，始终放在本端 host bank。普通连接两边的 `conn.buffs[p]` 指向各自本地 Proxy 提供的可访问区域。

| 方向 | `useGdr` | Host bank 组成 | Device bank 组成 |
| --- | --- | --- | --- |
| Send | 0 | LL + LL128 + Simple + 两个控制结构 | 0 |
| Send | 1 | **LL** + 两个控制结构 | LL128 + Simple |
| Recv | 0 | LL + LL128 + Simple + 两个控制结构 | 0 |
| Recv | 1 | 两个控制结构 | **LL + LL128 + Simple** |

发送端 LL 始终放在主机页，`sendProxyProgress()` 会直接检查每行的两个标志。发送 LL128 在主机页时也会检查行尾标志，GDR 显存模式则走已有的发布条件。每端可以是一块主机分配，也可以是一块主机分配加一块显存分配。三个协议段各注册一次，和 `cudaMalloc` 的调用次数是两件事。

#### 共享池的槽位、长度和赋值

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

##### 例子：offsFifo[2] 到底填了什么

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

#### 注册到底注册给谁

网络操作把缓冲地址交给后端。对于内置 IB，注册也会得到描述这段可用内存的句柄。GPU 在自己的地址空间里按指针加载数据，网络后端则查注册句柄。

##### 展开 IB 注册缓存、Socket 与外部插件的差别

| 后端 | 注册回调和返回结果 | 运行时如何接收 |
| --- | --- | --- |
| 内置 IB | `ncclNetRegMr() → ncclIbRegMr()` 按系统页计算起点和页数，在同一网络设备的缓存里按相同页起点与页数匹配。缓存未命中调用 `ibv_reg_mr` 或支持 Relaxed Ordering 时的 `ibv_reg_mr_iova2` 封装，返回 `ibv_mr*` 并保存到 `mhandles[p]` | `ncclIbIrecv()` 向接收 QP 投递用于完成通知的 receive WR，并由 `ncclIbPostFifo()` 把目标地址、大小、tag、`rkey` 等发布到发送端。发送 `ncclIbIsend()/ncclIbMultiSend()` 用本地 `lkey` 和对端 `rkey` 提交 RDMA Write，最后的 Write with Immediate 配合接收完成。`ncclIbTest()` 轮询 CQ |
| 内置 Socket | `ncclSocketRegMr()` 只检查 `NCCL_PTR_HOST`，接受主机指针。此回调没有 verbs MR | `ncclSocketIrecv()` 存下目标 host 地址和上限，`ncclSocketTest()` 推进 socket 头部及负载，将数据收进该地址。GPU 随后读映射页 |
| 外部 `ncclNet` 插件 | NCCL 传入指针、字节数、地址类型和输出句柄位置，具体注册由插件实现 | NCCL 通过插件 `irecv/test/iflush` 等推进，数据面的内部实现由插件决定 |

NCCL 的注册调用次数和 IB 新建 MR 的数量是两个指标。共享池用同一页范围时可命中缓存，增加引用数。IB 后端为地址发布 FIFO、接收 flush 等准备的内部 MR 也应单独统计。连接释放在 Proxy free 回调里按协议注销句柄，释放独占 bank 或归还共享池引用。IB `ncclIbDeregMr()` 引用归零时才注销缓存 MR。

源码：[NET 注册封装](../../src/include/net.h#L147) · [IB 注册缓存](../../src/transport/net_ib.cc#L2616) · [IB 数据发送](../../src/transport/net_ib.cc#L2887) · [IB 接收](../../src/transport/net_ib.cc#L3470) · [IB CQ](../../src/transport/net_ib.cc#L3729) · [Socket 接收](../../src/transport/net_socket.cc#L1781) · [Socket 注册](../../src/transport/net_socket.cc#L1710) · [NET Proxy 释放](../../src/transport/net.cc#L2099)


#### 逐项对应 Proxy 运行代码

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

#### NET 字段查阅 · 从注册记录追到 Proxy 的一步进度

##### 展开 connectMap 编码、注册字段和 Proxy 进度成员

**先读 `connectMap`。** `mems[bank]` 各项描述一次分配或映射。协议区在这块内存里的位置由 `offsets` 描述。两处都看完才能得到计算地址的完整信息。

| 成员 | 赋值者和实际内容 | 下游 |
| --- | --- | --- |
| `setupReq.rank/localRank/remoteRank` | Host setup 保存拥有该 connector 的 rank、它的节点内索引和远端逻辑 rank | Proxy 的 setup 回调把这些值复制到资源对象。NET 收发请求的 tag 和共享分配索引由这些信息参与决定 |
| `setupReq.netDev/useGdr/shared/channelId/connIndex` | 选中的网络设备号、是否允许 GDR、是否共享、channel 和连接槽索引 | Proxy 用它们选择后端连接、分配的内存类型和共享范围 |
| `connectMap.sameProcess/cudaDev/shared` | Proxy connect 判断进程关系、记录分配侧 CUDA 设备号及共享模式 | Host send connect 据此选择复用指针、打开 IPC 或映射共享主机段，再恢复 GPU 地址 |
| `connectMapMem.size/cpuPtr/gpuPtr` | 分配容量字节数与两个地址视图。显存分配时，`cpuPtr` 可装注册接口要用的 CUDA 指针值 | Proxy 使用注册或网络操作所需的地址，connector 用 `gpuPtr` 生成设备可访问的地址 |
| `connectMapMem.shmPath/ipc` | 跨进程时的 union 成员，以内存类型决定保存共享文件路径还是 CUDA IPC 句柄 | 发送端导入对应的 host/device bank，用当前进程的地址替换视图 |
| `connectMap.offsets.sendMem/recvMem/buffs[p]` | `NCCL_NET_MAP_ADD_POINTER` 写入 32 位值。bit 31 标识共享、bit 30 标识显存、bit 29 标识有效，低 29 位为字节偏移 | `GET_POINTER` 以 `value >> 30` 得到编号 0–3，再加 `value & 0x1fffffff` 得到区域起点。GDRCopy 的第 4 个编号直接使用相应 `mems[]` 项 |
| `sendResources.netSendComm`、`recvResources.netListenComm/netRecvComm` | Proxy 先拿到监听对象，连接或 accept 后得到发送/接收网络对象 | 监听对象用于建链。完成后的连接对象传给 `regMr/isend/irecv` 等后端接口 |
| `sendResources/recvResources.sendMem/recvMem` | Proxy 从自己的 map 取两个本端控制结构的地址 | 发端 GPU 与发端 Proxy 通过这对结构交接。收端 Proxy 与收端 GPU 使用另一对控制结构 |
| `resources->buffers[p]/buffSizes[p]/mhandles[p]` | connect 中分别写注册基址、注册长度、注册 API 返回的句柄 | 每次网络请求用当前槽的地址、当前片传输的长度、以及覆盖该片的注册句柄。三者是独立参数 |
| `resources->maxRecvs/proxyRank` | `maxRecvs` 来自插件属性。接收 Proxy 在 connect 得到远端实际发送 Proxy 的 rank | 用于共享接收通信对象和按同一 `netRecvComm` 组织接收分组 |
| `resources->gdcSync/gdcFlush/gdrDesc` | 启用 GDRCopy 时保存 CPU 可写同步字段、接收方可选的可见性读地址、映射清理描述 | 发送 Proxy 可更新 GPU 使用的 `head`，接收 Proxy 可更新 `tail`，必要时通过 `gdcFlush` 处理接收可见性 |
| `ncclProxySharedP2p.size/cudaBuff/hostBuff/ipc/refcount/proxyAppend[]` | `sharedBuffersInit()` 按方向和本地 rank 查状态，首用计算 `size`，按实际类型分配，跨进程显存另存句柄。`refcount` 跟踪使用次数，`proxyAppend[]` 按 channel 保存 Proxy 运行队列关联 | 各连接重用数据池和地址范围，释放过程归还引用 |
| `resources->step/llLastCleaning` | `step` 是该方向 Proxy 的累计进度，活跃任务完成时可写回 `base+nsteps`。声明里的 `llLastCleaning` 在本文所追踪的 NET 进度逻辑里未被使用 | 下一个 Proxy op 从已有 `step` 结合 `chunkSteps` 得到 `base` |

**把一条编码解开。** `6.2` 的无 GDR 独占接收侧，Simple 的起点是 `524,288 + 4,915,200 = 5,439,488 B = 0x530000`。所在 bank 是 0（独占 HOST），因此 `offsets.buffs[SIMPLE] = 0x20000000 + 0x530000 = 0x20530000`。解码后分别提供 `cpuPtr + 0x530000`（网络注册用）和 `gpuPtr + 0x530000`（GPU 查槽用）。相对 bank 的 `0x530000` 固定于建链，运行中共享模式的 `offsFifo[2]` 则指向该片选中的共享池槽，放在不同的结构里。

**再读 Proxy 的任务。** `ncclProxyOp` 是 Host 提交的描述项。`ncclProxyOpToArgs()` 将信息带到进度线程。下面以一个 NET receive sub 为例，`base=0`、`sliceSteps=1`，前两步已消费，现处理 step 2。`base` 是连接上的绝对起点，`posted/received/transmitted/done` 是相对这一任务各阶段已经推进的数量，均按 step 计。

| 成员 | 赋值/变化 | 例子里的含义 |
| --- | --- | --- |
| `ncclProxyArgs.protocol/dtype/redOp/pattern` | 首个 op 转成 args 时复制。`protocol` 选协议缓冲，`dtype/redOp` 尤其供 CollNet 插件解释归约，`pattern` 来自通信调度形态 | 本例 NET 的 `protocol=NCCL_PROTO_SIMPLE`；普通 NET 后端传输字节，GPU 原语负责是否归约 |
| `sliceSteps/chunkSteps/chunkSize` | Host 产生。前两个的单位是 step，`chunkSize` 是字节 | `sliceSteps=1` 使计数每片加 1；`chunkSteps` 用于将资源的已有 `step` 向上对齐到本任务的 `base`。CollNet 用 `chunkSize` 当组内步幅 |
| `ncclProxySubArgs.connection/channelId/nsteps/nbytes/peer/groupSize` | 前五个从 `ncclProxyOp` 复制，`peer` 来自 `op->root`。`groupSize` 在 NET 接收进度准备阶段按相同 `recvComm` 与后端限制设置 | 找本连接资源和共享池分区，约束此次任务步数。接收投递用 `nbytes` 对可接收字节数取上限。`groupSize` 支持合成后端批量接收 |
| `base/posted/requests[]` | 进入进度时设置 `base=ROUNDUP(resources->step, chunkSteps)` 并清相对进度。投递成功后推进 `posted`，`requests[]` 存后端请求 | 由 `posted=2` 找槽 2，接收投递成功后推进为 3。`requests[2]` 保存这次接收请求。普通 NET 接收中，请求数组以相对步取模，缓冲槽以绝对步取模 |
| `received` | `ncclNetTest()` 确认数据收到后更新 | 从 2 变 3。若要做显存可见性处理，此时还不能通知 GPU 读 |
| `transmitted` | 接收侧在完成必要的可见性处理后更新 | 从 2 变 3，并令 `*recvTail=base+transmitted=3`。发送侧的同名字段含义是已成功提交给网络的进度 |
| `done` | 接收 Proxy 看到 GPU 已推进 `head` 后更新；发送 Proxy 在相应网络请求完成时更新 | 接收侧看到 `head=3` 后确认这片已消费，自己的 `sub->done` 从 2 变 3。外层 `args->done` 统计完成的子任务数，单位与 `sub->done` 不同 |
| `state/progress/idle` | 准备时从回调表取得 `progress`，运行中改变状态，`idle` 表示本轮推进是否发生工作 | 由 Proxy 运行循环选择调用哪一个 transport 的推进函数 |

源码：[Map 位掩码和宏](../../src/transport/net.cc#L53) · [NET 发送/接收资源字段](../../src/transport/net.cc#L203) · [共享状态](../../src/include/proxy.h#L388) · [Op 转 Args](../../src/proxy.cc#L611) · [接收侧投递](../../src/transport/net.cc#L3143) · [发布完成进度](../../src/transport/net.cc#L3391)

</details>

<a name="collnet"></a>
## 8. CollNet · GPU 要读的是已经求和或归约的一片结果

**数据放哪儿。** 本机负责对接网络的 GPU 先把准备好的数据写到发送区。集合网络插件按操作要求处理各节点的数据，把结果写到接收区。负责对接的 GPU 随后从接收区读自己的那一片。

**用哪几个字段。** 接收 Proxy 把一组结果应该写去的地址放进 `reqFifo[group][slot].recvBuff`。发送 Proxy 发起集合网络操作时把这个地址传给插件。操作完成后，接收 Proxy 再给 GPU 写 `offsFifo[slot]` 和 `tail`。此处 `reqFifo` 用于两侧 Proxy 交接， `offsFifo` 用于把设备实际读取的位置交给 GPU。

<a name="collnet-example"></a>
**图里的数字怎么算。** 这是独立的算例，给定 `nChannels=8`、这组有四片、每片 262,144 B。使用默认 Simple 容量时，`4,194,304/8 = 524,288 B` 是每个预留位置的跨度。接收数据在池的后半部分，接收半区槽 2 的组起点为 `(8+2)×8×524,288 = 41,943,040 B`。第 4 片从组起点再走三片，得到 `41,943,040 + 3×262,144 = 42,729,472 B`。这里组起点供插件写一整组，最后这个偏移才是该 GPU 读的地址。

![插件写入四片结果，GPU 的 offsFifo 指向其中第 4 片](transport-buffer-diagrams/07-collnet-group.svg)

#### 从 reqFifo 追到 GPU 真正读取结果的位置

1. 接收 Proxy 计算整组的目标偏移，执行 `reqFifo[group][buffSlot].recvBuff = localBuff + offset`。`recvBuff` 里保存的是这**整组结果的目标地址**，给发送 Proxy 调用集合网络插件时使用。
2. 发送 Proxy 调 `collNetIallreduce(..., sendAddress, reqFifo[group][buffSlot].recvBuff, count, ...)`。请求完成后执行 `reqFifo[group][buffSlot].recvBuff = NULL`，让接收 Proxy 知道插件已处理完这一组。
3. 接收 Proxy 给**各自的 GPU 连接**填 `offsFifo[buffSlot] = offset + (s%COLLNET_GROUP_NSUBS)*args->chunkSize`，再更新 `tail`。这里 `s` 是当前子项的索引，`s % COLLNET_GROUP_NSUBS` 得到它在这组内的位置。例如本例第 4 片是组内下标 3，先用第 2 步的整组起点，再加三片长度。GPU 的 `loadRecvConn()` 取 `buffs[SIMPLE]`、`offsFifo` 和 `tail`，等 B 本地进度后只读这一片。

两个字段各有读者。`reqFifo[group][buffSlot].recvBuff` 是 CPU 两个 Proxy 之间交换的**组地址**。`offsFifo[buffSlot]` 是接收 Proxy 告诉 GPU 的**这一片的字节偏移**。源码见 [发布整组目标](../../src/transport/coll_net.cc#L2345)、[发送方把目标地址交给插件](../../src/transport/coll_net.cc#L2043)、[通知接收 Proxy 已完成](../../src/transport/coll_net.cc#L2079)及[发布设备读地址](../../src/transport/coll_net.cc#L2472)。

<a name="collnet-member-reference"></a>
源码见 [CollNet 池的偏移公式](../../src/transport/coll_net.cc#L1138)、[写入请求目标地址](../../src/transport/coll_net.cc#L2345)、[把分片偏移交给 GPU](../../src/transport/coll_net.cc#L2465)。

<details>
<summary>展开 CollNet 建链、组内分片和字段</summary>

#### 谁负责 setup，如何分配、注册和回传

1. `initTransportsRank()` 为各 channel 的 head 调用 `ncclTransportCollNetSetup()`，先 Recv 再 Send。网络伪 peer 的索引是 `nRanks`。本版枚举 `collNetRecv=0`、`collNetSend=1`，因此主要对应设备 `devPeers[nRanks].recv[0]` 和 `devPeers[nRanks].send[1]`。参与者用 bootstrap 聚合 CollNet handle，失败通过 `ncclTransportCollNetCheck()` 等路径禁用 CollNet 并使用可用的普通算法。
2. `recvSetup()/sendSetup()` 选 `netDev`、分别判定 `useGdr`，把请求发给本 rank 的 Proxy。`recvProxySetup()` 获取 `sharedListen()` 的集合网络句柄，`sendProxySetup()` 保存发送参数。`recvProxyConnect()/sendProxyConnect()` 用 `sharedConnect()` 获取或复用 `collNetComm`。
3. 成功连接后，两个方向各调用一次 `ncclCudaHostCalloc()` 创建 **8,192 B** 控制 bank，各包含 `ncclSendMem` 与 `ncclRecvMem`。`sharedBuffersInit()` 使用 `comm->proxyState.progressState.collNet`。实际启用 GDR 时取 `cudaBuff`（`ncclCudaCalloc`），否则取 `hostBuff`（`ncclCudaHostCalloc`）。同一类型按需只分配一次，每个物理池的请求量是 `2 * comm->nChannels * comm->buffSizes[NCCL_PROTO_SIMPLE]`。如果收发判定选了不同的内存类型，两种池都可能分配，各自仍按完整公式申请。`nChannels=8`、默认 Simple 时，每个池 **64 MiB**。
4. 两端各自把 `map->offsets.buffs[SIMPLE]` 绑定到共享 bank，调用 `collNetRegMr(collNetComm, poolBase, poolSize, HOST 或 CUDA, &handle)` 对整个池注册。Recv 句柄写入 `resources->mhandles[SIMPLE]`，Send 自己的句柄写入 `resources->sendMhandles[SIMPLE]`。`recvProxyConnect()` 把接收侧的 `reqFifo` 和 `mhandles[]` 经 `collNetSendConnectInfo` 回传给发送侧，发送侧保存为 `reqFifo`、`recvMhandles[]`，供 `collNetIallreduce()` 同时使用源和目的注册句柄。`reqFifo` 是 Recv Proxy 资源对象内的数组，传的是 Host 请求槽地址。
5. CollNet Host/Proxy 同进程，Proxy connect 返回 `&resources->map`。Host `sendConnect()/recvConnect()` 从 map 生成 GPU `conn.buffs[SIMPLE]`、`head`、`tail`、`offsFifo`，发送端还填 `sizesFifo` 并初始化为 `-1`。连接复制进 `channel->devPeers[nRanks]`。可选 GDRCopy 与普通 NET 的同步路径一样，发送侧申请 1 个或接收侧申请 2 个控制字段。Proxy free 调用 `collNetDeregMr()`，共享池的销毁由 `sharedBuffersDestroy()` 用 `state->size` 避免重复执行。

源码：[CollNet 初始化](../../src/init.cc#L2070) · [虚拟网络 peer 与连接复制](../../src/transport.cc#L739) · [发送注册](../../src/transport/coll_net.cc#L1318) · [接收注册和句柄交接](../../src/transport/coll_net.cc#L1491) · [GDRCopy 控制字段](../../src/transport/coll_net.cc#L1369) · [插件注册接口](../../src/include/coll_net.h#L134)

#### 共享池如何分区，GPU 怎样接收归约结果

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

#### 同一组的四片数据怎样找到各自的结果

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

#### CollNet 字段查阅 · Host 请求槽与 GPU 偏移表

##### 展开 CollNet 连接信息、共享状态及一组请求的成员

| 字段 | 赋值来源 | 具体用途 |
| --- | --- | --- |
| `collNetRecvConnectInfo.rank/nranks/collNetHandle` | 此结构中的 `collNetHandle` 由 listen 回填并经连接协商汇总，声明里的 `rank/nranks` 在所追踪的协商路径没有被取作 rank 参数 | `sharedConnect()` 取每项的 handle，再用调用参数 `rank/nranks` 建立插件连接 |
| `collNetConnectArgs.connectInfos/nranks/rank` | 本端 `sendConnect()/recvConnect()` 用拿到的连接表、集合成员数和该 head 的下标构造 | Proxy 用 `args->connectInfos + args->rank` 取得收发交接项，并把集合连接信息传给 `sharedConnect()` |
| `sharedResources` 与 `ncclProxySharedCollNet.resources` | `sharedListen()` 在需要时分配资源并保存。按网络设备保存 listen/连接对象和引用计数 | `sharedConnect()/sharedFree()` 复用及释放插件连接。独立的 `ncclProxySharedCollNet.size/hostBuff/cudaBuff` 描述共享数据池 |
| `sendResources.collNetComm / recvResources.collNetComm` | 由 `sharedConnect()` 得到本地插件连接对象 | 传给插件 `regMr/iallreduce/iflush` 等接口 |
| `resources->collNetRank` | 两个方向的 Proxy Connect 各自保存 `args->rank` | 记录本连接在 CollNet 集合组内的编号。设备侧选择网络边用 `tree->out == nRanks` 的伪 peer |
| `recvResources.reqFifo[组][槽]`、`sendResources.reqFifo` | Recv Proxy 的资源中实际内嵌二维数组，Connect 通过 `collNetSendConnectInfo.reqFifo` 将数组首地址交给 Send Proxy | 两个 CPU Proxy 读写同一条 `reqSlot` 记录，设备通过各自控制区的 `offsFifo/tail` 与 Proxy 交接 |
| `reqSlot.recvBuff` | Recv Proxy 写整组目标区地址，Send Proxy 完成后写 `NULL` | 已登记时供 `iallreduce` 作为整组目的地址，清空后通知 Recv Proxy 当前组归约完成 |
| `reqSlot.size` | Send Proxy 写每个 sub 的当前长度，源自 `args->sharedSize[sharedBuffSlot]` | Recv Proxy 用这个长度乘组内子任务数计算可能的可见性处理范围。四片结果的例子为 `262,144 × 4 = 1,048,576 B` |
| `sendResources.sendMhandles[] / recvMhandles[]` 与 `recvResources.mhandles[]` | 发送侧本地注册得到输入句柄。接收侧注册得到输出句柄，经 `collNetSendConnectInfo.mhandles[]` 交给发送 Proxy | `collNetIallreduce()` 同时使用发送区和接收区两个注册句柄 |
| `args->sharedBuff[slot]/sharedSize[slot]` | 发送 Proxy 在组内取 `localBuff+offset` 作为共享片起点、记录 `chunkSize`。接收 Proxy 从完成的 `reqSlot.size` 取得长度 | 拼组提交与接收可见性处理。GPU 读每个 sub 用自己的 `offsFifo[buffSlot]` 作为池内偏移 |
| `sub->flushed`、`transmitted`、`done` | Recv Proxy 依次在可见性处理完成、发布给设备、设备归还槽时更新 | 这三个阶段分别回答结果是否对设备可见、是否已经通知 GPU、结果槽能否复用 |

源码：[CollNet 连接结构](../../src/transport/coll_net.cc#L19) · [请求槽和资源结构](../../src/transport/coll_net.cc#L223) · [共享设备连接](../../src/transport/coll_net.cc#L913) · [建链交接注册句柄](../../src/transport/coll_net.cc#L1574) · [提交整组归约](../../src/transport/coll_net.cc#L2024) · [接收端发布 offset 与 tail](../../src/transport/coll_net.cc#L2445)


</details>

<a name="primitives"></a>
## 9. Simple、LL、LL128 怎样知道“已经收到”

| 协议 | GPU 看哪里 | 为什么要看这里 |
| --- | --- | --- |
| Simple | 等连接的 `tail` 更新，再去数据区加载 | 发送方先完成写入，再发布进度。第 1 节的例子中，看到 `tail>=3` 表示第 2 步可读 |
| LL | GPU 读取一行数据的同时，检查里面的 `flag1` 和 `flag2` | 两个标记都得和 `recvStep+1` 对应的预期值一致。这样继续用同一个槽时，可以辨认本轮数据 |
| LL128 | GPU 读取数据行，并检查每行末尾的就绪标记 | 每行 128 B，其中前 120 B 传数据、末 8 B 放标记，接收程序按这些行判断新数据是否到齐 |

**用户数据大小与发送登记长度。** 仍用 256 个 float 举例，用户有效数据都是 1,024 B。Simple 按 1,024 B 登记；LL 的普通非清理步和 LL128 要按自身行格式登记，本文的同量示例各为 2,048 B。初始化时留出的协议区和槽容量仍按第 4 节算。每一乘、除的来源见下方的「展开协议登记长度和设备原语」。[LL 检查标记](../../src/collectives/device/prims_ll.h#L422) · [LL128 接收原语](../../src/collectives/device/prims_ll128.h#L774)

<a name="wire-size-example"></a>
<details>
<summary>展开协议登记长度和设备原语</summary>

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

#### 同样传 256 个 float，为什么协议登记长度可能不同

下表独立比较三种协议原语对应的**一个发送片**，`nelem` 或 `nelts` 都取 256，且发送连接启用了 `sizesFifo`。三种路径要搬运的用户元素都是 1,024 B。本表的登记字节数对应协议缓冲布局，其中 LL 取普通非清理步。

| 协议 | 展开源码的登记公式 | `sizesFifo` 的字节数及其意义 |
| --- | --- | --- |
| Simple | `nelts * sizeof(T) = 256 * 4` | **1,024 B**，该片实际的用户字节数 |
| LL | `EltPerLine = sizeof(uint64_t) / sizeof(float) = 8 / 4 = 2` 个元素。`DIVUP(256,2) = 128` 行，`128 × sizeof(ncclLLFifoLine) = 128 × 16` | **2,048 B**，包含每行的标志。触发清理步时 `waitSend()` 可改为登记整个 `stepLines * sizeof(ncclLLFifoLine)`，默认 **65,536 B** |
| LL128 | `WireWordPerSlice = 32 * 8 = 256` 个 64 位单位。每 16 单位有 1 个标志，因此 `DataEltPerSlice = (256 - 256/16) * (8/4) = 480` 个 float。`DIVUP(256,480) = 1`，`1 * 256 * 8` | **2,048 B**，按整 slice 登记，实际输入仍只有 256 个有效元素。这里的 `8` 为 `NCCL_LL128_SHMEM_ELEMS_PER_THREAD`，和初始化公式的 `120` 属于不同计算 |

上表的 **2,048 B** 不会把 LL 或 LL128 的独占槽缩成 2,048 B，槽距仍由 `buffSizes[p]` 决定。这里看到的是当前一次发送的编码长度。GPU 等待就绪的条件仍按下面的图判断。

源码：[Simple 登记长度](../../src/collectives/device/prims_simple.h#L355) · [LL 元素与行长度](../../src/collectives/device/prims_ll.h#L573) · [LL 登记及清理](../../src/collectives/device/prims_ll.h#L294) · [LL128 每 slice 的单位和有效元素](../../src/collectives/device/prims_ll128.h#L961) · [LL128 登记字节](../../src/collectives/device/prims_ll128.h#L1091)

#### 三种协议怎样认出这是第 2 步的新数据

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

#### 在源码里跟踪某一个缓冲时

先记录 `channelId`、`peer`、`connIndex`、`send/recv` 四项，定位 `peers[]` 里恰好一条 Host connector。沿该 transport 的 `connect()` 找到 `conn.buffs[protocol]`，反查 `resources->devMem`、`devHostMem` 或 `connectMap` 对应 bank 的原始分配与注册。最后在 `devPeers[]` 取同一条连接，把运行中的 `step % 8` 代入所在协议的地址公式。`sizesFifo` 回答本片写了多少字节，`offsFifo` 回答共享池里的本片从哪里开始，`tail/head` 回答什么时候能读、什么时候可复用。

本文记录的是对目标分支的静态源码追踪和容量计算。

</details>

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

<details>
<summary>展开四种 Transport 逐项验算、配置变化与注册长度</summary>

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

#### 按同一组输入逐项验算

**已知输入**：x86-64、三个协议容量使用默认值、一个控制结构 4,096 B、不额外计入 GDRCopy 同步区。固定 A→B 一条连接。对于共享池，另假设相关的 `p2pnChannels` 或 `nChannels` 为 8。先算 `三个协议的总量 = 9,633,792 B`，再从各 Transport 的分配语句分别代入。

| 路径与条件 | 从源码代入的算式 | 一次申请量和统计口径 |
| --- | --- | --- |
| P2P Write | 发送端 `ALIGN_SIZE(4,096, 2,097,152)` 为 2,097,152。接收端 `ALIGN_SIZE(4,096+9,633,792, 2,097,152)` 为 10,485,760 | 一条 A→B，双方各申请一次。两块相加是 **12,582,912 B** |
| P2P Read | 发送端 `4,096 + 4,194,304 = 4,198,400`，对齐到 6,291,456。接收端 `4,096 + 524,288 + 4,915,200 = 5,443,584`，也对齐到 6,291,456 | 双方各申请一次，各 **6 MiB** |
| SHM | `shmSendSetup()` 用 `shmSize=4,096`。`shmRecvSetup()` 用 `shmSize=4,096+9,633,792=9,637,888` | 一条 A→B 创建两个共享段，请求长度合计 **9,641,984 B**。打开对端文件和取得设备指针是映射过程 |
| NET 独占、无 GDR | 每端都有两个控制结构，`2*4,096=8,192`。再加本端自己的三个协议 `9,633,792`，写入 host bank 的累计值 | A 和 B 各一份 **9,641,984 B**，两端共 **19,283,968 B**。三种协议各调用一次注册 |
| NET 独占、收发均使用 GDR | A 的 host bank 为 `8,192+524,288=532,480`，device bank 为 `4,915,200+4,194,304=9,109,504`。B 的 host bank 为 `8,192`，device bank 为 `9,633,792` | 双方各一块 Host、各一块显存。此处为同进程 Proxy 的请求量。每端仍对三个协议分别注册 |
| NET 共享，按一个方向、一种内存类型计算池 | `NCCL_SHARED_STEPS=16`、`NCCL_STEPS=8`、`SENDRECV_SLICEFACTOR=4`。每槽 `4,194,304/(8×4)=131,072`；每 channel 的方向池预算 `16×131,072=2,097,152`；8 个 channel 存 `8×2,097,152` | `sharedBuffersInit()` 第一次拿到该池才申请 **16,777,216 B（16 MiB）**。每个方向 connector 另外有本地 **8,192 B** 控制区。以后另一 connector 使用同一个池时，池容量无需再次计入 |
| CollNet，仅一种内存类型 | 一个 slot `4,194,304/8=524,288`。一个半区有 8 个 slot，每个 slot 有 8 个 channel 的位置，所以 `8×8×524,288 = 33,554,432`。两个半区相加 `2×33,554,432` | `sharedBuffersInit()` 为本 Proxy communicator 的这一内存类型申请 **67,108,864 B（64 MiB）**。每方向 connector 再有本地 **8,192 B** 控制区。收发选用两种内存时会分别按完整公式建池 |

最后再验算 **注册接口的参数**。比如 NET 无 GDR 独占接收端，Simple 在 host bank 内的起点为 `5,439,488 B`， `ncclNetRegMr()` 对这个起点传入 `4,194,304 B` 的覆盖长度，输出 `mhandles[SIMPLE]`。假设使用默认 4 KiB 系统页、该 host bank 基址页对齐，则起点也页对齐，内置 IB 注册这段地址覆盖 **1,024 页**。若基址、协议长度或页大小有变化，看 `ncclIbRegMr()` 怎样对齐起点并重新算页数。后续 GPU A 实际发本例的 Simple 片时，数据请求长 **1,024 B**，用的是覆盖它的既有注册句柄。共享 NET 以整个池作为注册长度，底层 IB 缓存是否复用同一 MR 还要看页起点和页数。

源码：[P2P 大小对齐](../../src/transport/p2p.cc#L552) · [SHM 接收长度](../../src/transport/shm.cc#L285) · [NET 发送 map 与注册](../../src/transport/net.cc#L1673) · [NET 接收 map 与注册](../../src/transport/net.cc#L1967) · [NET 共享池公式](../../src/transport/net.cc#L1102) · [共享槽公式](../../src/transport/net.cc#L1184) · [Send/Recv 的 slice factor](../../src/include/collectives.h#L279) · [CollNet 共享池公式](../../src/transport/coll_net.cc#L1097) · [IB 注册页范围](../../src/transport/net_ib.cc#L2616)

#### 逐片地址计算中几个相似变量

| 变量 | 单位和作用 | 查看谁为它赋值 |
| --- | --- | --- |
| `info->count` 或 `work->count` | 公开集合操作记录的元素数。原语本轮的 `nelem` 是从工作范围里分出的实际元素数 | `computeColl()` 向工作描述写 `count`，设备算法再计算当前片；[第 14 章](14_Host代理_GPU数据传输与分片.md)有不同算法的例子 |
| `nelem/nelts`、`sliceSize` | Simple 当前调用的元素数、当前 wait 的元素数以及当前片元素数。尾片会再按剩余元素缩短 | `genericOp()` 计算 `sliceSize`，将它交给 `waitPeer(..., nelts)` |
| `stepSize/StepPerSlice/SlicePerChunk` | 本例设备 Simple 的 `stepSize` 为相邻槽间的**元素差**，后两个是原语模板的步数和片数 | 原语构造时从 device communicator 算 `stepSize`；调用处的 `ProtoSimple<...>` 描述每个 chunk 的片数和每片推进步数 |
| `dstIx/srcIx/remoteIx/offset` | 原语访问用户张量或用户直达缓冲所用的元素偏移。运算基址可为输入、输出或直达缓冲 | `genericOp()` 根据原语类型填本地源/目标。进入 `waitPeer()` 的 `remoteIx` 参与直达地址计算。普通中转槽按连接进度选择 |
| `connStepPtr/connStepCache/flags` | 指向等待或发布的同步字段、缓存最近一次读值、编码该线程的角色与地址模式 | `loadRecvConn()/loadSendConn()` 把 `head` 或 `tail` 绑定给对应线程，`waitPeer/postPeer` 据此检查或更新进度 |
| `ncclShmem.groups[group].srcs[]/dsts[]` | block 内共享的片级源/目标指针表 | 角色线程由工作项和 `waitPeer()` 填地址，`subBarrier()` 后 worker 线程用它调用 `ReduceOrCopyMulti()` |
| `buffSlot/sharedBuffSlot/globalSlot` | 普通 NET 的 `buffSlot` 是每连接 8 项 FIFO 的位置；`sharedBuffSlot` 是当前进度窗口中的逻辑位置；`globalSlot` 是共享池中跨 channel 的槽索引 | `recvProxyProgress()/sendProxyProgress()` 算前两项，`sharedBuffersGet()` 用 channel 与池内槽号得到 `globalSlot`，乘 `slotSize` 后才变成字节偏移 |
| `gdcSync/gdcFlush/useGdr` | 同步字段的 CPU 视图、可选的可见性读地址、协议数据是否能走 NIC 访问显存 | Proxy connect 填前两项，Host setup 的拓扑 GDR 判断决定后一项。这三者分别用于进度、可见性处理和数据区选址 |

源码：[Simple 片大小、地址和同步](../../src/collectives/device/prims_simple.h#L556) · [Simple 线程角色](../../src/collectives/device/prims_simple.h#L1245) · [Simple 加载接收连接](../../src/collectives/device/prims_simple.h#L1000) · [block 指针表](../../src/collectives/device/common.h#L319)

#### 改变配置之后的例子

例如在 x86-64 上设 `NCCL_BUFFSIZE=2097152`，把 Simple 区从 4 MiB 改成 2 MiB。槽距变成 `2,097,152 / 8 = 262,144 B`。P2P Write 的 B 端对齐前为 `4,096 + 524,288 + 4,915,200 + 2,097,152 = 7,540,736 B`，向上对齐到 **8 MiB**，A 仍为 **2 MiB**。如果用户数据范围仍是 256 个 float，这片仍然只传 **1,024 B**。默认的 12 MiB 是特定配置下对两个分配请求的求和。

再看 CPU 架构的影响。若 `cpuArch == NCCL_TOPO_CPU_ARCH_ARM` 且未覆盖任何协议容量，Simple 为 1,048,576 B、每个槽为 131,072 B。LL 和 LL128 默认值照旧。B 的对齐前容量为 `4,096 + 524,288 + 4,915,200 + 1,048,576 = 6,492,160 B`。这个值刚超过 6 MiB，B 请求 **8 MiB**。A 请求 **2 MiB**，单方向合计 **10 MiB**。这里恰好也出现 `6,492,160`，它在 ARM 算例中是**整块对齐前容量**，在前面的 x86-64 算例中是**槽 2 内本片的地址偏移**。

</details>
