# Gentoo Kernel Installation and Filesystem Configuration

## Overview

This stage focused on installing the Linux kernel, generating the initial RAM filesystem (initramfs), and configuring the filesystem table (`/etc/fstab`).

The installation is being performed on an HP ProBook 450 G6 using Gentoo Linux AMD64 with OpenRC.

The goal was to prepare the system to boot from its internal NVMe SSD rather than relying on the Gentoo installation USB.

## 1. Kernel Installation

Instead of compiling a custom kernel from source, I chose the prebuilt Gentoo kernel package.

This approach reduces installation time while still providing a working Linux kernel.

### Package

`sys-kernel/gentoo-kernel-bin`

### Installation command

```bash
emerge --ask sys-kernel/gentoo-kernel-bin
```

Before installation, I used Portage's preview option to check the package and dependencies:

```bash
emerge -pv sys-kernel/gentoo-kernel-bin
```

The preview completed without dependency errors.

I also checked the installkernel package configuration:

```bash
emerge -pv sys-kernel/installkernel
```

The configured USE flags included:

```text
sys-kernel/installkernel dracut grub
```

Both options were recognized without errors.

- `dracut` enables integration with the Dracut initramfs generator.
- `grub` enables integration with GRUB.

## 2. Kernel Installation Verification

After installation completed, I inspected the boot directory:

```bash
ls -lh /boot
```

The directory contained the following items:

- `vmlinuz` — the Linux kernel image.
- `initramfs` — the initial RAM filesystem used during early boot.
- `System.map` — kernel symbol information.
- `grub` — the GRUB bootloader directory.

This confirmed that the kernel installation produced the expected boot-related files.

## 3. Disk and Partition Layout

The internal storage is a 256 GB Micron NVMe SSD, identified by Linux as:

```text
/dev/nvme0n1
```

The SSD was divided into two partitions:

| Partition | Purpose | Filesystem |
|---|---|---|
| `/dev/nvme0n1p1` | EFI boot partition | FAT32 |
| `/dev/nvme0n1p2` | Gentoo root filesystem | ext4 |

The filesystem UUIDs were obtained using:

```bash
lsblk -f
```

### Partition UUIDs

**EFI partition:**

```text
D85C-B787
```

**Root partition:**

```text
f4713599-8e3b-4271-ae9b-549d0b0d165f
```

UUIDs allow the system to identify partitions consistently without depending on device naming.

## 4. Configuring /etc/fstab

The filesystem table tells Linux which partitions to mount during startup.

The file was opened using:

```bash
nano /etc/fstab
```

The original Stage 3 configuration contained commented-out example entries for XFS and ext4. These were left in place because they were comments and did not represent active mount instructions.

The following active entries were added:

```text
UUID=f4713599-8e3b-4271-ae9b-549d0b0d165f / ext4 noatime 0 1
UUID=D85C-B787 /boot vfat defaults 0 2
```

### Explanation

**Root filesystem:**

```text
UUID=f4713599-8e3b-4271-ae9b-549d0b0d165f / ext4 noatime 0 1
```

- Identifies the Gentoo root partition.
- Mounts it at `/`.
- Uses the ext4 filesystem.
- `noatime` reduces unnecessary access-time updates.
- The final fields configure filesystem checking.

**EFI boot partition:**

```text
UUID=D85C-B787 /boot vfat defaults 0 2
```

- Identifies the EFI partition.
- Mounts it at `/boot`.
- Uses the FAT filesystem.
- `defaults` applies standard mount options.
- The final fields configure filesystem checking.

## 5. Verification

After saving the file, I checked its contents:

```bash
cat /etc/fstab
```

Then I checked the mount configuration:

```bash
findmnt --verify --verbose
```

The verification completed without errors or warnings.

This confirmed that the filesystem table could be interpreted correctly.

## 6. Troubleshooting and Recovery

During the installation process, the laptop battery ran out of power, causing the system to shut down unexpectedly.

After charging the laptop, I booted the Gentoo installation USB again.

The internal SSD partitions were checked using:

```bash
lsblk -f
```

The root and EFI partitions were remounted:

```bash
mount /dev/nvme0n1p2 /mnt/gentoo
mount /dev/nvme0n1p1 /mnt/gentoo/boot
```

The virtual filesystems were reconnected:

```bash
mount --types proc /proc /mnt/gentoo/proc
mount --rbind /sys /mnt/gentoo/sys
mount --rbind /dev /mnt/gentoo/dev
mount --rbind /run /mnt/gentoo/run
```

The Gentoo installation was accessed again:

```bash
chroot /mnt/gentoo /bin/bash
source /etc/profile
export PS1="(gentoo) $PS1"
```

The installation was able to resume without starting over.

This provided useful experience with mounting filesystems, entering a chroot environment, and recovering an interrupted Linux installation.

## 7. Current Progress

Completed:

- [x] Gentoo Stage 3 extracted.
- [x] Portage repository synchronized.
- [x] OpenRC profile selected.
- [x] Timezone configured.
- [x] Locale generated and selected.
- [x] Prebuilt Gentoo kernel installed.
- [x] Initramfs generated.
- [x] Kernel and boot files verified.
- [x] Root and EFI UUIDs identified.
- [x] `/etc/fstab` configured.
- [x] Filesystem configuration verified.

Still to complete:

- [ ] Install and configure required hardware firmware.
- [ ] Configure networking for the Intel Wireless-AC 9560.
- [ ] Set hostname.
- [ ] Set root password.
- [ ] Install and configure GRUB for UEFI.
- [ ] Verify boot configuration.
- [ ] Boot Gentoo from the internal SSD.
- [ ] Verify hardware and networking after the first boot.

## Next Stage

The next stage will focus on hardware firmware, networking, and bootloader configuration.

The eventual goal is to boot directly into the Gentoo installation without relying on the USB installer.
