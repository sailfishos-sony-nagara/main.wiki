This HADK describes how to build Sailfish for Nagara using Lineage 21 as a base.

This is based on earlier AOSP HADK and SFOS HADK documents.

## Environment variables in .hadk.env

```bash
# device-specific section
export DEVICE=xqct54
export HABUILD_DEVICE=pdx223

export PLATFORM_SDK_ROOT="$HOME/nagara/mer"
export ANDROID_ROOT="$HOME/nagara/hadk"

export VENDOR=sony
export FAMILY=nagara
export ANDROID_VERSION_MAJOR=14
export HAVERSION=lineage-21.0

export PORT_ARCH="aarch64"

alias sfossdk=$PLATFORM_SDK_ROOT/sdks/sfossdk/sdk-chroot

if [[ $SAILFISH_SDK ]]; then
   PS1='PlatformSDK $HABUILD_DEVICE/$DEVICE \W \$ '
   PROMPT_COMMAND='printf "\033kPlatformSDK $HABUILD_DEVICE/$DEVICE\033\\" "${USER}" "${HOSTNAME%%.*}" "${PWD/#$HOME/\~}"'
fi
```

The `$HOME/nagara/mer` path is where you will install the platform SDK by `sudo tar --numeric-owner -p -C ~/nagara/mer/sdks/sfossdk/ -xjf Jolla-latest-SailfishOS_Platform_SDK_Chroot-i486.tar.bz2` as linked from HADK §4.2

## Setting up an Android Build Environment

You could follow Chapter 4 from HADK or use some alternative environment. One option is to use Podman and docker configuration in https://github.com/sailfishos-sony-nagara/main repository. 

To use Podman with the included Dockerfile, proceed as follows:
- change to `android-build` subfolder of `main` repository
- rename `.gitconfig.template` to `.gitconfig` and fill-in information
- build the image: `podman build --no-cache -t android-env .`

After that, you can enter the environment with
```bash
podman run --rm -it -v `pwd`:/android android-env:latest
```

inside your `$ANDROID_ROOT` folder. If using this environment, `$ANDROID_ROOT` will be set to `/android`. To pass 
HADK related environment variables to podman, write a script or run something like
```bash
podman run --rm -it \
  -v $ANDROID_ROOT:/android \
  -v $ANDROID_ROOT-userconfig:/root \
  -v $ANDROID_ROOT_REPO/.repo:/android/.repo \
  -e DEVICE=$DEVICE -e HABUILD_DEVICE=$HABUILD_DEVICE \
  -e VENDOR=$VENDOR \
  -e FAMILY=$FAMILY \
  -e ANDROID_VERSION_MAJOR=$ANDROID_VERSION_MAJOR \
  -e HAVERSION=$HAVERSION \
  -e PORT_ARCH=$PORT_ARCH \
  -e SAILFISH_BUILD=1 \
  android-env:latest
```
Above, folder `$ANDROID_ROOT-userconfig` should be available and it would keep your last command history. Its also a folder
that would have to have then your `.gitconfig`.


## Setting up sources

```bash
HABUILD_SDK $

cd $ANDROID_ROOT

repo init -u https://github.com/LineageOS/android.git -b $HAVERSION --git-lfs --no-clone-bundle

# Add local manifests
cd .repo
git clone https://github.com/sailfishos-sony-nagara/local_manifests.git
cd -

repo sync
```

Apply extra patches to LOS:
```
HABUILD_SDK $

source build/envsetup.sh
repopick 423299 423083 410938
repopick -f 423304 419385
```

For other patches, same as in the official SFOS build instructions:
```bash
HABUILD_SDK $

## if have to reset pulled sources and apply patches from above
# repo sync -l

hybris-patches/apply-patches.sh --mb

# nagara patches from https://github.com/sailfishos-sony-nagara/main
/main/patches/apply-patches.sh
```

## Build hybris-hal and droidmedia

