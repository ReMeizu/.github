# ReMeizu

Community Android and Linux ports for Meizu phones. We maintain device trees,
kernel sources and hardware interfaces for older MediaTek and Qualcomm boards.

[Build instructions](https://github.com/ReMeizu/android_local_manifests_meizu)
 · [Firmware releases](https://github.com/nomorecoolnicknames/remeizu-releases/releases)
 · [Linux 6.18](https://github.com/ReMeizu/linux-remeizu)

## LineageOS 20 · Android 13

Start with the manifest for your exact board. Each device guide lists
the available hardware tests and remaining gaps.

| Phone | Device tree | Kernel | Vendor files |
| --- | --- | --- | --- |
| M5c · MT6737M | [m5c](https://github.com/ReMeizu/android_device_meizu_m5c) | [4.9](https://github.com/ReMeizu/android_kernel_meizu_m5c) | [M5c](https://github.com/ReMeizu/android_vendor_meizu_m5c) |
| MX6 · MT6797 | [m95](https://github.com/ReMeizu/android_device_meizu_m95) | [3.18](https://github.com/ReMeizu/android_kernel_meizu_m95) | [MX6](https://github.com/ReMeizu/android_vendor_meizu_m95) |
| M3 Note · MT6755 | [m3note](https://github.com/ReMeizu/android_device_meizu_m3note) | [4.9](https://github.com/ReMeizu/android_kernel_meizu_mt6755) | [M3 Note](https://github.com/ReMeizu/android_vendor_meizu_m3note) |

**M3 Note owners:** the shared LineageOS 20 package targets M681 only.
L681 has a different board and needs a matching image.

The [common tree](https://github.com/ReMeizu/android_device_meizu_common)
contains platform patches and the MediaTek IMS service. These builds still
depend on proprietary libraries and firmware, distributed under their own terms.

## Other ports

- [LineageOS 22.2](https://github.com/ReMeizu/android_device_meizu_a15)
  pairs ten experimental board profiles with prebuilt Linux 6.18 kernels.
  The [HAL sources](https://github.com/ReMeizu/android_device_meizu_a15/tree/lineage-22.2/hardware/remeizu)
  live alongside the device configurations.
- [Meizu M6 Note](https://github.com/ReMeizu/meizu-m1721-pmaports)
  tracks postmarketOS on the Qualcomm MSM8953 platform.
- Standalone Android trees are available for the
  [M2 Note](https://github.com/ReMeizu/android_device_meizu_m2note),
  [M5s](https://github.com/ReMeizu/android_device_meizu_m5s),
  [M6](https://github.com/ReMeizu/android_device_meizu_m6),
  [M6T](https://github.com/ReMeizu/android_device_meizu_m6t),
  [M681](https://github.com/ReMeizu/android_device_meizu_m681) and
  [L681](https://github.com/ReMeizu/android_device_meizu_l681).
  Check the branch and required inputs before building.

## Reporting a problem

Include the exact model and board revision, build or source revision,
steps to reproduce, and a short log excerpt. Remove phone numbers,
serial numbers, SIM identifiers, account details and keys before posting.

ReMeizu is an independent community project.
