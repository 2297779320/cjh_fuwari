---
title: 'DRM 文件上下文与显示控制权：同一个 card0，为什么两个模块看到的不一样'
published: 2026-12-24
description: '同一块板、同一份设备树、同一个 card0，两个模块却枚举出不同数量的 Plane、传 GEM handle 报 ENOENT、改成 dup 后收不到翻页事件。答案在 fd 背后的两层关系：同一个设备有多份文件上下文，同一份上下文又能被多个 fd 引用。'
image: 'https://t.alcy.cc/fj'
tags: [DRM, KMS, 文件上下文, DRM_MASTER, RK3588]
category: '瑞芯微'
draft: false
lang: 'zh-CN'
---

素材来自飞一样的成长《/dev/dri/cardX 从哪里来：DRM 设备、文件上下文与控制权》（2026-12-23），基于 RK `develop-6.1` 与 RV1126B。

这篇是 [《DRM 的 card 与 render 节点》](/posts/rk3588/drm-card-render/) 的进阶篇：旧文回答「card 和 render 各是什么权限」，这篇回答「**明明打开了同一块 card0，为什么两个模块看到的对象、句柄和控制权不一样**」。两套节点、PRIME 交接不再复述。

## 一、问题现场：三个现象指向同一个 fd

给正在运行的摄像头预览加时间戳，把显示代码拆成两个模块：预览模块打开 `/dev/dri/card0`，UI 模块为了独立退出，也打开了一次同样的路径。

拆开之前能枚举到两个 Plane，拆开之后 UI 只找到一个；把预览创建的 GEM handle 传给 UI 登记 Framebuffer，返回 `ENOENT`；改用 `dup()` 共享后，句柄对了，预览线程却偶尔等不到翻页事件。

三行 libdrm 调用，内核都是沿 **fd** 往下找的：

```c
drmModeGetPlaneResources(fd);
drmModeAddFB2(fd, width, height, format, handles, pitches, offsets, &fb_id, 0);
drmModeAtomicCommit(fd, req, flags, user_data);
```

关键结论只有一句：**同一个设备可以有多份文件上下文，同一份文件上下文也可以被多个 fd 引用。** 能看见哪些对象、handle 指向哪块内存、事件由谁读走、这次提交有没有控制权，全由这两层关系决定。

| 层级 | 对象 | 一份 instance 管什么 |
| --- | --- | --- |
| 设备 | `drm_device` | 整块 DRM 设备实例与驱动状态 |
| 入口 | `drm_minor` | 一个节点（primary / render），指向 `drm_device` |
| 文件上下文 | `drm_file` | **一次 open** 的客户端状态：句柄表、FB 表、能力、事件队列、Master 关联 |
| 描述符 | 进程 fd 表里的整数 | 指向一份 VFS `struct file`，进而指向一份 `drm_file` |

## 二、card0 的 0 与主设备号 226

`ls -l /dev/dri` 看到两个字符设备：`card0` 是主设备号 226、次设备号 0；`renderD128` 是 226、128。名字由 DRM 核心生成，主设备号把操作交给 DRM，次设备号定位具体入口。

**`card0` 的 0 与 VOP 硬件编号、CRTC 索引、Connector ID、屏幕数量都没有一一对应关系。** 一个 DRM 设备可以管理多个 Connector；桥接芯片接在输出链后面，面板驱动也不必再建一个 `cardX`。

次设备号的分配按类型分段，代码里是 `64 * type` 作下界：

| 类型 | 枚举 | 区间（含两端） | 实际节点 |
| --- | --- | --- | --- |
| `DRM_MINOR_PRIMARY` | 0 | 0–63 | `card0`、`card1`… |
| `DRM_MINOR_CONTROL` | 1 | 64–127 | 历史保留，此版本不单独分配 |
| `DRM_MINOR_RENDER` | 2 | 128–191 | `renderD128`、`renderD129`… |

