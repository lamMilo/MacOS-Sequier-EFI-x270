# 💻 Hackintosh EFI for ThinkPad X270

This repository contains a working **OpenCore EFI** configuration for running **macOS** on the **Lenovo ThinkPad X270**.  
It’s designed to provide a near-native macOS experience with stable performance and full hardware support.

> ⚠️ This EFI is for **educational purposes only**. Please ensure you own a legal copy of macOS before proceeding.

---

## 🧠 Overview

| Component | Details |
|------------|----------|
| **Model** | Lenovo ThinkPad X270 |
| **Bootloader** | OpenCore (latest stable release) |
| **macOS Version Tested** | macOS Sonoma / Ventura / Monterey |
| **BIOS Version** | 1.xx (latest recommended) |
| **SMBIOS** | MacBookPro14,1 (recommended) |

---

## 🧩 Hardware Specs

| Component | Model / Details | Status |
|------------|------------------|---------|
| **CPU** | Intel Core i5-7200U / i7-7500U | ✅ |
| **iGPU** | Intel HD Graphics 620 | ✅ QE/CI working |
| **RAM** | Up to 32GB DDR4 | ✅ |
| **Audio** | Realtek ALC257 (via AppleALC) | ✅ |
| **Ethernet** | Intel I219-V | ✅ |
| **Wi-Fi / Bluetooth** | Intel (Replace with DW1560 / AX200 for macOS support) | ⚠️ Partial / Use kext |
| **Trackpad / TrackPoint** | Synaptics PS2 | ✅ |
| **Battery / ACPI** | Working via custom SSDT | ✅ |
| **Sleep / Wake** | ✅ |
| **USB** | Mapped (Type-A & Type-C) | ✅ |
| **Webcam** | ✅ |
| **SD Card Reader** | ⚠️ Not tested |
| **Fingerprint Sensor** | ❌ Not supported |

---

## 🚀 What Works

- ✅ Graphics acceleration (Intel HD 620)
- ✅ Audio (input/output)
- ✅ Battery management
- ✅ Brightness control (Fn keys)
- ✅ Sleep / Wake
- ✅ Trackpad / TrackPoint gestures
- ✅ USB ports mapping
- ✅ Ethernet
- ✅ Power management (CPU scaling)
- ✅ DRM (Safari / Apple TV)

---

## ⚠️ What Doesn’t Work

- ❌ Fingerprint reader  
- ⚠️ Intel Wi-Fi & Bluetooth (use compatible card or OpenIntelWireless kexts)

---

## ⚙️ Installation

1. **Update BIOS** to the latest version and load optimized defaults.  
2. **Disable / Enable BIOS settings:**
   - ✅ Disable Secure Boot
   - ✅ Disable Fast Boot
   - ✅ Enable AHCI
   - ✅ Enable USB Boot
   - ✅ Disable Intel VT-d (if not using `DisableIoMapper`)
3. **Create macOS USB Installer**
   - Use [GibMacOS](https://github.com/corpnewt/gibMacOS) or [macOS Recovery](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/)
4. **Replace EFI** on your USB with this repository’s EFI folder.
5. **Boot via USB** and install macOS.
6. After installation, mount your system EFI and copy this EFI to your drive.

---

## 🛠️ Kexts Included

| Kext | Purpose |
|------|----------|
| `Lilu.kext` | Core patching framework |
| `VirtualSMC.kext` | SMC emulator |
| `AppleALC.kext` | Audio support |
| `WhateverGreen.kext` | GPU support |
| `IntelMausi.kext` | Ethernet |
| `VoodooPS2Controller.kext` | Trackpad / Keyboard |
| `SMCBatteryManager.kext` | Battery status |
| `USBPorts.kext` | Custom USB mapping |
| `CPUFriend.kext` | CPU power management |
| `NVMeFix.kext` | NVMe drive support |

---

## 🧩 ACPI Patches / SSDTs

| File | Description |
|------|--------------|
| `SSDT-EC.aml` | Fake Embedded Controller |
| `SSDT-PLUG.aml` | CPU power management |
| `SSDT-USBX.aml` | USB power |
| `SSDT-PNLF.aml` | Brightness control |
| `SSDT-SBUS-MCHC.aml` | SMBus fix |

---

## 🔧 Post-Install

- Generate your own **SMBIOS** using [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)
- Use **ProperTree** to edit `config.plist`
- Update kexts regularly for stability and macOS compatibility

---

## 🧱 Credits

- [Acidanthera](https://github.com/acidanthera) for OpenCore, Lilu, and essential kexts  
- [Dortania Guides](https://dortania.github.io/OpenCore-Install-Guide/) for comprehensive documentation  
- Hackintosh community (r/Hackintosh, TonyMacx86, OSxLatitude) for testing and support  

---

## 🧾 Disclaimer

> This EFI is provided **as-is** without warranty.  
> Use at your own risk. You are responsible for ensuring compliance with Apple’s macOS EULA.

---

## ⭐ If you found this useful

Please **star** this repo or **contribute** improvements via pull request! 😊


