---
title: 'BSP 进阶：让 RTOS 真正跑起来的三个心脏——libcpu、启动汇编与驱动框架'
published: 2026-12-22
description: 'BSP 适配板子，libcpu 适配 CPU。讲清 PendSV 为什么延迟切换、rt_hw_stack_init 怎样伪造栈帧让 CPU 异常返回跳进入口、向量表第一项为什么是栈指针、KEEP 防 gc-sections、depend 怎么连接 Kconfig 与构建，以及五步移植法与验证四步。'
image: 'https://t.alcy.cc/fj'
tags: [BSP, RT-Thread, libcpu, ARM, 移植]
category: '嵌入式开发'
draft: false
lang: 'zh-CN'
---

素材来自 BSP 五课笔记新增的「进阶篇（第六至十课）」，讲义基于 RT-Thread 仓库的真实 `libcpu`、启动汇编与 `bsp/stm32` 驱动代码。

前五篇在这里：[RTOS 核心机制](/posts/rtos/rt-thread-from-linux/)、[产品化落地](/posts/rtos/rt-thread-productization/)、[BM Runtime 基础](/posts/embedded/bm-runtime-from-c/)、[BM Runtime 进阶](/posts/embedded/bmrt-video-pipeline/)、[BSP 五课](/posts/embedded/bsp-from-board-up/)。

上一篇说 BSP 是「OS 的产品特定层」，那篇停在 `rt_hw_board_init` 和板级配置。这篇再往下挖一层：**内核是纯 C 跨平台的，可它怎么知道「怎样保存寄存器、怎样切线程、怎样跳到线程入口」？** 答案是三个心脏——libcpu、启动汇编、驱动框架，最后落到移植实战。

## 一、libcpu：适配 CPU，而不是适配板子

`src/` 内核是纯 C 跨平台的，不认识这些 CPU 架构特定的事，由 `libcpu/arm/cortex-m3/` 提供。**BSP 适配板子，libcpu 适配 CPU 内核。**

**中断开关**（`libcpu/arm/cortex-m3/context_gcc.S`）：

```asm
rt_hw_interrupt_disable:
    MRS     R0, PRIMASK      /* 保存当前状态 */
    CPSID   I                /* 关中断 */
    BX      LR
rt_hw_interrupt_enable:
    MSR     PRIMASK, R0      /* 恢复之前状态 */
    BX      LR
```

返回之前状态、恢复时传回去——所以可嵌套。Cortex-M3 没有 BASEPRI（M4+ 才有），只能 PRIMASK 全关。

**上下文切换是「延迟」的**：`rt_hw_context_switch` 不立即切换，只设 `rt_thread_switch_interrupt_flag`、记下 from/to 线程，然后触发 PendSV 异常就返回。原因是**中断处理中不能切线程**——PendSV 是最低优先级异常，等所有中断处理完才执行切换。

`PendSV_Handler` 才真正干活：手动压栈 `R4-R11`、更新 PSP、出栈新线程的 `R4-R11`，最后 `ORR LR, LR, #0x04`（`EXC_RETURN` bit2=1，返回线程模式用 PSP）。`R0-R3/R12/LR/PC/xPSR` 由硬件异常入口自动压栈，**软件只补 `R4-R11`**。

这也解释了 HardFault 时 LR 为什么是 `EXC_RETURN`——同一套异常机制。首次切换（`rt_hw_context_switch_to`）把 `from` 设 0，PendSV 里 `CBZ R1` 跳过保存——第一次没有旧线程。

换 CPU 时要实现的接口清单（`libcpu` 的契约）：

| 接口 | 作用 |
| --- | --- |
| `rt_hw_interrupt_disable/enable` | PRIMASK 开关 |
| `rt_hw_context_switch(_interrupt)` | 延迟切换 |
| `PendSV_Handler` | 真正保存 / 恢复 |
| `rt_hw_context_switch_to` | 首次切换 |
| `rt_hw_stack_init` | 伪造栈帧 |
| `rt_hw_hard_fault_exception` | HardFault 处理 |
| `rt_hw_interrupt_check` | 查是否在中断中 |
| `rt_hw_cpu_reset` | AIRCR 复位 |

## 二、`rt_hw_stack_init`：伪造一个栈帧

线程第一次被调度时，CPU 的异常返回机制会从栈上恢复寄存器、跳到 `pc`——**那就在线程栈上伪造一个「像是刚被中断过」的栈帧**。`cpuport.c` 的做法：

