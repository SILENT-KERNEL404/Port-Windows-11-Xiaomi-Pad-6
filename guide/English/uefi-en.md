<img align="right" src="https://raw.githubusercontent.com/SILENT-KERNEL404/Port-Windows-11-Xiaomi-Pad-6/main/pipa.png" width="425" alt="Windows 11 Running On A Xiaomi Pad 6">

# Building & Updating UEFI (`Mu-Silicium` + `pipa_k` ACPI)

Because Qualcomm proprietary UEFI binaries (`XBL`/FD blobs) cannot always be redistributed in source repositories, you can build the exact matching Xiaomi Pad 6 (`pipa`) UEFI image yourself from:
- **[`SILENT-KERNEL404/Mu-Silicium`](https://github.com/SILENT-KERNEL404/Mu-Silicium)** (`Platforms/Xiaomi/pipaPkg`)
- **[`nishant713/woa-pipa-v2`](https://github.com/nishant713/woa-pipa-v2)** (`uefi/patches/` + `acpi/make_pipa_k.py`)

## Build Steps (Linux / WSL2 Ubuntu 24.04)
```bash
git clone --recursive https://github.com/SILENT-KERNEL404/Mu-Silicium.git
cd Mu-Silicium
git clone --depth=1 https://github.com/nishant713/woa-pipa-v2.git ../woa-pipa-v2

# 1. Apply the RamManager / memory-map boot patches (required for newer Mu-Silicium builds)
git apply ../woa-pipa-v2/uefi/patches/0001-pipa-fix-boot-ram-manager.patch

# 2. Generate the Kona-ID DSDT (pipa_k) matching custom qcpep8250, nt36532spi, ktz8866, pipapwr
mkdir -p Silicium-ACPI/Platforms/Xiaomi/pipa_k
python3 ../woa-pipa-v2/acpi/make_pipa_k.py \
    Silicium-ACPI/Platforms/Xiaomi/pipa/DSDT.aml \
    Silicium-ACPI/Platforms/Xiaomi/pipa_k/DSDT.aml \
    --ufs-rails --ufs-dep-scm --pkg-fix --qpep-crs \
    --pipa-qup --pipa-i2c15 --pipa-bklt --pipa-spi4 --pipa-bt --pipa-wpwr
cp ../woa-pipa-v2/acpi/pipa_k/AcpiTables.inf Silicium-ACPI/Platforms/Xiaomi/pipa_k/
sed -i 's|ACPITABLE pipa/AcpiTables.inf|ACPITABLE pipa_k/AcpiTables.inf|' Platforms/Xiaomi/pipaPkg/pipa.fdf

# 3. Set up toolchain and build
bash ./setup_env.sh -p apt
python3 build_uefi.py -d pipa
```

The compiled image **`Mu-pipa.img`** will be output in the repository root. Test-boot it via:
```cmd
fastboot boot Mu-pipa.img
```

> Refer to [`woa-pipa-v2/uefi/BUILD.md`](https://github.com/nishant713/woa-pipa-v2/blob/main/uefi/BUILD.md) for optional PCIe (`PcieInitDxe` / `--pipa-pcie`) and Auto Mass Storage patches.
