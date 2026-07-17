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

You could follow Chapter 4 from HADK or use some alternative environment. One option is to use Podman and docker configuration in https://github.com/sailfishos-sony-nagara/main repository. Procedure is described in [Android build environment using Podman/Docker](https://github.com/sailfishos-sony-nagara/main/wiki/Android-build-environment).

## Setting up sources

```bash
HABUILD_SDK $

cd $ANDROID_ROOT

repo init -u https://github.com/LineageOS/android.git -b $HAVERSION --git-lfs --no-clone-bundle

# Add local manifests
cd .repo
git clone https://github.com/sailfishos-sony-nagara/local_manifests.git
cd -
```

## Download or sync sources

To simplify downloading of sources, their update, and application of all required patches, use [sync-sources.sh](https://github.com/sailfishos-sony-nagara/main/blob/main/scripts/sync-sources.sh) script in this project:

```bash
HABUILD_SDK $

# if main is mounted in /main
/main/scripts/sync-sources.sh
```

where it is assumed that you gave mounted [main](https://github.com/sailfishos-sony-nagara/main) at root of your environment. Adjust the path as needed.

See the script [sync-sources.sh](https://github.com/sailfishos-sony-nagara/main/blob/main/scripts/sync-sources.sh) if you want to make the same operations manually.

### Using snapshots

It is possible to tag current configuration using `/main/scripts/create-manifest-snapshot.py` and later reuse them as shown below:

```
cp /manifest-snapshot/1iv/snapshot.xml .repo/manifests/
repo init -m snapshot.xml
/main/scripts/sync-sources.sh 
```

This can be used with local_manifests.git or without. When using with local manifests, the latest version of the projects defined in the local manifests will be pulled.

## Build hybris-hal and droidmedia

```bash
HABUILD_SDK $

cd $ANDROID_ROOT

# setup environment
source build/envsetup.sh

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

For vendor_dlkm, in PLATFORM_SDK
```bash
cd $ANDROID_ROOT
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

Device encryption support is a part of config via https://github.com/sailfishos-open/sailfish-device-encryption-community. Only one module is required from HAL side and to build it:

```sh
HABUILD_SDK $
make hwcrypt
hybris/mw/hwcrypt/rpm/copy-hal.sh
```

and in SDK:

```sh
rpm/dhd/helpers/build_packages.sh --build=hybris/mw/hwcrypt --spec=rpm/droid-hwcrypt.spec
```


## Fingerprint support

Support is based on https://github.com/sailfishos-open/sailfish-fpd-community. Several packages are a part of OBS build. On HAL side,
only hybris library is needed. For that

```sh
HABUILD_SDK $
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


## Build images

Images can be built for all supported devices for release or a single device for testing. In the both cases, packages are pulled from OBS. So, upload all packages to OBS. After all builds are finished at OBS, images can be built.

### Building images for release

For release, go to `$ANDROID_ROOT` using your HOST shell and run

```sh
~/nagara/sfos-dev/main/scripts/create-images.sh --version testing --release 5.0.0.62
```

This will create subfolder with the release version, iterate through supported devices and create corresponding ZIP archives with flashable images.

### Building image for a single device testing

Build the image using `mic`. This procedure is simplified using the scripts from [main/scripts](https://github.com/sailfishos-sony-nagara/main/tree/main/scripts).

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
```bash
sudo mic create fs --pack-to=sfe-$DEVICE-$RELEASE$EXTRA_NAME.tar.gz --arch=$PORT_ARCH \
     --tokenmap=ARCH:$PORT_ARCH,RELEASE:$RELEASE,EXTRA_NAME:$EXTRA_NAME,DEVICEMODEL:$DEVICE \
     --record-pkgs=name,url  --outdir=mic Jolla-@RELEASE@-$DEVICE-@ARCH@.ks
```

This will fail due to not being `tar.bz2`, but the data for flashing will be there. Note that having `tar.bz2` would allow you to make full ZIP, but Lineage recovery used later cannot unpack `bz2` archives. So, it makes sense currently to build `tar.gz` version.

## Flashing

See instructions [here](https://github.com/sailfishos-sony-nagara/main/wiki/Flashing-Sailfish-OS)

## Troubleshooting notes

### DHD tries to add hybris-updater-script

Upstream DHD ignores if `installable_zip` is set to zero (see https://github.com/mer-hybris/droid-hal-device/pull/345 for a fix) and tries to add hybris-updater-script. As we miss /boot mount in fstab, hybris-updater-script is not generated (see hybris/hybris-boot/Android.mk). To work around it, when using upstream DHD, run `touch ./out/target/product/pdx223/hybris-updater-script` before packaging Droid HAL.

### Failing boot - connecting via telnet

If boot hangs for one or another reason, it maybe possible to get into the device using telnet. For that, flash hybris recovery instead of boot in fastboot mode (blue led):

```
fastboot flash boot hybris-recovery.img
```

When booting the device, connect it via USB to Linux PC. You should observe on PC in dmesg something like

```
rndis_host 5-5:1.0 usb0: register 'rndis_host' at usb-0000:00:1d.7-5, RNDIS device, 8e:fd:d5:5b:d2:53
usbcore: registered new interface driver rndis_host
rndis_host 5-5:1.0 enx8efdd55bd253: renamed from usb0
```

Then configure your PC connectivity by

```
ifconfig enx8efdd55bd253 192.168.2.14 netmask 255.255.255.0
```

After that you should be able to telnet into the phone:

```
telnet 192.168.2.15 2323
```

This will allow you to examine what is going on.

