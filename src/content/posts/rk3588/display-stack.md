---
title: Linux 显示软件栈精读：fbdev、DRM、KMS 与 Qt/Weston/SDL 各在哪一层
published: 2026-12-03
description: '精读 txp《Linux 显示软件栈怎样分层》：七个名字的层次对照、数据路径与控制路径、fbdev 的 fb_info/fb_ops 与用户态访问、DRM/KMS 的对象与 Atomic、fbdev emulation 是否全帧拷贝、Qt/Weston/SDL/kmscube 的后端选择、三条典型路径与十一条误区。'
image: 'https://www.dmoe.cc/random.php?p=8ba1e4e3'
tags: [DRM, KMS, fbdev, Rockchip, 显示, 架构]
category: '瑞芯微'
draft: false
lang: 'zh-CN'
---

瑞芯微分类的显示篇又添一员，这篇是 txp 系列的**总览地图**——[《DRM/KMS 精读》](/posts/rk3588/drm-kms/)讲对象、[《显示硬件全景》](/posts/rk3588/rv1126b-display/)讲分工、[《图层合成》](/posts/rk3588/layer-blend/)讲参数、[《屏幕为什么撕裂》](/posts/rk3588/tearing/)讲时序，而这篇回答最开始的那个问题：**fbdev、DRM、KMS、Qt、Weston、SDL、kmscube，到底谁是谁**。观点归原作者，原文见文末。

## 一、七个名字，三个层次

| 名称 | 所属层次 | 解决什么 | 典型接口/对象 |
| --- | --- | --- | --- |
| fbdev | 内核 framebuffer 子系统 / 用户接口 | 用简单方式访问一块 framebuffer | `/dev/fb0`、`fb_info`、`fb_ops` |
| DRM | Linux 图形与显示子系统 | 图形内存、显示设备、同步、共享 | `/dev/dri/cardN`、GEM、PRIME、DMA-BUF |
| KMS | **DRM 的显示模式设置部分** | 管理输出、图层、CRTC、模式与提交 | Framebuffer、Plane、CRTC、Atomic |
| Qt | 用户空间应用框架 | UI 绘制、窗口、应用逻辑 | QPA、EGLFS、Wayland、X11 |
| Weston | 用户空间 Wayland Compositor | 收 Client Surface、合成、输出 | Wayland protocol、DRM backend |
| SDL | 用户空间多媒体/窗口库 | 输入、窗口、渲染、平台适配 | KMSDRM、Wayland、X11 |
| kmscube | 用户空间测试程序 | 验证 EGL/GBM/DRM/KMS 通路 | libdrm、GBM、EGL |

**不要理解成 `fbdev → DRM → KMS → Qt` 这样一条串行流水线**（这是全文最重要的一句）。正确的模型是：应用选一个后端，后端再去用 fbdev 或 DRM/KMS 这些内核接口。

在 RV1126B 上，真正从 DDR 取像素、扫描输出的是 **VOP**；DRM/KMS 只负责组织和提交显示状态。

## 二、一张栈图，两条路径

```text
用户空间：Qt / Weston / SDL / kmscube / 自定义程序
   │  （各自选后端）
   ├── 传统 fbdev ABI  /dev/fb0 ──► fbdev core ──┐
   └── DRM UAPI /dev/dri/cardN ──► DRM Core / KMS ┤
                                                  ▼
                                          Rockchip DRM 驱动
                                                  │
                                              RV1126B VOP
                                                  │
                                            MIPI DSI Host → D-PHY → Panel
```

同一块 VOP/DSI 不会因为同时出现 `/dev/fb0` 和 `/dev/dri/card0` 就变成两套硬件——`/dev/fb0` 可能来自原生 fbdev 驱动，也可能是 DRM 通过 **fbdev emulation** 提供的兼容入口。

更值得记住的是**两条路径要分开看**：

- **像素数据路径**（图从哪来）：Camera/GPU/RGA/Decoder/CPU 产生的 buffer（GEM/DMA-BUF）→ DRM Framebuffer → Plane → VOP 取数缩放合成 → DSI → D-PHY → Panel
- **控制路径**（状态怎么配）：设备树与设备模型 → probe/component bind/DSI attach → 建立 DRM 设备与 KMS 对象 → Atomic Check/Commit → VOP/Bridge/Host/PHY 回调 → Panel 初始化与背光

