# 安装与首次连接

本文说明在机器人上安装服务端、在电脑上安装客户端并完成第一次连接，以及在机器人上管理开机服务、本地桌面和密钥环。示例使用 Ubuntu 24.04 的 AMD64 电脑和 ARM64 机器人。除特别说明外，命令在仓库根目录执行。

USB 直连的硬件形态与配置见[USB 拓扑与配置](USB.md)。各平台安装包的构建与发布步骤见[构建与发行](RELEASE.md)。桌面后端的选择与配置见[图形会话后端](../crates/session/README.md)。

## 首次安装

在两台 Ubuntu 机器上分别运行 `dpkg --print-architecture` 确认架构，再安装对应的包。

### 电脑端

```sh
scripts/build-presenter.sh target/release
scripts/package-deb.py --role client
sudo apt install ./dist/deb/simba-client_0.1.0_amd64.deb
```

首次可运行 `simba-client gui` 打开设备窗口，之后登录图形桌面时会自动打开。可在系统的「启动应用」设置里关闭。其他 Linux 桌面可选 Flatpak。Windows 和 macOS 使用各自的原生包，见[其他平台](#其他平台)。

### 机器人端

在和机器人架构相同的 Ubuntu 24.04 构建机上生成服务端包。将下例中的 `robot@robot.local` 换成机器人的 SSH 用户名和地址。直接在机器人上构建时可跳过复制，在 `dist/deb` 中安装。

```sh
scripts/package-deb.py --role server
scp dist/deb/simba-server_0.1.0_arm64.deb robot@robot.local:
```

在机器人上进入安装包所在目录。用 `scp` 复制的包位于 SSH 用户的主目录。

```sh
sudo apt install ./simba-server_0.1.0_arm64.deb
```

在全新的专用 Ubuntu 镜像上，按接线方式选一条命令。`simba-setup` 安装 Xfce，配置 xrdp/PAM 登录，并启动桌面后端和网关。去掉 `--apply` 可先预览。

| 接线方式 | 在机器人上运行 |
| --- | --- |
| 局域网、USB4 网络或主动桥线 | `sudo simba-setup --apply` |
| USB 设备模式端口，系统只有一个 USB 设备控制器（UDC）且厂商未占用 | `sudo simba-setup --usb auto --apply` |

已有桌面后端的机器人沿用现有配置。使用 xrdp 时，装好 `xrdp`、`xorgxrdp` 和桌面环境后运行 `sudo simba-session setup-xrdp --apply`，按提示重启后端。GNOME、KDE、锁屏和端口隔离的配置见服务端包自带的 `/usr/share/doc/simba-server/SESSIONS.md`。源仓库中的同一文件为 `crates/session/README.md`。

### 首次连接

在机器人上运行 `systemctl is-active simba-server` 和 `simba-session doctor`，确认网关在运行、桌面后端可用。若局域网接口启用了防火墙，放行所用本地网络的 UDP 47918。自动发现还需要组播 DNS（mDNS）的 UDP 5353。

打开电脑上的 Simba Connect。接入唯一一台受支持的专用 USB 设备时，客户端自动连接。在局域网中，从列表选择机器人或手动输入 IP 地址。局域网首次连接须核对设备指纹：在机器人上运行下面的命令，确认输出与窗口显示一致，再点 **Trust and connect**。

```sh
sudo simba-server --state-dir /var/lib/simba-connect fingerprint
```

服务端由 systemd 以动态用户运行，设备身份和已授权的电脑记录保存在 `/var/lib/simba-connect`。登录界面出现后，用机器人的 Linux 账号和密码进入桌面。

## 开机服务

安装服务端 Debian 包后，systemd 可在机器人桌面登录前启动 `simba-server.service`。已有的管理员禁用或屏蔽设置会保留。用 `systemctl is-enabled simba-server` 查看开机设置，用 `systemctl is-active simba-server` 查看当前是否运行。

已有远程桌面后端的 systemd Linux 机器也可从仓库根目录安装网关和设置工具。下面的脚本默认使用为本机编译的 `target/release/simba-server`。首次安装会启用并启动网关。更新正在使用的网关时，客户端可能短暂断开。图形工具需要 Python 3.9 或更新版本、Tk 和桌面 polkit 认证代理。密钥环功能另需 PyGObject。

```sh
cargo build --locked --release -p simba-server
sudo scripts/install-server-systemd.sh
```

在机器人桌面用普通账号打开应用菜单中的「Simba 机器人设置」，或在终端运行 `simba-server-settings`。需要系统权限的操作会弹出管理员认证框。

- **已有服务**。在「开机服务」填入 ROS 或驱动的 `.service` 正式名称，点「启用并启动」或「取消开机启动」。网关默认填入 `simba-server.service`。开机状态和当前运行状态分别显示。
- **自有脚本**。点「添加启动脚本…」，填写任务名、运行账号和可执行脚本的绝对路径，再点「添加并启用」。把所需的 ROS 环境、工作目录和启动参数写进脚本，并给该账号读、执行权限。登记后生成 `simba-task-任务名.service`，随系统启动，以该普通账号运行。停用开机启动会保留服务文件。

## 远程管理开机服务

1. 在机器人的远程桌面打开「Simba 机器人设置」，点「授权客户端…」。输入允许管理的服务名称，多个名称用空格分隔。经管理员认证后点「经桌面剪贴板发送」，保持窗口打开。
2. 在两分钟内打开电脑上**内嵌查看器**工具栏的 **Startup units**，点 **Attach**。开启文本剪贴板共享后，授权码经当前 RDP 会话填入。关闭了共享或在机器人本机操作时，手动输入 **One-use unit ticket**。已选共享目录、动态分辨率或外部查看器时，先关闭相应选项再连接。
3. 每行显示一个服务及其运行状态。用 **At boot** 开关设置下次开机是否启动，运行中的任务继续执行。配置了 `Also=`、会连带更改其他服务的启动项须在机器人端操作。点刷新图标重新读取状态。

授权只允许当前这条已认证的桌面 QUIC 连接管理所选服务的开机开关。点 **End control**、断开查看器或在机器人端点「撤销授权」都结束控制。每次授权最长 30 分钟，下次连接须重新取码。

## 本地桌面和密钥环

后台 ROS 任务和 Simba 网关可在桌面登录前运行。需要机器人开机后直接显示本地桌面时，在「Simba 机器人设置」的「桌面登录」页填入专用普通账号，再点「启用自动登录」。设置在图形登录服务下次启动时生效。机器人的系统账号和远程桌面登录仍沿用原有认证。启用后，能接触机载屏幕和键盘的人即可使用该账号。

| 显示管理器 | 配置范围 |
| --- | --- |
| GDM | Ubuntu 通常使用 `/etc/gdm3/custom.conf`。工具保留原配置以便撤销，已有管理员配置的自动或定时登录请在原处维护。[GNOME 配置说明](https://help.gnome.org/system-admin-guide/login-automatic.html) |
| SDDM | 选择已装在系统默认 X11 或 Wayland 会话目录中的桌面。只在启动图形服务时自动登录，主动注销后回到登录界面。[SDDM 配置说明](https://github.com/sddm/sddm/blob/develop/data/man/sddm.conf.rst.in) |
| LightDM | 自动登录仅用于本地 `seat0`。工具用单独的配置文件设定账号。[LightDM 座席配置](https://github.com/ubuntu/lightdm/blob/main/data/lightdm.conf) |

自动登录仍受发行版的本地 PAM 策略约束。例如 Arch 的 LightDM 要求专用账号属于 `autologin` 组。[Arch 的 LightDM 配置](https://wiki.archlinux.org/title/LightDM#Enabling_autologin)

点「撤销自动登录」可恢复工具写入前的配置。管理员后来改过同一文件时，工具会保留现场并提示核对。恢复记录保存在 `/var/lib/simba-server-settings/autologin/state.json`，其中 `before` 是写入前的文件内容。已运行的图形桌面保留到注销或重启。

自动登录不输入账号密码，应用首次访问受保护的密钥环时可能提示解锁。用需要访问密钥环的账号打开设置工具。如需让专用机器人无人值守地读取 GNOME 登录密钥环，在「密钥环」页点「设置免密…」。已有登录密钥环时，在系统原生对话框输入旧密码，新密码留空并确认。当前账号还没有登录密钥环时，确认后创建免密登录密钥环。免密后，已有和新写入的秘密都以明文保存在该账号的密钥环文件中。要恢复保护，点「设置密码…」并设回非空密码。

使用 KDE 钱包时，工具打开 KWallet 的原生改密窗口，无法读取钱包是否免密。密码型钱包可在该窗口中留空或设回非空密码。GPG 钱包的解锁由对应密钥的口令控制。

## 其他平台

### Flatpak 客户端

电脑上可从源码构建 `.flatpak` 并安装到当前账户。机器人仍按[机器人端](#机器人端)安装服务端。下例以 x86_64 为例。构建需要 Cargo、Python 3、Flatpak 和 `flatpak-builder`，首次构建会下载 SDK、Rust 工具链和锁定版本的依赖。

```sh
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install --user flathub org.freedesktop.Platform//25.08 org.freedesktop.Sdk//25.08 org.freedesktop.Sdk.Extension.rust-stable//25.08
scripts/package-flatpak.sh
flatpak install --user ./dist/flatpak/simba-client-0.1.0-x86_64.flatpak
flatpak run org.simbaconnect.Client
```

包内含 FreeRDP 适配库和 SDL 查看器，桌面菜单显示 **Simba Connect**。客户端在窗口打开时发现机器人，可用 `flatpak run org.simbaconnect.Client doctor` 检查网络接口。Flatpak 使用独立的账号密钥和设备指纹记录。从 Debian 包切换时，须重新核验首次连接的设备。

文件共享只能选择沙盒可见的目录。共享已有本机目录时，用 `flatpak run --filesystem="$HOME/RobotShare" org.simbaconnect.Client` 启动，再在连接选项中填入同一目录的完整路径。DbC 和厂商专用线束依赖宿主系统的 udev、PPP 或管理员登记信息，使用这些功能请安装原生包。Flatpak 客户端从桌面菜单启动。

### Windows 与 macOS

`scripts/package-native.py` 从编译好的本机二进制生成 ZIP 与对应的安装清单。构建与发布步骤见[构建与发行](RELEASE.md#macos-与-windows)。

macOS 用户运行 `brew install --cask 发布者/tap/simba-connect`，该 cask 同时安装 Homebrew FreeRDP。Windows 包内含 FreeRDP SDL 程序、DLL 和许可证，WinGet 的 portable 安装保留目录结构。启用本地清单的用户可运行 `winget install --manifest 清单目录`。安装后先打开一次设备窗口：首次启动会为当前用户写入 LaunchAgent 或 Windows 登录启动项，此后登录桌面自动发现机器人。可在连接选项中的 **Start at login** 关闭，也可运行 `simba-client autostart disable`，用 `status` 查询，用 `enable` 恢复。在系统设置中移除启动项后，再次打开设备窗口会保留该选择。

视频模式需要 GStreamer 运行时和 H.264 解码插件。Windows 便携包自带原生 RDP 查看器。使用独立 H.264 视频模式时，另装 GStreamer x86_64 运行时、RTP 和 H.264 解码插件，并把该运行时的 `bin` 目录加入当前用户的 `PATH`，再重新打开客户端。用 `gst-inspect-1.0 rtpstreamdepay` 和 `gst-inspect-1.0 avdec_h264` 检查插件。依赖清单见[屏幕采集与视频传输](../docs/media.md#依赖)。

## 相关文档

服务端包附带 `/usr/share/doc/simba-server/` 下的 `SESSIONS.md`、`DISPLAY.md` 和 `USB.md`。其余文档位于源仓库的 `docs/` 与 `packaging/` 目录。

- USB 直连：[USB 拓扑与配置](USB.md)
- 桌面后端：[图形会话后端](../crates/session/README.md)
- 显示输出：[显示输出控制](../crates/session/DISPLAY.md)
- 打包与发布：[构建与发行](RELEASE.md)
- 排错：[排错](../docs/troubleshooting.md)