```c
stack_frame->exception_stack_frame.r0  = parameter;  /* 入口参数 */
stack_frame->exception_stack_frame.lr  = texit;      /* 退出函数 */
stack_frame->exception_stack_frame.pc  = tentry;     /* 入口地址 */
stack_frame->exception_stack_frame.psr = 0x01000000; /* Thumb 状态 */
```

`psr = 0x01000000` 是 Thumb 状态位（Cortex-M 只跑 Thumb 指令，地址最低位为 1）。全部寄存器先填 `0xdeadbeef`，调试时可辨认这是伪造帧。

**这就是 setjmp/longjmp 的手法**：不是「调用」线程入口，而是「返回」到入口——把「恢复上下文」当成一次异常返回，第一次恢复的上下文是手写的。

HardFault 处理也在这个文件：`HardFault_Handler` 先保存 `R4-R11` 和 LR 到故障栈，`rt_hw_hard_fault_exception` 打印全部寄存器、判断是线程还是 handler 中出错、解析 `SCB_HFSR / CFSR`（向量表获取失败 / 总线错误 / 存储器错误 / 用法错误）。

## 三、启动汇编：Reset_Handler 的四步

启动汇编（`startup_stm32f103xb.s`，ST 模板）只干 5 件事：设初始 SP、设初始 PC、摆向量表、配时钟、跳 main。复位后 Cortex-M3 处于 Thread 模式、特权级、主栈（MSP）。

**Reset_Handler 四步**：

```asm
Reset_Handler:
/* 1. .data 从 Flash 拷到 RAM */
  ldr r0, =_sdata; ldr r1, =_edata; ldr r2, =_sidata
CopyDataInit: ldr r4, [r2, r3]; str r4, [r0, r3]; ...
/* 2. 清零 .bss */
  ldr r2, =_sbss; ldr r4, =_ebss
FillZerobss: str r3, [r2]; ...
/* 3. 配时钟 */
  bl  SystemInit
/* 4. C++ 全局构造 + 进 main */
  bl __libc_init_array
  bl entry
```

**为什么先搬 `.data`、清 `.bss`**：

- `.data` 有初值（`int a = 5;`），初值存在 Flash（掉电不丢），运行时必须在 RAM（可写），所以启动时搬过去
- `.bss` 无初值（`int b;`），标准规定必须为 0，清零即可，Flash 里不占空间

一句话：**有初值的要搬，没初值的清零。**

注意模板最后是 `bl entry` 不是 `bl main`——newlib 的 `entry` 负责堆/stdio 初始化，之后才进 `rtthread_startup`。

## 四、向量表：第一项是栈指针，不是代码

Cortex-M 约定上电自动从 `0x08000000` 读两件事：

1. **第一项是初始 SP 值**——这是**数据**，不是指令地址
2. **第二项是 Reset_Handler 地址**

因为第一条指令可能就要用栈，没有有效 SP 直接崩。所以「向量表第一项是栈指针」不是一个选择，是硬件规定。

`link.lds` 里 `KEEP(*(.isr_vector))` 把向量表钉在 ROM 起始：**`KEEP` 是防 `--gc-sections` 把它当垃圾删掉**——硬件直接按地址读，链接器不知道有人用，不加 KEEP 就会被链接器回收。向量表后面依次 NMI、HardFault、PendSV、SysTick、外设中断；`PendSV_Handler` 就挂在 PendSV 槽位。

链接脚本与启动汇编靠**符号名对暗号**：`_sidata` / `_sdata` / `_edata`（.data 起止）、`_sbss` / `_ebss`（.bss 起止）、`__bss_end`（堆起点，喂给 `board.h` 的 `HEAP_BEGIN`）、`_estack`（栈顶）。名字改一个字母，启动就死。

## 五、SCons：三层结构与 `depend` 宏

RT-Thread 用 SCons 不用 Makefile：要支持 110 个 BSP、3 种编译器、Kconfig 动态配置；SCons 是 Python 写的，能直接读 `.config` 做条件编译。

```
SConstruct        ← 顶层：找 RTT_ROOT、设编译器、调 building.py
rtconfig.py       ← 编译器/链接选项（CC / CFLAGS / LFLAGS）
SConscript        ← 每个子目录一个：声明源文件、头文件路径
```

`rtconfig.py` 的关键行（按 gcc/keil/iar 分支）：

