<img align="right" src="https://raw.githubusercontent.com/SILENT-KERNEL404/Port-Windows-11-Xiaomi-Pad-6/main/pipa.png" width="425" alt="Windows 11 Running On A Xiaomi Pad 6">

# Dualboot Setup (`pipa`)

## Recommended Method: Temporary `fastboot boot` (No Permanent Boot Flash)
During active development, keeping Android untouched on `boot_a`/`boot_b` and booting Windows via Fastboot is the safest setup:
```cmd
adb reboot bootloader
fastboot boot path\to\Mu-pipa.img
```
Whenever you reboot from Windows, Xiaomi Pad 6 automatically returns to Android.

## Optional: Flashed Dualboot Switching
If you want to boot directly into Windows without a PC:
1. Ensure you have a verified backup `android_boot.img` (from [Step 2](2-rootguide-en.md)) copied to **both** your PC and `C:\boot.img` inside Windows, plus `/sdcard/boot/` on Android.
2. Check your active slot (`a` or `b`) in Fastboot:
   ```cmd
   fastboot getvar current-slot
   ```
3. Flash `Mu-pipa.img` to that slot (e.g. `boot_a`):
   ```cmd
   fastboot flash boot_a path\to\Mu-pipa.img
   fastboot reboot
   ```
4. **To return to Android from Fastboot at any time:**
   ```cmd
   fastboot flash boot_a path\to\android_boot.img
   fastboot reboot
   ```
5. Inside Android (rooted with Magisk/KernelSU), you can flash `Mu-pipa.img` to `/dev/block/by-name/boot$(getprop ro.boot.slot_suffix)` via WOA Helper / Termux (`su`) and reboot cleanly into Windows.
