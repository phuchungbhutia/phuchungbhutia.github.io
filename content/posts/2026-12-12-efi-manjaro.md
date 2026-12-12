---
title: "How to Clean Up EFI Boot Entries on Manjaro Linux"
date: "2026-12-12"
categories: ["Linux", "System Administration", "Dual Boot"]
tags: ["Manjaro", "UEFI", "EFI", "GRUB", "Windows", "Acer"]
description: "A comprehensive guide to auditing, cleaning, and repairing UEFI boot entries and fixing stubborn OEM boot records on Manjaro Linux."
---
# How to Clean Up EFI Boot Entries on Manjaro Linux

If you dual-boot Manjaro Linux with Windows, or if you have been distro-hopping on the same drive, your UEFI boot menu eventually turns into a graveyard. You end up with phantom entries from operating systems you deleted months ago, duplicate Windows Boot Manager records, and vendor-specific ghosts like Linpus lite on Acer laptops that stubbornly reappear every single time you reboot.

Cleaning this up takes five minutes from a Manjaro terminal, provided you understand how the EFI System Partition (ESP) and UEFI NVRAM interact. Delete the wrong record, and Windows refuses to boot; delete only the NVRAM record without touching the disk, and your motherboard recreates the dead entry on the next power cycle.

Here is the complete technical guide to auditing, cleaning, and repairing UEFI boot entries from Manjaro Linux, including exact commands, real efibootmgr diagnostics, and recovery steps if you accidentally delete the wrong Windows boot record.

## Why Dead EFI Entries Keep Coming Back

Before running any commands, it helps to understand why UEFI boot entries live in two separate places:

- **The EFI System Partition (ESP):** A small FAT32 partition (usually mounted at `/boot/efi` in Manjaro) that holds actual `.efi` bootloader binaries inside `/boot/efi/EFI/`.
- **Motherboard NVRAM:** Non-volatile memory on your motherboard that stores the boot menu order (`BootOrder`) and pointers (`Boot0000`, `Boot0001`, etc.) telling the firmware which `.efi` file to execute.

On many OEM laptops, especially Acer and Lenovo machines running InsydeH2O firmware, the UEFI scans `/boot/efi/EFI/Boot/` during POST. If it finds `grubx64.efi` sitting in that fallback directory, it automatically registers a generic Linpus lite entry in NVRAM, even if you already deleted it with `efibootmgr`. To clean it permanently, you have to remove the trigger binary on the partition and clear the NVRAM variable.

## Step 1: Audit Your EFI Partition and NVRAM Entries

Open a terminal in Manjaro and inspect both layers before changing anything.

### 1. Check the EFI Directory Structure

List the folders inside your EFI System Partition:

```bash
sudo ls -la /boot/efi/EFI
```

*(Note: On some custom setups using systemd-boot, the ESP is mounted at `/efi` instead of `/boot/efi`.)*

You will typically see output like this:

```text
drwx------ 5 root root 16384 Jan  1  1970 .
drwx------ 2 root root  8192 Nov  1 18:22 boot
drwx------ 2 root root  8192 Oct 27 20:44 Manjaro
drwx------ 4 root root  8192 Oct 27 22:58 Microsoft
drwx------ 2 root root  8192 Oct 27 15:26 tools
```

- **`Manjaro`**: Active Manjaro GRUB bootloader. Do not delete.
- **`Microsoft`**: Active Windows Boot Manager files. Do not delete if you dual-boot Windows.
- **`boot` (or `Boot`)**: The UEFI fallback directory. Keep `bootx64.efi`, though extra files inside here often trigger phantom entries.
- **Old OS folders** (e.g., `ubuntu`, `fedora`, `pop`, `debian`): Safe to remove if those operating systems are gone.

### 2. Inspect UEFI NVRAM Entries

Run `efibootmgr` with no flags to see every boot entry registered in your motherboard firmware:

```bash
efibootmgr
```

Look closely at a real-world dual-boot output from an Acer Aspire laptop:

