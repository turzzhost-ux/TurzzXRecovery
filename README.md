# OrangeFox device tree — Infinix NOTE 40 (Infinix X6853)

Based on [opek098/android_device_X6853](https://github.com/opek098/android_device_X6853)
(`android-12.1`), adapted to the stock firmware on this device:
`X6853-15.1.2.129SP01(OP001PF001AZ)`, Android 15 / `AP3A.240905.015.A2`,
MT6789, kernel `5.10.226-android12-9-00047-g4968e29b7f92-ab12786767`.

## Changes from the base tree (all measured on this device)

| Item | Base | Adapted |
|---|---|---|
| Kernel modules (220 `.ko`) | kernel `5.10.237` | **stock `5.10.226` modules from this phone's `vendor_boot_a`** |
| `prebuilt/dtb.img` | 223121 B | identical (verified SHA-256 `d03bc28f…`) |
| `modules.load.recovery` | 3425 B | identical (verified SHA-256 `8c67d24b…`) |
| `mcRegistry` + `init.tee.rc` | 30 files, 25 missing `-r` paths | 32 genuine files, `init.tee.rc` references only the 10 `.drbin` present |
| `vendor/bin/hw`, `vendor/lib64`, `vendor/firmware` | base blobs | genuine blobs from this phone's `/vendor` |
| `super` | `9126805504` (TODO) + `main` | **`10175676416`**, groups `main_a`/`main_b` (`10173579264` each), 14 logical partitions × A/B |
| Partition sizes | missing `init_boot`/`dtbo`/`vbmeta`/`metadata` | added from `blockdev --getsize64` |
| Brightness | `TW_MAX_BRIGHTNESS=4095` | **511** (measured `max_brightness`), default 100 |
| Screen height | `OF_SCREEN_H=2400` | **2436** (`wm size 1080x2436`) |
| OrangeFox flags | `FOX_USE_SPECIFIC_MAGISK_ZIP=~/Magisk/v28.1.zip`, `OF_WIPE_METADATA_AFTER_DATAFORMAT=1`, `OF_BIND_MOUNT_SDCARD_ON_FORMAT=1` | removed (nonexistent local file / experimental flags that can break decryption or MTP) |
| Lunch combo | `add_lunch_combo twrp_X6853-eng` | `twrp_X6853-ap2a-eng` for OrangeFox 14.1 |

## Building with GitHub Actions

Workflow: `.github/workflows/OrangeFox.yml` (from
[opek098/Action-OrangeFox-Builder-2026](https://github.com/opek098/Action-OrangeFox-Builder-2026))
with defaults: `MANIFEST_BRANCH=14.1`, `JAVA_VERSION=17`,
`LUNCH_PREFIX=twrp`, `LUNCH_VARIANT=ap2a-eng`, `BUILD_TARGET=vendorbootimage`,
`EXTRA_TREES=""` (self-contained tree).

Enable **Read and write permissions** in Settings -> Actions -> General to publish Releases.

## Building locally

```sh
source build/envsetup.sh
lunch twrp_X6853-ap2a-eng
mka adbd vendorbootimage
```

## Flashing

This device has no `recovery` partition; recovery lives in `vendor_boot`.
Back up `vendor_boot_a` and `vendor_boot_b` first and confirm the bootloader is
unlocked before flashing.

```sh
fastboot flash vendor_boot vendor_boot.img
fastboot reboot recovery
```
