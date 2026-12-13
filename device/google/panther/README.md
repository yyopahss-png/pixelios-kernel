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

## 1. Host Prerequisites & Clone

### Arch / CachyOS
```bash
sudo pacman -S --needed \
  aarch64-linux-gnu-gcc aarch64-linux-gnu-binutils android-tools \
  git curl wget xz tar gzip cpio rsync perl python python-lz4 \
  m4 autoconf automake gawk flex bison patch make gcc clang lld \
  cmake fuse3 bzip2 zlib kmod dpkg qemu-system-aarch64 fakeroot unzip
```
- Install **`hfsprogs`** from AUR (`mkfs.hfsplus` / `fsck.hfsplus`):
  ```bash
  yay -S hfsprogs
  ```
- Install **`ipsw`** from [blacktop/ipsw releases](https://github.com/blacktop/ipsw/releases) (needed to extract `DeviceTree.d22ap.im4p`), e.g. into `~/.local/bin/ipsw`.

### Debian / Ubuntu
```bash
sudo apt update && sudo apt install -y \
  gcc-aarch64-linux-gnu binutils-aarch64-linux-gnu adb fastboot \
  git curl xz-utils tar gzip cpio rsync perl python3 python3-lz4 \
  m4 autoconf automake gawk flex bison patch make g++ clang lld \
  cmake libfuse3-dev zlib1g-dev libbz2-dev kmod dpkg qemu-system-arm \
  fakeroot unzip hfsprogs
```

### Clone repositories and fetch AOSP boot tools
```bash
mkdir -p ~/pixos-panther && cd ~/pixos-panther
git clone https://github.com/yyopahss-png/pixelios-kernel
git clone https://github.com/yyopahss-png/pixelios-userland

cd ~/pixos-panther/pixelios-kernel
tools/fetch-android-tools.sh
```
`tools/fetch-android-tools.sh` downloads pinned `mkbootimg.py` and `avbtool.py` into `tools/third_party/`.

---

## 2. Extract IPSW Files and `d22ap.adt`

Download the official Apple **iOS 16.7.16** restore image (`.ipsw`) for **iPhone X** (`iPhone10,3` or `iPhone10,6`, board `D22AP` / `D221AP`).

Unpack the three APFS `.dmg` volumes and the D22AP device tree from inside `~/pixos-panther/pixelios-kernel`:
```bash
cd ~/pixos-panther/pixelios-kernel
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

`build-ios-root-rootless.sh` automatically checks `~/pixelios-artifacts/apfs-src/build/apfs-fuse`:
```bash
git clone --recursive https://github.com/sgan81/apfs-fuse ~/pixelios-artifacts/apfs-src
cmake -S ~/pixelios-artifacts/apfs-src -B ~/pixelios-artifacts/apfs-src/build
cmake --build ~/pixelios-artifacts/apfs-src/build -j"$(nproc)"
```

---

## 4. Build the iOS `userdata` Root Image

Use `~/pixos-panther/pixelios-userland` (branch `arch-fsck-fix`, which includes the `fsck.hfsplus` fallback for `hfsprogs 540.1-Linux`) to build the 16 GiB HFS+ image without `sudo`:
```bash
cd ~/pixos-panther/pixelios-userland
mkdir -p ~/pixelios-artifacts/out
tools/build-ios-root-rootless.sh \
  ~/pixelios-artifacts/ipsw-16.7.16 \
  ~/pixelios-artifacts/out/panther-userdata.img
```
Output: `~/pixelios-artifacts/out/panther-userdata.img` and `panther-userdata.img.sha256`.

---

## 5. Extract Vendor Firmware from Pixel 7

`device/google/panther/hardware/firmware/` is gitignored. Pull the firmware from your Pixel 7 running stock Android (with root/debug access), or extract it from `/vendor/firmware/` inside `vendor.img` from Google's official Pixel 7 (`panther`) factory image:

- **Required even with `--no-wifi`:**
  - `device/google/panther/hardware/firmware/mali_csffw-legacy-r56p0.bin` (Mali-G710 CSF firmware)
- **Required only if building WITH Wi-Fi (without `--no-wifi`):**
  - `fw_bcmdhd.bin`, `bcmdhd.cal`, `bcmdhd_clm.blob` in `device/google/panther/hardware/firmware/` (`tools/panther-standard-image` strips `#` comments from `bcmdhd.cal` and packs the `WLANFWB1` container automatically via `tools/pack_wlanfw.py`).
  - `.env` in `pixelios-kernel/` (`cp env.example .env` and fill `PIXOS_WIFI_SSID`, `PIXOS_WIFI_PSK`, `PIXOS_WIFI_SECURITY`).

```bash
cd ~/pixos-panther/pixelios-kernel
mkdir -p device/google/panther/hardware/firmware
adb pull /vendor/firmware/mali_csffw-legacy-r56p0.bin device/google/panther/hardware/firmware/
# Optional (for Wi-Fi builds):
adb pull /vendor/firmware/fw_bcmdhd.bin device/google/panther/hardware/firmware/
adb pull /vendor/firmware/bcmdhd.cal device/google/panther/hardware/firmware/
adb pull /vendor/firmware/bcmdhd_clm.blob device/google/panther/hardware/firmware/
```

---

## 6. Build XNU and the Boot Image

**No separate manual XNU build step is needed.** `tools/panther-standard-image` automatically runs `tools/xnu-local-build --label panther`, which fetches `xnu-8796.141.3`, sets up the local Mach-O cross-toolchain (`clang` + `cctools` + `MacOSX14.0.sdk`) under `~/pixelios-artifacts/localbuild/`, applies `xnu/patches/*`, compiles XNU, packs `panther.adt` + GPU firmware + shim, and outputs `shim-boot-avb.img`.

```bash
cd ~/pixos-panther/pixelios-kernel
tools/panther-standard-image --out ~/pixelios-artifacts/out/panther-std --no-wifi
# Or include Wi-Fi (after configuring .env and pulling the 3 Wi-Fi firmware files above):
# tools/panther-standard-image --out ~/pixelios-artifacts/out/panther-std
# Pass --no-usb to drop the USB CDC-ACM gadget from the shim (default gadget build also boots cleanly without a PC).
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
   The very first boot creates iOS containers/caches (~1–2 minutes); later boots are faster.
   > **Important:** on every reboot, hold **Vol Down** immediately so the phone enters `fastboot` instead of booting Android / Recovery (Android Recovery can corrupt or wipe the HFS+ `userdata` partition).

### Capturing the USB Serial Log (if stuck on the Google logo)
Run `usb-log.py` in a separate terminal **before** (or right after) `fastboot boot`:
```bash
sudo python3 ~/pixos-panther/pixelios-kernel/tools/usb-log.py capture --out /tmp/panther-boot.log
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
