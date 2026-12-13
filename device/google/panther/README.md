# Pixel 7 (`panther`, Tensor G2 / `gs201`)

Experimental PixOS (XNU + iOS 16.7.16) bringup for Google Pixel 7 (`panther`), based on `cheetah` (`gs201`).

## Status (observed on hardware)

### Working
- Boots XNU + iOS 16.7.16 (`userdata`) to the SpringBoard home screen
- Display `1080x2400` (`samsung,s6e3fc3-p10`) in 1:1 mode (`sweetfb_scale=0`, `sweetfb_alpha=0`)
- Volume keys (`/sweet-keys`) and Power key (`/sweet-pwrkey` via ACPM)
- **FocalTech FT3658 SPI touchscreen** ([`0451-panther-touch-focaltech.patch`](../../xnu/patches/0451-panther-touch-focaltech.patch)): enables `LDO25M` (`0x44`, 1.8V) and `LDO26M` (`0x45`, 3.3V) via ACPM `FUNC_UPDATE` (ABL leaves both disabled on `panther`), reads Chip ID `0x5652`, polls touch reports over SPI0 (`0x10D10000`)
- USB CDC-ACM serial log gadget (`/dev/ttyACM0`)

### Not working / not included yet
- Userland GPU acceleration (`libsweetgl.dylib` for Mali-G710 CSF is not in public `pixelios-userland`, so UI renders on CPU)
- Wi-Fi / Bluetooth (`--no-wifi` by default)
- Camera, AOC sensors, audio

---

## 1. Host Prerequisites

### Arch / CachyOS
```bash
sudo pacman -S --needed \
  aarch64-linux-gnu-gcc aarch64-linux-gnu-binutils android-tools \
  git curl wget xz tar gzip cpio rsync perl python python-lz4 \
  m4 autoconf automake gawk flex bison patch make clang lld \
  cmake fuse3 qemu-system-aarch64 fakeroot unzip
```
- Install **`hfsprogs`** from AUR (provides `mkfs.hfsplus` and `fsck.hfsplus`), e.g.:
  ```bash
  yay -S hfsprogs
  ```
