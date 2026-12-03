---
title: V4L2 USERPTR 精读：应用自己的内存怎样交给驱动
published: 2026-12-07
description: '精读 txp《V4L2 源码解析》第十二篇：USERPTR 的地址+容量语义、为何仍要 REQBUFS、pin_user_pages 与三种后端（vmalloc/dma-sg/dma-contig）、DQBUF 与 STREAMOFF 为何都不解除关联、地址复用陷阱与正确的退出顺序。'
image: 'https://www.dmoe.cc/random.php?p=8eb6d800'
tags: [V4L2, VB2, USERPTR, linux, 驱动, 内存]
category: '视频采集'
draft: false
lang: 'zh-CN'
---

视频采集分类的 txp 系列第七篇（系列第十二篇）。前面几篇讲的都是 VB2 的缓冲管理，这篇钻到最容易被想当然的地方：**MMAP 是驱动分配、应用映射，USERPTR 反过来——应用自己准备内存，交给驱动直接写入**。观点归原作者，原文见文末。

## 一、USERPTR 递交的是「地址 + 容量」

应用提交的是一块自己已经准备好的可写内存（地址 A、容量 L，容量取自协商格式的 `sizeimage` 或多平面的 `plane_fmt[p].sizeimage`）。

关键区别在两种 mmap：

| | 怎么映射 | 用途 |
| --- | --- | --- |
| MMAP 模式 | 视频 fd + QUERYBUF 返回的偏移，调 `vb2_fop_mmap()` | 驱动分配的存储映射进进程 |
| USERPTR | 自己调 `mmap`（`PROT_READ/WRITE` + `MAP_PRIVATE/ANONYMOUS`） | **进程自己创建的普通匿名存储** |

所以 USERPTR 主线不需要再对视频节点做 QUERYBUF + mmap 来拿像素地址——地址本来就是自己的。提交成功后应用仍**拥有**这块内存，但本轮采集期间**数据访问权已交给框架和驱动**，不能边让它写边释放或重建映射。

## 二、有了内存，为什么还要 REQBUFS

因为框架不知道「哪个槽位在排队、处于什么状态、完成结果该回给谁」。仍要 `VIDIOC_REQBUFS`（`memory = V4L2_MEMORY_USERPTR`, `count = N`）建立 `q->bufs[]` 中的缓冲区管理对象。

但有一个关键差别：**`__vb2_queue_alloc()` 只在 MMAP 分支才调用 `mem_ops->alloc()`**。USERPTR 不会在这里分配平面存储，也不会此刻为应用指针取页。

槽位与存储不是永久绑定：这一轮槽位 0 关联 A0，下一轮可以是 B0。所以分别记录三样东西——`index`（哪个管理对象）、`userptr`/`length`（本轮关联哪段存储）、`mem_priv`（后端为此建立的私有对象）。

能力判定在 `__verify_userptr_ops()`：要求 `q->io_modes` 含 `VB2_USERPTR`，且 `get_userptr`、`put_userptr` 两个 mem_ops 都存在。**反过来，后端有这两个函数不代表驱动开放了这个模式**——例如 VIMC 只在 `vmalloc` 后端时才把 `VB2_USERPTR` 加进 `io_modes`。

## 三、QBUF 该填什么

```c
/* 单平面 */
b.m.userptr = (unsigned long)(uintptr_t)addr;   /* 进程虚拟地址 */
b.length    = capacity;                          /* 字节容量 */
```

三个「不是」：不是 `&addr`、不是物理地址、不是 DMA 地址；`length` 也不是 `sizeof(addr)` 或缓冲区个数。

多平面时语义会变：外层 `b.length` 数的是**描述项个数**，每个 `planes[p].m.userptr` / `planes[p].length` 才是各平面的地址与容量。

还有方向差异：CAPTURE 由采集路径填数据，提交时不需要用 `bytesused` 声明已有帧；**OUTPUT 才要准备实际数据并填有效长度**——别把采集示例照搬到编码器输入。