这条区分直接决定调试思路：**`/dev/dri/card0` 存在只说明 DRM 设备注册成功，不代表 VOP 在扫描图像；背光亮了也不代表 DSI 链路正常。**

## 三、fbdev：一块 buffer 的极简抽象

它出现的理由很朴素：早期嵌入式显示只需要"应用往一块内存写像素，控制器周期性读出来"。如果每个应用都直接操作寄存器，就会出现应用绑定 SoC、换硬件就要重写的问题。fbdev 把这些收进内核，向上给统一的 `/dev/fbN`。

四个核心结构：

| 结构 | 作用 |
| --- | --- |
| `fb_info` | 描述一个 framebuffer 设备：`fbops`、`var`、`fix`、`screen_base`、`screen_size` 与驱动私有数据 |
| `fb_ops` | core 调到底层驱动的操作集：`fb_check_var`、`fb_set_par`、`fb_pan_display`、`fb_mmap`、绘图回调 |
| `fb_var_screeninfo` | 可变参数：xres/yres、虚拟分辨率、bpp、位域、offset、时序 |
| `fb_fix_screeninfo` | 固定属性：`smem_len`、`line_length`、type、visual |

**一个必踩的坑**：`line_length` 未必等于 `xres × 每像素字节`——驱动可能做行对齐。算地址必须用它，不能假设紧密排列（这就是[《图像内存布局》](/posts/linux/pixel-layout/)里 pitch 的 fbdev 版本）。

注册流程：probe → 分配 `fb_info` → 填 `fb_ops`/`var`/`fix` → 关联显存 → `register_framebuffer()` 注册出 `/dev/fb0`。

用户态用法固定三步：`open()` → `FBIOGET_FSCREENINFO` / `FBIOGET_VSCREENINFO` 两个 ioctl → `mmap()` 映射 `smem_len`，然后按 `base + y*line_length + x*bytes_per_pixel` 写像素（仅线性单平面格式成立）。

三条能力边界必须清楚：

1. **mmap 只是把内核 buffer 映射进进程地址空间**；画面变化是因为显示控制器在持续扫描它
2. 它**不等于双缓冲**，也不提供 VBlank 同步或 buffer 所有权管理——写快了照样撕裂
3. 它能胜任 Logo、fbcon、旧应用兼容、简单页翻转；但表达不了多 Plane 组合、多 CRTC/Connector 拓扑、跨设备 buffer 共享同步、Format Modifier 与 Atomic modeset

## 四、DRM：不等于 KMS

DRM 是更大的框架，包含 KMS（显示模式与管线）、GEM（图形内存对象）、PRIME/DMA-BUF（跨设备共享）、Fence/Sync（访问顺序与完成），以及 Render Node。**KMS 只是其中管显示的那一块。**

两个节点别混：

- `/dev/dri/cardN`：DRM primary node，提供 KMS 控制与设备 ioctl——枚举资源、设 mode、创建/导入 framebuffer、提交 Atomic State
- `/dev/dri/renderD*`：面向无 modeset 权限的渲染客户端；是否出现取决于驱动能力，**纯显示控制器驱动可以只有 KMS 而没有 render node**，别把 `renderD128` 当成必然存在

分工也很清晰：**DRM Core** 提供设备与文件操作框架、ioctl 分发、KMS 对象模型、Atomic State 管理、VBlank/显示事件、GEM/PRIME 通用接口与 Bridge/Panel/fbdev 等 helper；**SoC 厂商驱动**负责注册 DRM Device、初始化 mode_config、创建 Plane/CRTC/输出链路对象、声明能力限制、实现 Atomic Check/Commit 回调、把软件状态写进寄存器并管时钟中断 IOMMU。

对 RV1126B 就是：**Rockchip DRM 把 KMS 状态落到 VOP，应用不该直接碰 VOP 寄存器。**

## 五、KMS：七个对象与一次提交

为什么要把"图像内存、图层、时序、输出路由、连接端"拆成多个对象？因为现代硬件要同时显示视频与 UI、多图层、裁剪缩放、调层级透明度、管分辨率刷新率、支持多输出。