两种入口独立分配——先注册的设备拿走 0，后注册且同时提供两种入口的设备可能拿到 `card1` 和 `renderD128`。所以**不能写死「render 号 = card 号 + 128」**。

驱动用四个标志声明能力：`DRIVER_MODESET`（KMS）、`DRIVER_GEM`（打开文件时初始化本地句柄表）、`DRIVER_ATOMIC`、`DRIVER_RENDER`。rockchip 显示驱动四种都有，而且在自己的私有 ioctl 表里给部分 GEM 操作标了 `DRM_RENDER_ALLOW`——**所以 `renderD128` 不代表系统里加载了某个 3D GPU 驱动**，它也可能隶属于显示驱动。板上如果还有别的 DRM 驱动，要先查清每个 render 节点属于谁。

排查控制权前先认设备（不打开 DRM 字符设备，不会干扰现场）：

```bash
for p in /sys/class/drm/card[0-9]* /sys/class/drm/renderD[0-9]*; do
    [ -r "$p/dev" ] || continue
    printf '%s  dev=' "${p##*/}"; cat "$p/dev"
    printf '  parent  '; readlink -f "$p/device"
    printf '  driver  '; readlink -f "$p/device/driver"
done
```

`card0-DSI-1` 之类的子目录是 Connector，用 `dev` 属性过滤掉。另外记两个容易混的名字：平台总线驱动叫 `rockchip-drm`，DRM 驱动名（`modetest -M rockchip` 用的）叫 `rockchip`。

## 三、从设备树到 drm_dev_register()

RV1126B 上这个节点不是凭空出现的，走三站：

1. `rockchip_drm_platform_probe()`：解析设备树 `ports`、检查 IOMMU 关联。两条日志有区分度——`missing 'ports' property` 是没解析到 port，查设备树与 phandle；`No available vop found for display-subsystem.` 是解析到了但没找到可用 VOP，查 VOP 状态
2. `rockchip_drm_match_add()`：按配置注册 VOP、DSI 等子驱动，再找已绑定的设备构造组件匹配表——**只把端点连起来不够，得有驱动参与**
3. `rockchip_drm_bind()`：`drm_dev_alloc()` → `component_bind_all()`（把硬件窗口注册成 Plane、建立 CRTC）→ 初始化 vblank 等 → 最后才 `drm_dev_register()`

日志里见过一次 `Initialized rockchip ... on minor 0` 不代表现在一定还在；注册成功和设备此刻仍在是两个结论。

## 四、open() 返回之前：drm_file 里装了什么

`open("/dev/dri/card0", ...)` 成功后，字符设备通用路径进入 `drm_stub_open()`：从 inode 取次设备号，`drm_minor_acquire()` 找到 minor，拿到 `minor->dev->driver->fops`，`replace_fops()` 换表，**后续操作才按具体驱动的操作表分发**。

同一个 fd 在 Rockchip 的操作表里有四条完全不同的路：`ioctl` 查资源/管内存/配显示；`poll`/`read` 等并读出**事件记录**（对 card0 做普通 `read()` 等不到「屏幕左上角的像素」）；`mmap` 映射 GEM；最后引用释放时走 `drm_release`。

`drm_open()` 更新 `open_count` 后调 `drm_open_helper()`：**带 `O_EXCL` 的普通 DRM 打开会被拒绝并返回 `EBUSY`**——想靠排他标志抢控制权是行不通的。接着 `drm_file_alloc()` 分配 `struct drm_file`，成员各自解释一类现场现象：

