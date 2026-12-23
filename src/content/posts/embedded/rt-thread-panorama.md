---
title: 'RT-Thread 全景收官：五层架构、一条命令的路径与产品落点'
published: 2026-12-22
description: '系列收尾篇：用一张全景图收束 RTOS、BM Runtime 与 BSP。看五层架构如何分层、list_thread 一行命令怎样穿过全部五层、自定义段为什么是骨架、SPI/I2C 与 sensor 怎样统一模型，最后落回 RK3588 + MCU 的产品。'
image: 'https://t.alcy.cc/fj'
tags: [RT-Thread, 架构, 自定义段, 嵌入式]
category: '嵌入式开发'
draft: false
lang: 'zh-CN'
---

素材来自 BSP 学习笔记新增的「收官：RT-Thread 目录全景」章节。

这是本系列的收尾篇。前面六篇分别看过了局部，现在换一个视角——**从整个系列学完的位置往回看**，用一张图把知识串起来，最后落到你自己的产品上。

系列前六篇：

- [从 Linux 思维切到 RTOS](/posts/rtos/rt-thread-from-linux/)——三个硬约束
- [从内核机制到产品落地](/posts/rtos/rt-thread-productization/)——设备框架与多核取舍
- [从 C 工程师视角学算能 BM Runtime](/posts/embedded/bm-runtime-from-c/)——句柄、launch、设备内存
- [从能跑到跑快：BM Runtime 进阶](/posts/embedded/bmrt-video-pipeline/)——VPU、自建 bmrt、零拷贝
- [BSP：让操作系统跑在板子上](/posts/embedded/bsp-from-board-up/)——rt_hw_board_init、OEM、刷机包
- [BSP 进阶：让 RTOS 真正跑起来的三个心脏](/posts/embedded/bsp-three-hearts/)——libcpu、启动汇编、驱动框架

## 一、五层架构：从硬件到应用

```
┌─────────────────────────────────────────────────────────┐
│  应用层      examples/ + 你的应用代码（main.c）           │
├─────────────────────────────────────────────────────────┤
│  组件层      components/                                 │
│              finsh(Shell)  drivers(设备)  net(网络)      │
│              dfs(文件)     fal(Flash)    sensor(传感器)  │
│              libc(POSIX)   lwp(Smart)                    │
├─────────────────────────────────────────────────────────┤
│  内核层      src/ + include/                             │
│              线程 调度 IPC 定时器 内存 中断 对象树        │
├─────────────────────────────────────────────────────────┤
│  移植层      libcpu/                                     │
│              PendSV 栈帧 PRIMASK HardFault               │
├─────────────────────────────────────────────────────────┤
│  板级层      bsp/                                        │
│              时钟 内存 链接脚本 Kconfig 外设驱动          │
└─────────────────────────────────────────────────────────┘
        ↑ 构建工具 tools/（SCons + menuconfig）
        ↑ 文档 documentation/
```

每一层只依赖下一层，所以**每层可替换、可裁剪**：

- 换一块板子 → 只动 `bsp/`
- 换一颗 CPU 内核 → 只动 `libcpu/`
- 不加网络 → 裁掉 `components/net/`，内核一点不受影响
- 你的业务 → 永远只写应用层，不往内核里塞东西

## 二、一条命令穿过全部五层

敲一条 `list_thread`，它其实把五层全走了一遍：

```
Shell 输入 → finsh/msh 解析 → 查 FSymTab 表（自定义段）
  → 执行 cmd.c 的 list_thread
    → 遍历内核对象树（src/object.c）
      → 读每个 rt_thread 的状态/栈（include/rtdef.h）
        → rt_kprintf 输出 → 串口驱动（components/drivers/serial/）
          → UART 外设（bsp/ 的 drv_usart.c）
            → 硬件（libcpu/ 的中断处理）
```

拆开看各层的角色：

| 环节 | 所在层 | 干什么 |
| --- | --- | --- |
| `finsh/msh 解析` | 组件层 | 在 FSymTab 里查命令名对应的函数 |
| `list_thread` | 组件层 | 遍历内核对象树，读线程状态和栈 |
| `rt_kprintf` | 内核层 | 格式化输出 |
| 串口驱动 | 组件层 + 板级层 | 把字符写进 UART 外设 |
| 中断处理 | 移植层 | 硬件把字符发出去 |

