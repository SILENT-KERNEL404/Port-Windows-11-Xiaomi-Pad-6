<img align="right" src="https://raw.githubusercontent.com/SILENT-KERNEL404/Port-Windows-11-Xiaomi-Pad-6/main/pipa.png" width="425" alt="Windows 11 Running On A Xiaomi Pad 6">

# Important Information (`pipa`)

Read these critical rules before partitioning or installing Windows 11 on Xiaomi Pad 6 (`pipa`):

## 1. Never Use Nabu (`Pad 5`) Files, Drivers, or Partition Numbers
- Xiaomi Pad 6 (`pipa`) uses **Snapdragon 870 (`SM8250-AC` / `QC8250`)**, whereas Xiaomi Pad 5 (`nabu`) uses Snapdragon 860 (`SM8150`).
- Partition numbers on `pipa` **depend on your stock GPT table**. Always inspect `parted /dev/block/sda print` to verify which partition number `userdata` is before removing or recreating anything.

## 2. Never Click "Format" or "Initialize Disk" in Windows
- When exposing UFS LUN0 (`sda`, `4096`-byte logical sectors) in Mass Storage mode, Windows may show popups asking to initialize or format unknown/Linux partitions (`persist`, `modem`, `fsc`, `fsg`, etc.).
- **ALWAYS click Cancel / Ignore.** Formatting raw partitions can permanently destroy Wi-Fi/BT calibration, Widevine keys, or IMEI/modem/persist data.
- Back up your critical partitions (including `boot_a`, `boot_b`, `persist`, `fsc`, `fsg`, `modem_a`, `modem_b`) before editing partitions.

## 3. Test-Signing Is Required
- The custom open-source Xiaomi Pad 6 kernel drivers (`qcpep8250`, `ktz8866`, `nt36532spi`, `pipapwr`, `pipabatt`, `pipabt`, `pipa-audio`, `pipacam`, `pipagpu`) are **test-signed** by CI rather than Microsoft WHQL-signed.
- You **must** keep `testsigning on` and `nointegritychecks on` enabled on the Windows ESP `BCD` (handled automatically in Step 3 of the install guide), and run `OfflineUpdater.cmd` so `Cert/pipa_test_cert_ca.reg` is injected into the offline `SOFTWARE` hive.

## 4. Recommended Windows 11 Build
- Stay on **Windows 11 ARM64 22H2 / 23H2** (`22621` / `22631`) during current bring-up; newer builds (`24H2`/`25H2`) can introduce stricter driver/ACPI checks during early bring-up.

## 5. Never Install Conflicting Kona Drivers Manually
- The full pack in [`windows_oem_xiaomi_pipa`](https://github.com/SILENT-KERNEL404/windows_oem_xiaomi_pipa) deliberately excludes unsafe Kona reference packages (`qcspi8250` which stalls TLMM `0x03900000`, stock `qcpep.wd8250`, `qcppmsettings8250` provisioning `.ppkg`, `qcsmmu8250`, and `qcdx8250`). Do **not** manually add them.

## 6. Always Test UEFI with `fastboot boot` First
- Before flashing UEFI to `boot_a` / `boot_b`, test with `fastboot boot Mu-pipa.img` so a simple reboot recovers Android cleanly.
