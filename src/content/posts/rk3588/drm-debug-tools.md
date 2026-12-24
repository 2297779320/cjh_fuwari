---
title: 'RK3588 DRM 调试工具速查：modetest、drm_info、IGT 与内核侧三件'
published: 2026-12-07
description: '一份能照着敲的清单：六件工具各管哪一段、modetest 的七个参数与先查再设的顺序、drm_info 怎么看 Plane 的格式与 Modifier、IGT 的 SKIP 为什么不算通过、trace-cmd 与 drm.debug=0x14 怎么配合，以及 debugfs 的 state 文件与五步排查顺序。'
image: 'https://t.alcy.cc/fj'
tags: [DRM, KMS, 调试, modetest, RK3588]
category: '瑞芯微'
draft: false
lang: 'zh-CN'
---

素材来自 saltfish《Linux 多媒体进阶之旅（九十二）：DRM 调试工具集》，平台是 RK3588。

前几篇讲的是对象是什么、怎么合成；这篇换个方向——**屏幕上没东西的时候，用什么把它们查出来。** 典型场景：RK3588 接 HDMI 黑屏，你怎么知道是 Connector 没识别、模式没设上、Plane 没挂 Framebuffer，还是事件没投递。

## 一、六个工具，各管一段

先分清用户空间和内核空间这条分界：左边是「查资源、做测试」，右边是「看运行状态」。

| 工具 | 职责 | 拿到什么信息 | 什么时候用 |
| --- | --- | --- | --- |
| `modetest` | 查询资源、验证显示配置 | Connector、CRTC、Plane 及测试画面 | 想先排除「硬件到底认不认这块屏」 |
| `drm_info` | 查询设备能力与对象属性 | FourCC、Modifier、Atomic 属性 | 想知道这张 Plane 到底支持什么格式 |
| IGT | 执行 DRM/KMS 功能测试 | 通过 / 失败 / 跳过 | 怀疑驱动本身有问题，而不是配置写错 |
| DRM Trace | 跟踪 ioctl 与内核事件 | 调用返回值、VBlank 时间戳 | 画面不动、事件不来 |
| `drm.debug` | 控制分类调试日志 | KMS、Atomic 与驱动日志 | 需要看内核为什么拒绝了这次提交 |
| `debugfs` | 读取内核调试状态 | 当前显示配置与驱动内部信息 | 提交成功了但屏上不对，要看最终状态 |

DRM Trace 在具体环境里常由 `strace`、`trace-cmd` 或 tracefs 提供，`drm.debug` 走内核参数，同名脚本由对应工具包或厂商提供——**名字一样，实现不一定一样。**

## 二、modetest：先查再设

`modetest` 是 libdrm 自带的显示测试程序，思路很简单：先查 KMS 对象拿到显示器和 Plane 的能力，再造一张测试图，最后提交配置。

| 参数 | 作用 |
| --- | --- |
| `-M rockchip` | 选择 Rockchip DRM 驱动 |
| `-c` | 查询 Connector、连接状态和显示模式 |
| `-e` | 查询 Encoder 及 CRTC 关联能力 |
| `-p` | 查询 CRTC、Plane 及其属性 |
| `-s` | 指定 Connector 和模式做显示测试 |
| `-P` | 指定 Plane、CRTC 及图像参数 |
| `-a` | 使用 Atomic 模式设置接口 |
| `-v` | 测试同步 Page Flip |

顺序永远是**先 `-c -p` 查，再 `-s` 设**：

```bash
# 1. 查 HDMI 的 Connector ID、支持的模式、Plane 格式
modetest -M rockchip -c -p

# 2. 拿到 ID 之后再设模式，观察能否出测试图
modetest -M rockchip -s <connector_id>:<mode>

# 3. 跟踪应用侧 ioctl 与内核侧事件
strace -e trace=ioctl -p <pid>
trace-cmd record -e drm
```

