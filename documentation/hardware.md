# Hardware Identification

## System

The machine selected for this project is an HP ProBook 450 G6.

## Specifications

| Component | Specification |
|---|---|
| CPU | Intel Core i5-8265U |
| CPU Cores / Threads | 4 / 8 |
| RAM | 16 GB DDR4 |
| Storage | Micron 256 GB NVMe SSD |
| Wireless Adapter | Intel Wireless-AC 9560 160MHz |
| BIOS | R71 Ver. 01.33.00 |
| BIOS Date | June 27, 2025 |

## Storage Identification

The Gentoo Live Environment was used to identify the internal storage devices.

Command:

```bash
lsblk -o NAME,SIZE,MODEL,TRAN
```

Results:

- `/dev/sda` — 57.6 GB USB installation media.
- `/dev/nvme0n1` — 238.5 GB Micron internal NVMe SSD.

The internal SSD was confirmed as the target for the Gentoo installation.

## Notes

Hardware identification was completed before modifying the internal SSD to avoid accidentally selecting the USB installation media.
