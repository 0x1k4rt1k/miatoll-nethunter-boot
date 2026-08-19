# Miatoll NetHunter Boot Image

Magisk-patched NetHunter boot image for Xiaomi Miatoll devices.

## Features

This boot image contains a custom kernel with the following Bluetooth
features enabled:

- Bluetooth Classic / BR-EDR
- Bluetooth RFCOMM
- RFCOMM TTY
- Bluetooth HCI UART
- HCI UART H4

## Tested Configuration

- Device: Xiaomi Miatoll
- Android: 15
- Kernel: 4.14.336
- Architecture: ARM64

## Requirements

- Unlocked bootloader
- Magisk installed
- Working custom recovery such as OrangeFox
- A boot image matching your current ROM/build
- Original `boot.img` backup

## Installation

### Using the provided boot image

1. Download `new-boot.img` from the Releases section.
2. Make sure the image is intended for your exact device and ROM.
3. Boot into OrangeFox or another compatible recovery.
4. Select **Install → Install Image**.
5. Select `new-boot.img`.
6. Select the **Boot** partition.
7. Flash the image.
8. Reboot the device.

Do not wipe `/data`, `/system`, or `/vendor` just to install the kernel.

## Magisk Root

If you want to preserve or obtain Magisk root, patch the boot image with
Magisk before flashing.

### Patch the boot image

1. Copy the original `boot.img` from your current ROM to the phone.
2. Open the **Magisk** app.
3. Tap **Install**.
4. Select **Select and Patch a File**.
5. Select the boot image you want to patch.
6. Wait for Magisk to finish.
7. Copy the resulting `magisk_patched*.img` back to your computer.
8. Flash the patched image to the Boot partition using OrangeFox or
   another supported method.
9. Reboot.

### Important

If you are using the provided `new-boot.img`, it has already been modified
to contain the custom kernel. Do not replace it with the original boot
image after building the kernel.

If root is required, patch the modified boot image with Magisk and flash
the resulting `magisk_patched*.img`.

## Backup / Recovery

Before flashing any modified boot image:

1. Keep a copy of your original `boot.img`.
2. Make sure you can access recovery or fastboot.
3. If the device does not boot, restore the original boot image.

## Disclaimer

This is an unofficial custom boot image.

Flashing an incompatible boot image can cause the device to fail to boot
or enter a bootloop.

Only use this image if it matches your device and ROM configuration.

You are responsible for any damage caused by flashing this image.
