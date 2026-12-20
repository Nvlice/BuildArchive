# 001 · B550M / Ryzen 5 5600

[中文版](../../zh-CN/001-b550m-ryzen-5600/README.md)

[Back to build archive](../README.md)

**macOS boots. Basic Metal rendering and short H.264 and HEVC hardware decoding tests passed. Wi-Fi lost internet access after wake. Retest with Power Nap disabled.**

## Hardware inventory

Collected from the running macOS system on 2026-12-20. Device names and driver versions come from system reports. See the test results below.

| Component | Model or version | Notes |
| --- | --- | --- |
| Motherboard | B550M (owner supplied) | Manufacturer and exact model unconfirmed |
| BIOS / UEFI | American Megatrends | Board BIOS version and settings changes unconfirmed |
| CPU | AMD Ryzen 5 5600 | 6 cores, 12 threads, reported at 3.5 GHz |
| Integrated GPU | None detected | Only the discrete GPU appears in the report |
| Discrete GPU | NVIDIA GeForce RTX 5060 Ti | 8 GB, PCI ID `10DE:2D04` |
| Memory | 16 GB DDR4 | 2 × 8 GB at a reported 3600 MHz, one module each in channels A and B |
| NVMe 1 | YMTC PC411-512GB-B | Firmware YM360362, 8.0 GT/s link |
| NVMe 2 | WD_BLACK SN7100 1TB | Firmware 7615M0WD, 16.0 GT/s link |
| Ethernet | Realtek RTL8168H/8111H | PCIe Gigabit Ethernet, PCI ID `10EC:8168` |
| Wi-Fi | Realtek RTL8852CE | PCI ID `10EC:C852`, AirPort_RTW89 0.8.0, firmware 0.27.129.4 |
| Bluetooth | Reported as BCM_4350C2 | UART, physical controller model unverified |
| Analog audio | Realtek ALC897 | Front and rear jacks, rear output selected by default |
| Digital audio | NVIDIA HDMI/DP | System reports 8 channels |
| USB input | PX USB Entry Keyboard, EWEADN E11 | No trackpad detected |
| Display | H27T22S | 2560 × 1440 @ 144 Hz, reported as Thunderbolt/DisplayPort |

## System and boot configuration

- macOS 26.7.4 (25G429)
- OpenCore version variable: `DBG-109-2026-10-21`
- SMBIOS model: `MacPro7,1`. The reported firmware version `2094.80.5.0.0` does not identify the motherboard BIOS version.
- System Overview labels the CPU as an Intel Core i5. The table uses the model from `machdep.cpu.brand_string`.
- The display report lists NVMTL / NVK and Metal 4. See the basic rendering test below. Long-term stability remains unverified.

## Selected loaded kernel extensions

Versions come from `kmutil showloaded`. The repository does not include these binaries.

| Component | Version | Purpose |
| --- | --- | --- |
| Lilu | 1.7.3 | Kernel patching framework |
| VirtualSMC | 1.3.9 | SMC emulation |
| NVMeFix | 1.1.4 | NVMe power management |
| RealtekRTL8111 | 2.4.2 | Ethernet |
| com.rtw89.front, com.rtw89.driver | 0.8.0 | Wireless networking |
| RestrictEvents | 1.1.7 | System event handling |
| WhateverGreen | 1.7.2 | Graphics patches |
| NVRM, NVRMFB, NVAccel, NVRMAGDC | 3.4.1 | NullMoth graphics driver components |
| USBToolBox | 1.2.0 | USB port mapping support |

## Test results

Tests ran on this machine on December 18–20, 2026. Short video clips verified the decoding path and output frame count. Sustained playback frame rates remain unmeasured.

| Test | Result | Observations and actions |
| --- | --- | --- |
| Cold boot, restart and shutdown | Partially verified | macOS booted. Six shutdown stall reports on December 18 remain unexplained. Repeated power cycles are untested. |
| NVMe | Basic checks passed | YMTC PC411 is the system drive. Both drives reported SMART status Verified. No full-disk scans were run. |
| Display output | Confirmed | H27T22S at 2560 × 1440 @ 144 Hz. Actual animation frame rates remain unmeasured. |
| Metal rendering | Basic test passed | All 65,536 pixels read back from an offscreen triangle render matched expectations. See the icon issue below. |
| H.264 and HEVC | Hardware decoding passed | VideoToolbox required hardware decoding. Both codecs passed 1080p30 (30/30 frames) and 4K60 (120/120 frames). The hardware decoding flag was true in all tests. |
| VP9 and AV1 | Limited support | Creating a hardware-only VP9 session failed (-12906). The AV1 capability query returned false. No AV1 clip was tested. |
| Audio input and output | Untested | Check front and rear jacks, microphone and monitor audio individually. |
| Ethernet and Bluetooth | Untested | Verify wired transfers, Bluetooth pairing and reconnection after wake. |
| Wi-Fi | Works in daily use | 5 GHz, 80 MHz, two spatial streams. After reconnecting, all three gateway probes and HTTPS access succeeded. |
| USB ports and speeds | Untested | Keyboard and mouse detected. Check speed and detection after sleep on each port. |
| Sleep and wake | Issue observed | Manual sleep and wake worked, but Wi-Fi once showed a connection without internet access. |
| Power management | Settings verified | December 20 AC settings were `hibernatemode 0`, `powernap 0`, `womp 0`, `tcpkeepalive 1`, `sleep 0`, `displaysleep 0`, `disksleep 10`. Power consumption was not measured. |

## Troubleshooting and updates

| Date | Issue or change | Action | Retest result |
| --- | --- | --- | --- |
| 2026-12-18 | Initial VideoToolbox test returned -12902 | Skipped the initial marker without a format description and created the session from a valid video sample. | H.264 and HEVC hardware decoding passed without changing drivers. |
| 2026-12-18 | Purple ghosting on the Find My icon in the Apps panel | Compared the original icon, registered Find My and Podcasts again, then restarted icon services and Spotlight. | Ghosting persisted. Spotlight logged NVMTL texture write warnings. A standalone texture test passed. The cause remains unclear. |
| 2026-12-19 | Wi-Fi lost internet access after wake. Logs showed DHCP lease termination and IPv4 address removal. | Toggling Wi-Fi restored access. Power Nap was then disabled as a separate change. | Confirmed the setting on December 20. Whether this prevents recurrence remains unknown. |

On the next manual sleep and wake cycle, preserve the failure state before reconnecting. Check the Wi-Fi link, DHCP lease, default gateway, DNS and proxy connectivity in that order.
