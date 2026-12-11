# 屏幕采集与视频传输

本文说明相机预览和 RViz 等画面如何从机器人桌面采集、编码并经网关传到电脑，包括采集源、编码器选择、依赖和限制。操作步骤见[查看器操作](usage.md#观看相机或-rviz-画面)。实测吞吐见[实测范围与验收记录](verification.md#采集与视频)。

## 组成

采集程序 `simba-media` 运行在机器人的登录桌面内，只采集启动它的那个图形会话。程序向终端输出一次性授权码，供已认证的查看器换取视频流。

编码后的 H.264 以 RTP 承载，由网关用 QUIC 数据报转发。过期的视频帧不重传。查看器收到第一帧后切换画面，键鼠仍走 RDP。视频结束或编码进程退出后，画面回到 RDP。

`--width`、`--height` 和 `--fps` 是编码请求值。实际帧率取决于板级插件、采集源和客户端解码器。

## 采集源

- **X11**。默认采集当前显示器。
- **Wayland**。经桌面的屏幕选择器取得用户授权的 PipeWire 文件描述符。机器人需要 `python3-gi`、`gir1.2-gstreamer-1.0`、`gstreamer1.0-pipewire` 和当前桌面的 `xdg-desktop-portal` 后端。
- **已有授权的 PipeWire 节点**。用 `--source pipewire --node 节点号` 指定。

`--source auto` 在 Wayland 使用系统屏幕选择器，在 Xorg 使用 X11 采集。源码见 [portal.py](../crates/media/src/portal.py)。

## 编码与解码

程序试编码后选择可用的编码器：VA、Rockchip MPP、Jetson、x264 或 OpenH264。接收端经同一条 QUIC 连接收取 H.264/RTP，用 GStreamer 解码为 RGBA。编码端见 [main.rs](../crates/media/src/main.rs)，接收端见 [lib.rs](../crates/media/src/lib.rs)。

## 命令

在机器人的登录桌面终端运行：

```sh
simba-media share --width 1920 --height 1080 --fps 60 --bitrate 12000
```

`--bitrate` 的单位是 kbit/s，上例为 12 Mbit/s。终端随后打印一次性授权码，把该授权码填入内嵌查看器的 **Video ticket**。

## 依赖

机器人端：

- `gstreamer1.0-tools`、`gstreamer1.0-plugins-good`、`gstreamer1.0-plugins-bad`、`gstreamer1.0-plugins-ugly`、`gstreamer1.0-libav`。
- Wayland 采集另需 `python3-gi`、`gir1.2-gstreamer-1.0`、`gstreamer1.0-pipewire` 和当前桌面的 `xdg-desktop-portal` 后端。

电脑端：

- GStreamer 运行时，以及对应的 H.264 解码器和 RTP depayloader。
- Windows 便携包自带原生 RDP 查看器。使用独立 H.264 视频模式时，另装 GStreamer x86_64 运行时，把该运行时的 `bin` 目录加入当前用户的 `PATH`，再重新打开客户端。用 `gst-inspect-1.0 rtpstreamdepay` 和 `gst-inspect-1.0 avdec_h264` 检查插件。

服务端包附带 `simba-media`。可用的编码器取决于片上系统（SoC）和板级插件。
