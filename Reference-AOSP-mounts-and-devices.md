Here is the list of AOSP 14 mounts and /dev

## AOSP mounts

Sorted by mountpoint:

```
/dev/block/dm-7   923M 873M   34M  97% /
tmpfs             5.3G  12K  5.3G   1% /apex
tmpfs                -    -     -    - /apex/apex-info-list.xml
/dev/block/dm-37     -    -     -    - /apex/com.android.adbd
/dev/block/dm-37  7.7M 7.7M     0 100% /apex/com.android.adbd@350090000
/dev/block/dm-24     -    -     -    - /apex/com.android.adservices
/dev/block/dm-24   21M  21M     0 100% /apex/com.android.adservices@350090000
/dev/block/loop9     -    -     -    - /apex/com.android.apex.cts.shim
/dev/block/loop9  232K  96K  132K  43% /apex/com.android.apex.cts.shim@1
/dev/block/dm-12     -    -     -    - /apex/com.android.appsearch
/dev/block/dm-12  3.7M 3.7M     0 100% /apex/com.android.appsearch@350090000
/dev/block/dm-41     -    -     -    - /apex/com.android.art
/dev/block/dm-41   42M  42M     0 100% /apex/com.android.art@350090000
/dev/block/loop19    -    -     -    - /apex/com.android.btservices
/dev/block/loop19  21M  21M     0 100% /apex/com.android.btservices@350090000
/dev/block/dm-16     -    -     -    - /apex/com.android.cellbroadcast
/dev/block/dm-16   17M  17M     0 100% /apex/com.android.cellbroadcast@350090000
/dev/block/dm-22     -    -     -    - /apex/com.android.configinfrastructure
/dev/block/dm-22  556K 528K   20K  97% /apex/com.android.configinfrastructure@350090000
/dev/block/dm-28     -    -     -    - /apex/com.android.conscrypt
/dev/block/dm-28  5.7M 5.7M     0 100% /apex/com.android.conscrypt@350090000
/dev/block/loop6     -    -     -    - /apex/com.android.devicelock
/dev/block/loop6  5.4M 5.3M     0 100% /apex/com.android.devicelock@1
/dev/block/dm-39     -    -     -    - /apex/com.android.extservices
/dev/block/dm-39   23M  23M     0 100% /apex/com.android.extservices@350090000
/dev/block/loop8     -    -     -    - /apex/com.android.hardware.cas
/dev/block/loop8  232K 152K   76K  67% /apex/com.android.hardware.cas@1
/dev/block/loop7     -    -     -    - /apex/com.android.healthfitness
/dev/block/loop7   11M  11M     0 100% /apex/com.android.healthfitness@350090000
/dev/block/loop11    -    -     -    - /apex/com.android.i18n
/dev/block/loop11  38M  38M     0 100% /apex/com.android.i18n@1
/dev/block/dm-20     -    -     -    - /apex/com.android.ipsec
/dev/block/dm-20  808K 780K   12K  99% /apex/com.android.ipsec@350090000
/dev/block/dm-31     -    -     -    - /apex/com.android.media
/dev/block/dm-31  6.1M 6.1M     0 100% /apex/com.android.media@350090000
/dev/block/dm-11     -    -     -    - /apex/com.android.mediaprovider
/dev/block/dm-11   23M  23M     0 100% /apex/com.android.mediaprovider@350090000
/dev/block/dm-36     -    -     -    - /apex/com.android.media.swcodec
/dev/block/dm-36   27M  27M     0 100% /apex/com.android.media.swcodec@350090000
/dev/block/dm-15     -    -     -    - /apex/com.android.neuralnetworks
/dev/block/dm-15  7.4M 7.3M     0 100% /apex/com.android.neuralnetworks@350090000
/dev/block/dm-32     -    -     -    - /apex/com.android.ondevicepersonalization
/dev/block/dm-32   13M  13M     0 100% /apex/com.android.ondevicepersonalization@350090000
/dev/block/loop12    -    -     -    - /apex/com.android.os.statsd
/dev/block/loop12 3.6M 3.6M     0 100% /apex/com.android.os.statsd@350090000
/dev/block/dm-40     -    -     -    - /apex/com.android.permission
/dev/block/dm-40   21M  21M     0 100% /apex/com.android.permission@350090000
/dev/block/dm-14     -    -     -    - /apex/com.android.resolv
/dev/block/dm-14  4.0M 3.9M     0 100% /apex/com.android.resolv@350090000
/dev/block/loop10    -    -     -    - /apex/com.android.rkpd
/dev/block/loop10 1.1M 1.1M  8.0K 100% /apex/com.android.rkpd@350090000
/dev/block/loop15    -    -     -    - /apex/com.android.runtime
/dev/block/loop15  10M  10M     0 100% /apex/com.android.runtime@1
/dev/block/dm-26     -    -     -    - /apex/com.android.scheduling
/dev/block/dm-26  232K 104K  124K  46% /apex/com.android.scheduling@350090000
/dev/block/loop5     -    -     -    - /apex/com.android.sdkext
/dev/block/loop5  704K 676K   16K  98% /apex/com.android.sdkext@350090000
/dev/block/dm-35     -    -     -    - /apex/com.android.tethering
/dev/block/dm-35   20M  20M     0 100% /apex/com.android.tethering@350090000
/dev/block/loop3     -    -     -    - /apex/com.android.tzdata
/dev/block/loop3  760K 732K   16K  98% /apex/com.android.tzdata@350090000
/dev/block/dm-38     -    -     -    - /apex/com.android.uwb
/dev/block/dm-38  3.9M 3.9M     0 100% /apex/com.android.uwb@350090000
/dev/block/loop4     -    -     -    - /apex/com.android.virt
/dev/block/loop4  332K 300K   28K  92% /apex/com.android.virt@2
/dev/block/loop13    -    -     -    - /apex/com.android.vndk.v
/dev/block/loop13 232K  48K  180K  22% /apex/com.android.vndk.v@1
/dev/block/dm-33     -    -     -    - /apex/com.android.wifi
/dev/block/dm-33  8.6M 8.6M     0 100% /apex/com.android.wifi@350090000
tmpfs             5.3G 4.0K  5.3G   1% /bootstrap-apex
tmpfs                -    -     -    - /bootstrap-apex/apex-info-list.xml
/dev/block/loop2     -    -     -    - /bootstrap-apex/com.android.i18n
/dev/block/loop2   38M  38M     0 100% /bootstrap-apex/com.android.i18n@1
/dev/block/loop0     -    -     -    - /bootstrap-apex/com.android.runtime
/dev/block/loop0   10M  10M     0 100% /bootstrap-apex/com.android.runtime@1
/dev/block/loop1     -    -     -    - /bootstrap-apex/com.android.tzdata
/dev/block/loop1  760K 732K   16K  98% /bootstrap-apex/com.android.tzdata@350090000
none                 0    0     0   0% /config
/dev/block/dm-44  219G 1.6G  217G   1% /data
tmpfs             5.3G    0  5.3G   0% /data_mirror
/dev/block/dm-44     -    -     -    - /data_mirror/cur_profiles
/dev/block/dm-44     -    -     -    - /data_mirror/data_ce/null
/dev/block/dm-44     -    -     -    - /data_mirror/data_ce/null/0
/dev/block/dm-44     -    -     -    - /data_mirror/data_de/null
/dev/block/dm-44     -    -     -    - /data_mirror/misc_ce/null
/dev/block/dm-44     -    -     -    - /data_mirror/misc_de/null
/dev/block/dm-44     -    -     -    - /data_mirror/ref_profiles
/dev/block/dm-44     -    -     -    - /data/user/0
tmpfs             5.3G 3.1M  5.3G   1% /dev
binder               0    0     0   0% /dev/binderfs
none                 0    0     0   0% /dev/blkio
none                 0    0     0   0% /dev/cpuctl
none                 0    0     0   0% /dev/cpuset
none                 0    0     0   0% /dev/memcg
devpts               0    0     0   0% /dev/pts
adb                  0    0     0   0% /dev/usb-ffs/adb
mtp                  0    0     0   0% /dev/usb-ffs/mtp
ptp                  0    0     0   0% /dev/usb-ffs/ptp
tmpfs             5.3G 724K  5.3G   1% /linkerconfig
tmpfs                -    -     -    - /linkerconfig
/dev/block/sda53   10M 124K  9.3M   2% /metadata
tmpfs             5.3G    0  5.3G   0% /mnt
tmpfs                -    -     -    - /mnt/androidwritable
/dev/fuse            -    -     -    - /mnt/androidwritable/0/emulated
tmpfs                -    -     -    - /mnt/installer
/dev/fuse            -    -     -    - /mnt/installer/0/emulated
/dev/block/dm-44     -    -     -    - /mnt/pass_through/0/emulated
/dev/fuse            -    -     -    - /mnt/user/0/emulated
/dev/block/sda3    27M 1.8M   24M   8% /mnt/vendor/persist
/dev/block/sda76  1.4G 724M  748M  50% /odm
/dev/block/dm-10     -    -     -    - /oem
proc                 0    0     0   0% /proc
/dev/block/dm-9   320M 269M   45M  86% /product
tmpfs                -    -     -    - /storage
/dev/fuse         219G 1.6G  217G   1% /storage/emulated
sysfs                0    0     0   0% /sys
bpf                  0    0     0   0% /sys/fs/bpf
none                 0    0     0   0% /sys/fs/cgroup
none                 0    0     0   0% /sys/fs/fuse/connections
pstore               0    0     0   0% /sys/fs/pstore
selinuxfs            0    0     0   0% /sys/fs/selinux
debugfs              0    0     0   0% /sys/kernel/debug
tracefs              -    -     -    - /sys/kernel/debug/tracing
tracefs              0    0     0   0% /sys/kernel/tracing
/dev/block/dm-8   240M 190M   45M  81% /system_ext
/dev/block/sda76     -    -     -    - /system_ext/app/datastatusnotification
/dev/block/sda76     -    -     -    - /system_ext/app/embms
/dev/block/sda76     -    -     -    - /system_ext/app/QtiTelephonyService
/dev/block/sda76     -    -     -    - /system_ext/app/uceShimService
/dev/block/sda76     -    -     -    - /system_ext/app/uimgbaservice
/dev/block/sda76     -    -     -    - /system_ext/app/uimlpaservice
/dev/block/sda76     -    -     -    - /system_ext/framework/com.qualcomm.qti.imscmservice-V2.0-java.jar
/dev/block/sda76     -    -     -    - /system_ext/framework/com.qualcomm.qti.imscmservice-V2.1-java.jar
/dev/block/sda76     -    -     -    - /system_ext/framework/com.qualcomm.qti.imscmservice-V2.2-java.jar
/dev/block/sda76     -    -     -    - /system_ext/framework/embmslibrary.jar
/dev/block/sda76     -    -     -    - /system_ext/framework/ims-ext-common.jar
/dev/block/sda76     -    -     -    - /system_ext/framework/qcrilhook.jar
/dev/block/sda76     -    -     -    - /system_ext/framework/qmapbridge.jar
/dev/block/sda76     -    -     -    - /system_ext/framework/qti-telephony-hidl-wrapper.jar
/dev/block/sda76     -    -     -    - /system_ext/framework/qti-telephony-utils.jar
/dev/block/sda76     -    -     -    - /system_ext/framework/uimgbalibrary.jar
/dev/block/sda76     -    -     -    - /system_ext/framework/uimgbamanagerlibrary.jar
/dev/block/sda76     -    -     -    - /system_ext/framework/uimlpalibrary.jar
/dev/block/sda76     -    -     -    - /system_ext/framework/uimservicelibrary.jar
/dev/block/sda76     -    -     -    - /system_ext/framework/vendor.qti.hardware.data.connection-V1.0-java.jar
/dev/block/sda76     -    -     -    - /system_ext/framework/vendor.qti.hardware.data.connection-V1.1-java.jar
/dev/block/sda76     -    -     -    - /system_ext/framework/vendor.qti.hardware.data.dynamicdds-V1.0-java.jar
/dev/block/sda76     -    -     -    - /system_ext/framework/vendor.qti.ims.callinfo-V1.0-java.jar
/dev/block/sda76     -    -     -    - /system_ext/framework/vendor.qti.ims.rcsconfig-V1.0-java.jar
/dev/block/sda76     -    -     -    - /system_ext/priv-app/ims
tmpfs             5.3G    0  5.3G   0% /tmp
/dev/block/dm-10  209M 158M   46M  78% /vendor
/dev/block/sda66   64M 1.8M   62M   3% /vendor/bt_firmware
/dev/block/sda67   59M  52M  5.2M  91% /vendor/dsp
/dev/block/sda65  650M 221M  429M  34% /vendor/firmware_mnt
```


## Devices

