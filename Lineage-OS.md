There is no Lineage OS port for Xperia Nagara. If we want to make one, here are the repositories that were needed for Yodo.



## Device specific configuration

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
