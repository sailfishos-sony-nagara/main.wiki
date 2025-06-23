**This is archived copy of older HADK**

This HADK describes how to build SFOS based on AOSP base. Note that it has not been made to work properly.

This is based on https://docs.sailfishos.org/Develop/HW_Adaptation/Sailfish_X_Xperia_Android_13_Build_and_Flash and adjusted for Nagara platform.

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
export HAVERSION="sony-aosp-"$ANDROID_VERSION_MAJOR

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
  android-env:latest
```
Above, folder `$ANDROID_ROOT-userconfig` should be available and it would keep your last command history. Its also a folder
that would have to have then your `.gitconfig`.


## Setting up sources

```bash
HABUILD_SDK $

cd $ANDROID_ROOT

git clone -b main --recurse-submodules https://github.com/sailfishos-sony-nagara/droid-hal-sony-nagara .

# To save space, you can add "--depth=1 -c" flags to repo init
repo init -u https://github.com/mer-hybris/android.git -b $HAVERSION -m tagged-localbuild.xml

# Add local manifests
cd .repo
git clone https://github.com/sailfishos-sony-nagara/local_manifests.git
cd -

# Adjust -j8 to bandwidth capabilities
repo sync -j8
```

For patches, same as in the official SFOS build instructions:
```bash
HABUILD_SDK $

## if have to reset pulled sources
# repo sync -l

# check if there is a separate branch for used aosp version
git clone --recurse-submodules https://github.com/mer-hybris/droid-src-sony -b hybris-sony-aosp-14 droid-src
ln -s droid-src/patches
droid-src/apply-patches.sh --mb
./setup-sources.sh --mb

# get droidmedia
git clone https://github.com/sailfishos/droidmedia external/droidmedia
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
# FIXME replace later with -user
lunch aosp_$DEVICE-ap2a-userdebug

cd kernel/sony/msm-5.15/common-kernel
./build-kernels-clang.sh -p $FAMILY -O $ANDROID_ROOT/out/target/product/$HABUILD_DEVICE/obj/kernel || echo ERROR: kernel build failed, please inspect the log file
cd -

# check kernel
hybris/mer-kernel-check/mer_verify_kernel_config out/target/product/$HABUILD_DEVICE/obj/kernel/.config

# FIXME after changes in Sony kernel will be merged
cd kernel/sony/msm-5.15/common-kernel
cp $FAMILY/dtbo-$HABUILD_DEVICE.img $ANDROID_ROOT/out/target/product/$HABUILD_DEVICE/dtbo.img
cd -

# build hybris-hal and droidmedia
make -j$(nproc --all) hybris-hal droidmedia
```

Current build errors:
- ... error: vendor/qcom/opensource/wlan/wcnss-service: MODULE.TARGET.EXECUTABLES.wcnss_service already defined...
  - Solution: `rm -rf vendor/qcom/opensource/wlan` - it seems it will be removed in r67

## Setup SB2

Go through chapter 6 of the HADK document. To create tooling and target, in Platform SDK:

```bash
PLATFORM_SDK $

sdk-assistant create SailfishOS-4.6.0.13 https://releases.sailfishos.org/sdk/targets/Sailfish_OS-4.6.0.13-Sailfish_SDK_Tooling-i486.tar.7z
sdk-assistant create $VENDOR-$DEVICE-$PORT_ARCH https://releases.sailfishos.org/sdk/targets/Sailfish_OS-4.6.0.13-Sailfish_SDK_Target-aarch64.tar.7z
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

## Boot images

This is needed at the initial stage of the port. As soon as boot images SPEC is defined, you can skip this section as the images are built automatically at OBS.

