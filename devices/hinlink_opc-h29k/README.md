# HINLINK OPC-H29K

QuartzWrt 设备层。目标：`rockchip/armv8`，设备 ID `hinlink_opc-h29k`，
产物 `immortalwrt-rockchip-armv8-hinlink_opc-h29k-squashfs-sysupgrade.img.gz`。

## 来源与基座能力

- **设备树来自主线 LEDE**（coolsnowwolf/lede master）：
  `target/linux/rockchip/files/arch/arm64/boot/dts/rockchip/rk3528-opc-h29k.dts`
  （hw v1.3，提交 `3cfb3952dd0082e800ae6607c4f79d5587a8b486`），设备层原样投放，
  仅在文件头加来源注释。
- 基座 ImmortalWrt 25.12 @ `3682a14d`（Linux 6.12.112）**已含 RK3528 SoC 全套回移**
  （dtsi/clk/pinctrl/thermal/pmdomain/combphy/stmmac/dwmmc/saradc 等）与
  `package/kernel/aic8800`（radxa-pkg fork 2026-03，`kmod-aic8800-sdio` + 固件）。
- U-Boot 2025.10 **自带 `configs/generic-rk3528_defconfig`**（最小通用板级 DTS：
  eMMC/SD/UART0），与 LEDE 对 H29K 的 `UBOOT_DEVICE_NAME := generic-rk3528`
  选择一致；本设备层只补 OpenWrt 侧变体注册，不新增 U-Boot 板级 DTS。

## 硬件概况（LEDE DTS + 同型社区资料核对）

- SoC：Rockchip RK3528（4×Cortex-A53）
- 内存/存储：4GB / **8GB eMMC（真机实测；社区资料写 64GB 不实）**（SDHCI HS200）+ microSD
- 有线：1× RTL8211F 千兆（GMAC1，RGMII-ID，reset GPIO4_C2）
- WiFi：**AIC8800 SDIO**（SDIO0；WL_REG_ON GPIO1_A6、host-wake GPIO1_A7）
- 蜂窝：M.2 5G 模组位（USB3 host + UART2），`red:4g` / `blue:5g` / `green:work` LED、
  `rfkill-modem`
- 屏幕：SPI1 172×320 小屏（LEDE DTS 记 `sitronix,st7789v`；同型社区资料有 GC9307 批次）
- 其他：IR 接收、TF、USB2/USB3 host
- 调试串口：UART0，`1500000n8`（与基座 `default.bootscript` 的 rk3528 分支一致）

## 本设备层做什么

### 1. 设备树（files overlay）

`files/target/linux/rockchip/files/arch/arm64/boot/dts/rockchip/rk3528-opc-h29k.dts`
→ 基座 `target/linux/rockchip/files/...`。已用基座 6.12.112 的 dtsi + cpp/dtc
逐字编译验证通过（仅上游 dtsi 自带的 `/soc` unit-address 警告）。

### 2. 设备定义（patches/0002）

`target/linux/rockchip/image/armv8.mk` 追加：

```make
define Device/hinlink_opc-h29k
  $(Device/rk3528)
  DEVICE_VENDOR := HINLINK
  DEVICE_MODEL := OPC-H29K
  DEVICE_DTS := rk3528-opc-h29k
  UBOOT_DEVICE_NAME := generic-rk3528
  DEVICE_PACKAGES := kmod-aic8800-sdio wpad-openssl
endef
TARGET_DEVICES += hinlink_opc-h29k
```

`BOOT_FLOW := pine64-img`（`Device/rk3528`）产出**完整启动盘镜像**：
u-boot-rockchip.bin 写在 0x40 扇区、boot 分区 32MiB 对齐、随后 rootfs。

### 3. U-Boot 变体（patches/0001）

`package/boot/uboot-rockchip/Makefile` 追加 `U-Boot/generic-rk3528`
（`$(U-Boot/rk3528/Default)`，ATF `rk3528_bl31_v1.20.elf` + TPL
`rk3528_ddr_1056MHz_v1.11.bin`，`BUILD_DEVICES := hinlink_opc-h29k`），
并加入 `UBOOT_TARGETS`。

### 4. 目标与分区（seed.config）

```text
rockchip/armv8 + hinlink_opc-h29k
KERNEL 32MiB / rootfs 1024MiB（1GiB）
```

eMMC 8GB（实测）；rootfs 1GiB 已容纳完整 Quartz 预装（squashfs 本体约 53MiB），
其余空间留给 overlay/按需安装（2026-12-09 用户拍板 1G）。

### 5. 预装（preinstall.config）

- **WiFi：只装 AIC8800 SDIO**（`kmod-aic8800-sdio`，固件随包带出）；
  `AIC8800_SDIO_BT_SUPPORT` 显式关闭（本机不启用蓝牙栈）。
- **5G：预装 qmodem 栈**（用户 2026-12-09 拍板，与 NL68K/FNet3399 同款）：
  `luci-app-quartzmodem` + `quartz-modem-api`，驱动/支持项沿用
  `config/common.config` 的 Vendor QMI + PCIe/MHI + MTK-T7XX + Qfirehose。
