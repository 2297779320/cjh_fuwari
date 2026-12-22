---
title: '从 Linux 思维切到 RTOS：RT-Thread 的三个硬约束与一套产品落地法'
published: 2026-12-22
description: '给有 C/Linux 经验的工程师：为什么没有 MMU 隔离、为什么确定性抢占靠阻塞点、为什么栈/内存池/关中断时间都要实测；附任务划分表、调试清单与动手实验。'
image: 'https://t.alcy.cc/fj'
tags: [RT-Thread, RTOS, 嵌入式, 从Linux转RTOS]
category: '嵌入式开发'
draft: false
lang: 'zh-CN'
---

素材来自一份给 C 工程师讲的 RT-Thread 六课笔记，对照 `rt-thread` 仓库真实源码整理。读者画像是：写过 C、在 RK3588 上做过 Linux 应用与多媒体链路，现在做自己的产品——**RK3588 跑 Linux，独立 MCU 跑 RTOS**，RTOS 新手。

所以这篇不写「什么是线程」这种零基础内容，只写**从 Linux 思维切过来会踩的坑**。

## 一、你熟悉的抽象，在这里不成立

Linux 给你的直觉是：进程有独立地址空间，写坏了顶多崩自己；调度是公平的，时间片到了就换；内存不够可以 swap；`printf` 随便打。

RT-Thread 把这四条全拿掉了：

| Linux 直觉 | MCU 上的现实 |
| --- | --- |
| 进程隔离，崩一个不影响别人 | **没有 MMU**，所有线程共用一个地址空间，踩内存就是全系统跑飞 |
| 调度追求公平与吞吐 | **确定性抢占**：数值越小优先级越高，高优先级 READY 就立刻换下当前线程 |
| malloc 随便用 | 堆有碎片，内存池定长 O(1)，栈要自己算 |
| 阻塞就阻塞，有内核兜底 | 必须有阻塞点，否则同优先级和低优先级线程**永久饿死** |

对象模型倒是很眼熟：`rt_thread_t` 就是 `struct rt_thread *`（`include/rtdef.h`），等价于你熟悉的 `RKDecoderLinkHandle`；`parent` 是内核对象「基类」，线程、信号量、队列都带头；`error` 字段就是每个 API 返回的 `E_StateCode`。

**先把「隔离」这个假设扔掉，后面所有设计才讲得通。**

## 二、硬约束一：没有 MMU 隔离

Linux 上越界写通常 SIGSEGV，进程被杀掉，系统还活着。MCU 上越界写落到别的线程的栈、全局变量、甚至内核对象上，**没有任何报错**，表现是随机跑飞、HardFault、数据莫名其妙错乱。

最典型的是栈溢出。RTOS 里每条线程自带独立栈，创建时指定的 `512`、`1024` 是**字节**，不是字。调用层级深一层、局部变量多一个数组，就可能踩穿。

两个手段必须开：

- `RT_USING_OVERFLOW_CHECK`：内核每次调度检查栈顶 magic word
- 创建时把栈全填 `0xA5`，跑一段看被改写多少；`list_thread` 看栈使用率

经验值：**先给估算值的 2~3 倍，跑起来实测再调小。** 别在没测过栈的情况下把栈设成 128 字节——那不是省内存，是给现场埋雷。

## 三、硬约束二：确定性抢占，靠阻塞点让出 CPU

`rt_thread_create` 出来是 INIT，`rt_thread_startup` 才进 READY；等延时、等信号量、等互斥量拿不到资源就进 SUSPEND；资源就绪或超时回 READY。`list_thread` 看到的 `stat` 列就是这个状态机（`include/rtdef.h`）。

调度三规则：

1. **优先级抢占**：数值越小越高，0 最高
2. **同优先级时间片轮转**：按 tick 分片，`remaining_tick` 用完换人
3. **必须有阻塞点**：`while (1) { 干活; }` 不调任何阻塞 API，同优先级和低优先级线程永远饿死，只有中断能插进来

最小线程骨架（注意 `rt_thread_mdelay(500)` 这个阻塞点）：

```c
static void TaskHeartbeat(void *ptParam)
{
	UINT32	uiCnt = 0;

	(void)ptParam;
	while (1)
	{
		dbprintf("heartbeat %u\n", uiCnt++);
		rt_thread_mdelay(500);
	}
}

E_StateCode TaskHeartbeatCreate(void)
{
	rt_thread_t	hThread = RT_NULL;

	hThread = rt_thread_create("heart", TaskHeartbeat, RT_NULL, 512, 10, 5);
	if (RT_NULL == hThread)
	{
		return STATE_CODE_ALLOCATION_FAILURE;
	}
	rt_thread_startup(hThread);
	return STATE_CODE_NO_ERROR;
}
```

参数依次是：名字、入口、参数、栈大小（字节）、优先级、时间片（tick）。