- Install **`ipsw`** (Blacktop's `ipsw` CLI, used to unpack `DeviceTree.d22ap.im4p`) into `~/.local/bin/ipsw`.

### Debian / Ubuntu
```bash
sudo apt update && sudo apt install -y \
  gcc-aarch64-linux-gnu binutils-aarch64-linux-gnu adb fastboot \
  git curl xz-utils tar gzip cpio rsync perl python3 python3-lz4 \
  m4 autoconf automake gawk flex bison patch make clang lld \
  cmake libfuse3-dev zlib1g-dev libbz2-dev qemu-system-arm \
  fakeroot unzip hfsprogs
```

### Fetch AOSP boot tools (`mkbootimg`, `avbtool`)
Inside `pixelios-kernel`:
```bash
tools/fetch-android-tools.sh
```
This downloads pinned `mkbootimg.py` and `avbtool.py` into `tools/third_party/`.

---

## 2. Extract IPSW Files and `d22ap.adt`

Download the official Apple **iOS 16.7.16** restore image (`.ipsw`) for **iPhone X** (`iPhone10,3` or `iPhone10,6`, board `D22AP` / `D221AP`).

Unpack the three APFS `.dmg` volumes and the D22AP device tree into `~/pixelios-artifacts/ipsw-16.7.16/`:
```bash
mkdir -p ~/pixelios-artifacts/ipsw-16.7.16 research/ipsw-x
unzip -j /path/to/iPhone_X_16.7.16_*.ipsw \
  087-86698-044.dmg 087-86593-047.dmg 087-86715-047.dmg \
  -d ~/pixelios-artifacts/ipsw-16.7.16/

unzip /path/to/iPhone_X_16.7.16_*.ipsw \
  Firmware/all_flash/DeviceTree.d22ap.im4p \
  -d ~/pixelios-artifacts/ipsw-16.7.16/

ipsw img4 im4p extract \
  ~/pixelios-artifacts/ipsw-16.7.16/Firmware/all_flash/DeviceTree.d22ap.im4p \
  -o research/ipsw-x/d22ap.adt
```

---

## 3. Build `apfs-fuse`

`build-ios-root-rootless.sh` automatically looks for `~/pixelios-artifacts/apfs-src/build/apfs-fuse`:
```bash
git clone --recursive https://github.com/sgan81/apfs-fuse ~/pixelios-artifacts/apfs-src
cmake -S ~/pixelios-artifacts/apfs-src -B ~/pixelios-artifacts/apfs-src/build
cmake --build ~/pixelios-artifacts/apfs-src/build -j"$(nproc)"
```

---

## 4. Build the iOS `userdata` Root Image

Clone the `arch-fsck-fix` branch of `pixelios-userland` (includes the `fsck.hfsplus` fallback for `hfsprogs 540.1-Linux`) and build the 16 GiB HFS+ image without `sudo`:
```bash
git clone -b arch-fsck-fix https://github.com/yyopahss-png/pixelios-userland
cd pixelios-userland
tools/build-ios-root-rootless.sh \
  ~/pixelios-artifacts/ipsw-16.7.16 \
  ~/pixelios-artifacts/out/panther-userdata.img
```
Output: `~/pixelios-artifacts/out/panther-userdata.img` and `.sha256`.

---

## 5. Extract Vendor Firmware from Pixel 7

`device/google/panther/hardware/firmware/` is gitignored; pull the blobs from your own Pixel 7 running stock Android (or extract them from `/vendor/firmware/` in Google's factory image `vendor.img`):

- **Required even with `--no-wifi`:**
  - `device/google/panther/hardware/firmware/mali_csffw-legacy-r56p0.bin` (Mali-G710 CSF firmware)
- **Required only if building WITHOUT `--no-wifi`:**
  - `device/google/panther/hardware/firmware/fw_bcmdhd.bin` (and matching `bcmdhd.cal` / `bcmdhd_clm.blob`, plus `.env` Wi-Fi credentials)

Example using `adb` while Android is booted (run from inside `pixelios-kernel`, or extract from `vendor.img`):
```bash
cd /path/to/pixelios-kernel
mkdir -p device/google/panther/hardware/firmware
adb pull /vendor/firmware/mali_csffw-legacy-r56p0.bin device/google/panther/hardware/firmware/
# Optional (for Wi-Fi builds, packed via tools/pack_wlanfw.py):
adb pull /vendor/firmware/fw_bcmdhd.bin device/google/panther/hardware/firmware/
adb pull /vendor/firmware/bcmdhd.cal device/google/panther/hardware/firmware/
adb pull /vendor/firmware/bcmdhd_clm.blob device/google/panther/hardware/firmware/
```

---

## 6. Build XNU and the Boot Image

**No separate manual XNU build step is needed.** `tools/panther-standard-image` automatically invokes `tools/xnu-local-build --label panther`, which fetches `xnu-8796.141.3`, sets up the local Mach-O cross-toolchain (`clang` + `cctools` + `MacOSX14.0.sdk`) under `~/pixelios-artifacts/localbuild/`, applies `xnu/patches/*`, compiles XNU, packs `panther.adt` + GPU firmware + shim, and outputs `shim-boot-avb.img`.

```bash
cd pixelios-kernel
tools/panther-standard-image --out ~/pixelios-artifacts/out/panther-std --no-wifi
```
> **Note for 16 GiB RAM systems:** `tools/heavy-job` requires 12 GiB free memory by default (`4 GiB build + 8 GiB reserve`). If the build waits on the memory gate, run with:
> ```bash
> HEAVY_JOB_RESERVE_GB=4 tools/panther-standard-image --out ~/pixelios-artifacts/out/panther-std --no-wifi
> ```

---

## 7. Flash, Boot, and Debug

1. Unlock the bootloader (wipes the phone; use a spare device) and enter `fastboot` (`Power + Vol Down`). Verify the device:
   ```bash
   fastboot getvar product   # must print: panther
   ```
2. Flash `userdata` (erases Android userdata!) and temporarily boot the PixOS image (`boot` partition on UFS is untouched):
   ```bash
   fastboot flash userdata ~/pixelios-artifacts/out/panther-userdata.img
   fastboot boot ~/pixelios-artifacts/out/panther-std/shim-boot-avb.img
   ```
   The very first boot creates iOS containers/caches and takes ~1–2 minutes; later boots are faster.

### Capturing the USB Serial Log (if stuck on the Google logo)
Run `usb-log.py` in a separate terminal **before** (or right after) `fastboot boot`:
```bash
sudo python3 tools/usb-log.py capture --out /tmp/panther-boot.log
```
(Requires `root` or membership in the `uucp`/`dialout` group to read `/dev/ttyACM0`.)

### Returning to Android / GrapheneOS
Because `fastboot boot` only boots PixOS in RAM, the Android kernel/bootloader on `boot` is untouched. To return to Android:
1. Hold **Power + Vol Down** until the phone enters `fastboot`.
2. Reformat `userdata` back from HFS+ to Android's filesystem (or run Google's factory `flash-all.sh`):
   ```bash
   fastboot -w
   fastboot reboot
   ```
