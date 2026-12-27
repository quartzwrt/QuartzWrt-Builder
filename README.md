# QuartzWrt

<p align="center">
  <strong>基于 ImmortalWrt 的定制化路由系统</strong><br>
  ImmortalWrt 25.12 基座 · Quiet Glass 界面 · Flutter App · 蜂窝 / 5G 模组管理
</p>

<p align="center">
  <a href="https://github.com/quartzwrt/QuartzWrt-Builder/releases/latest"><img src="https://img.shields.io/github/v/release/quartzwrt/QuartzWrt-Builder?label=firmware&color=007AFF" alt="最新固件"></a>
  <img src="https://img.shields.io/badge/base-ImmortalWrt%2025.12-6E6E73" alt="ImmortalWrt 25.12">
  <img src="https://img.shields.io/badge/license-MIT-3DDC84" alt="MIT">
</p>

QuartzWrt 是以 ImmortalWrt 25.12 为只读基座的 OpenWrt 衍生发行版。定制内容通过 quartz、thirdparty、themes 三条 Feed 与设备适配层叠加，不修改上游源码；蜂窝 / 5G 管理以 qmodem 为基座扩展。

本仓库负责固件的构建、设备适配与发布。主题、Dashboard、daemon 与 app-api 在 [QuartzWrt-Packages](https://github.com/quartzwrt/QuartzWrt-Packages)，手机端在 [QuartzWrt-App](https://github.com/quartzwrt/QuartzWrt-App)，社区插件与第三方主题分别在 [QuartzWrt-ThirdParty](https://github.com/quartzwrt/QuartzWrt-ThirdParty) 与 [QuartzWrt-Themes](https://github.com/quartzwrt/QuartzWrt-Themes)。

> 当前版本 **v0.2.10**，支持六个硬件目标，发布标准版（std）。Docker 以 `quartz-docker` 可选包提供，不再构建独立变体。

<p align="center">
  <img src="docs/images/readme/ui-dashboard-zh-dark.webp" width="840" alt="QuartzWrt 仪表盘（暗色）">
</p>
<p align="center"><sub>NLnet XiGuaPi V3 真机 · Quiet Glass 暗色 · 截图已脱敏</sub></p>

## 主要定制内容

### Quartz Web 界面

- Quartz 主题在 LuCI 原生结构上重做布局、控件与响应式规则，提供浅色 / 暗色两套 CSS token；玻璃材质仅用于侧栏、顶栏、操作条与截图框，内容区保持实底。
- `quartz-daemon` 聚合系统、网络、Docker、设备与蜂窝数据，Dashboard 通过一次快照请求渲染整页。
- 系统、网络、蜂窝、Docker、Bandix 流量、服务与核心、在线设备集中呈现；卡片按实际安装情况显示。
- 主题配置提供不透明度、模糊强度、默认外观与壁纸；移动端表格按行转为卡片。

### Android App

- 通过 mDNS 发现同网段路由器，使用 TOFU 证书指纹配对与独立令牌；令牌可在路由器上吊销。
- 在手机上查看状态、修改路由器配置、管理应用与软件包；配置修改先列出将写入字段，90 秒未确认自动回滚。
- 支持 Tailscale 远程访问；内嵌 tsnet 仍在实验中。

### 蜂窝 / 5G 管理

- 以 qmodem 为基座：模组信息、信号与小区、拨号、SIM / 短信、AT 调试、邻区、流量统计与重置计划。
- 在 Erya FNet3399（RG520N-EU）、Hiveton H5000M、NLnet XiGuaPi V3（FM150-AE）与 HINLINK OPC-H29K（FM350-GL）上完成过蜂窝功能验证。

### 签名软件源与 OTA

- apk 索引使用 EC P-256 稳定密钥签名；OTA 清单使用 usign 签名并绑定镜像 sha256。
- `quartz-ota-update` 可检查并应用更新；每个目标有自己的 OTA 清单，避免跨机型误升级。
- 软件源地址：<https://sources.quartzwrt.org/quartz-feed>

### 构建与发布

- ImmortalWrt 作为只读基座，定制通过三条 Feed 与设备适配层叠加，不写回上游。
- 基座版本与自有 Feed 锁定到 commit，构建可追踪；同名包扫描与 manifest 断言作为构建门禁。
- 设备差异集中在 `devices/<设备名>/`，不改上游仓库。

## 范围与边界

- 支持的目标以 Releases 中列出的五个为准；其他硬件未做验证，不随本版本提供镜像。
- 第三方插件与主题遵循各自许可证；不承诺所有插件与所有机型组合可用。
- 内嵌 tsnet 为实验功能；常规远程访问依赖 Tailscale。
- Docker 以 `quartz-docker` 可选包提供，不再单独发布 Docker 固件变体。

## 下载与刷写

前往 [Releases](https://github.com/quartzwrt/QuartzWrt-Builder/releases/latest) 下载最新固件。v0.2.10 发布标准版（std），Docker 通过 `quartz-docker` 包启用。

| 设备 | 平台 | 下载文件 |
| :--- | :--- | :--- |
| Hiveton H5000M | `mediatek/filogic` | `immortalwrt-mediatek-filogic-hiveton_h5000m-squashfs-sysupgrade.bin` |
| Erya FNet3399 | `rockchip/armv8` | `immortalwrt-rockchip-armv8-erya_fnet-3399-squashfs-sysupgrade.img.gz` |
| Ariaboard Photonicat | `rockchip/armv8` | `immortalwrt-rockchip-armv8-ariaboard_photonicat-squashfs-sysupgrade.img.gz` |
| NLnet XiGuaPi V3 | `rockchip/armv8` | `immortalwrt-rockchip-armv8-nlnet_xiguapi-v3-squashfs-sysupgrade.img.gz` |
| HINLINK OPC-H29K | `rockchip/armv8` | `immortalwrt-rockchip-armv8-hinlink_opc-h29k-squashfs-sysupgrade.img.gz` |
| x86_64 通用 | `x86/64` | `immortalwrt-x86-64-generic-squashfs-combined-efi.img.gz`<br>`immortalwrt-x86-64-generic-squashfs-combined.img.gz` |

每个 Release 都附带 `.manifest`、`profiles.json`、`sha256sums`、`config.buildinfo`、`feeds.buildinfo` 与各目标 OTA 清单。下载后可校验：

```sh
sha256sum -c sha256sums
```

### 刷写说明

- **升级已运行的 ImmortalWrt / QuartzWrt**：在 LuCI「系统 → 备份/升级」上传 sysupgrade 镜像。默认保留配置与已安装软件包列表（`sysupgrade -k`）；新固件首启后会自动从签名软件源重装用户安装的软件包（跳过镜像已带包，单个失败不阻塞启动）。需要恢复默认时选择不保留配置（或使用 `sysupgrade -n`），此时不会恢复用户软件包。
- **H5000M**：刷入 `*-squashfs-sysupgrade.bin`。
- **rockchip 目标**：刷入 `*-squashfs-sysupgrade.img.gz`。首次从原厂固件刷入，或设备分区特殊时，请先阅读对应设备说明。
- **x86_64**：EFI 机器使用 `-combined-efi.img.gz`，传统 BIOS 使用 `-combined.img.gz`。写入磁盘会清空整块盘，请先确认目标设备。
- 刷写期间不要断电。

### 首次启动

1. 电脑或手机连接路由器的 LAN 口或 Wi-Fi。
2. 浏览器打开 `http://192.168.1.1`。
3. 按 LuCI 提示设置 root 管理密码（App 配对也需要此密码）。
4. 如需手机管理，安装 [QuartzWrt App](https://github.com/quartzwrt/QuartzWrt-App/releases/latest)，在同一局域网自动发现并配对。

## 配合 App 使用

QuartzWrt App 提供概览、路由器配置、应用与软件包管理、蜂窝 / 5G 以及远程访问。

<p align="center">
  <img src="docs/images/readme/app-overview-zh-dark.webp" width="240" alt="QuartzWrt App 概览">
</p>
<p align="center"><sub>App 概览 · Android 模拟器截图 · 数据已脱敏</sub></p>

1. 在手机安装 [最新 APK](https://github.com/quartzwrt/QuartzWrt-App/releases/latest)。
2. 手机连接路由器的 Wi-Fi，打开 App 等待自动发现。
3. 输入路由器 root 密码完成配对。
4. 需要远程管理时，在路由器启用 Tailscale，并在 App「设置 → 远程访问」中添加 tailnet 地址。

> 局域网自动发现需要 QuartzWrt v0.2.6 或更新版本（app-api r30）。旧固件可在 App 中手动输入地址连接。

## 软件源与 OTA

固件已预置签名软件源，通常只需要：

```sh
apk update
apk upgrade
```

手动添加时，将以下地址写入 `/etc/apk/repositories.d/quartz-feed.list`：

```text
https://sources.quartzwrt.org/quartz-feed/packages/<arch>/quartz
https://sources.quartzwrt.org/quartz-feed/packages/<arch>/thirdparty
https://sources.quartzwrt.org/quartz-feed/packages/<arch>/themes
https://sources.quartzwrt.org/quartz-feed/targets/<board>/<subtarget>/packages
```

通过 SSH 检查并安装系统更新：

```sh
quartz-ota-update --check
quartz-ota-update --apply --keep-config
```

保留配置升级时默认启用“升级后自动重装用户安装的软件包”（新固件首启联网从签名软件源
重装；加 `--no-restore-packages` 可关闭）；更新中心页面也可单独取消勾选，并在重启后
显示最近一次恢复结果。不保留配置（`--apply` 不带 `--keep-config`，或 `sysupgrade -n`）
不会恢复用户软件包。手动通过 LuCI「系统 → 备份/升级」升级时保持勾选“保留配置”和
“已安装软件包列表”即同样生效。

> 软件源与 OTA 通道只提供标准版；Docker 变体不再单独发布。

## 更多截图

| 仪表盘（浅色） | QuartzModem（暗色） |
| :---: | :---: |
| <img src="docs/images/readme/ui-dashboard-zh-light.webp" width="420" alt="QuartzWrt 仪表盘浅色"> | <img src="docs/images/readme/ui-qmodem-zh-dark.webp" width="420" alt="QuartzModem 5G 模组页"> |

## 支持的设备

| 设备 | 平台 | 硬件要点 | 验证情况 |
| :--- | :--- | :--- | :--- |
| **Ariaboard Photonicat** | `rockchip/armv8` | RK3568 · M.2 5G · 板载 WiFi · 电池管理 | 镜像构建、LuCI / Dashboard，适配完成 |
| **Erya FNet3399** | `rockchip/armv8` | RK3399 · RG520N-EU · AP6236 · PWM 风扇 | 5G（RG520N-EU）、WiFi / 蓝牙、风扇温控 |
| **Hiveton H5000M** | `mediatek/filogic` | MT7987A · WiFi 7（MT7992）· 2.5G 网口 · M.2 USB 5G | 5G、WiFi 7、风扇温控、2.5G 网口 |
| **NLnet XiGuaPi V3** | `rockchip/armv8` | RK3568 · GC9307 小屏 · QCNFA765 · M.2 USB 5G | 小屏、5G（FM150-AE）、qmodem、Quiet Glass |
| **HINLINK OPC-H29K** | `rockchip/armv8` | RK3528 · AIC8800 SDIO · M.2 USB3 5G · 8GB eMMC | 5G（FM350-GL）、AIC8800、USB3 冷启动修复 |
| **x86_64 通用** | `x86/64` | 软路由、迷你主机或虚拟机 | 构建 + 基础功能 |

设备细节与构建说明：

- [Ariaboard Photonicat](devices/ariaboard_photonicat/README.md)
- [Erya FNet3399](devices/erya_fnet-3399/README.md)
- [Hiveton H5000M](devices/hiveton_h5000m/README.md)
- [NLnet XiGuaPi V3](devices/nlnet_xiguapi-v3/README.md)
- [HINLINK OPC-H29K](devices/hinlink_opc-h29k/README.md)

## 相关仓库

| 仓库 | 说明 |
| :--- | :--- |
| [QuartzWrt-Builder](https://github.com/quartzwrt/QuartzWrt-Builder) | 固件构建、设备适配与发布 |
| [QuartzWrt-Packages](https://github.com/quartzwrt/QuartzWrt-Packages) | 主题、Dashboard、daemon、app-api、QuartzModem |
| [QuartzWrt-ThirdParty](https://github.com/quartzwrt/QuartzWrt-ThirdParty) | 社区插件收集、版本锁定与适配 |
| [QuartzWrt-Themes](https://github.com/quartzwrt/QuartzWrt-Themes) | 第三方 LuCI 主题源 |
| [QuartzWrt-App](https://github.com/quartzwrt/QuartzWrt-App) | Flutter 移动端：发现、配对、远程访问与全量管理 |

官网：<https://quartzwrt.org> · 软件源页面：<https://sources.quartzwrt.org/quartz-feed/index.html>

## 开发与构建

<details>
<summary><strong>展开：本地构建、CI 与目录结构</strong></summary>

### 本地构建

需要 Linux 构建环境（WSL2 可用，项目需放在 Linux 文件系统，不要放在 `/mnt/c`）。首次全量构建约 45–90 分钟，取决于机器配置。

```sh
git clone https://github.com/quartzwrt/QuartzWrt-Builder.git
cd QuartzWrt-Builder

# 默认 x86_64 目标
scripts/build-local.sh

# 设备目标
scripts/build-local.sh --device hiveton_h5000m
scripts/build-local.sh --device erya_fnet-3399
scripts/build-local.sh --device nlnet_xiguapi-v3
```

发布构建需要注入签名密钥：`QUARTZ_SIGNING_DIR=~/.quartz-signing scripts/build-local.sh`。构建依赖与 WSL 注意事项见 [TDD §7.4](docs/TDD.md)。

### CI

GitHub Actions 仅手动触发，用于发布前或基础设施变更后的干净环境验收：

```sh
gh workflow run build.yml -f device=hiveton_h5000m
gh workflow run build.yml -f device=erya_fnet-3399
```

### 目录结构

| 路径 | 职责 |
| :--- | :--- |
| `config/` | 基座锁定、三 Feed、构建种子与预装层 |
| `devices/<设备名>/` | 设备适配：补丁、投放文件、设备种子与镜像断言 |
| `scripts/` | 本地构建、设备适配、签名、发布与 OTA 演练 |
| `docs/` | 技术设计（TDD）与签名 / OTA 运行手册 |
| `.github/workflows/` | CI 构建与每周锁定检查 |

### 更多文档

- [技术设计文档（TDD）](docs/TDD.md)
- [签名与 OTA 运行手册](docs/SIGNING-OTA.md)
- [Flutter App 设计规范](https://github.com/quartzwrt/QuartzWrt-App/blob/main/docs/DESIGN.md)

</details>

## 致谢

QuartzWrt 基于 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) 与 [OpenWrt](https://openwrt.org/) 构建，与两个项目无隶属关系。第三方软件包遵循各自的许可证；主题包内的 MiSans 字体 © Xiaomi，遵循其自身许可。

## 许可证

本仓库以 MIT 许可证发布，详见 [LICENSE](LICENSE)。
