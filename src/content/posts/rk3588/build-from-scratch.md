---
title: '从零编译 RK3588：BSP、设备树、固件打包与刷机'
published: 2026-12-16
description: '一块拆机板从 WSL2 环境到按下烧写按钮的完整流程：为什么选 vendor 5.10、CC 参数每次 make 都要带、设备树四属性、三种固件形态与 RKFW 打包的两个坑、先备份再刷机，以及上电验收四条命令。'
image: 'https://t.alcy.cc/fj'
tags: [RK3588, 嵌入式Linux, 设备树, 固件]
category: '瑞芯微'
draft: false
lang: 'zh-CN'
---

素材来自「嵌入式心得录」《从零编译 RK3588》，作者用一块 RK3588 / 8 GB / 32 GB 拆机板走完全流程。

先说结论：**这套活最难的从来不是敲命令，而是搞清楚「你在编什么、它会被谁读走」。** 那块板出厂跑 Armbian 6.18，HDMI 采集、MPP 硬编、NPU 三个都开不起来——因为驱动在瑞芯微私有 BSP 里，主线内核没有。所以必须自己用 vendor 5.10 编一套。

## 一、先搞清产出什么

很多人上来就 `git clone`，编到一半才发现不知道自己在干嘛。先把链条摆出来：

```
源码 (BSP 5.10)
  → make          → Image（内核本体）
  → make dtbs     → xxx.dtb（板级硬件描述）
  → make modules  → *.ko（外挂驱动）
  → 装进 rootfs + 改 boot 脚本
  → 分区镜像 / RKFW 整包
  → RKDevTool → eMMC → 开机
```

**一个常见误会：Armbian 体系不用 boot.img。** 它走 `BootROM → loader → u-boot.itb → boot.scr → Image + dtb`，你编出来的东西是往一个 ext4 分区里塞文件，不是打 Android 那种 boot.img。

## 二、环境与清单

**硬件**：目标板 + 12V 电源 + 散热片；一根能走数据的 USB Type-C（刷机口）；USB-TTL 串口模块（3.3 V，本文接 UART7，波特率 1500000）；x86 电脑内存 16 G 及格、32 G 最好，硬盘留 60 G 以上。

**别用虚拟机编译**：RK3588 内核有 3300 多个编译单元，虚拟机磁盘 IO 能把 8 分钟的活拖成 40 分钟。WSL2 直接吃宿主机内存和 SSD。

`.wslconfig` 放 Windows 用户目录，改完 `wsl --shutdown` 重进，用 `nproc` 和 `free -g` 确认生效：

```ini
[wsl2]
memory=16GB
processors=8
swap=4G
swapFile=D:/WSL/wsl_swap.vhdx
networkingMode=mirrored
dnsTunneling=true
autoMemoryReclaim=gradual
sparseVhd=true
```

依赖包一次装完：`build-essential bc bison flex libssl-dev libncurses-dev device-tree-compiler python3 python3-pip git curl rsync libelf-dev dwarves kmod cpio binutils-aarch64-linux-gnu gcc-12-aarch64-linux-gnu g++-12-aarch64-linux-gnu`。

各自为什么：`bc/bison/flex` 给 Kconfig 解析和头文件生成，`libssl-dev` 给签名模块，`libncurses-dev` 给 `make menuconfig`，`device-tree-compiler` 就是 dtc，`dwarves` 提供 BTF 需要的 `pahole`，`cpio/kmod` 给 initramfs 与 depmod。

**源码必须放 WSL 内部（`/home/...`），不要放 `/mnt/d/`。** 跨文件系统会让 git、find、编译慢一个数量级，而且符号链接会丢。Windows 上只放产物和工具。

## 三、拿到瑞芯微 BSP

仓库是 `github.com/rockchip-linux/kernel`，分支选择很关键：

- `develop-5.10`：最成熟、SDK 默认，**本文用它**——rknpu 0.9.8、MPP 全套编解码、rkcif + CSI D-PHY、rga3 双核默认编进内核
- `develop-6.1`：尝鲜可用，驱动少一些
- `develop-6.6` / `6.12`：更新

四个配套仓库要版本对齐：`rockchip-linux/mpp`（硬编解码库）、`airockchip/librga`（2D 加速）、`airockchip/rknn-toolkit2` + `rknn_model_zoo`（NPU 模型转换）、`rockchip-linux/rkbin`（bl31、DDR 初始化、loader 等预编译二进制）。

**国内网络**：实测 `github.com`、`api.github.com`、`codeload.github.com` 可通，`raw.githubusercontent.com` 在 TCP 层被拦。**别用 `git clone` 拉大仓库**，会停在 0 字节；改走 tarball + 代理：

