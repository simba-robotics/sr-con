# 实测范围与验收记录

本文记录 Simba Connect 在哪些环境中实测通过、结果如何，并列出尚未验证的项目。表中的数值取自对应测试记录，编码请求值、设定值与实测值分别注明。复验方法见[集成测试](../CONTRIBUTING.md#集成测试)与[真机验收方法](../benchmarks/README.md)。

## 结果汇总

下表按范围汇总实测结论。

| 范围 | 环境 | 结果 |
| --- | --- | --- |
| 客户端连接 | Linux 客户端 | 局域网发现、键鼠、双向剪贴板、共享目录和视频画面切换通过。x86_64 Flatpak 在沙盒中显示了 1024×768 的测试桌面。 |
| 网关与开机服务 | Ubuntu、Arch Linux 虚拟机 | 登录前启动网关、以普通账号运行登记脚本、远程切换开机项均有实测记录。 |
| USB 与桌面重连 | 虚拟机 | USB 首次配对、拔插后传输与两种后端的断线重连通过。嵌套 Plasma Wayland 未通过。 |
| 本地桌面与密钥环 | Arch Linux 虚拟机 | 自动登录与免密密钥环通过。 |
| Windows 与 macOS 包 | Windows x64、macOS Apple Silicon | Windows 包在 Wine 下验证了组件加载、登录启动和网络收发。macOS arm64 通过编译检查。两者的原生安装和连接仍待验证。 |

## 会话后端与重连

下表列出会话后端的实测组合。

| 环境 | 版本 | 结果 |
| --- | --- | --- |
| Ubuntu 24.04 x86_64 KVM（内核虚拟机）来宾 | xrdp 0.9.24、xorgxrdp 0.9.19、FreeRDP 3 | 经实际 `simba-server` 与已固定设备指纹的 `simba-client tunnel` 连接。PAM 拒绝错误密码，正确登录产生 Xorg 桌面与 xterm。关闭原生 FreeRDP 查看器后两个进程继续运行，重连保留同一 sesman 会话、Xorg、xterm 和桌面画面。来宾用 xterm 作桌面测试程序。 |
| Ubuntu 24.04 Noble KVM 来宾 | Plasma Workspace 5.27.12、KWin 5.27.11、xrdp 0.9.24、xorgxrdp 0.9.19 | 来宾安装了 `plasma-desktop`、`plasma-workspace`、`kwin-x11`、`konsole`、`xrdp` 和 `xorgxrdp`。经 `simba-session setup-xrdp --desktop plasma-x11 --apply` 配置后，系统 PAM 登录成功，logind 会话类型为 x11。远程键盘启动 Konsole 并写入标记。关闭网络连接后重新登录，标记与 Plasma 面板仍在，Xorg、KWin、Konsole 和终端 shell 的 PID（进程号）一致。 |
| Arch Linux KVM 来宾 | GDM 51.2、GNOME Remote Desktop 51.1、Shell 51.1、FreeRDP 3.33.1 | 经已验证的 Simba 网关和服务凭据打开可交互的 GDM 选择账户画面。输入测试用户密码后，GDM 的 PAM 打开普通用户会话。服务端执行两次 RDP 重定向，客户端经同一网关显示 Wayland 桌面。断线后在新的 GDM 画面验证同一账户，原标记仍在，logind 会话、GNOME Shell、终端及其 shell 的 PID 一致。本次为软件渲染，分辨率 1280×720，关闭音频和剪贴板。 |
| Arch Linux KVM 来宾 | xrdp、xorgxrdp 0.10.4、Plasma 6.8.3 | PAM 登录成功并进入嵌套启动器，但 Plasma 6.8.3 的 KWin 要求父 X server 提供 DRI3 1.2 或更新版本。来宾采用 bochs-drm 软件显示，缺少 DRM render 节点，KWin 在启动时退出。 |

复现 xrdp 会话测试时，在一次性 Ubuntu 来宾安装 xrdp 后端和 `xterm`，准备全新的普通账户 `simbarobot`，用默认 `simba-session setup-xrdp --apply` 配置并启动后端。把源仓库的 `crates/session/tests/observe-guest.sh` 放入来宾，以 root 运行，把输出流保存为测试主机可读的日志。启动指向来宾后端的 Simba 网关，在仓库根目录用设备指纹与一次性密码文件运行：

```sh
python3 crates/session/tests/pam-reconnect.py --gateway ROBOT:47918 --fingerprint VERIFIED_FINGERPRINT \
  --guest-log /path/to/guest.log --password-file /path/to/disposable-password
```

测试主机需要 FreeRDP 3 和 Xvfb。测试用私有 X server 显示桌面，在已验证的 Simba 隧道内接受测试后端的自签名证书。

## 开机服务与远程控制

开机管理已在两种 KVM 来宾中实测。Ubuntu 冷启动后，用普通账号（UID 1001）运行了路径带空格的任务脚本。Arch 经已认证的 QUIC 控制流连接已安装的特权助手，切换真实 systemd 服务的开机设置，两次操作前后 PID 相同。撤销授权后网关拒绝后续请求。

## 本地桌面与密钥环

Arch 的 GDM 51 冷启动后自动进入专用账号的 Wayland 桌面，撤销自动登录后再开机回到登录界面。GNOME 免密密钥环在第二个隔离会话中读回了原测试条目。

## 显示输出

- 隔离的 Sway 1.12 实例创建了虚拟输出，从 1280×720 切至 1920×1080 并回读活动输出。
- Mutter 51.1 的两个合成器虚拟输出在独立会话总线上验证了来回切换。
- Xvfb 验证了 RandR 模式发现和固定。
- 隔离 KVM 来宾加载上游 EVDI 1.15.1 内核模块并使用对应 libevdi。两种固定输出均完成连接、内核 EDID/模式回读和释放后的断开状态校验。两份 EDID 也经 edid-decode 校验。
- 同一来宾中，Xorg modesetting 将 EVDI 连接器枚举为活动的 `DVI-I-1`，在该桌面调用 `display fixed` 实测得到 1920×1080。
- 可在专用测试机上用 `crates/session/tests/evdi-connector.sh /dev/dri/cardN` 复验连接器生命周期。
- KWin Wayland 6.8.3 与 KScreen 6.8.3 验证了两个虚拟输出：Virtual-0 固定为 1024×768，切至 Virtual-1 的 1280×720，再切回。每一步都用 kscreen-doctor 的 JSON 回读确认目标活动、源已关闭。
- xrdp 配置迁移在上游 v0.9.24、v0.10.4 和开发版模板上验证了幂等性。
- 单元测试覆盖部分失败回滚、错误模式、锁定 xrdp 目的地址和保留发行版 sesman 配置。
- 上述测试未接管宿主桌面。Mutter 51.1 用屏幕录制接口创建临时输出并切换时出现异常退出，交付版本只使用预置的 Mutter 虚拟输出。

## 采集与视频

一次本地运行使用 Ryzen 9 7940HS、GStreamer 1.28.9、x264 ultrafast，码率目标 6 Mbit/s，Rust 测试配置。1920×1080、60 FPS 的移动圆球动画经实际加密 QUIC 回环传输并解码后，接收端在 60.001 秒内读取 3559 帧，即 **59.32 解码帧率（FPS）**。

另用已知延迟 50 ms 的合成录像验证了光学对照分析器，4 次脉冲全部匹配，报告 p50 和 p95 均为 50 ms。

## USB 直连

在带 `dummy_hcd`、`cdc_ncm`、`usb_f_ncm` 和 IPv6 的一次性 Linux 虚拟机内完成设备模式验收。来宾内核命令行加入 `simba-ncm-fixture` 后运行 `sudo bash crates/link/tests/ncm-guest.sh`。脚本把 NCM 主机网卡移入另一网络命名空间，将未特权网关设为 `--lan off`，验证了真正的 USB 类驱动、首次配对及双向 QUIC 数据传输。测试在 Linux 7.3.6 的 KVM 来宾上完成。

模拟 USB 开机接线和运行中拔插均可配对和传输。

## 未验证项目

- 实体 USB 板卡、双主机线材与 DbC 链路的吞吐、供电、插拔时序和信号质量。
- 目标机器人上实际负载下的视频帧率、输入延迟与硬件编码效果。
- 与 NoMachine 的对照测量、实际面板呈现和弱网下的 RViz。
- Windows 与 macOS 的原生安装和连接。
- Xfce 全套桌面、板上负载与音频。
- 物理 HDMI 热插拔、显示驱动硬编码、合成器崩溃和多种旋转/缩放拓扑。
- 跨平台客户端重定向，以及目标 GNOME 与客户端版本组合。
- EVDI 在目标板卡 BSP 与合成器组合中的行为。
