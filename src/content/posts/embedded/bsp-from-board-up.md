---
title: 'BSP：让操作系统跑在板子上——从 rt_hw_board_init 到 CV84X6 Linux BSP'
published: 2026-12-22
description: 'BSP 的本质是适配层：MCU 上几行时钟配置，ARM64 Linux 上是 U-Boot + 内核 + 设备树 + 刷机包。讲清 rt_hw_board_init 这颗心脏、串口为什么有两处配置、OEM 的 0x82 与 0xa0、revert/rebuild 定制，以及 BSP 选型三步法。'
image: 'https://t.alcy.cc/fj'
tags: [BSP, RT-Thread, 设备树, 嵌入式Linux, CV84X6]
category: '嵌入式开发'
draft: false
lang: 'zh-CN'
---

素材来自 BSP 五课笔记，讲义基于 RT-Thread 仓库真实 BSP（`bsp/stm32/stm32f103-atk-nano`）和算能 CV84X6 官方 BSP-software-doc。

系列前四篇：[RTOS 核心机制](/posts/rtos/rt-thread-from-linux/)、[产品化落地](/posts/rtos/rt-thread-productization/)、[BM Runtime 基础](/posts/embedded/bm-runtime-from-c/)、[BM Runtime 进阶](/posts/embedded/bmrt-video-pipeline/)。这篇换到最底下一层：**内核是通用的，BSP 是让它在某块具体板子上跑起来的那层代码。**

## 一、BSP 是什么：OS 的「产品特定层」

一句话：**BSP = 让 RTOS 内核跑在某一块具体板子上所必须写的那层代码。**

内核（`src/`）不知道晶振多大、Flash 多大、串口接哪个引脚——这些板级信息全在 BSP。类比：`T_RKDecoderLink` 的链路逻辑是通用的，但「从哪个队列取帧」是产品特定的；BSP 就是 RTOS 的「产品特定层」。

MCU 上 BSP 是几行时钟配置；ARM64 Linux 上 BSP 变成 U-Boot + 内核 + 设备树 + 文件系统 + 刷机包。**本质不变：把一套通用操作系统适配到一块具体板子上，变的只是操作系统体量。**

## 二、`rt_hw_board_init`：BSP 的心脏

完整启动链（以 stm32f103-atk-nano 为例）：

```
上电复位
  ↓
Reset_Handler（启动文件，汇编）
  ↓
SystemInit（CMSIS 早期时钟初始化）
  ↓
main（被重定义为 rtthread_startup）
  ↓
rtthread_startup()            ← src/components.c
  ├─ rt_hw_local_irq_disable()
  ├─ rt_hw_board_init()       ★ BSP 核心入口
  │    ├─ HAL_Init()
  │    ├─ SystemClock_Config()      ← board/board.c
  │    ├─ rt_system_heap_init()     ← 用 board/board.h 的 HEAP_BEGIN / HEAP_END
  │    ├─ rt_hw_pin_init()
  │    ├─ rt_hw_usart_init()
  │    └─ rt_console_set_device()
  ├─ rt_show_version()
  ├─ rt_system_timer_init() / scheduler_init()
  ├─ rt_application_init()    → 创建 main 线程
  ├─ rt_thread_idle_init()
  └─ rt_system_scheduler_start()   ← 调度器开跑，永不返回
         ↓
      主线程 → applications/main.c 的 main()   ← 用户代码
```

`rtthread_startup` 里第一个 BSP 调用就是 `rt_hw_board_init()`：**内核起来之前，板子必须先能用**。它配好时钟和堆，后面的 timer/scheduler 初始化才拿得到正确 tick，动态分配才不会失败。

注意 `applications/main.c` 的 `main()` 和启动文件跳转的 `main` 不是一回事：前者是主线程函数，调度器起来之后才跑。

## 三、时钟、内存与链接脚本

BSP 目录里三个文件和物理边界直接相关（以 `bsp/stm32/stm32f103-atk-nano/board/` 为例）：

**`board.c` 只做一件事——配系统时钟**：HSE 8 MHz 经 PLL 9 倍频到 72 MHz。所有 HAL 外设驱动都依赖这套时钟树，换晶振只改这一处。

**`board.h` 描述物理内存**：