```bash
curl -fL -o kernel.tar.gz \
  "https://gh-proxy.org/https://codeload.github.com/rockchip-linux/kernel/tar.gz/refs/heads/develop-5.10"
gzip -t kernel.tar.gz && echo OK     # 代理偶尔给 0 字节空文件，先验
tar xzf kernel.tar.gz
```

注意：`gh-proxy.org` 是实测唯一稳定的前缀；`gh-proxy.com` 名字很像，但会返回 200、Content-Length 也正确，正文却是 0 字节。

## 四、源码认路

vendor 树 1.4 GB，其实只需要认五个位置：

```
arch/arm64/boot/dts/rockchip/   设备树全在这
arch/arm64/configs/rockchip_defconfig   默认配置
drivers/rknpu/                  NPU 驱动
drivers/video/rockchip/{mpp,rga,rkcif}/  编解码、2D、采集
drivers/media/i2c/lt6911c.c     HDMI→MIPI 桥片驱动
Makefile                        版本号与 CC 改写
```

三个判断技巧：

1. **想知道某硬件有没有驱动**：拿 dts 里的 `compatible` 字符串 `grep -r` 全树，有 `of_match_table` 命中就是有
2. **想知道某功能开没开**：去 `.config` 查对应 `CONFIG_xxx`
3. **想加一块新板**：抄同 SoC 的 dts，改内存与外设，加进 Makefile——就这三步

## 五、第一次编译

生成配置：**所有 `make` 都必须带这三个变量**。

```bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- \
     CC=aarch64-linux-gnu-gcc-12 rockchip_defconfig
```

**第一次必踩的坑**：漏掉 `CC=aarch64-linux-gnu-gcc-12`，报 `scripts/gcc-wrapper.py: aarch64-linux-gnu-gcc: unknown assembler invoked`。原因是 vendor 树把 `CC` 改写成「编译器 + 参数」两段，而 `scripts/Kconfig.include` 的版本探测只认单段命令。

生成后自检一下，很多人以为要手动开的东西其实早就开着：

- `CONFIG_ROCKCHIP_RKNPU=y` —— NPU 默认开
- MPP 全套 `=y` —— VENC / VDEC / RGA / VDPP 都在
- `CONFIG_VIDEO_ROCKCHIP_CIF=y` —— 采集链路就绪
- `CONFIG_VIDEO_LT6911C` **未开** —— 要手动打开

`.config` 里约 2000 项为 `=y`、3600 项 not set。编 Image：

```bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- \
     CC=aarch64-linux-gnu-gcc-12 -j8 Image
strings arch/arm64/boot/Image | grep "Linux version"
grep lt6911c System.map | wc -l
```

8 核 16 G 实测 3300 多个编译单元、8 分 45 秒，产出 `Image` 约 36 MB。`strings` 看到 `Linux version 5.10.252 ... aarch64-linux-gnu-gcc-12 12.3.0` 说明编对了；`System.map` 里有符号说明驱动真进去了。

## 六、设备树：硬件怎么「告诉」内核

一句话：**内核代码是通用的，设备树是这块板专属的说明书。** 同一份 Image 能跑在一百块 RK3588 板上，靠的就是换 dtb。

```
.dts  →  cpp 预处理 + dtc 编译  →  .dtb  →  开机交给内核  →  /proc/device-tree/
```

板级 dts 干三件事：`#include` SoC 骨架 / 电源芯片 / Linux 外设；写 `model` 与 `compatible`；在 `&i2c5`、`&uart7` 这些节点上挂外设或调 pinmux。

四个属性必须看懂：

| 属性 | 作用 | 写错的后果 |
| --- | --- | --- |
| `compatible` | 驱动匹配的唯一钥匙，对应驱动 `of_match_table` | 驱动根本不 probe |
| `status` | `okay` 才 probe，默认 `disabled` | 节点在但设备不存在 |
| `pinctrl-0` | 引脚复用 | 驱动加载成功但没信号 |
| `graph` / `endpoint` | 摄像头、HDMI 桥片的双向链路 | 链路建不起来 |

新板加进编译：

```bash
cp rk3588-xxx.dts arch/arm64/boot/dts/rockchip/
# 在同目录 Makefile 里加：dtb-$(CONFIG_ARCH_ROCKCHIP) += rk3588-xxx.dtb
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- \
     CC=aarch64-linux-gnu-gcc-12 -j8 dtbs
```

**编过不等于对。** 用 `scripts/dtc/dtc -I dtb -O dts xxx.dtb -o out.dts` 反编译回来核对，再脚本化确认各节点 `status = "okay"`、没有两个节点抢同一 GPIO。

三个坑：

1. `dtc -W all` 老版本不认，别用
2. 直接 `dtc -I dts` 编 `.dts` 会报语法错——`#include` 没过 cpp，**必须走 `make dtbs`**
3. dtb 里通常**没有 `/memory` 节点**，内存容量是 U-Boot 启动时注入的；拿这个怀疑自己编错了会白折腾半天

