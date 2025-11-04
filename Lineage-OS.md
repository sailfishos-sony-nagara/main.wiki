## Setting up an Android Build Environment

For building LOS21, you need to setup build environment. One option is to use Podman and docker configuration in https://github.com/sailfishos-sony-nagara/main repository. Procedure is described in [Android build environment using Podman/Docker](https://github.com/sailfishos-sony-nagara/main/wiki/Android-build-environment).

## Building Lineage

These instructions are intended for building Lineage 21 for Nagara. This Lineage 21 port is developed to serve as a base for Sailfish port. 

Current set of blobs is provided at sony-nagara repository for Lineage. If you want to extract blobs, use instructions in https://github.com/sailfishos-sony-nagara/main/wiki/Extracting-data-from-stock-ROM first and mount them locally to be able to use in Android build environment. One option is to use scripts for unsin, extracting super partition and mounting it with overlay (scripts folder in [main](https://github.com/sailfishos-sony-nagara/main)).

Setup build environment. You can use [Dockerfile](https://github.com/sailfishos-sony-nagara/main/tree/main/android-build) or follow
https://wiki.lineageos.org/devices/pdx234/build/ instructions. When using Docker file, you could use something similar to

```
podman run --rm -it -v `pwd`:/android -v ~/nagara/stock/root:/stock -v ../lineage-root:/root android-env:latest
```

when running in the folder where you want to keep your Android sources. Adjust folders as needed and drop arguments if no blob extraction is required.

In Android build environment, setup sources as described in https://wiki.lineageos.org/devices/pdx234/build/ until you get to device-specific code. Example commands to use:

```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-21.0 --git-lfs --no-clone-bundle

# Add local manifests
mkdir .repo/local_manifests
cd .repo/local_manifests
wget https://raw.githubusercontent.com/sailfishos-sony-nagara/local_manifests/refs/heads/main/nagara.xml
cd -

repo sync

# init env
source build/envsetup.sh
export HABUILD_DEVICE=pdx223
```

If you want to extract blobs, and assuming that they are mounted in `/stock` in your Android environment: 

```bash
# for blobs extraction
(rm -rf vendor/sony/$HABUILD_DEVICE/* vendor/sony/sm8450-common/* && cd device/sony/$HABUILD_DEVICE && ./extract-files.sh /stock)
```

Before building, get the patches:

```
repopick 423299 423083 410938
repopick -f 423304 419385
```

Then build with

```
breakfast pdx223 userdebug && m 
```

## Flashing the Build

This build uses `fastboot` in fastbootD mode for flashing. **You must unlock the bootloader before proceeding.** Refer to your device's documentation for bootloader unlocking instructions.

### Prerequisites
- Unlocked bootloader
- USB cable for PC connection
- fastboot installed on your PC
- Stock firmware images (backup, in case of failure)

### Entering fastbootD Mode
Boot into recovery and select the option to enter Fastboot or FastbootD. All flashing operations must be performed in fastbootD mode using the images built as part of LineageOS.

### Flashing Steps

1. **Flash LineageOS Recovery**
   
   Run the following command on your PC:
   ```bash
   fastboot flash recovery recovery.img
   ```
   After flashing, shut down the device and boot into recovery. You should see the LineageOS logo instead of the stock recovery.

2. **Perform Factory Reset**
   
   In recovery, perform a full factory reset/wipe data.

3. **Flash System Partitions**
   
   In recovery, switch to fastbootD mode. Then flash vbmeta with disabled verification:
   ```bash
   fastboot flash --disable-verity --disable-verification vbmeta vbmeta.img
   ```
   
   Continue flashing all required partitions:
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
   Right now we don't flash DTBO as we use the same DTBO as the stock. Later, when switching to source-built DTBO, DTBO will have to be flashed as well.

4. **Reboot**
   
   Reboot the device. It should boot into LineageOS.

### Troubleshooting

**Boot Loop Recovery:**
If you encounter a boot loop, you can interrupt it by:
- Keep USB cable plugged into your PC and hold Volume UP while the device reboots
- The device will enter fastboot mode (indicated by blue LED and blank screen)
- Unplug USB to shut down the device

If recovery fails, you may need to reflash stock firmware using newflasher or official Sony flash tools.

**Important:** Keep stock firmware images readily available before starting the flashing process.


## What is available via Sony

* Device trees: [GitHub - sonyxperiadev/kernel-copyleft-dts](https://github.com/sonyxperiadev/kernel-copyleft-dts)

* Kernel and modules: [Open source archives](https://developer.sony.com/open-source/aosp-on-xperia-open-devices/downloads/open-source-archives) ; For codes see copyleft dts repo above

We can get missing information from stock ROM. See [Extracting-data-from-stock-ROM](Extracting-data-from-stock-ROM).

## Device trees

At the moment of writing, device trees are buggy and do not allow to boot. To work around it, stock DTB (on vendor_boot) and DTBO (dtbo image) can be used.

Some differences that stayed after importing Sony copyleft trees:

```
Differing file without match: qcom/waipio-cdp.dtsi
Differing file without match: qcom/waipio-mtp.dtsi
Differing file without match: qcom/waipio-qrd.dtsi
```

The differences are all related to NFC. One of them:
```diff
diff ~/stock/kernel-copyleft-dts/devicetree/qcom/waipio-qrd.dtsi qcom/waipio-qrd.dtsi             
146a147,170
> &qupv3_se9_i2c {
>       status = "ok";
>       qcom,clk-freq-out = <1000000>;
>       #address-cells = <1>;
>       #size-cells = <0>;
>       nq@28 {
>               compatible = "qcom,sn-nci";
>               reg = <0x28>;
>               qcom,sn-irq = <&tlmm 46 0x00>;
>               qcom,sn-ven = <&tlmm 34 0x00>;
>               qcom,sn-firm = <&tlmm 45 0x00>;
>               qcom,sn-clkreq = <&tlmm 35 0x00>;
>               qcom,sn-vdd-1p8-supply = <&S10B>;
>               qcom,sn-vdd-1p8-voltage = <1800000 1800000>;
>               qcom,sn-vdd-1p8-current = <157000>;
>               interrupt-parent = <&tlmm>;
>               interrupts = <46 0>;
>               interrupt-names = "nfc_irq";
>               pinctrl-names = "nfc_active", "nfc_suspend";
>               pinctrl-0 = <&nfc_int_active &nfc_enable_active>;
>               pinctrl-1 = <&nfc_int_suspend &nfc_enable_suspend>;
>       };
> };
> 
```

## Kernel

Kernel and its modules were merged with Sony changes. To identify changes, `find-archive-matches.py` script was used. 

When comparing the changes in modules, it makes sense to use original repository that contained corresponding subtree in android_kernel_sony_sm8450-modules and figure out which commit of that original repository was used by Sony. Later, after applying the changes, merging to the tag used by android_kernel_sony_sm8450-modules and only then copying changes to android_kernel_sony_sm8450-modules.

## Overlays

sm8450-common/overlay of Lineage is filled using information from stock. To extract it, find the corresponding APK and extract data as shown in the example below:

```
java -jar $LINEAGE_SOURCE/prebuilts/extract-tools/common/apktool/apktool.jar \
 d root/product/overlay/CarrierConfig-Platform-Overlay.apk \
 -o CarrierConfig_decoded
```

Here, new directory CarrierConfig_decoded will be created and XML files will be extracted.

The used overlays and corresponding APK:

- CarrierConfigResCommon: product/overlay/CarrierConfig-Platform-Overlay.apk
- SonyNagaraFrameworksResCommon: not really sure where the data comes from, would have to look into it

## config.fs

config.fs can be generated from ROM using a script distributed with Lineage sources by running it from the root of source 
tree as shown below:

```
lineage/scripts/config-fs-gen/config-fs-gen.py \
   bionic/libc/kernel/uapi/linux/capability.h \
   system/core/libcutils/include/private/android_filesystem_config.h \
   ~/nagara/stock/root/vendor/etc/group ~/nagara/stock/root/*/etc/fs_config* \
   > device/sony/sm8450-common/config.fs
```

## Blobs

Most of the blobs are pulled from Sony. Exception is for display drivers that did not work with Sony provided ones:

```
# ls -R vendor_overlay 
vendor_overlay/lib64:
libdisplayqos.so  libdisplayskuutils.so  libqrtrclient.so  libqseed3.so  librcmask.so  libsdm-colormgr-algo.so  libsdm-color.so  libsdm-disp-vndapis.so  libsdmextension.so  libtestutils.so  libtinyxml2_1.so
```
Currently pulled ones were from From Motorola sm8475-common, U1SQS34.52-21-1-10 (see https://github.com/sony-nagara/android_device_sony_sm8450-common/blob/staging/lineage-21/proprietary-files.txt)
```
md5sum vendor_overlay/lib64/*
b80cec18046b3cea75be8fdebc81c8ee  vendor_overlay/lib64/libdisplayqos.so
58a4c7659e48c05673e5259bec726acb  vendor_overlay/lib64/libdisplayskuutils.so
4a6aec4cc87a53b87bc88d21974ef4a6  vendor_overlay/lib64/libqrtrclient.so
b216e501c25f61a923465771ef9b2ccc  vendor_overlay/lib64/libqseed3.so
cfb0b9bf4f2ef16b67b6f379109e7147  vendor_overlay/lib64/librcmask.so
84d9525d0ca4c4b1166ddcfc5987f04e  vendor_overlay/lib64/libsdm-colormgr-algo.so
71c8b76d2586d9be7493dfcfd696b538  vendor_overlay/lib64/libsdm-color.so
0da55abad4658cc5f8d24bd8c5a4e10e  vendor_overlay/lib64/libsdm-disp-vndapis.so
95b667322df3b4b5682ab0ff055ddd27  vendor_overlay/lib64/libsdmextension.so
8d0252112546953c8135e729fa36dbe8  vendor_overlay/lib64/libtestutils.so
7bd663757210301b5346827568d32269  vendor_overlay/lib64/libtinyxml2_1.so
```