| 成员 | 记录什么 | 能解释的现象 |
| --- | --- | --- |
| `minor`、`filp` | 从哪个入口打开、关联哪个 VFS 文件 | 两个 fd 可以指回同一份上下文 |
| `object_idr`、`prime` | 本文件的 GEM 句柄映射与 PRIME 共享记录 | 两次打开看到的 handle 7 可能是两块图 |
| `fbs`、`blobs` | 本文件创建的 FB 与属性 blob | 关闭创建者可能影响仍在用的 FB |
| `universal_planes`、`atomic` | 本客户端启用的接口能力 | 同一组硬件窗口，两次枚举结果不同 |
| `pending_event_list`、`event_list`、`event_wait` | 待完成事件、可读事件与等待队列 | 多个读者争用一份事件 |
| `master`、`is_master`、`was_master`、`authenticated` | 控制权关联、角色与认证 | 认证过、曾经持有、当前持有是三件事 |

只有 primary 路径最后进入 `drm_master_open()`。驱动 `.open` 里清空的是 `crtc->primary->fb` 这类旧接口字段，Atomic 还有自己的 `plane->state->fb`——**凭这条赋值推断「打开 card0 就会关掉正在扫描的图层」不成立**。

## 五、两次 open 与一次 dup：差别落在哪一层

```c
int a    = open("/dev/dri/card0", O_RDWR | O_CLOEXEC);  /* 3 */
int copy = dup(a);                                      /* 4 */
int b    = open("/dev/dri/card0", O_RDWR | O_CLOEXEC);  /* 5 */
```

Linux 把每次普通 open 建立的内核对象叫**打开文件描述**（`struct file`），`dup(2)` 只是在新槽位放一个对它的引用，**不会再走一次驱动 open**。所以这里是三个 fd、两个 `struct file`、两份 `drm_file`、一个设备：

| 动作 | 新建 fd | 引用哪份上下文 | 影响 |
| --- | --- | --- | --- |
| 再次 `open` 同一路径 | 有 | 新建 B | 能力、句柄、事件按 B 处理 |
| `dup(a)` / `F_DUPFD_CLOEXEC` | 有 | 仍是 A | 共用能力、句柄、Master 关联、事件队列 |
| `fork()` 后继承 | 子进程通常同号 | 仍是 A | 父进程关掉后子进程仍可能持有 A |
| `SCM_RIGHTS` 传 fd | 接收方装新 fd | 仍是 A | 能操作同一份文件，部分调用仍查凭据 |

两个标志别混：`O_NONBLOCK` 是**打开文件的状态标志**，在 fd 3 上改会影响 fd 4；`FD_CLOEXEC` 是**描述符自己的标志**，普通 `dup()` 得到的 fd 4 默认不带它，即使 fd 3 打开时指定了 `O_CLOEXEC`。生产代码要派生进程时用 `fcntl(a, F_DUPFD_CLOEXEC, 0)`；它防的是 exec 带过去，`fork()` 仍会继承引用。

怎么证明两个 fd 是同一份打开文件？`readlink /proc/<pid>/fd/3` 路径相同、`fstat()` 的 `st_rdev` 相同，都只证明设备相同。最省事的办法是**给每次成功 open 分配一个递增的上下文序号**，dup/传递/关闭沿用原序号：

```
open    fd=3   context=A
dup     fd=4   context=A   from=3
open    fd=5   context=B
close   fd=3   context=A
open    fd=3   context=C
```

只看 `fd=3` 会以为 A 又开始干活了。测试程序里可用 `kcmp` 的 `KCMP_FILE` 直接比较两个 fd 是否同一文件（`rv1126b-display.config` 里 `CONFIG_KCMP=y`），返回 0 是同一文件，正值是不同，调用失败则不能下结论。

## 六、GEM handle 与 FB ID：哪些数字按文件解释

预览模块把摄像头 DMA-BUF 导入文件 A，拿到 GEM handle 7；UI 在文件 B 上调 `drmModeAddFB2()` 填 7，报 `ENOENT`。原因在 `rockchip_fb_create()` → `drm_gem_fb_init_with_funcs()` 的这一行：

```c
objs[i] = drm_gem_object_lookup(file, mode_cmd->handles[i]);
```

