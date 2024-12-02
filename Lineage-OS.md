
Below are some Lineage porting notes that maybe important at some stage later

## Device specific configuration - Yodo example

There is no Lineage OS port for Xperia Nagara. If we want to make one, here are the repositories that were needed for Yodo.

- [GitHub - LineageOS/android_device_sony_pdx234](https://github.com/LineageOS/android_device_sony_pdx234)
  
  - [GitHub - LineageOS/android_device_sony_sm8550-common](https://github.com/LineageOS/android_device_sony_sm8550-common) 
    
    - [GitHub - LineageOS/android_hardware_sony](https://github.com/LineageOS/android_hardware_sony) Seems like generic Sony hw repo
    
    - [GitHub - LineageOS/android_kernel_sony_sm8550](https://github.com/LineageOS/android_kernel_sony_sm8550)
    
    - [GitHub - LineageOS/android_kernel_sony_sm8550-devicetrees](https://github.com/LineageOS/android_kernel_sony_sm8550-devicetrees)
    
    - [GitHub - LineageOS/android_kernel_sony_sm8550-modules](https://github.com/LineageOS/android_kernel_sony_sm8550-modules)
    
    - vendor/sony/sm8550-common/BoardConfigVendor.mk
  
  - vendor/sony/pdx234/BoardConfigVendor.mk

Tracked using lineage.dependencies and includes in BoardConfig.mk

## What is available via Sony

* Device trees: [GitHub - sonyxperiadev/kernel-copyleft-dts](https://github.com/sonyxperiadev/kernel-copyleft-dts)

* Kernel and modules: [Open source archives](https://developer.sony.com/open-source/aosp-on-xperia-open-devices/downloads/open-source-archives) ; For codes see copyleft dts repo above

We can get missing information from stock ROM. See [Extracting-data-from-stock-ROM](Extracting-data-from-stock-ROM).

## Device trees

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

Few changes in Kernel not merged so far:
```
Differing file without match: drivers/media/radio/rtc6226/radio-rtc6226-common.c
Differing file without match: drivers/media/radio/rtc6226/radio-rtc6226-i2c.c
Differing file without match: drivers/media/radio/rtc6226/radio-rtc6226.h
Differing file without match: drivers/usb/dwc3/dwc3-msm-core.c

Missing directory: drivers/bus/mhi/core
Missing file: drivers/block/null_blk.h
Missing file: drivers/block/null_blk_main.c
Missing file: drivers/block/null_blk_trace.c
Missing file: drivers/block/null_blk_trace.h
Missing file: drivers/block/null_blk_zoned.c
Missing file: drivers/block/sx8.c
Missing file: drivers/bus/mhi/core/Makefile
Missing file: drivers/bus/mhi/core/boot.c
Missing file: drivers/bus/mhi/core/debugfs.c
Missing file: drivers/bus/mhi/core/init.c
Missing file: drivers/bus/mhi/core/internal.h
Missing file: drivers/bus/mhi/core/main.c
Missing file: drivers/bus/mhi/core/misc.c
Missing file: drivers/bus/mhi/core/misc.h
Missing file: drivers/bus/mhi/core/pm.c
Missing file: drivers/input/serio/i8042-x86ia64io.h
Missing file: drivers/misc/kxrctrl/README.md
Missing file: drivers/misc/kxrctrl/aphost.c
Missing file: drivers/misc/kxrctrl/aphost.h
Missing file: drivers/misc/kxrctrl/local_rled_chip.c
Missing file: drivers/net/vxlan.c
```

