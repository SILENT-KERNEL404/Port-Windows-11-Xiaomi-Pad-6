<img align="right" src="https://raw.githubusercontent.com/SILENT-KERNEL404/Port-Windows-11-Xiaomi-Pad-6/main/pipa.png" width="425" alt="Windows 11 Running On A Xiaomi Pad 6">

# Dualboot Setup Options (`pipa`)

Select how you want to switch between Android and Windows 11 on Xiaomi Pad 6 (`pipa`):

| Method | Requirements | Notes | Guide |
| --- | --- | --- | --- |
| **Temporary Fastboot Boot (Safest)** | PC / Android `fastboot boot` | Never overwrites Android's `boot` partition; rebooting normally returns to Android automatically | [Classic / Fastboot Dualboot](4-dualboot-en.md) |
| **Flashed `boot` Slot Switching** | Rooted Android + `boot.img` backup | Flashes `Mu-pipa.img` to your active `boot` slot and uses Android/Windows switching scripts (`dd` / fastboot) | [Classic / Fastboot Dualboot](4-dualboot-en.md) |