```c
#define STM32_FLASH_START_ADRESS  0x08000000
#define STM32_FLASH_SIZE          (128 * 1024)
#define STM32_SRAM_SIZE           20
#define HEAP_BEGIN  ((void *)&__bss_end)   /* GCC 下堆从 bss 末尾开始 */
#define HEAP_END    STM32_SRAM_END
```

这几个宏直接喂给 `rt_system_heap_init()`——堆有多大、从哪开始，在这里定。

**`linker_scripts/link.lds`** 描述 ROM/RAM：

```
MEMORY {
    ROM (rx) : ORIGIN = 0x08000000, LENGTH = 128k
    RAM (rw) : ORIGIN = 0x20000000, LENGTH = 20k
}
ENTRY(Reset_Handler)
```

`.text` 里的 `KEEP(*(SORT(.rti_fn*)))` 是自动初始化机制：模块用 `INIT_BOARD_EXPORT` 把函数指针放进 `.rti_fn*` 段，启动时 `rt_components_board_init()` 按序调用——和 `MSH_CMD_EXPORT` 是同一套「自定义段」手法。

**为什么 `HEAP_BEGIN` 必须用 `__bss_end`**：C 运行时布局是 `text → data → bss → heap → stack`，堆从 bss 末尾往上长才能不覆盖全局变量；不同编译器的链接器符号不同（ARMCC 是 `Image$$RW_IRAM1$$ZI$$Limit`，IAR 是 `__segment_end("CSTACK")`），所以 `board.h` 里按编译器 `#if` 分支——这就是 BSP 的编译器适配。

## 四、配置系统：Kconfig 三级流水

```
board/Kconfig（菜单定义）
      ↓ menuconfig 选择
   .config（保存的选择）
      ↓ 生成
  rtconfig.h（宏定义）
      ↓ 编译时 #include
  源码 #ifdef 生效
```

- `select` 声明依赖：开板载 USB 转串口会 `select BSP_USING_UART1`
- `depends on` 做条件显示：DMA 选项依赖对应 UART 开关
- 改配置后 `scons --target=mdk5` 重新生成工程

## 五、CV84X6 Linux BSP 全貌

启动链比 MCU 长，而且**CV84X6 内部也有一颗 MCU，BL2 阶段就开始跑**——和「RK3588 + 独立 MCU」是异构双核的两种落地形态：

```
Boot ROM → BL2(ATF) ──┬─→ 加载 MCU 固件 ──→ 内置 MCU 运行
                      └─→ BL31(ATF) → U-Boot → boot.itb(kernel+ramdisk+dtb) → Ubuntu
```

硬件约束：A53 和 MCU 不能同时访问 eMMC，所以 BL2 加载 MCU 前先把 OEM 参数从 eMMC boot1 读到 RTC_SRAM。

**eMMC 分区就是 Linux BSP 的「内存地图」**：

| 分区 | 挂载点 | 内容 |
| --- | --- | --- |
| p1 | `/boot` | kernel + ramdisk 镜像 |
| p2 | `/recovery` | recovery 模式镜像 |
| p3 | — | 配置信息（未用） |
| p4 | `/media/root-ro` | Ubuntu 只读部分 |
| p5 | `/media/root-rw` | Ubuntu 可写部分 |
| p6 | `/data` | **sophon SDK 驱动和运行时** |

p4 + p5 通过 overlayfs 聚合成根目录；p6 `/data` 是厂商 SDK 地盘，OTA 会保留。

两个镜像文件：`fip.bin`（ATF BL2/BL31 + U-Boot，上电最早）和 `boot.itb`（kernel + ramdisk + dtb，U-Boot 加载）。解包：

```bash
dumpimage -T flat_dt -p 0 -o vmlinuz.xz /boot/boot.itb
dumpimage -T flat_dt -p 1 -o initrd.img /boot/boot.itb
```

**设备树就是 Linux BSP 的 `board.h`**：

```dts
/dts-v1/;
#include "soph_base_arm64.dtsi"        /* 芯片公共 */
#include "soph_asic_emmc.dtsi"         /* 启动介质 */
#include "soph_default_memmap.dtsi"    /* 内存布局 */
```

## 六、OEM 与串口：物理顺序决定配置位置

