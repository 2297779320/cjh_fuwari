---
title: 'Linux DMA 地址与缓存精读：分配好内存，为什么不能直接交给设备'
published: 2026-12-02
description: '精读飞一样的成长《DMA 地址与缓存》：分配/映射/启动三件事、三种地址、mask 与 IOMMU 各管哪段、clean 与 invalidate、coherent 与 streaming 的选择、所有权交接与 SG 段数，以及一张可见性/顺序/停止的三角表。'
image: 'https://www.dmoe.cc/random.php?p=5f1e3dad'
tags: [DMA, IOMMU, 缓存一致性, linux, 驱动]
category: '系统编程'
draft: false
lang: 'zh-CN'
---

系统编程第三篇，接[《Linux DMA 驱动框架精读》](/posts/linux/dma-framework/)。上一篇讲的是「一次搬运经过哪些模块」，这一篇往下钻一层：**`kmalloc()` 返回非空指针之后，为什么还不能直接把这块内存交给设备。**

原文给出的答案是把一个动作拆成三个问题：设备能不能寻址到这块存储（地址）、CPU 和设备能不能看见彼此写入的数据（缓存一致性）、这块缓冲区现在归谁用（访问时序）。**分配得到的是存储，映射建立的是访问条件，启动执行的是传输任务**——三件事各有各的失败方式，混成一句「内存分配好了」就会漏检。观点归原作者，原文见文末。

## 一、分配、映射、启动：这是三件事

`dmatest_alloc_test_data()` 分配、`dmatest_func()` 里才 `dma_map_page()`、映射地址再交给 memcpy 任务的 `prep` 接口——源码本身就是分三步走的。四类操作的责任边界：

| 操作 | 负责什么 | 不负责什么 |
| --- | --- | --- |
| `kmalloc()` / 页分配 | 获得并持有内存 | 不给 DMA 地址，不做访问交接 |
| `dma_map_single()` / `map_page()` / `map_sg()` | 建立设备访问条件，做初始同步 | 不替代 DMAEngine 提交启动 |
| `dma_alloc_coherent()` / DMA pool | 一致性分配与 DMA 地址一步到位 | 不提交任务，不消除并发与顺序要求 |
| `dma_async_issue_pending()` 等 | 让任务进入控制器执行流程 | 不修复错误地址、方向或失效缓冲区 |

**看到 `kmalloc` 成功就往下写 prep，等于跳过了中间最容易出错的一层。**

## 二、一块内存的三个地址

CPU 虚拟地址（驱动手里的指针）、CPU 物理地址、DMA 地址（`dma_addr_t`，设备在自己的访问路径上使用的地址）是三个视角：

| 地址 | 谁使用 | 怎么来 | 能不能互转 |
| --- | --- | --- | --- |
| CPU 虚拟地址 | CPU 解引用 | `kmalloc` / `vmalloc` / `ioremap` | 只能经 `virt_to_phys` 到物理，且仅对直接映射区有效 |
| CPU 物理地址 | MMU 页表 | 页表遍历、`virt_to_phys` | 不能被设备直接使用 |
| DMA 地址 | 设备 / DMA 控制器 | `dma_map_*` 或 `dma_alloc_coherent` 的输出 | 不能强转回指针解引用 |

最典型的误解是「DMA 地址就是物理地址」。简单平台上两者可能相等，但**只要经过 IOMMU、总线窗口或地址桥，就不等了**：4 GiB 以上的 RAM（原文假设 `0x1_20000000`）对 32 位设备不可达，经 IOMMU 可能映射成 `0x24000000`——这只说明「转换有可能解决可达性」，不保证一定成功。`virt_to_phys()` 也救不了场：它不建 IOMMU 映射、不处理 DMA mask、不管总线偏移、不做缓存同步，更不会给你 bounce buffer。

另一半是「这个 DMA 地址属于哪台设备」。`struct device *dev` 决定 mask、映射实现和 IOMMU 关系，所以 `dmatest_func()` 要先 `dmaengine_get_dma_device(chan)` 拿到映射设备。DW AXI DMAC 里 `dma_pool_create()` 的第一个参数 `chan2dev(chan)` 只是池名，第二个参数 `chan->chip->dev` 才是分配设备——**这两个位置填反了，代码照样编译、照样跑，只是映射挂到了错误的设备上**。顺带一句，`ioremap()` 拿到的 `void __iomem *` 是 MMIO 不是普通 RAM，不能塞进 DMA 地址字段。