```python
DEVICE = ' -mcpu=cortex-m3 -mthumb -ffunction-sections -fdata-sections'
LFLAGS = DEVICE + ' -Wl,--gc-sections,-Map=rt-thread.map,-u,Reset_Handler -T board/linker_scripts/link.lds'
POST_ACTION = OBJCPY + ' -O binary $TARGET rtthread.bin'
```

`-T` 指定链接脚本（T = script）；`-u,Reset_Handler` 强制保留符号，配合 `--gc-sections`。`SConscript` 用 `Glob('*.c')` 收集本目录源文件，`DefineGroup(..., depend=[...])` 声明编译组。

**`depend` 是 Kconfig 和构建的连接点**：`depend=['RT_USING_SERIAL']` 表示只有 `.config` 开了这个宏才编译，`building.py` 的 `GetDepend` 做判断。日常流程：`menuconfig` 改配置 → `scons` 编出 elf/bin → `scons --target=mdk5` 生成 Keil 工程。

## 六、驱动框架：一切皆设备

Linux 是「一切皆文件」，RT-Thread 是「一切皆设备」——GPIO / UART / SPI / ADC 都套 `rt_device_ops` 同一层接口（init / open / close / read / write / control），应用不关心底层芯片。

GPIO 驱动（`bsp/stm32/libraries/HAL_Drivers/drivers/drv_gpio.c`）填一张 ops 表：

```c
static const struct rt_pin_ops _stm32_pin_ops = {
    stm32_pin_mode, stm32_pin_write, stm32_pin_read,
    stm32_pin_attach_irq, stm32_pin_dettach_irq, stm32_pin_irq_enable,
    stm32_pin_get, RT_NULL,
};
```

应用写 `rt_pin_write(LED0_PIN, PIN_HIGH)`，底层调到 `stm32_pin_write`——**换芯片只改 ops 表里的实现，应用代码不变**。和 `NpuRuntime` / `RKLinkBase` 是同一个「上层只认接口」的思路。

**中断必须包 `rt_interrupt_enter / leave`**（EXTI0_1_IRQHandler）：

```c
void EXTI0_1_IRQHandler(void)
{
    rt_interrupt_enter();          /* 中断嵌套计数 +1 */
    HAL_GPIO_EXTI_IRQHandler(GPIO_PIN_0);
    rt_interrupt_leave();          /* 计数 -1，可能触发调度 */
}
```

这就是 `rt_interrupt_nest`——BSP 必须在每个 ISR 里包这对函数，内核才知道「在中断里，别调度」。

注册（`components/drivers/core/device.c`）：`rt_device_register` 先检查重名（`rt_device_find(name) != RT_NULL` 就返回 `-RT_ERROR`），再把设备挂到内核对象树（`struct rt_object parent`），所以能按名查找。

**`INIT_BOARD_EXPORT` 自动初始化**：驱动把 init 函数挂进 `.rti_fn` 段（链接脚本 `KEEP(*(SORT(.rti_fn*)))` 收集），`rtthread_startup` 里的 `rt_components_board_init()` 按序调用——**驱动自己注册，不用手动调**。

## 七、移植实战：五步法与验证四步

官方教程（`bsp/stm32/docs/STM32系列BSP制作教程.md`）的步骤：

```
1. 复制通用模板      libraries/templates/stm32f10x → stm32f103-atk-nano
2. CubeMX 配置工程   时钟/引脚 → 生成 SystemClock_Config()
3. 修改 Kconfig      芯片型号(SOC_STM32F103RB) + 系列(SOC_SERIES_STM32F1) + 外设
4. 修改构建文件      链接脚本(Flash/RAM) + SConscript(芯片宏) + 工程模板
5. 重新生成工程      pkgs --update + scons --target=mdk5
```

CubeMX 两个关键注意：

- 生成代码时**不要勾选**「生成单独 .c/.h 驱动文件」——RT-Thread 要的是汇进 `stm32xxx_hal_msp.c`
- 生成的 `SystemClock_Config()` 在 `CubeMX_Config/Src/main.c`，**那个 main.c 不参与编译**，要手动拷到 `board.c`；用了 PLL2/PLL3 时 `PeriphCommonClock_Config()` 也要拷并手动调

**`board.h` 和链接脚本必须一致**：`STM32_FLASH_SIZE` / `STM32_SRAM_SIZE` 对应 `link.lds` 的 ROM/RAM LENGTH——两边不一致就是堆边界错，会踩内存。

