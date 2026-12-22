<img align="right" src="https://raw.githubusercontent.com/SILENT-KERNEL404/Port-Windows-11-Xiaomi-Pad-6/main/pipa.png" width="425" alt="Windows 11 Running On A Xiaomi Pad 6">

# Updating Drivers (`pipa`)

You can update drivers **offline** from your PC (recommended, like Nabu's `OfflineUpdater.cmd`) or **online** inside Windows on your Xiaomi Pad 6.

## Prerequisites
- Latest **[`XiaomiPad6-Drivers-*-Desktop.7z`](https://github.com/SILENT-KERNEL404/windows_oem_xiaomi_pipa/releases/latest)** archive extracted on your PC
- Modded `pipa` recovery image (for offline mode)

## Method A: Offline Update via Mass Storage (Recommended)
1. Boot into modded recovery (`fastboot boot path\to\recovery.img`).
2. Start Mass Storage mode:
   ```cmd
   adb shell msc
   ```
3. Assign drive letter **`X:`** to **`WINPIPA`** (via DriveLetterAssigner or `diskpart`).
4. Right-click **`OfflineUpdater.cmd`** inside the extracted `XiaomiPad6-Drivers-*-Desktop` folder and select **Run as administrator**.
5. Enter `X:` if prompted and let `DriverUpdater.exe` + `dism` update all Qualcomm `QC8250` and custom `Pipa` OEM drivers cleanly.
6. Also assign a drive letter **`Y:`** to `ESPPIPA` if needed and verify `testsigning on` remains set:
   ```cmd
   bcdedit /store Y:\EFI\Microsoft\Boot\BCD /enum {default}
   ```
7. Safely detach drive letters (`remove letter=X` / `Y` in `diskpart`) and boot Windows with matching UEFI (`fastboot boot path\to\Mu-pipa.img`).

## Method B: Online Update (Inside Windows on `pipa`)
1. Copy or extract `XiaomiPad6-Drivers-*-Desktop.7z` onto your tablet.
2. Right-click **`OnlineUpdater.cmd`** -> **Run as administrator**.
3. Reboot once finished.