| 对象 | 职责 | 别混淆成 |
| --- | --- | --- |
| `drm_framebuffer` | 描述一张图像的布局：FourCC、宽高、各 plane 的 pitch/offset、modifier、底层 GEM | 传统 fbdev 的 framebuffer（不同抽象） |
| `drm_plane` | 图层的源：`FB_ID`、`SRC_*`、`CRTC_*`、`zpos`、`alpha`、`rotation` | 硬件 Window（驱动把 VOP Window/Area 注册成 Plane） |
| `drm_crtc` | 显示控制管线：mode、Active、VBlank、Page Flip Event、Atomic 开关 | VOP 时序发生器（密切相关但是软件对象） |
| Encoder | CRTC 到输出路径的路由抽象 | DSI Host IP |
| Bridge | 链路中的桥接/传输模块，可串联 | — |
| Connector | 向用户态暴露的连接端与模式 | 物理 FPC 座 |
| Panel | 通过 `drm_panel` helper 提供面板控制与模式 | EDID 设备（固定 DSI 屏的模式常来自 Panel 驱动或设备树 timing） |

一次完整提交：

```text
打开 /dev/dri/cardN
 → 枚举 Connector / CRTC / Plane 与可用 Mode
 → 建 GEM/Dumb Buffer 或导入 DMA-BUF
 → 用 framebuffer ioctl 描述成 DRM Framebuffer
 → 构造 Atomic Request 设置各对象状态
 → （推荐）DRM_MODE_ATOMIC_TEST_ONLY 试算
 → 正式 Atomic Commit
 → 驱动更新硬件、VOP 开始扫描新 FB
 → 按提交方式等 Page Flip / VBlank / Fence
```

**应用全程只提交状态**，不搬像素——搬像素的是 VOP。

## 六、fbdev 与 DRM 怎么共存

`/dev/fb0` 有两种来源：

- **原生 fbdev 驱动**：自己管 `fb_info`、显存与硬件操作，直接对接显示控制器
- **DRM fbdev emulation**：硬件仍归 DRM 管，fbdev helper 只是在 DRM/KMS 上包一层传统 ABI，供 fbcon、旧应用和启动 Logo 用——**不是把 DRM 退化，也不是另造一套 VOP 驱动**

Rockchip `develop-6.1` 的顺序证明了依赖关系：`rockchip_drm_bind()` 里先 `drm_dev_register()` 注册 DRM 设备，**之后**才 `rockchip_drm_fbdev_init()`。

几个关键函数：

- `rockchip_drm_fbdev_init()`：检查 `num_crtc`/`num_connector` 有效 → 分配 `drm_fb_helper` → `drm_fb_helper_prepare()` → `drm_fb_helper_init()` → `drm_fb_helper_initial_config()`
- `rockchip_drm_fbdev_create()`：按 bpp 算每像素字节、设 width/height/pitch/格式 → `rockchip_gem_create_object()` 建 GEM → `drm_fb_helper_alloc_fbi()` 分配 `fb_info` → `rockchip_drm_framebuffer_init()` 建 DRM FB → 设 `fbops` 并填 `screen_base`/`screen_size`/`smem_len`
- `rockchip_fbdev_mmap()`：直接从 private data 取 `fbdev_bo` 调 `drm_gem_mmap_obj()`

所以 `/dev/fb0` 背后就是 DRM 的 GEM buffer，不是独立显存；用户 mmap `/dev/fb0` 映射到的正是那块 GEM object。绘图回调则复用 `DRM_FB_HELPER_DEFAULT_OPS`（`drm_fb_helper_cfb_fillrect/copyarea/imageblit`）。

**关于「是否必然全帧拷贝」**：从这条 mmap/绘图基础路径看，创建 GEM 后直接映射，**没有**「先写独立 fbdev buffer 再整帧复制到 DRM buffer」的必然步骤；但也不能只凭 emulation 这个名字下结论——是否发生额外拷贝取决于具体配置、绘图操作、buffer 类型与 CPU 映射，更不能推广到所有平台的所有 helper 实现。