**时间不是连续的。** `rt_tick_increase()` 在每个硬件定时器中断里给全局 `rt_tick` 加 1（`src/clock.c`），频率由 `RT_TICK_PER_SECOND` 决定，常见 100~1000 Hz，类似 Linux 的 `jiffies`。线程只能在 tick 边界唤醒——`RT_TICK_PER_SECOND=100`（10 ms/tick）时，`mdelay(1)` 实际睡 1~10 ms。要严格时序，调高 tick 频率或用硬件定时器中断。

注意 `mdelay` 和 `delay` 的单位不同：前者是 ms，后者是 tick。软定时器 `rt_timer_create()` 的回调跑在 **timer 线程上下文**，不是 ISR；回调里可以阻塞，但所有定时器共用一个线程，别在里头干重活。

还有一个永远存在的最低优先级 idle 线程，负责回收退出线程的资源。

## 四、硬约束三：资源有价，栈、内存池、关中断时间都要实测

三种内存策略，不是「哪个更好」而是「各管一段」：

| 方式 | 特点 | 用法 |
| --- | --- | --- |
| 全局数组 / 静态变量 | 零风险、零碎片 | 固定缓冲、单实例对象 |
| 内存池 `rt_mp` | 定长块、O(1)、无碎片 | 通信大块数据首选 |
| 动态堆 `rt_malloc` | 灵活但有碎片 | 不频繁、生命周期长的分配 |

大块数据别直接塞消息队列：2 KB 数据塞深度 8 的队列要 16 KB RAM，且每次拷贝 2 KB。正确做法是**内存池预分配 + 邮箱传指针**：

```c
static rt_mempool_t  g_hDataPool = RT_NULL;
static rt_mailbox_t  g_hDataMbox = RT_NULL;

static void TaskSensor(void *ptParam)
{
	UINT8	*pucBuf = RT_NULL;

	(void)ptParam;
	while (1)
	{
		pucBuf = (UINT8 *)rt_mp_alloc(g_hDataPool, RT_WAITING_FOREVER);
		if (RT_NULL != pucBuf)
		{
			RkSensorRead(pucBuf);
			rt_mb_send(g_hDataMbox, (rt_uint32_t)pucBuf);
		}
		rt_thread_mdelay(10);
	}
}

static void TaskUpload(void *ptParam)
{
	UINT8	*pucBuf = RT_NULL;

	(void)ptParam;
	while (1)
	{
		if (RT_EOK == rt_mb_recv(g_hDataMbox, (rt_uint32_t *)&pucBuf, RT_WAITING_FOREVER))
		{
			RkUploadTo3588(pucBuf);
			rt_mp_free(pucBuf);
			pucBuf = RT_NULL;
		}
	}
}
```

这里引出一个 Linux 里不太敏感的问题：**所有权**。谁 alloc，谁负责最终 free；接收方处理完不还，池子几次就耗尽。RTOS 里内存泄漏通常不崩，是**静默停摆**——采集线程永久挂起，系统还活着但没数据。

另外，**ISR 里不能 `rt_mp_alloc`**：池空时会阻塞，而且它不是 ISR-safe API（O(1) 不代表可重入安全）。

关中断时间同样是有价的：

```c
rt_base_t level;

level = rt_hw_interrupt_disable();
/* 这里只放几条改全局变量的指令 */
rt_hw_interrupt_enable(level);
```

铁律：越短越好，**绝不在临界区做 SPI 传输或等任何东西**。关中断过久会丢 tick，系统时间变慢。

而且有两种「关」容易混：

| API | 做了什么 | 什么时候用 |
| --- | --- | --- |
| `rt_hw_interrupt_disable()` / `enable()` | 写 BASEPRI，真关中断，连 tick 都停 | 极短临界区（几微秒） |
| `rt_enter_critical()` / `exit_critical()` | 只锁调度器，中断照常进 | 稍长临界区，不影响中断响应 |

**临界区里调 `rt_thread_mdelay()` 会怎样？** 调度被锁，切不走 → 延时立即返回、失效；线程状态却已置 SUSPEND，退出临界区解锁后可能被直接切走，表现为「突然卡死」。禁止。

## 五、中断短、线程长：把链路搭起来

你的拓扑是 RK3588（Linux）通过 UART/SPI 连 MCU。MCU 侧的正确分工是：

```
协议接收线程  ← 消息队列(cmd_mq) ← 采集/控制线程
      ↓                                   ↑
协议发送线程  ← 消息队列(ack_mq) ← LED/状态线程
```

UART 接收中断里只组帧 + `rt_mq_send` 投递，解析交给线程。消息队列分发骨架：