```
/dev:
total 12
crw-------  1 root        root        237,   4 1970-01-01 00:00 0:0:0:0
crw-------  1 root        root        237,   5 1970-01-01 00:00 0:0:0:1
crw-------  1 root        root        237,   6 1970-01-01 00:00 0:0:0:2
crw-------  1 root        root        237,   2 1970-01-01 00:00 0:0:0:49456
crw-------  1 system      system      237,   1 1970-01-01 00:00 0:0:0:49476
crw-------  1 root        root        237,   0 1970-01-01 00:00 0:0:0:49488
drwx--x--x  3 root        root            7020 1970-01-01 00:00 __properties__
crw-rw-r--  1 system      system      505,   0 1970-01-01 00:00 adsprpc-smd
crw-rw-r--  1 system      system      505,   1 1970-01-01 00:00 adsprpc-smd-secure
crw-------  1 root        root        235,   1 1970-01-01 00:00 apr_apps2
crw-rw-rw-  1 root        root         10, 127 1970-01-01 00:00 ashmem
crw-rw-rw-  1 root        root         10, 127 1970-01-01 00:00 ashmem36545cfb-31cb-48f4-896a-d9f5c3c9d28a
crw-r-----  1 radio       radio       235,   0 1970-01-01 00:00 at_mdm0
crw-r-----  1 radio       radio       473,   0 1970-01-01 00:00 at_usb0
crw-r-----  1 radio       radio       473,   1 1970-01-01 00:00 at_usb1
crw-rw----  1 system      audio       493,   0 1970-01-01 00:00 aud_pasthru_adsp
lrwxrwxrwx  1 root        root              20 1970-01-01 00:00 binder -> /dev/binderfs/binder
drwxr-xr-x  4 root        root               0 1970-01-01 00:00 binderfs
dr-xr-xr-x  3 system      system             0 1970-01-01 00:00 blkio
drwxr-xr-x  6 root        root            3960 2024-11-04 17:36 block
drwxr-xr-x  3 root        root              60 1970-01-01 00:00 boringssl
crw-------  1 root        root        488,   0 1970-01-01 00:00 btfmslim
crw-rw----  1 bluetooth   bluetooth   494,   0 1970-01-01 00:00 btpower
drwxr-xr-x  3 root        root              60 1970-01-01 00:00 bus
drwx--x--x  2 system      system            60 1970-01-01 00:00 cgroup_info
crw-------  1 root        root          5,   1 1970-01-01 00:00 console
crw-------  1 root        root         10, 125 1970-01-01 00:00 cpu_dma_latency
-r--r--r--  1 root        root               7 1970-01-01 00:00 cpu_variant:arm
-r--r--r--  1 root        root               7 1970-01-01 00:00 cpu_variant:arm64
dr-xr-xr-x 11 system      system             0 1970-01-01 00:00 cpuctl
dr-xr-xr-x  8 system      system             0 1970-01-01 00:00 cpuset
crw-rw----  1 system      camera      483,   0 1970-01-01 00:00 cvp
crw-------  1 root        root         10, 236 1970-01-01 00:00 device-mapper
drwxr-xr-x  2 root        root              40 1970-01-01 00:00 dm-user
drwxr-xr-x  2 root        root             340 1970-01-01 00:00 dma_heap
crw-rw----  1 usb         usb         502,   1 1970-01-01 00:00 dpl_ctrl
drwxr-xr-x  2 root        root              80 1970-01-01 00:00 dri
-rw-r--r--  1 logd        logd              24 1970-01-01 00:00 event-log-tags
lrwxrwxrwx  1 root        root              13 1970-01-01 00:00 fd -> /proc/self/fd
crw-rw-r--  1 system      input        10, 124 1970-01-01 00:00 fingerprint
drwxrwx---  2 root        system            60 2024-11-04 17:36 fscklogs
crw-rw-rw-  1 root        root          1,   7 1970-01-01 00:00 full
crw-------  1 root        root         10, 229 1970-01-01 00:00 fuse
crw-------  1 root        root        254,   0 1970-01-01 00:00 gpiochip0
crw-------  1 root        root        254,   1 1970-01-01 00:00 gpiochip1
crw-------  1 root        root        254,   2 1970-01-01 00:00 gpiochip2
crw-------  1 root        root        254,   3 1970-01-01 00:00 gpiochip3
crw-------  1 root        root        254,   4 1970-01-01 00:00 gpiochip4
crw-------  1 root        root        254,   5 1970-01-01 00:00 gpiochip5
crw-------  1 root        root        254,   6 1970-01-01 00:00 gpiochip6
crw-------  1 root        root        254,   7 1970-01-01 00:00 gpiochip7
crw-------  1 root        root        229,   0 1970-01-01 00:00 hvc0
crw-------  1 root        root        229,   1 1970-01-01 00:00 hvc1
crw-------  1 root        root        229,  10 1970-01-01 00:00 hvc10
crw-------  1 root        root        229,  11 1970-01-01 00:00 hvc11
crw-------  1 root        root        229,  12 1970-01-01 00:00 hvc12
crw-------  1 root        root        229,  13 1970-01-01 00:00 hvc13
crw-------  1 root        root        229,  14 1970-01-01 00:00 hvc14
crw-------  1 root        root        229,  15 1970-01-01 00:00 hvc15
crw-------  1 root        root        229,  16 1970-01-01 00:00 hvc16
crw-------  1 root        root        229,  17 1970-01-01 00:00 hvc17
crw-------  1 root        root        229,  18 1970-01-01 00:00 hvc18
crw-------  1 root        root        229,  19 1970-01-01 00:00 hvc19
crw-------  1 root        root        229,   2 1970-01-01 00:00 hvc2
crw-------  1 root        root        229,  20 1970-01-01 00:00 hvc20
crw-------  1 root        root        229,  21 1970-01-01 00:00 hvc21
crw-------  1 root        root        229,  22 1970-01-01 00:00 hvc22
crw-------  1 root        root        229,  23 1970-01-01 00:00 hvc23
crw-------  1 root        root        229,  24 1970-01-01 00:00 hvc24
crw-------  1 root        root        229,  25 1970-01-01 00:00 hvc25
crw-------  1 root        root        229,  26 1970-01-01 00:00 hvc26
crw-------  1 root        root        229,  27 1970-01-01 00:00 hvc27
crw-------  1 root        root        229,  28 1970-01-01 00:00 hvc28
crw-------  1 root        root        229,  29 1970-01-01 00:00 hvc29
crw-------  1 root        root        229,   3 1970-01-01 00:00 hvc3
crw-------  1 root        root        229,  30 1970-01-01 00:00 hvc30
crw-------  1 root        root        229,  31 1970-01-01 00:00 hvc31
crw-------  1 root        root        229,  32 1970-01-01 00:00 hvc32
crw-------  1 root        root        229,  33 1970-01-01 00:00 hvc33
crw-------  1 root        root        229,  34 1970-01-01 00:00 hvc34
crw-------  1 root        root        229,  35 1970-01-01 00:00 hvc35
crw-------  1 root        root        229,  36 1970-01-01 00:00 hvc36
crw-------  1 root        root        229,  37 1970-01-01 00:00 hvc37
crw-------  1 root        root        229,  38 1970-01-01 00:00 hvc38
crw-------  1 root        root        229,  39 1970-01-01 00:00 hvc39
crw-------  1 root        root        229,   4 1970-01-01 00:00 hvc4
crw-------  1 root        root        229,  40 1970-01-01 00:00 hvc40
crw-------  1 root        root        229,  41 1970-01-01 00:00 hvc41
crw-------  1 root        root        229,  42 1970-01-01 00:00 hvc42
crw-------  1 root        root        229,  43 1970-01-01 00:00 hvc43
crw-------  1 root        root        229,  44 1970-01-01 00:00 hvc44
crw-------  1 root        root        229,  45 1970-01-01 00:00 hvc45
crw-------  1 root        root        229,  46 1970-01-01 00:00 hvc46
crw-------  1 root        root        229,  47 1970-01-01 00:00 hvc47
crw-------  1 root        root        229,  48 1970-01-01 00:00 hvc48
crw-------  1 root        root        229,  49 1970-01-01 00:00 hvc49
crw-------  1 root        root        229,   5 1970-01-01 00:00 hvc5
crw-------  1 root        root        229,  50 1970-01-01 00:00 hvc50
crw-------  1 root        root        229,  51 1970-01-01 00:00 hvc51
crw-------  1 root        root        229,  52 1970-01-01 00:00 hvc52
crw-------  1 root        root        229,  53 1970-01-01 00:00 hvc53
crw-------  1 root        root        229,  54 1970-01-01 00:00 hvc54
crw-------  1 root        root        229,  55 1970-01-01 00:00 hvc55
crw-------  1 root        root        229,  56 1970-01-01 00:00 hvc56
crw-------  1 root        root        229,  57 1970-01-01 00:00 hvc57
crw-------  1 root        root        229,  58 1970-01-01 00:00 hvc58
crw-------  1 root        root        229,  59 1970-01-01 00:00 hvc59
crw-------  1 root        root        229,   6 1970-01-01 00:00 hvc6
crw-------  1 root        root        229,  60 1970-01-01 00:00 hvc60
crw-------  1 root        root        229,  61 1970-01-01 00:00 hvc61
crw-------  1 root        root        229,  62 1970-01-01 00:00 hvc62
crw-------  1 root        root        229,  63 1970-01-01 00:00 hvc63
crw-------  1 root        root        229,   7 1970-01-01 00:00 hvc7
crw-------  1 root        root        229,   8 1970-01-01 00:00 hvc8
crw-------  1 root        root        229,   9 1970-01-01 00:00 hvc9
cr--------  1 prng_seeder prng_seeder  10, 183 1970-01-01 00:00 hw_random
lrwxrwxrwx  1 root        root              22 1970-01-01 00:00 hwbinder -> /dev/binderfs/hwbinder
drwxr-xr-x  2 root        root             180 1970-01-01 00:00 input
crw-rw----  1 system      net_admin   487,   0 1970-01-01 00:00 ipa
crw-------  1 root        root        478,   0 1970-01-01 00:00 ipaIpv6CTTable
crw-rw----  1 net_admin   net_admin   479,   0 1970-01-01 00:00 ipaNatTable
crw-rw----  1 system      radio       486,   0 1970-01-01 00:00 ipa_adpl
crw-------  1 root        root        476,   0 1970-01-01 00:00 ipa_lnx_stats_ioctl
crw-rw----  1 system      radio       485,   0 1970-01-01 00:00 ipa_odl_ctl
crw-------  1 root        root        477,   0 1970-01-01 00:00 ipa_tethering_bridge
crw-rw-rw-  1 system      system      489,   0 1970-01-01 00:00 kgsl-3d0
crw-------  1 root        root          1,  11 1970-01-01 00:00 kmsg
crw--w--w-  1 root        root          1,  11 1970-01-01 00:00 kmsg_debug
crw-------  1 root        root         10, 237 1970-01-01 00:00 loop-control
crw-rw----  1 system      camera      245,   0 1970-01-01 00:00 media0
drwxr-xr-x  2 root        root             360 1970-01-01 00:00 mem_buf_vm
crw-rw-r--  1 system      system      234,   0 1970-01-01 00:00 membuf
dr-xr-xr-x  4 root        root               0 1970-01-01 00:00 memcg
crw-------  1 root        root        256,   0 1970-01-01 00:00 msm-rng
crw-------  1 root        root        509,   0 1970-01-01 00:00 msm_adsp_sleepmon
crw-rw----  1 system      audio       472,   0 1970-01-01 00:00 msm_audio_ion
crw-rw----  1 system      audio       471,   0 1970-01-01 00:00 msm_audio_ion_cma
crw-------  1 root        root        495,   0 1970-01-01 00:00 msm_hdcp
crw-------  1 root        root        251,   0 1970-01-01 00:00 msm_sps
drwxr-xr-x  2 root        root              60 1970-01-01 00:00 net
crw-rw-rw-  1 root        root          1,   3 1970-01-01 00:00 null
c-w--w--w-  1 root        log         252,   0 1970-01-01 00:00 pmsg0
crw-rw----  1 radio       vpn         108,   0 1970-01-01 00:00 ppp
crw-rw-rw-  1 root        root          5,   2 2024-11-04 17:42 ptmx
drwxr-xr-x  2 root        root               0 1970-01-01 00:00 pts
crw-rw----  1 system      drmrpc      482,   0 1970-01-01 00:00 qce
crw-rw----  1 system      drmrpc      491,   0 1970-01-01 00:00 qseecom
crw-r-----  1 system      system       81,   0 1970-01-01 00:00 radio0
crw-rw-rw-  1 root        root          1,   8 1970-01-01 00:00 random
crw-------  1 root        root        484,   0 1970-01-01 00:00 remoteproc-adsp-md
crw-------  1 root        root        484,   1 1970-01-01 00:00 remoteproc-cdsp-md
crw-------  1 root        root        484,   3 1970-01-01 00:00 remoteproc-mss-md
crw-------  1 root        root        484,   2 1970-01-01 00:00 remoteproc-slpi-md
crw-------  1 root        root        240,   0 1970-01-01 00:00 remoteproc0
crw-------  1 root        root        240,   1 1970-01-01 00:00 remoteproc1
crw-------  1 root        root        240,   2 1970-01-01 00:00 remoteproc2
crw-------  1 root        root        240,   3 1970-01-01 00:00 remoteproc3
crw-------  1 root        root        240,   4 1970-01-01 00:00 remoteproc4
crw-rw----  1 bluetooth   bluetooth    10, 242 1970-01-01 00:00 rfkill
crw-rw----  1 usb         usb         502,   0 1970-01-01 00:00 rmnet_ctrl
crw-rw----  1 root        system      480,   0 1970-01-01 00:00 sensors
crw-------  1 root        root         21,   0 1970-01-01 00:00 sg0
crw-------  1 root        root         21,   1 1970-01-01 00:00 sg1
crw-------  1 root        root         21,   2 1970-01-01 00:00 sg2
crw-------  1 root        root         21,   3 1970-01-01 00:00 sg3
crw-------  1 root        root         21,   4 1970-01-01 00:00 sg4
crw-------  1 root        root         21,   5 1970-01-01 00:00 sg5
crw-rw----  1 system      system      490,   0 1970-01-01 00:00 smcinvoke
crw-rw----  1 radio       radio       235,   5 1970-01-01 00:00 smd11
crw-rw----  1 bluetooth   bluetooth   235,   3 1970-01-01 00:00 smd7
crw-------  1 root        root        235,   4 1970-01-01 00:00 smd8
crw-r-----  1 radio       radio       235,   2 1970-01-01 00:00 smdcntl8
crw-------  1 root        root         10, 231 1970-01-01 00:00 snapshot
drwxr-xr-x  2 root        root             700 1970-01-01 00:00 snd
drwxr-xr-x 17 root        root             940 2024-11-04 17:41 socket
crw-------  1 root        root        492,   0 1970-01-01 00:00 spec_sync
crw-rw----  1 system      system      481,   0 1970-01-01 00:00 spss_utils
crw-------  1 root        root        510,   0 1970-01-01 00:00 stats
lrwxrwxrwx  1 root        root              15 1970-01-01 00:00 stderr -> /proc/self/fd/2
lrwxrwxrwx  1 root        root              15 1970-01-01 00:00 stdin -> /proc/self/fd/0
lrwxrwxrwx  1 root        root              15 1970-01-01 00:00 stdout -> /proc/self/fd/1
crw-rw----  1 system      camera      501,   0 1970-01-01 00:00 synx_device
drwxr-xr-x  4 system      system            80 1970-01-01 00:00 sys
crw-rw-rw-  1 root        root          5,   0 1970-01-01 00:00 tty
crw-------  1 root        root        508,   0 1970-01-01 00:00 ttyEUD0
crw-rw----  1 bluetooth   bluetooth   506,   0 2024-11-04 17:37 ttyHS0
crw-rw----  1 system      vpn          10, 200 1970-01-01 00:00 tun
crw-------  1 root        root        237,   3 1970-01-01 00:00 ufs-bsg0
crw-rw----  1 uhid        uhid         10, 239 1970-01-01 00:00 uhid
crw-rw----  1 uhid        uhid         10, 223 1970-01-01 00:00 uinput
crw-rw----  1 system      system      504,   0 1970-01-01 00:00 uio0
crw-rw-rw-  1 root        root          1,   9 1970-01-01 00:00 urandom
drwxrwx---  5 shell       shell            100 1970-01-01 00:00 usb-ffs
crw-rw----  1 root        usb          10, 123 1970-01-01 00:00 usb_accessory
crw-rw-rw-  1 root        root         10, 241 1970-01-01 00:00 vhost-vsock
crw-rw----  1 system      camera       81,   1 1970-01-01 00:00 video32
crw-rw----  1 system      camera       81,   2 1970-01-01 00:00 video33
lrwxrwxrwx  1 root        root              23 1970-01-01 00:00 vndbinder -> /dev/binderfs/vndbinder
crw-------  1 root        root         10, 126 1970-01-01 00:00 vsock
crw-rw----  1 wifi        wifi        474,   0 1970-01-01 00:00 wlan
crw-rw----  1 system      net_admin   475,   0 1970-01-01 00:00 wwan_ioctl
crw-rw-rw-  1 root        root          1,   5 1970-01-01 00:00 zero

/dev/__properties__:
total 1592
drwx--x--x 2 root root   7000 1970-01-01 00:00 appcompat_override
-r--r--r-- 1 root root 131072 1970-01-01 00:00 properties_serial
-r--r--r-- 1 root root  93136 1970-01-01 00:00 property_info
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:aac_drc_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:aaudio_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ab_update_gki_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:adaptive_haptics_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:adbd_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:adbd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:apex_ready_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:apexd_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:apexd_payload_metadata_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:apexd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:apexd_select_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:apk_verity_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:arm64_memtag_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:audio_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:audio_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:binder_cache_bluetooth_server_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:binder_cache_system_server_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:binder_cache_telephony_server_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bluetooth_a2dp_offload_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bluetooth_audio_hal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bluetooth_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bluetooth_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:boot_status_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bootanim_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bootanim_system_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bootloader_boot_reason_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bootloader_prop:s0
-r--r--r-- 1 root root 131072 2024-11-04 17:36 u:object_r:boottime_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:boottime_public_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bpf_progs_loaded_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bq_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:build_attestation_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:build_bootimage_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:build_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:build_odm_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:build_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:build_vendor_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:camera2_extensions_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:camera_calibration_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:camera_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:camera_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:camerax_extensions_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:charger_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:charger_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:charger_status_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:codec2_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:cold_boot_done_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:composd_vm_art_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:composd_vm_vendor_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:cppreopt_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:cpu_variant_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:crashrecovery_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_adbd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_apex_load_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_apexd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_bootanim_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_bugreport_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_console_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_default_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_dumpstate_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_fuse_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_gsid_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_interface_restart_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_interface_start_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_interface_stop_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_mdnsd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_mediatranscoding_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_odsign_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_restart_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_rildaemon_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_sigstop_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_snapuserd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_start_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_stop_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dalvik_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dalvik_dynamic_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dalvik_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dalvik_runtime_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dck_prop:s0
-r--r--r-- 1 root root 131072 2024-11-04 17:36 u:object_r:debug_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:debugfs_restriction_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:debuggerd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:default_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_aconfig_flags_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_activity_manager_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_boot_count_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_camera_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_configuration_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_connectivity_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_core_experiments_team_internal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_edgetpu_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_input_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_lmkd_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_media_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_memory_safety_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_memory_safety_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_mglru_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_netd_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_nnapi_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_profcollect_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_remote_key_provisioning_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_reset_performed_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_runtime_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_runtime_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_statsd_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_statsd_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_storage_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_surface_flinger_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_swcodec_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_sys_traced_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_tethering_u_or_later_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_vendor_system_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_vendor_system_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_virtualization_framework_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_window_manager_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_logging_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dhcp_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dmesgd_start_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:drm_forcel3_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:drm_service_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dumpstate_options_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dumpstate_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dynamic_system_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:enable_16k_pages_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:exported3_system_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:exported_bluetooth_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:exported_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:exported_default_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:exported_dumpstate_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:exported_overlay_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:exported_pm_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:exported_system_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:fastbootd_protocol_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ffs_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ffs_control_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:fingerprint_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:firstboot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:framework_status_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:framework_watchdog_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:future_pm_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:game_manager_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:gesture_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:graphics_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:graphics_config_writable_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:gsid_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:gwp_asan_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hal_dumpstate_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hal_instrumentation_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hdmi_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:heapprofd_enabled_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:heapprofd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hidl_memory_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hvdcp_opti_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hw_timeout_multiplier_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hwservicemanager_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hypervisor_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hypervisor_pvmfw_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hypervisor_restricted_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hypervisor_virtualizationmanager_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:incremental_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:init_perf_lsm_hooks_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:init_service_status_private_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:init_service_status_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:init_storage_prop:s0
-r--r--r-- 1 root root 131072 2024-11-04 17:36 u:object_r:init_svc_debug_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:input_device_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:keyguard_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:keymaster_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:keystore_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:keystore_crash_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:keystore_listen_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:last_boot_reason_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:libc_debug_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:llkd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:lmkd_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:lmkd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:locale_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:localization_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:log_file_logger_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:log_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:log_tag_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:logd_auditrate_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:logd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:logpersistd_logging_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:lower_kptr_restrict_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:lowpan_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:lpdumpd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:media_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:media_variant_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:mediadrm_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:misctrl_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:mm_events_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:mmc_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:mock_ota_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:module_sdkextensions_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:net_464xlat_fromvendor_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:net_connectivity_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:net_dns_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:net_radio_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:net_rmnet_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:netd_stable_secret_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:next_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:nfc_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:nnapi_ext_deny_product_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:odsign_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:oem_unlock_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ota_build_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ota_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:overlay_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:packagemanager_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:pan_result_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:perf_drop_caches_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:permissive_mte_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:persist_debug_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:persist_sysui_builder_extras_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:persist_sysui_ranking_update_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:persist_vendor_debug_wifi_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:persist_wm_debug_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:persistent_properties_ready_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:pm_archiving_enabled_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:pm_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:power_debug_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:powerctl_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:profcollectd_node_id_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:property_service_version_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:provisioned_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:qcom_ims_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:qemu_hw_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:qemu_sf_lcd_density_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:quick_start_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:radio_cdma_ecm_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:radio_control_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:radio_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:rebootescrow_hal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:recovery_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:recovery_usb_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:remote_prov_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:restorecon_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:retaildemo_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:rollback_test_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:safemode_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:sendbug_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:sensors_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:sensors_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:serialno_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:servicemanager_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:setupwizard_mode_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:setupwizard_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:shell_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:smart_idle_maint_enabled_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:snapuserd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:soc_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:socket_hook_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:sqlite_log_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:storage_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:storagemanager_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:surfaceflinger_color_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:surfaceflinger_display_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:surfaceflinger_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:suspend_debug_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:suspend_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:system_adbd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:system_audio_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:system_boot_reason_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:system_jvmti_agent_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:system_lmk_prop:s0
-r--r--r-- 1 root root 131072 2024-11-04 17:36 u:object_r:system_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:system_trace_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:system_user_mode_emulation_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:systemsound_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:tee_listener_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:telephony_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:telephony_status_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:test_boot_reason_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:test_harness_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:theme_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:threadnetwork_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:time_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:timezone_metadata_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:timezone_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:tombstone_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:traced_enabled_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:traced_lazy_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:traced_oome_heap_session_count_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:traced_perf_enabled_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:tuner_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:tuner_server_ctl_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:uprobestats_start_with_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:usb_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:usb_control_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:usb_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:usb_uvc_enabled_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:use_memfd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:userdebug_or_eng_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:userspace_reboot_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:userspace_reboot_exported_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:userspace_reboot_log_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:userspace_reboot_test_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vehicle_hal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_adbtcpes_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_bluetooth_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_camera_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_cash_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_ctl_qcrild_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_data_qmipriod_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_data_shsusr_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_default_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_device_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_dispcal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_health_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_keymaster_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_net_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_peripheral_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_powerhal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_radio_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_security_patch_level_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_socket_hook_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_somc_cust_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_somc_modemswitcher_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_tee_listener_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_timekeep_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_usb_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_usb_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_wifi_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:verity_status_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:virtual_ab_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:virtual_face_hal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:virtual_fingerprint_hal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:virtualizationservice_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vndk_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vold_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vold_post_fs_data_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vold_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vold_status_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vts_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vts_status_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:wc_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:wifi_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:wifi_hal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:wifi_log_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:wifi_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:zram_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:zram_control_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:zygote_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:zygote_wrap_prop:s0

/dev/__properties__/appcompat_override:
total 1592
-r--r--r-- 1 root root 131072 1970-01-01 00:00 properties_serial
-r--r--r-- 1 root root  93136 1970-01-01 00:00 property_info
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:aac_drc_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:aaudio_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ab_update_gki_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:adaptive_haptics_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:adbd_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:adbd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:apex_ready_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:apexd_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:apexd_payload_metadata_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:apexd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:apexd_select_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:apk_verity_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:arm64_memtag_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:audio_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:audio_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:binder_cache_bluetooth_server_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:binder_cache_system_server_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:binder_cache_telephony_server_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bluetooth_a2dp_offload_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bluetooth_audio_hal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bluetooth_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bluetooth_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:boot_status_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bootanim_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bootanim_system_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bootloader_boot_reason_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bootloader_prop:s0
-r--r--r-- 1 root root 131072 2024-11-04 17:36 u:object_r:boottime_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:boottime_public_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bpf_progs_loaded_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:bq_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:build_attestation_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:build_bootimage_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:build_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:build_odm_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:build_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:build_vendor_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:camera2_extensions_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:camera_calibration_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:camera_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:camera_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:camerax_extensions_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:charger_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:charger_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:charger_status_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:codec2_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:cold_boot_done_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:composd_vm_art_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:composd_vm_vendor_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:cppreopt_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:cpu_variant_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:crashrecovery_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_adbd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_apex_load_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_apexd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_bootanim_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_bugreport_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_console_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_default_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_dumpstate_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_fuse_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_gsid_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_interface_restart_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_interface_start_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_interface_stop_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_mdnsd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_mediatranscoding_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_odsign_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_restart_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_rildaemon_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_sigstop_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_snapuserd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_start_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ctl_stop_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dalvik_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dalvik_dynamic_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dalvik_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dalvik_runtime_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dck_prop:s0
-r--r--r-- 1 root root 131072 2024-11-04 17:36 u:object_r:debug_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:debugfs_restriction_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:debuggerd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:default_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_aconfig_flags_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_activity_manager_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_boot_count_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_camera_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_configuration_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_connectivity_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_core_experiments_team_internal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_edgetpu_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_input_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_lmkd_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_media_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_memory_safety_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_memory_safety_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_mglru_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_netd_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_nnapi_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_profcollect_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_remote_key_provisioning_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_reset_performed_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_runtime_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_runtime_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_statsd_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_statsd_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_storage_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_surface_flinger_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_swcodec_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_sys_traced_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_tethering_u_or_later_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_vendor_system_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_vendor_system_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_virtualization_framework_native_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_config_window_manager_native_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:device_logging_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dhcp_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dmesgd_start_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:drm_forcel3_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:drm_service_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dumpstate_options_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dumpstate_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:dynamic_system_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:enable_16k_pages_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:exported3_system_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:exported_bluetooth_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:exported_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:exported_default_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:exported_dumpstate_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:exported_overlay_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:exported_pm_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:exported_system_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:fastbootd_protocol_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ffs_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ffs_control_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:fingerprint_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:firstboot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:framework_status_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:framework_watchdog_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:future_pm_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:game_manager_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:gesture_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:graphics_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:graphics_config_writable_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:gsid_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:gwp_asan_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hal_dumpstate_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hal_instrumentation_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hdmi_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:heapprofd_enabled_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:heapprofd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hidl_memory_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hvdcp_opti_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hw_timeout_multiplier_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hwservicemanager_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hypervisor_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hypervisor_pvmfw_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hypervisor_restricted_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:hypervisor_virtualizationmanager_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:incremental_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:init_perf_lsm_hooks_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:init_service_status_private_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:init_service_status_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:init_storage_prop:s0
-r--r--r-- 1 root root 131072 2024-11-04 17:36 u:object_r:init_svc_debug_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:input_device_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:keyguard_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:keymaster_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:keystore_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:keystore_crash_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:keystore_listen_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:last_boot_reason_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:libc_debug_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:llkd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:lmkd_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:lmkd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:locale_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:localization_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:log_file_logger_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:log_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:log_tag_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:logd_auditrate_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:logd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:logpersistd_logging_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:lower_kptr_restrict_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:lowpan_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:lpdumpd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:media_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:media_variant_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:mediadrm_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:misctrl_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:mm_events_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:mmc_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:mock_ota_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:module_sdkextensions_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:net_464xlat_fromvendor_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:net_connectivity_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:net_dns_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:net_radio_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:net_rmnet_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:netd_stable_secret_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:next_boot_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:nfc_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:nnapi_ext_deny_product_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:odsign_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:oem_unlock_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ota_build_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:ota_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:overlay_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:packagemanager_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:pan_result_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:perf_drop_caches_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:permissive_mte_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:persist_debug_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:persist_sysui_builder_extras_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:persist_sysui_ranking_update_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:persist_vendor_debug_wifi_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:persist_wm_debug_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:persistent_properties_ready_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:pm_archiving_enabled_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:pm_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:power_debug_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:powerctl_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:profcollectd_node_id_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:property_service_version_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:provisioned_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:qcom_ims_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:qemu_hw_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:qemu_sf_lcd_density_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:quick_start_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:radio_cdma_ecm_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:radio_control_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:radio_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:rebootescrow_hal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:recovery_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:recovery_usb_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:remote_prov_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:restorecon_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:retaildemo_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:rollback_test_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:safemode_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:sendbug_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:sensors_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:sensors_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:serialno_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:servicemanager_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:setupwizard_mode_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:setupwizard_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:shell_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:smart_idle_maint_enabled_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:snapuserd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:soc_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:socket_hook_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:sqlite_log_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:storage_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:storagemanager_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:surfaceflinger_color_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:surfaceflinger_display_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:surfaceflinger_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:suspend_debug_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:suspend_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:system_adbd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:system_audio_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:system_boot_reason_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:system_jvmti_agent_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:system_lmk_prop:s0
-r--r--r-- 1 root root 131072 2024-11-04 17:36 u:object_r:system_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:system_trace_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:system_user_mode_emulation_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:systemsound_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:tee_listener_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:telephony_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:telephony_status_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:test_boot_reason_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:test_harness_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:theme_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:threadnetwork_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:time_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:timezone_metadata_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:timezone_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:tombstone_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:traced_enabled_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:traced_lazy_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:traced_oome_heap_session_count_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:traced_perf_enabled_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:tuner_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:tuner_server_ctl_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:uprobestats_start_with_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:usb_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:usb_control_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:usb_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:usb_uvc_enabled_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:use_memfd_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:userdebug_or_eng_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:userspace_reboot_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:userspace_reboot_exported_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:userspace_reboot_log_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:userspace_reboot_test_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vehicle_hal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_adbtcpes_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_bluetooth_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_camera_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_cash_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_ctl_qcrild_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_data_qmipriod_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_data_shsusr_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_default_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_device_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_dispcal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_health_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_keymaster_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_net_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_peripheral_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_powerhal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_radio_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_security_patch_level_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_socket_hook_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_somc_cust_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_somc_modemswitcher_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_tee_listener_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_timekeep_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_usb_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_usb_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vendor_wifi_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:verity_status_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:virtual_ab_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:virtual_face_hal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:virtual_fingerprint_hal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:virtualizationservice_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vndk_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vold_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vold_post_fs_data_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vold_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vold_status_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vts_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:vts_status_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:wc_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:wifi_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:wifi_hal_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:wifi_log_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:wifi_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:zram_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:zram_control_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:zygote_config_prop:s0
-r--r--r-- 1 root root 131072 1970-01-01 00:00 u:object_r:zygote_wrap_prop:s0

/dev/binderfs:
total 0
crw-rw-rw- 1 root root 497,   1 1970-01-01 00:00 binder
crw------- 1 root root 497,   0 1970-01-01 00:00 binder-control
drwxr-xr-x 3 root root        0 1970-01-01 00:00 binder_logs
drwxr-xr-x 2 root root        0 1970-01-01 00:00 features
crw-rw-rw- 1 root root 497,   2 1970-01-01 00:00 hwbinder
crw-rw-rw- 1 root root 497,   3 1970-01-01 00:00 vndbinder

/dev/binderfs/binder_logs:
total 0
-r--r--r-- 1 root root 0 1970-01-01 00:00 failed_transaction_log
drwxr-xr-x 2 root root 0 2024-11-04 17:43 proc
-r--r--r-- 1 root root 0 1970-01-01 00:00 state
-r--r--r-- 1 root root 0 1970-01-01 00:00 stats
-r--r--r-- 1 root root 0 1970-01-01 00:00 transaction_log
-r--r--r-- 1 root root 0 1970-01-01 00:00 transactions

/dev/binderfs/binder_logs/proc:
total 0
-r--r--r-- 1 root root 0 1970-01-01 00:00 1064
-r--r--r-- 1 root root 0 1970-01-01 00:00 1140
-r--r--r-- 1 root root 0 1970-01-01 00:00 1260
-r--r--r-- 1 root root 0 1970-01-01 00:00 1263
-r--r--r-- 1 root root 0 2024-11-04 17:36 1284
-r--r--r-- 1 root root 0 2024-11-04 17:36 1792
-r--r--r-- 1 root root 0 2024-11-04 17:36 1795
-r--r--r-- 1 root root 0 2024-11-04 17:36 1919
-r--r--r-- 1 root root 0 2024-11-04 17:36 1983
-r--r--r-- 1 root root 0 2024-11-04 17:36 1997
-r--r--r-- 1 root root 0 2024-11-04 17:36 1999
-r--r--r-- 1 root root 0 2024-11-04 17:36 2001
-r--r--r-- 1 root root 0 2024-11-04 17:36 2003
-r--r--r-- 1 root root 0 2024-11-04 17:36 2020
-r--r--r-- 1 root root 0 2024-11-04 17:36 2055
-r--r--r-- 1 root root 0 2024-11-04 17:36 2107
-r--r--r-- 1 root root 0 2024-11-04 17:36 2307
-r--r--r-- 1 root root 0 2024-11-04 17:36 2349
-r--r--r-- 1 root root 0 2024-11-04 17:36 2366
-r--r--r-- 1 root root 0 2024-11-04 17:36 2373
-r--r--r-- 1 root root 0 2024-11-04 17:36 2383
-r--r--r-- 1 root root 0 2024-11-04 17:36 2389
-r--r--r-- 1 root root 0 2024-11-04 17:36 2412
-r--r--r-- 1 root root 0 2024-11-04 17:36 2426
-r--r--r-- 1 root root 0 2024-11-04 17:36 2474
-r--r--r-- 1 root root 0 2024-11-04 17:36 2516
-r--r--r-- 1 root root 0 2024-11-04 17:36 2550
-r--r--r-- 1 root root 0 2024-11-04 17:36 2578
-r--r--r-- 1 root root 0 2024-11-04 17:36 2589
-r--r--r-- 1 root root 0 2024-11-04 17:36 2641
-r--r--r-- 1 root root 0 2024-11-04 17:36 2666
-r--r--r-- 1 root root 0 2024-11-04 17:36 2687
-r--r--r-- 1 root root 0 2024-11-04 17:36 2693
-r--r--r-- 1 root root 0 2024-11-04 17:36 2737
-r--r--r-- 1 root root 0 2024-11-04 17:36 2773
-r--r--r-- 1 root root 0 2024-11-04 17:36 2799
-r--r--r-- 1 root root 0 2024-11-04 17:36 2822
-r--r--r-- 1 root root 0 2024-11-04 17:36 2840
-r--r--r-- 1 root root 0 2024-11-04 17:36 2880
-r--r--r-- 1 root root 0 2024-11-04 17:36 2896
-r--r--r-- 1 root root 0 2024-11-04 17:36 2913
-r--r--r-- 1 root root 0 2024-11-04 17:36 2930
-r--r--r-- 1 root root 0 2024-11-04 17:36 2952
-r--r--r-- 1 root root 0 2024-11-04 17:36 2971
-r--r--r-- 1 root root 0 2024-11-04 17:36 2991
-r--r--r-- 1 root root 0 2024-11-04 17:36 3010
-r--r--r-- 1 root root 0 2024-11-04 17:36 3034
-r--r--r-- 1 root root 0 2024-11-04 17:36 3054
-r--r--r-- 1 root root 0 2024-11-04 17:41 4645
-r--r--r-- 1 root root 0 1970-01-01 00:00 484
-r--r--r-- 1 root root 0 1970-01-01 00:00 485
-r--r--r-- 1 root root 0 1970-01-01 00:00 486
-r--r--r-- 1 root root 0 2024-11-04 17:43 5058
-r--r--r-- 1 root root 0 1970-01-01 00:00 513
-r--r--r-- 1 root root 0 1970-01-01 00:00 514
-r--r--r-- 1 root root 0 1970-01-01 00:00 533
-r--r--r-- 1 root root 0 1970-01-01 00:00 534
-r--r--r-- 1 root root 0 1970-01-01 00:00 535
-r--r--r-- 1 root root 0 1970-01-01 00:00 536
-r--r--r-- 1 root root 0 1970-01-01 00:00 544
-r--r--r-- 1 root root 0 1970-01-01 00:00 549
-r--r--r-- 1 root root 0 1970-01-01 00:00 550
-r--r--r-- 1 root root 0 1970-01-01 00:00 552
-r--r--r-- 1 root root 0 1970-01-01 00:00 626
-r--r--r-- 1 root root 0 1970-01-01 00:00 739
-r--r--r-- 1 root root 0 1970-01-01 00:00 752
-r--r--r-- 1 root root 0 1970-01-01 00:00 760
-r--r--r-- 1 root root 0 1970-01-01 00:00 768
-r--r--r-- 1 root root 0 1970-01-01 00:00 769
-r--r--r-- 1 root root 0 1970-01-01 00:00 770
-r--r--r-- 1 root root 0 1970-01-01 00:00 773
-r--r--r-- 1 root root 0 1970-01-01 00:00 777
-r--r--r-- 1 root root 0 1970-01-01 00:00 783
-r--r--r-- 1 root root 0 1970-01-01 00:00 784
-r--r--r-- 1 root root 0 1970-01-01 00:00 786
-r--r--r-- 1 root root 0 1970-01-01 00:00 787
-r--r--r-- 1 root root 0 1970-01-01 00:00 789
-r--r--r-- 1 root root 0 1970-01-01 00:00 791
-r--r--r-- 1 root root 0 1970-01-01 00:00 794
-r--r--r-- 1 root root 0 1970-01-01 00:00 796
-r--r--r-- 1 root root 0 1970-01-01 00:00 799
-r--r--r-- 1 root root 0 1970-01-01 00:00 800
-r--r--r-- 1 root root 0 1970-01-01 00:00 801
-r--r--r-- 1 root root 0 1970-01-01 00:00 802
-r--r--r-- 1 root root 0 1970-01-01 00:00 818
-r--r--r-- 1 root root 0 1970-01-01 00:00 880
-r--r--r-- 1 root root 0 1970-01-01 00:00 885
-r--r--r-- 1 root root 0 1970-01-01 00:00 887
-r--r--r-- 1 root root 0 1970-01-01 00:00 888
-r--r--r-- 1 root root 0 1970-01-01 00:00 894
-r--r--r-- 1 root root 0 1970-01-01 00:00 898
-r--r--r-- 1 root root 0 1970-01-01 00:00 901
-r--r--r-- 1 root root 0 1970-01-01 00:00 906
-r--r--r-- 1 root root 0 1970-01-01 00:00 910
-r--r--r-- 1 root root 0 1970-01-01 00:00 912
-r--r--r-- 1 root root 0 1970-01-01 00:00 914
-r--r--r-- 1 root root 0 1970-01-01 00:00 916
-r--r--r-- 1 root root 0 1970-01-01 00:00 919
-r--r--r-- 1 root root 0 1970-01-01 00:00 921
-r--r--r-- 1 root root 0 2024-11-04 17:36 937
-r--r--r-- 1 root root 0 2024-11-04 17:36 940
-r--r--r-- 1 root root 0 1970-01-01 00:00 941
-r--r--r-- 1 root root 0 1970-01-01 00:00 963
-r--r--r-- 1 root root 0 1970-01-01 00:00 968
-r--r--r-- 1 root root 0 1970-01-01 00:00 975
-r--r--r-- 1 root root 0 1970-01-01 00:00 977
-r--r--r-- 1 root root 0 1970-01-01 00:00 991

/dev/binderfs/features:
total 0
-r--r--r-- 1 root root 0 1970-01-01 00:00 oneway_spam_detection

/dev/blkio:
total 0
drwxr-xr-x 2 system system 0 1970-01-01 00:00 background
-r--r--r-- 1 root   root   0 2024-11-04 17:43 blkio.bfq.io_service_bytes
-r--r--r-- 1 root   root   0 2024-11-04 17:43 blkio.bfq.io_service_bytes_recursive
-r--r--r-- 1 root   root   0 2024-11-04 17:43 blkio.bfq.io_serviced
-r--r--r-- 1 root   root   0 2024-11-04 17:43 blkio.bfq.io_serviced_recursive
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 blkio.prio.class
--w------- 1 root   root   0 2024-11-04 17:43 blkio.reset_stats
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-r--r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.sane_behavior
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 release_agent
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks

/dev/blkio/background:
total 0
-r--r--r-- 1 root   root   0 2024-11-04 17:43 blkio.bfq.io_service_bytes
-r--r--r-- 1 root   root   0 2024-11-04 17:43 blkio.bfq.io_service_bytes_recursive
-r--r--r-- 1 root   root   0 2024-11-04 17:43 blkio.bfq.io_serviced
-r--r--r-- 1 root   root   0 2024-11-04 17:43 blkio.bfq.io_serviced_recursive
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 blkio.bfq.weight
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 blkio.bfq.weight_device
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 blkio.prio.class
--w------- 1 root   root   0 2024-11-04 17:43 blkio.reset_stats
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks

/dev/block:
total 0
lrwxrwxrwx 1 root root       37 1970-01-01 00:00 bootdevice -> /dev/block/platform/soc/1d84000.ufshc
drwxr-xr-x 2 root root     2160 1970-01-01 00:00 by-name
brw------- 1 root root 253,   0 1970-01-01 00:00 dm-0
brw------- 1 root root 253,   1 1970-01-01 00:00 dm-1
brw------- 1 root root 253,  10 1970-01-01 00:00 dm-10
brw------- 1 root root 253,  11 1970-01-01 00:00 dm-11
brw------- 1 root root 253,  12 1970-01-01 00:00 dm-12
brw------- 1 root root 253,  14 1970-01-01 00:00 dm-14
brw------- 1 root root 253,  15 1970-01-01 00:00 dm-15
brw------- 1 root root 253,  16 1970-01-01 00:00 dm-16
brw------- 1 root root 253,   2 1970-01-01 00:00 dm-2
brw------- 1 root root 253,  20 1970-01-01 00:00 dm-20
brw------- 1 root root 253,  22 1970-01-01 00:00 dm-22
brw------- 1 root root 253,  24 1970-01-01 00:00 dm-24
brw------- 1 root root 253,  26 1970-01-01 00:00 dm-26
brw------- 1 root root 253,  28 1970-01-01 00:00 dm-28
brw------- 1 root root 253,   3 1970-01-01 00:00 dm-3
brw------- 1 root root 253,  31 1970-01-01 00:00 dm-31
brw------- 1 root root 253,  32 1970-01-01 00:00 dm-32
brw------- 1 root root 253,  33 1970-01-01 00:00 dm-33
brw------- 1 root root 253,  35 1970-01-01 00:00 dm-35
brw------- 1 root root 253,  36 1970-01-01 00:00 dm-36
brw------- 1 root root 253,  37 1970-01-01 00:00 dm-37
brw------- 1 root root 253,  38 1970-01-01 00:00 dm-38
brw------- 1 root root 253,  39 1970-01-01 00:00 dm-39
brw------- 1 root root 253,   4 1970-01-01 00:00 dm-4
brw------- 1 root root 253,  40 1970-01-01 00:00 dm-40
brw------- 1 root root 253,  41 1970-01-01 00:00 dm-41
brw------- 1 root root 253,  44 1970-01-01 00:00 dm-44
brw------- 1 root root 253,   5 1970-01-01 00:00 dm-5
brw------- 1 root root 253,   6 1970-01-01 00:00 dm-6
brw------- 1 root root 253,   7 1970-01-01 00:00 dm-7
brw------- 1 root root 253,   8 1970-01-01 00:00 dm-8
brw------- 1 root root 253,   9 1970-01-01 00:00 dm-9
brw------- 1 root root   7,   0 1970-01-01 00:00 loop0
brw------- 1 root root   7,   8 1970-01-01 00:00 loop1
brw------- 1 root root   7,  80 1970-01-01 00:00 loop10
brw------- 1 root root   7,  88 1970-01-01 00:00 loop11
brw------- 1 root root   7,  96 1970-01-01 00:00 loop12
brw------- 1 root root   7, 104 1970-01-01 00:00 loop13
brw------- 1 root root   7, 112 1970-01-01 00:00 loop14
brw------- 1 root root   7, 120 1970-01-01 00:00 loop15
brw------- 1 root root   7, 128 1970-01-01 00:00 loop16
brw------- 1 root root   7, 136 1970-01-01 00:00 loop17
brw------- 1 root root   7, 144 1970-01-01 00:00 loop18
brw------- 1 root root   7, 152 1970-01-01 00:00 loop19
brw------- 1 root root   7,  16 1970-01-01 00:00 loop2
brw------- 1 root root   7, 160 1970-01-01 00:00 loop20
brw------- 1 root root   7, 168 1970-01-01 00:00 loop21
brw------- 1 root root   7, 176 1970-01-01 00:00 loop22
brw------- 1 root root   7, 184 1970-01-01 00:00 loop23
brw------- 1 root root   7, 192 1970-01-01 00:00 loop24
brw------- 1 root root   7, 200 1970-01-01 00:00 loop25
brw------- 1 root root   7, 208 1970-01-01 00:00 loop26
brw------- 1 root root   7, 216 1970-01-01 00:00 loop27
brw------- 1 root root   7, 224 1970-01-01 00:00 loop28
brw------- 1 root root   7, 232 1970-01-01 00:00 loop29
brw------- 1 root root   7,  24 1970-01-01 00:00 loop3
brw------- 1 root root   7, 240 1970-01-01 00:00 loop30
brw------- 1 root root   7, 248 1970-01-01 00:00 loop31
brw------- 1 root root   7, 256 1970-01-01 00:00 loop32
brw------- 1 root root   7, 264 1970-01-01 00:00 loop33
brw------- 1 root root   7, 272 1970-01-01 00:00 loop34
brw------- 1 root root   7, 280 1970-01-01 00:00 loop35
brw------- 1 root root   7,  32 1970-01-01 00:00 loop4
brw------- 1 root root   7,  40 1970-01-01 00:00 loop5
brw------- 1 root root   7,  48 1970-01-01 00:00 loop6
brw------- 1 root root   7,  56 1970-01-01 00:00 loop7
brw------- 1 root root   7,  64 1970-01-01 00:00 loop8
brw------- 1 root root   7,  72 1970-01-01 00:00 loop9
drwxr-xr-x 3 root root      700 2024-11-04 17:36 mapper
drwxr-xr-x 3 root root       60 1970-01-01 00:00 platform
brw------- 1 root root   1,   0 1970-01-01 00:00 ram0
brw------- 1 root root   1,   1 1970-01-01 00:00 ram1
brw------- 1 root root   1,  10 1970-01-01 00:00 ram10
brw------- 1 root root   1,  11 1970-01-01 00:00 ram11
brw------- 1 root root   1,  12 1970-01-01 00:00 ram12
brw------- 1 root root   1,  13 1970-01-01 00:00 ram13
brw------- 1 root root   1,  14 1970-01-01 00:00 ram14
brw------- 1 root root   1,  15 1970-01-01 00:00 ram15
brw------- 1 root root   1,   2 1970-01-01 00:00 ram2
brw------- 1 root root   1,   3 1970-01-01 00:00 ram3
brw------- 1 root root   1,   4 1970-01-01 00:00 ram4
brw------- 1 root root   1,   5 1970-01-01 00:00 ram5
brw------- 1 root root   1,   6 1970-01-01 00:00 ram6
brw------- 1 root root   1,   7 1970-01-01 00:00 ram7
brw------- 1 root root   1,   8 1970-01-01 00:00 ram8
brw------- 1 root root   1,   9 1970-01-01 00:00 ram9
brw------- 1 root root   8,   0 2024-11-04 17:36 sda
brw------- 1 root root   8,   1 1970-01-01 00:00 sda1
brw------- 1 root root   8,  10 1970-01-01 00:00 sda10
brw------- 1 root root   8,  11 1970-01-01 00:00 sda11
brw------- 1 root root   8,  12 1970-01-01 00:00 sda12
brw------- 1 root root   8,  13 1970-01-01 00:00 sda13
brw------- 1 root root   8,  14 1970-01-01 00:00 sda14
brw------- 1 root root   8,  15 1970-01-01 00:00 sda15
brw------- 1 root root 259,   0 1970-01-01 00:00 sda16
brw------- 1 root root 259,   1 1970-01-01 00:00 sda17
brw------- 1 root root 259,   2 1970-01-01 00:00 sda18
brw------- 1 root root 259,   3 1970-01-01 00:00 sda19
brw------- 1 root root   8,   2 1970-01-01 00:00 sda2
brw------- 1 root root 259,   4 1970-01-01 00:00 sda20
brw------- 1 root root 259,   5 1970-01-01 00:00 sda21
brw------- 1 root root 259,   6 1970-01-01 00:00 sda22
brw------- 1 root root 259,   7 1970-01-01 00:00 sda23
brw------- 1 root root 259,   8 1970-01-01 00:00 sda24
brw------- 1 root root 259,   9 1970-01-01 00:00 sda25
brw------- 1 root root 259,  10 1970-01-01 00:00 sda26
brw------- 1 root root 259,  11 1970-01-01 00:00 sda27
brw------- 1 root root 259,  12 1970-01-01 00:00 sda28
brw------- 1 root root 259,  13 1970-01-01 00:00 sda29
brw------- 1 root root   8,   3 1970-01-01 00:00 sda3
brw------- 1 root root 259,  14 1970-01-01 00:00 sda30
brw------- 1 root root 259,  15 1970-01-01 00:00 sda31
brw------- 1 root root 259,  16 1970-01-01 00:00 sda32
brw------- 1 root root 259,  17 1970-01-01 00:00 sda33
brw------- 1 root root 259,  18 1970-01-01 00:00 sda34
brw------- 1 root root 259,  19 1970-01-01 00:00 sda35
brw------- 1 root root 259,  20 1970-01-01 00:00 sda36
brw------- 1 root root 259,  21 1970-01-01 00:00 sda37
brw------- 1 root root 259,  22 1970-01-01 00:00 sda38
brw------- 1 root root 259,  23 1970-01-01 00:00 sda39
brw------- 1 root root   8,   4 1970-01-01 00:00 sda4
brw------- 1 root root 259,  24 1970-01-01 00:00 sda40
brw------- 1 root root 259,  25 1970-01-01 00:00 sda41
brw------- 1 root root 259,  26 1970-01-01 00:00 sda42
brw------- 1 root root 259,  27 1970-01-01 00:00 sda43
brw------- 1 root root 259,  28 1970-01-01 00:00 sda44
brw------- 1 root root 259,  29 1970-01-01 00:00 sda45
brw------- 1 root root 259,  30 1970-01-01 00:00 sda46
brw------- 1 root root 259,  31 1970-01-01 00:00 sda47
brw------- 1 root root 259,  32 1970-01-01 00:00 sda48
brw------- 1 root root 259,  33 1970-01-01 00:00 sda49
brw------- 1 root root   8,   5 1970-01-01 00:00 sda5
brw------- 1 root root 259,  34 1970-01-01 00:00 sda50
brw------- 1 root root 259,  35 1970-01-01 00:00 sda51
brw------- 1 root root 259,  36 1970-01-01 00:00 sda52
brw------- 1 root root 259,  37 1970-01-01 00:00 sda53
brw------- 1 root root 259,  38 1970-01-01 00:00 sda54
brw------- 1 root root 259,  39 1970-01-01 00:00 sda55
brw------- 1 root root 259,  40 1970-01-01 00:00 sda56
brw------- 1 root root 259,  41 1970-01-01 00:00 sda57
brw------- 1 root root 259,  42 1970-01-01 00:00 sda58
brw------- 1 root root 259,  43 1970-01-01 00:00 sda59
brw------- 1 root root   8,   6 1970-01-01 00:00 sda6
brw------- 1 root root 259,  44 1970-01-01 00:00 sda60
brw------- 1 root root 259,  45 1970-01-01 00:00 sda61
brw------- 1 root root 259,  46 1970-01-01 00:00 sda62
brw------- 1 root root 259,  47 1970-01-01 00:00 sda63
brw------- 1 root root 259,  48 1970-01-01 00:00 sda64
brw------- 1 root root 259,  49 1970-01-01 00:00 sda65
brw------- 1 root root 259,  50 1970-01-01 00:00 sda66
brw------- 1 root root 259,  51 1970-01-01 00:00 sda67
brw------- 1 root root 259,  52 1970-01-01 00:00 sda68
brw------- 1 root root 259,  53 1970-01-01 00:00 sda69
brw------- 1 root root   8,   7 1970-01-01 00:00 sda7
brw------- 1 root root 259,  54 1970-01-01 00:00 sda70
brw------- 1 root root 259,  55 1970-01-01 00:00 sda71
brw------- 1 root root 259,  56 1970-01-01 00:00 sda72
brw------- 1 root root 259,  57 1970-01-01 00:00 sda73
brw------- 1 root root 259,  58 1970-01-01 00:00 sda74
brw------- 1 root root 259,  59 1970-01-01 00:00 sda75
brw------- 1 root root 259,  60 1970-01-01 00:00 sda76
brw------- 1 root root 259,  61 1970-01-01 00:00 sda77
brw------- 1 root root 259,  62 1970-01-01 00:00 sda78
brw------- 1 root root 259,  63 1970-01-01 00:00 sda79
brw------- 1 root root   8,   8 1970-01-01 00:00 sda8
brw------- 1 root root 259,  64 1970-01-01 00:00 sda80
brw------- 1 root root 259,  65 1970-01-01 00:00 sda81
brw------- 1 root root 259,  66 1970-01-01 00:00 sda82
brw------- 1 root root 259,  67 1970-01-01 00:00 sda83
brw------- 1 root root 259,  68 1970-01-01 00:00 sda84
brw------- 1 root root 259,  69 1970-01-01 00:00 sda85
brw------- 1 root root 259,  70 1970-01-01 00:00 sda86
brw------- 1 root root 259,  71 1970-01-01 00:00 sda87
brw------- 1 root root 259,  72 1970-01-01 00:00 sda88
brw------- 1 root root 259,  73 1970-01-01 00:00 sda89
brw------- 1 root root   8,   9 1970-01-01 00:00 sda9
brw------- 1 root root 259,  74 1970-01-01 00:00 sda90
brw------- 1 root root 259,  75 1970-01-01 00:00 sda91
brw------- 1 root root 259,  76 1970-01-01 00:00 sda92
brw------- 1 root root 259,  77 1970-01-01 00:00 sda93
brw------- 1 root root 259,  78 1970-01-01 00:00 sda94
brw------- 1 root root 259,  79 1970-01-01 00:00 sda95
brw------- 1 root root   8,  16 2024-11-04 17:36 sdb
brw------- 1 root root   8,  17 1970-01-01 00:00 sdb1
brw------- 1 root root   8,  18 1970-01-01 00:00 sdb2
brw------- 1 root root   8,  19 1970-01-01 00:00 sdb3
brw------- 1 root root   8,  20 1970-01-01 00:00 sdb4
brw------- 1 root root   8,  32 1970-01-01 00:00 sdc
brw------- 1 root root   8,  33 1970-01-01 00:00 sdc1
brw------- 1 root root   8,  34 1970-01-01 00:00 sdc2
brw------- 1 root root   8,  35 1970-01-01 00:00 sdc3
brw------- 1 root root   8,  36 1970-01-01 00:00 sdc4
drwx------ 2 root root       40 1970-01-01 00:00 vold
brw------- 1 root root 254,   0 1970-01-01 00:00 zram0

/dev/block/by-name:
total 0
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 LTALabel -> /dev/block/sda2
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 TA -> /dev/block/sda1
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 abl_a -> /dev/block/sda12
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 abl_b -> /dev/block/sda27
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 aop_a -> /dev/block/sda8
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 aop_b -> /dev/block/sda23
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 aop_config_a -> /dev/block/sda9
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 aop_config_b -> /dev/block/sda24
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 apdp -> /dev/block/sdb4
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 apdpb -> /dev/block/sdc4
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 appslog -> /dev/block/sda55
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 bluetooth_a -> /dev/block/sda66
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 bluetooth_b -> /dev/block/sda80
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 boot_a -> /dev/block/sda68
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 boot_b -> /dev/block/sda82
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 cdt -> /dev/block/sda50
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 connsec -> /dev/block/sda60
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 cpucp_a -> /dev/block/sda14
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 cpucp_b -> /dev/block/sda29
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 ddr -> /dev/block/sda44
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 devcfg_a -> /dev/block/sda15
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 devcfg_b -> /dev/block/sda30
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 devinfo -> /dev/block/sda43
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 diag -> /dev/block/sda56
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 dsp_a -> /dev/block/sda67
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 dsp_b -> /dev/block/sda81
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 dtbo_a -> /dev/block/sda75
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 dtbo_b -> /dev/block/sda89
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 featenabler_a -> /dev/block/sda69
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 featenabler_b -> /dev/block/sda83
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 frp -> /dev/block/sda6
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 fsc -> /dev/block/sda38
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 fsg -> /dev/block/sda7
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 hyp_a -> /dev/block/sda11
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 hyp_b -> /dev/block/sda26
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 imagefv_a -> /dev/block/sda17
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 imagefv_b -> /dev/block/sda32
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 keymaster_a -> /dev/block/sda13
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 keymaster_b -> /dev/block/sda28
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 keystore -> /dev/block/sda52
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 limits -> /dev/block/sda46
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 limits-cdsp -> /dev/block/sda47
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 logfs -> /dev/block/sda48
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 metadata -> /dev/block/sda53
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 misc -> /dev/block/sda51
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 modem_a -> /dev/block/sda65
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 modem_b -> /dev/block/sda79
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 modemst1 -> /dev/block/sda39
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 modemst2 -> /dev/block/sda40
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 multiimgoem_a -> /dev/block/sdb3
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 multiimgoem_b -> /dev/block/sdc3
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 oem_a -> /dev/block/sda76
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 oem_b -> /dev/block/sda90
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 persist -> /dev/block/sda3
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 qupfw_a -> /dev/block/sda16
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 qupfw_b -> /dev/block/sda31
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 qweslicstore_a -> /dev/block/sda73
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 qweslicstore_b -> /dev/block/sda87
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 rddata -> /dev/block/sda95
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 rdimage_a -> /dev/block/sda70
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 rdimage_b -> /dev/block/sda84
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 recovery_a -> /dev/block/sda74
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 recovery_b -> /dev/block/sda88
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 rtice -> /dev/block/sda41
lrwxrwxrwx 1 root root 14 1970-01-01 00:00 sda -> /dev/block/sda
lrwxrwxrwx 1 root root 14 1970-01-01 00:00 sdb -> /dev/block/sdb
lrwxrwxrwx 1 root root 14 1970-01-01 00:00 sdc -> /dev/block/sdc
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 secdata -> /dev/block/sda57
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 shrm_a -> /dev/block/sda19
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 shrm_b -> /dev/block/sda34
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 splash -> /dev/block/sda59
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 spunvm -> /dev/block/sda45
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 ssd -> /dev/block/sda42
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 storsec -> /dev/block/sda49
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 super -> /dev/block/sda93
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 toolsfv -> /dev/block/sda54
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 tz_a -> /dev/block/sda10
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 tz_b -> /dev/block/sda25
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 tzsc -> /dev/block/sda61
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 tzxflattest_a -> /dev/block/sda18
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 tzxflattest_b -> /dev/block/sda33
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 uefi_a -> /dev/block/sda21
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 uefi_b -> /dev/block/sda36
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 uefisecapp_a -> /dev/block/sda20
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 uefisecapp_b -> /dev/block/sda35
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 uefivarstore -> /dev/block/sda58
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 userdata -> /dev/block/sda94
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vbmeta_a -> /dev/block/sda71
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vbmeta_b -> /dev/block/sda85
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vbmeta_system_a -> /dev/block/sda72
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vbmeta_system_b -> /dev/block/sda86
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vendor_boot_a -> /dev/block/sda77
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vendor_boot_b -> /dev/block/sda91
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vm-bootsys_a -> /dev/block/sda78
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vm-bootsys_b -> /dev/block/sda92
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vm-data -> /dev/block/sda62
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 xbl_a -> /dev/block/sdb1
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 xbl_b -> /dev/block/sdc1
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 xbl_config_a -> /dev/block/sdb2
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 xbl_config_b -> /dev/block/sdc2
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 xbl_ramdump_a -> /dev/block/sda22
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 xbl_ramdump_b -> /dev/block/sda37
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 xbl_sc_logs -> /dev/block/sda64
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 xbl_sc_test_mode -> /dev/block/sda63
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 xflkeystore -> /dev/block/sda4
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 xflkeystorebak -> /dev/block/sda5

/dev/block/mapper:
total 0
drwxr-xr-x 2 root root 680 2024-11-04 17:36 by-uuid
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.adbd -> /dev/block/dm-37
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.adservices -> /dev/block/dm-24
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.appsearch -> /dev/block/dm-12
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.art -> /dev/block/dm-41
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.cellbroadcast -> /dev/block/dm-16
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.configinfrastructure -> /dev/block/dm-22
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.conscrypt -> /dev/block/dm-28
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.extservices -> /dev/block/dm-39
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.ipsec -> /dev/block/dm-20
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.media -> /dev/block/dm-31
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.media.swcodec -> /dev/block/dm-36
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.mediaprovider -> /dev/block/dm-11
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.neuralnetworks -> /dev/block/dm-15
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.ondevicepersonalization -> /dev/block/dm-32
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.permission -> /dev/block/dm-40
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.resolv -> /dev/block/dm-14
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.scheduling -> /dev/block/dm-26
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.tethering -> /dev/block/dm-35
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.uwb -> /dev/block/dm-38
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 com.android.wifi -> /dev/block/dm-33
lrwxrwxrwx 1 root root  15 1970-01-01 00:00 odm_a -> /dev/block/dm-0
lrwxrwxrwx 1 root root  15 1970-01-01 00:00 product-verity -> /dev/block/dm-9
lrwxrwxrwx 1 root root  15 1970-01-01 00:00 product_a -> /dev/block/dm-1
lrwxrwxrwx 1 root root  15 1970-01-01 00:00 system-verity -> /dev/block/dm-7
lrwxrwxrwx 1 root root  15 1970-01-01 00:00 system_a -> /dev/block/dm-2
lrwxrwxrwx 1 root root  15 1970-01-01 00:00 system_b -> /dev/block/dm-3
lrwxrwxrwx 1 root root  15 1970-01-01 00:00 system_ext-verity -> /dev/block/dm-8
lrwxrwxrwx 1 root root  15 1970-01-01 00:00 system_ext_a -> /dev/block/dm-4
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 userdata -> /dev/block/dm-44
lrwxrwxrwx 1 root root  16 1970-01-01 00:00 vendor-verity -> /dev/block/dm-10
lrwxrwxrwx 1 root root  15 1970-01-01 00:00 vendor_a -> /dev/block/dm-5
lrwxrwxrwx 1 root root  15 1970-01-01 00:00 vendor_dlkm_a -> /dev/block/dm-6

/dev/block/mapper/by-uuid:
total 0
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 01ad615e-7003-4085-b4d3-1726d294b94a -> /dev/block/dm-2
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 0b790a4a-9412-443a-8452-88b4a5576b7f -> /dev/block/dm-26
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 0d9c71c6-88dc-4ceb-b2ce-b938d8ba8daf -> /dev/block/dm-10
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 0ef1bfbb-ad19-4dd9-bb63-c20132ad2e0e -> /dev/block/dm-3
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 177dc22d-c4b8-4538-8bb5-dce3c1ccd7b4 -> /dev/block/dm-14
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 1a7eae2d-852a-489d-a5fb-33b28b30fd86 -> /dev/block/dm-7
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 2b85b009-88ab-49c5-a20e-4373fc04cd00 -> /dev/block/dm-37
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 2cb845e4-7f1d-4748-ae1a-60c84806bea7 -> /dev/block/dm-15
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 31a28461-d9bc-47fe-ac7c-b7e798f49d51 -> /dev/block/dm-31
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 43b6a54c-c40c-4087-8fa5-185ce3d3ad2d -> /dev/block/dm-8
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 4ff2bd99-3f58-45ab-ae3e-fc16cee13ba7 -> /dev/block/dm-24
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 647f1f94-9ff9-4ce9-8c11-88410251cd11 -> /dev/block/dm-20
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 67ce31da-a4a8-4706-8b43-213a339fdc3f -> /dev/block/dm-32
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 69eb616d-6684-47b6-bffe-39f98e85397c -> /dev/block/dm-5
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 856236da-546c-4b8f-9d04-ad687d9a19d4 -> /dev/block/dm-28
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 85a0d9ef-ae08-409b-88dc-9a6eb4819a03 -> /dev/block/dm-38
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 86e154fa-4cfb-41f4-9ca7-1026af9eb369 -> /dev/block/dm-33
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 9d7f7ba8-da56-4128-b731-a473114b0569 -> /dev/block/dm-41
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 ad86c508-a594-4418-9e0c-e207e72aee6a -> /dev/block/dm-44
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 b7372fad-144e-4502-8b49-852821b92482 -> /dev/block/dm-22
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 b948a695-7062-4ca2-81bd-8bf407ce7267 -> /dev/block/dm-0
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 ba2af7c0-2a7f-4950-bec0-2883cd3da9f1 -> /dev/block/dm-36
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 cba53fbc-cf46-46a4-8494-406ea1efd5e4 -> /dev/block/dm-40
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 cdca35d5-5957-41c2-86a3-06a3e36ad755 -> /dev/block/dm-12
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 cf01cdc8-6c5c-4e21-ad13-19db7274f147 -> /dev/block/dm-9
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 da3b75fe-244b-4669-a366-240319fe5562 -> /dev/block/dm-4
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 de707c30-4daa-4eea-b686-9d87d2ae3819 -> /dev/block/dm-39
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 e567b34c-7ddb-406c-80c8-6d4019fb8834 -> /dev/block/dm-1
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 efd12fb2-d6b7-4b04-a14c-66589f544430 -> /dev/block/dm-11
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 f5c4b634-af2d-4746-bca6-d8739658bb43 -> /dev/block/dm-6
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 f815dd8b-78ec-483a-af53-2e85215bbfad -> /dev/block/dm-35
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 fa732bab-786f-4df7-8439-7910c0dca954 -> /dev/block/dm-16

/dev/block/platform:
total 0
drwxr-xr-x 3 root root 60 1970-01-01 00:00 soc

/dev/block/platform/soc:
total 0
drwxr-xr-x 3 root root 2180 1970-01-01 00:00 1d84000.ufshc

/dev/block/platform/soc/1d84000.ufshc:
total 0
drwxr-xr-x 2 system root 2100 1970-01-01 00:00 by-name
lrwxrwxrwx 1 root   root   14 1970-01-01 00:00 sda -> /dev/block/sda
lrwxrwxrwx 1 root   root   15 1970-01-01 00:00 sda1 -> /dev/block/sda1
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda10 -> /dev/block/sda10
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda11 -> /dev/block/sda11
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda12 -> /dev/block/sda12
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda13 -> /dev/block/sda13
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda14 -> /dev/block/sda14
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda15 -> /dev/block/sda15
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda16 -> /dev/block/sda16
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda17 -> /dev/block/sda17
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda18 -> /dev/block/sda18
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda19 -> /dev/block/sda19
lrwxrwxrwx 1 root   root   15 1970-01-01 00:00 sda2 -> /dev/block/sda2
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda20 -> /dev/block/sda20
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda21 -> /dev/block/sda21
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda22 -> /dev/block/sda22
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda23 -> /dev/block/sda23
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda24 -> /dev/block/sda24
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda25 -> /dev/block/sda25
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda26 -> /dev/block/sda26
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda27 -> /dev/block/sda27
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda28 -> /dev/block/sda28
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda29 -> /dev/block/sda29
lrwxrwxrwx 1 root   root   15 1970-01-01 00:00 sda3 -> /dev/block/sda3
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda30 -> /dev/block/sda30
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda31 -> /dev/block/sda31
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda32 -> /dev/block/sda32
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda33 -> /dev/block/sda33
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda34 -> /dev/block/sda34
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda35 -> /dev/block/sda35
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda36 -> /dev/block/sda36
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda37 -> /dev/block/sda37
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda38 -> /dev/block/sda38
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda39 -> /dev/block/sda39
lrwxrwxrwx 1 root   root   15 1970-01-01 00:00 sda4 -> /dev/block/sda4
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda40 -> /dev/block/sda40
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda41 -> /dev/block/sda41
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda42 -> /dev/block/sda42
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda43 -> /dev/block/sda43
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda44 -> /dev/block/sda44
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda45 -> /dev/block/sda45
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda46 -> /dev/block/sda46
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda47 -> /dev/block/sda47
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda48 -> /dev/block/sda48
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda49 -> /dev/block/sda49
lrwxrwxrwx 1 root   root   15 1970-01-01 00:00 sda5 -> /dev/block/sda5
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda50 -> /dev/block/sda50
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda51 -> /dev/block/sda51
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda52 -> /dev/block/sda52
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda53 -> /dev/block/sda53
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda54 -> /dev/block/sda54
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda55 -> /dev/block/sda55
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda56 -> /dev/block/sda56
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda57 -> /dev/block/sda57
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda58 -> /dev/block/sda58
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda59 -> /dev/block/sda59
lrwxrwxrwx 1 root   root   15 1970-01-01 00:00 sda6 -> /dev/block/sda6
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda60 -> /dev/block/sda60
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda61 -> /dev/block/sda61
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda62 -> /dev/block/sda62
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda63 -> /dev/block/sda63
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda64 -> /dev/block/sda64
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda65 -> /dev/block/sda65
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda66 -> /dev/block/sda66
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda67 -> /dev/block/sda67
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda68 -> /dev/block/sda68
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda69 -> /dev/block/sda69
lrwxrwxrwx 1 root   root   15 1970-01-01 00:00 sda7 -> /dev/block/sda7
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda70 -> /dev/block/sda70
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda71 -> /dev/block/sda71
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda72 -> /dev/block/sda72
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda73 -> /dev/block/sda73
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda74 -> /dev/block/sda74
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda75 -> /dev/block/sda75
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda76 -> /dev/block/sda76
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda77 -> /dev/block/sda77
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda78 -> /dev/block/sda78
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda79 -> /dev/block/sda79
lrwxrwxrwx 1 root   root   15 1970-01-01 00:00 sda8 -> /dev/block/sda8
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda80 -> /dev/block/sda80
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda81 -> /dev/block/sda81
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda82 -> /dev/block/sda82
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda83 -> /dev/block/sda83
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda84 -> /dev/block/sda84
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda85 -> /dev/block/sda85
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda86 -> /dev/block/sda86
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda87 -> /dev/block/sda87
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda88 -> /dev/block/sda88
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda89 -> /dev/block/sda89
lrwxrwxrwx 1 root   root   15 1970-01-01 00:00 sda9 -> /dev/block/sda9
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda90 -> /dev/block/sda90
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda91 -> /dev/block/sda91
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda92 -> /dev/block/sda92
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda93 -> /dev/block/sda93
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda94 -> /dev/block/sda94
lrwxrwxrwx 1 root   root   16 1970-01-01 00:00 sda95 -> /dev/block/sda95
lrwxrwxrwx 1 root   root   14 1970-01-01 00:00 sdb -> /dev/block/sdb
lrwxrwxrwx 1 root   root   15 1970-01-01 00:00 sdb1 -> /dev/block/sdb1
lrwxrwxrwx 1 root   root   15 1970-01-01 00:00 sdb2 -> /dev/block/sdb2
lrwxrwxrwx 1 root   root   15 1970-01-01 00:00 sdb3 -> /dev/block/sdb3
lrwxrwxrwx 1 root   root   15 1970-01-01 00:00 sdb4 -> /dev/block/sdb4
lrwxrwxrwx 1 root   root   14 1970-01-01 00:00 sdc -> /dev/block/sdc
lrwxrwxrwx 1 root   root   15 1970-01-01 00:00 sdc1 -> /dev/block/sdc1
lrwxrwxrwx 1 root   root   15 1970-01-01 00:00 sdc2 -> /dev/block/sdc2
lrwxrwxrwx 1 root   root   15 1970-01-01 00:00 sdc3 -> /dev/block/sdc3
lrwxrwxrwx 1 root   root   15 1970-01-01 00:00 sdc4 -> /dev/block/sdc4

/dev/block/platform/soc/1d84000.ufshc/by-name:
total 0
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 LTALabel -> /dev/block/sda2
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 TA -> /dev/block/sda1
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 abl_a -> /dev/block/sda12
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 abl_b -> /dev/block/sda27
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 aop_a -> /dev/block/sda8
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 aop_b -> /dev/block/sda23
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 aop_config_a -> /dev/block/sda9
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 aop_config_b -> /dev/block/sda24
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 apdp -> /dev/block/sdb4
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 apdpb -> /dev/block/sdc4
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 appslog -> /dev/block/sda55
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 bluetooth_a -> /dev/block/sda66
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 bluetooth_b -> /dev/block/sda80
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 boot_a -> /dev/block/sda68
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 boot_b -> /dev/block/sda82
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 cdt -> /dev/block/sda50
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 connsec -> /dev/block/sda60
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 cpucp_a -> /dev/block/sda14
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 cpucp_b -> /dev/block/sda29
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 ddr -> /dev/block/sda44
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 devcfg_a -> /dev/block/sda15
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 devcfg_b -> /dev/block/sda30
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 devinfo -> /dev/block/sda43
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 diag -> /dev/block/sda56
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 dsp_a -> /dev/block/sda67
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 dsp_b -> /dev/block/sda81
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 dtbo_a -> /dev/block/sda75
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 dtbo_b -> /dev/block/sda89
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 featenabler_a -> /dev/block/sda69
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 featenabler_b -> /dev/block/sda83
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 frp -> /dev/block/sda6
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 fsc -> /dev/block/sda38
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 fsg -> /dev/block/sda7
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 hyp_a -> /dev/block/sda11
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 hyp_b -> /dev/block/sda26
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 imagefv_a -> /dev/block/sda17
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 imagefv_b -> /dev/block/sda32
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 keymaster_a -> /dev/block/sda13
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 keymaster_b -> /dev/block/sda28
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 keystore -> /dev/block/sda52
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 limits -> /dev/block/sda46
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 limits-cdsp -> /dev/block/sda47
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 logfs -> /dev/block/sda48
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 metadata -> /dev/block/sda53
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 misc -> /dev/block/sda51
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 modem_a -> /dev/block/sda65
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 modem_b -> /dev/block/sda79
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 modemst1 -> /dev/block/sda39
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 modemst2 -> /dev/block/sda40
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 multiimgoem_a -> /dev/block/sdb3
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 multiimgoem_b -> /dev/block/sdc3
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 oem_a -> /dev/block/sda76
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 oem_b -> /dev/block/sda90
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 persist -> /dev/block/sda3
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 qupfw_a -> /dev/block/sda16
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 qupfw_b -> /dev/block/sda31
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 qweslicstore_a -> /dev/block/sda73
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 qweslicstore_b -> /dev/block/sda87
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 rddata -> /dev/block/sda95
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 rdimage_a -> /dev/block/sda70
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 rdimage_b -> /dev/block/sda84
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 recovery_a -> /dev/block/sda74
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 recovery_b -> /dev/block/sda88
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 rtice -> /dev/block/sda41
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 secdata -> /dev/block/sda57
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 shrm_a -> /dev/block/sda19
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 shrm_b -> /dev/block/sda34
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 splash -> /dev/block/sda59
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 spunvm -> /dev/block/sda45
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 ssd -> /dev/block/sda42
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 storsec -> /dev/block/sda49
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 super -> /dev/block/sda93
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 toolsfv -> /dev/block/sda54
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 tz_a -> /dev/block/sda10
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 tz_b -> /dev/block/sda25
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 tzsc -> /dev/block/sda61
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 tzxflattest_a -> /dev/block/sda18
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 tzxflattest_b -> /dev/block/sda33
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 uefi_a -> /dev/block/sda21
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 uefi_b -> /dev/block/sda36
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 uefisecapp_a -> /dev/block/sda20
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 uefisecapp_b -> /dev/block/sda35
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 uefivarstore -> /dev/block/sda58
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 userdata -> /dev/block/sda94
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vbmeta_a -> /dev/block/sda71
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vbmeta_b -> /dev/block/sda85
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vbmeta_system_a -> /dev/block/sda72
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vbmeta_system_b -> /dev/block/sda86
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vendor_boot_a -> /dev/block/sda77
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vendor_boot_b -> /dev/block/sda91
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vm-bootsys_a -> /dev/block/sda78
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vm-bootsys_b -> /dev/block/sda92
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 vm-data -> /dev/block/sda62
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 xbl_a -> /dev/block/sdb1
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 xbl_b -> /dev/block/sdc1
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 xbl_config_a -> /dev/block/sdb2
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 xbl_config_b -> /dev/block/sdc2
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 xbl_ramdump_a -> /dev/block/sda22
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 xbl_ramdump_b -> /dev/block/sda37
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 xbl_sc_logs -> /dev/block/sda64
lrwxrwxrwx 1 root root 16 1970-01-01 00:00 xbl_sc_test_mode -> /dev/block/sda63
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 xflkeystore -> /dev/block/sda4
lrwxrwxrwx 1 root root 15 1970-01-01 00:00 xflkeystorebak -> /dev/block/sda5

/dev/block/vold:
total 0

/dev/boringssl:
total 0
drwxr-xr-x 2 root root 40 1970-01-01 00:00 selftest

/dev/boringssl/selftest:
total 0

/dev/bus:
total 0
drwxr-xr-x 2 root root 40 1970-01-01 00:00 usb

/dev/bus/usb:
total 0

/dev/cgroup_info:
total 4
-rw-r--r-- 1 root root 344 1970-01-01 00:00 cgroup.rc

/dev/cpuctl:
total 0
drwxr-xr-x 2 system system 0 1970-01-01 00:00 background
drwxr-xr-x 2 system system 0 1970-01-01 00:00 camera-daemon
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-r--r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.sane_behavior
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.idle
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.shares
drwxr-xr-x 2 system system 0 1970-01-01 00:00 dex2oat
drwxr-xr-x 2 system system 0 1970-01-01 00:00 foreground
drwxr-xr-x 2 system system 0 1970-01-01 00:00 nnapi-hal
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 release_agent
drwxr-xr-x 2 system system 0 1970-01-01 00:00 rt
drwxr-xr-x 2 system system 0 1970-01-01 00:00 system
drwxr-xr-x 2 system system 0 1970-01-01 00:00 system-background
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks
drwxr-xr-x 2 system system 0 1970-01-01 00:00 top-app

/dev/cpuctl/background:
total 0
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.idle
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.shares
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.latency_sensitive
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.max
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.min
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks

/dev/cpuctl/camera-daemon:
total 0
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.idle
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.shares
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.latency_sensitive
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.max
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.min
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks

/dev/cpuctl/dex2oat:
total 0
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.idle
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.shares
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.latency_sensitive
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.max
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.min
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks

/dev/cpuctl/foreground:
total 0
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.idle
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.shares
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.latency_sensitive
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.max
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.min
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks

/dev/cpuctl/nnapi-hal:
total 0
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.idle
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.shares
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 cpu.uclamp.latency_sensitive
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.max
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 cpu.uclamp.min
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks

/dev/cpuctl/rt:
total 0
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.idle
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.shares
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.latency_sensitive
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.max
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.min
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks

/dev/cpuctl/system:
total 0
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.idle
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.shares
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.latency_sensitive
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.max
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.min
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks

/dev/cpuctl/system-background:
total 0
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.idle
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.shares
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.latency_sensitive
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.max
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.min
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks

/dev/cpuctl/top-app:
total 0
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.idle
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.shares
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.latency_sensitive
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.max
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu.uclamp.min
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks

/dev/cpuset:
total 0
drwxr-xr-x 2 system system 0 1970-01-01 00:00 background
drwxr-xr-x 2 system system 0 1970-01-01 00:00 camera-daemon
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-r--r--r-- 1 root   root   0 1970-01-01 00:00 cgroup.sane_behavior
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 cpu_exclusive
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 cpus
-r--r--r-- 1 root   root   0 1970-01-01 00:00 effective_cpus
-r--r--r-- 1 root   root   0 1970-01-01 00:00 effective_mems
drwxr-xr-x 2 system system 0 1970-01-01 00:00 foreground
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 mem_exclusive
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 mem_hardwall
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 memory_migrate
-r--r--r-- 1 root   root   0 1970-01-01 00:00 memory_pressure
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 memory_pressure_enabled
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 memory_spread_page
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 memory_spread_slab
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 mems
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 notify_on_release
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 release_agent
drwxr-xr-x 2 system system 0 1970-01-01 00:00 restricted
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 sched_load_balance
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 sched_relax_domain_level
drwxrwxr-x 2 system system 0 1970-01-01 00:00 system-background
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks
drwxr-xr-x 2 system system 0 1970-01-01 00:00 top-app

/dev/cpuset/background:
total 0
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu_exclusive
-rw-r--r-- 1 root   root   0 2024-11-04 17:36 cpus
-r--r--r-- 1 root   root   0 2024-11-04 17:43 effective_cpus
-r--r--r-- 1 root   root   0 2024-11-04 17:43 effective_mems
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 mem_exclusive
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 mem_hardwall
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_migrate
-r--r--r-- 1 root   root   0 2024-11-04 17:43 memory_pressure
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_spread_page
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_spread_slab
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 mems
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 sched_load_balance
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 sched_relax_domain_level
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks

/dev/cpuset/camera-daemon:
total 0
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu_exclusive
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 cpus
-r--r--r-- 1 root   root   0 2024-11-04 17:43 effective_cpus
-r--r--r-- 1 root   root   0 2024-11-04 17:43 effective_mems
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 mem_exclusive
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 mem_hardwall
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_migrate
-r--r--r-- 1 root   root   0 2024-11-04 17:43 memory_pressure
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_spread_page
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_spread_slab
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 mems
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 sched_load_balance
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 sched_relax_domain_level
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks

/dev/cpuset/foreground:
total 0
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu_exclusive
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 cpus
-r--r--r-- 1 root   root   0 2024-11-04 17:43 effective_cpus
-r--r--r-- 1 root   root   0 2024-11-04 17:43 effective_mems
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 mem_exclusive
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 mem_hardwall
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_migrate
-r--r--r-- 1 root   root   0 2024-11-04 17:43 memory_pressure
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_spread_page
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_spread_slab
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 mems
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 sched_load_balance
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 sched_relax_domain_level
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks

/dev/cpuset/restricted:
total 0
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu_exclusive
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 cpus
-r--r--r-- 1 root   root   0 2024-11-04 17:43 effective_cpus
-r--r--r-- 1 root   root   0 2024-11-04 17:43 effective_mems
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 mem_exclusive
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 mem_hardwall
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_migrate
-r--r--r-- 1 root   root   0 2024-11-04 17:43 memory_pressure
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_spread_page
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_spread_slab
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 mems
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 sched_load_balance
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 sched_relax_domain_level
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks

/dev/cpuset/system-background:
total 0
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu_exclusive
-rw-r--r-- 1 root   root   0 2024-11-04 17:36 cpus
-r--r--r-- 1 root   root   0 2024-11-04 17:43 effective_cpus
-r--r--r-- 1 root   root   0 2024-11-04 17:43 effective_mems
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 mem_exclusive
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 mem_hardwall
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_migrate
-r--r--r-- 1 root   root   0 2024-11-04 17:43 memory_pressure
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_spread_page
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_spread_slab
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 mems
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 sched_load_balance
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 sched_relax_domain_level
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks

/dev/cpuset/top-app:
total 0
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 cgroup.procs
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cpu_exclusive
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 cpus
-r--r--r-- 1 root   root   0 2024-11-04 17:43 effective_cpus
-r--r--r-- 1 root   root   0 2024-11-04 17:43 effective_mems
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 mem_exclusive
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 mem_hardwall
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_migrate
-r--r--r-- 1 root   root   0 2024-11-04 17:43 memory_pressure
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_spread_page
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory_spread_slab
-rw-r--r-- 1 root   root   0 1970-01-01 00:00 mems
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 sched_load_balance
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 sched_relax_domain_level
-rw-rw-r-- 1 system system 0 1970-01-01 00:00 tasks

/dev/dm-user:
total 0

/dev/dma_heap:
total 0
cr--r--r-- 1 system system 247,   4 1970-01-01 00:00 qcom,adsp
cr--r--r-- 1 system system 247,  14 1970-01-01 00:00 qcom,audio-ml
cr--r--r-- 1 system system 247,  13 1970-01-01 00:00 qcom,demura
cr--r--r-- 1 system system 247,  12 1970-01-01 00:00 qcom,display
cr--r--r-- 1 system system 247,  10 1970-01-01 00:00 qcom,qseecom
cr--r--r-- 1 system system 247,  11 1970-01-01 00:00 qcom,qseecom-ta
cr--r--r-- 1 system system 247,   5 1970-01-01 00:00 qcom,secure-cdsp
cr--r--r-- 1 system system 247,   3 1970-01-01 00:00 qcom,secure-non-pixel
cr--r--r-- 1 system system 247,   2 1970-01-01 00:00 qcom,secure-pixel
cr--r--r-- 1 system system 247,   7 1970-01-01 00:00 qcom,secure-sp-modem
cr--r--r-- 1 system system 247,   8 1970-01-01 00:00 qcom,secure-sp-tz
cr--r--r-- 1 system system 247,   6 1970-01-01 00:00 qcom,sp-hlos
cr--r--r-- 1 system system 247,   0 1970-01-01 00:00 qcom,system
cr--r--r-- 1 system system 247,   9 1970-01-01 00:00 qcom,user-contig
cr--r--r-- 1 system system 247,   1 1970-01-01 00:00 system

/dev/dri:
total 0
crw-rw-rw- 1 root graphics 226,   0 1970-01-01 00:00 card0
crw-rw-rw- 1 root graphics 226, 128 1970-01-01 00:00 renderD128

/dev/fscklogs:
total 4
-rwxrwx--- 1 root system 1315 1970-01-01 00:00 fsck

/dev/input:
total 0
crw-rw---- 1 root input 13,  64 1970-01-01 00:00 event0
crw-rw---- 1 root input 13,  65 1970-01-01 00:00 event1
crw-rw---- 1 root input 13,  66 1970-01-01 00:00 event2
crw-rw---- 1 root input 13,  67 1970-01-01 00:00 event3
crw-rw---- 1 root input 13,  68 1970-01-01 00:00 event4
crw-rw---- 1 root input 13,  69 1970-01-01 00:00 event5
crw-rw---- 1 root input 13,  70 1970-01-01 00:00 event6

/dev/mem_buf_vm:
total 0
cr--r--r-- 1 system system 511,  14 1970-01-01 00:00 qcom,cp_app
cr--r--r-- 1 system system 511,   4 1970-01-01 00:00 qcom,cp_bitstream
cr--r--r-- 1 system system 511,   7 1970-01-01 00:00 qcom,cp_camera
cr--r--r-- 1 system system 511,  10 1970-01-01 00:00 qcom,cp_camera_preview
cr--r--r-- 1 system system 511,  13 1970-01-01 00:00 qcom,cp_cdsp
cr--r--r-- 1 system system 511,   6 1970-01-01 00:00 qcom,cp_non_pixel
cr--r--r-- 1 system system 511,   5 1970-01-01 00:00 qcom,cp_pixel
cr--r--r-- 1 system system 511,   8 1970-01-01 00:00 qcom,cp_sec_display
cr--r--r-- 1 system system 511,  12 1970-01-01 00:00 qcom,cp_spss_hlos_shared
cr--r--r-- 1 system system 511,   9 1970-01-01 00:00 qcom,cp_spss_sp
cr--r--r-- 1 system system 511,  11 1970-01-01 00:00 qcom,cp_spss_sp_shared
cr--r--r-- 1 system system 511,   3 1970-01-01 00:00 qcom,cp_touch
cr--r--r-- 1 system system 511,   2 1970-01-01 00:00 qcom,hlos
cr--r--r-- 1 system system 511,   1 1970-01-01 00:00 qcom,oemvm
cr--r--r-- 1 system system 511,  15 1970-01-01 00:00 qcom,self
cr--r--r-- 1 system system 511,   0 1970-01-01 00:00 qcom,trusted_vm

/dev/memcg:
total 0
drwxr-xr-x 2 system system 0 1970-01-01 00:00 apps
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.clone_children
--w--w--w- 1 root   root   0 2024-11-04 17:43 cgroup.event_control
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.procs
-r--r--r-- 1 root   root   0 2024-11-04 17:43 cgroup.sane_behavior
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory.failcnt
--w------- 1 root   root   0 2024-11-04 17:43 memory.force_empty
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory.kmem.failcnt
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory.kmem.limit_in_bytes
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory.kmem.max_usage_in_bytes
-r--r--r-- 1 root   root   0 2024-11-04 17:43 memory.kmem.slabinfo
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory.kmem.tcp.failcnt
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory.kmem.tcp.limit_in_bytes
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory.kmem.tcp.max_usage_in_bytes
-r--r--r-- 1 root   root   0 2024-11-04 17:43 memory.kmem.tcp.usage_in_bytes
-r--r--r-- 1 root   root   0 2024-11-04 17:43 memory.kmem.usage_in_bytes
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory.limit_in_bytes
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory.max_usage_in_bytes
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory.memsw.failcnt
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory.memsw.limit_in_bytes
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory.memsw.max_usage_in_bytes
-r--r--r-- 1 root   root   0 2024-11-04 17:43 memory.memsw.usage_in_bytes
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory.move_charge_at_immigrate
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory.oom_control
----r----- 1 root   system 0 1970-01-01 00:00 memory.pressure_level
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory.soft_limit_in_bytes
-r--r--r-- 1 root   root   0 2024-11-04 17:43 memory.stat
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory.swappiness
-r--r--r-- 1 root   root   0 2024-11-04 17:43 memory.usage_in_bytes
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 memory.use_hierarchy
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 notify_on_release
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 release_agent
dr-xr-x--- 2 system system 0 1970-01-01 00:00 system
-rw-r--r-- 1 root   root   0 2024-11-04 17:43 tasks

/dev/memcg/apps:
total 0
-rw-r--r-- 1 root root 0 2024-11-04 17:43 cgroup.clone_children
--w--w--w- 1 root root 0 2024-11-04 17:43 cgroup.event_control
-rw-r--r-- 1 root root 0 2024-11-04 17:43 cgroup.procs
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.failcnt
--w------- 1 root root 0 2024-11-04 17:43 memory.force_empty
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.failcnt
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.limit_in_bytes
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.max_usage_in_bytes
-r--r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.slabinfo
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.tcp.failcnt
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.tcp.limit_in_bytes
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.tcp.max_usage_in_bytes
-r--r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.tcp.usage_in_bytes
-r--r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.usage_in_bytes
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.limit_in_bytes
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.max_usage_in_bytes
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.memsw.failcnt
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.memsw.limit_in_bytes
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.memsw.max_usage_in_bytes
-r--r--r-- 1 root root 0 2024-11-04 17:43 memory.memsw.usage_in_bytes
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.move_charge_at_immigrate
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.oom_control
---------- 1 root root 0 2024-11-04 17:43 memory.pressure_level
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.soft_limit_in_bytes
-r--r--r-- 1 root root 0 2024-11-04 17:43 memory.stat
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.swappiness
-r--r--r-- 1 root root 0 2024-11-04 17:43 memory.usage_in_bytes
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.use_hierarchy
-rw-r--r-- 1 root root 0 2024-11-04 17:43 notify_on_release
-rw-r--r-- 1 root root 0 2024-11-04 17:43 tasks

/dev/memcg/system:
total 0
-rw-r--r-- 1 root root 0 2024-11-04 17:43 cgroup.clone_children
--w--w--w- 1 root root 0 2024-11-04 17:43 cgroup.event_control
-rw-r--r-- 1 root root 0 2024-11-04 17:43 cgroup.procs
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.failcnt
--w------- 1 root root 0 2024-11-04 17:43 memory.force_empty
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.failcnt
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.limit_in_bytes
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.max_usage_in_bytes
-r--r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.slabinfo
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.tcp.failcnt
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.tcp.limit_in_bytes
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.tcp.max_usage_in_bytes
-r--r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.tcp.usage_in_bytes
-r--r--r-- 1 root root 0 2024-11-04 17:43 memory.kmem.usage_in_bytes
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.limit_in_bytes
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.max_usage_in_bytes
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.memsw.failcnt
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.memsw.limit_in_bytes
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.memsw.max_usage_in_bytes
-r--r--r-- 1 root root 0 2024-11-04 17:43 memory.memsw.usage_in_bytes
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.move_charge_at_immigrate
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.oom_control
---------- 1 root root 0 2024-11-04 17:43 memory.pressure_level
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.soft_limit_in_bytes
-r--r--r-- 1 root root 0 2024-11-04 17:43 memory.stat
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.swappiness
-r--r--r-- 1 root root 0 2024-11-04 17:43 memory.usage_in_bytes
-rw-r--r-- 1 root root 0 2024-11-04 17:43 memory.use_hierarchy
-rw-r--r-- 1 root root 0 2024-11-04 17:43 notify_on_release
-rw-r--r-- 1 root root 0 2024-11-04 17:43 tasks

/dev/net:
total 0
lrwxrwxrwx 1 root root 6 1970-01-01 00:00 tun -> ../tun

/dev/pts:
total 0
c--------- 1 root root 5,   2 1970-01-01 00:00 ptmx

/dev/snd:
total 0
crw-rw---- 1 system audio 116,  35 1970-01-01 00:00 controlC0
crw-rw---- 1 system audio 116,   2 1970-01-01 00:00 pcmC0D0p
crw-rw---- 1 system audio 116,  12 1970-01-01 00:00 pcmC0D10c
crw-rw---- 1 system audio 116,  13 1970-01-01 00:00 pcmC0D11c
crw-rw---- 1 system audio 116,  14 1970-01-01 00:00 pcmC0D12p
crw-rw---- 1 system audio 116,  15 1970-01-01 00:00 pcmC0D13p
crw-rw---- 1 system audio 116,  16 1970-01-01 00:00 pcmC0D14c
crw-rw---- 1 system audio 116,  17 1970-01-01 00:00 pcmC0D15c
crw-rw---- 1 system audio 116,  18 1970-01-01 00:00 pcmC0D16p
crw-rw---- 1 system audio 116,  19 1970-01-01 00:00 pcmC0D17c
crw-rw---- 1 system audio 116,  20 1970-01-01 00:00 pcmC0D18p
crw-rw---- 1 system audio 116,  21 1970-01-01 00:00 pcmC0D19c
crw-rw---- 1 system audio 116,   3 1970-01-01 00:00 pcmC0D1p
crw-rw---- 1 system audio 116,  22 1970-01-01 00:00 pcmC0D20p
crw-rw---- 1 system audio 116,  23 1970-01-01 00:00 pcmC0D21c
crw-rw---- 1 system audio 116,  24 1970-01-01 00:00 pcmC0D22p
crw-rw---- 1 system audio 116,  25 1970-01-01 00:00 pcmC0D23c
crw-rw---- 1 system audio 116,  26 1970-01-01 00:00 pcmC0D24p
crw-rw---- 1 system audio 116,  27 1970-01-01 00:00 pcmC0D25c
crw-rw---- 1 system audio 116,  28 1970-01-01 00:00 pcmC0D26p
crw-rw---- 1 system audio 116,  29 1970-01-01 00:00 pcmC0D27c
crw-rw---- 1 system audio 116,  30 1970-01-01 00:00 pcmC0D28p
crw-rw---- 1 system audio 116,  31 1970-01-01 00:00 pcmC0D29p
crw-rw---- 1 system audio 116,   4 1970-01-01 00:00 pcmC0D2p
crw-rw---- 1 system audio 116,  34 1970-01-01 00:00 pcmC0D30c
crw-rw---- 1 system audio 116,   5 1970-01-01 00:00 pcmC0D3p
crw-rw---- 1 system audio 116,   6 1970-01-01 00:00 pcmC0D4p
crw-rw---- 1 system audio 116,   7 1970-01-01 00:00 pcmC0D5p
crw-rw---- 1 system audio 116,   8 1970-01-01 00:00 pcmC0D6c
crw-rw---- 1 system audio 116,   9 1970-01-01 00:00 pcmC0D7c
crw-rw---- 1 system audio 116,  10 1970-01-01 00:00 pcmC0D8c
crw-rw---- 1 system audio 116,  11 1970-01-01 00:00 pcmC0D9c
crw-rw---- 1 system audio 116,  33 1970-01-01 00:00 timer

/dev/socket:
total 0
drwxrws--- 2 system         system         40 1970-01-01 00:00 RIDL
srw-rw---- 1 system         system          0 2024-11-04 17:41 adbd
srw-rw---- 1 radio          radio           0 1970-01-01 00:00 adpl_cmd_uds_file
drwxrwxr-x 2 audioserver    audioserver    40 1970-01-01 00:00 audioserver
srw-rw---- 1 root           inet            0 1970-01-01 00:00 dnsproxyd
srw-rw---- 1 root           radio           0 1970-01-01 00:00 dpmd
srw-rw---- 1 root           inet            0 1970-01-01 00:00 dpmwrapper
srw-rw---- 1 root           inet            0 1970-01-01 00:00 fwmarkd
srw-rw---- 1 system         radio           0 1970-01-01 00:00 ims_datad
srw-rw---- 1 system         system          0 1970-01-01 00:00 lmkd
srw-rw-rw- 1 logd           logd            0 1970-01-01 00:00 logd
srw-rw-rw- 1 logd           logd            0 1970-01-01 00:00 logdr
s-w--w--w- 1 logd           logd            0 1970-01-01 00:00 logdw
srw-rw---- 1 root           system          0 1970-01-01 00:00 mdns
srw-rw---- 1 root           system          0 2024-11-04 17:36 msm_irqbalance
drwxr-x--- 2 radio          radio          40 1970-01-01 00:00 netmgr
drwxrwx--- 2 thread_network thread_network 40 1970-01-01 00:00 ot-daemon
drwxr-x--- 2 radio          radio          40 1970-01-01 00:00 port-bridge
drwxrwx-wx 2 system         system         40 1970-01-01 00:00 powerhal
srw-rw---- 1 system         system          0 1970-01-01 00:00 pps
srw-rw-rw- 1 prng_seeder    prng_seeder     0 1970-01-01 00:00 prng_seeder
srw-rw-rw- 1 root           root            0 1970-01-01 00:00 property_service
srw-rw---- 1 root           system          0 1970-01-01 00:00 property_service_for_system
drwxr-x--- 2 radio          radio          40 1970-01-01 00:00 qcrild
drwxrws--- 2 media          audio          40 1970-01-01 00:00 qmux_audio
drwxrws--- 2 bluetooth      bluetooth      40 1970-01-01 00:00 qmux_bluetooth
drwxrws--- 2 gps            gps            40 1970-01-01 00:00 qmux_gps
drwxrws--- 2 nfc            nfc            40 1970-01-01 00:00 qmux_nfc
drwxrws--- 2 radio          radio          60 2024-11-04 17:36 qmux_radio
srw-rw---- 1 radio          radio           0 1970-01-01 00:00 qti_dpm_uds_file
drwxr-xr-x 2 system         system         40 1970-01-01 00:00 scd
drwxr-x--- 2 radio          radio          40 1970-01-01 00:00 shsusrd
s-w--w--w- 1 statsd         statsd          0 1970-01-01 00:00 statsdw
srw-rw---- 1 system         system          0 1970-01-01 00:00 tad
srw-rw---- 1 root           inet            0 1970-01-01 00:00 tcm
srw-rw-rw- 1 system         system          0 1970-01-01 00:00 tombstoned_crash
srw-rw-rw- 1 system         system          0 1970-01-01 00:00 tombstoned_intercept
srw-rw-rw- 1 system         system          0 1970-01-01 00:00 tombstoned_java_trace
srw-rw-rw- 1 root           root            0 1970-01-01 00:00 traced_consumer
srw-rw-rw- 1 root           root            0 1970-01-01 00:00 traced_producer
srw-rw---- 1 root           system          0 1970-01-01 00:00 usap_pool_primary
srw-rw---- 1 root           system          0 1970-01-01 00:00 usap_pool_secondary
drwxrws--- 2 wifi           wifi           40 1970-01-01 00:00 wifihal
srw-rw---- 1 root           system          0 1970-01-01 00:00 zygote
srw-rw---- 1 root           system          0 1970-01-01 00:00 zygote_secondary

/dev/socket/RIDL:
total 0

/dev/socket/audioserver:
total 0

/dev/socket/netmgr:
total 0

/dev/socket/ot-daemon:
total 0

/dev/socket/port-bridge:
total 0

/dev/socket/powerhal:
total 0

/dev/socket/qcrild:
total 0

/dev/socket/qmux_audio:
total 0

/dev/socket/qmux_bluetooth:
total 0

/dev/socket/qmux_gps:
total 0

/dev/socket/qmux_nfc:
total 0

/dev/socket/qmux_radio:
total 0
srw-rw---- 1 radio radio 0 2024-11-04 17:36 ril_ipc

/dev/socket/scd:
total 0

/dev/socket/shsusrd:
total 0

/dev/socket/wifihal:
total 0

/dev/sys:
total 0
drwxr-xr-x 3 system system 60 1970-01-01 00:00 block
drwxr-xr-x 3 system system 60 1970-01-01 00:00 fs

/dev/sys/block:
total 0
drwxr-xr-x 2 system system 80 1970-01-01 00:00 by-name

/dev/sys/block/by-name:
total 0
lrwxrwxrwx 1 root root 20 1970-01-01 00:00 rootdisk -> /sys/class/block/sda
lrwxrwxrwx 1 root root 22 1970-01-01 00:00 userdata -> /sys/class/block/dm-44

/dev/sys/fs:
total 0
drwxr-xr-x 2 system system 60 1970-01-01 00:00 by-name

/dev/sys/fs/by-name:
total 0
lrwxrwxrwx 1 root root 18 1970-01-01 00:00 userdata -> /sys/fs/f2fs/dm-44

/dev/usb-ffs:
total 0
dr-xr-x--- 1 shell shell 0 1970-01-01 00:00 adb
dr-xr-x--- 1 mtp   mtp   0 1970-01-01 00:00 mtp
dr-xr-x--- 1 mtp   mtp   0 1970-01-01 00:00 ptp

/dev/usb-ffs/adb:
total 0
-rw-rw---- 1 shell shell 0 1970-01-01 00:00 ep0
-rw-rw---- 1 shell shell 0 2024-11-04 17:41 ep1
-rw-rw---- 1 shell shell 0 2024-11-04 17:41 ep2

/dev/usb-ffs/mtp:
total 0
-rw-rw---- 1 mtp mtp 0 1970-01-01 00:00 ep0

/dev/usb-ffs/ptp:
total 0
-rw-rw---- 1 mtp mtp 0 1970-01-01 00:00 ep0

```