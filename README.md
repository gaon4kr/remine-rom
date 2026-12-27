# Project REMINE — ROM device images

CI builds the **device-specific halves** of LineageOS 24.0 (Android 17) for
Xiaomi Redmi 6 (cereus, MT6762V/CB running the unified MT6765 kernel family):

- `vendor.img` — erofs, full vendor (blobs + HALs built from the device tree)
- `boot.img` — remine 4.19 kernel (`remine-kernel@remine-s`) + Lineage-24 ramdisk
- `vbmeta.img` — AVB with hashtree disabled (`--set_hashtree_disabled_flag --flags 2`)

The **system half is not built here**: use the eyzner LineageOS 24 GSI (EROFS):
<https://github.com/eyzner/LineageOS-GSI/releases/tag/lineage-24.0-20261210>
`lineage-24.0-20261210-UNOFFICIAL-EROFS-arm64_buNE.img.xz`
sha256 `e8a6ae4c9bb5b6134a1ca24c0ee87c2f8880fa06df1d3e215c03cf29ca5ac003`

## Why this set is coherent

- system (17) newer-or-equal than vendor (17): Treble direction satisfied.
- vendor HALs and kernel both 4.19-generation: interface match.
- kernel modules built by the same kernel build: CRC match.
- Earlier hybrids (0.6 Android-10 userspace under a 4.19 kernel) failed because
  the HALs talk to 4.9-era kernel interfaces; that mix is unsupported.

## Flash order (after resizing system to >= 5 GB; resize formats userdata)

1. system: TWRP Install Image -> the extracted eyzner EROFS `system.img`
2. vendor: edify zip wrapping `vendor.img` (dd to by-name/vendor)
3. boot: edify zip wrapping `boot.img` (dd to by-name/boot)
4. vbmeta: edify zip wrapping `vbmeta.img` (dd to by-name/vbmeta)
5. Reboot; first boot installs the setup wizard (MediaTek IMS option).

## Rollback

TWRP -> the ALPS 0.6 zip (restores boot + vendor), then reflash the previous
GSI into system (a smaller image fits the enlarged partition). Recovery and
bootloader are never written by any of these steps.

## Sources

- Device tree / kernel / blobs: `7829hw/android_device_xiaomi_cereus`,
  `7829hw/android_kernel_xiaomi_mt6765`, `7829hw/proprietary_vendor_xiaomi_cereus`
  (lineage-24.0); kernel and vendor overridden by the remine forks.
- System GSI: `eyzner/LineageOS-GSI` (LineageOS 24.0, TrebleDroid/RestlessOS patches).
- Resize procedure: `gaon4kr/remine-docs` docs/08 (gsi setup).