初版 BSP **只留 GPIO + 串口**——先跑起来再加外设，和做产品「最小可跑再迭代」一致。

**验证四步**：① 串口看到 `msh >`（看不到查时钟 / 串口）→ ② `list_thread` 有输出（内核活着）→ ③ LED 闪（调度器在转）→ ④ 逐个开外设测（menuconfig 开一个测一个）。

## 常见误区

- **误区：`rt_hw_context_switch` 应该立刻完成切换，延迟只是实现偷懒。** 正解：中断处理中切线程会破坏被打断的现场；PendSV 最低优先级，等所有中断处理完才切。
- **误区：线程第一次运行是靠「调用」入口函数。** 正解：`rt_hw_stack_init` 伪造栈帧（pc=tentry、r0=parameter、lr=texit），CPU 异常返回时自动恢复寄存器跳到 pc——是 setjmp 式「返回」，不是调用。
- **误区：上下文切换的寄存器全靠软件压栈。** 正解：R0–R3 / R12 / LR / PC / xPSR 由 Cortex-M 硬件在异常入口自动压栈，软件只补 R4–R11。
- **误区：`.data` 和 `.bss` 都是全局变量，启动时一样处理。** 正解：`.data` 有初值，初值存 Flash 要搬到 RAM；`.bss` 无初值，清零即可、不占 Flash。
- **误区：向量表第一项应该是 Reset_Handler 地址。** 正解：第一项是初始 SP 值（数据，不是代码）——上电第一条指令就要用栈；第二项才是 Reset_Handler。
- **误区：向量表是数据，链接器会保留它。** 正解：要写 `KEEP(*(.isr_vector))` 防 `--gc-sections` 回收——硬件直接按地址读，链接器不知道有人用。
- **误区：`depend` 只是给 `SConscript` 看的说明。** 正解：它是 Kconfig 与构建的连接点，`building.py` 的 `GetDepend` 读 `.config` 决定是否编译。
- **误区：`rt_pin_write` 直接操作寄存器，和芯片绑定。** 正解：它走 `rt_pin_ops` 表分派到 `stm32_pin_write`，应用层只认接口，换芯片只换 ops 实现。
- **误区：ISR 里不用管中断嵌套。** 正解：每个 ISR 必须包 `rt_interrupt_enter/leave`，内核靠 `rt_interrupt_nest` 判断「在中断里，不调度」。
- **误区：设备名重复注册只是覆盖旧的。** 正解：`rt_device_register` 发现重名直接返回 `-RT_ERROR` 拒绝注册。
- **误区：CubeMX 生成的 `SystemClock_Config()` 会自动生效。** 正解：它在 `CubeMX_Config/Src/main.c`，那个文件不参与编译，必须拷到 `board.c`。
- **误区：初版 BSP 应该把所有外设一次配全。** 正解：只留 GPIO + 串口先跑通，再按 menuconfig 一个个加——先最小可跑，再迭代。

## 写在最后

把六篇串起来看，这条线很清晰：

- **RTOS 两篇**：没有隔离、确定性抢占、资源有价；边界画清楚才能产品化
- **BM Runtime 两篇**：硬件侧的资源也有边界——句柄、runtime、DevBuffer、launch
- **BSP 两篇**：板级适配（`rt_hw_board_init`）和 CPU 级适配（`libcpu`、启动汇编、驱动框架）是两个必须自己填的接口

内核给你的是通用逻辑，**让它真正跑起来的三颗心脏都在 BSP / libcpu 这一侧**。移植不是「改几个宏」，而是理解这三颗心脏各自怎么跳。

## 参考资料

- 素材：BSP 五课笔记进阶篇，原始文件 `documentation/bsp-learning-notes.md`，未作修改
- 仓库/文档：`libcpu/arm/cortex-m3/context_gcc.S`、`libcpu/arm/cortex-m3/cpuport.c`、`startup_stm32f103xb.s`、`bsp/stm32/libraries/HAL_Drivers/drivers/drv_gpio.c`、`components/drivers/core/device.c`、`bsp/stm32/docs/STM32系列BSP制作教程.md`
- 站内相关：[《BSP：让操作系统跑在板子上》](/posts/embedded/bsp-from-board-up/)、[《从 Linux 思维切到 RTOS》](/posts/rtos/rt-thread-from-linux/)