状态约束是硬性的：对已 ACTIVE 的缓冲区再 QBUF 不会产生新采集任务；`vb->prepared` 置位后准备路径会复用结果。**换地址必须发生在允许重新准备的阶段**（如正常 DQBUF 之后），不能把已准备对象当成可随意修改的表单。

## 四、两条调用链在哪汇合

```text
QBUF:          vb2_ioctl_qbuf → vb2_qbuf
PREPARE_BUF:   vb2_ioctl_prepare_buf → vb2_prepare_buf
                    ↓
        vb2_queue_or_prepare_buf()   ← 共享检查
                    ↓
   vb2_core_qbuf() / vb2_core_prepare_buf()
                    ↓
            __buf_prepare()
                    ↓
         __prepare_userptr()
```

差别只有一步：**QBUF 准备完继续排队，PREPARE_BUF 只做准备、不入队**。

数据在三处结构里流转（V4L2 适配层的 `planes[]` → 局部候选数组 → `vb->planes[]` 暂留旧关联用于比较和清理），但**三处都不是像素复制**。`__buf_prepare()` 调内存模式函数前把状态暂设 `PREPARING`，成功后置 `prepared = 1` 并恢复原状态。只有真正进到后端 `get_userptr`，才会去取页、建访问关系。

## 五、__prepare_userptr：比较复用与最低容量

```c
reacquired = (vb->planes[0].mem_priv == NULL);   /* 是否需要驱动级初始化 */

/* 逐平面比较：地址相同 + 长度相同 → 跳过 get_userptr */
if (vb->planes[p].m.userptr != 0 &&
    vb->planes[p].m.userptr == planes[p].m.userptr &&
    vb->planes[p].length   == planes[p].length)
        continue;
```

**复用判断只比地址数值和长度，不会重新读页表确认背后是不是同一分配对象**——后面第 10 节会看到这带来的坑。

未复用时先查最低容量：`planes[p].length < vb->planes[p].min_length` 直接 `-EINVAL`。这是基本要求，后端还会做地址、取页、映射检查，但**不能替代它**。

换关联时**先清旧**：平面已有 `mem_priv` 时可能先调驱动 `buf_cleanup()`，再 `put_userptr()`，然后清空旧字段。注意这**不是事务**——旧关联退出后新关联失败，框架不会重建原来的后端对象。

取页调用 `get_userptr(vb, alloc_devs[plane] ?: q->dev, userptr, length)`，设备参数决定 DMA 访问约束与映射环境；返回值是**后端私有对象**存进 `mem_priv`，不是换了类型的应用地址。全部平面成功后，才把候选数组整体写回 `vb->planes[]`，再按 `reacquired` 调 `buf_init()` 与 `buf_prepare()`——**所以 `buf_init` 可能随外部存储更换再次发生，不是只调一次**。

## 六、为什么记住一个指针不够

应用地址只是虚拟区间，底层是物理页；**普通 DMA 设备不会替进程走缺页流程**，所以后端必须把页取到并保持 pin。

三个概念各管一件事：

| 概念 | 说明 |
| --- | --- |
| resident | 页当前在 RAM 里（不是纯未驻留数据） |
| pin | 内核为外部访问建立**长期持有**关系 |
| DMA map | 才决定**设备能否访问** |

应用自己 mlock 过内存，**不能替代**后端 pin 与设备映射——`get_userptr` 照样执行。pin 也不等于建立 DMA 地址（之后还要建 SG 表、调 DMA API），不锁住应用所有读写，更不会把应用后续的映射变化同步到旧后端对象。

规模感：4 块 921600 字节存储、页 4096、地址页对齐时，每块 225 页、共 900 个页的 pin 关系——**这是给已有页建立持有，不是复制出 900 个新页**。

页边界算法：`A = 0x1F00`、`L = 5000` 时，首页偏移 = `A mod 4096 = 3840`，覆盖页数 = `ceil((3840+5000)/4096) = 3`，最后一页只用 648 字节。**内核映射或 SG 描述必须保留首页偏移**，否则访问会从错误位置开始。

## 七、取页：vb2_create_framevec 与 pin_user_pages_fast