**第一个参数选表，第二个才是键。** ioctl 从 B 发出就查 B 的 `object_idr`，B 里没有 7 → `ENOENT`。更隐蔽的是 B 恰好也有 7，指向另一张图——布局和容量校验一旦也通过，程序会成功登记一张内容错误的 FB。

正确做法是两个上下文各自导入同一份 DMA-BUF，各自拿 handle 建 FB：

```c
uint32_t h_a, h_b;
if (drmPrimeFDToHandle(a, dma_fd, &h_a) < 0) return -1;
if (drmPrimeFDToHandle(b, dma_fd, &h_b) < 0) return -1;
/* A 用 h_a 建 FB，B 用 h_b 建 FB */
```

五个数字看起来都是整数，解释它们需要的东西完全不同：

| 数字 | 解释它需要 | 典型操作 |
| --- | --- | --- |
| `fd = 3` | 调用进程的 fd 表 | 进入某份文件 |
| `dma_fd = 9` | 进程对 DMA-BUF 的引用 | 导入某个 DRM 文件 |
| `handle = 7` | **这份 `drm_file` 的 GEM 句柄表** | 建 FB 或导出 DMA-BUF |
| `fb_id = 61` | 该 DRM 设备中有效的 KMS 对象 | 作为 Plane 的 `FB_ID` |
| `plane_id = 42` | 该设备的 KMS 对象集合与可见范围 | 指定改哪个 Plane |

FB ID 在设备内分配，但创建者关系仍重要：`ADDFB2` 把新 FB 记进调用文件的 `fbs` 链表，`drm_mode_getresources()` 枚举 FB 就遍历 `file_priv->fbs`——**所以 B 能查到正在跑的 CRTC，自己列出的 FB 个数却是 0**。`RMFB` 也会查该 FB 是否登记在本文件链表里，能从 Plane 状态读到 `FB_ID` 不等于有权移除。反过来，关掉 GEM handle 时已建好的 FB 仍持有底层引用：句柄、FB、缓冲区各有各的生命周期。

## 七、谁能改屏：Master 的取得与交接

首次打开 primary 时，`drm_master_open()` 在 `master_mutex` 下看 `dev->master`：

- 当前没有 Master：给这份文件创建 `drm_master`，立为设备 Master 并置认证状态——**此前就算有人开了 render 节点，也不影响这一步**
- 已有 Master：后打开的文件关联到现有 Master 对象，仍是普通客户端，没拿到控制权
- 打开的是 render 节点：不走这个函数，**先打开 render 也不会成为显示控制者**

三个字段要分清：A、B 可以引用同一个 `drm_master` 对象，所以指针非空不代表你是当前 Master；A 调用 `DROP_MASTER` 后，自己的对象和 `is_master` 可能还在，设备的 `dev->master` 已变。核心判据可以简写成：

```
fpriv->is_master && drm_lease_owner(fpriv->master) == fpriv->minor->dev->master
```

`authenticated` 是另一条历史路径：`GET_MAGIC`/`AUTH_MAGIC` 认证，或者有 `CAP_SYS_ADMIN` 的打开者自动带标记——**已认证的客户端完全可能不是当前 Master**，`clients` 里 `master=n`、`a=y` 并不矛盾。

`drmSetMaster()` 返回 `EACCES` 还是 `EBUSY`，看内核先问哪一句：

1. **有资格吗？** 该版本允许「保存的打开任务与当前任务匹配且曾持有 Master」，其余需要 `CAP_SYS_ADMIN`；不满足 → `EACCES`（比较的是 `task_pid(current)`，换线程调用也不算匹配）
2. **已经是当前 Master？** 直接成功
3. **设备上有别的 Master？** → `EBUSY`，有资格也不能硬抢
4. **位置空出来了吗？** B 从未持有过 Master，只等 A 退出也不会让它获得第 1 步的资格

