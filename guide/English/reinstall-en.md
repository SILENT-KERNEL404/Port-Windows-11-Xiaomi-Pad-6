<img align="right" src="https://raw.githubusercontent.com/SILENT-KERNEL404/Port-Windows-11-Xiaomi-Pad-6/main/pipa.png" width="425" alt="Windows 11 Running On A Xiaomi Pad 6">

# Reinstalling Windows (`pipa`)

If your Windows installation became corrupted, had bad registry state (`0x7B` / `0xc000014c`), or you want a clean slate without repartitioning:

1. Boot into modded recovery (`fastboot boot path\to\recovery.img`) and format **ONLY** `WINPIPA` (`win`) and `ESPPIPA` (`esp`) — **never** touch Android `userdata` or raw firmware partitions!
   First verify `<ESP_NUM>` and `<WIN_NUM>` via `adb shell parted -s /dev/block/sda print`, then run:
   ```cmd
   adb shell mkfs.fat -F32 -s1 /dev/block/sda<ESP_NUM> -n ESPPIPA
   adb shell mkfs.ntfs -f /dev/block/sda<WIN_NUM> -L WINPIPA
   ```
2. Activate Mass Storage (`adb shell msc`) and follow [Step 3 (`3-install-en.md`)](3-install-en.md) from section 2 onward (`Apply-Image`, `OfflineUpdater.cmd`, firmware copy, `bcdboot` + `testsigning on`).