OEM 参数在 eMMC boot1 分区（进 Linux 挂载为 `/dev/mmcblk0boot1`），同时镜像到 RTC_SRAM 末尾 256 字节。表里字段很多，**记住 0x82 和 0xa0 就够**：

| 偏移 | 字段 | 作用 |
| --- | --- | --- |
| 0x00 / 0x20 | SN0 / SN1 | 芯片 SN / 产品自定义 |
| 0x40 / 0x50 | MAC0 / MAC1 | 双网卡 MAC |
| **0x82** | **CONSOLE_FLAG** | 1 字节，0x00 = UART0，0x02 = UART2（默认） |
| **0xa0** | **DTS_TYPE** | 32 字节，选哪个 dtb |
| 0xf0 | DDR_SIZE | DDR 总大小 |

**串口终端由两处控制，必须都改才生效**：

- U-Boot 阶段：OEM 的 `CONSOLE_FLAG`（0x82）——U-Boot 先跑，此时设备树还没读进来，只能读 eMMC OEM
- Kernel 阶段：设备树 `chosen/stdout-path = "serial2"`

**物理顺序决定配置位置**：谁先跑，谁就只能读它当时能拿到的东西。只改一处会「串口分家」——U-Boot 阶段老口、内核阶段新口。排查口诀：**U-Boot 有输出内核没输出，八成就是这两处不一致。**

改 OEM 要先解锁：

```bash
echo 0 > /sys/block/mmcblk0boot1/force_ro
dd if=mac0.bin of=/dev/mmcblk0boot1 count=6 bs=1 seek=64
echo 1 > /sys/block/mmcblk0boot1/force_ro   # 改完必须上锁
```

**刷机包定制（不改源码预装程序）**：

```bash
sudo su
source build/envsetup_soc.sh
revert_sdcard_package  /path/to/sdcard.tgz   # 解包
# 编辑 sdcard_out 各分区内容
rebuild_sdcard_package ./sdcard_out          # 重新打包
```

`sdcard_out/` 结构对应 eMMC 分区：`boot/`、`rootfs/`、`rootfs_rw/`、`data/`、`recovery/`、`fip.bin`、`partition32G.xml`。两个坑：

1. `data/` 分区改了**不能靠 OTA 生效**，必须完整刷机
2. 别乱改 `partition32G.xml` 的分区顺序/个数/readonly 属性，只改大小

**开机自启动**：`bmrt_setup.service` 负责加载 VPU/JPU/TPU 驱动，你的服务要 `After=bmrt_setup.service`，否则 `/dev/bm*` 还没生成。

## 七、板端自检与 ION 内存

| 查什么 | 命令 |
| --- | --- |
| 版本（BL2/BL31/U-Boot/Kernel/MCU） | `bm_version` |
| 芯片温度 | `cat /sys/class/thermal/thermal_zone0/temp` |
| 系统内存 | `free -h` |
| 设备内存（TPU/VPU 预留） | `cat /sys/kernel/debug/ion/cvi_npu_heap_dump/summary` 等 |
| eMMC 寿命 | `cat /sys/class/mmc_host/mmc0/mmc0:0001/life_time`、`pre_eol_info` |

**ION 内存与 BM Runtime 直接相关**：16 GB DDR 分三块——kernel 管理、ION 管理（预留给 TPU/VPU/VPP）、固件预留。`bm_malloc_device_byte` / `bm_get_stat` 看到的设备内存，底层就是 ION 的 `npu heap` / `vpu heap`。排查设备内存不足时，`bm_get_stat` 和 `cvi_npu_heap_dump` 是两个互补视角。

**温控策略**（产品热设计）：110 °C TPU 降频 450 MHz、CPU 1 GHz；120 °C TPU 降 100 MHz；125 °C 关机；风扇 40 °C 起转、60 °C 中速、80 °C 全速。阈值全在设备树 `thermal-zones`（`soph_base.dtsi`）——无风扇 enclosure 必须重新评估，别直接照抄带风扇的阈值。

## 八、BSP 生态全景与选型

`bsp/README.md` 是选型表，110+ 个 BSP 按厂商/架构分，带三种维护状态：🟢 Actively Maintained（官方 + 厂商联合维护，**首选**）、🟡 Well Maintained（社区）、⚪ Basic Support（只当参考）。🟢 名单包括 Infineon、Renesas、STM32、NXP、GD32。

