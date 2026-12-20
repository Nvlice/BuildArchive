# Hardware inventory

Collected from the running macOS system on 2026-12-20. Device names and driver versions come from system reports. See the [test log](testing.md) and [Build 001](../cases/en/001-b550m-ryzen-5600/README.md) for detailed results.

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
| Ethernet | Realtek RTL8168H/8111H | PCIe Gigabit Ethernet, device ID `0x8168` |
| Wi-Fi | Realtek RTL8852CE | AirPort_RTW89 0.8.0 |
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
- The display report lists NVMTL / NVK and Metal 4. This inventory alone does not verify graphics acceleration or stability.

## Selected loaded kernel extensions

Versions come from `kmutil showloaded`. The repository does not include these binaries.

| Component | Version | Purpose |
| --- | --- | --- |
| Lilu | 1.7.3 | Kernel patching framework |
| VirtualSMC | 1.3.9 | SMC emulation |
| NVMeFix | 1.1.4 | NVMe power management |
| RealtekRTL8111 | 2.4.2 | Ethernet |
| com.rtw89.front, com.rtw89.driver | 0.8.0 | Wireless networking |
