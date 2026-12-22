<img align="right" src="https://raw.githubusercontent.com/SILENT-KERNEL404/Port-Windows-11-Xiaomi-Pad-6/main/pipa.png" width="425" alt="Windows 11 Running On A Xiaomi Pad 6">

# Step 2: Partition Backups, Firmware Extraction & Root Prep

Before installing Windows 11, back up critical partitions and extract the device-specific firmware blobs that cannot be redistributed in public driver archives.

## 1. Back Up Android Boot & Critical Partitions
Boot into modded recovery (`fastboot boot path\to\recovery.img`) and back up your active `boot` slot (required for dualbooting and recovery):
```cmd
adb shell "dd if=/dev/block/by-name/boot$(getprop ro.boot.slot_suffix) of=/tmp/android_boot.img bs=4096" && adb pull /tmp/android_boot.img
```
Also back up modem/persist partitions (`persist`, `fsc`, `fsg`, `modem_a`, `modem_b`, `dtbo_a`, `dtbo_b`, `vendor_boot_a`, `vendor_boot_b`) to a safe folder on your PC:
```cmd
adb pull /dev/block/by-name/persist persist.img
```

## 2. Extract Required Device Firmware Blobs
Because Microsoft Windows driver packs cannot redistribute Xiaomi/Qualcomm proprietary firmware blobs, supply them from your own tablet's Android/Linux firmware partitions:

| Firmware File(s) | Used By Driver | Source | Target Path in Windows (`WINPIPA`) |
| --- | --- | --- | --- |
| `nt36532_csot.bin` and/or `nt36532_tianma.bin` | `nt36532spi` (Touchscreen) | Android `/vendor/firmware/` or [`pipa-mainline/xiaomi-pipa-firmware`](https://github.com/pipa-mainline/xiaomi-pipa-firmware) | `C:\Windows\System32\drivers\` |
| `htbtfw20.tlv`, `htnv20.bin` | `pipapwr` (QCA6390 Bluetooth) | `linux-firmware` (`qca/`) or device vendor firmware | `C:\Windows\System32\drivers\` |
| `adsp.mdt`, `adsp.bNN`, `aw88230_2113_pipa.bin` | `pipa-audio` (4x AW88261 Speakers) | Device `modem`/`vendor` firmware partitions | Per `Drivers\Audio\pipa-audio\README.md` |
| `bd_pipa255.elf` | QCA6390 Wi-Fi (when UEFI PCIe + QCA639x driver is enabled) | Device firmware (`bdwlan.*`) | `C:\Windows\System32\drivers\bdwlan.*` |

## 3. Optional: Root Android (For App-based Dualboot Switching)
- Patch your extracted `android_boot.img` with **Magisk** or **KernelSU** in Android and flash it back (`fastboot flash boot_a patched_boot.img` / `boot_b` depending on active slot).
- Keep a clean copy of the patched/stock `android_boot.img` to place at `C:\boot.img` inside Windows later so a reboot-to-Android shortcut can flash Android back into `boot`.

Proceed to [Step 3: Installing Windows 11 & Drivers (`3-install-en.md`)](3-install-en.md).
