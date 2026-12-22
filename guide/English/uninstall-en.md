<img align="right" src="https://raw.githubusercontent.com/SILENT-KERNEL404/Port-Windows-11-Xiaomi-Pad-6/main/pipa.png" width="425" alt="Windows 11 Running On A Xiaomi Pad 6">

# Uninstalling Windows & Restoring Stock Layout (`pipa`)

> [!WARNING]
> Removing and recreating Android `userdata` wipes all Android data! Back up files first.

## 1. Restore Stock Android Boot Image (if you flashed UEFI)
If Windows UEFI was flashed to `boot_a`/`boot_b`:
```cmd
fastboot flash boot_a path\to\android_boot.img
```
(Replace `boot_a` with `boot_b` if your active slot is `b`.)

## 2. Boot Modded Recovery & Inspect Partitions
```cmd
fastboot boot path\to\recovery.img
adb shell umount /dev/block/by-name/userdata
adb shell umount /sdcard
adb shell parted -s /dev/block/sda unit GB print
```
Note the exact `Start` of `userdata` (`<UD_START>`) and the partition numbers of **`userdata`**, **`esp`**, and **`win`**.

## 3. Remove `win`, `esp`, and `userdata`, Then Reclaim Full Space
```cmd
adb shell parted /dev/block/sda
```
Inside `parted`:
```text
unit GB
rm <WIN_NUM>
rm <ESP_NUM>
rm <UD_NUM>
mkpart userdata ext4 <UD_START> 100%
print
quit
```

## 4. Format `userdata` & Reboot
Perform a **Format Data / Factory Reset** in TWRP/recovery (or run `adb shell make_f2fs` / `mke2fs` per your ROM requirements), then:
```cmd
adb reboot
```
