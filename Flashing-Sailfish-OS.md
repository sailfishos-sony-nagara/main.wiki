**READ THESE INSTRUCTIONS COMPLETELY BEFORE STARTING**

Read through all steps carefully before beginning the flashing process. **These instructions assume you have already flashed LineageOS 21 and verified it boots successfully.**

---

**Prerequisites:**
- LineageOS 21 installed and verified working
- Device can boot into LineageOS recovery
- ADB and fastboot installed and working on your PC
- Sailfish OS build files:
  - `sailfishos-xqct54-release-5.0.0.68.tar.gz` (or your specific build version)
  - `hybris-boot.img`
  - `dtbo.img`
  - `vendor_boot.img`
- LineageOS boot images backed up (`boot.img` and `vendor_boot.img`)

**Important:** Flashing Sailfish OS boot and vendor_boot will prevent access to LineageOS recovery. To restore recovery access, you must reflash LineageOS boot and vendor_boot images.

---

## Flashing Procedure

This flashing procedure is different from official and other unofficial Sailfish ports. While it includes more manual steps, you have close control over the process.

### 1. Boot into Recovery

Boot your device into LineageOS recovery mode.

### 2. Enable ADB and Root Access

On your device, in recovery mode, enable ADB under Advanced options.

On your PC, enable root ADB access:

```bash
adb root
```

### 3. Verify and Format Userdata Partition

**Check that userdata is `/dev/block/sda94`:**

```bash
adb shell ls -l /dev/block/by-name/userdata
```

Verify the output shows `sda94` as the userdata partition.

**Format the userdata partition:**

```bash
adb shell mkfs.ext4 /dev/block/sda94
```

**Warning:** This will erase all data on the userdata partition.

### 4. Mount Userdata

Mount userdata to `/data`:

```bash
adb shell mount -t ext4 /dev/block/sda94 /data
```

**Verify it's mounted:**

```bash
adb shell df -h
```

You should see `/data` listed in the output.

### 5. Transfer Sailfish OS Archive

Push your Sailfish OS tar.gz file to the device (replace the name of the file based on what is in the archive):

```bash
adb push sailfishos-xqct54-release-5.0.0.68.tar.gz /data/
```

**Note:** If ADB disconnects during transfer, see the Troubleshooting section below.

### 6. Extract Sailfish OS

Open an ADB shell:

```bash
adb shell
```

and extract the Sailfish OS files.
To do so, run these commands on the device:

```bash
mkdir -p /data/.stowaways/sailfishos
tar --numeric-owner -xvzf /data/sailfishos-xqct54-release-5.0.0.68.tar.gz -C /data/.stowaways/sailfishos
```

**Verify extraction:**

```bash
ls -l /data/.stowaways/sailfishos/
```

You should see the Sailfish OS root filesystem structure.

### 6.1 (128GB 5IV) Manually adjust encrypted filesystem size

Until a fix is done, this needs to be run on phones with only 128GB:
```
sed s/179200/79200/ -iBAK /data/.stowaways/sailfishos/etc/sailfish-device-encryption-community/devices.ini
```

### 7. (Optional) Enable Init Debug Mode

If you need to debug the init process, run these commands while still in the ADB shell:

```bash
cd /data/.stowaways/sailfishos
touch init_enter_debug2
chroot .
/usr/bin/systemctl mask usb-moded
exit
```

### 8. Unmount Userdata

Exit the ADB shell if you're still in it, then unmount `/data`:

```bash
adb shell umount /data
```

### 9. Enter fastbootD Mode

On the device, use the recovery menu to select **"Enter fastboot"** to switch to fastbootD mode.

**Verify you're in fastbootD mode:**

```bash
fastboot getvar is-userspace
```

Should return: `is-userspace: yes`. You may have to run it as root on PC (sudo).

### 10. Flash Sailfish OS Images

Flash the Sailfish OS boot images in fastbootD mode:

```bash
# do not flush dtbo.img - we use stock dtbo
# fastboot flash dtbo dtbo.img

fastboot flash vendor_boot vendor_boot.img
fastboot flash boot hybris-boot.img
```

### 11. Reboot

After all partitions have been flashed successfully, unplug USB and shutdown the device from fastbootD menu.

Power on the device. Your device should now boot into Sailfish OS. First boot may take several minutes.

---

## Important Notes

### Accessing LineageOS Recovery After Flashing Sailfish OS

**After flashing Sailfish OS boot and vendor_boot images, you will NOT be able to access LineageOS recovery.**

To restore access to LineageOS recovery:

1. Boot into fastboot mode (see below)
2. Reflash LineageOS boot and vendor_boot images:
   ```bash
   fastboot flash boot boot.img
   fastboot flash vendor_boot vendor_boot.img
   ```
3. Reboot to recovery

**Keep your LineageOS `boot.img` and `vendor_boot.img` files backed up for this purpose.**

---

## Troubleshooting

### ADB Disconnects

If your `adb push` suddenly disconnects, check your PC's `dmesg` output for messages like:

```
[  103.478690] dwc3 a600000.dwc3: request 0000000000000000 was not queued to ep0out
[  103.478750] android_work: sent uevent USB_STATE=DISCONNECTED
```

If you see these messages, you can push the file with throttling using `pv`:

```bash
pv -L 5000k sfe-xqct54-5.0.0.62.tar.gz | adb shell 'cat > /data/sfos.tar.gz'
```

Then continue with the extraction step using `/data/sfos.tar.gz` instead of the original filename.

### Entering Fastboot Mode from Boot Loop

If you need to enter fastboot mode but the device is boot looping:

1. Keep USB cable plugged into your PC
2. Hold **Volume UP** while the device reboots
3. The device will enter fastboot mode (indicated by blue LED and blank screen)

From fastboot, you can reboot to bootloader and enter fastbootD via the bootloader menu, or reflash recovery to access fastbootD through recovery.

### ADB Not Working in Recovery

If `adb root` fails or ADB doesn't detect your device:

- Try a different USB cable
- Use a USB 2.0 port instead of USB 3.0
- Ensure ADB drivers are properly installed
- In recovery, check if "Enable ADB" option needs to be toggled

### Mount Failed

If mounting `/data` fails:

- Verify the userdata partition path with `ls -l /dev/block/by-name/userdata`
- Try unmounting first: `adb shell umount /data`
- Reformat if necessary: `adb shell mkfs.ext4 /dev/block/sda94`

---

## Reference: Alternative Procedure

This procedure is based on the "alternative" flashing method described in the Sake port documentation, adapted for this device.