**一条调试命令能成立，靠的是五层各司其职**。这也解释了为什么之前排查问题要「按层定位」：先看输出正不正常（finsh 层），再看线程表有没有内容（内核对象树），再看串口通不通（驱动层）——而不是一上来就怀疑内核。

## 三、启动到运行的调用链

```
上电 → Reset_Handler（bsp/ 启动汇编）
  → SystemInit（时钟，bsp/board.c）
  → rtthread_startup（src/components.c）
    → rt_hw_board_init（bsp/ 心脏）
    → 定时器/调度器初始化（src/）
    → 创建 main 线程 + idle 线程
    → rt_system_scheduler_start → 调度器开跑
      → PendSV 切换（libcpu/）
        → 你的应用 main.c
```

把前六篇对应进去：`Reset_Handler` 和 `.data/.bss` 搬运、向量表是第六篇；`rt_hw_board_init` 是第五篇；调度器与阻塞点是第一篇；`PendSV` 切线程是第六篇。**整条链里每一段都学过一遍**，现在只是把它们按时间顺序放回原位。

## 四、components 与 drivers：关键框架怎么分层

`components/` 的主要模块：

| 子目录 | 作用 |
| --- | --- |
| `finsh/` | Shell——`MSH_CMD_EXPORT`、`list_thread` 在这 |
| `drivers/` | 设备框架——`core/` 框架本体 + `pin/`、`serial/`、`spi/`、`i2c/`、`sensor/` 等 |
| `dfs/` | 文件系统——`elmfat`(FATFS)、`devfs`、`romfs`、`procfs` |
| `net/` | 网络——`lwip/` + `sal/`（socket 抽象）+ `netdev/`（网卡抽象） |
| `fal/` | Flash 抽象层——分区管理，LittleFS 的地基 |
| `libc/` | C 库适配——`posix/`（pthread）、`compilers/` |
| `lwp/` + `mm/` | RT-Thread Smart——用户态进程、虚拟内存 |

几个关键框架的分层思路：

- **SPI/I2C 总线-设备分离**：一条 `rt_spi_bus` 上挂多个 `rt_spi_device`（各自带 CS 和配置）。读传感器 ID 的标准模式是 `rt_spi_send_then_recv(dev, cmd, 1, id, 5)`——**总线管物理链路，设备管片选与参数**
- **sensor 统一模型**：驱动只实现 `fetch_data` + `control` 两个函数，`rt_hw_sensor_register(&sensor, "temp0")` 注册；应用统一 `rt_device_read`，**换传感器只换 ops**
- **net 三层**：应用 BSD socket → SAL（屏蔽底层差异）→ lwIP（协议栈）；MCU 内存小，recv 缓冲区别开太大
- **DFS + FAL**：`dfs_mount("flash0", "/", "lfs", 0, 0)`，FAL 给物理 Flash 套一层分区「安全壳」——文件系统不直接碰裸 Flash

对比 BM Runtime 那两篇：`NpuRuntime` 的 HAL 隔离、`io_alone` 的地址直绑，都是同一个思路——**要么在中间加一层统一接口，要么直接绑定底层资源，取决于你更需要可替换还是更需要对性能的控制**。

## 五、自定义段：RT-Thread 的骨架

| 宏 / 机制 | 段 | 用途 |
| --- | --- | --- |
| `MSH_CMD_EXPORT` | FSymTab | Shell 命令注册 |
| `INIT_BOARD_EXPORT` | `.rti_fn` | 启动时自动初始化 |
| `RTM_EXPORT` | RTMSymTab | 动态模块符号导出 |
| 向量表 | `.isr_vector` | 硬件中断入口 |

**编译时塞段、链接时 KEEP 收集、运行时扫描**——同一手法贯穿全局：

- 写一个 Shell 命令，你只写函数 + `MSH_CMD_EXPORT`，不用改任何注册表
- 写一个驱动，你只写 init + `INIT_BOARD_EXPORT`，启动时自动调用
- 链接脚本里的 `KEEP(*(SORT(.rti_fn*)))`、`KEEP(*(.isr_vector))` 保证了这些段不被 `--gc-sections` 回收

