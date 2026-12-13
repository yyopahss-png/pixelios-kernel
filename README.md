# PixOS for Google Pixel 7 (`panther`, Tensor G2 / `gs201`)

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Experimental port of Apple's **XNU** kernel and **iOS 16.7.16** userland to the **Google Pixel 7 (`panther`)**, forked from [PixOS-Project/pixelios-kernel](https://github.com/PixOS-Project/pixelios-kernel) (Pixel 6a / Pixel 7 Pro).

> **AI-driven / experimental research port.** Use a spare unlocked device. Everything up to flashing `userdata` runs via temporary `fastboot boot` without modifying `boot`.

## Status (observed on hardware)
- **Working:**
  - Boots XNU + iOS 16.7.16 (`userdata`) to the SpringBoard home screen
  - Display `1080x2400` (`samsung,s6e3fc3-p10`) in 1:1 mode (`sweetfb_scale=0`, `sweetfb_alpha=0`)
  - Volume keys (`/sweet-keys`) and Power key (`/sweet-pwrkey` via ACPM)
  - **FocalTech FT3658 SPI touchscreen** ([`0451-panther-touch-focaltech.patch`](xnu/patches/0451-panther-touch-focaltech.patch)): enables `LDO25M` (`0x44`, 1.8V) and `LDO26M` (`0x45`, 3.3V) via ACPM `FUNC_UPDATE` (ABL leaves both disabled on `panther`), reads Chip ID `0x5652`, polls touch reports over SPI0 (`0x10D10000`)
  - USB CDC-ACM serial log gadget (`/dev/ttyACM0`)
- **Not working / not included yet:**
  - Userland GPU acceleration (`libsweetgl.dylib` for Mali-G710 CSF is not in public `pixelios-userland`, so UI renders on CPU)
  - Wi-Fi / Bluetooth (`--no-wifi` by default)
  - Camera, AOC sensors, audio

## Quick start
1. Build the iOS 16.7.16 `userdata` image using [yyopahss-png/pixelios-userland (`arch-fsck-fix`)](https://github.com/yyopahss-png/pixelios-userland/tree/arch-fsck-fix):
   ```bash
   tools/build-ios-root-rootless.sh /path/to/ipsw-16.7.16 ~/pixelios-artifacts/out/panther-userdata.img
   ```
2. Place `d22ap.adt` in `research/ipsw-x/d22ap.adt` and vendor firmware in `device/google/panther/hardware/firmware/`.
3. Build the boot image:
   ```bash
   tools/panther-standard-image --out ~/pixelios-artifacts/out/panther-std --no-wifi
   ```
4. Flash `userdata` (erases Android userdata!) and boot:
   ```bash
   fastboot flash userdata ~/pixelios-artifacts/out/panther-userdata.img
   fastboot boot ~/pixelios-artifacts/out/panther-std/shim-boot-avb.img
   ```

More details: [`device/google/panther/README.md`](device/google/panther/README.md).

## Credits & License
Based on [PixOS-Project/pixelios-kernel](https://github.com/PixOS-Project/pixelios-kernel) and [ios-sweet](https://github.com/dipa-studio/ios-sweet). Own code is [MIT](LICENSE); XNU patches in `xnu/patches/` are under Apple's APSL 2.0 ([`xnu/patches/NOTICE.md`](xnu/patches/NOTICE.md)).
