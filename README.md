# Acer Laptop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-1-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Acer Laptop** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Acer Aspire A515-45 Ryzen** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Laptop-Hackintosh-EFI/releases/download/latest/Acer-Aspire-A515-45-Ryzen-EFI.7z) · [Details](https://ocboot.com/acer-aspire-a515-45-efi/) |

## Model Notes & BIOS Settings

### Acer Aspire A515-45 Ryzen

This model comes with both 6-core and 8-core processors. The default bootloader is configured for 8 cores; if you have a 6-core CPU, please modify the AMD core count patch.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Acer-Laptop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
