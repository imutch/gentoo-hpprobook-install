# Gentoo Stage 3 Installation

## 1. Overview

This stage involved downloading, verifying, and extracting the Gentoo Stage 3 base system onto the internal NVMe SSD of the HP ProBook 450 G6.

Stage 3 provides the foundational Gentoo userspace, including essential system utilities, libraries, configuration files, and the Portage package management environment.

The installation uses:
- **Distribution:** Gentoo Linux
- **Architecture:** AMD64
- **Init system:** OpenRC
- **Installation type:** Minimal command-line installation
- **Target mount point:** `/mnt/gentoo`

## 2. Downloading the Stage 3 Archive

Before downloading the archive, I navigated to the mounted Gentoo installation directory.

```bash
cd /mnt/gentoo
```

I downloaded the official Gentoo AMD64 OpenRC Stage 3 archive.

**Archive:**
`stage3-amd64-openrc-20261220T170102Z.tar.xz`

**Archive size:** 278,708,540 bytes (approximately 266 MiB).

The archive was obtained from the official Gentoo distribution server.

### Download command

```bash
wget https://distfiles.gentoo.org/releases/amd64/autobuilds/20261220T170102Z/stage3-amd64-openrc-20261220T170102Z.tar.xz
```

### Understanding the command

- `wget` downloads files from a specified URL.
- The URL identifies the exact Gentoo Stage 3 archive.
- The file was saved in `/mnt/gentoo` because that was the current working directory.

### Verification of downloaded file

I checked that the archive existed and that its size was consistent with the official listing.

```bash
ls -lh stage3-amd64-openrc-20261220T170102Z.tar.xz
```

The resulting file size was approximately 266 MiB.

## 3. Checksum Verification

Before extracting the archive, I verified its integrity using SHA-256.

Checksums provide a way to compare a downloaded file against a value published by its distributor. This helps detect corruption or unexpected modifications during download.

I downloaded the corresponding checksum file and ran:

```bash
sha256sum -c stage3-amd64-openrc-20261220T170102Z.tar.xz.sha256
```

### Result

```text
stage3-amd64-openrc-20261220T170102Z.tar.xz: OK
```

The archive passed the SHA-256 verification.

The checksum utility also reported 13 improperly formatted lines from other entries in the checksum file. The matching archive itself returned `OK`.

## 4. Extracting the Stage 3 Archive

After verification, I extracted the archive into the mounted Gentoo root filesystem.

### Extraction command

```bash
tar xpvf stage3-amd64-openrc-20261220T170102Z.tar.xz --xattrs-include='*.*' --numeric-owner
```

### Command breakdown

| Option | Purpose |
|---|---|
| `tar` | Archive management utility |
| `x` | Extract archive contents |
| `p` | Preserve file permissions |
| `v` | Display extracted filenames |
| `f` | Specify the archive file |
| `--xattrs-include='*.*'` | Preserve extended file attributes |
| `--numeric-owner` | Preserve numeric user and group ownership |

The extraction populated the mounted Gentoo root filesystem with the initial operating system files.

## 5. Why Stage 3 Matters

Stage 3 provides the initial foundation of a Gentoo installation.

Unlike installing a conventional preconfigured desktop operating system, Gentoo gives the administrator significant control over system configuration and software compilation.

This installation will eventually involve:
- Configuring the Portage package manager.
- Setting system-wide compilation options.
- Configuring the Linux kernel.
- Setting up UEFI boot functionality.
- Configuring wireless networking.
- Establishing system users and permissions.
- Configuring OpenRC services.
- Building a usable command-line operating system.

## 6. Skills Practiced

During this stage, I practiced:

- Navigating Linux directories using the terminal.
- Downloading files with `wget`.
- Understanding Linux filename and URL case sensitivity.
- Checking file sizes with `ls`.
- Understanding SHA-256 integrity verification.
- Using `sha256sum` to verify downloaded files.
- Extracting compressed archives with `tar`.
- Understanding Linux file permissions and ownership.
- Working with a mounted Linux root filesystem.

## 7. Troubleshooting and Lessons Learned

### URL case sensitivity

An initial download attempt returned a 404 error because the timestamp in the URL did not match the exact capitalization and characters in the official filename.

Linux filenames and URLs are case-sensitive. A lowercase character, uppercase character, or incorrect digit can result in a failed download.

**Lesson:** Copy filenames and URLs exactly instead of relying on visual assumptions.

### Checksum output

The checksum command returned `OK` for the Stage 3 archive but also reported improperly formatted lines for other entries in the checksum file.

**Lesson:** Identify the verification result for the exact archive being checked rather than interpreting unrelated formatting warnings as a failed verification.

## 8. Current Progress

- [x] Downloaded Gentoo AMD64 OpenRC Stage 3.
- [x] Confirmed archive size.
- [x] Verified SHA-256 checksum.
- [x] Extracted Stage 3 into the mounted root filesystem.

**Next milestone:** Configure Gentoo's Portage package manager and prepare the installed environment for the chroot process.

