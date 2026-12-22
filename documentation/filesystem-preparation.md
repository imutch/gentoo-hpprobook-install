# Filesystem Preparation and Mounting

## Overview

After creating the GPT partition layout, both partitions were formatted and mounted in the Gentoo Live Environment.

## Formatting

### EFI Partition

Device: `/dev/nvme0n1p1`

Filesystem: FAT32 (vfat)

Command:

```bash
mkfs.fat -F 32 /dev/nvme0n1p1
```

### Root Partition

Device: `/dev/nvme0n1p2`

Filesystem: ext4

Label: `gentoo-root`

Command:

```bash
mkfs.ext4 -L gentoo-root /dev/nvme0n1p2
```

## Mounting

The root filesystem was mounted first:

```bash
mount /dev/nvme0n1p2 /mnt/gentoo
```

The EFI mount directory was created:

```bash
mkdir -p /mnt/gentoo/boot
```

The EFI partition was then mounted:

```bash
mount /dev/nvme0n1p1 /mnt/gentoo/boot
```

## Verification

Command:

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
```

Confirmed mountpoints:

- Root: `/mnt/gentoo`
- EFI: `/mnt/gentoo/boot`

Both filesystems were verified successfully.

## Result

The internal SSD is formatted and mounted, ready for the Gentoo Stage 3 installation.
