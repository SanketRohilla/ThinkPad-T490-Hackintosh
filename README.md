# ThinkPad T490 — macOS OpenCore EFI (`v0.5 Beta`)

OpenCore `1.0.9 Nightly` EFI for the **Lenovo ThinkPad T490** (Intel 8th Gen Whiskey Lake, Intel UHD 620), configured for **macOS Sonoma (14.4+)**, **macOS Sequoia (15.x)**, and **macOS Tahoe (26.x)** using kernel-version-gated kexts (`MinKernel` / `MaxKernel`).

> [!WARNING]
> **Beta Release (`v0.5 Beta`)**
> - Verbose and debug boot arguments (`-v keepsyms=1 debug=0x100`) are active in `EFI/OC/config.plist`.
> - **Sanitized SMBIOS:** Both `config.plist` and `config-before-tahoe-model.plist` ship with placeholder SMBIOS values (`C02000000000`, `C0200000000000000`, zeroed `SystemUUID`, dummy `ROM` `112233445566`). Generate your own `MacBookPro16,1` (or `MacBookPro15,2`) SMBIOS with `macserial` / GenSMBIOS before copying to your ESP or signing into Apple Account / iMessage.
> - **SecureBootModel:** Set to `Disabled` in `EFI/OC/config.plist` for `MacBookPro16,1` compatibility across Sonoma 14.4+, Sequoia, and Tahoe (and to avoid the `j152f` / `MacBookPro15,2` mismatch).

---

## Configuration Summary

| Component | Details |
| --- | --- |
| **Target Laptop** | Lenovo ThinkPad T490 (Whiskey Lake) |
| **OpenCore Version** | `1.0.9 Nightly` (OpenCanopy theme: `HJebbour\GoldenGateExt`) |
| **SMBIOS (`config.plist`)** | `MacBookPro16,1` (Tahoe-ready model; `SecureBootModel: Disabled`) |
| **SMBIOS (`config-before-tahoe-model.plist`)** | `MacBookPro15,2` (Pre-Tahoe reference config; `SecureBootModel: j152f`) |
| **Graphics** | Intel UHD 620 (`AAPL,ig-platform-id: 0900a53e`, `device-id: 9b3e0000`, HDMI/DP framebuffer patches on `con1` & `con2`) |
| **Audio** | Realtek ALC257 (`layout-id: 97`) via `AppleALC.kext` (`1.9.9`) + `SimpleHDA.kext` (`1.0.1`, `MinKernel: 25.0.0`) |
| **Wi-Fi** | Intel Wireless via version-gated `AirportItlwm` (`2.4.0`): Sonoma (`23.4.0`–`23.9.9`), Sequoia (`24.0.0`–`24.9.9`), Tahoe (`25.0.0`–`25.99.99`); `itlwm.kext` (`2.4.1`) included disabled |
| **Bluetooth** | `IntelBTUnified.kext` (`1.0.1`) |
| **Ethernet** | `IntelMausiEthernet.kext` (`3.0.1`, `MinKernel: 13.0.0`) |
| **Input (Keyboard / TrackPad / TrackPoint)** | `VoodooPS2Controller.kext` (`2.3.8`), `VoodooRMI.kext` (`1.4.3` + `RMISMBus.kext`), `VoodooSMBus.kext` (`3.0`), `BrightnessKeys.kext` (`1.0.4`) |
| **Card Reader** | `RealtekCardReader.kext` (`0.9.8`) + `RealtekCardReaderFriend.kext` (`1.0.6`, `-rtsfbeta`) |
| **Thunderbolt 3** | Intel JHL6240 NHI & USB 3.1 DeviceProperties (`PciRoot(0x0)/Pci(0x1C,0x4)/...`) |
| **SMC / Power / EC** | `VirtualSMC` (`1.3.9`), `SMCProcessor`, `SMCSuperIO`, `SMCBatteryManager`, `ECEnabler` (`1.0.6`), `ReYogaSMC` (`2.2.1`) |
| **Tahoe / Modern macOS Fixups** | `VPXFixup` (`1.0.1`, `23.0.0+`), `iBridged` (`1.0.1`), `AdvancedMap` (`5.0.0`, `21.0.0+`, macOS `26.0+`), `NVMeFix` (`1.1.4`), `RTCMemoryFixup` (`1.0.8`), `HibernationFixup` (`1.5.5`) |

---

## ACPI Tables (`EFI/OC/ACPI/`)

