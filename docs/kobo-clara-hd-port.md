# Kobo Clara HD (N249) 移植记录

本文记录基于 [`scokyfei/Veradroid-Libra2`](https://github.com/scokyfei/Veradroid-Libra2)（并参考 [`xyc0677/veradroid`](https://github.com/xyc0677/veradroid) 与 [`leechan/Veradroid-Libra-Color`](https://github.com/leechan/Veradroid-Libra-Color)）将 VeraDroid（Android 7.1.1 / 32-bit ARMv7）移植到 **Kobo Clara HD（N249）** 的实机硬件核对、内核模块构建、实机验证结果与后续优化计划。

## 一、实机硬件核对（固件 `4.38.23171`）

| 项目 | Kobo Clara HD (N249) 实机探测值 | 与 Libra 2 (N418) 对比 |
|---|---|---|
| 设备标识 | `N249*`，Device ID `376` (`nova`) | `N418*` (`io`) |
| SoC / CPU | NXP i.MX6SLL，单核 Cortex-A9 @ 1 GHz（ARMv7 / NEON） | **相同** |
| 内核 | `4.1.15-00136-g12655eaaef89` (`SMP PREEMPT`，GCC 5.3.0，`CONFIG_MODVERSIONS=y`) | 同为 4.1.15，vermagic 不同，已重编 `.ko` |
| 内存 | 508 MB (`MemTotal: 508328 kB`) | **相同**（512 MB） |
| 存储 | 内置可换 8 GB microSD（`/mnt/onboard` 6.8 GB） | Libra 2 为 32 GB eMMC |
| 显示 | `mxc_epdc_fb`，`1072×1448`，300 ppi，8 bpp，`stride=1088`（`hasEclipseWfm=0`） | Libra 2 为 `1264×1680` |
| 触摸 | `cyttsp5_mt`（`event1`，MT Protocol A，`ABS=ef30000 0`） | Libra 2 为 Elan MT-B（`vinput.c` 已同时支持 A/B） |
| 按键 | `gpio-keys`（`event0`，Power + Hall，无实体翻页键） | Libra 2 多 2 个翻页键 |
| 前光 / 色温 | `mxc_msp430.0/brightness`（0–100）+ `lm3630a_led/color` | **完全相同** |
| 电池 / 充电 | `mc13892_bat`、`acpwr`、`usbpwr` | **完全相同** |
| 深度休眠 | `freeze standby mem`，中断 `Power` / `Hall`，RTC `snvs-rtc-lp` + `rtc_ricoh619` | **完全相同** |
| Wi-Fi / 蓝牙 | `sdio_wifi_pwr` + `8189fs`（RTL8189FTV，网卡接口 **`eth0`**），**无蓝牙** | Libra 2 为 `8723ds` (`wlan0`) + 蓝牙 |

## 二、内核模块（[`host/kobo/kmod/4.1.15-00136-g12655eaaef89/`](../host/kobo/kmod/4.1.15-00136-g12655eaaef89/)）

基于 `kobolabs/Kobo-Reader/hw/imx6sll-clara/kernel.tar.bz2`、实机 `/proc/config.gz` 与从实机内核镜像 + `/proc/kallsyms` 提取的 6,666 个导出符号 CRC 编译（27 个核心对象符号 CRC 100% 匹配，含 `module_layout = 0xb005e3c1`）：

- `binder_linux.ko`（32-bit 协议 7，含 `vd_uaccess.h`，注册于 `/sys/class/binder/binder/dev`）
- `kobo_zsmalloc.ko` + `kobo_zram.ko`（256 MB 压缩交换）
- `kobo_madvise.ko`（配合 `libkobo_madvise.so` 弥补 `# CONFIG_ADVISE_SYSCALLS is not set`）
- `kobo_pagecache.ko`

当前状态：`status = device-verified`（已于实机固件 `4.38.23171` 通过全部 5 个模块 `insmod` 验证，含 `unshare -m` OK 与 `/sys/block/zram0` 创建，并完成首次完整 Android 启动）。

## 三、已实机验证的关键适配参数与里程碑

1. **里程碑 1（内核模块与容器前置 — 已通过）**：
   - `busybox unshare -m true` 返回 `OK`；
   - 5 个 `.ko` SHA-256 校验通过并全部 `insmod` 成功；
   - [`kmod.sh`](../host/kobo/boot/lib/kmod.sh) 已兼容 `/sys/class/binder/binder/dev` 字符设备号探测（不局限 `/proc/misc`）。
2. **里程碑 2（触摸轴校准与显示参数 — 已通过）**：
   - 结合 `fbink -e`（`touchSwapAxes=1; touchMirrorX=1; touchMirrorY=0; hasEclipseWfm=0`）及实机原始点击事件采集（左上 `(51, 1032)`、右下 `(1390, 60)`），确定 [`clarahd.conf`](../host/kobo/models/clarahd.conf)：
     - `TOUCH_SWAP_XY=1`、`TOUCH_FLIP_X=1`、`TOUCH_FLIP_Y=0`
     - `KFB_ECLIPSE=0`
     - `WIFI_IF=eth0`、`WIFI_DRV=8189fs`、`WIFI_PS_SUPPORTED=0`、`BT_BRIDGE=0`
3. **里程碑 3（首次完整启动 Android 7.1.1 — 已通过）**：
   - 复用 `Veradroid-Libra2 v1.1.0` ARMv7 二进制与系统镜像，通过 NickelMenu / KOReader 双入口实机首次启动成功。
   - **实测耗时记录**：在原装 8 GB microSD 卡上，首次启动分配 2 GB `veradroid-sys.img` + 解压初始化 rootfs 耗时约 **18 分钟**后进入桌面准备阶段并可正常使用（已在 [`veradroid.sh`](../host/kobo/boot/veradroid.sh) 调整首次启动提示文案）。

## 四、后续优化方向

1. **首次初始化速度与进度可见性**：Clara HD 原装 microSD 卡随机小文件写入较慢（约 18 分钟）；后续可在初始化阶段将解压细粒度进度刷新到屏幕，并探索优先预分配稀疏镜像 / 更优 `mke2fs` 参数或提示更换高速 A1/A2 TF 卡。
2. **`8189fs` Wi-Fi 省电适配**：目前为求稳定设了 `WIFI_PS_SUPPORTED=0`；从实机 `dmesg` 可见 `8189fs` 已默认自带 LPS 省电（`rtl8188f_set_FwPwrMode_cmd(): FW LPS mode = 2`），后续可针对 `eth0` 的 `8189fs` 节点适配交互期退出省电与休眠期断电重连。
3. **深度休眠（`mem`）与功耗实测**：长时间验证 `rc5t619` / `snvs-rtc-lp` 唤醒过滤效果与待机每小时掉电率。
4. **触摸、手势与前光体验打磨**：在真实阅读场景下细调 `TOUCH_EDGE_PX`、边缘滑动调光/色温（`mxc_msp430.0` + `lm3630a_led`）、EPDC 刷新参数与低内存应用预编译策略。