## 七、用户空间的四个角色

**Qt**：应用框架，不是显示驱动。靠 **QPA** 选平台插件：

- **EGLFS**：嵌入式无合成器环境；用 KMS/GBM 后端时输出走 DRM/KMS，渲染走 EGL/GLES 与 GPU
- **Wayland**：作为 Client 把 surface 交给 compositor，**不直接访问 `/dev/dri/card0`**
- **X11**：作为 X Client，由 X Server 管窗口与显示

所以「Qt 一定直接操作 DRM/KMS」是错的——必须先看 QPA 插件和运行环境。

**Weston**：Wayland 的参考 **Compositor**，不是普通 UI 应用。它接收多个 Client 的 surface、管位置层级、决定哪些要合成、用 renderer 合成**或满足条件时直接 scanout**，再经 backend（如 DRM backend）提交给显示设备。是否用 GPU 合成、能否直扫、占几个硬件 Plane，取决于 renderer、buffer 格式、modifier、Plane 能力与驱动支持。

**SDL**：跨平台多媒体/窗口库，按构建选项和运行环境选 video backend——KMSDRM 直连 DRM/KMS，Wayland 则交给 compositor。

**kmscube**：DRM/KMS + GBM + EGL 的示例与测试客户端，用来验证设备能否打开、Connector/CRTC/Plane 是否可用、GBM 能否建 buffer、EGL 能否建上下文、结果能否显示。**但它跑失败不能直接证明 VOP 或 Panel 驱动有问题**——也可能是 GPU 驱动、EGL、GBM、权限、格式/modifier 或运行环境。

## 八、三条典型路径

| 路径 | 链路 | 适用 |
| --- | --- | --- |
| 传统 fbdev 应用 | `open /dev/fb0` → ioctl/mmap → fbdev core → 原生驱动或 emulation → VOP | 旧应用、Logo、简单 UI |
| 直接 DRM/KMS | kmscube/自写 Client → libdrm → `cardN` → GEM/FB → Plane State → Atomic → VOP | 需要多图层、原子提交的嵌入式程序 |
| Wayland 桌面 | Qt/SDL Client → Wayland IPC → Weston → DRM backend → KMS → VOP | 带窗口管理的产品界面 |

三条路径最终可能用同一套 VOP/DSI 硬件，但**用户空间接口、buffer 管理、合成策略、同步机制完全不同**。

## 九、板端怎么确认真实路径

```bash
ls -l /dev/fb* /dev/dri/          # 有哪套入口
fbset -i                          # fbdev 的分辨率/虚拟分辨率/bpp/line_length/smem_len
modetest -M rockchip -c -e -p     # Connector/CRTC/Plane 与当前 Mode
cat /sys/kernel/debug/dri/0/state # 当前 KMS 状态
dmesg | grep -Ei "drm|rockchip|vop|fbdev|fb0|framebuffer"
```

dmesg 里重点看六件事：Rockchip DRM Master bind 是否成功、`drm_dev_register()` 是否成功、`rockchip_drm_fbdev_init()` 是否执行成功、fbdev helper 是否注册了 framebuffer、有没有 Connector/Panel attach 或 mode 获取失败、有没有 `-EPROBE_DEFER`。

fbdev 参数也可以直接用 ioctl 读：`FBIOGET_FSCREENINFO` / `FBIOGET_VSCREENINFO` 拿到 visible / virtual / bpp / `line_length` / `smem_len`。

## 十、源码阅读地图

| 文件 | 关注点 |
| --- | --- |
| `rockchip_drm_drv.c` | `rockchip_drm_bind()`、`drm_dev_register()`、`rockchip_drm_fbdev_init()`、lastclose、unbind |
| `rockchip_drm_fbdev.c` | `fbdev_init`、`fbdev_create`、mmap、fb_ops |
| `rockchip_drm_fb.c` | `rockchip_drm_framebuffer_init()` |
| `rockchip_drm_gem.c` | GEM 创建、mmap、DMA/PRIME |
| `rockchip_drm_vop.c` | Plane/CRTC、Atomic、scanout |
| `drm_fb_helper.c` | fb_info 创建、初始配置、注册与恢复 |
| `fbdev/core/fbmem.c` | `/dev/fbN` 的通用文件操作入口 |
| `fbdev/core/fbcon.c` | 文本控制台怎么画到 fbdev |