```text
BootCurrent: 0008
Timeout: 0 seconds
BootOrder: 0003,0008,0000,0001,2001,2002,2003
Boot0000  Windows Boot Manager HD(1,GPT,78ef2ccb-b7fc-4cc9-8085-a0e75f1a9a7b,0x800,0x82000)/\EFI\Microsoft\Boot\bootmgfw.efi
Boot0001  Linpus lite          HD(1,GPT,78ef2ccb-b7fc-4cc9-8085-a0e75f1a9a7b,0x800,0x82000)/\EFI\Boot\grubx64.efiRC
Boot0003  Windows Boot Manager HD(1,GPT,78ef2ccb-b7fc-4cc9-8085-a0e75f1a9a7b,0x800,0x82000)/\EFI\Microsoft\Boot\bootmgfw.efi57494e444f57530001000000880000007800...
Boot0008* Manjaro              HD(1,GPT,78ef2ccb-b7fc-4cc9-8085-a0e75f1a9a7b,0x800,0x82000)/\EFI\Manjaro\grubx64.efi
Boot2001* EFI USB Device       RC
Boot2002* EFI DVD/CDROM        RC
Boot2003* EFI Network          RC
```

Notice three critical details in that output:

- **`BootCurrent: 0008`**: You are currently booted into `Boot0008` (Manjaro). Never delete your active `BootCurrent` entry unless you intend to replace it immediately.
- **`Boot0001 Linpus lite`**: Points directly to `\EFI\Boot\grubx64.efi`. That file is what causes Acer firmware to keep recreating Linpus lite.
- **Duplicate Windows Boot Manager entries (`Boot0000` and `Boot0003`)**: One is the genuine active OEM entry, and the other is a stale or mismatched entry left behind by a Windows update or installer. On Acer laptops, `Boot0000` is often the real entry even when `Boot0003` carries extra hex data. We cover how to recover if you delete the wrong one in Step 4.

## Step 2: Remove Dead OS Folders and the Linpus lite Trigger File

### 1. Delete Leftover Distro Directories

If you have folders from uninstalled Linux distributions (such as `ubuntu` or `debian`), remove them cleanly:

```bash
sudo rm -rf /boot/efi/EFI/<old-os-folder>
```

Verify they are gone:

```bash
sudo ls -la /boot/efi/EFI
```

### 2. Stop Acer Linpus lite from Regenerating

Inspect `/boot/efi/EFI/Boot` (case-insensitive on FAT32, so `/boot/efi/EFI/boot` works identically):

```bash
sudo ls -la /boot/efi/EFI/Boot
```

If you see `grubx64.efi` inside `/boot/efi/EFI/Boot/`, remove it. Manjaro real bootloader lives safely inside `/boot/efi/EFI/Manjaro/grubx64.efi`, so deleting the stray copy in `Boot/` will not affect Manjaro:

```bash
sudo rm /boot/efi/EFI/Boot/grubx64.efi
```

Leave `bootx64.efi` untouched in that folder.

## Step 3: Delete Unwanted NVRAM Entries and Set BootOrder

### 1. Delete the Stale Entries

Use `sudo efibootmgr -b <HEX_ID> -B` to delete entries by their 4-digit hexadecimal number. For example, to remove `Boot0001` (Linpus lite) and `Boot0003` (the duplicate Windows entry):

```bash
sudo efibootmgr -b 0001 -B
sudo efibootmgr -b 0003 -B
```

Each command immediately prints the updated NVRAM table so you can verify the entry is gone.

### 2. Reorder Boot Priority

Set Windows (`0000`) to boot first, followed by Manjaro (`0008`) and standard hardware fallbacks (`2001,2002,2003`):

```bash
sudo efibootmgr -o 0000,0008,2001,2002,2003
```

Verify that the `BootOrder:` line now reads:

```text
BootOrder: 0000,0008,2001,2002,2003
```

## Step 4: Troubleshooting: What If You Deleted the Wrong Windows Entry?

It is very common when cleaning duplicate Windows Boot Manager records to delete the working entry (`Boot0000`) and keep the broken one (`Boot0003`), leaving Windows unbootable on reboot. Because Windows actual bootloader binary (`bootmgfw.efi`) is still sitting safely on your EFI partition, you can rebuild the NVRAM entry from Manjaro in 60 seconds.

### 1. Find Your EFI Partition Disk and Number

Run `findmnt` to check the exact block device mounted at `/boot/efi`:

```bash
findmnt -no SOURCE /boot/efi
```

