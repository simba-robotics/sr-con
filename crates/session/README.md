# 图形会话后端

`simba-session` 管理机器人本机的远程桌面后端。本文说明后端选择以及 xrdp、KDE 和 GNOME 的配置与检查。显示输出的控制命令见[显示输出控制](DISPLAY.md)。服务端安装见[安装与首次连接](../../packaging/INSTALL.md)，服务端包内为 `/usr/share/doc/simba-server/INSTALL.md`。

一个 SBC 同时只选一个桌面后端，网关始终转发到 `127.0.0.1:3389`。设备配对完成后，后端仍用自身账户验证。下列配置面向专用机器人或独立 xrdp 实例。

## 后端选择

下表列出可选后端与适用场景。

| 后端 | 桌面 | 适用 |
| --- | --- | --- |
| xrdp + xorgxrdp | Xfce 等 X11 桌面 | 全新 Ubuntu 机器人，`simba-setup` 的默认路径 |
| xrdp + xorgxrdp | Plasma X11 | 发行版仍提供 Plasma X11 会话 |
| xrdp + xorgxrdp | 嵌套 Plasma Wayland | 需要 KWin 原生 Wayland socket |
| GDM + GNOME Remote Desktop | GNOME Wayland | 需要无头 GDM 登录与 GNOME 会话持久化 |

## Xorg 虚拟桌面

在 Debian/Ubuntu 上安装发行版的 `xrdp`、`xorgxrdp` 和一个支持 X11 的桌面，例如 `xfce4`。部分发行版在安装软件包时会立即启动服务。先在网络边界封闭外部 RDP 3389，或在制作离线镜像时配置好后端再启动。首次配置一个新的后端时执行：

```sh
simba-session setup-xrdp
sudo simba-session setup-xrdp --apply
sudo systemctl enable --now xrdp-sesman.service xrdp.service
simba-session doctor
```

已经运行的实例需要在维护窗口重启两个服务，并再次检查监听地址。配置工具保留原有 TLS 证书路径、PAM 与 Xorg 启动参数，把原文件保存到 `/etc/xrdp/simba-backup-*`。它把桌面限定为本机 xorgxrdp，移除发行版示例中的通用 RDP/VNC 转发入口。xrdp 服务用户须能读取已配置的 TLS 私钥。用 `ss -lnt` 确认 3389 仅由 `127.0.0.1` 监听，老版本 sesman 的 TCP 3350 也须绑定回环。更换后端前停用旧服务。

登录界面由 xrdp 提供。sesman 经 PAM（可插拔认证模块）创建独立 Xorg 桌面。注销退出桌面，断开客户端保留应用。在同一账户、相同色深下重连，检查原先打开的应用和显示号。安装发行版 Xfce 会话后，可用 `sudo simba-session setup-xrdp --desktop xfce --apply` 选定 `startxfce4`。系统配置器验证会话入口，sesman 经系统账户认证后启动它。