初始化主线记住一条就够了：**DRM 设备与 KMS 对象先建立，fbdev 兼容层最后初始化**。

```text
drm_dev_alloc → drmm_mode_config_init → rockchip_drm_mode_config_init
 → component_bind_all → drm_vblank_init → rockchip_drm_init_iommu
 → drm_dev_register → rockchip_drm_show_logo → rockchip_drm_fbdev_init
```

## 十一、十一条误区（精选九条）

| 错误理解 | 正确理解 |
| --- | --- |
| fbdev/DRM/KMS 是三种并列驱动 | DRM 是子系统，KMS 是其显示部分，fbdev 是传统接口 |
| KMS 独立于 DRM | KMS 是 DRM 的一部分 |
| `/dev/fb0` 一定是原生 fbdev | 也可能来自 DRM fbdev emulation |
| `/dev/dri/card0` 就是 GPU | 它是 DRM primary node，可能对应显示控制器或 GPU |
| Qt 一定直接操作 VOP | 通过 QPA 与图形后端间接调用 |
| Weston 是普通 UI 应用 | 它是 Wayland Compositor |
| kmscube 是桌面合成器 | 它是 DRM/KMS 测试客户端 |
| fbdev mmap 就是双缓冲 | 只是映射内存，不提供同步与所有权 |
| 有 DRM card 就能点亮屏幕 | 还需要 Connector/Mode、Atomic、VOP、DSI、PHY、Panel 都对 |

## 写在最后

六条结论收一下：

1. fbdev 是传统接口，**不等于**一套独立显示硬件
2. DRM 是大框架，KMS 是其中的显示模式管理部分
3. **DRM Framebuffer 与 fbdev framebuffer 不是同一个抽象**
4. DRM fbdev emulation 让 `/dev/fb0` 复用 DRM/GEM/KMS 的资源
5. Qt/Weston/SDL/kmscube 的路径由各自后端决定
6. RV1126B 真正做 scanout 的硬件仍然是 VOP

把站内五篇连起来读，显示链路就完整了：本篇是**地图**（谁在哪层）→ [DRM/KMS](/posts/rk3588/drm-kms/)（对象怎么组织）→ [硬件全景](/posts/rk3588/rv1126b-display/)（哪颗模块干什么）→ [图层合成](/posts/rk3588/layer-blend/)（参数怎么配）→ [撕裂](/posts/rk3588/tearing/)（时序怎么对）。再往下一层是[图像内存布局](/posts/linux/pixel-layout/)，往上一侧是应用怎么用。

## DRM 系列导航

[显示软件栈](/posts/rk3588/display-stack/) · [对象边界](/posts/rk3588/drm-object-boundaries/) · [驱动与点屏](/posts/rk3588/drm-kms/) · [图层合成](/posts/rk3588/layer-blend/) · [Atomic 提交](/posts/rk3588/drm-atomic/) · [节点与权限](/posts/rk3588/drm-card-render/) · [文件上下文与控制权](/posts/rk3588/drm-file-context-master/) · [屏幕撕裂](/posts/rk3588/tearing/) · [调试工具](/posts/rk3588/drm-debug-tools/) · [RV1126B 硬件](/posts/rk3588/rv1126b-display/)

## 参考资料

- 原文：[fbdev、DRM、KMS 与图形应用：Linux 显示软件栈怎样分层？ — txp@飞一样的成长（微信公众号）](https://mp.weixin.qq.com/s/CZjKfPXsXz0oCE6Ih2TaAw)
- 原文基于 Rockchip `develop-6.1`（RV1126B）源码
- 站内相关：[《Rockchip DRM/KMS 精读》](/posts/rk3588/drm-kms/)、[《RV1126B 显示硬件全景精读》](/posts/rk3588/rv1126b-display/)、[《DRM/KMS 图层合成精读》](/posts/rk3588/layer-blend/)、[《屏幕为什么撕裂精读》](/posts/rk3588/tearing/)、[《图像内存布局精读》](/posts/linux/pixel-layout/)
