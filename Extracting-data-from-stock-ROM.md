# Extracting data from stock ROM

As described below, it is simple to extract needed from the stock ROM by using firmware images downloaded by XperiFirm. 

To extract the data, you would need:

- [XperiFirm](https://xperifirm.com/)
- [UnSIN tool](https://xdaforums.com/t/tool-unsin-sin-v3-v4-v5-unpacker-v2-0.3128106/)

To get the firmware, start XperiFirm and download stock ROM you want to get the data from.

To examine content of `sin`-files:

- Use `unsin` from UnSIN tool to convert it to raw image file. Ex: `unsin super_X-FLASH-ALL-6348.sin`
- If it is a simpler image file (not "super"), you can mount it directly using Linux loop device. Ex: `mount -o ro modem_X-FLASH-ALL-6348.img explore` (here "explore" is a folder made to look into content)
- For "super" image, extract its components using `lpunpack`. `lpunpack` can be either packaged in your distribution (dev-util/android-tools in Gentoo) or you have to either compile it from AOSP sources or find pre-compiled binary. Ex: 
   ```
   mkdir -p super
   lpunpack super_X-FLASH-ALL-6348.img super
   sudo mount -o ro super/vendor_a.img explore
   ```