**这里有一个容易踩的坑：改模式需要 DRM Master。** 桌面合成器占着 Master 时去跑 `modetest -s`，轻则失败，重则把正在用的界面搞黑。正确做法是切到独立 TTY 做测试，别在用户正看着的会话里动手。

`-s` 只给一个全屏画面，想验证叠加关系得用 `-P`：它让你指定 Plane、CRTC 和图像参数，可以只给某个 Overlay Plane 喂一张图，看它有没有出现在正确的位置、Alpha 和 zpos 有没有生效。**这和整屏设模式是两件事**——前者验图层，后者验链路。

## 三、drm_info：能力与属性

`modetest` 回答「能不能出图」，`drm_info` 回答「这个对象支持什么」。

| 查询对象 | 重点关注 |
| --- | --- |
| DRM Device | 驱动名称、设备能力、客户端能力 |
| Connector | `CRTC_ID`、EDID、支持的显示模式 |
| CRTC | `ACTIVE`、`MODE_ID` |
| Plane | `type`、`FB_ID`、`CRTC_ID`、源区域与目标区域 |
| Plane 格式 | FourCC、`IN_FORMATS` 中的格式与 Modifier 组合 |

```bash
drm_info /dev/dri/card0        # 人读
drm_info -j /dev/dri/card0     # 出 JSON，便于脚本比对
```

实用的场景是格式判断：想知道 NV12 能不能上某个图层，看该 Plane 的 `IN_FORMATS` 里有没有 `NV12` 这个 FourCC、对应的 Modifier 组合是什么，而不是靠猜驱动版本。

**两者结合才是完整答案**：`modetest` 侧重配置与验证，`drm_info` 侧重能力与属性——先知道有什么，再决定怎么配。

## 四、IGT：功能测试，SKIP 不算通过

IGT GPU Tools 是 DRM/GPU 的测试框架，用 libdrm、DRM ioctl 和必要的调试接口构造场景，再按预期结果判定。

| 测试程序 | 测什么 |
| --- | --- |
| `kms_flip` | Page Flip、事件及相关时序 |
| `kms_plane` | Plane 的显示与位置功能 |
| `kms_atomic` | Atomic 属性、状态与提交行为 |

IGT 按用例和子测试输出结果，**缺硬件能力或前置条件不满足时返回 SKIP**。这一点要格外注意：SKIP 的意思是「这个用例没跑」，不是「这个功能正常」。拿一份全是 SKIP 的报告去证明驱动没问题，等于什么都没证明。

多数 KMS 测试同样需要独立显示环境和相应权限，和 `modetest` 的注意事项一致。

## 五、事件与日志：drmtrace + drm.debug

排查「提交了但画面不动」，要先分清是应用没提交成功，还是内核没投递事件。

| 跟踪方式 | 主要信息 |
| --- | --- |
| `strace -e trace=ioctl -p <PID>` | 应用的 ioctl 请求、返回值与错误码 |
| `/sys/kernel/tracing/available_events` | 当前内核可启用的跟踪事件 |
| `trace-cmd record -e drm` | 记录已提供的 DRM 事件组 |
| `trace-cmd report` | 查看事件时间线 |

DRM Core 里 `drm_vblank_event` 记录 VBlank 相关事件，`drm_vblank_event_queued` 与 `drm_vblank_event_delivered` 分别记录**排队**与**投递**。两者之间有时间差，配合 CRTC 和序号就能判断卡在哪一段。

典型例子：应用提交 Page Flip 后收不到完成事件——先看 ioctl 的返回值（提交本身成功了吗），再看内核事件有没有按预期产生（投递发生了吗），一层一层往下切。

内核侧日志由 `drm.debug` 控制，位掩码按类别分开：

| 掩码 | 类别 | 内容 |
| --- | --- | --- |
| `0x01` | CORE | DRM Core |
| `0x02` | DRIVER | 具体驱动 |
| `0x04` | KMS | 模式设置 |
| `0x10` | ATOMIC | Atomic 状态检查与提交 |
| `0x20` | VBL | VBlank 相关 |