## 七、驱动进内核与编模块

开机就要用、跟采集链路强相关的驱动，**选编进内核**，省掉启动顺序和依赖的麻烦。

以 LT6911C 为例：驱动 `drivers/media/i2c/lt6911c.c` 1535 行，本来就在树里；`Kconfig` 第 374 行有 `VIDEO_LT6911C` 开关，但 defconfig 没开（只开了 LT6911UXC/UXE）；`.config` 里是 `# CONFIG_VIDEO_LT6911C is not set`。

三条打开路径任选：`make menuconfig` 交互选；直接改 `.config` 那行成 `=y`；或写进 `arch/arm64/configs/rockchip_defconfig` 一劳永逸。

改完重编 Image，验货比看日志快：`grep lt6911c System.map | wc -l` 应有一批符号；`strings Image | grep -c "lontium,lt6911c"` 应为 1。

**反直觉的现实：驱动在树里 ≠ 硬件能用。** 设备树里还得有对应节点、`status` 得 okay、复位 GPIO 和供电得对——三者齐了，开机日志才有 `probe success`。

模块：

```bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- \
     CC=aarch64-linux-gnu-gcc-12 -j8 modules
make INSTALL_MOD_PATH=/path/to/rootfs INSTALL_MOD_STRIP=1 modules_install
```

**实测坑**：GCC 12 编 `bcmdhd` 会在 `wl_android.c` 触发 `-Werror=address`，整个 modules 目标中断。这块板用不到博通 WiFi，关掉 `CONFIG_BCMDHD`、`CONFIG_WL_ROCKCHIP` 即可，3 分钟跑完只产出 4 个 `.ko`。

还有一个采购阶段的结论：vendor 5.10 树里**没有 MT7921/MT7921U 驱动**（mediatek 目录下只有 mt76 和 mt7601u）。这块板的无线模块正好是 MT7961，所以在 vendor 内核上无线不可用，只能走有线。**买板前先查驱动，能省一晚上瞎折腾。**

## 八、三种固件形态与 RKFW 打包

编完一堆文件，先认清每个是什么：`Image` 是裸内核（无头，`booti` 直接引导）、`System.map` 符号表、`xxx.dtb` 必须与 Image 配套、`*.ko` 装进 rootfs 的 `/lib/modules/<版本>/`、`.config` 配置快照要存档、`boot.scr` 是 mkimage 打包的 U-Boot 脚本、`armbianEnv.txt` 放分区/设备树/控制台参数。

| 固件形态 | 内容 | 怎么刷 |
| --- | --- | --- |
| raw 整盘 `.img` | 带 GPT 的完整磁盘镜像 | `dd` 写 SD 卡；**RKDevTool「升级固件」加载会报错**（文件头不对） |
| 分区镜像套件 | parameter.txt + loader + uboot + boot + rootfs | 「下载镜像」页签按扇区落盘，最稳、最好排错 |
| RKFW 整包 `update.img` | 一个文件搞定全部 | 「升级固件」页签，私有格式，需 AFPTool + RKImageMaker 生成 |

打包目录：

```
pack/
├── parameter        ← parameter.txt 改名，不能带 .txt
├── package-file     ← 分区名与文件名映射
├── uboot.img
├── boot.img
└── rootfs.img
```

`package-file` 里的分区名必须和 `parameter` 完全一致，尤其 `boot:bootable` 不能写成 `boot`。

```bash
AFPTool.exe -pack pack\ rkaf.img
RKImageMaker.exe -RK3588 loader.bin rkaf.img update.img -os_type:androidos
```

**两个必踩的坑**：漏 `-os_type:androidos` 会报 `Get image version failed`，跟固件内容无关；`package-file` 把 `boot:bootable` 写成 `boot`，分区地址会变成 `0xffffffff`，刷进去就是错位。

**包头里决定成败的字段是 `chip`**：它不是数字枚举，是芯片名的 ASCII。老工具 `rk2918_tools/img_maker` 会写死 `0x50`，RKDevTool 读成「RK29」——包没坏，只是这条信息错了；官方 RKImageMaker 传 `-RK3588` 会写字符串 `"3588"`。

打完先验三个数再动手：文件大小、包头字段、各分区 MD5。尾部 32 字节是 MD5，`image = 0x8ca26 + image_len + 32`；`naddr` 必须与 parameter 的扇区一致（`0x4000` / `0x8000` / `0x108000`）。

## 九、刷机、备份与验收

**先确定刷机口。** RK3588 只有一个控制器能被当成设备口，判断方法是看设备树而不是丝印：

```dts
&usbdrd_dwc3_0 {
    dr_mode = "peripheral";   /* 这个才是刷机口 */
};
```

再对照同一控制器上挂的 Type-C PD 芯片确定是哪个座子；板上其他 USB-A 都是 host，插上只会被认成 U 盘。

