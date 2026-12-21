# Unofficial TWRP Recovery for OPPO A12 (CPH2083 / OP4BFB)

An unofficial build of **TWRP 3.7.0_9-1** for the **OPPO A12 (CPH2083 / OP4BFB)**, powered by MediaTek MT6765 (Helio P35).

> [!WARNING]
> This is an unofficial, community-built recovery. It is **not** affiliated with or endorsed by TeamWin, OmniROM, or OPPO. Flashing custom recovery will trip your device's verified boot state (Orange State). Use at your own risk and make a full backup first.

## Download

- **[recovery.img](recovery.img)** — ready-to-flash TWRP image (28.9 MB)
- GitHub Releases: see the **Releases** tab for the same image and release notes
- SHA-256: `6463539c2a9884787dbb98868fa36936753b4ba7ecd4887718ea56eaa2bd2da3`

## Device Information

| | |
|---|---|
| Device | OPPO A12 |
| Models | CPH2083 / OP4BFB |
| SoC | MediaTek MT6765 (Helio P35) |
| Architecture | ARM64 (A-only, non-dynamic partitions) |
| Stock OS | ColorOS 6.1.2 (Android 9) |
| Recovery partition | 64 MB (`mmcblk0p2`) |
| TWRP version | 3.7.0_9-1 |

## What Makes This Build Work

The device tree in this repository is based on the community TWRP tree for this device. Two issues had to be addressed to get a booting recovery:

1. **Stock recovery kernel + DTBO**
   The kernel produced by the original tree crashes in the display driver (`invalid lcm handle (null)` in `primary_display_setbacklight` / `_cmdq_insert_wait_frame_done_token_mira`) as soon as TWRP writes the backlight brightness, causing an instant kernel panic and boot loop.
   This project uses the **stock ColorOS recovery kernel and DTBO** (extracted from the device's stock recovery image), which initializes the display correctly on this hardware. They are included under `prebuilt/`.

2. **SELinux permissive init**
   The TWRP `init` binary built from the TWRP 9.0 minimal manifest forces SELinux into enforcing mode during first-stage init (`enforcing=1 old_enforcing=0`), after which its own re-exec/restorecon path fails and init dies, rebooting the device.
   The release image has a 4-byte patch applied to `init` that skips the `security_setenforce(true)` call so SELinux remains permissive, matching the `androidboot.selinux=permissive` boot command line. The GitHub Actions workflow applies the equivalent fix at source level before building.

## Working

- TWRP UI and touchscreen
- USB ADB in recovery
- Mounting `/system`, `/vendor`, `/data`, `/cache`
- Backup and restore
- Flashing ZIPs and partition images
- MTP, screenshots, OTG (from the original device tree)

## Known Issues

- Userdata decryption is **not** working.
- Because this device has no fastboot, installation must be done through BROM (`mtkclient`) or a root shell/TWRP `dd`.
- If the phone always boots back into recovery after using "Reboot system", clear the boot-recovery flag in the `para` partition (Restore a clean `para`, or flash/re-save a clean `para` dump) and reboot.
- Tested with **Project Sakura 5.1 (Android 11)** as the installed ROM.

## Requirements

- Unlocked bootloader and AVB/verity disabled. On this MT6765 device this is done with `mtkclient` via BROM:
  - `python mtk.py da seccfg unlock`
  - `python mtk.py da vbmeta 3`
- A backup of your partitions (`boot`, `recovery`, `para`, `boot_para`, etc.) is strongly recommended.

## Installation

The OPPO A12 has **no fastboot mode**. Choose one of these methods:

### Method 1: BROM / mtkclient (recommended for first install)

1. Power the phone off.
2. Hold **Volume Up + Volume Down** while connecting USB to the PC until the device is detected in BROM mode (`0e8d:0003`).
3. Flash the recovery partition:

```bash
python mtk.py w recovery recovery.img
```

4. Reboot the device. To enter recovery from Android: `adb reboot recovery`.

### Method 2: From a root shell or TWRP

```bash
dd if=recovery.img of=/dev/block/by-name/recovery bs=4096
sync
```

### Entering Recovery

- From Android: `adb reboot recovery`
- From power-off: hold the appropriate key combo (Volume Up/Power) or use `adb reboot recovery` from a booted system.

## Building

This repository can rebuild the recovery through GitHub Actions (**Actions → Recovery Builder → Run workflow**). The workflow:

1. Syncs the TWRP 9.0 minimal manifest.
2. Clones this device tree.
3. Patches `system/core/init/selinux.cpp` so `IsEnforcing()` returns false.
4. Builds `recovery.img` using the prebuilt stock recovery kernel and DTBO.
5. Uploads the resulting image as a workflow artifact.

The device tree itself lives in the repository root (`BoardConfig.mk`, `omni_CPH2083.mk`, `recovery/`, `prebuilt/`, `recovery.fstab`, etc.).

## Credits

- **[KAGA-KOKO/android-recovery-OP4BFB](https://github.com/KAGA-KOKO/android-recovery-OP4BFB)** — original TWRP device tree for the OPPO A12 (CPH2083)
- **TWRP / OmniROM** — minimal manifest and recovery sources
- **SebaUbuntu's TWRP device tree generator** — original board configuration headers
- **mtkclient** — MediaTek BROM flashing tool used to unlock and flash this device

## Disclaimer

This software is provided "as is", without warranty of any kind. You are responsible for any damage to your device or data loss that may result from flashing or using this recovery.