## 三、mask、IOMMU 与 bounce buffer 各管哪一段

`DMA_BIT_MASK(32)` 表示低 32 位可用（上限 `0xffffffff`），**不是传输位宽，也不是 burst 大小**。`dma_set_mask_and_coherent(chip->dev, DMA_BIT_MASK(64))` 一次设好 streaming 与 coherent 两种约束，它声明的是「这个驱动能寻址到哪」，不是「内核必须给我 64 位地址」。返回错误时得处理 DMA 不可用的后果，不能当无事发生。

IOMMU 常被当成「开了就不用管缓存」的理由，这是两件事：**IOMMU 解决设备地址转换与访问控制，「能找到正确物理页」不等于「缓存里的旧副本已经处理干净」。**

bounce buffer（SWIOTLB）则说明另一件事：设备确实访问不到时，DMA 层会用中转缓冲区加软件复制。所以 **map / sync / unmap 并不等价于「改个地址」或「插一条 cache 指令」，映射不是严格的零拷贝保证**。驱动写的是意图，底层怎么实现由平台决定。

## 四、地址对了，为什么还读到旧数据

非一致性路径下有两个方向的经典错误：发送方向 CPU 写了新值 B 停在脏缓存行里，设备读到的还是旧值 A；接收方向设备已写入 B，CPU 却命中旧缓存行读到 A。**更隐蔽的是第三种**：CPU 手里握着旧脏行，设备写完之后脏行才被换出，直接把设备刚写的数据覆盖掉——所以接收路径在「交给设备之前」同样需要处理，不能只在读之前刷一次。

「刷缓存」这个说法太笼统，实际要区分 clean 和 invalidate：clean 把脏行推进到一致性点（不一定要删副本），invalidate 让副本失效。真实动作往往是组合，还取决于体系结构、缓存层级和对齐。**优先级永远是先调 DMA API**——手插架构专用 cache 指令会绕过 IOMMU 与 bounce buffer 的同步路径，在你换平台时才炸。

即便硬件本身有一致性，也要按 API 规则写：一致性能力属于具体设备路径与平台描述，**不能按 CPU 型号推断**；streaming 不代表硬件一定非一致，coherent 也不代表固定的 cache 属性，它们首先是 API 给驱动的两种访问约定。

最后是缓存行粒度。假设 64 字节一行，CPU 频繁改的状态字段和 DMA 接收区落在同一行时，一次写回或失效会影响整行。**接收区要有独立存储，起点、终点以及相邻字段都满足对齐约束**——只对齐起点是不够的。顺便提醒，DW AXI DMAC 要求 LLI 64 字节对齐是硬件规定，**不能反过来推断目标 CPU 的缓存行大小**。

## 五、coherent 与 streaming：按访问方式选

原文用 DW AXI DMAC 的三层对象说明这件事：`kzalloc()` 的 `struct axi_dma_desc`、`kcalloc()` 的 `hw_desc` 数组是 CPU 自己管理的对象；硬件链表项 LLI 则从 DMA pool 取，因为量大、同规格、有对齐要求。`dma_pool_create(..., 64, 0)` 里 64 是对齐，0 表示无额外边界限制，**不是「传输长度为零」**；释放时 CPU 指针和 DMA 地址要成对传给 `dma_pool_free()`。

这里有个极易混的命名：`axi_dma_hw_desc` 里 `lli` 是 CPU 指针，`llp` 保存的是**这个 LLI 自己的 DMA 地址**；而 `lli->llp` 是硬件格式字段，存的是**下一项 LLI 的地址**。同名成员，不同层次。`axi_desc_get()` 里那个叫 `phys` 的局部变量，类型其实是 `dma_addr_t`——名字骗人，语义要按 API 读。

选择标准是访问模式，不是大小：

