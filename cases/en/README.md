# Hackintosh build archive

[Simplified Chinese](../zh-CN/README.md)

| ID | Recorded | Board | CPU | GPU | macOS | Status |
| --- | --- | --- | --- | --- | --- | --- |
| [001](001-b550m-ryzen-5600/README.md) | 2026-12-20 | B550M | Ryzen 5 5600 | RTX 5060 Ti 8 GB | 26.7.4 | Basic rendering and H.264 / HEVC hardware decoding passed. Retest Wi-Fi after wake. |

## Add a machine

1. Copy the [English template](_template/README.md) and [Chinese template](../zh-CN/_template/README.md) into matching directories under `cases/en/` and `cases/zh-CN/`. Use the same folder name in both languages, such as `002-board-cpu`. Give each machine a unique ID even if the hardware matches.
2. Update both README files and their language links. Record hardware and test results. Leave unchecked items marked “Untested”.
3. Link the ID in both indexes. For upgrades, append the date, changes and retest results to both existing records.

Remove customer details, serial numbers, UUIDs, MLB, ROM and MAC addresses from files and screenshots before committing. Each build preserves its own hardware snapshot independently of the [current machine inventory](../../docs/hardware.md).