```bash
HABUILD_SDK $

cd $ANDROID_ROOT

# remove out to rebuild without additional android bits
# pulled by some services below (miniaudiopolicyservice)
rm -rf out

source build/envsetup.sh
export USE_CCACHE=1

# define env variable to pull in SFOS kernel config
export SAILFISH_BUILD=1

# init build environment
breakfast pdx223 userdebug

# build hybris-hal, kernel, and droidmedia
make -j$(nproc --all) hybris-hal droidmedia vendor_dlkmimage vendorbootimage dtboimage audio.hidl_compat.default android.system.suspend-service

# inject i18n into system/lib64 and install as a part of droid-hal
# related issue: https://github.com/sailfishos-sony-nagara/main/issues/18
make com.android.i18n
(cd out/target/product/$HABUILD_DEVICE && cp apex/com.android.i18n/lib64/{libandroidicu.so,libicui18n.so,libicuuc.so} system/lib64/)

# check kernel
hybris/mer-kernel-check/mer_verify_kernel_config ./out/target/product/$HABUILD_DEVICE/obj/KERNEL_OBJ/.config
```

Until devicetree is fixed, we have to use stock DTB and DTBO.img. For that, run
```
/bin/bash -c "(out/host/linux-x86/bin/mkbootimg --dtb device/sony/$HABUILD_DEVICE/dtb/stock.dtb --base 0x00000000 --pagesize 4096 --vendor_cmdline \"video=vfb:640x400,bpp=32,memsize=3072000 buildproduct=$HABUILD_DEVICE bootconfig printk.devkmsg=on printk.always_kmsg_dump printk.ratelimit=0\" --vendor_bootconfig out/target/product/$HABUILD_DEVICE/vendor-bootconfig.img --header_version 4 --vendor_ramdisk out/target/product/$HABUILD_DEVICE/obj/PACKAGING/vendor_boot_intermediates/vendor_ramdisk.cpio.lz4  --vendor_boot out/target/product/$HABUILD_DEVICE/vendor_boot.img ) && (size=\$(for i in out/target/product/$HABUILD_DEVICE/vendor_boot.img; do stat -c \"%s\" \"\$i\" | tr -d '\\n'; echo +; done; echo 0); total=\$(( \$( echo \"\$size\" ) )); printname=\$(echo -n \"out/target/product/$HABUILD_DEVICE/vendor_boot.img\" | tr \" \" +); maxsize=\$((0x6000000)); if [ \"\$total\" -gt \"\$maxsize\" ]; then echo \"error: \$printname too large (\$total > \$maxsize)\"; false; elif [ \"\$total\" -gt \$((maxsize - 32768)) ]; then echo \"WARNING: \$printname approaching size limit (\$total now; limit \$maxsize)\"; fi ) && (out/host/linux-x86/bin/avbtool add_hash_footer            --image out/target/product/$HABUILD_DEVICE/vendor_boot.img           --partition_size 0x6000000         --partition_name vendor_boot            --prop com.android.build.vendor_boot.fingerprint:\$(cat out/target/product/$HABUILD_DEVICE/build_fingerprint.txt) )"
```

Note that it assumes that DTB is in `device/sony/$HABUILD_DEVICE/dtb/stock.dtb`.

## Setup SB2

Go through chapter 6 of the HADK document. To create tooling and target, in Platform SDK:

```bash
PLATFORM_SDK $

sdk-assistant create SailfishOS-5.0.0.62 https://releases.sailfishos.org/sdk/targets/Sailfish_OS-5.0.0.62-Sailfish_SDK_Tooling-i486.tar.7z
sdk-assistant create $VENDOR-$DEVICE-$PORT_ARCH https://releases.sailfishos.org/sdk/targets/Sailfish_OS-5.0.0.62-Sailfish_SDK_Target-aarch64.tar.7z
```

## Build HAL packages

In PLATFORM_SDK:

```bash
PLATFORM_SDK $

cd $ANDROID_ROOT

# check that packages are installed and env is OK
sudo zypper ref
sudo zypper in kmod pigz atruncate android-tools
sdk-foreach-su -ly ssu re

rpm/dhd/helpers/build_packages.sh --droid-hal
```

## Kernel

Current issues:

- As we miss /boot mount in fstab, hybris-updater-script is not generated. To work around it, for now, run `touch ./out/target/product/pdx223/hybris-updater-script`
- In general, it seems that the kernel updates are not currently supported. Its not clear how vendor_boot is updated.

