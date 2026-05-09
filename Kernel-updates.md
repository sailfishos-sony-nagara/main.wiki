Kernel and kernel modules are updated using the following sources:

- https://github.com/LineageOS/android_kernel_qcom_sm8450
- https://github.com/LineageOS/android_kernel_qcom_sm8450-modules
- https://github.com/sony-nagara/copyleft-sources

## Tools

To merge copyleft sources with git repos, find-archive-matches.py from https://github.com/rinigus/lineage-scripts is used (manual at https://github.com/rinigus/lineage-scripts/blob/main/docs/updates-based-on-source-dumps.md). 

## Current status

Kernel sources merged till copyleft version 64.2.A.2.272

Kernel modules merged till copyleft version 64.2.A.2.272

## Merging kernel source with copyleft

Kernel source is relatively straightforward. For merging with LOS21 repo, just merge on top of our kernel sources. 

For merging with copyleft sources, use find-archive-matches.py script with merge script through separate repository. For example, check out extra copy of kernel sources and run from that sources:

```sh
find-archive-matches.py /stock/copyleft-sources/nagara-2.2.0-rel/copyleft-publications/kernel_platform/msm-kernel/ ./ --make-merge-script --merge-script-export-dir /lineage/kernel/sony/sm8450 --diff --files "arch/arm64/configs/vendor/waipio_GKI.config drivers/gpu/msm/kgsl.c drivers/char/adsprpc.c drivers/slimbus/qcom-ngd-ctrl.c drivers/media/platform/msm/cvp/cvp_hfi.c drivers/misc/qseecom.c drivers/media/platform/msm/cvp/hfi_response_handler.c"

# run generated script
bash merge-script.sh
```

As a result, changes will be copied to `/lineage/kernel/sony/sm8450` source tree. Enter these sources and examine changes via `git diff`. If all fits, commit them as usual. See find-archive-matches.py script docs for further details.

## Merging kernel modules with copyleft

Similar scheme works for kernel modules. Difference is due to the way modules are packaged in a single repository in Lineage. So, when updating modules from audio-kernel, for example, we first have to find which repository and which version is used in sm8450-modules.

In case of audio-kernel, we have to get to https://github.com/LineageOS/android_kernel_qcom_sm8450-modules/tree/lineage-20/qcom/opensource/audio-kernel and check in its commits for relevan information. For example, right now, the last commit message was 
"Merge tag 'LA.VENDOR.1.0.r1-27300-WAIPIO.QSSI15.0' of https://git.codelinaro.org/clo/la/platform/vendor/qcom/opensource/audio-kernel-ar into lineage-20". So, we go on and get that version:

```sh
git clone https://git.codelinaro.org/clo/la/platform/vendor/qcom/opensource/audio-kernel-ar.git
cd audio-kernel-ar
git checkout LA.VENDOR.1.0.r1-27300-WAIPIO.QSSI15.0
```

find the differences and patch
```sh
find-archive-matches.py /stock/copyleft-sources/nagara-2.2.0-rel/copyleft-publications/vendor/qcom/opensource/audio-kernel/ ./ --make-merge-script --merge-script-export-dir /data/nvme/rinigus/lineage/kernel/sony/sm8450-modules/qcom/opensource/audio-kernel/ --diff
bash merge-script.sh
```

Similar procedure has to be done with each of the submodules.

## Notes

- From changes in 64.2.A.2.272, I skipped changes in kernel_platform/msm-kernel/drivers/media/platform/qcom/venus/hfi_venus.c for `venus_sfr_print`. If they are important, I am sure they will get into the code via Lineage. Other changes were in already.

