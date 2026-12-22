# BIOS and UEFI Configuration

## System Information

- Laptop: HP ProBook 450 G6
- BIOS Version: R71 Ver. 01.33.00
- BIOS Date: June 27, 2025

## Boot Configuration

The BIOS was configured for a UEFI-based Gentoo installation.

| Setting | Configuration |
|---|---|
| USB Storage Boot | Enabled |
| Legacy Support | Disabled |
| Secure Boot | Disabled |

## Why These Settings?

**UEFI:** Modern firmware interface used to initialize hardware and start the operating system.

**Legacy Support:** Allows older BIOS-style booting. Disabled to use UEFI boot.

**Secure Boot:** Disabled for compatibility with the standard Gentoo installation media and the planned bootloader configuration.

**USB Storage Boot:** Allows the laptop to boot from the Gentoo installation USB.

## Verification

After saving the BIOS configuration, the laptop was restarted and the settings were double-checked.

Settings were confirmed.

## Result

The HP ProBook successfully booted the Gentoo installation media through UEFI.