这解释了为什么 RT-Thread 的驱动「写完就能用」——不是你记得在哪里注册，而是**段机制替你注册了**。理解这一点之后，再看到 `SORT(.rti_fn*)` 就不会觉得是魔法。

## 六、落回你的产品：RK3588 + MCU

```
RK3588 (Linux)  ←─ SPI/UART ─→  MCU (RT-Thread)
                                  ├─ 采集/通信/看门狗线程（应用层）
                                  ├─ sensor / net / drivers（组件层）
                                  ├─ 线程 + 消息队列（内核层）
                                  ├─ PendSV 栈帧（libcpu/）
                                  └─ 时钟 + 链接脚本 + Kconfig（bsp/）
```

对你这套产品，五层分别对应什么：

- **应用层**：采集、协议接收、命令分发、状态/喂狗线程——按事件源划分（第一篇）
- **组件层**：`sensor` 统一模型接传感器、`net` 做和 RK3588 的通信；协议栈和驱动按需裁剪
- **内核层**：线程、消息队列、信号量、内存池——第二篇讲的那些边界
- **移植层**：`libcpu` 的 PendSV、栈帧、PRIMASK——不用改，但排障要知道它在哪
- **板级层**：时钟、链接脚本、Kconfig、外设驱动——换 MCU 型号时只动这里
- **RK3588 侧**：Linux 应用/多媒体链路；跨芯片通信走 UART/SPI 协议，别想着一根线跑通全部

**边界清楚了，排查才有方向**：MCU 死机先看是不是栈溢出（内核层）还是 ISR 没包 `enter/leave`（移植层）；串口不通先看 pins/Kconfig（板级层）；`list_thread` 没输出先看时钟（板级层）——而不是在应用代码里到处加打印。

## 三句话带走

1. **分层**：应用 → 组件 → 内核 → 移植 → 板级，每层可替换、可裁剪
2. **内核通用、板子特定**——`rt_hw_board_init`（板级）+ `libcpu`（CPU 级）是两个必须实现的接口
3. **自定义段是骨架**——`MSH_CMD_EXPORT`、`INIT_BOARD_EXPORT`、`RTM_EXPORT`、向量表，全是「编译时塞段、链接时收集、运行时扫描」

## 遇到问题怎么按图定位

| 现象 | 先查哪一层 | 抓手 |
| --- | --- | --- |
| 上电没输出 | 板级 → 移植 | 时钟配置、链接脚本、启动汇编 |
| 进不到 `main` | 板级 | `rt_hw_board_init`、堆边界 |
| 高优先级线程卡死低优先级 | 内核 | 阻塞点、优先级、时间片 |
| 串口分家 / 外设不工作 | 组件 → 板级 | 驱动 ops、Kconfig、ISR 是否包 enter/leave |
| 内存耗尽 / 静默停摆 | 组件 → 内核 | 内存池、`rt_mp_free` 所有权 |
| `HardFault` | 移植 → 板级 | `addr2line` 看 PC、栈、`list_thread` |
| 文件损坏 / 写穿 Flash | 组件 | DFS、LittleFS、FAL 分区 |

## 写在最后

六篇笔记走到这里，技术点已经够多了；真正要留下的其实是一张图：**硬件之上五层，每层只依赖下一层；一条命令穿五层，一次启动串五层；出问题时顺着图往下查，而不是乱猜。**

系列到此收尾。后面再学新东西——无论是换一颗 MCU、换一套 SDK，还是回头做 Linux 侧——都可以把新知识挂到这张图上：它属于哪一层、替代了原有的哪一块、代价是什么。

## 参考资料

- 素材：BSP 学习笔记「收官：RT-Thread 目录全景」，原始文件 `documentation/bsp-learning-notes.md`，未作修改
- 仓库：`components/`、`src/`、`libcpu/`、`bsp/`、`include/rtdef.h`
- 站内相关：系列前六篇见开头链接；[《RT-Thread 产品化落地》](/posts/rtos/rt-thread-productization/) 与 [《BSP 进阶》](/posts/embedded/bsp-three-hearts/) 是这一篇最直接的基础
