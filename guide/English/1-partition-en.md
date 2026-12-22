<img align="right" src="https://raw.githubusercontent.com/SILENT-KERNEL404/Port-Windows-11-Xiaomi-Pad-6/main/pipa.png" width="425" alt="Windows 11 Running On A Xiaomi Pad 6">

# Step 1: Partitioning the Xiaomi Pad 6 (`pipa`)

> [!WARNING]
> Editing GPT partitions wipes Android userdata! Back up all personal data and read [Important Information](important.md) before proceeding.

## Prerequisites
- Unlocked bootloader
- Windows 10/11 PC
- **Android Platform Tools** (`adb` & `fastboot`):
  ```powershell
  winget install Google.PlatformTools
  ```
- Modded TWRP / OrangeFox recovery image for `pipa` supporting UFS Mass Storage (`msc`) and `parted`/`sgdisk`.

## 1. Boot into Recovery
Connect your tablet in Fastboot mode (`Volume Down + Power`, or `adb reboot bootloader`) and boot your recovery image temporarily:
```cmd
fastboot boot path\to\recovery.img
```

## 2. Inspect & Resize the GPT Table (`sda`)
> [!IMPORTANT]
> **Always inspect your exact `userdata` partition number first!** Never assume it matches another Xiaomi device like `nabu`.

Check current partitions on UFS LUN0 (`/dev/block/sda`):
```cmd
adb shell umount /dev/block/by-name/userdata
adb shell umount /sdcard
adb shell parted -s /dev/block/sda unit s print
```
Confirm the **last** partition on `/dev/block/sda` is `userdata`, note its:
- Partition number (call it `<UD_NUM>`)
- Exact start sector/bytes (or GB boundary using `unit GB print`)

Expand the GPT entry limit so Windows partitions fit cleanly:
```cmd
adb shell sgdisk --resize-table 64 /dev/block/sda
```

## 3. Recreate `userdata`, `esp`, and `win`
Open interactive `parted` using sector/GB boundaries:
```cmd
adb shell parted /dev/block/sda
```
Inside `parted`:
```text
unit GB
print
```
Note `<UD_START>` (the exact `Start` of `userdata` in GB, e.g. `11.8GB`) and `<SPLIT_END>` (how much total space Android should keep, e.g. `64.0GB` or `128.0GB` on a 256 GB tablet). Give `esp` **1 GB** (e.g. `<ESP_END>` = `<SPLIT_END> + 1GB`) and allocate the rest (`-0`) to `win`:

```text
rm <UD_NUM>
mkpart userdata ext4 <UD_START> <SPLIT_END>
mkpart esp fat32 <SPLIT_END> <ESP_END>
mkpart win ntfs <ESP_END> 100%
set <ESP_NUM> esp on
print
quit
```
> Replace `<UD_NUM>`, `<UD_START>`, `<SPLIT_END>`, `<ESP_END>`, and `<ESP_NUM>` (`<UD_NUM> + 1`) with the exact values from your `parted` output! On 256 GB `pipa`, verify `parted` numbers match cleanly (typical `userdata` ends up as `<UD_NUM>`, `esp` as `<UD_NUM>+1`, `win` as `<UD_NUM>+2`).

## 4. Format `esp` and `win`
Verify the final partition numbers for `esp` (`<ESP_NUM>`) and `win` (`<WIN_NUM>`) from `parted -s /dev/block/sda print`, then format them:
```cmd
adb shell mkfs.fat -F32 -s1 /dev/block/sda<ESP_NUM> -n ESPPIPA
adb shell mkfs.ntfs -f /dev/block/sda<WIN_NUM> -L WINPIPA
```

## 5. Reboot Android to Verify
```cmd
adb reboot
```
If Android asks to format/reset userdata after shrinking it, perform a factory reset in recovery once, then proceed to [Step 2 (`2-rootguide-en.md`)](2-rootguide-en.md).
