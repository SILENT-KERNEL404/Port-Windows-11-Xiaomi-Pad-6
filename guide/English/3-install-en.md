<img align="right" src="https://raw.githubusercontent.com/SILENT-KERNEL404/Port-Windows-11-Xiaomi-Pad-6/main/pipa.png" width="425" alt="Windows 11 Running On A Xiaomi Pad 6">

# Step 3: Installing Windows 11 & Full Driver Pack (`pipa`)

## Prerequisites
- Completed [Partitioning (`1-partition-en.md`)](1-partition-en.md) and [Backups / Firmware (`2-rootguide-en.md`)](2-rootguide-en.md)
- **Windows 11 ARM64 ESD/WIM/ISO** (`22H2` / `23H2` build `22621` / `22631` recommended — e.g. from UUP dump)
- **[`XiaomiPad6-Drivers-*-Desktop.7z`](https://github.com/SILENT-KERNEL404/windows_oem_xiaomi_pipa/releases/latest)** (Full Nabu-style Driver Pack — extract it to a folder such as `C:\pipa-drivers\`)
- **UEFI image (`Mu-pipa.img`)** built with [`pipa_k` ACPI patches](uefi-en.md)
- [DriveLetterAssigner](https://github.com/Misha803/WOA-Tools/releases/tag/DriveLetterAssigner) (or `diskpart`)

## 1. Enable Mass Storage Mode on Xiaomi Pad 6
Boot your modded recovery via Fastboot:
```cmd
fastboot boot path\to\recovery.img
```
Start UFS Mass Storage mode (`msc` script or USB mass-storage gadget):
```cmd
adb shell msc
```
> [!WARNING]
> When Windows connects to the tablet's UFS disk, **ignore/cancel ALL "You need to format the disk" or "Initialize disk" prompts**.

## 2. Assign Drive Letters to `WINPIPA` (`X:`) and `ESPPIPA` (`Y:`)
Use **DriveLetterAssigner** (or an Administrator `diskpart` prompt):
```text
list volume
select volume <WINPIPA_VOL_NUM>
assign letter=X
select volume <ESPPIPA_VOL_NUM>
assign letter=Y
exit
```
Double-check in File Explorer that `X:\` is empty NTFS (`WINPIPA`) and `Y:\` is `~1 GB` FAT32 (`ESPPIPA`).

## 3. Apply Windows 11 ARM64 Image
Open **Command Prompt (CMD) as Administrator** and check the image index for **Windows 11 Pro**:
```cmd
dism /English /Get-WimInfo /WimFile:path\to\install.esd
```
Apply Windows 11 Pro (replace `<INDEX>` with the matching index number, often `6` for ESD or `1` for custom WIM):
```cmd
dism /English /Apply-Image /ImageFile:path\to\install.esd /Index:<INDEX> /ApplyDir:X:\
```

## 4. Install the Full Driver Pack (`OfflineUpdater.cmd`)
1. Open the extracted **`XiaomiPad6-Drivers-v*-Desktop`** folder.
2. Right-click **`OfflineUpdater.cmd`** -> **Run as administrator**.
3. If not auto-detected, type **`X:`** and press Enter.
   `OfflineUpdater.cmd` automatically:
   - Trusts `Cert\pipa_test_cert.cer` on your host PC
   - Runs `DriverUpdater.exe` with `definitions\Desktop\ARM64\Internal\pipa.xml` (installing Qualcomm `QC8250` Kona SoC drivers, `ANYSOC` base/USB/OOBE packages, and custom `Pipa` OEM drivers)
   - Ensures all custom `Pipa` drivers are staged cleanly via `dism /ForceUnsigned`
   - Injects `Cert\pipa_test_cert_ca.reg` into `X:\Windows\System32\config\SOFTWARE`

## 5. Copy Extracted Device Firmware & Optional Boot Image
Copy your extracted firmware blobs (from [Step 2](2-rootguide-en.md)) into Windows:
- `nt36532_csot.bin` / `nt36532_tianma.bin` -> `X:\Windows\System32\drivers\`
- `htbtfw20.tlv` and `htnv20.bin` -> `X:\Windows\System32\drivers\`
- `adsp.*` and `aw88230_2113_pipa.bin` -> as required by `Drivers\Audio\pipa-audio`
- Copy your backed-up Android `android_boot.img` to `X:\boot.img` (for dualboot reboot-to-Android shortcuts).

Also set USB Type-C default role switching offline if needed:
```cmd
reg load HKLM\PIPA_SYS X:\Windows\System32\config\SYSTEM
reg add HKLM\PIPA_SYS\ControlSet001\Control\USB /v OsDefaultRoleSwitchMode /t REG_DWORD /d 1 /f
reg unload HKLM\PIPA_SYS
```

## 6. Create EFI Bootloader & Enable Test Signing
> [!IMPORTANT]
> Custom Xiaomi Pad 6 drivers (`qcpep8250`, `ktz8866`, `nt36532spi`, `pipapwr`, `pipabatt`, `pipabt`, `pipa-audio`, `pipacam`) are **test-signed**, so you MUST enable `testsigning` on the tablet's `BCD`!

```cmd
bcdboot X:\Windows /s Y: /f UEFI
bcdedit /store Y:\EFI\Microsoft\Boot\BCD /set {default} testsigning on
bcdedit /store Y:\EFI\Microsoft\Boot\BCD /set {default} nointegritychecks on
bcdedit /store Y:\EFI\Microsoft\Boot\BCD /set {default} recoveryenabled no
bcdedit /store Y:\EFI\Microsoft\Boot\BCD /set {default} bootstatuspolicy IgnoreAllFailures
```

Detach the drive letters cleanly before disconnecting (`diskpart` -> `remove letter=X` / `remove letter=Y` or safely eject USB).

## 7. Boot Windows 11 UEFI
Reboot to Fastboot and test-boot your `Mu-pipa.img` UEFI image:
```cmd
adb reboot bootloader
fastboot boot path\to\Mu-pipa.img
```
Wait for first-boot PnP setup and OOBE (may reboot once automatically). If `BypassNRO` was installed from the driver pack, **"I don't have internet"** allows completing offline setup directly!

Proceed to [Dualboot Setup](dualboot-selection-en.md).
