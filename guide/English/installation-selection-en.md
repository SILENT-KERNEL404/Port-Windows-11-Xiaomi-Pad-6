<img align="right" src="https://raw.githubusercontent.com/SILENT-KERNEL404/Port-Windows-11-Xiaomi-Pad-6/main/pipa.png" width="425" alt="Windows 11 Running On A Xiaomi Pad 6">

# Installation Overview (`pipa`)

Read [Important Information](important.md) first, then follow the steps in order:

1. **Prerequisite:** [Unlocked Bootloader](unlock-bootloader-en.md)
2. **Step 1:** [Partitioning UFS Storage & Formatting `ESPPIPA` / `WINPIPA`](1-partition-en.md)
3. **Step 2:** [Backing Up Boot/Partitions & Firmware Extraction](2-rootguide-en.md)
4. **Step 3:** [Installing Windows 11 ARM64, Full Driver Pack, Firmware & UEFI Boot](3-install-en.md)
   - **No-PC Recovery Option (Secure Boot OFF):** Flash [`PIPA_WinInstaller_*.zip`](https://github.com/SILENT-KERNEL404/pipa-woa-flasher/releases/tag/Pipa-WinInstaller) in TWRP/OrangeFox after partitioning (`WINPIPA` ≥ 30 GB, `ESPPIPA` ≥ 346 MB; 512 MB+ recommended) with an ARM64 Windows `.esd`/`.wim`/`.iso` on storage.
   - **No-PC Recovery Option (Custom Secure Boot ON):** Flash [`PIPA_WinInstaller_SB_*.zip`](https://github.com/SILENT-KERNEL404/pipa-woa-flasher/releases/tag/Pipa-WinInstaller-SB) (custom `PipaSB` PK/KEK + signed `SiPolicy.p7b` + `SSDE` + all 77 catalogs re-signed, no Test Mode).
   - **Standalone UEFI Builds:** [`SILENT-KERNEL404/Mu-Silicium` Releases](https://github.com/SILENT-KERNEL404/Mu-Silicium/releases) (`RELEASE-NOSB`, `DEBUG-NOSB`, `RELEASE-SB`).
5. **Step 4:** [Dualboot Setup](dualboot-selection-en.md)
