<img align="right" src="https://raw.githubusercontent.com/SILENT-KERNEL404/Port-Windows-11-Xiaomi-Pad-6/main/pipa.png" width="425" alt="Windows 11 Running On A Xiaomi Pad 6">

# Running Windows on the Xiaomi Pad 6 (`pipa`)

## Project Status

Experimental / Active Bring-up. Boots to Windows 11 ARM64 desktop with open-source SM8250 Power Engine Plugin (`qcpep8250`), UFS storage, multi-touchscreen, backlight, battery status reporting, QCA6390 Bluetooth, ADSP speakers, front camera virtual source, and USB host working. Adreno 650 GPU WDDM acceleration, Wi-Fi (needs PCIe UEFI + external QCA639x driver), sensors, pen/keyboard accessories, and sleep/suspend are still WIP.

| Legend | Meaning |
| --- | --- |
| ✅ | Working |
| ⚠️ | Partially working / requires extra firmware or setup |
| ❌ | Not working / not implemented |

## Core Hardware & Peripherals

| Feature | Notes | Status |
| --- | --- | --- |
| Power Management (`PEP`) | Open-source `qcpep8250` port + `pipa_k` ACPI DSDT fixes | ✅ |
| UFS Storage | Works on LUN0 (`sda`, 4096-byte sectors) | ✅ |
| Display | UEFI GOP framebuffer (no hardware GPU acceleration yet) | ⚠️ |
| GPU (Adreno 650) | `qcdxkm8250` zap hang; `pipagpu.sys` helper handles CX/SMMU clocks only | ❌ |
| Brightness / Backlight | `ktz8866` (`ACPI\PIPA8866`); OS slider unavailable under BasicDisplay | ✅ |
| Touchscreen | `nt36532spi` HID multi-touch (requires extracted `nt36532_csot.bin` / `nt36532_tianma.bin`) | ✅ |
| Battery Status | `pipabatt` PM8150B fuel gauge reporting (`PIPA\PM8150B_BATT`) | ✅ |
| Charging | Not verified / USB PD control WIP | ⚠️ |
| USB Host | USB-C host mode works; Type-C role switching WIP | ⚠️ |

## Audio & Camera

| Feature | Notes | Status |
| --- | --- | --- |
| Speakers (4x AW88261) | `pipa-audio` (`PIPA\PIPAAUDIO`); requires extracted `adsp.*` + `aw88230_2113_pipa.bin`; right pair may crackle above ~68% | ⚠️ |
| Microphone | Not implemented yet | ❌ |
| Front Camera (`hi846`) | `pipacam` + `pipavcam.dll` virtual camera works in Media Foundation apps / `pipacam_view.exe`; built-in Windows Camera app fails on BasicDisplay (`0x887A0004`) | ⚠️ |
| Rear Camera | L3C rail / sensor bring-up not started yet | ❌ |

## Connectivity

| Feature | Notes | Status |
| --- | --- | --- |
| Bluetooth (`QCA6390`) | `pipapwr` UART6 HCI bus + `pipabt`; requires `htbtfw20.tlv` + `htnv20.bin` (`linux-firmware`); short range / pairing quirks remain | ⚠️ |
| Wi-Fi (`QCA6390` PCIe) | Requires UEFI with `PcieInitDxe`, external Microsoft Catalog `QCA639x` ARM64 driver (`PCI\VEN_17CB&DEV_1101`), and `bd_pipa255.elf` (Kona `qcwlan8250` does not work) | ⚠️ |
| USB RNDIS / NCM Tethering | Available via `UsbNcmFn` (`ANYSOC`) or Android USB tethering as fallback network | ✅ |

## Power States, Sensors & Accessories

| Feature | Notes | Status |
| --- | --- | --- |
| Suspend / Sleep Mode | Not working yet | ❌ |
| Accelerometer / Gyro / Mag | Sensors DSP (`SSC`) integration WIP | ❌ |
| Proximity / Ambient Light | Not integrated yet | ❌ |
| Xiaomi Smart Pen / Keyboard | `nanosic` I2C cover / stylus support not ported yet | ❌ |
| Security Processor / TPM | Disabled / unavailable on retail firmware | ❌ |