For vendor_dlkm, in PLATFORM_SDK
```
cd $ANDROID_ROOT
git clone https://github.com/sailfishos-sony-nagara/droid-hal-vendor-dlkm.git hybris/mw/droid-hal-vendor-dlkm
hybris/mw/droid-hal-vendor-dlkm/rpm/copy-hal.sh

# install kernel into local repo (needs to be done only once, later will be updated automatically)
sdk-assistant -y maintain $VENDOR-$DEVICE-$PORT_ARCH zypper -n --plus-repo $ANDROID_ROOT/droid-local-repo/$DEVICE install --allow-unsigned-rpm droid-hal-$HABUILD_DEVICE-kernel

# build package
rpm/dhd/helpers/build_packages.sh --build=hybris/mw/droid-hal-vendor-dlkm --spec=rpm/$HABUILD_DEVICE.spec
```

After that, update OBS packages in droid-hal-nagara.

## Build Droidmedia

In PLATFORM_SDK:

```bash
PLATFORM_SDK $

cd $ANDROID_ROOT

# droidmedia
DROIDMEDIA_VERSION=$(git --git-dir external/droidmedia/.git describe --tags | sed -r "s/\-/\+/g")
rpm/dhd/helpers/pack_source_droidmedia-localbuild.sh $DROIDMEDIA_VERSION
mkdir -p hybris/mw/droidmedia-localbuild/rpm
(cd hybris/mw/droidmedia-localbuild; git init; git commit --allow-empty -m "initial")
cp rpm/dhd/helpers/droidmedia-localbuild.spec hybris/mw/droidmedia-localbuild/rpm/droidmedia.spec
sed -ie "s/0.0.0/$DROIDMEDIA_VERSION/" hybris/mw/droidmedia-localbuild/rpm/droidmedia.spec
sed -ie "s/@PORT_ARCH@/$PORT_ARCH/" hybris/mw/droidmedia-localbuild/rpm/droidmedia.spec
sed -ie "s/@DEVICE@/$HABUILD_DEVICE/" hybris/mw/droidmedia-localbuild/rpm/droidmedia.spec
mv hybris/mw/droidmedia-$DROIDMEDIA_VERSION.tgz hybris/mw/droidmedia-localbuild
rpm/dhd/helpers/build_packages.sh --build=hybris/mw/droidmedia-localbuild
```

## Keystore2 helper

Keystore2 utility from https://github.com/sailfishos-sony-nagara/keystore_early_boot

```sh
HABUILD_SDK $
git clone https://github.com/sailfishos-sony-nagara/keystore_early_boot.git hybris/mw/keystore_early_boot
make keystore_early_boot
hybris/mw/keystore_early_boot/rpm/copy-hal.sh
```

In PLATFORM_SDK

```sh
cd $ANDROID_ROOT
rpm/dhd/helpers/build_packages.sh --build=hybris/mw/keystore_early_boot --spec=rpm/droid-keystore-early-boot.spec
```

After that, add package to OBS.

## Device encryption

Device encryption support is a part of config via https://github.com/sailfishos-open/sailfish-device-encryption-community. Only one module is required from HAL side and to build it, follow instructions at https://github.com/sailfishos-open/hwcrypt/tree/keystore2 
(keystore2 branch).

## Fingerprint support

Support is based on https://github.com/sailfishos-open/sailfish-fpd-community. Several packages are a part of OBS build. On HAL side,
only hybris library is needed. For that

```sh
HABUILD_SDK $
git clone https://github.com/sailfishos-open/sailfish-fpd-community.git hybris/mw/sailfish-fpd-community
make libbiometry_fp_api fake_crypt
hybris/mw/sailfish-fpd-community/rpm/copy-hal.sh
```

In PLATFORM_SDK

```sh
cd $ANDROID_ROOT
rpm/dhd/helpers/build_packages.sh --build=hybris/mw/sailfish-fpd-community --spec=rpm/droid-biometry-fp.spec 
rpm/dhd/helpers/build_packages.sh --build=hybris/mw/sailfish-fpd-community --spec=rpm/droid-fake-crypt.spec
```

After that, add packages to OBS.


## Build image