- **coherent**（`dma_alloc_coherent`）返回 CPU 指针 + DMA 地址，正常共享访问无需 streaming sync，适合控制数据
- **streaming** 是先有普通内存再 `dma_map_*`，允许分阶段交接，适合有效载荷

「小内存必须 coherent、大内存必须 streaming」是伪规则——音频循环缓冲、图像 VB2/DMA-BUF 各有各的框架选择。还有一条纪律：**框架已经管了缓冲区，就不要再叠一层自建映射。**

## 六、所有权怎么交接

所有权说的是访问阶段，不是引用计数：CPU 所有时设备不能还在访问，设备所有时 CPU 不能随便读写——**即使指针有效、读也不报错**。DMA API 不加锁，交接靠硬件完成状态、队列状态和并发关系来保证。

两组「方向」不能混用：DMA Mapping 的 `DMA_TO_DEVICE` / `DMA_FROM_DEVICE` 描述内存相对设备如何被访问；DMAEngine 的 `DMA_MEM_TO_DEV` / `DMA_DEV_TO_MEM` 描述整笔任务的端点关系。`DMA_BIDIRECTIONAL` 是双向语义，**不是「拿不准就用它」的安全牌**。

单次传输的完整节奏：`kmalloc()` → `dma_map_single(dev, ..., DMA_FROM_DEVICE)` → 用 `dma_mapping_error()` 检查 → 把 `rx_dma` 交出去 → 确认设备停止后 `dma_unmap_single()` → 再 `kfree()`。map/unmap 本身已承担交接，中间 CPU 没碰数据就不需要额外 sync。三个返回值规则要记牢：普通分配查 NULL，`dma_map_single/page` 用 `dma_mapping_error()`，`dma_map_sg()` 失败返回 0；**DMA 地址等于 0 不能被通用代码直接判为失败**。

持续复用时是「映射一次、多轮交接」：每轮确认 DMA 结束后 `dma_sync_single_for_cpu()` → CPU 只读 → `dma_sync_single_for_device()` → 才允许提交下一轮。纯接收路径里 for_device 可能没有实际工作，但**不能推广成「某些方向可以省」**。sync 不销毁映射也不释放内存，最后仍要配对的 unmap。

cyclic DMA 的周期回调只表示某个 period 到了，**不代表整块 buffer 已经停止被设备访问**，不能因此把整块当 CPU 独占；部分范围同步同样要满足缓存行对齐，否则会破坏设备正在写的邻接数据。

收尾要同时确认三件事，它们由不同机制保证，谁也替代不了谁：

| 问题 | 靠什么保证 | 靠不住的做法 |
| --- | --- | --- |
| 数据是否可见 | coherent 约定，或正确的 map/sync/unmap | 加锁、`volatile`、收到中断 |
| 描述符与状态顺序 | 内存屏障、MMIO 语义、硬件协议 | 「内存是 coherent 的」 |
| 设备与回调是否停止访问 | 完成状态，或成功的终止同步 | sync / unmap / 等超时 |

`dma_sync_single_for_cpu()` 不是「等 DMA 完成再唤醒 CPU」，`dma_unmap_single()` 也不等硬件搬完，`struct completion` 更替代不了缓存与映射管理。描述符先填地址长度、最后置有效位，即便在一致性内存里 CPU 和编译器仍可能重排，所以需要 `dma_wmb()` / `dma_rmb()`——**这两个是一致性内存的顺序约束，不是缓存清理接口**。

## 七、单缓冲区与 SG：连续性属于哪个地址空间

`dma_map_single()` 适用于 `kmalloc()` 这类单区间内存；`vmalloc()` 虚拟连续但物理可能不连续，不能整段传；栈数组不要拿来做通用 DMA 缓冲。`dma_map_page()` 用 page + 偏移 + 长度描述，**不会自动把不连续的页变连续**；真分散就用 scatterlist + `dma_map_sg()`。三种连续性——CPU 虚拟、CPU 物理、DMA 地址——互不蕴含。