```text
first = start >> PAGE_SHIFT
last  = (start + length - 1) >> PAGE_SHIFT
nr    = last - first + 1
```

这些是**虚拟页号**，不是物理页号；`frame_vector_create(nr)` 只分配页信息容器，不分配图像页。随后 `get_vaddr_frames(start & PAGE_MASK, nr, vec)` **只接受完整页集合**：`ret != nr` 就 `put_vaddr_frames()` 再销毁容器，返回 `-EFAULT`——不会因为前几页可用就继续。

内部核心是 `pin_user_pages_fast(start, nr, FOLL_FORCE | FOLL_WRITE | FOLL_LONGTERM, ...)`：

- `FOLL_WRITE`：请求可写关联（私有映射可能触发写时复制）
- `FOLL_LONGTERM`：遵守长期 pin 限制（某些映射会被拒）
- `FOLL_FORCE`：本实现的取页策略，不是允许任意地址绕过权限

两个别想当然：**`fast` 不等于全路径永不睡眠**（在普通系统调用上下文，后续还有分配、缺页、映射），不能挪进硬中断；**旧注释里的 PFN 回退分支已经不适用**（当前返回值是 `struct page *`），不能因为后端残留 `ioremap` 分支就认为 MMIO 区域可作 USERPTR。

释放配对：`vb2_destroy_framevec()` 先 `put_vaddr_frames()`（有 pin 时走 `unpin_user_pages()`）再销毁向量——**它不会替应用 `free()`，也不撤销应用自己的映射**。

## 八、三种后端：页拿到之后怎么给设备

**vmalloc（CPU 访问）**：`vm_map_ram(frame_vector_pages(vec), n_pages, -1)` 为已有页建立内核 CPU 映射，加回首页偏移。驱动通过 `vb2_plane_vaddr()` 拿这个地址，VIMC 的 `memcpy()` 就写进这些页，应用从自己原地址读到同一份存储——**不是 QBUF 时整帧拷进内核、DQBUF 再拷回**。该后端**不给真实 DMA 设备提供硬件地址**，不能把指针强转成 DMA 地址。`put_userptr` 时撤销映射，方向为 `DMA_FROM_DEVICE`/`BIDIRECTIONAL` 还对页 `set_page_dirty_lock()`（报告页可能被改，不是缓存清理）。

**dma-sg（多段 DMA）**：从页向量取 `pages`/`num_pages`/`offset`/`size`，`sg_alloc_table_from_pages()` 构造 SG 表，再 `dma_map_sgtable(dev, sgt, dir, DMA_ATTR_SKIP_CPU_SYNC)`。注意三点：**首页偏移必须保留**（前面 0x1F00 的例子中首页只有 256 字节有效，从页首交给硬件会读到缓冲区之前）；页数、SG 条目数、DMA 段数**不一定相等**；`SKIP_CPU_SYNC` 不是免除同步责任——它把同步留给 `prepare`（每轮 `dma_sync_sgtable_for_device()`），返回阶段再按标志与方向 finish。**驱动应使用映射后的 DMA 段，不是应用地址/页指针/物理地址。** 另外失败路径被折叠：取页失败、SG 失败、映射失败统一返回 `ERR_PTR(-ENOMEM)`——**看到 ENOMEM 不等于物理内存不足**。

**dma-contig（要求设备地址连续）**：第一道关卡是缓存对齐——`dma_get_cache_alignment()` 后 `!IS_ALIGNED(vaddr | size, dma_align)` **同时检查起始地址与长度**，地址对齐但长度没对齐也会 `-EINVAL`。**这正是普通 malloc 返回的指针常被拒的根源。** 通过后仍走页向量 + SG + `dma_map_sgtable()`，再用 `vb2_dc_get_contiguous_size()` 沿 DMA 段累加，直到遇到地址缺口——它检查的是「从第一段起能否连续覆盖请求长度」，不是 `nents == 1`，也不是物理页号连续（IOMMU 可能拼出连续设备地址，但不保证）。跨度不足返回 `-EFAULT` 并回滚映射。**此分支不会在不连续时自动分配 CMA 再反弹拷贝**——「页能取得」与「设备能访问整段」是两次独立判断。

