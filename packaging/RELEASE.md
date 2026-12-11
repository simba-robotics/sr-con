# 构建与发行

本文面向发布者，说明 Debian 包与 APT 仓库、Flatpak 包以及 Windows 和 macOS 包的构建与分发条件。安装步骤见[安装与首次连接](INSTALL.md)。真机验收条件见[真机验收方法](../benchmarks/README.md)。

源码采用 GPL-2.0-only。客户端链接了采用 Apache-2.0 的 `winit` 等依赖，组合包的分发许可仍待处理。

## 构建 Debian 包与 APT 仓库

在目标架构的 Ubuntu 24.04 构建机安装 Rust stable、Python 3.11+、`build-essential`、`binutils` 和 `dpkg`。构建客户端还需要 `pkg-config freerdp3-dev libwayland-dev libxkbcommon-dev libudev-dev`。命令在仓库根目录执行。仓库自带的构建工作流覆盖 AMD64 与 ARM64 原生 runner。单独用 `--role server` 或 `--role client` 可减少构建量。

```sh
scripts/build-presenter.sh target/release
scripts/package-deb.py
scripts/publish-apt.py --packages dist/deb --out dist/apt-snapshot --key "$SIGNING_KEY_FINGERPRINT"
```

已交叉编译时，可给 `package-deb.py --arch aarch64 --artifacts 目标目录`。打包器检查每个 ELF 的 CPU 架构和要求的 glibc 版本。签名仓库包括 `Packages`、`Packages.gz`、`Release`、`Release.gpg`、`InRelease` 和导出的公钥。

将快照内容发布到运营者控制的 HTTPS 目录，并向使用者提供可独立核验的签名公钥。安装公钥到 `/usr/share/keyrings/simba-archive-keyring.gpg`，在 APT 源添加 `deb [signed-by=/usr/share/keyrings/simba-archive-keyring.gpg] 实际仓库URL stable main`，随后运行 `sudo apt update` 与 `sudo apt install simba-client` 或 `simba-server`。

## Flatpak

`scripts/package-flatpak.sh` 生成 `dist/flatpak/simba-client-<版本>-<架构>.flatpak` 并打印其 SHA-256。构建需要 Cargo、Python 3、Flatpak 和 `flatpak-builder`。首次构建下载 SDK、Rust 工具链和锁定版本的依赖。脚本会在最终运行时中检查客户端、适配库和 SDL 查看器。安装与沙盒限制见[安装与首次连接](INSTALL.md#flatpak-客户端)。

## macOS 与 Windows

`scripts/package-native.py` 从编译好的本机二进制创建 ZIP，按 ZIP 实际字节计算 SHA-256，并生成 Homebrew Cask 或 WinGet 清单。

macOS 的 Cask 写入 `Casks/simba-connect.rb`，声明 `freerdp` 依赖。Windows 的清单写入 `manifests/s/SimbaConnect/Client/<版本>/`，包含 version、locale 和 installer 三个 YAML，安装类型为 portable。运营者可用 `winget validate --manifest 清单目录` 校验，再送入自有的 WinGet 源。

发布者须先完成二进制分发条件检查，再把 ZIP 发布到清单指定的 HTTPS 地址。macOS 方面，把 `Casks/simba-connect.rb` 放入自有的 Homebrew tap 后，用户即可安装。公开发行前可将 ad-hoc 签名流程换成发布者 Developer ID 签名与 notarization，并对最终 ZIP 重新生成校验值。

推送 `v*` 标签或手动运行 GitHub 工作流时，各平台只验证构建。工作流文件为 `.github/workflows/release-packages.yml`，分别构建 Ubuntu 24.04 的 AMD64 与 ARM64 Debian 包、Flatpak 包、macOS arm64 和 Windows x64 客户端。
