# Pixel 7 (`panther`, Tensor G2 / `gs201`)

Experimental PixOS (XNU + iOS 16.7.16) bringup for Google Pixel 7 (`panther`), based on `cheetah` (`gs201`).

## Status (observed on hardware)
- **Working:**
  - Boots XNU + iOS 16.7.16 (`userdata`) to the SpringBoard home screen
  - Display `1080x2400` (`samsung,s6e3fc3-p10`) in 1:1 mode (`sweetfb_scale=0`, `sweetfb_alpha=0`)
  - Volume keys (`/sweet-keys`) and Power key (`/sweet-pwrkey` via ACPM)
  - **FocalTech FT3658 SPI touchscreen** (`0451-panther-touch-focaltech.patch`): enables `LDO25M` (`0x44`, 1.8V) and `LDO26M` (`0x45`, 3.3V) via ACPM `FUNC_UPDATE` (ABL leaves both disabled on `panther`), reads Chip ID `0x5652`, polls touch reports over SPI0 (`0x10D10000`)
  - USB CDC-ACM serial log gadget (`/dev/ttyACM0`)
- **Not working / not included yet:**
  - Userland GPU acceleration (`libsweetgl.dylib` for Mali-G710 CSF is not in public `pixelios-userland`, so UI renders on CPU)
  - Wi-Fi / Bluetooth (`--no-wifi` by default)
  - Camera, AOC sensors, audio

## Quick build
1. Build `userdata` root image using [`pixelios-userland`](https://github.com/yyopahss-png/pixelios-userland/tree/arch-fsck-fix) (`tools/build-ios-root-rootless.sh`).
2. Extract `d22ap.adt` into `research/ipsw-x/d22ap.adt` and vendor firmware into `device/google/panther/hardware/firmware/`.
3. Build boot image:
   ```bash
   tools/panther-standard-image --out ~/pixelios-artifacts/out/panther-std --no-wifi
   ```
4. Boot without flashing `boot`:
   ```bash
   fastboot boot ~/pixelios-artifacts/out/panther-std/shim-boot-avb.img
   ```
