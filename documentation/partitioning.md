# SSD Partitioning

## Overview

The internal Micron NVMe SSD was prepared for a clean Gentoo Linux installation.

**Target drive:** `/dev/nvme0n1`

**Capacity:** 238.5 GB

## Previous Partition Layout

The SSD originally contained a Windows GPT partition layout:

- EFI System Partition
- Microsoft Reserved Partition
- Windows data partition
- Windows Recovery Partition

The existing partition table was removed to prepare the disk for Gentoo.

## New Partition Table

A new GPT partition table was created.

Command:

```bash
parted /dev/nvme0n1
```

Inside Parted:

```bash
mklabel gpt
```

## New Partition Layout

| Partition | Approximate Size | Purpose |
|---|---:|---|
| `/dev/nvme0n1p1` | 512 MiB | EFI System Partition |
| `/dev/nvme0n1p2` | Remaining space | Gentoo root filesystem |

Commands used:

```bash
mkpart "EFI" fat32 1MiB 513MiB
set 1 esp on
mkpart "Gentoo" ext4 513MiB 100%
```

## Understanding the Commands

- `parted`: Disk partitioning utility.
- `mklabel gpt`: Creates a new GPT partition table.
- `mkpart`: Creates a partition.
- `fat32`: Intended filesystem type for the EFI partition.
- `set 1 esp on`: Marks partition 1 as an EFI System Partition.
- `100%`: Uses the remaining disk space.

## Current Status

- [x] Existing Windows partition table removed
- [x] New GPT partition table created
- [x] EFI partition created
- [x] Gentoo root partition created
- [ ] Filesystems formatted
- [ ] Gentoo installed

**Important:** The partitions have been created but have not yet been formatted.

## Next Steps

The next stage is formatting the EFI and root partitions, followed by installing the Gentoo Stage 3 base system.
