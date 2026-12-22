<img align="right" src="https://raw.githubusercontent.com/SILENT-KERNEL404/Port-Windows-11-Xiaomi-Pad-6/main/pipa.png" width="425" alt="Windows 11 Running On A Xiaomi Pad 6">

# Unlocking the Bootloader

Before running custom recovery, partitioning UFS storage, or booting Windows 11 UEFI on Xiaomi Pad 6 (`pipa`), your bootloader must be **unlocked**.

> [!WARNING]
> Unlocking the bootloader erases all user data on your device. Back up everything important before continuing.

## Steps

1. On your Xiaomi Pad 6, go to **Settings -> My device -> Detailed info and specs** and tap **OS version / MIUI version** 7 times to enable **Developer options**.
2. Open **Settings -> Additional settings -> Developer options**:
   - Enable **OEM unlocking**
   - Enable **USB debugging**
   - Tap **Mi Unlock status -> Add account and device** (using mobile data/Wi-Fi logged into your Xiaomi Account).
3. On a Windows PC, download and launch the official **Mi Unlock Tool** and sign in with the same Xiaomi Account.
4. Power off the tablet, hold **Volume Down + Power** to enter **Fastboot** mode, and connect via USB.
5. Click **Unlock** in Mi Unlock Tool (Xiaomi usually imposes a wait period of 7 days / 168 hours before completion).
6. Once unlocked, continue to [Partitioning (`1-partition-en.md`)](1-partition-en.md).
