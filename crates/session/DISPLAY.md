# 显示输出控制

本文说明如何在机器人桌面会话内列出、创建、固定和切换显示输出，以及 GNOME 虚拟输出与 EVDI 的适配方式。后端安装与选择见[图形会话后端](README.md)，服务端包内为同目录的 `SESSIONS.md`。查看器中的操作入口见[查看器操作](../../docs/usage.md#切换显示器)。

## 工作方式

在目标桌面的终端中运行下列命令，会话上下文由当前 UID、`DISPLAY` 或 `SWAYSOCK` 决定。每项操作向 SBC 的显示系统提交配置。客户端窗口大小另行设置。

物理座席指机器人本机屏幕和键盘所在的图形会话（`seat0`）。`simba-seat host` 在该会话中随 XDG 自启动运行，并以 Unix socket 接受同一账号的授权请求。

查看器的 **Displays** 面板不直接运行这些命令。用户在机器人桌面运行 `simba-seat grant` 取得一次性授权码后，面板经已认证连接把请求转给物理座席上的 `simba-seat`，由它以同一账号执行 `simba-session display`。见[查看器操作](../../docs/usage.md#切换显示器)。

## 命令

```sh
simba-session display list
simba-session display create
simba-session display switch HDMI-A-1 HEADLESS-2 1920x1080
simba-session display fixed HEADLESS-2 1280x720
simba-session display switch HEADLESS-2 HDMI-A-1 1920x1080
```

以本机列出的输出名代入示例。

`switch` 先配置目的输出，回读确认实际分辨率，随后关闭指定的源输出。操作失败时尝试还原受影响的输出。恢复源输出失败时保留已启动的目标。切换由会话内文件锁串行化。合成器或系统重启后，须在桌面的显示配置中保存首选输出模式。

客户端可在发起 RDP 连接时请求固定桌面尺寸。不请求动态缩放时，拖动窗口不会改变该尺寸。

## 后端差异

- **Sway**。`create` 需要能创建虚拟输出的后端。在受管镜像中可给运行 Sway 的会话配置合适的 headless backend。
- **Xorg**。需要驱动已提供的连接器和模式，例如 xorgxrdp 的虚拟输出或板卡支持的虚拟连接器。已运行的 Xwayland 不能代替 Wayland 合成器管理系统输出。
- **GNOME Wayland**。`list`、`fixed` 和 `switch` 使用 Mutter DisplayConfig 的事务 API，支持一个源输出及一个已暴露的目标连接器，需要发行版的 Python GObject 绑定。两侧输出由合成器以一次配置切换，优先选择接近 60 Hz 的已公布模式。受管的无头 GNOME/Mutter 可在合成器启动时提供 `--virtual-monitor=1920x1080`。
- **KWin Wayland**。使用 kscreen-doctor 读取连接器、固定模式，并在一笔事务中切换输出。可切换合成器已经提供的虚拟连接器或可用的 EVDI 连接器。[KScreen 命令接口](https://github.com/KDE/libkscreen/blob/master/src/doctor/main.cpp)

## GNOME 固定虚拟输出

在受管 GNOME Shell 的桌面终端运行 `simba-session display provision 1920x1080`。命令检查正在使用的 systemd 用户单元、原有启动命令及 Shell 的参数支持，写入该实例的 drop-in。最多可指定四个尺寸，每个尺寸创建一个独立的 `Meta-*` 输出。

重新登录后，Mutter 原生提供这些输出。用 `display list` 确认具体名称，再运行 `display switch`。用 `simba-session display unprovision` 并重新登录可撤销配置。

当前支持常见 GNOME/Ubuntu 单元。定制 Shell 命令需由镜像维护者在原配置中添加上游参数。交付版本只使用预置的 Mutter 虚拟输出。

## EVDI 外接显示适配

预装 EVDI 的镜像可用 `simba-session evdi /dev/dri/cardN 1920x1080` 在前台保持一个指定的虚拟连接器，支持 `1280x720` 或 `1920x1080` 两种 60 Hz EDID（显示器识别数据）。镜像维护者须预建独立 EVDI 设备，安装匹配的内核模块与 libevdi 1.14/1.15，并为运行用户分配该设备权限。N 取机器人专用卡的编号。

程序检查驱动和连接状态，锁定节点，调用 libevdi，在 sysfs 回读正确的 EDID 后打印连接器。桌面是否选用这个 DRM 设备需要在该板卡组合上确认。[EVDI](https://github.com/DisplayLink/evdi)

保持该进程运行，在另一个终端用 `display list` 确认合成器使用的输出名称，再用 `display switch` 切换。切回物理输出后才结束保持进程。可用下面的命令把保持进程与终端生命周期分离：

```sh
systemd-run --user --unit=simba-evdi --collect /usr/bin/simba-session evdi /dev/dri/cardN 1920x1080
```

图形会话开始前就需要输出时，应在选定镜像中用独立服务账户及最低设备权限启动该命令。该程序只为显示子系统提供输出，不通过网络导出原始显存。

## 限制

物理 HDMI 拔插、显示驱动硬编码、合成器崩溃和多种旋转/缩放拓扑需要在目标板卡单独验证。已测组合与未验证项见[实测范围与验收记录](../../docs/verification.md)。
