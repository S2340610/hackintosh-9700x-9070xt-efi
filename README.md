# OpenCore EFI: Ryzen 7 9700X (AM5) + Radeon RX 9070 XT on macOS Tahoe 26.6.2

A working OpenCore EFI for an AM5 desktop with an **RDNA 4 Radeon RX 9070 XT**, with **Metal 3 acceleration**,
sleep/wake, and the fixes needed for a clean desktop.

<p align="center"><img src="images/about-this-mac.png" alt="About This Mac: Ryzen 7 9700X, Radeon RX 9070 XT 16 GB, macOS Tahoe 26.6.2" width="420"></p>

**Serial numbers and Wi-Fi credentials have been removed.** You must generate your own SMBIOS (see below)
and enter your own Wi-Fi networks before using it.

## Hardware

| Part | Details |
|---|---|
| CPU | AMD Ryzen 7 9700X (AM5) |
| GPU | AMD Radeon RX 9070 XT (Navi 48, `1002:7550`) |
| Board | MSI AM5 |
| RAM | 16 GB |
| Ethernet | Realtek RTL8125 (2.5 GbE) |
| Wi-Fi / BT | MediaTek MT7922: Wi-Fi via AirportMtkWlan, Bluetooth via [SimpleMtkBtFw](https://github.com/flxxxxddd/SimpleMtkBtFw) (+ BlueToolFixup) |
| Display | 2560x1600 over DisplayPort |

## Software

| | Version |
|---|---|
| macOS | Tahoe 26.6.2 (25G83) |
| OpenCore | 1.0.8 (DEBUG build) |
| SMBIOS | MacPro7,1 |
| GPU driver | [AMDRadeonRDNA4](https://github.com/RX4Darwin/AMDRadeonRDNA4.kext) 0.5.3 |

## What works

- Metal 3 acceleration on the RX 9070 XT (via AMDRadeonRDNA4 + its user-space package)
- 16 GB VRAM, hardware video decode
- Sleep and wake
- Ethernet, Wi-Fi, Bluetooth, USB
- Booting from the internal SSD's EFI partition (`LauncherOption = Full` registers OpenCore in the firmware boot list)

## Known limitations

- **Refresh rate**: stock 0.5.3 offers only the 60 Hz boot mode on this 2560x1600 240 Hz panel (its 240 Hz mode needs DSC, which the driver
  only supports on 4K; see [issue #107](https://github.com/RX4Darwin/AMDRadeonRDNA4.kext/issues/107)). The kext in this repo is 0.5.3 **rebuilt
  with a local patch** ([patches/](patches/rdna4-0.5.3-2560x1600-100-120hz.patch)) that adds reduced-blanking 2560x1600 **100 and 120 Hz** modes
  and their display-timing tables. 144 Hz was tried (2640x1656 total, 629.5 MHz) and showed a garbled picture on this panel, so it is left out.
  Untested on other panels; to go back to stock, replace the kext with the one from the official 0.5.3 release.

## Boot-args

```
keepsyms=1 debug=0x100 amfi_get_out_of_my_way=0x1 rdna4-uclk=1187 rdna4-pvcursor=0
```

| Boot-arg | Why |
|---|---|
| `amfi_get_out_of_my_way=0x1` | Required by AMDRadeonRDNA4: lets WindowServer load the unsigned Metal driver bundle. |
| `rdna4-uclk=1187` | Holds the memory clock at 1187 MHz. Fixes **flickering horizontal stripes** caused by memory clock switches under the display (workaround from [issue #104](https://github.com/RX4Darwin/AMDRadeonRDNA4.kext/issues/104)). Costs some idle power. |
| `rdna4-pvcursor=0` | No hardware cursor (WindowServer draws the pointer). Fixes **coloured blocks around the mouse pointer after wake from sleep**: the cursor sprite in VRAM is not cleared after the card powers back up. |
| `keepsyms=1 debug=0x100` | Readable panic logs. |

Remove `-v` from boot-args to hide verbose text (already removed here). If a boot hangs, add `rdna4-off=1` in the picker to start without the GPU driver.

## Required settings

- **SIP**: `csr-active-config` = `03000000` (Filesystem Protections off). Without it the Metal driver bundle cannot be installed or loaded.
- **SecureBootModel**: `Disabled`.
- **ResizeAppleGpuBars**: `0` here. If you enable Resizable BAR in the BIOS, keep this at `10` or lower, or macOS gets no desktop.
- **BIOS**: Above 4G Decoding on, CSM off. Enabling *Memory Context Restore* shortens the AM5 boot (RAM training).

## Setup

1. **Generate your own SMBIOS** for `MacPro7,1` with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and fill in
   `PlatformInfo > Generic`: `SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM` (your NIC's MAC address).
   They are blank in this repo on purpose.
2. **Wi-Fi (Intel)**: edit `EFI/OC/Kexts/itlwm.kext/Contents/Info.plist` and replace the `YOUR_WIFI_SSID` /
   `YOUR_WIFI_PASSWORD` placeholders under `WiFiConfig`, or delete the unused entries.
3. **USB map**: `UTBDefault.kext` is a temporary map. Build your own with [USBToolBox](https://github.com/USBToolBox/tool).
4. Copy the `EFI` folder to your EFI partition (or a FAT32 USB stick).
5. After the first macOS boot, install the GPU driver's user-space package **of the same release as the kext**:
   `AMDRadeonRDNA4-0.5.3.pkg` from the [v0.5.3 release](https://github.com/RX4Darwin/AMDRadeonRDNA4.kext/releases/tag/v0.5.3)
   (`sudo installer -pkg AMDRadeonRDNA4-0.5.3.pkg -target /`), then reboot. SIP Filesystem Protections must already be off
   (i.e. you must have booted once with `csr-active-config = 03000000`), or the install fails with "Operation not permitted".

## Credits

- [Acidanthera](https://github.com/acidanthera): OpenCore, Lilu, VirtualSMC, NVMeFix, RestrictEvents, BlueToolFixup
- [RX4Darwin/AMDRadeonRDNA4.kext](https://github.com/RX4Darwin/AMDRadeonRDNA4.kext) (BSD-3-Clause): the RDNA 4 driver
- [OpenIntelWireless](https://github.com/OpenIntelWireless): itlwm, IntelBluetoothFirmware, IntelBTPatcher
- [USBToolBox](https://github.com/USBToolBox), [LucyRTL8125Ethernet](https://github.com/Mieze/LucyRTL8125Ethernet),
  AirportMtkWlan, AppleMCEReporterDisabler

Each component keeps its own license. Use at your own risk.

## Bluetooth (MediaTek MT7922)

Works with SimpleMtkBtFw 1.1.0 + SimpleMtkBtPatcher + BlueToolFixup (Lilu first) and the two NVRAM keys from its README.
Two things were needed on this board:
- **USB map**: the main xHCI controller (`XH00`) only exposes 15 ports in macOS and the card's Bluetooth (`0e8d:0616`) is on port 17, so it was
  invisible. `UTBMap.kext` (built with USBToolBox in Windows) replaces the placeholder map. It drops the MSI Mystic Light port to make room.
- **USB ID**: SimpleMtkBtFw 1.1.0 only matches `0e8d:0608`; a `0e8d:0616` personality was added to its Info.plist.
If Bluetooth vanishes after a reboot, power the PC off completely for ~30 s (the card can stay wedged).
