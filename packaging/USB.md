# USB 拓扑与配置

本文说明机器人 USB 直连的三种接线形态、接口识别与配置步骤，适用于没有局域网或需要固定直连的场合。局域网发现与首次连接见[安装与首次连接](INSTALL.md)。协议层的设备身份判定见[软件架构](../CONTRIBUTING.md#软件架构)。

## 接线形态

下表列出三种接线形态及要求。

| 形态 | 适用 | 要求 |
| --- | --- | --- |
| USB 设备模式（CDC-NCM） | 机器人 SBC 带设备模式数据口 | 机器人侧一个空闲 UDC，USB 网卡使用链路本地地址 `fe80::1` |
| 双主机 USB4 或主动桥线 | 两端都只有 USB 主机口 | 雷电或 USB4 联网，或两端识别为网卡的主动桥线（PL27A1，VID/PID `067b:27a5`） |
| Linux xHCI DbC | 两端为支持 DbC 的 Linux 主机 | 无源 SuperSpeed A-A 调试线、内核配置 `CONFIG_USB_XHCI_DBGCAP`、客户端加载 `usb_debug` |

普通 USB 数据线无法连接两个主机口。三种形态的配置互相独立，也与桌面协议无关。

UDC 指 USB 设备控制器。DbC 指 xHCI 调试能力。

## 设备模式

1. 在带设备模式数据口的 SBC 上运行 `simba doctor`，确认有空闲 UDC。
2. 在该板开启设备模式后运行 `sudo systemctl enable --now simba-ncm.service`。有多个 UDC 时，在 `/etc/default/simba-ncm` 设定 `SIMBA_UDC=控制器名`。
3. 该服务只创建单一 CDC-NCM 功能，在 USB 网卡上配置链路本地地址 `fe80::1`。

已有厂商复合设备占用 UDC 时，用现有可达网卡走正常的局域网发现与手选流程。

## 双主机

- 双主机可使用 USB4NET/Thunderbolt IP，或带双端网络固件的 PL27A1 主动桥线（VID/PID `067b:27a5`）。
- Linux 上的 `thunderbolt-net`、`rndis_host` 以及 Windows 上匹配的专用网卡参与自动识别。其他网卡仍可手选。
- 独立 USB 网卡接交换机可能构成共享局域网，按局域网处理。

## Linux xHCI DbC

1. 准备专用无源 SuperSpeed A-A 调试线。线内不接通 VBUS 和 USB 2 的 D+/D−。目标需有支持 DbC 的外露端口和内核配置 `CONFIG_USB_XHCI_DBGCAP`。客户端须加载 `usb_debug`。
2. 在两台 Linux 机器安装支持 `ipv6-up-script` 的 `ppp`（pppd 2.5 及以上）。
3. 分别把本机角色的 `/usr/share/simba-{server,client}/70-simba-dbc-*.rules` 复制到 `/etc/udev/rules.d/`，运行 `sudo udevadm control --reload`。
4. 在机器人上按 `simba doctor` 给出的 PCI BDF 运行如下命令，再重新插线，udev 会启动对应 PPP 服务：

   ```sh
   sudo systemctl enable --now simba-dbc-enable@0000:00:14.0.service
   ```

5. 客户端用有作用域的 `[fe80::1%接口索引]:47918` 在无组播的链路上发现机器人。

这条链路需在真机上验证吞吐。

## 身份判定

USB 直连的身份判定要求实际 IPv6 link-local 地址、对应接口索引和本机识别的专用物理链路。macOS 查询 I/O Registry，Windows 查询系统 PnP 设备树。首次配件连接可能受系统权限提示约束。即使当前平台没有识别该硬件，仍可按局域网模式输入地址并核验设备指纹。

## 注册厂商网卡或封装线束

不带 Simba USB 描述符的厂商 gadget，或两只网卡永久封装为点对点连接的专用线束，可由 Linux 管理员在该接口仍连接时登记本机物理路径。下例中的 `usb0` 应换成实际接口名。必须确认网线不会改接共享交换机，授权依据是这根受控线束的物理所有权。普通 USB 网卡继续按局域网处理。

```sh
sudo /usr/lib/simba-server/link/dedicated-link register server usb0
sudo systemctl enable --now simba-direct-server@usb0.service
```

Linux 电脑使用同样的命令，把 `server` 换成 `client`。每次枚举会校验注册的 USB 设备路径、VID/PID 和可用序列号，或校验厂商 gadget 绑定的 UDC 及 Ethernet function，再为当前内核接口索引发放运行时标记。撤销时先运行 `systemctl disable simba-direct-server@usb0.service`，再运行 `dedicated-link forget server usb0`。
