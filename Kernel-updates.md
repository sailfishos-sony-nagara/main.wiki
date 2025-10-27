Kernel and kernel modules are updated using the following sources:

- https://github.com/LineageOS/android_kernel_qcom_sm8450
- https://github.com/LineageOS/android_kernel_qcom_sm8450-modules
- https://github.com/sony-nagara/copyleft-sources

## Tools

To merge copyleft sources with git repos, find-archive-matches.py from https://github.com/rinigus/lineage-scripts is used (manual at https://github.com/rinigus/lineage-scripts/blob/main/docs/updates-based-on-source-dumps.md). 

## Current status

Kernel sources merged till copyleft version [64.2.A.2.258](https://github.com/sony-nagara/copyleft-sources/commit/ee0cc11e5482b96a1b9880b8b69ba6721570ae27)

Kernel modules merged till copyleft version [64.2.A.2.215](https://github.com/sony-nagara/copyleft-sources/commit/8cb7dd5c5eb7dd3c36e2c9ba3daf7105b5aad467)

## Merging kernel source

Kernel source is relatively straightforward. For merging with LOS21 repo, just merge on top of our kernel sources. 

For merging with copyleft sources, use find-archive-matches.py script with merge script through separate repository. For example, check out extra copy of kernel sources and run from that sources:

```sh
find-archive-matches.py /stock/copyleft-sources/nagara-2.2.0-rel/copyleft-publications/kernel_platform/msm-kernel/ ./ --make-merge-script --merge-script-export-dir /lineage/kernel/sony/sm8450 --diff --files "arch/arm64/configs/vendor/waipio_GKI.config drivers/gpu/msm/kgsl.c drivers/char/adsprpc.c drivers/slimbus/qcom-ngd-ctrl.c drivers/media/platform/msm/cvp/cvp_hfi.c drivers/misc/qseecom.c drivers/media/platform/msm/cvp/hfi_response_handler.c"

# run generated script
bash merge-script.sh
```

As a result, changes will be copied to `/lineage/kernel/sony/sm8450` source tree. Enter these sources and examine changes via `git diff`. If all fits, commit them as usual. See find-archive-matches.py script docs for further details.
