# BuildArchive

A personal archive of hardware builds, boot configurations, compatibility tests, and troubleshooting notes.

The current collection focuses on OpenCore and macOS. Each build record documents the hardware tested, what worked, and which issues still need investigation.

**This repository contains documentation and empty directories only.** Keep a working boot disk and test changes on a spare USB drive.

## Build records

Each machine has its own record in [English](cases/en/README.md) and [Simplified Chinese](cases/zh-CN/README.md). See the [B550M build](cases/en/001-b550m-ryzen-5600/README.md) or start with the [blank template](cases/en/_template/README.md).

## Getting started

1. Record the motherboard model, firmware versions and device IDs in the [hardware inventory](docs/hardware.md).
2. Use the [OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/) and [OpenCorePkg releases](https://github.com/acidanthera/OpenCorePkg/releases) to select components for your hardware. Record their versions.
3. Follow the layout below. Create a local configuration from the matching `Sample.plist`, check paths and load order, then run `ocvalidate` from the same release.
4. Boot from the spare USB drive and fill in the [test log](docs/testing.md). Verify the configuration before updating your everyday boot disk.

## File layout

| Path | Contents |
| --- | --- |
| EFI/BOOT/ | BOOTx64.efi for x86_64 |
| EFI/OC/ | OpenCore.efi and local config.plist |
| EFI/OC/ACPI/ | Compiled ACPI patches (.aml) |
| EFI/OC/Drivers/ | UEFI drivers |
| EFI/OC/Kexts/ | Kernel extensions (.kext) |
| EFI/OC/Resources/ | Optional graphical boot picker assets |
| EFI/OC/Tools/ | Optional UEFI tools |
| ACPI/Source/ | Editable .dsl sources kept outside the boot partition |

Skip the .gitkeep placeholders when deploying files.

## Before committing

Git ignores local config.plist files by default. To share a configuration, save a copy as EFI/OC/config.example.plist and remove SystemSerialNumber, MLB, SystemUUID, ROM and other personal identifiers. Review staged files, backups, screenshots and logs. Ignore rules do not apply to files Git already tracks.

## Disclaimer

This is an independent technical documentation project. It is not affiliated with, endorsed by, or sponsored by Apple Inc.

Results apply to the specific hardware and software versions documented in each record. Compatibility may vary. Review the applicable software licenses and back up your data before making changes.
