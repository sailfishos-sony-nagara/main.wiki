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

## Getting the build

The images of Lineage OS 21 used as a base for this Sailfish OS port are distributed as assets of a dedicated release: [Lineage images](https://github.com/sailfishos-sony-nagara/main/releases/tag/0.1). Get the image for your phone (see [README](https://github.com/sailfishos-sony-nagara/main/blob/main/README.md) for the code names) and proceed with the flashing instructions.

## Flashing Steps

### 1. Flash LineageOS Recovery

Boot into fastboot mode:
- Switch off the phone
- Hold VolumeUp and insert USB cable. You should see LED turning blue

Run the following command on your PC:
```bash
fastboot flash recovery recovery.img
```

After flashing, reboot to recovery mode: 
```bash
fastboot reboot recovery
```

You should see the LineageOS logo instead of the stock recovery.

### 2. Perform Factory Reset
   
In recovery, perform a full factory reset/wipe data.

### 3. Ensuring all firmware partitions are consistent

This is taken from Lineage OS guides. The steps below only need to be run once per device.

In some cases, the inactive slot can be unpopulated or contain much older firmware than the active slot, leading to various issues including a potential hard-brick. We can ensure none of that will happen by copying the contents of the active slot to the inactive slot.

To do this, sideload the copy-partitions-20220613-signed.zip package by doing the following:

- Download the copy-partitions-20220613-signed.zip file from [Lineage site](https://mirrorbits.lineageos.org/tools/copy-partitions-20220613-signed.zip).
- Sideload the copy-partitions-20220613-signed.zip package:
  * On the device, select "Apply Update", then "Apply from ADB" to begin sideload.
  * On the host machine, sideload the package using: `adb -d sideload copy-partitions-20220613-signed.zip`

Note: The copy-partitions script was created by LineageOS developers erfanoabdi and filipepferraz

Now reboot to recovery by tapping "Advanced", then "Reboot to recovery".

### 4. Enter fastbootD Mode

From LineageOS recovery menu, select the option to enter **Fastboot** in "Advanced".

Your device is now in fastbootD mode. You will see FastbootD displayed on screen.

Verify you're in fastbootD mode:

```bash
fastboot getvar all
```

This should return all properties from the device. It may need `root` permissions on PC.

### 5. Flash System Partitions
   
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

### 6. Reboot

After all partitions have been flashed successfully, unplug USB and shutdown the device from fastbootD menu.

Power on the device. It should boot into LineageOS. On the first boot camera may fail, but should work after reboot from Lineage.

### Troubleshooting

**Boot Loop Recovery:**
If you encounter a boot loop, you can interrupt it by:
- Keep USB cable plugged into your PC and hold Volume UP while the device reboots
- The device will enter fastboot mode (indicated by blue LED and blank screen)
- Unplug USB to shut down the device

If recovery fails, you may need to reflash stock firmware using newflasher or official Sony flash tools.

**Important:** Keep stock firmware images readily available before starting the flashing process.
