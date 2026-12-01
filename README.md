# Lenovo ThinkBook Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-3-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo ThinkBook Intel** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo ThinkBook 13s** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-ThinkBook-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-ThinkBook-13s-EFI.7z) · [Details](https://ocboot.com/lenovo-thinkbook-13s-efi/) |
| **Lenovo ThinkBook 14-IIL 15-IIL 14-IML 15-IML** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-ThinkBook-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-ThinkBook-14-IIL-15-IIL-14-IML-15-IML-EFI.7z) · [Details](https://ocboot.com/lenovo-thinkbook-14-iil-15-iil-14-iml-15-iml-efi/) |
| **Lenovo ThinkBook 15p** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-ThinkBook-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-ThinkBook-15p-EFI.7z) · [Details](https://ocboot.com/lenovo-thinkbook-15p-efi/) |

## Model Notes & BIOS Settings

### Lenovo ThinkBook 13s

Lenovo ThinkBook 13s (10th Gen Comet Lake-U, i7-10710U) Hackintosh running Ventura 13.6. iGPU-only with a single Wi-Fi card; most hardware is working, with the only drawback being that the Intel Smart Sound Technology microphone does not work under macOS.

Compatible with both ThinkBook 13s 2019 (13s-IWL, 8th Gen) and 2020 (13s-IML, 10th Gen) 20R9_20RR.

### Lenovo ThinkBook 14-IIL 15-IIL 14-IML 15-IML

Lenovo ThinkBook 14-IIL (10th Gen Ice Lake-U, i5-1035G1) Hackintosh on Ventura 13.6—not a particularly complete build.

Notes: Updating BIOS to the latest version is recommended; requires the exact 1080P panel + this CPU model to install; no trackpad; small chance of automatic reboot when booting into macOS (just boot again); fan does not stop when the lid is closed.

Not a very complete build; updating BIOS to the latest version is recommended.

Microphone does not work (uses Intel Smart Sound Technology audio).

Must be the 1080p display variant with this exact CPU model to install.

No working trackpad.

May randomly reboot when booting into macOS; simply boot again.

Fan keeps spinning when the lid is closed.

Compatible with: ThinkBook 14-IIL (2020), 14/15-IIL / 14-IML / 15-IML.

### Lenovo ThinkBook 15p

Please unlock CFG Lock (CFG LCOK) and set DVMT to 64MB first using `Insyde_Advanced_Settings_Tools`.

macOS Ventura 13 is still recommended.

On Sonoma, the fan spins at maximum speed. A temporary workaround is to put the laptop to sleep, wake it up (press Enter a few times), then close and reopen the lid—the fan should return to normal, though Wi-Fi may need to reconnect.

Trackpad stops working after sleep.

Installing on this 4K model is not easy—proceed with caution as it involves BIOS modification at your own risk!

If you have the i5-10300H CPU, you may need to use `config-i5-10300H.plist`.

ThinkBook 15p IMH.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-ThinkBook-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
