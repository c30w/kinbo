# Veradroid-ClaraHD (`c30w/kinbo`)

*An Android 7.1.1 reading environment (VeraDroid port) for **Kobo Clara HD (N249)** — based on [`scokyfei/Veradroid-Libra2`](https://github.com/scokyfei/Veradroid-Libra2), with verified 4.1.15 kernel modules, NickelMenu & KOReader dual entry points, `cyttsp5_mt` touch calibration, and `eth0` (`8189fs`) Wi-Fi adaptation.*

将开源项目 [`Veradroid-Libra2`](https://github.com/scokyfei/Veradroid-Libra2)（基于 [`xyc0677/veradroid`](https://github.com/xyc0677/veradroid) `legacy` 分支，Android 7.1.1 / 32-bit ARMv7）移植到 **Kobo Clara HD（N249）**，并参考 [`Koboweread`](https://github.com/scokyfei/Koboweread) 与 [`Veradroid-Libra-Color`](https://github.com/leechan/Veradroid-Libra-Color) 的内核模块构建与多机型硬件配置架构。

Android 运行在独立的 `ext4` 系统镜像（`veradroid-sys.img`）与挂载命名空间容器（`busybox unshare -m`）内，**不刷机、不替换 Kobo 内核、不改动 Kobo 系统分区与原生书库**；退出后自动卸载镜像与 loop 设备，不影响 USB 传书，随时一键返回 Kobo 原生界面（Nickel）或 KOReader。

- **当前仓库**：`c30w/kinbo`（已合入 `main` 分支，已发布实机完整包 Release [`v1.1.0-clarahd`](https://github.com/c30w/kinbo/releases/tag/v1.1.0-clarahd)）
- **核心移植基线**：[`scokyfei/Veradroid-Libra2`](https://github.com/scokyfei/Veradroid-Libra2)
- **参考项目**：[`xyc0677/veradroid`](https://github.com/xyc0677/veradroid)（原作者 `ajie`）、[`scokyfei/Koboweread`](https://github.com/scokyfei/Koboweread)、[`leechan/Veradroid-Libra-Color`](https://github.com/leechan/Veradroid-Libra-Color)
- **交接与续研文档**：完整开发历程、改动清单、目录树、生产文件与后续优化路线见 [`docs/PROJECT_HANDOFF.md`](docs/PROJECT_HANDOFF.md)（实机硬件记录见 [`docs/kobo-clara-hd-port.md`](docs/kobo-clara-hd-port.md)）
- **开源协议**：GPL-3.0-or-later（见 [`LICENSE`](LICENSE)、[`NOTICE`](NOTICE)、[`THIRD_PARTY.md`](THIRD_PARTY.md)）；[`host/kobo/kmod/`](host/kobo/kmod/) 下的 Linux 内核模块及 [`tools/kmod/clarahd-src/`](tools/kmod/clarahd-src/) 源码遵循 GPL-2.0。

> 本项目为社区开源项目，与 Rakuten Kobo、Google、腾讯或 Amazon 均无关联。仓库与安装包**不包含任何个人隐私数据、设备序列号、Wi-Fi 凭证或第三方闭源应用 APK**（如微信读书需由用户自行安装）。

---

## 适用设备与实机验证状态

| 项目 | 规格 / 状态 |
|---|---|
| 设备型号 | **Kobo Clara HD (N249)**（NXP i.MX6SLL 单核 Cortex-A9 + NEON，512 MB RAM，1072×1448 300 ppi Carta 墨水屏） |
| 已验证固件 | **4.38.23171**（内核 `4.1.15-00136-g12655eaaef89`，5 个外挂 `.ko` 与首次完整启动已实机通过） |
| 兼容保留 | **Kobo Libra 2 (N418)**（运行期按 `/mnt/onboard/.kobo/version` 自动切换机型配置） |
| 启动入口 | **NickelMenu**（可独立使用，无需安装 KOReader）或 **KOReader 插件**（两者可同时安装） |
| 存储空间 | 建议 Kobo 剩余空间 **≥ 2.5 GB**（首次启动自动创建 2 GB `ext4` 镜像） |

---

## 与 Libra 2 相比的关键硬件适配

Clara HD 与 Libra 2 同属 `i.MX6SLL + Linux 4.1.15 + 512 MB RAM` 平台，但存在以下实机差异，均已在 [`clarahd.conf`](host/kobo/models/clarahd.conf) 与宿主脚本中适配：

- **专用内核模块（`4.1.15-00136-g12655eaaef89`）**：基于 Kobo GPL 内核源码与实机导出符号 CRC 编译了 `binder_linux.ko`（32 位协议 7）、`kobo_zsmalloc.ko`、`kobo_zram.ko`、`kobo_madvise.ko`、`kobo_pagecache.ko`；[`kmod.sh`](host/kobo/boot/lib/kmod.sh) 支持从 `/sys/class/binder/binder/dev` 读取主次设备号创建 `/dev/binder`。
- **屏幕与波形**：`1072×1448`（300 ppi，8 bpp，`stride=1088`），实机探测 `hasEclipseWfm=0`，配置 `KFB_ECLIPSE=0`。
- **触摸轴校准（`cyttsp5_mt`，MT Protocol A）**：实机采集校准为 `TOUCH_SWAP_XY=1`、`TOUCH_FLIP_X=1`、`TOUCH_FLIP_Y=0`。
- **无实体翻页键 & 无蓝牙**：仅保留 `gpio-keys` 电源键与霍尔皮套，默认设置 `BT_BRIDGE=0`；靠全局边缘手势、顶边下拉面板和左下角长按返回操控。
- **Wi-Fi 适配**：实机驱动为 `sdio_wifi_pwr` + `8189fs`（RTL8189FTV），网卡接口名为 **`eth0`**（非 Libra 2 的 `wlan0`），已通过 [`kobo.sh`](host/kobo/boot/lib/kobo.sh) `kobo_wifi_if()` 参数化。
- **首次启动时间说明**：Clara HD 原装内置 8 GB microSD 卡随机小文件写入较慢，**首次创建并解压 2 GB 系统镜像约需 15–20 分钟**（实测约 18 分钟进入桌面准备阶段），期间请保持电量充足并耐心等待，切勿中途强制断电；后续二次启动会直接复用镜像，恢复正常启动速度。

更多实机硬件参数、验证记录与后续优化清单见：[`docs/kobo-clara-hd-port.md`](docs/kobo-clara-hd-port.md)。

---

## 安装与使用（免 SSH，USB 解压即用）

1. 确保 Kobo Clara HD 固件为 `4.38.23171`（或先核对 `uname -r`），且可用空间 **≥ 2.5 GB**。
2. 将打包生成的 `Veradroid-ClaraHD-<版本>-full.zip` 中的 `.adds` 目录合并解压到 Kobo U 盘根目录：
   ```text
   .adds/
   ├── Veradroid-ClaraHD/                         # 主程序、内核模块与纯净 Android rootfs
   ├── nm/Veradroid-ClaraHD                       # NickelMenu 入口
   └── koreader/plugins/Veradroid-ClaraHD.koplugin/  # KOReader 插件入口
   ```
3. 安全弹出 USB，从以下任一入口启动：
   - **NickelMenu**：右下角菜单 → `Veradroid-ClaraHD (Android)`
   - **KOReader**：顶部菜单 → 工具 → `Veradroid-ClaraHD` → `启动 Veradroid-ClaraHD (Android)`
4. 首次启动请耐心等待约 **15–20 分钟** 完成系统镜像初始化，完成后自动进入 Android 7.1.1 桌面 `VeraHome`。
5. **返回 Kobo / 常用手势**：长按屏幕**左下角 2 秒**或从顶边下拉点击「返回 Kobo」；左右边缘上下滑动调节前光亮度与色温；短按电源键休眠/唤醒。

---

## 从源码构建 Clara HD 发布包

```sh
# 1. 交叉编译 Kobo ARMv7 静态二进制（或复用 Veradroid-Libra2 同架构二进制）
ZIG=/path/to/zig FBINK_DIR=/path/to/fbink E2FSPROGS_TAR=/path/to/e2fsprogs-1.47.1.tar.xz \
  sh tools/kobo/build-kobo-bin.sh build/kobo-bin

# 2. 生成 Clara HD 完整包与增量升级包（自动使用 host/kobo/kmod 下的 Clara HD 模块并执行隐私审计）
KOBO_MODEL=clarahd \
BIN_DIR=build/kobo-bin \
LEGACY_DIR=/path/to/veradroid-legacy-or-libra2-bundle \
  sh tools/kobo/build-release.sh dist
```

---

## 致谢与许可

- 感谢 [`xyc0677/veradroid`](https://github.com/xyc0677/veradroid)（`ajie`）、[`scokyfei/Veradroid-Libra2`](https://github.com/scokyfei/Veradroid-Libra2) 与 [`scokyfei/Koboweread`](https://github.com/scokyfei/Koboweread)（`scokyfei`）、[`leechan/Veradroid-Libra-Color`](https://github.com/leechan/Veradroid-Libra-Color)。
- 感谢 [`NiLuJe/FBInk`](https://github.com/NiLuJe/FBInk)、[`KOReader`](https://github.com/koreader/koreader)、[`NickelMenu`](https://github.com/pgaskin/NickelMenu) 与 [`霞鹜文楷 (LXGW WenKai)`](https://github.com/lxgw/LxgwWenKai)。
- 本项目主体代码遵循 **GPL-3.0-or-later**（见 [`LICENSE`](LICENSE)），[`host/kobo/kmod/`](host/kobo/kmod/) 内核模块遵循 **GPL-2.0**。