**外设支持矩阵怎么读**：`-` 表示没适配或没测过。选型三步法：

1. **按厂商筛**：🟢 优先 → 需要的外设列全 ✅
2. **`ls bsp/<厂商>/<板名>` 确认目录真实存在**——表格链接可能有错
3. **编译 + 烧录 + `list_thread` + 需要的外设能用**

还有一个标记值得注意：`imx6ull-smart`、`cv18xx_aarch64`、`k230`、`qemu-virt64-aarch64 (SMP)` 是带 MMU、有进程隔离的 RT-Thread Smart，算能芯片跑 Smart 的现成 BSP 就在其中。另外 `qemu-vexpress-a9 (SMP)` 就是 `scheduler_mp.c` 多核调度在 QEMU 双核 A9 上跑。

**注意**：表格可能有错误链接（如 Microchip 的 same70 链到 `.git` 对象路径），别只信表格，实际 `ls` 确认。

## 常见误区

把课后题里最容易想偏的点改写成「误区 → 正解」：

- **误区：`rt_hw_board_init()` 只是配配 GPIO，晚点调也行。** 正解：它配好时钟和堆，后面 `rt_show_version` 之后的 timer/scheduler 初始化全靠它；晚调就是 tick 错、malloc 失败。
- **误区：`HEAP_BEGIN` 写死一个 SRAM 地址最省事。** 正解：C 布局是 `text → data → bss → heap → stack`，堆必须从 `__bss_end` 开始；硬编码会踩 bss 或留空洞，不同编译器链接器符号还不一样，要按编译器 `#if` 分支。
- **误区：改了 DTS_TYPE 串口就该跟着变。** 正解：`DTS_TYPE`（0xa0）选的是 dtb，串口终端还受 U-Boot 阶段 OEM 的 `CONSOLE_FLAG`（0x82）控制；两处必须都改，否则「串口分家」。
- **误区：串口配置放设备树一处就够，U-Boot 也能读设备树。** 正解：U-Boot 先跑，此时设备树还没读进来，只能读 eMMC OEM；物理顺序决定配置位置。
- **误区：改了 `data/` 分区内容，OTA 也能生效。** 正解：`/data` 是厂商 SDK 地盘，OTA 会保留它；改了只能完整刷机。
- **误区：`partition32G.xml` 想怎么改就怎么改。** 正解：分区顺序、个数、readonly 属性不能乱动，只改大小。
- **误区：`bm_version` 有输出就说明 BSP 没问题，`/dev/bm*` 不存在是 BM Runtime 的锅。** 正解：先查 `bmrt_setup.service` 的状态和顺序，你的服务要 `After=bmrt_setup.service`。
- **误区：选型只看表格里外设是不是全 ✅。** 正解：还要确认目录真实存在（链接可能错）、编译烧录通过、`list_thread` 正常、实际外设能用——表格只是第一道筛选。
- **误区：RK35 系列也能在 `bsp/` 表里找到对应 BSP。** 正解：RK3588 是跑 Linux 的应用处理器，不在 MCU BSP 表里；产品里 MCU 侧选 STM32/GD32 这类（如 `stm32f407-atk-explorer`，ETH + CAN + SD 全 ✅）。

## 写在最后

三条主线收住这篇：

1. **BSP 的本质是适配层**——MCU 上是几行时钟配置，ARM64 Linux 上是 U-Boot + 内核 + 设备树 + 文件系统 + 刷机包
2. **物理顺序决定配置位置**——U-Boot 先跑，所以串口设在 eMMC OEM；内核后跑，所以串口设在设备树
3. **选型看 🟢 + 外设矩阵 + 实地验证**，别只信表格

## 参考资料

- 素材：BSP 五课笔记，原始文件 `documentation/bsp-learning-notes.md`，未作修改
- 仓库/文档：`bsp/stm32/stm32f103-atk-nano`、`src/components.c`、`bsp/README.md`、算能 BSP-software-doc（BM1688 / CV84X6）
- 站内相关：[《从 C 工程师视角学算能 BM Runtime》](/posts/embedded/bm-runtime-from-c/)、[《从内核机制到产品落地》](/posts/rtos/rt-thread-productization/)