进入烧写模式三种方式：`LOADER`（正常上电，U-Boot 主动起 rockusb，工具显示「发现一个 LOADER 设备」，**先试这个**）；`MASKROM`（断电按住 RECOVERY/MASKROM 键或短接测试点再上电）；兜底是串口打断启动，在 U-Boot 敲 `rockusb 0 mmc 0`。

两个页签：`升级固件` 选 `update.img`，加载后应显示固件版本、Loader 版本、**芯片信息 RK3588**——最后这项对了才算包头合格；`下载镜像` 加载 `parameter.txt`，自动列出 loader/uboot/boot/rootfs 四行，逐行指定文件，**这条路不依赖私有头，是排错首选**。点执行后先下 loader 再写分区，全程 3–8 分钟；中断了重新进模式再来一次即可。

反常识细节：RKDevTool 后台会调 `RKImageMaker -unpack` 解析固件，可能报 `Check ... failed` 而主界面仍能正常读头。**判断能不能刷，看主界面读出的芯片信息，别被那行红字吓退。**

**顺序很重要：先备份，再刷机。**

| 层级 | 做法 | 覆盖什么 |
| --- | --- | --- |
| 整盘 dump | 「高级功能 → 导出镜像」，起始扇区 0、扇区数取「读取 Flash 信息」的总扇区数 | GPT/loader/uboot/boot/rootfs，连你自己装的包和改的配置都在；32 G 约 29 GiB，USB3 十几分钟 |
| 分区级 | 按扇区范围导 boot（32768 / 1046528 → 511 MB）、rootfs（1081344 / 6142976 → 2.9 GB）、uboot（16384 / 16384 → 8 MB） | 数字来自 parameter.txt 的 CMDLINE，恢复时放回「下载镜像」页签 |
| 文件级 | `tar czf - --exclude=/proc ... /etc /root /home /opt /usr/local \| ssh pc "cat > backup.tgz"` | 配置与用户数据 |

**两件别做的事**：一是在运行中的板子上 `sudo dd if=/dev/mmcblk0` 往自己盘里写——文件系统活着，dump 出来是脏的；二是把备份存在同一块 eMMC 或 SD 卡上——刷坏时那块盘正是要救的对象。备份完立刻 `file`、`e2fsck -n`、`mount -o loop,ro` 校验，别等 30 GB 跑完才发现是空文件。

刷完重启接串口，先敲四条再跑业务：

```bash
uname -a                                   # 版本号是不是你编的 5.10.252
ls /dev/mpp_service                        # 存在 = MPP 硬编可用
cat /sys/kernel/debug/rknpu/version        # 有输出 = NPU 活了
ls /dev/video*                             # rkcif 节点 = 采集链路通
dmesg | grep -i lt6911                     # 桥片 probe 是否成功
```

| 现象 | 原因与对策 |
| --- | --- |
| `unknown assembler invoked` | 漏 `CC=aarch64-linux-gnu-gcc-12`，所有 make 都要带 |
| modules 挂在 bcmdhd | GCC 12 的 `-Werror=address`，关 `CONFIG_BCMDHD`、`CONFIG_WL_ROCKCHIP` |
| 驱动编进去但硬件不工作 | dts 的 `status` 没 okay、`pinctrl` 写错或复位 GPIO 极性反了，看 dmesg |
| RKDevTool 加载 raw .img 失败 | raw 是 GPT 磁盘镜像，换分区套件或打 RKFW |
| 整包显示「芯片信息 RK29」 | 老工具把 chip 写成 `0x50`，换官方 RKImageMaker + `-RK3588` |
| `Get image version failed` | 少传 `-os_type:androidos` |
| `make -j8` 被 Killed | WSL 内存不足，`.wslconfig` 改 16 GB 或降 `-j4` |
| `dtc` 编 `.dts` 报语法错 | `#include` 没过 cpp，走 `make dtbs` |

## 写在最后

这套流程真正花时间的不是编译，而是**判断**：这块板能不能用私有驱动、这个驱动在不在树里、这个包头字段对不对。命令是死的，判断是活的。

等你看到 `/dev/mpp_service` 出现、`dmesg` 里桥片 `probe` 成功的那一刻，一块几百块的拆机板就真的变成了能采集、能硬编、能推理的机器。

## 参考资料

- 原文：[从零编译 RK3588 — 亮（嵌入式心得录）](https://mp.weixin.qq.com/s/a-e5s5nJVFc7Sw-fLGPR4w)
- 站内相关：[《嵌入式 Linux 启动流程精读》](/posts/linux/boot-flow/)、[《编译支持 RK3568 硬编码的 ffmpeg》](/posts/rk3588/ffmpeg-mpp/)、[《CMake 交叉编译构建系统精读》](/posts/rt/cmake-cross-compile/)