```c
static rt_mq_t s_hCmdMq = RT_NULL;

static void TaskCmdDispatch(void *ptParam)
{
	T_RkCmd	tCmd;

	(void)ptParam;
	while (1)
	{
		if (RT_EOK == rt_mq_recv(s_hCmdMq, &tCmd, sizeof(tCmd), RT_WAITING_FOREVER))
		{
			RkCmdProcess(&tCmd);
		}
	}
}
```

ISR 里只能用不等待的发送版本（`rt_mq_send`），不能 `rt_mq_recv`、`mdelay`、`malloc`，`printf` 也别用（内有锁且慢）。RT-Thread 用 `rt_interrupt_nest` 判断是否在中断里，BSP 中断入口必须调 `rt_interrupt_enter()` / `rt_interrupt_leave()`。

**ISR → 线程的通知模式**：ISR 里 `rt_sem_release(s_hRxSem)`；线程里 `rt_sem_take(s_hRxSem, 100)` 带超时，绝不裸等。超时说明通信断了，别死等。

**mutex 和 sem 不是一回事**：低优先级 L 拿 mutex 访问 I2C，高优先级 H 也要拿被阻塞；中优先级 M 就绪把 L 抢走 → L 跑不了 → 锁放不掉 → H 被 M 间接阻塞。`rt_mutex` 用**优先级继承**解决：临时把 L 提到 H 的优先级，释放后恢复。规则是——保护共享资源用 mutex（有归属、防反转），做通知/计数用 sem（可跨线程 release）。

死锁三条纪律：固定加锁顺序（都按 A→B→C）、不嵌套、加超时不无限等。

顺带一个容易踩的底层细节：上下文切换放在 PendSV 里延迟执行，PendSV 设为**最低优先级**（`NVIC_PENDSV_PRI = 0xFFFF0000`），等所有外设中断处理完才切。若设成最高优先级，会在 ISR 中途切线程，被抢占的 ISR 面对错误线程的栈帧，现场恢复失败。

## 六、产品里的任务划分表

按**事件源**划分线程，不按功能模块划分。越靠近硬件事件优先级越高，越靠近日志/UI 越低。

| 线程 | 优先级 | 栈 | 触发 | 职责 |
| --- | --- | --- | --- | --- |
| 协议接收 | 5 | 512 | UART RX ISR 信号量 | 组帧、投递命令队列 |
| 传感器采集 | 6 | 1024 | 周期 10 ms | 采集 → 内存池 → 邮箱 |
| 命令分发 | 8 | 1024 | 消息队列阻塞 | 解析命令、控制 |
| 数据上报 | 12 | 1024 | 邮箱阻塞 | 发 RK3588、还块 |
| 状态/喂狗 | 15 | 512 | 周期 100 ms | 健康检测、喂狗 |

**喂狗别无脑周期喂。** 每个关键线程维护心跳计数，喂狗线程检查所有计数都在时限内更新过才喂；否则故意不喂让硬件复位——避免某个线程死了却被看门狗掩盖。

这张表比任何框架介绍都实用：它把「谁阻塞在哪里、谁需要多少栈、谁保证系统活着」一次性写清楚，评审和排障都靠它。

## 七、调试清单

- `list_thread`：状态和栈使用率（**最重要**）
- `list_mq` / `list_sem`：谁在等、等哪个对象，定位死锁
- `list_timer`：软定时器
- `free`：堆剩余，判断碎片化
- 开 `RT_USING_OVERFLOW_CHECK`
- HardFault 看 `rt_hw_hardfault_exception` 打印的寄存器和栈回溯

做产品时建议把这份清单固化成上板后的第一道验收：先 `list_thread` 看栈，再 `list_mq/list_sem` 看有没有人卡在等，最后用 `free` 判断碎片化趋势。

## 写在最后：三句心法

1. **没有隔离**：所有线程共享地址空间，踩内存就是全系统跑飞
2. **确定性抢占**：高优先级绝对优先，靠阻塞点让出 CPU，否则饿死
3. **资源是有价的**：栈、内存池、关中断时间，每样都要实测

## 动手实验清单

1. 板子上跑通第一个线程：点灯 + `rt_thread_mdelay(500)`
2. 故意删掉 `mdelay`，看同优先级线程饿死
3. 故意把栈设到 128 字节，看溢出表现
4. 用 `list_thread` 实测栈使用率，再调小
5. 把 RK3588 通信协议里的一条命令搬到 MCU 线程里跑通

## 参考资料

- 素材：RT-Thread 六课笔记（对照 `rt-thread` 仓库源码整理），原始文件 `documentation/rtos-learning-notes.md`
- 源码入口：`include/rtdef.h`、`include/rtsched.h`、`src/thread.c`、`src/scheduler_up.c`、`src/clock.c`、`libcpu/arm/cortex-m3/context_gcc.S`
- 站内相关：[《嵌入式 Linux 启动流程精读》](/posts/linux/boot-flow/)、[《嵌入式 OTA 精读》](/posts/linux/embedded-ota/)