`DROP_MASTER` 成功后文件还在、句柄与能力还在，**放下控制权不会发出「清空所有 Plane」的提交**。另外产品里「预览负责取流、UI 负责叠时间戳」这类需求，典型做法是把两路缓冲交给**同一个显示提交者**，一次 Atomic 设两个 Plane 并统一处理翻页归还；单独把一个 Overlay ID 交给另一进程，并不会形成一条独立的租约链路。严格的 DRM lease（`CREATE_LEASE`）是另一回事：承租方有自己的文件上下文和 Master 关联，原文件的 GEM handle 与能力设置不能直接套用。

## 八、ioctl 权限表与 RV1126B 的配置差异

`drm_ioctl()` 按命令号查表拿到处理函数与权限标志，在调用前执行 `drm_ioctl_permit()`。节选这张表如下（以通用检查生效为前提）：

| 调用目的 | 命令（省略 `DRM_IOCTL_`） | 标志 | 含义 |
| --- | --- | --- | --- |
| 查驱动能力、共享缓冲 | `VERSION`、`GET_CAP`、`PRIME_*` | `DRM_RENDER_ALLOW` | primary / render 均可进 |
| 查资源、设能力、建 FB | `MODE_GETRESOURCES`、`SET_CLIENT_CAP`、`MODE_ADDFB2` | 0 | 普通 primary 客户端可调 |
| **切显示状态** | `MODE_SETCRTC`、`MODE_SETPLANE`、`MODE_PAGE_FLIP`、`MODE_ATOMIC` | **`DRM_MASTER`** | 需当前 Master，还受租约范围约束 |
| 申请/放下 Master | `SET_MASTER`、`DROP_MASTER` | 0 | 专用处理函数另行检查资格与状态 |

标志 0 不能读成「所有节点都能用」——render 客户端会被反向检查：没标 `DRM_RENDER_ALLOW` 就拒绝。

**RV1126B 上要核对一个配置**：RK `develop-6.1` 里 `drm_ioctl_permit()` 把 `DRM_ROOT_ONLY`、`DRM_AUTH`、`DRM_MASTER` 与 render 白名单的通用检查放在同一段条件编译里，开关拼作 **`CONFIG_DRM_IGNORE_IOTCL_PERMIT`**（源码就是 `IOTCL`，按 `IOCTL` 搜不到）。`rv1126b_defconfig` 和 `rv1126b-display.config` 都写了 `y`。**启用后通用权限检查被编译掉，所以某个程序能改显示，不能反推它被记录为当前 Master**；这个开关也没替任何人取得 Master。

```
# 板端；无 /proc/config.gz 则去构建产物查
zcat /proc/config.gz | grep -E 'CONFIG_(DRM_IGNORE_IOTCL_PERMIT|NO_GKI|DRM_ROCKCHIP|ROCKCHIP_VOP|DEBUG_FS)(=| )'
```

这对架构有直接影响：两个服务都能改同一条显示管线，画面偶发回到旧位置，可能就是在轮流覆盖。显示修改要有明确的协调者，不要依赖某个固件恰好允许的行为。

`DRM_MODE_ATOMIC_TEST_ONLY` 看起来只验证，**也先过同一个 ioctl 入口**，之后还有四道：驱动没有 `DRIVER_ATOMIC` → `EOPNOTSUPP`；**发起请求的文件**没开 Atomic 能力 → `EINVAL`（A 调过 `drmSetClientCap`，独立打开的 B 还要自己调）；标志非法（`TEST_ONLY` + `PAGE_FLIP_EVENT`）被拒；查对象时目标不存在 → `ENOENT`。测试通过只代表那一刻候选状态合法，资源不会留到下一次真实提交。

## 九、小实验与事件：能力按文件，事件也按文件

`drm_mode_getplane_res()` 在 `file_priv->universal_planes` 为假时只列 Overlay。用官方头文件写个最小程序，只改 A 的能力，不发任何提交：同一进程 `open A`、`dup(A)`、`open B`，各自查一次 Plane 数量，再只对 A 设 `DRM_CLIENT_CAP_UNIVERSAL_PLANES`：