## 九、每帧交接：DQBUF 和 STREAMOFF 都不拆关联

`get_userptr` 与 `prepare` 的频率完全不同：

- **`get_userptr`**：只在首次提交、或地址/长度变化时执行；同一地址长度再次 QBUF 会复用后端对象
- **`prepare`**：每次 DQBUF 后 `prepared` 被清零，下一轮 QBUF 仍要重新执行 `buf_prepare` 与后端 prepare

同步机制因后端而异：vmalloc 的 mem_ops 没有 prepare/finish（纯 CPU 写路径）；dma-sg / dma-contig 用流式 DMA + `SKIP_CPU_SYNC` 配合 `dma_sync_sgtable_for_device()` 与 finish 成对完成缓存交接。`synced` 只是核心管理 prepare/finish 配对的标志，不代表硬件缓存状态。

**全文最关键的一条结论**：`__vb2_dqbuf()` 只把状态改回 `VB2_BUF_STATE_DEQUEUED` 并调 `init_buffer`，**绝不调用 `put_userptr()`**；`__vb2_queue_cancel()`（STREAMOFF 路径）**同样不解除 USERPTR 关联**。也就是说，**pin 和映射可以跨越多轮 QBUF/DQBUF**。

## 十、地址复用陷阱：同数值 ≠ 同内存

因为复用判断只比数值和长度，下面三种情况都会让两端错位：

1. **munmap 后重建**：DQBUF 后 munmap 地址 A，又在同一数值建新映射 Q，再次提交 A 会命中复用——后端仍持有旧页 P，应用访问的是 Q
2. **free 后被复用**：内存交回分配器、被别的对象拿走，内核仍 pin 着原页，下一帧采集会写进无关数据
3. **fork 与 COW**：破坏「同虚拟地址即同页」的假设

配套程序的做法是采集期间不 fork，并对匿名存储设 `MADV_DONTFORK`——但这只是降低误继承风险，**不能替代 pin/DMA 映射**。

真要换存储，正确顺序是：**停并发提交 → `REQBUFS(0)` 释放队列缓冲区、确认关联退出 → 再 munmap → 建新存储重新配置**。

## 十一、失败清理与一个反直觉的副作用

`__prepare_userptr()` 的统一 `err` 出口会遍历**该缓冲区所有平面**，对每个有 `mem_priv` 的调 `put_userptr` 并清空——所以哪怕 plane 0、1 本次已成功复用，只要 plane 2 失败，三个平面全被拆，**重试时不能假设前两个还保持着本次结果**。

驱动级 `buf_cleanup` 分三种调用点：换关联时条件调用、`buf_prepare` 失败时显式调用、`buf_init` 自身失败则直接进 err 不再补调——**驱动必须自己清理半初始化资源**。后端在返回错误前必须先回滚自己的半成品（unpin、释放 SG、unmap DMA），core 只处理其他平面的成功对象。

**最后一个容易被忽视的点：QBUF/PREPARE_BUF 返回负值不保证零副作用**——输出回写可能发生在内核已准备/排队之后，应用不能一见错误就立刻释放传入的存储。

## 十二、退出顺序：先拆关联，再释放应用存储

正常全池释放路径：`__vb2_queue_free()` → `__vb2_free_mem()` → `__vb2_buf_userptr_put()`，后者逐平面调 `put_userptr` 并把 `mem_priv` 置 NULL——**它只拆内核关联，绝不 `free()` 应用地址**。

DMA 后端的收尾绝不是「一个 unpin」：先确认实际访问结束并完成规定的 finish，再撤销设备映射、释放 SG、适用时标脏页，最后归还 pin。vmalloc 后端则先撤销 `vm_map_ram` 建的内核映射。

```text
STREAMOFF（结束本轮访问、取消未启动的准备）
 → REQBUFS(USERPTR, count=0) 成功
 → munmap 应用自己的匿名存储
 → close fd
```