`/sys/module/drm/parameters/debug` 可读可写，`0x14` 就是 KMS + ATOMIC：

```bash
cat /sys/module/drm/parameters/debug        # 先存原值
echo 0x14 > /sys/module/drm/parameters/debug
dmesg -w                                     # 复现问题，看输出
```

**复现完一定要把掩码改回去。** 分类日志一开就是刷屏，跑久了既盖住别的信息，也拖慢系统。

## 六、debugfs 与一条排查路径

debugfs 导出的是「当前状态」，不是「历史过程」：

| 文件（若驱动提供） | 主要信息 |
| --- | --- |
| `name` | DRM 设备及驱动标识 |
| `state` | Plane、CRTC、Connector 的当前 Atomic 状态 |
| `framebuffer` | 已注册 Framebuffer 的信息 |
| `clients` | DRM 客户端及相关信息 |

用法是先确认设备再读状态：`/sys/kernel/debug/dri/` 下各设备目录里的 `name` 对上是哪块卡，再读 `state`，检查 CRTC 是否 `ACTIVE`、Plane 是否关联了 Framebuffer、Connector 是否绑定了 CRTC。Rockchip 驱动还会额外提供专用调试文件，文件名和内容取决于内核配置与驱动版本。

把六件工具串成一条路径，遇到黑屏就按这个顺序走：

1. **资源**：`modetest -c -e -p` 看 Connector 认没认到、有没有可用模式
2. **能力**：`drm_info` 看目标 Plane 支不支持你要的格式与 Modifier
3. **功能**：需要时用 IGT 的子测试验证驱动行为，注意 SKIP
4. **事件**：`strace` 看 ioctl 返回值，`trace-cmd` 看 VBlank 事件有没有排队与投递
5. **日志与状态**：`drm.debug` 看内核为什么拒绝，debugfs 的 `state` 看最终配置

**顺序不能倒。** 先查资源能排掉一半问题（线没插好、屏不识别、模式不对），直接去看 Atomic 日志往往是在错误的层次上找证据。

## 写在最后

这六件工具的分工，和内核里那条链路是一致的：**用户空间查「有什么」，内核空间答「为什么」**。`modetest` 和 `drm_info` 属于前者，IGT 验证行为，trace / `drm.debug` / debugfs 覆盖后者。

一个实际的建议：黑屏这类问题，先把五步走完再改代码。多数时候你会发现不是驱动坏了，而是某个 ID 填错、某个格式没被支持，或者上一次 `modetest` 退出时没把模式恢复回去。

## DRM 系列导航

[显示软件栈](/posts/rk3588/display-stack/) · [对象边界](/posts/rk3588/drm-object-boundaries/) · [驱动与点屏](/posts/rk3588/drm-kms/) · [图层合成](/posts/rk3588/layer-blend/) · [Atomic 提交](/posts/rk3588/drm-atomic/) · [节点与权限](/posts/rk3588/drm-card-render/) · [文件上下文与控制权](/posts/rk3588/drm-file-context-master/) · [屏幕撕裂](/posts/rk3588/tearing/) · [调试工具](/posts/rk3588/drm-debug-tools/) · [RV1126B 硬件](/posts/rk3588/rv1126b-display/)

## 参考资料

- 原文：[Linux 多媒体进阶之旅（九十二）：DRM 调试工具集 — saltfish（微信公众号）](https://mp.weixin.qq.com/s/n9N_b1ziwY4oFVPK8mORiA)
- 站内相关：[《Rockchip DRM/KMS 显示驱动精读》](/posts/rk3588/drm-kms/)、[《DRM/KMS 对象边界精读》](/posts/rk3588/drm-object-boundaries/)、[《DRM/KMS 图层合成精读》](/posts/rk3588/layer-blend/)