- 通用层已覆盖：wpad-openssl / wifi-scripts / wireless-regdb、quartz-defaults、
  ttyd、btrfs 等；`config/preinstall/drivers.config` 的加装网卡家族（含 AIC8800
  USB/PCIe）保持项目口径不变。

### 6. 网络默认

基座 `02_network` 对未列机型走默认分支：**`eth0` = LAN**（单网口）。
H29K 只有 1× GbE，若作主路由需在 LuCI 里把 `eth0` 改为 WAN（或按需建 PPPoE）。

### 7. USB3（M.2 5G）修复（2026-12-09 真机反馈）

真机首次刷入后发现 M.2 模组只跑 USB2（`lsusb -t` 480M、dmesg
`xhci-hcd: USB3 root hub has no ports`）。根因：**主线 6.12 的 `rk3528.dtsi`
里 `usb_host0_xhci` 没有 `phys`/`phy-names` 链接**（LEDE 的 6.1 厂商 dtsi 有），
USB3 SuperSpeed PHY（`combphy`）没挂到 DWC3 上。设备层 DTS 已按 LEDE 原样补回：

```dts
&usb_host0_xhci {
	phys = <&usb2phy_otg>, <&combphy PHY_TYPE_USB3>;
	phy-names = "usb2-phy", "usb3-phy";
	dr_mode = "host";
	status = "okay";
};
```

基座内核 `CONFIG_PHY_ROCKCHIP_NANENG_COMBO_PHY=y`、`CONFIG_USB_DWC3=y` 均已内建。

**冷启动竞态（2026-12-09 真机验收发现）**：模组由常电供电，冷启动时先于 SoC 的
USB3 PHY 就绪即开始枚举，只会以 480M 连接；刷入后必须复位一次模组才会重新以
5000M 枚举。设备层因此增加 `/etc/init.d/78-h29k-modem-usb3`（START=78，先于
qmodem_init=80）：若 FM350-GL（0e8d:7127）未在 SuperSpeed，则脉冲
`rfkill-modem`（DTS reset-gpios）复位并等待其 5G 重新枚举，随后由 qmodem 扫描拨号。
真机验证：复位后 `lsusb -t` 为 5000M、`AT+CGPADDR` 拨号正常、下行吞吐正常。

**APN**：qmodem 的 APN 为空时 `AT+CGACT=1,0` 返回 ERROR（PDP 无法激活、无法上网）。
首次使用需在 LuCI「QuartzModem」或 qmodem 设置里填写运营商 APN（测试卡为联通
46001，APN=`3gnet`）；0.2.2 的 APN 推荐可辅助选择。APN 属于设备配置，不写死进镜像。

## 未启用 / 后续

- **小屏**：LEDE DTS 使能了 SPI1 ST7789V 面板节点，但基座目前没有
  `kmod-fb-tft-st7789v`（只有 `kmod-fb-tft` 核心；GC9307 在 NL68K 设备层）。
  本次不出屏显；如要启用，需先确认真实屏控制器（ST7789V 或 GC9307 批次），
  再按 NL68K 的 `zz-video-*` 设备层模式补 kmod 与用户态。
- **风扇**：LEDE DTS 无 pwm-fan 节点（只开了 pwm5），如需风扇按同型社区 DTS 补。
- **IR**：基座 `CONFIG_IR_GPIO_CIR` 未开，节点存在但无驱动。
- **SARADC**：基座 `CONFIG_ROCKCHIP_SARADC` 未开（无按键用途）。

## 构建与验收

```bash
cd ~/quartzwrt/QuartzWrt-Builder
scripts/build-local.sh --device hinlink_opc-h29k
```

构建侧验收（`scripts/check-manifest.sh`）：公共断言 + 本设备
`DEVICE_MANIFEST_PACKAGES`（AIC8800 + WiFi 用户态 + qmodem 闭包）+ 镜像存在性
（`*hinlink_opc-h29k*squashfs-sysupgrade.img.gz`）。

真机验收（2026-12-09）：板名 `hinlink,opc-h29k`、1GiB rootfs、AIC8800 AP、
M.2 FM350-GL USB3 5000M（冷启动复位钩子生效）、邻区扫描、5G SA n78 拨号与联网
全部通过；关机断电冷启动复验通过。

### 初次刷写

产物是完整启动盘镜像（idbloader/SPL + U-Boot + boot + rootfs），与原厂分区布局一致：

```bash
gunzip -k immortalwrt-rockchip-armv8-hinlink_opc-h29k-*-squashfs-sysupgrade.img.gz
rkdeveloptool ld                      # Maskrom 模式
rkdeveloptool db rk3528_spl_loader_v1.10.112.bin
rkdeveloptool wl 0 immortalwrt-*-hinlink_opc-h29k-*.img
rkdeveloptool rd
```
