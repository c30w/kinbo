# `c30w/kinbo` 项目完整交接文档（PROJECT HANDOFF）

> 本文档完整沉淀了 **Veradroid-ClaraHD（Kobo Clara HD / N249）** 从硬件探测、内核模块编译、HAL 移植、实机验证、Release 发布到阅读应用适配的全部开发要点、改动清单、目录树、生产文件与后续优化路线。
> 即使清空或删除原有云端对话，本地拉取本仓库 `main` 分支后，开发者或新的 AI 助手仅凭本文档与仓库内容即可 **100% 无缝接续后续开发**。

---

## 一、项目定位与上游基线

- **仓库**：`https://github.com/c30w/kinbo`（默认分支 `main`）
- **核心目标**：将 Android 7.1.1（32-bit ARMv7，VeraDroid 容器方案）移植并持续优化到 **Kobo Clara HD (N249)**，在不刷机、不改动 Kobo 原厂内核与系统分区的前提下，通过独立 `ext4` 镜像 + `busybox unshare -m` 运行 Android 阅读应用，随时返回原生 Nickel 或 KOReader。
- **核心移植基线**：[`scokyfei/Veradroid-Libra2`](https://github.com/scokyfei/Veradroid-Libra2)（基于 commit `d0e92f45b9c54f38999c09fac8d2b442e09a2e03`）
- **参考上游**：
  - [`xyc0677/veradroid`](https://github.com/xyc0677/veradroid)（`legacy` 分支，原作者 `ajie`）
  - [`scokyfei/Koboweread`](https://github.com/scokyfei/Koboweread)（4.1.15 外挂内核模块源码参考）
  - [`leechan/Veradroid-Libra-Color`](https://github.com/leechan/Veradroid-Libra-Color)（多机型硬件配置架构参考）
- **兼容保留**：运行期按 `/mnt/onboard/.kobo/version` 自动识别机型，同时保留对 **Kobo Libra 2 (N418)** 的兼容。
- **开源协议**：主体代码 **GPL-3.0-or-later**（见 [`LICENSE`](../LICENSE)）；[`host/kobo/kmod/`](../host/kobo/kmod/) 内核模块二进制及 [`tools/kmod/clarahd-src/`](../tools/kmod/clarahd-src/) 内核模块源码遵循 **GPL-2.0**。

---

## 二、完整开发历程与对话要点

### 阶段 0：实机硬件探测与可行性评估
在实机 **Kobo Clara HD (N249)** 上采集 `/proc/config.gz`、`/proc/kallsyms`、内核启动分区镜像及系统节点，确认以下实机参数：
- **设备标识**：`N249*`，Device ID `376`（代号 `nova`），固件 `4.38.23171`
- **内核版本**：`4.1.15-00136-g12655eaaef89`（`#68 SMP PREEMPT Fri May 6 14:04:51 CST 2022 armv7l`，GCC 5.3.0，`CONFIG_MODVERSIONS=y`）
- **与 Libra 2 (N418) 相同项**：NXP i.MX6SLL 单核 Cortex-A9 @ 1 GHz（ARMv7 / NEON）、512 MB RAM（`MemTotal: 508328 kB`）、前光与色温节点（`mxc_msp430.0/brightness` + `lm3630a_led/color`）、电池/充电节点（`mc13892_bat`, `acpwr`, `usbpwr`）、`mem` 深度休眠与中断/RTC 路径（`Power`, `Hall`, `snvs-rtc-lp`, `rtc_ricoh619`）。
- **与 Libra 2 的 4 项核心差异**：
  1. **内核模块 vermagic & CRC**：内核为 `4.1.15-00136-g12655eaaef89`，需按实机导出符号 CRC 重新编译 5 个 `.ko`。
  2. **显示与触摸**：`1072×1448`，300 ppi，8 bpp，`stride=1088`，`hasEclipseWfm=0`（`KFB_ECLIPSE=0`）；触摸芯片为 `cyttsp5_mt`（`event1`，MT Protocol A），非 Libra 2 的 Elan MT-B。
  3. **无线与外设**：Wi-Fi 驱动为 `sdio_wifi_pwr` + `8189fs`（RTL8189FTV），接口名为 **`eth0`**（非 `wlan0`）；**无蓝牙**（`BT_BRIDGE=0`）；**无实体翻页键**。
  4. **存储介质**：原厂为内置可换 8 GB microSD（`/mnt/onboard` 约 6.8 GB），随机小文件写入明显慢于 Libra 2 的 32 GB eMMC。

### 阶段 1：内核模块编译与实机验证（Milestone 1 — 已通过）
1. **符号 CRC 精确匹配**：从实机内核镜像 + `/proc/kallsyms` 提取全部 **6,666 个导出符号 CRC**，与 `kobolabs/Kobo-Reader/hw/imx6sll-clara/kernel.tar.bz2` + 实机 `config.gz` 交叉比对，27/27 核心对象符号 CRC **100% 一致**（含 `module_layout = 0xb005e3c1`）。
2. **编译踩坑与已固化解法**（源码已完整归档至 [`tools/kmod/clarahd-src/`](../tools/kmod/clarahd-src/)）：
   - **坑 1（硬浮点工具链冲突）**：`arm-linux-gnueabihf-gcc` 编译 4.1.15 会与 `-msoft-float` 冲突报错 `selected processor does not support ldrex/pldw` → **解法**：安装并使用软浮点工具链 `gcc-arm-linux-gnueabi`（`CROSS_COMPILE=arm-linux-gnueabi-`）。
   - **坑 2（GCC 13 编老内核 `dtc` 报错）**：`multiple definition of yylloc` → **解法**：将 `scripts/dtc/dtc-lexer.lex.c*` 中的 `YYLTYPE yylloc;` 改为 `extern YYLTYPE yylloc;`。
   - **坑 3（`binder.o` 编译报错）**：缺少 32 位宏及 GCC 13 下 ARM `get_user`/`put_user` 的 `__asmeq` 报错 → **解法**：在 `binder/Makefile` 加入 `-DCONFIG_ANDROID_BINDER_IPC_32BIT=1 -Wno-int-conversion`，并引入 [`vd_uaccess.h`](../tools/kmod/clarahd-src/binder/vd_uaccess.h) 将用户态访问路由至 `copy_to_user`/`copy_from_user`。
3. **实机验证通过**：在 Clara HD 固件 `4.38.23171` 上执行实机测试包，确认 `UNSHARE_M=OK`、5 个 `.ko` SHA-256 校验通过并全部 `insmod` 成功、`/sys/block/zram0` 创建成功、`58 kobo_madvise` 与 `223 uinput` 就绪。
4. **`binder` 设备节点适配**：实机 `binder_linux.ko` 将字符设备号注册在 `/sys/class/binder/binder/dev`（而非 `/proc/misc`），已在 [`host/kobo/boot/lib/kmod.sh`](../host/kobo/boot/lib/kmod.sh) 兼容处理。

### 阶段 2：触摸校准与 HAL 移植（Milestone 2 — 已通过）
- 结合 `fbink -e` 实机输出（`touchSwapAxes=1; touchMirrorX=1; touchMirrorY=0; hasEclipseWfm=0`）与原始点击采样（左上 `(51, 1032)`、右下 `(1390, 60)`），结合 `input/vinput.c` 中 `SWAP_XY` 先于 `FLIP_X` 执行的顺序，精确确定 [`host/kobo/models/clarahd.conf`](../host/kobo/models/clarahd.conf)：
  - `TOUCH_SWAP_XY=1`、`TOUCH_FLIP_X=1`、`TOUCH_FLIP_Y=0`
  - `KFB_ECLIPSE=0`
  - `WIFI_IF=eth0`、`WIFI_DRV=8189fs`、`WIFI_PS_SUPPORTED=0`、`BT_BRIDGE=0`
- 完成全套宿主脚本机型参数化、NickelMenu / KOReader 双入口配置，以及 `tools/kobo/build-release.sh` 对 `KOBO_MODEL=clarahd` 的支持，所有脚本均通过 `sh -n` 静态检查。

### 阶段 3：首次完整启动 Android 7.1.1（Milestone 3 — 已通过）
- 复用 `Veradroid-Libra2 v1.1.0` ARMv7 二进制与纯净 rootfs，叠加 Clara HD 适配层并通过 NickelMenu 启动。
- **实测关键现象**：Clara HD 原厂 8 GB microSD 随机写入慢，首次启动创建 2 GB `ext4` 镜像 + 解压初始化 rootfs 耗时约 **18 分钟**，随后顺利进入桌面准备并正常使用；后续二次启动直接复用镜像。该耗时已在 [`README.md`](../README.md) 与 [`host/kobo/boot/veradroid.sh`](../host/kobo/boot/veradroid.sh) 闪屏文案中明确提示。

### 阶段 4：隐私清理、合入 `main` 与 Release 发布（已完成）
- 全仓通过隐私/合规审计（无序列号、无个人路径/用户名、无 LAN IP、无 Wi-Fi 凭证、无闭源 APK/日志/镜像残留）。
- 移植代码已合并到 `c30w/kinbo` `main` 分支（并删除临时开发分支 `feat/clara-hd-port`）。
- 已发布 GitHub Release **`v1.1.0-clarahd`**（含一键部署完整包 `Veradroid-ClaraHD-v1.1.0-full.zip` 与 `SHA256SUMS.txt`）。
- 已清理 Kobo 设备上的全部开发期临时测试文件。

### 阶段 5：阅读软件适配调研要点（参考结论）
- **APK 兼容条件**：Clara HD 容器运行 **Android 7.1.1（API 25）+ 32-bit ARM (`armeabi-v7a` / `armeabi`) + 512 MB RAM**。
- **通过离线 AXML 检查确认兼容的代表性应用**：
  - `com.tencent.weread.eink` 2.1.2（微信读书墨水屏版，minSdk 24，`armeabi-v7a`）
  - `com.duokan.readex` 5.3.7（多看阅读X 水墨屏版，17.9 MB，minSdk 16，`armeabi`）— **512 MB 墨水屏本地 EPUB 精排首选**（体积轻、无现代大版本广告与内存膨胀；7.x/8.x 过于臃肿不推荐）
  - `com.duokan.einkreader` 1.2.0（多看阅读墨案电纸书定制版，minSdk 21，`armeabi-v7a`）
  - `com.duokan.reader` 5.8.7 / 6.1.7 / 6.4.6.4（同包名互斥，仅能装一个，如需云同步可选 6.1.7 或 1.2.8 墨水屏提取版）
- **自动装包机制**：将 APK 以**纯 ASCII 文件名**放入 Kobo 的 `.adds/Veradroid-ClaraHD/apps/`，启动 Android 后由宿主自动安装（中文文件名在部分 shell/mount 场景下易出编码问题，建议统一 ASCII 重命名）。

---

## 三、全部代码改动清单（相对 `Veradroid-Libra2` 基线）

### 1. 新增文件
| 路径 | 作用 |
|---|---|
| [`host/kobo/models/clarahd.conf`](../host/kobo/models/clarahd.conf) | Kobo Clara HD (N249) 机型硬件配置文件（屏幕、触摸、Wi-Fi、蓝牙、按键、镜像/内存参数） |
| [`host/kobo/kmod/4.1.15-00136-g12655eaaef89/`](../host/kobo/kmod/4.1.15-00136-g12655eaaef89/) | 实机验证通过的 5 个 `.ko` 模块、`SHA256SUMS`、`firmware`、`status`、`README.md` |
| [`tools/kmod/clarahd-src/`](../tools/kmod/clarahd-src/) | 上述 5 个 GPL-2.0 内核模块的完整 C/H/Makefile 源码（`binder/`, `madvise/`, `pagecache/`, `zram/`），保障 100% 源码可复现 |
| [`host/kobo/nm/Veradroid-ClaraHD`](../host/kobo/nm/Veradroid-ClaraHD) | NickelMenu 启动菜单入口 |
| [`host/kobo/koplugin/Veradroid-ClaraHD.koplugin/`](../host/kobo/koplugin/Veradroid-ClaraHD.koplugin/) | KOReader 插件启动入口（`_meta.lua`, `main.lua`） |
| [`docs/kobo-clara-hd-port.md`](kobo-clara-hd-port.md) | Clara HD 实机硬件核对、里程碑验证与优化方向记录 |
| [`docs/PROJECT_HANDOFF.md`](PROJECT_HANDOFF.md) | 本文档（全项目交接与续研总纲） |

### 2. 修改文件
| 路径 | 核心改动说明 |
|---|---|
| [`host/kobo/boot/lib/kobo.sh`](../host/kobo/boot/lib/kobo.sh) | 增加 `N249*` 机型自动探测与 `clarahd.conf` 加载；新增 `kobo_wifi_if()` 参数化 Wi-Fi 接口（Clara HD `eth0` / Libra 2 `wlan0`）及 8189fs 驱动兼容 |
| [`host/kobo/boot/lib/kmod.sh`](../host/kobo/boot/lib/kmod.sh) | 支持从 `/sys/class/binder/binder/dev` 读取主次设备号创建 `/dev/binder`（兼容无 `/proc/misc` 注册的 out-of-tree binder） |
| [`host/kobo/boot/lib/network.sh`](../host/kobo/boot/lib/network.sh) | 将硬编码 `wlan0` 替换为 `kobo_wifi_if`；尊重 `WIFI_PS_SUPPORTED` 开关 |
| [`host/kobo/boot/lib/input.sh`](../host/kobo/boot/lib/input.sh) | 按机型配置注入 `TOUCH_SWAP_XY` / `TOUCH_FLIP_X` / `TOUCH_FLIP_Y` 与无实体翻页键处理 |
| [`host/kobo/boot/lib/container.sh`](../host/kobo/boot/lib/container.sh) | 容器启动参数与机型目录/网络接口参数化 |
| [`host/kobo/boot/lib/settings.sh`](../host/kobo/boot/lib/settings.sh) | 机型默认配置（`KFB_ECLIPSE`、`BT_BRIDGE` 等）合并逻辑 |
| [`host/kobo/boot/lib/common.sh`](../host/kobo/boot/lib/common.sh) | 通用路径、机型标识与辅助函数适配 |
| [`host/kobo/boot/lib/cmd.sh`](../host/kobo/boot/lib/cmd.sh) | 命令分发中的机型/Wi-Fi 接口与蓝牙可用性判断 |
| [`host/kobo/boot/lib/framework.sh`](../host/kobo/boot/lib/framework.sh) | Android 框架属性与分辨率/DPI 机型适配 |
| [`host/kobo/boot/lib/memory.sh`](../host/kobo/boot/lib/memory.sh) | 512 MB RAM + zram0 内存管理适配 |
| [`host/kobo/boot/lib/status.sh`](../host/kobo/boot/lib/status.sh) | 状态查询（网卡接口名、机型状态等） |
| [`host/kobo/boot/lib/webadmin.sh`](../host/kobo/boot/lib/webadmin.sh) | Web 管理页 IP 获取使用动态 Wi-Fi 接口名 |
| [`host/kobo/boot/lib/localupdate.sh`](../host/kobo/boot/lib/localupdate.sh) | 离线更新支持 Clara HD 机型标识与包校验 |
| [`host/kobo/boot/veradroid.sh`](../host/kobo/boot/veradroid.sh) | 主启动脚本：集成机型初始化与 Clara HD 首次启动 15–20 分钟提示文案 |
| [`host/kobo/boot/init-sysimg.sh`](../host/kobo/boot/init-sysimg.sh) | 系统镜像初始化脚本的机型路径适配 |
| [`tools/kobo/build-release.sh`](../tools/kobo/build-release.sh) | 新增 `KOBO_MODEL=clarahd` 构建目标，打包 Clara HD 专属 `.ko`、NickelMenu/KOReader 入口并执行隐私审计 |
| [`README.md`](../README.md) | 全面重写为 `Veradroid-ClaraHD (c30w/kinbo)` 说明文档，含一键部署与构建指引 |

---

## 四、项目目录树

### 1. 仓库顶层结构
```text
kinbo/
├── CONTRIBUTING.md
├── LICENSE                          # GPL-3.0-or-later
├── NOTICE
├── README.md                        # 主入口说明（Clara HD & Libra 2）
├── SECURITY.md
├── THIRD_PARTY.md
├── android/                         # Android 侧服务、VeraHome、Framework 补丁等
├── bluetooth/                       # 蓝牙桥接（Clara HD 无蓝牙，BT_BRIDGE=0）
├── cloud/                           # 云端/离线安装器静态脚本
├── diagnostics/                     # 兼容探测、冒烟测试、截图工具
├── display/                         # epd.c 墨水屏渲染与波形桥接
├── docs/                            # 全部架构、优化与移植文档（含 PROJECT_HANDOFF.md）
├── documents/                       # Kindle 侧兼容脚本（继承自上游）
├── fonts/                           # 字体许可声明
├── host/                            # 宿主端脚本与内核模块（核心开发目录在 host/kobo/）
│   ├── k49/                         # Kindle 4.9（上游继承）
│   ├── kobo/                        # ★ Kobo Clara HD / Libra 2 核心宿主代码与 .ko
│   ├── legacy/                      # 旧版架构（上游继承）
│   └── pw6/                         # Kindle PW6（上游继承）
├── input/                           # vinput.c（MT-A/MT-B 触摸坐标映射与手势）
├── kpm/                             # Kindle 包管理（上游继承）
├── kual/                            # KUAL 入口（上游继承）
├── patches/                         # FBInk 补丁
├── tests/                           # 静态检查与回归测试脚本
├── third_party/                     # 第三方组件说明
└── tools/                           # 交叉编译、内核模块源码、发布打包工具
    ├── cross/                       # epd / vinput 交叉编译脚本
    ├── kmod/                        # 内核模块 CRC 工具与 clarahd-src/ 源码
    ├── kobo/                        # ★ build-kobo-bin.sh, build-release.sh 等
    └── ...
```

### 2. 核心生产目录 `host/kobo/`
```text
host/kobo/
├── README.md
├── VERSION                          # 当前版本号 (1.1.0)
├── install.sh
├── boot/
│   ├── action.sh
│   ├── appprofiles.conf
│   ├── ashell.sh
│   ├── init-sysimg.sh               # 首次启动创建/解压 2 GB ext4 系统镜像
│   ├── poems.txt
│   ├── resize.sh
│   ├── stop.sh
│   ├── veradroid.sh                 # 主启动入口脚本
│   ├── veradroid_eink_unavailable_features.xml
│   └── lib/
│       ├── afterboot.sh / appprof.sh / bgnice.sh / bootwatch.sh / bt.sh
│       ├── cmd.sh / common.sh / compile.sh / container.sh / diagboot.sh
│       ├── energy.sh / framework.sh / freeze.sh / input.sh / kmod.sh
│       ├── kobo.sh / localupdate.sh / lock.sh / memory.sh / network.sh
│       ├── progress.sh / saver.sh / settings.sh / sleep.sh / slim.sh
│       ├── splash.sh / status.sh / storage.sh / tz.sh / usb.sh
│       └── watchdog.sh / webadmin.sh
├── kmod/
│   └── 4.1.15-00136-g12655eaaef89/  # ★ Clara HD FW 4.38.23171 实机验证内核模块
│       ├── README.md                # GPL-2.0 归属与 SHA-256 清单
│       ├── SHA256SUMS
│       ├── binder_linux.ko
│       ├── firmware                 # 4.38.23171
│       ├── kobo_madvise.ko
│       ├── kobo_pagecache.ko
│       ├── kobo_zram.ko
│       ├── kobo_zsmalloc.ko
│       └── status                   # device-verified
├── koplugin/
│   ├── Veradroid-ClaraHD.koplugin/  # ★ KOReader Clara HD 入口 (_meta.lua, main.lua)
│   ├── Veradroid-Libra2.koplugin/
│   └── veradroid_libra2_dev.koplugin/
├── models/
│   ├── clarahd.conf                 # ★ Clara HD 实机硬件参数配置
│   └── libra2.conf
├── nm/
│   ├── Veradroid-ClaraHD            # ★ NickelMenu Clara HD 入口
│   ├── Veradroid-Libra2
│   └── veradroid_libra2_dev
└── src/
    └── kobo-sdcard.c
```

### 3. 内核模块可复现源码 `tools/kmod/clarahd-src/`
```text
tools/kmod/clarahd-src/
├── binder/
│   ├── Makefile                     # -DCONFIG_ANDROID_BINDER_IPC_32BIT=1
│   ├── binder.c / binder.h / binder_trace.h / deps.c / vd_uaccess.h
├── madvise/
│   ├── Makefile / kobo_madvise.c
├── pagecache/
│   ├── Makefile / kobo_pagecache.c
└── zram/
    ├── Makefile / kobo_lzo.h / lzo1x_compress.c / lzo1x_decompress_safe.c
    └── lzodefs.h / zcomp.c / zcomp.h / zcomp_lzo.c / zcomp_lzo.h
        zram_drv.c / zram_drv.h / zsmalloc.c
```

---

## 五、生产文件、校验和与构建复现命令

### 1. 已验证内核模块（`host/kobo/kmod/4.1.15-00136-g12655eaaef89/`）
| 文件 | SHA-256 |
|---|---|
| `binder_linux.ko` | `96cc86e5e3f7f7d1a865469d6e0fc9cfc0cefa4787f2a41bfc9b16bf4b489d93` |
| `kobo_madvise.ko` | `7902dd19c93e825fcfd7c366690c829decb1a76c8d13b3d4327de6870bd20269` |
| `kobo_pagecache.ko` | `63fb68d35c624aa0eae3019126b0e07b281a7c357ac00f95dc86e646023ce851` |
| `kobo_zram.ko` | `cd30a5e520cfe380df4f05fda389b055e0089db25bdc1bc9fc3c69ba84e59056` |
| `kobo_zsmalloc.ko` | `2781e982e441649316187dc952c57620a100da375a72efdd8af00c2698c70099` |

### 2. 已发布 GitHub Release（`v1.1.0-clarahd`）
- 页面：`https://github.com/c30w/kinbo/releases/tag/v1.1.0-clarahd`
- 完整安装包：`Veradroid-ClaraHD-v1.1.0-full.zip`（139.53 MB，SHA-256：`f2881ef86dc99fb7693ef4407a461e808c88e37a3e9cec1657623df0d2443d29`）
- 校验清单：`SHA256SUMS.txt`

### 3. 本地构建 Clara HD 完整包与增量升级包
```sh
# 1) 交叉编译 ARMv7 静态二进制（或直接复用 Veradroid-Libra2 v1.1.0 同架构 bin/）
ZIG=/path/to/zig FBINK_DIR=/path/to/fbink E2FSPROGS_TAR=/path/to/e2fsprogs-1.47.1.tar.xz \
  sh tools/kobo/build-kobo-bin.sh build/kobo-bin

# 2) 构建 Clara HD 完整包（~139 MB）与增量升级包（~4.7 MB）
KOBO_MODEL=clarahd \
BIN_DIR=build/kobo-bin \
LEGACY_DIR=/path/to/veradroid-legacy-or-libra2-bundle \
  sh tools/kobo/build-release.sh dist
```

### 4. 重编 Clara HD 内核模块（如需适配新固件内核）
1. 下载对应 Kobo GPL 内核源码 `kobolabs/Kobo-Reader/hw/imx6sll-clara/kernel.tar.bz2`。
2. 从实机采集 `/proc/config.gz`、`/proc/kallsyms` 与启动分区镜像，用 `tools/kmod/` 下的 `kimage.py` / `kimgsyms.py` / `kcrc.py` 提取导出符号 CRC 并生成 `Module.symvers`。
3. 使用 **软浮点工具链** `arm-linux-gnueabi-`（非 `gnueabihf`）执行 `make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- modules_prepare`（GCC ≥ 10 需修 `scripts/dtc/dtc-lexer.lex.c*` 的 `extern YYLTYPE yylloc;`）。
4. 对 `tools/kmod/clarahd-src/{binder,madvise,pagecache,zram}` 分别执行 `make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- -C <KSRC> M=$PWD modules` 并 `arm-linux-gnueabi-strip --strip-unneeded *.ko`。

---

## 六、踩坑备忘与下一步开发 Roadmap

### Windows PowerShell 5.1 实操避坑（用户主机为 Windows）
1. **下载文件用 `curl.exe -fL`**：PowerShell 5.1 默认 TLS 1.0，调用 `Invoke-WebRequest` 访问 GitHub 会报 `基础连接已经关闭`。
2. **合并目录到 Kobo U 盘用 `robocopy <src> <dst> /E`**：PowerShell `Copy-Item -Recurse` 在目标目录已存在时会错误嵌套一层子目录（例如 `.adds\koreader\koreader`）；`robocopy` 退出码 `< 8` 即表示成功。
3. **PowerShell 函数参数切勿命名为 `$Args`**：会与内置自动变量 `$args` 冲突导致 `git` 等命令参数丢失。
4. **Windows 提交 Git 时注意保留可执行权限**：NTFS 检出/压缩包解压可能将 `100755` 降为 `100644`，Linux 侧更新或打包前应确保 `host/kobo/boot/*.sh`、`tools/**/*.sh`、`tests/*.sh` 保持 `+x`。

### 后续优先优化清单（Roadmap）
1. **实机日常反馈收集与回归**：验证 `.adds/Veradroid-ClaraHD/apps/` 自动装包结果、多看阅读X / 微信读书实际阅读流畅度、触摸边缘精度、前光/色温滑动手势。
2. **`8189fs` (`eth0`) Wi-Fi 省电与休眠重连优化**：
   - 验证 `kobo_wifi_set 0/1` 在 `mem` 休眠前后能否干净卸载/重载 `8189fs` + `sdio_wifi_pwr`。
   - 评估是否针对 `8189fs`（默认 `FW LPS mode = 2`）在 `network.sh` 中做定制省电控制，取代当前保守的 `WIFI_PS_SUPPORTED=0`。
3. **`mem` 深度休眠功耗实测**：长时间统计待机掉电率（%/小时），确认 `Power` / `Hall` 中断与 `rtc_ricoh619` / `snvs-rtc-lp` 唤醒过滤在 Clara HD 上的表现。
4. **首次初始化速度与体验优化**：针对原厂 8 GB microSD 随机写慢导致首启约 18 分钟的问题，增加初始化阶段细粒度进度刷新，并评估更优 `mke2fs` 参数 / 稀疏预分配方案。
5. **6 寸 1072×1448 交互细调**：按真实阅读体验微调 `TOUCH_EDGE_PX`、边缘前光/色温步进及 `KFB_*` EPDC 刷新参数。

---

## 七、新项目 / 新对话无缝接续 Checklist

在本地或新的 AI 会话中接手本仓库时，按以下 4 步即可直接开干：
1. `git clone https://github.com/c30w/kinbo.git && cd kinbo`（当前主分支 `main` 已包含全部已验证代码、`.ko` 二进制、`.ko` 源码及文档）。
2. 先通读 [`README.md`](../README.md)、[`docs/kobo-clara-hd-port.md`](kobo-clara-hd-port.md) 与本文档 [`docs/PROJECT_HANDOFF.md`](PROJECT_HANDOFF.md)。
3. 改动任何 `host/kobo/boot/` 脚本后，先运行 `sh -n host/kobo/boot/*.sh host/kobo/boot/lib/*.sh` 做语法校验；发布包通过 `KOBO_MODEL=clarahd sh tools/kobo/build-release.sh dist` 生成。
4. **隐私与合规红线（提交前必查）**：严禁将任何设备序列号、个人 Windows/Linux 用户名与绝对路径、局域网 IP、Wi-Fi 密码、原始分区 `.img`、第三方闭源 `.apk` 或实机运行日志提交到仓库。