```
A-before  fd=3 planes=1
B-before  fd=5 planes=1
A-after   fd=3 planes=2
dup-A     fd=4 planes=2   ← dup 在改能力之前就做了，却能看到变化
B-after   fd=5 planes=1   ← 改动没有作用到设备全局
dup-left  fd=4 planes=2   ← 关闭 3 以后 4 仍有效
```

第三、四行排除了「`dup` 只复制了那一刻的能力位」，第五行证明能力按文件隔离，最后一行证明关闭一个 fd 不影响同文件的另一引用。顺带一个坑：设 `DRM_CLIENT_CAP_ATOMIC` 会连带启用 Universal Planes，但只开 Universal Planes 不等于启用了 Atomic。

回到「改成 `dup` 后预览线程等不到翻页事件」。事件的一生是这样的：

1. 提交时 `prepare_signaling()` 为 CRTC 准备事件，把**发起提交的 `file_priv`** 交给 `drm_event_reserve_init()`
2. RK VOP 在 `vop_crtc_atomic_flush()` 里 `vop_cfg_done()`，把待发事件从 `crtc->state->event` 移到 `vop->event`
3. `vop_isr()` 帧中断 → `drm_crtc_handle_vblank()` → `drm_crtc_send_vblank_event()`
4. `drm_send_event_helper()` 把事件移到**该文件**的 `event_list` 并唤醒等待者，`drm_read()` 按完整事件取数

`dup` 共享了句柄表，也共享了同一个事件队列。UI 线程在 fd 4 上调 `drmHandleEvent()`，取走 A 的事件 42 又不认识它，预览线程在 fd 3 上就永远等不到——此时帧中断照常增长，屏幕也正常翻页。`poll()` 的可读提示不会给哪个线程保留事件；独立打开的 B 监听同一个 card0 也收不到 A 的翻页广播。

**落地的规则：每份 DRM 文件只有一个事件读取者。** 提交时记下请求标记、目标 CRTC 和缓冲记录，事件循环取到后按标记分派；用指针型 `user_data` 时关联对象要活到最后一次回调。还有一个容易想反的地方：第 101 帧替换第 100 帧，翻页完成时该评估的是**第 100 帧**的使用是否结束——第 101 帧可能刚开始扫描。

## 十、close 三刻与板端排查

排查「程序退出了显示却没恢复」，把关闭拆成三个时刻：

1. **描述符消失**：`close(3)` 只是进程不能再用 3；只要 4 还引用同一个 `struct file`，句柄、事件、Master 关联都还在
2. **最后引用消失，`drm_release()`**：释放未读事件；清理本文件登记的 FB 和 blob（创建 FB 的服务先退，即便别人还握着 DMA-BUF，FB 注册也可能被移除）；清理 GEM 句柄；primary 调用 `drm_master_release()`，释放的若是当前 Master 会放下角色并撤销租约；驱动 `.postclose` 取消相关待处理 vblank
3. **`open_count` 归零，`drm_lastclose()`**：别的 primary 甚至同设备的 render 文件都会推迟这一刻；`rockchip_drm_lastclose()` 在 `!priv->logo` 时调 fbdev 恢复——退出后黑屏、留旧画面还是回控制台，要结合当时状态看，不能只看最后一条 `close()` 日志

在板上把设备、打开者、画面状态对起来，三个观察点回答不同问题。先保留现场（别急着开关工具），再读 `clients`；`summary` 是 RK 指南的显示状态入口，`modetest -M rockchip -c -p` 核对资源：

```bash
card=card0; devnum=$(cat "/sys/class/drm/$card/dev") || exit 1
minor=${devnum#*:}; base=/sys/kernel/debug/dri/$minor
for item in name clients summary; do
    [ -r "$base/$item" ] && { printf '\n--- %s ---\n' "$item"; cat "$base/$item"; }
done
```

