# 查看器操作

本文说明连接建立后的常用操作：保留与结束会话、复制文字、共享目录、观看相机画面、切换显示器、远程调整开机设置。安装与首次连接见[安装与首次连接](../packaging/INSTALL.md)。操作失败时的诊断见[排错](troubleshooting.md)。

查看器有两种。内嵌查看器在 **Simba Connect** 窗口内绘制桌面，提供显示器、开机设置和视频入口。勾选 **External FreeRDP viewer** 或 **Resize to window**，或设置共享目录时，连接使用另开原生窗口的外部 FreeRDP 查看器。

## 保留与结束会话

内嵌查看器的 **Disconnect** 只关闭远程画面。外部 FreeRDP 查看器关闭窗口也只结束查看器进程。机器人上的程序和终端继续运行，下次用同一账号登录可回到原桌面。重连能否回到同一会话取决于桌面后端，见[图形会话后端](../crates/session/README.md)。

在机器人桌面里执行注销会结束会话，正在运行的程序随之退出。

## 复制文字

两端的文本剪贴板默认双向同步：在远程桌面复制的文字可粘贴到电脑，反之亦然。连接前可在 **Session settings** 中关闭 **Clipboard**。

## 共享目录

1. 打开 **Session settings**。
2. 在 **Shared folder (optional)** 填入电脑上的目录，再连接。
3. 连接建立后，该目录出现在远程桌面里。

共享目录只在外部 FreeRDP 查看器中生效。填入目录后，连接会自动改用外部查看器。需要内嵌查看器的功能（例如视频画面）时，清空该目录，取消勾选 **Resize to window** 和 **External FreeRDP viewer**，再重新连接。

Flatpak 客户端只能选择沙盒可见的目录。先在启动时授权目录，再填入同一路径：

```sh
flatpak run --filesystem="$HOME/RobotShare" org.simbaconnect.Client
```

## 观看相机或 RViz 画面

1. 在机器人桌面打开相机预览或 RViz。
2. 在同一桌面的终端运行 `simba-media share`。弹出屏幕选择器时，选择要分享的画面。
3. 在内嵌查看器点工具栏的视频图标，把终端给出的授权码填入面板中的 **Video ticket** 输入框，再点 **Start video**。

查看器收到第一帧 H.264 视频后切换画面，键鼠仍走 RDP。关掉视频或退出编码进程后，查看器恢复 RDP 画面。

设置共享目录、**Resize to window** 或 **External FreeRDP viewer** 时，连接使用外部查看器，没有视频入口。需要视频时先清除这三项设置再连接。采集依赖、编码器选择和传输细节见[屏幕采集与视频传输](media.md)。

## 切换显示器

1. 在远程桌面的终端运行 `simba-seat grant`。远程桌面须使用机器人物理座席（本机屏幕所在的图形会话）的同一账号。命令输出一次性授权码，授权码两分钟内有效。按 Ctrl+C 结束授权。
2. 点查看器工具栏的 **Displays**，在 **Display ticket** 填入授权码，点 **Attach**。
3. 点 **List outputs** 查看可用输出名。
4. 用 **Set fixed mode** 固定某个输出的分辨率，或用 **Switch** 从一个输出切到另一个输出。在 **Output / switch from**、**Switch to** 和分辨率输入框中填写实际输出名与尺寸。

可执行的操作取决于机器人的桌面环境。命令语义、后端差异和失败回滚见[显示输出控制](../crates/session/DISPLAY.md)。

**Displays** 面板只在内嵌查看器中提供。使用外部查看器时，须先清除共享目录，取消勾选 **Resize to window** 和 **External FreeRDP viewer**，再重新连接。

## 远程调整开机设置

开机设置的授权码在机器人端生成，流程见[远程管理开机服务](../packaging/INSTALL.md#远程管理开机服务)。在查看器工具栏打开 **Startup units**，点 **Attach** 后可用 **At boot** 开关设置下次开机是否启动。**Startup units** 面板同样只在内嵌查看器中提供。