Enabled in `config.plist`:
- `SSDT-OSDW.aml` — Darwin OS check helper (`OSDW`)
- `SSDT-AWAC.aml` — System clock / RTC fix
- `SSDT-ThinkPad-T490.aml` — ThinkPad EC helpers (`RE1B`/`WE1B`/`RECB`/`WECB`), `CSSI` LED helper, `PL1S -> XL1S` power limit fix
- `SSDT-ALS0.aml` — Ambient light sensor stub
- `SSDT-PNLF.aml` — Intel Coffee/Whiskey Lake backlight control
- `SSDT-MCHC.aml` — Memory controller stub (`MCHC`)
- `SSDT-USBX.aml` — USB power properties (`kUSBSleepPortCurrentLimit`, `kUSBWakePortCurrentLimit`)
- `SSDT-GPRW.aml` — Instant-wake fix (`GPRW -> XPRW`)
- `SSDT-PTSWAK.aml` — Sleep/wake hooks (`_PTS -> ZPTS`, `_WAK -> ZWAK`)
- `SSDT-EXT1-FixShutdown.aml` — Clears `XHC.PMEE` on S5 shutdown
- `SSDT-EXT3-LedReset-TP.aml` — Resets ThinkPad LED on wake (`_SI._SST(1)`)
- `SSDT-EXT4-WakeScreen.aml` — Notifies LID device on wake
- `SSDT-XHUB.aml` — USB port map for PCH XHC (`HS03`–`HS05`, `HS08`–`HS10`, `USR1`, `USR2`, `SS01`, `SS03`, `SS04`) and Thunderbolt XHC (`HS01`, `HS02`, `SS01`, `SS02`)

Present but disabled in `config.plist`:
- `DMAR.aml`
- `SSDT-PLUG.aml`

---

## UEFI Drivers (`EFI/OC/Drivers/`)

- **Enabled:** `HfsPlus.efi`, `OpenCanopy.efi`, `OpenRuntime.efi`, `ResetNvramEntry.efi` (`--preserve-boot`)
- **Disabled (optional):** `apfs_aligned.efi`, `OpenLinuxBoot.efi`, `btrfs_x64.efi`, `ext4_x64.efi`, `AudioDxe.efi`

---

## NVRAM `boot-args`

```text
-v keepsyms=1 debug=0x100 unfairgva=4 rtcfx_exclude=80-AB,B0-B4 -rtsfbeta #-reytrace -reynolap -reynostp
```

- `rtcfx_exclude=80-AB,B0-B4` — Prevents CMOS/RTC corruption on ThinkPad via `RTCMemoryFixup.kext`
- `unfairgva=4` — Enables hardware video decode patches alongside `WhateverGreen` / `VPXFixup`
- `-rtsfbeta` — Enables `RealtekCardReaderFriend` on newer macOS releases
- `-reynolap`, `-reynostp` — `ReYogaSMC` runtime flags

---

## First Boot Instructions

1. Download the release archive or copy `EFI/` to your FAT32 EFI System Partition / USB installer.
2. Open `EFI/OC/config.plist` and replace the sanitized `PlatformInfo -> Generic` fields (`MLB`, `ROM`, `SystemSerialNumber`, `SystemUUID`) with freshly generated `MacBookPro16,1` values.
3. At the OpenCore picker on first boot, press **Spacebar** and run **Reset NVRAM** once.

---

## Credits

- [5T33Z0](https://github.com/5T33Z0) — Base Lenovo ThinkPad T490 OpenCore EFI (`#Info` metadata)
- [Acidanthera](https://github.com/acidanthera) — OpenCore, Lilu, VirtualSMC, WhateverGreen, AppleALC, NVMeFix, BrightnessKeys, HibernationFixup, RTCMemoryFixup, VoodooPS2
- [OpenIntelWireless](https://github.com/OpenIntelWireless) — `itlwm`, `AirportItlwm`, Intel Bluetooth
- [laobamac](https://github.com/laobamac) — `SimpleHDA`, `AirportItlwm_Sequoia`, `AirportItlwm_Tahoe`
- [hoaug-tran](https://github.com/hoaug-tran) — `ReYogaSMC`
- [1Revenger1](https://github.com/1Revenger1) — `ECEnabler`, `VoodooRMI`
- [firewolf](https://github.com/0xFireWolf) — `RealtekCardReader`, `RealtekCardReaderFriend`
- [leo-labs](https://github.com/leo-labs) — `VoodooSMBus`
- Carnations Botanica (`iBridged`), medkintos (`VPXFixup`), notjosh (`AdvancedMap`), HJebbour (`GoldenGateExt` theme)
