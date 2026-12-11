# 排错

本文按现象列出连接、登录、画面、剪贴板、视频、显示和开机设置的常见问题，给出诊断命令与处理办法。安装步骤见[安装与首次连接](../packaging/INSTALL.md)，桌面后端配置见[图形会话后端](../crates/session/README.md)。

## 诊断命令

下表列出常用诊断命令及其运行位置。

| 命令 | 运行位置 | 用途 |
| --- | --- | --- |
| `simba-client discover` | 电脑 | 列出当前网络接口上的 USB 与局域网机器人 |
| `simba-client doctor` | 电脑 | 显示本机网络接口与直连资格 |
| `simba doctor` | 机器人或电脑 | 显示网络接口、USB 控制器和已识别的专用链路 |
| `simba-session doctor` | 机器人 | 显示桌面后端组件、服务状态与监听配置 |
| `systemctl status simba-server` | 机器人 | 查看网关是否运行 |
| `sudo journalctl -u simba-server -b` | 机器人 | 查看本次启动日志与 SHA-256 指纹 |

## 连接与发现

### 设备发现失败

1. 在 **Manual connection** 输入机器人的 IP 地址或主机名，按 Enter。
2. 在机器人上运行 `systemctl status simba-server`，确认网关在运行。服务未启动时，用 `systemctl is-enabled simba-server` 检查开机设置，再用 `sudo systemctl start simba-server` 启动。
3. 局域网接口启用了防火墙时，放行所用本地网络的 UDP 47918。自动发现还需要 mDNS 的 UDP 5353。
4. 机器人日志出现 `mDNS unavailable` 时，mDNS 发现不可用，改用 **Manual connection** 输入地址。

USB 直连的完整条件见[USB 拓扑与配置](../packaging/USB.md)。

### 手动地址连接失败

默认 UDP 端口为 47918。用 `主机名:端口` 形式指定其他端口。确认电脑与机器人之间的路由可达，且机器人防火墙放行该端口。

### USB 直连未识别

1. 在机器人上运行 `simba doctor`，确认设备模式端口有空闲 UDC，或系统已识别专用物理链路。
2. 在启用设备模式的 SBC 上运行 `systemctl status simba-ncm.service`，确认服务已启动。
3. 两端都只有 USB 主机口时，须使用雷电、USB4 联网或带双端网络固件的主动桥线。普通 USB 数据线不能连接两个主机口。
4. 厂商复合设备占用了 UDC 时，改用其可达网卡走局域网，或按[注册厂商网卡或封装线束](../packaging/USB.md#注册厂商网卡或封装线束)登记专用链路。

### 首次连接指纹核对

在机器人上运行下面的命令，确认输出与窗口显示的 SHA-256 一致，再点 **Trust and connect**。

```sh
sudo simba-server --state-dir /var/lib/simba-connect fingerprint
```

两处不一致时，停止连接，检查是否选中了另一台机器人，并重新读取目标机器人的日志。设备身份由 `/var/lib/simba-connect` 中的文件生成，不要删除或替换该目录。

## 登录与桌面

### 无登录界面

在机器人上运行 `simba-session doctor`，检查 xrdp、Xorg、`gnome-remote-desktop` 等组件和服务状态。确认后端只监听回环地址：`ss -lnt` 中 3389 应仅由 `127.0.0.1` 监听。后端安装与配置见[图形会话后端](../crates/session/README.md)。

### 重连后程序丢失

用 **Disconnect** 关闭内嵌查看器，或关闭外部查看器窗口，都会保留机器人上的程序。机器人桌面里的注销结束会话。若已注销，原程序不会恢复。未注销时，能否回到同一会话取决于桌面后端，见[图形会话后端](../crates/session/README.md)。

## 画面与输入

### 剪贴板失效

确认连接前在 **Session settings** 中勾选了 **Clipboard**。

### 共享目录缺失

确认已在 **Shared folder (optional)** 填入电脑上存在的目录，并重新连接。填入目录后，连接会改用外部 FreeRDP 查看器。Flatpak 客户端还须按[查看器操作](usage.md#共享目录)在启动时授权该目录。

### 视频无画面

1. 确认使用内嵌查看器。设置共享目录，或勾选 **Resize to window**、**External FreeRDP viewer** 时，都没有视频入口。
2. 确认机器人的终端输出了授权码，并在两分钟内填入 **Video ticket**。
3. 确认机器人具备采集依赖。Wayland 需要 `python3-gi`、`gir1.2-gstreamer-1.0`、`gstreamer1.0-pipewire` 和当前桌面的 `xdg-desktop-portal` 后端，见[屏幕采集与视频传输](media.md#采集源)。
4. 确认客户端具备 H.264 解码插件。Windows 便携包需另装 GStreamer 运行时，并把该运行时的 `bin` 目录加入 `PATH`。用 `gst-inspect-1.0 rtpstreamdepay` 和 `gst-inspect-1.0 avdec_h264` 检查。

## 显示器

### 无可用显示输出

1. 确认机器人有已登录的物理座席。缺少物理图形会话时，`simba-seat grant` 报告没有物理图形会话。
2. 在机器人的远程桌面终端运行 `simba-seat grant`，取得一次性授权码。授权码两分钟内有效。
3. 在 **Displays** 面板点 **List outputs** 读取输出名，再用 **Switch** 切换。

命令语义与后端差异见[显示输出控制](../crates/session/DISPLAY.md)。

### 切换后画面丢失

切换先配置目的输出并回读分辨率，再关闭源输出。操作失败时程序尝试还原受影响的输出。还原源输出失败时保留已启动的目标。用 **List outputs** 确认当前活动输出，并按[显示输出控制](../crates/session/DISPLAY.md)重新切换。

## 开机设置

### 开机开关不可修改

1. 确认服务名在授权列表内。授权只允许管理机器人端指定的服务。
2. 配置了 `Also=`、会连带更改其他服务的启动项，须在机器人端操作。
3. 每次授权最长 30 分钟。过期后点 **End control**，再在机器人端重新取码。
4. 打开机器人端的「Simba 机器人设置」，确认授权尚未撤销。

流程见[远程管理开机服务](../packaging/INSTALL.md#远程管理开机服务)。

## 密钥环

### 密钥环解锁提示

自动登录不输入账号密码，密钥环可能提示解锁。用需要访问密钥环的账号打开「Simba 机器人设置」，在「密钥环」页设置免密或改回密码。免密后，已有和新写入的秘密以明文保存在该账号的密钥环文件中。操作见[本地桌面和密钥环](../packaging/INSTALL.md#本地桌面和密钥环)。
