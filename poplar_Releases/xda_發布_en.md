## Release notes
LineageOS 24.0 (Android 17) for the Sony Xperia XZ1 (Poplar), based on the 4.19 kernel.

If you find any issue other than those listed below, please report it promptly. I need log files to fix any problem (ideally both dmesg and logcat logs).

This is my first release on XDA, so please talk to me if you have any questions.

## Supported models
- G8342 (XZ1 Dual)
- G8341 (XZ1)
- 701SO (XZ1, SoftBank)
- SOV36 (XZ1, au)
- SO-01K (XZ1, docomo)

## Features
- Camera: Sony stock camera (excluding Sound Photo and ArtFilter Photo)
- Includes KernelSU-Next
- Automatic NFC version detection: Japanese and international versions
- Linux kernel: 4.19.325
- Performance tuning (adjust the CPU and GPU voltage-frequency curves)
- OpenEUICC (physical eSIM card management app)

## Performance tuning (test app)
**This is a test app.** It is under Settings > System > Performance tuning and lets you adjust the CPU and GPU voltage-frequency curves.

Presets:
- Stock: stock voltage and frequency
- Power saving (no overclock): undervolt only, no overclock (default)
- Power saving (undervolt and overclock): undervolt and enable the overclock
- Custom: drag the points on the curves to adjust the voltage point by point

Notes:
- Behavior and interface may change later
- If you run into display errors or crashes, try switching back to the Stock preset

## Tested and working
- Camera: Sony stock camera, including 960 fps super slow motion
- Fingerprint
- Charging
- Wi-Fi
- 4G (mobile data)
- VoLTE / VoWiFi (to use VoLTE / VoWiFi, I recommend first confirming it works on the stock ROM, then flashing this ROM; the built-in mbn switching still has many issues)
- Audio

## Tested models
- 701SO
- Other models have not been fully tested; reports from owners of each model are welcome

## Known issues
- Awaiting reports

## Installation
1. Unlock the bootloader.
2. Flash OrangeFox recovery, or the Lineage Recovery included in the ROM zip (if you run into problems with OrangeFox, switch to Lineage Recovery).
3. Wipe data. If the device won't boot, format DATA in recovery, or run fastboot -w.
4. Flash the ROM zip.
5. Flash GApps (optional), then reboot.

## Downloads
- ROM: https://github.com/h0353914-yoshino/lineageos-releases/releases
- Recovery (OrangeFox): https://github.com/h0353914-yoshino/lineageos-releases/releases/tag/orangefox-R12.0-20261212
- GApps: if you need them, I recommend NikGapps: https://nikgapps.com/downloads . It is best to flash it before the first boot

## Donate
If you like this ROM, you can support me on Ko-fi: https://ko-fi.com/I1N52CTZ4B

## Source code
- Kernel: https://github.com/h0353914-yoshino/android_kernel_sony_msm8998/tree/lineage-24.0
- Device tree (poplar): https://github.com/h0353914-yoshino/android_device_sony_poplar/tree/lineage-24.0
- Device tree (common): https://github.com/h0353914-yoshino/android_device_sony_yoshino-common/tree/lineage-24.0
- Vendor (poplar): https://github.com/h0353914-yoshino/proprietary_vendor_sony_poplar/tree/lineage-24.0
- Vendor (common): https://github.com/h0353914-yoshino/proprietary_vendor_sony_yoshino-common/tree/lineage-24.0
- Camera: https://github.com/h0353914-yoshino/android_vendor_sony_camera/tree/lineage-24.0
- Local manifests: https://github.com/h0353914-yoshino/local-manifests/blob/main/lineage-24.0.xml

## Upstream references
- Device tree (common): https://github.com/sony-msm89xx-development/android_device_sony_yoshino-common/tree/lineage-22.2
- Device tree (poplar): https://github.com/sony-msm89xx-development/android_device_sony_poplar/tree/lineage-22.2
- Vendor (poplar): https://github.com/sony-msm89xx-development/proprietary_vendor_sony_poplar/tree/lineage-22.2
- Vendor (common): https://github.com/sony-msm89xx-development/proprietary_vendor_sony_yoshino-common/tree/lineage-22.2
- Kernel: https://github.com/sony-msm89xx-development/android_kernel_sony_msm8998/tree/lineage-22.2
- Kernel: https://github.com/ederevx/android_kernel_qcom_msm8998-4-19/tree/msm8998

## Contributors
h0353914, log1cs, ederekun, jpark7420 (OTA updates)

## Reporting issues
If you find any issue, please report it promptly. I need log files to fix any problem (ideally both dmesg and logcat logs).

## ROM information
- ROM OS version: Android 17
- ROM kernel: Linux 4.19

## Version
- Status: Stable
- Current stable version: 2026/12/24