SG 映射后段数可能少于输入条目（相邻条目会被合并）。原文的教学例子：4 个 4 KiB 条目映射成 12 KiB + 4 KiB 两段，再受 8 KiB 块上限拆成 3 项 LLI。**客户端必须分开保存两个数**：`dma_map_sg()` 返回的 `mapped_nents` 用于 prep，而 unmap 和 sync 用原始条目数 `orig_nents`。`dw_axi_dma_chan_prep_slave_sg()` 读的是 `sg_dma_address()` / `sg_dma_len()`，不是原始页的物理地址；映射段数和硬件描述符数也不必相等。

对称表本身好背，难的是对称之外的条件：

- coherent ↔ free、pool create ↔ destroy、pool alloc ↔ free
- `map_single` / `map_page` / `map_sg` ↔ 对应的 unmap（要存设备、原地址、长度、方向或原始条目数）
- sync for_cpu ↔ for_device（不分配、不释放）

**对称只是生命周期配对，中间必须插上正确的交接与完成条件；unmap 必须对着原始映射，不能照搬 sync 的部分范围规则。**

## 八、排查清单与小练习

四个高频现象，方向先摆对：**有完成通知却读到旧数据**，先确认这条完成对应的是不是本次 buffer（而不是上一个 cookie、另一个 period 或错误分支），再查 CPU 读取时机与映射的设备、方向、范围；**头尾少量字节异常**，把映射范围、传输范围、缓存行范围三条线画出来，多半是越界或尾部共享了一行；**开 IOMMU 之后才 fault**，追一下写进硬件的地址是否来自目标设备的映射、是否已经 unmap、是否越界；**没 fault 也不等于没有竞争**。

调试建议：每个缓冲区记一张表——CPU 指针与 DMA 地址、映射设备/方向/原始长度、当前 cookie 与 period、当前访问阶段、已映射/已提交/已停止三个标志。打印 `dma_addr_t` 用 `%pad` 并传变量地址，别拿 `%x` 猜宽度。

最后是原文那道题。这段代码在 x86 上跑得好好的，换块板子就崩：

```c
static int rx_thread(void *arg)
{
	char rx[1024];
	dma_addr_t dma = virt_to_phys(rx);
	issue_rx(dev, dma, 1024);
	msleep(50);          /* 超时 = 应该搬完了吧 */
	parse_audio(rx);
	return 0;
}
```

四处都错：栈内存不适合通用 DMA 缓冲且生命周期可能先结束；`virt_to_phys()` 不建立任何设备映射；接收方向没有做访问交接；超时只证明软件等够了，**不证明设备已经停止访问**。修正要重建整个周期——分配、确定 DMA 设备、检查映射、提交启动、确认完成或可靠终止、sync/unmap、最后才读或复用。

## 写在最后

这篇真正给的是两个动作：**先给每个地址标明它属于哪个空间，再给每次访问标明它处在哪个所有权阶段。** 做完这两步，`alloc` / `map` / `sync` / `unmap` / `free` 就不再是一串要背的函数名，而是同一块缓冲区传输周期里的不同环节。这和站内[《零拷贝精读》](/posts/rk3588/zero-copy/)讲的「零拷贝的本质是所有权轮转」、[《rk_libs 设计解析》](/posts/rk3588/rk-libs/)讲的「依赖方向只允许向下」是同一种读法：**先把边界定清楚，再谈数据怎么走。**

异常路径还得单独强调一次：超时分支直接 `dmaengine_unmap_put()` 再 free 不是可抄的模板，`dmaengine_terminate_async()` 之后必须 `dmaengine_synchronize()`，`dmaengine_terminate_sync()` 则要在可睡眠且非完成回调的上下文里调。终止不可靠时应该走隔离路径保留存储，**而不是赌硬件已经停了**。

## 参考资料

- 原文：[DMA 地址与缓存：为什么分配好内存，还不能直接交给设备？ — 飞一样的成长（微信公众号）](https://mp.weixin.qq.com/s/nPMed-qifAdllYTd76w_5g)
- 原文以 DW AXI DMAC、dmatest 与 `dmaengine.c` 源码为线索；文中地址、缓存行大小、SG 拆分数字均为教学假设
- 站内相关：[《Linux DMA 驱动框架精读》](/posts/linux/dma-framework/)、[《Rockchip 零拷贝技术精读》](/posts/rk3588/zero-copy/)、[《rk_libs 设计解析》](/posts/rk3588/rk-libs/)
