<img align="right" src="https://raw.githubusercontent.com/SILENT-KERNEL404/Port-Windows-11-Xiaomi-Pad-6/main/pipa.png" width="425" alt="Windows 11 Running On A Xiaomi Pad 6">

# Useful Apps & Instructions (`pipa`)

## Included Front Camera User-Mode Tools (`components\Devices\Pipa\Drivers\Camera\pipacam`)
Extracted inside **`XiaomiPad6-Drivers-*-Desktop.7z`** (and inside `pipa-drivers-arm64.zip`):
- **`pipacam_view.exe`**: Standalone live preview viewer for the SK Hynix `hi846` front camera (`S` saves a full-resolution BMP + raw frame to `Pictures\pipacam`).
- **`vcam\pipavcam.dll`** + **`vcam\install_virtual_camera.cmd`**: Registers **"pipa front camera"** as a system-wide Windows 11 Media Foundation virtual camera (works in browsers and Media Foundation apps).
  1. Copy `pipavcam.dll` to `C:\Windows\System32\`.
  2. Right-click `install_virtual_camera.cmd` -> **Run as administrator**.
- **`tools\vcamtest.exe`**: Command-line verification tool for testing Media Foundation frame capture.

## Recommended Host PC Tools (For Installation)
- [DriveLetterAssigner](https://github.com/Misha803/WOA-Tools/releases/tag/DriveLetterAssigner) — Easily assign letters to `WINPIPA` and `ESPPIPA` during Mass Storage mode.
- [QUD USB Drivers](https://github.com/n00b69/woa-betalm/releases/download/Qfil/QUD.zip) — Fastboot/ADB/EDL drivers for Windows PCs.
- [7-Zip](https://www.7-zip.org/) — Required to extract `.7z` driver archives (`XiaomiPad6-Drivers-*-Desktop.7z`).
