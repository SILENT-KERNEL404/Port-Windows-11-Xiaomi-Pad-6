<img align="right" src="https://raw.githubusercontent.com/SILENT-KERNEL404/Port-Windows-11-Xiaomi-Pad-6/main/pipa.png" width="425" alt="Windows 11 Running On A Xiaomi Pad 6">

# Troubleshooting (`pipa`)

## `adb` or `fastboot` is not recognized <a id="adb-fastboot-not-recognized"></a>
Install Android Platform Tools on Windows and reopen your terminal:
```powershell
winget install Google.PlatformTools
```

## Device is not recognized in Fastboot / Recovery / Mass Storage
1. Download and extract [QUD.zip](https://github.com/n00b69/woa-betalm/releases/download/Qfil/QUD.zip) or Google USB Drivers.
2. In **Device Manager**, find the `Android`, `ADB Interface`, or `⚠️ Unknown Device`, right-click -> **Update driver** -> **Browse my computer** -> select the extracted folder.

## Fastboot reports "Load Error" when running `fastboot boot`
Switch slot to `a` (or current Android slot) and reboot bootloader, then retry:
```cmd
fastboot set_active a
fastboot reboot bootloader
fastboot boot path\to\Mu-pipa.img
```

## Windows fails to boot with `INACCESSIBLE_BOOT_DEVICE` (`0x7B`) or hangs on logo
- Verify you ran `OfflineUpdater.cmd` AND enabled `testsigning on` + `nointegritychecks on` on the ESP `BCD`:
  ```cmd
  bcdedit /store Y:\EFI\Microsoft\Boot\BCD /set {default} testsigning on
  bcdedit /store Y:\EFI\Microsoft\Boot\BCD /set {default} nointegritychecks on
  bcdedit /store Y:\EFI\Microsoft\Boot\BCD /set {default} recoveryenabled no
  ```
- Verify your UEFI image (`Mu-pipa.img`) uses the matching `pipa_k` DSDT (`--ufs-dep-scm --ufs-rails --pkg-fix --qpep-crs`).
- Ensure Kona stock `qcpep.wd8250` or `qcspi8250` was NOT manually installed over our custom `qcpep8250` / `nt36532spi`.

## `Driver Signature Enforcement` (`Code 52`) on Custom `Pipa` Drivers
1. Confirm `testsigning on` is set in `BCD`.
2. Re-run `OfflineUpdater.cmd` (which imports `Cert\pipa_test_cert_ca.reg` into `Windows\System32\config\SOFTWARE`), or run `Cert\install_cert.cmd` as Administrator inside Windows.

## Touchscreen Does Not Respond
Verify your extracted panel firmware file (`nt36532_csot.bin` or `nt36532_tianma.bin`) is present at `C:\Windows\System32\drivers\`.

## Cannot Move Files to the Windows Partition from Android
Windows Fast Startup / hibernation locks the NTFS volume cleanly only on **Restart** (not Shut Down). Boot into Windows -> click **Restart** -> hold Volume Down or reboot to recovery before mounting NTFS.
