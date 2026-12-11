# Simba Connect

本项目是一款适用于单线/局域网内机器人快速连接调试的远程桌面调试工具。

![客户端发现了一台名为 Bench Robot 的机器人。绿色线路指向 LAN，设备旁有 Connect 按钮。](docs/images/device-browser.png)

Simba Connect 由两部分组成。电脑上的客户端（`simba-client`）发现机器人、核验设备身份并显示远程桌面。机器人上的网关（`simba-server`）接受已授权连接，把桌面流转发到本机远程桌面协议（RDP）后端，并提供视频转发与开机服务管理。组件职责、协议和源码入口见[软件架构](CONTRIBUTING.md#软件架构)。

客户端可构建为 Linux 原生包和 Flatpak 包，另有 Windows 与 macOS 包。后两者的原生安装与连接尚未验证。机器人端面向带 systemd 的 Linux 发行版。当前仓库提供源码和本地打包脚本，未附预构建的发布仓库。

## 快速开始

1. 在机器人上安装服务端并配置远程桌面。全新的 Ubuntu 24.04 机器人可运行 `simba-setup` 自动安装 Xfce 与 xrdp。已有桌面的机器人沿用现有环境。
2. 在电脑上安装客户端，打开 **Simba Connect**。
3. 在设备列表中选择机器人。首次经局域网连接时，把窗口中的 SHA-256 指纹与机器人上的指纹核对一致，再点 **Trust and connect**。登录界面出现后，输入机器人上的 Linux 用户名和密码。

安装命令、USB 直连条件和防火墙端口见[安装与首次连接](packaging/INSTALL.md)。

## 文档索引

下表按目的列出文档。

| 目的 | 文档 |
| --- | --- |
| 安装服务端与客户端，完成首次连接 | [安装与首次连接](packaging/INSTALL.md) |
| 断开与重连、复制文字、传文件、看视频、切显示器 | [查看器操作](docs/usage.md) |
| 列表中没有机器人、没有登录界面、视频没有画面 | [排错](docs/troubleshooting.md) |
| 机器人开机后运行哪些程序，如何远程改开机项 | [开机服务](packaging/INSTALL.md#开机服务) · [远程管理开机服务](packaging/INSTALL.md#远程管理开机服务) |
| USB 直连的接线形态与配置 | [USB 拓扑与配置](packaging/USB.md) |
| 选择并配置机器人桌面后端 | [图形会话后端](crates/session/README.md) |
| 固定分辨率、切换输出、提供虚拟输出 | [显示输出控制](crates/session/DISPLAY.md) |
| 相机与 RViz 画面的采集、编码与传输 | [屏幕采集与视频传输](docs/media.md) |
| 哪些组合实测通过、哪些还没测 | [实测范围与验收记录](docs/verification.md) |
| 代码组织、协议与源码入口 | [软件架构](CONTRIBUTING.md#软件架构) |
| 本地构建与集成测试 | [本地构建](CONTRIBUTING.md#本地构建) · [集成测试](CONTRIBUTING.md#集成测试) |
| 打包与发布 | [构建与发行](packaging/RELEASE.md) |
| 真机验收方法与通过条件 | [真机验收方法](benchmarks/README.md) |

## 目录结构

```text
crates/
  client/       Iced 客户端：发现、连接与查看器界面
  transport/    QUIC 传输、设备身份、授权与协议帧
  server/       机器人网关进程
  session/      桌面后端配置与显示输出
  seat/         物理座席授权与显示命令
  link/         USB 拓扑、局域网发现与 simba 诊断工具
  media/        屏幕采集、编码与视频传输
  presenter/    FreeRDP 适配器与原生通道
docs/           查看器操作、排错、采集说明与验收记录
packaging/      安装、USB 配置、发行步骤与各平台打包文件
benchmarks/     真机验收方法与测量脚本
tools/          机器人设置工具（Tk 界面与特权入口）
scripts/        构建、打包、安装与冒烟测试脚本
```

## 贡献与许可

构建、测试和文档约定见[开发指南](CONTRIBUTING.md)。源码采用 **GPL-2.0-only**，许可证全文见 [LICENSE](LICENSE)。