- If it outputs `/dev/nvme0n1p1`, your disk is `/dev/nvme0n1` and your partition number is `1`.
- If it outputs `/dev/sda1`, your disk is `/dev/sda` and your partition number is `1`.

Confirm the Windows EFI binary exists on disk:

```bash
sudo ls -la /boot/efi/EFI/Microsoft/Boot/bootmgfw.efi
```

### 2. Delete the Broken Entry and Recreate a Clean One

First, remove the broken Windows entry (e.g., `0003`):

```bash
sudo efibootmgr -b 0003 -B
```

Next, create a fresh Windows Boot Manager entry pointing to `\EFI\Microsoft\Boot\bootmgfw.efi` (adjust `-d` and `-p` if your `findmnt` output differed):

```bash
sudo efibootmgr -c -d /dev/nvme0n1 -p 1 -L "Windows Boot Manager" -l '\EFI\Microsoft\Boot\bootmgfw.efi'
```

`efibootmgr` automatically creates `Boot0000* Windows Boot Manager` and places it at the front of `BootOrder`.

## Step 5: Configure GRUB as a Dual-Boot Safety Net

Even with Windows set as the default in UEFI, enabling `os-prober` in Manjaro GRUB ensures you can always boot Windows from GRUB, and lets you pick which OS boots by default if your motherboard ignores `BootOrder` changes.

### 1. Enable os-prober in /etc/default/grub

Manjaro disables `os-prober` by default for security reasons. Uncomment `GRUB_DISABLE_OS_PROBER=false`:

```bash
sudo sed -i 's/^#GRUB_DISABLE_OS_PROBER=false/GRUB_DISABLE_OS_PROBER=false/' /etc/default/grub
```

Verify the line is active:

```bash
grep OS_PROBER /etc/default/grub
```

### 2. Choose How GRUB Selects Your Default OS

If you boot through GRUB and want Windows selected automatically, open `/etc/default/grub`:

```bash
sudo nano /etc/default/grub
```

Update `GRUB_DEFAULT` using one of two approaches:

- **Option A: Strict Windows Default:** Set `GRUB_DEFAULT` to the exact title printed by `update-grub` (usually `"Windows Boot Manager (on /dev/nvme0n1p1)"`):
```text
GRUB_DEFAULT="Windows Boot Manager (on /dev/nvme0n1p1)"
```
- **Option B: Remember Last Booted OS (Recommended with grub-btrfs):** Keep `GRUB_DEFAULT=saved` and ensure `GRUB_SAVEDEFAULT=true` is uncommented so GRUB remembers whichever OS you picked last:
```text
GRUB_DEFAULT=saved
GRUB_SAVEDEFAULT=true
```

Save with `Ctrl + O`, press `Enter`, and exit with `Ctrl + X`.

### 3. Regenerate GRUB

Apply the configuration:

```bash
sudo update-grub
```

Look for the confirmation line in the terminal output:

```text
Found Windows Boot Manager on /dev/nvme0n1p1@/EFI/Microsoft/Boot/bootmgfw.efi
```

## Extra Fixes for Stubborn OEM Firmware (Acer and Lenovo)

If your laptop ignores `efibootmgr -o` on reboot and keeps booting into Manjaro or resetting `BootOrder`:

1. **Change the Order Directly in BIOS/UEFI:** Reboot and press `F2` (or choose **UEFI Firmware Settings** from the GRUB menu), open the **Boot** tab, and use `F5` or `F6` to move Windows Boot Manager above manjaro. Save with `F10`.
2. **Unlock Grayed-Out BIOS Boot Options (Acer):** If Acer UEFI locks the Boot priority list, go to the **Security** tab, set a temporary **Supervisor Password**, return to the **Boot** tab to reorder the entries, save with `F10`, and then clear the Supervisor Password on the next boot.
3. **Enable the F12 One-Time Boot Menu:** While inside the BIOS **Main** tab, set **F12 Boot Menu** to `Enabled`. That lets you boot straight into Windows every day while tapping `F12` at the Acer logo whenever you want to launch Manjaro.

## References
Manjaro Linux Wiki: GRUB and UEFI Bootloaders
https://wiki.manjaro.org/index.php/GRUB/Restore_the_GRUB_Bootloader

systemd-boot Documentation
https://systemd.io/BOOT/
