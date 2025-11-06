**READ THESE INSTRUCTIONS COMPLETELY BEFORE STARTING**

Read through all steps carefully before beginning the flashing process. Ensure you have all prerequisites ready and understand each step. Flashing your device will erase all data.

---

_These instructions are for flashing Lineage 21 distributed as a base for Sailfish builds. Please use it only for these particular builds._

This build uses `fastboot` in fastbootD mode for flashing. **You must unlock the bootloader before proceeding.** Refer to your device's documentation for bootloader unlocking instructions.

### Prerequisites
- Unlocked bootloader
- USB cable for PC connection
- fastboot installed on your PC
- Stock firmware images (backup, in case of failure)
- Device charged

## Flashing Steps

### 1. Flash LineageOS Recovery
   
Run the following command on your PC:
```bash
fastboot flash recovery recovery.img
```
After flashing, reboot to recovery mode. You should see the LineageOS logo instead of the stock recovery.

### 2. Perform Factory Reset
   
In recovery, perform a full factory reset/wipe data.

### 3. Enter fastbootD Mode

From LineageOS recovery menu, select the option to enter **Fastboot**.

Your device is now in fastbootD mode. You will see FastbootD displayed on screen.

Verify you're in fastbootD mode:

```bash
fastboot getvar all
```

This should return all properties from the device.

### 4. Flash System Partitions
   
With your device in fastbootD mode, run these commands in sequence:

**First, flash vbmeta with disabled verification:**

```bash
   fastboot flash --disable-verity --disable-verification vbmeta vbmeta.img
```

**Then flash all required partitions:**

```bash
fastboot flash odm odm.img
fastboot flash product product.img
fastboot flash system_ext system_ext.img
fastboot flash system system.img
fastboot flash vendor vendor.img
fastboot flash vendor_dlkm vendor_dlkm.img
fastboot flash boot boot.img
fastboot flash vendor_boot vendor_boot.img
```
**Note:** We currently don't flash DTBO as we use the same DTBO as stock firmware. Later, when switching to source-built DTBO, it will need to be flashed as well.

### 5. Reboot

After all partitions have been flashed successfully, reboot the device:

```bash
fastboot reboot
```
It should boot into LineageOS.

### Troubleshooting

**Boot Loop Recovery:**
If you encounter a boot loop, you can interrupt it by:
- Keep USB cable plugged into your PC and hold Volume UP while the device reboots
- The device will enter fastboot mode (indicated by blue LED and blank screen)
- Unplug USB to shut down the device

If recovery fails, you may need to reflash stock firmware using newflasher or official Sony flash tools.

**Important:** Keep stock firmware images readily available before starting the flashing process.