Upload all packages to OBS. After all builds are finished at OBS, build the image using `mic`. This procedure is simplified using the scripts from [main/scripts](https://github.com/sailfishos-sony-nagara/main/tree/main/scripts).

Prepare location for images:
```bash
HOST $

cd $ANDROID_ROOT

export RELEASE=5.0.0.62
mkdir -p releases/$RELEASE
cd releases/$RELEASE
```

Next, get KS using `get_ks.sh`:

```bash
HOST $

# may require few python packages to be installed
# adjust for your device
scripts/get_ks.sh https://repo.sailfishos.org/obs/nemo:/devel:/hw:/sony:/nagara/sailfish_latest_aarch64/aarch64/ xqct54
```

Move obtained `Jolla-@RELEASE@-$DEVICE-@ARCH@.ks` into a folder where you will run `mic`. After that, create image, use the following `mic` command with KS obtained as described above:
```
sudo mic create fs --pack-to=sfe-$DEVICE-$RELEASE$EXTRA_NAME.tar.gz --arch=$PORT_ARCH \
     --tokenmap=ARCH:$PORT_ARCH,RELEASE:$RELEASE,EXTRA_NAME:$EXTRA_NAME,DEVICEMODEL:$DEVICE \
     --record-pkgs=name,url  --outdir=mic Jolla-@RELEASE@-$DEVICE-@ARCH@.ks
```

This will fail due to not being `tar.bz2`, but the data for flashing will be there. Note that having `tar.bz2` would allow you to make full ZIP, but Lineage recovery used later cannot unpack `bz2` archives. So, it makes sense currently to build `tar.gz` version.

## Flashing

To flash, use the "alternative" procedure as described in Sake port:

- Boot into recovery
- On PC, run `adb root`
- Check that userdata is /dev/block/sda94: `adb shell ls -l /dev/block/by-name/userdata`
- If it is, format it: `adb shell mkfs.ext4 /dev/block/sda94`
- Mount it to `/data`: `adb shell mount -t ext4 /dev/block/sda94 /data`
- Check that it is mounted: `adb shell df -h`
- Push your SFOS tar.gz: `adb push sfe-xqct54-5.0.0.62.tar.gz /data/`
- On device, via adb shell, extract it:
  ```
  mkdir -p /data/.stowaways/sailfishos
  tar --numeric-owner -xvzf /data/sfe-xqct54-5.0.0.62.tar.gz -C /data/.stowaways/sailfishos
  ```
- Check that you have files extracted by looking at SFOS root on device: `ls -l /data/.stowaways/sailfishos/`
- If you want to debug init, on device via adb shell:
  ```
  cd /data/.stowaways/sailfishos
  touch init_enter_debug2
  chroot .
  /usr/bin/systemctl mask usb-moded
  ```
- Close adb shell
- Unmount /data: `adb shell umount /data`
- After that, go from recovery directly to fastbootd (select option "Enter fastboot" in recovery menu on device)
- In fastbootd, flash hybris-boot, dtbo, vendor_boot:
  ```
  fastboot flash dtbo dtbo.img
  fastboot flash vendor_boot vendor_boot.img
  fastboot flash boot hybris-boot.img
  ```
- Reboot

Troubleshooting notes:

If your adb push suddenly disconnects, check whether you also have the following dmesg message
```
[  103.478690] dwc3 a600000.dwc3: request 0000000000000000 was not queued to ep0out
[  103.478750] android_work: sent uevent USB_STATE=DISCONNECTED
[  103.479553] read descriptors
[  103.479560] read strings
[  103.479765] init: processing action (sys.usb.config=adb && sys.usb.configfs=1 && sys.usb.ffs.ready=1) from (/system/etc/init/hw/init.rc:210)
[  103.480069] init: Command 'symlink /config/usb_gadget/g1/functions/ffs.adb /config/usb_gadget/g1/configs/b.1/f1' action=sys.usb.config=adb && sys.usb.configfs=1 && sys.usb.ffs.ready=1 (/system/etc/init/hw/init.rc:213) took 0ms and failed: symlink() failed: File exists
[  103.502628] dwc3 a600000.dwc3: Set IRQ thread:irq/338-dwc3 pid:462 to SCHED_NORMAL prio
```

If you do, you can push the file with throttling it by `pv`:

```
pv -L 5000k sfe-xqct54-5.0.0.62.tar.gz | adb shell 'cat > /data/sfos.tar.gz'
```