`clients` 三行示例怎么读：

```
command       pid  dev  master  a   uid  magic
preview       412    0     y    y  1000      0
ui            436    0     n    n  1000      0
buffer_pool   451  128     n    n  1000      0
```

- `dev` 是 `minor->index`，primary 的 `clients` 遍历整台设备的文件链表，所以同设备 render 客户端也出现在这里
- `master` 来自 `drm_is_current_master()`，`a` 来自 `authenticated`；有租约时承租文件也可能显示 `master=y`
- `pid`/`command` 是打开时保存的任务，**`dup` 或传递之后不能枚举所有使用者**，一次 `dup` 不会新增一行
- `summary` 能确认图层是否被配置，但无法指出是哪个进程最后提交的

最后收一张 errno 表——同一个错误码，放回调用点才有意义：

| 第一个失败的操作 | 现象 | 优先查 |
| --- | --- | --- |
| `open(cardX)` | `ENOENT` | 本进程文件系统视图里路径是否存在 |
| `open(cardX)` | `EACCES` | 路径/节点权限与访问策略（此时还没到 Atomic） |
| `open(cardX)` | `ENODEV` | 节点过期、minor 未发布或设备离线 |
| `open(... O_EXCL ...)` | `EBUSY` | DRM 打开路径拒绝排他打开，**不能据此认定别人持有 Master** |
| `SET_MASTER` | `EACCES` / `EBUSY` | 先查资格与打开任务，再查是否有人已持有 |
| `MODE_ADDFB2` | `ENOENT` | handle 是否在**调用文件**里存在，导入与建 FB 是否用了不同上下文 |
| `MODE_ATOMIC` | `EACCES` | 通用权限检查是否编译生效、当前角色、`CRTC_ID` 是否可见 |

## 写在最后

三句话收：**fd 是入口，`drm_file` 才是身份**——枚举范围、GEM 句柄、事件队列、Master 归属都挂在这份「一次打开」上；**同一个数字在不同文件里没有可比性**，handle 要各导各的、FB 跟着创建者、`dup` 能共享句柄也共享事件；**控制权不能靠猜**，看 `clients` 的 `master`/`a`、查 `CONFIG_DRM_IGNORE_IOTCL_PERMIT`，并且让每份 DRM 文件只有一个事件读取者。

## DRM 系列导航

[显示软件栈](/posts/rk3588/display-stack/) · [对象边界](/posts/rk3588/drm-object-boundaries/) · [驱动与点屏](/posts/rk3588/drm-kms/) · [图层合成](/posts/rk3588/layer-blend/) · [Atomic 提交](/posts/rk3588/drm-atomic/) · [节点与权限](/posts/rk3588/drm-card-render/) · [文件上下文与控制权](/posts/rk3588/drm-file-context-master/) · [屏幕撕裂](/posts/rk3588/tearing/) · [调试工具](/posts/rk3588/drm-debug-tools/) · [RV1126B 硬件](/posts/rk3588/rv1126b-display/)

## 参考资料

- 原文：[/dev/dri/cardX 从哪里来：DRM 设备、文件上下文与控制权 — 飞一样的成长（微信公众号，2026-12-23）](https://mp.weixin.qq.com/s/faF94-ABCVZAYeJXqslWLQ)
- 源码：`drivers/gpu/drm/drm_file.c`、`drivers/gpu/drm/drm_ioctl.c`、`drivers/gpu/drm/rockchip/rockchip_drm_drv.c`、`rv1126b_defconfig`、`rv1126b-display.config`
- 站内相关：[《DRM 的 card 与 render 节点》](/posts/rk3588/drm-card-render/)、[《DRM Atomic 精读》](/posts/rk3588/drm-atomic/)、[《RK3588 DRM 调试工具速查》](/posts/rk3588/drm-debug-tools/)