xrdp 的音频经原生 RDP 音频通道传输。在目标镜像安装发行版的 `pipewire-module-xrdp` 或其同名源项目的拆分包，检查用户桌面执行了 `pipewire-xrdp.desktop` 的 XDG 自动启动项。客户端播放或采集须经协商，且桌面会话中应能看到 xrdp 的音频节点。应以远端播放测试音和按需录音实测通道方向。[xrdp](https://github.com/neutrinolabs/xrdp) · [PipeWire xrdp 模块](https://github.com/neutrinolabs/pipewire-module-xrdp)

## KDE 独立登录

KDE 沿用 xrdp 登录与 sesman 的系统 PAM 栈。为远程桌面准备单独的系统账户，安装与该账户匹配的完整 Plasma 桌面及屏幕锁组件。选定后端时执行以下一项，再按「Xorg 虚拟桌面」一节配置并启动服务。

- `sudo simba-session setup-xrdp --desktop plasma-x11 --apply` 选择原生 Plasma X11。配置器检查已安装的 Xsession 文件及 `startplasma-x11` 可执行文件，sesman 使用发行版入口启动桌面。已停止随发行版提供 Plasma X11 会话的版本不能选用此项。
- `sudo simba-session setup-xrdp --desktop plasma-wayland-nested --apply` 选择嵌套 Plasma Wayland。需要安装完整的 `startplasma-wayland`、带 X11 窗口后端的 KWin、systemd 用户管理器，以及注册 logind 会话的 PAM 模块。sesman 创建 Xorg 虚拟显示器，KWin 在该显示器中渲染。新应用可连接 KWin 的原生 Wayland socket。远程账户已存在其他图形会话时，启动器会报告冲突。桌面生命周期由 Plasma 的登录入口和 sesman 管理。[KWin 后端选择](https://github.com/KDE/kwin/blob/master/src/main_wayland.cpp) · [Plasma 会话启动](https://github.com/KDE/plasma-workspace/tree/master/startkde)

嵌套方案的键鼠、锁屏、桌面注销和断线重连仍需用目标镜像验收。这条路径提供独立的 KDE 桌面。机载屏上运行的 SDDM greeter 属于另一个座席。

嵌套方案要求父 X server 提供 DRI3 1.2 或更新版本。Plasma 6.8.3 的 KWin 在缺少 DRM render 节点的软件显示来宾上启动即退出。采用该方案的板卡须在实际 xorgxrdp 会话中验证 DRI3、KWin 启动、锁屏和重连。可检查用户的 `.xorgxrdp.*.log` 和本次登录的 KWin 日志。

## GNOME Wayland 独立登录

依赖 GDM、GNOME Remote Desktop 47 或更新版本、兼容的 Mutter，以及支持 RDP Server Redirection 的原生客户端。GNOME 47 引入远程登录会话持久化。该路径提供无头 GDM 登录和独立用户桌面。GNOME 在物理座席上提供的桌面共享有单独的锁屏行为。[GNOME 配置](https://github.com/GNOME/gnome-remote-desktop/blob/main/docs/configuration.md) · [版本记录](https://github.com/GNOME/gnome-remote-desktop/blob/main/NEWS)

1. 安装并启用 GDM，在更新到发行版的安全修订版本后选用 GNOME 桌面。按上游指引生成 GDM 远程登录服务可读取的证书与私钥。[GNOME TLS 配置](https://github.com/GNOME/gnome-remote-desktop/blob/main/docs/configuration.md)
2. 让系统防火墙持久包含 `simba-session rdp-firewall` 输出的 nftables 表，并在启动 RDP 前加载规则。系统服务可能监听通配地址，需要过滤来自非回环接口的 IPv4 和 IPv6 3389 访问。标准 nftables 系统可把输出放在管理员的 include 文件中，再经现有防火墙流程加载。确保 nftables 单元先于 `gnome-remote-desktop.service` 生效，并在网络策略重载时保留该表。broker 和 GNOME 须位于相同网络命名空间。
3. 执行 `sudo simba-session setup-gnome /absolute/cert.pem /absolute/key.pem`。它检查已生效的过滤规则，锁定后端端口，用系统级 `grdctl` 注册专用服务身份 `simba-gdm-gate`。随机密钥仅允许 root 读取，systemd 的 `LoadCredential` 将其提供给网关。客户端验证机器人身份并获准访问后，经加密连接取得该凭据以打开登录屏幕。用户在 GDM 输入该账户的密码。切回 xrdp 时移除 `/etc/systemd/system/simba-server.service.d/gdm-gate.conf`，运行 `systemctl daemon-reload` 并重启网关。
4. 从另一台设备验证 3389 无法直接连通，再经 broker 登录、启动应用、断开、重连，确认回到原会话。RDP 的登录重定向须仍经原设备的受认证隧道。该组合须按目标 GNOME 和客户端版本验收。

## 验证状态

已测组合与未验证项见源仓库的[实测范围与验收记录](../../docs/verification.md)。本机可用 `simba-session doctor` 检查已装组件、服务状态与监听配置。
