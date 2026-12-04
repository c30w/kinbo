# Kernel Modules for Kobo Clara HD (N249) — `4.1.15-00136-g12655eaaef89`

- **Target Device**: Kobo Clara HD (`N249`, `nova`, Device ID `376`)
- **Firmware**: `4.38.23171`
- **Kernel Release (`uname -r`)**: `4.1.15-00136-g12655eaaef89` (`SMP PREEMPT`, ARMv7 `p2v8`, `CONFIG_MODVERSIONS=y`)
- **Status**: `device-verified` (all 5 modules passed `insmod`, `/dev/binder`, `/dev/kobo_madvise`, `/sys/block/zram0` verified, and full Android 7.1.1 boot verified on hardware)

## Source & License Attribution (GPL-2.0)

These `.ko` files are Linux kernel modules distributed under the **GNU General Public License v2.0 (GPL-2.0)** (`LICENSE` in Linux kernel tree):

- **Vendor Kernel Source & Headers**: Rakuten Kobo public GPL source [`kobolabs/Kobo-Reader/tree/master/hw/imx6sll-clara`](https://github.com/kobolabs/Kobo-Reader/tree/master/hw/imx6sll-clara) (`kernel.tar.bz2`, matched against runtime `/proc/config.gz`, `/proc/kallsyms`, and 6,666 exported kernel symbol CRCs including `module_layout = 0xb005e3c1`).
- **`binder_linux.ko`**: Out-of-tree 32-bit protocol 7 binder module derived from [`scokyfei/Koboweread`](https://github.com/scokyfei/Koboweread) (`upstream/codex-kobo-android/module-prototype/binder/`), compiled with `-DCONFIG_ANDROID_BINDER_IPC_32BIT=1` and [`xyc0677/veradroid`](https://github.com/xyc0677/veradroid) `vd_uaccess.h`.
- **`kobo_madvise.ko`**: Derived from [`scokyfei/Koboweread`](https://github.com/scokyfei/Koboweread) (`upstream/codex-kobo-android/module-prototype/vm-helper/kobo_madvise.c`) to compensate for `# CONFIG_ADVISE_SYSCALLS is not set`.
- **`kobo_pagecache.ko`**: Derived from [`scokyfei/Koboweread`](https://github.com/scokyfei/Koboweread) (`src/kmod/pagecache/kobo_pagecache.c`).
- **`kobo_zsmalloc.ko` & `kobo_zram.ko`**: Built from the Kobo Clara HD 4.1.15 kernel tree (`mm/zsmalloc.c`, `drivers/block/zram/`, and LZO helpers renamed `kobo_lzo1x_*` to avoid symbol collision with built-in LZO), matching [`scokyfei/Koboweread`](https://github.com/scokyfei/Koboweread) (`src/kmod/zram/`).

## SHA-256 Checksums (`SHA256SUMS`)

```text
96cc86e5e3f7f7d1a865469d6e0fc9cfc0cefa4787f2a41bfc9b16bf4b489d93  binder_linux.ko
7902dd19c93e825fcfd7c366690c829decb1a76c8d13b3d4327de6870bd20269  kobo_madvise.ko
63fb68d35c624aa0eae3019126b0e07b281a7c357ac00f95dc86e646023ce851  kobo_pagecache.ko
cd30a5e520cfe380df4f05fda389b055e0089db25bdc1bc9fc3c69ba84e59056  kobo_zram.ko
2781e982e441649316187dc952c57620a100da375a72efdd8af00c2698c70099  kobo_zsmalloc.ko
```