Boot images package [droid-hal-img-boot-sony-nagara](https://github.com/sailfishos-sony-nagara/droid-hal-img-boot-sony-nagara) requires few mkbootimg parameters that can be obtained using scripts from AOSP sources. For that, use AOSP boot and vendor_boot images:

```bash
$AOSP/system/tools/mkbootimg/unpack_bootimg.py --boot_img $AOSP/out/target/product/pdx223/boot.img --format=mkbootimg
$AOSP/system/tools/mkbootimg/unpack_bootimg.py --boot_img $AOSP/out/target/product/pdx223/vendor_boot.img --format=mkbootimg
```

Fill the data into SPEC files taking care of keeping macros for some command parameters.

Note that, at this stage, some vendor_boot parameters that concern initrd were carried over from Zambezi port.

## System and vendor

The port needs system and vendor images. For that, setup separate folder where you would checkout base sources and build them.

```bash
HOST $

source ~/.hadk.env

export ANDROID_SYSPART=$ANDROID_ROOT-syspart

mkdir -p $ANDROID_SYSPART
cd $ANDROID_SYSPART

# if you plan to contribute to syspart (/system partition), remove "--depth=1" and "-c" flags below
repo init -u git://github.com/mer-hybris/android.git -b $HAVERSION -m tagged-manifest.xml --depth=1
# Adjust -j8 to bandwidth capabilities
repo sync -j8 --fetch-submodules -c
ln -s rpm/patches .
rpm/apply-patches.sh --mb

# build images
source build/envsetup.sh
export USE_CCACHE=1
export CCACHE_EXEC=/usr/bin/ccache
# FIXME: replace later with -user
lunch aosp_$DEVICE-ap2a-userdebug
make -j$(nproc --all) systemimage vendorimage
```

With images ready, package them
```bash
PLATFORM_SDK $

mkdir -p $ANDROID_SYSPART-tmp
mkdir -p $ANDROID_SYSPART-mnt-system
mkdir -p $ANDROID_SYSPART-mnt-vendor/vendor

simg2img $ANDROID_SYSPART/out/target/product/$HABUILD_DEVICE/system.img $ANDROID_SYSPART-tmp/system.img.raw
simg2img $ANDROID_SYSPART/out/target/product/$HABUILD_DEVICE/vendor.img $ANDROID_SYSPART-tmp/vendor.img.raw

sudo mount $ANDROID_SYSPART-tmp/system.img.raw $ANDROID_SYSPART-mnt-system
sudo mount $ANDROID_SYSPART-tmp/vendor.img.raw $ANDROID_SYSPART-mnt-vendor/vendor
# if fails:
# sudo losetup /dev/loop1 $ANDROID_SYSPART-tmp/vendor.img.raw
# sudo mount /dev/loop1 $ANDROID_SYSPART-mnt-vendor/vendor

# prepare copy location
cd $ANDROID_ROOT/hybris/mw
D=droid-system-$VENDOR-template
git clone --recursive https://github.com/mer-hybris/$D
cd $D

# The following command will throw up patch errors for `init.wod.rc`, `ld.config.28.txt` and `ld.config.29.txt`. These are to be expected and can be ignored.
sudo droid-system-device/helpers/copy_tree.sh $ANDROID_SYSPART-mnt-system/system $ANDROID_SYSPART-mnt-vendor/vendor rpm/droid-system-$HABUILD_DEVICE.spec
sudo chown -R $USER .

# cleanup
sudo umount $ANDROID_SYSPART-mnt-vendor/vendor
sudo umount $ANDROID_SYSPART-mnt-system

# if losetup was used above:
# sudo losetup -d /dev/loop1
# sudo losetup -a

rm $ANDROID_SYSPART-tmp/{system,vendor}.img.raw
sudo rm -rf $ANDROID_SYSPART-mnt-{system,vendor}
rmdir $ANDROID_SYSPART-tmp

# package it
cd $ANDROID_ROOT
rpm/dhd/helpers/build_packages.sh --mw=https://github.com/mer-hybris/droid-system-$VENDOR-template --spec=rpm/droid-system-$HABUILD_DEVICE.spec --spec=rpm/droid-system-$HABUILD_DEVICE-$DEVICE.spec
```

## Build image

After all builds are finished at OBS, build the image using `mic`. This procedure is simplified using the scripts from [main/scripts](https://github.com/sailfishos-sony-nagara/main/tree/main/scripts).

Prepare location for images:
```bash
HOST $

cd $ANDROID_ROOT

export RELEASE=4.6.0.15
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

Right now we have a bug that should be fixed by community-adaptation (probably should just use a fork for it) and we have to fix manually a line defining one of the repositories:
- Replace device with `nagara` in `repo --name=adaptation-community-xqct54-@RELEASE@ --baseurl=https://repo.sailfishos.org/obs/nemo:/devel:/hw:/sony:/xqct54/sailfish_latest_@ARCH@/` 

After that, build image using `mic`:
```bash
PLATFORM_SDK $

RELEASE_DIR=$ANDROID_ROOT/releases/$RELEASE
cd $RELEASE_DIR

sudo mic create loop --arch=$PORT_ARCH \
     --tokenmap=ARCH:$PORT_ARCH,RELEASE:$RELEASE,EXTRA_NAME:$EXTRA_NAME,DEVICEMODEL:$DEVICE \
     --record-pkgs=name,url --outdir=sfe-$DEVICE-$RELEASE$EXTRA_NAME \
     Jolla-@RELEASE@-$DEVICE-@ARCH@.ks
```

## Switching between LVM and regular build

In our case, to switch from LVM to regular build. Corresponding changes are done in `nolvm` branches of the repositories:

- [droid-hal-sony-nagara](https://github.com/sailfishos-sony-nagara/droid-hal-sony-nagara/blob/4d28b59075d7c18976ca0d5705284d64a90a88f7/rpm/droid-hal-common.inc#L9): 
  - Comment out
  ```
  #define have_custom_img_boot 1
  #define have_custom_img_recovery 1
  #define have_custom_vendor_boot 1
  ```
  - Comment out in the same spec `Requires: droid-system-%{device}`
  - In `%define makefstab_skip_entries` define those partitions that should be mounted using [droid-config mounts](https://github.com/sailfishos-sony-nagara/droid-config-sony-nagara/tree/main/sparse/usr/lib/systemd/system) or, when going back to LVM, will be part of LVM image
  - Add in`%define installable_zip 1`

- [droid-config-sony-nagara](https://github.com/sailfishos-sony-nagara/droid-config-sony-nagara/tree/main)
  - In droid-config-common.inc: Comment out `Requires: droid-system-%{device}-%{rpm_device}`
  - Rename kickstart folder into something else (kickstart-disabled)

To create image, use the following `mic` command with KS obtained as described above:
```
sudo mic create fs --pack-to=sfe-$DEVICE-$RELEASE$EXTRA_NAME.tar.gz --arch=$PORT_ARCH \
     --tokenmap=ARCH:$PORT_ARCH,RELEASE:$RELEASE,EXTRA_NAME:$EXTRA_NAME,DEVICEMODEL:$DEVICE \
     --record-pkgs=name,url  --outdir=mic Jolla-@RELEASE@-$DEVICE-@ARCH@.ks
```

This will fail due to not being `tar.bz2`, but the data for flashing will be there.

To flash, use the "alternative" procedure as described in Sake port:

- Boot into recovery
- On PC, run `adb root`
- Check that userdata is /dev/block/sda94: `adb shell ls -l /dev/block/by-name/userdata`
- If it is, format it: `adb shell mkfs.ext4 /dev/block/sda94`
- Mount it to `/data`: `adb shell mount -t ext4 /dev/block/sda94 /data`
- Check that it is mounted: `adb shell df -h`
- Push your SFOS tar.gz: `adb push sfe-xqct54-4.6.0.15.tar.gz /data/`
- On device, via adb shell, extract it:
  ```
  mkdir -p /data/.stowaways/sailfishos
  tar --numeric-owner -xvzf /data/sfe-xqct54-4.6.0.15.tar.gz -C /data/.stowaways/sailfishos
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