**三者不能互相替代**：有 dup 或继承 fd 时 `close` 未必触发最终 release；停流失败时也不能靠 munmap 逼硬件停手。

## 十三、排查表与三问定位法

| 现象 | 先查什么 |
| --- | --- |
| MMAP 正常但 USERPTR REQBUFS 失败 | `io_modes`、必需 mem_ops、类型与 owner/fileio，别先怀疑 IOMMU |
| REQBUFS 成功但首个 QBUF 失败 | 地址/长度、平面数组、最低容量、pin 与后端映射——**真正的地址检查在此刻** |
| 起点页对齐但 dma-contig 报 EINVAL | 提交的**长度**是否满足缓存对齐 |
| 固定页成功但 dma-contig 最终失败 | 映射后连续 DMA 前缀是否覆盖请求长度 |
| dma-sg 报 ENOMEM 而内存充足 | 上游错误被折叠，追 pin/SG/map 各返回点 |
| STREAMOFF 后仍观察到页持有 | 本实现取消路径不解除关联，继续查 `REQBUFS(0)` / 队列释放 |
| 地址没变却读不到新结果 | 是否 munmap 重建过同地址，或私有映射变化 |

调试真正有用的记录：槽位索引、平面号、提交地址与长度、`min_length`、是否复用、get/put_userptr 配对、映射后段数与连续跨度。全局 pin 统计只能当辅助。

**三问定位法**（三者任一成立都推不出另外两个）：

1. **地址是否有效** → 由取页与参数检查回答
2. **设备能否访问** → 由后端映射与设备约束回答
3. **何时可再用或释放** → 由交接与生命周期回答

## 写在最后

USERPTR 没有取消 VB2 的池、排队、完成机制，它只改变了像素存储来源，并增加了一段「把应用区间变成执行方可访问存储」的准备。正因为多出这一段，才出现了 pin、后端映射、复用判定、以及那条最容易记错的结论：**正常 DQBUF 只归还本轮数据使用权，STREAMOFF 只取消本轮处理，二者都不会解除后端关联；只有成功的 `REQBUFS(0)` 或队列释放才真正 `put_userptr`**。

和站内几篇连起来看：[《STREAMOFF》](/posts/linux/v4l2-streamoff/)讲"队列怎么退"、[《Media Request》](/posts/linux/media-request/)讲"参数怎么随帧提交"、[《零拷贝》](/posts/rk3588/zero-copy/)讲"跨设备共享怎么不拷贝"，本篇补的是"应用私有的内存怎么交给设备"。四篇合读，缓冲区从哪来、怎么用、怎么还，就都清楚了。

## 参考资料

- 原文：[应用指针怎样变成设备可访问的存储——USERPTR 内存模式 — txp@飞一样的成长（微信公众号）](https://mp.weixin.qq.com/s/wFnNdmtCLx0TxBHVGnzsbw)（《V4L2 源码解析》第十二篇）
- 原文基于 `videobuf2-core.c`、`videobuf2-vmalloc.c`、`videobuf2-dma-sg.c`、`videobuf2-dma-contig.c` 与配套 `userptr_probe.c`
- 站内相关：[《V4L2 STREAMOFF 精读》](/posts/linux/v4l2-streamoff/)、[《V4L2 Media Request 精读》](/posts/linux/media-request/)、[《V4L2 设备组织精读》](/posts/linux/v4l2-device/)、[《Rockchip 零拷贝技术精读》](/posts/rk3588/zero-copy/)、[《图像内存布局精读》](/posts/linux/pixel-layout/)

## V4L2 系列导航

[对象模型](/posts/linux/v4l2-driver-model/) · [文件句柄](/posts/linux/v4l2-fh/) · [STREAMOFF](/posts/linux/v4l2-streamoff/) · [USERPTR](/posts/linux/v4l2-userptr/) · [Media Request](/posts/linux/media-request/) · [设备组织](/posts/linux/v4l2-device/) · [Media Controller](/posts/linux/media-controller/) · [编解码](/posts/linux/v4l2-codec/)
