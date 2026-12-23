![ReMeizu — Android and Linux for Meizu phones. PRO 7, MX6 and M5c.](https://raw.githubusercontent.com/ReMeizu/.github/main/profile/assets/remeizu.png?v=cd741ad1)

<p align="center">
  <a href="https://github.com/ReMeizu/remeizu-releases/releases"><strong>Downloads</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/ReMeizu/android_local_manifests_meizu"><strong>Build</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/ReMeizu/android_device_meizu_a15#board-profiles"><strong>Families</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/ReMeizu/linux-remeizu"><strong>Linux</strong></a>
</p>

## Find your phone

Choose your **model and board revision**. Phone links open the source tree.
For installation packages, check the firmware links below.

| SoC | Phones | Sources |
| --- | --- | --- |
| MT6750 | [M3s](https://github.com/ReMeizu/android_device_meizu_a15/tree/lineage-22.2/m3s) · [M6](https://github.com/ReMeizu/android_device_meizu_m6) · [M6T](https://github.com/ReMeizu/android_device_meizu_m6t) · [U10](https://github.com/ReMeizu/android_device_meizu_a15/tree/lineage-22.2/u10) | [M6 kernel](https://github.com/ReMeizu/android_kernel_meizu_m6) · [U10 kernel](https://github.com/ReMeizu/android_kernel_meizu_u10_u20) |
| MT6755 | M3 Note · [M681](https://github.com/ReMeizu/android_device_meizu_m681) · [L681](https://github.com/ReMeizu/android_device_meizu_l681) | [Shared tree](https://github.com/ReMeizu/android_device_meizu_m3note) · [Kernel](https://github.com/ReMeizu/android_kernel_meizu_mt6755) |
| MT6753 | [M2 Note](https://github.com/ReMeizu/android_device_meizu_m2note) · [M5s](https://github.com/ReMeizu/android_device_meizu_m5s) | [M5s kernel](https://github.com/ReMeizu/android_kernel_meizu_m5s) · [M2 Note kernel](https://github.com/ReMeizu/android_kernel_meizu_m2note) |
| MT6737M | [M5c](https://github.com/ReMeizu/android_device_meizu_m5c) | [Kernel](https://github.com/ReMeizu/android_kernel_meizu_m5c) · [Vendor](https://github.com/ReMeizu/android_vendor_meizu_m5c) |
| MT6757CD | PRO 7 Standard | [Kernel](https://github.com/ReMeizu/android_kernel_meizu_mt6757) |
| MT6797 | [MX6](https://github.com/ReMeizu/android_device_meizu_m95) | [Kernel](https://github.com/ReMeizu/android_kernel_meizu_m95) · [Vendor](https://github.com/ReMeizu/android_vendor_meizu_m95) |
| MSM8953 | [M6 Note](https://github.com/ReMeizu/meizu-m1721-pmaports) | postmarketOS |

**Firmware** · [PRO 7 Standard (M1792L)](https://github.com/ReMeizu/remeizu-releases/releases/tag/pro7s-lineage-20.0-20261219) · [M5c](https://github.com/ReMeizu/remeizu-releases/releases/tag/m5c-lineage-20.0-20261220) · [U20](https://github.com/ReMeizu/remeizu-releases/releases/tag/u20-lineage-16.0-20261005) · [All published builds](https://github.com/ReMeizu/remeizu-releases#choose-a-build)

> **M3 Note** · The LineageOS 20 package targets **M681** only. The L681
> revision needs its own boot image. M3s is a separate phone.

## Build from source

**LineageOS 20 · Android 13**

Pick [one local manifest](https://github.com/ReMeizu/android_local_manifests_meizu)
for M5c, MX6 or M3 Note. The manifests for the other phones need access to
private repositories. All of them share [platform patches](https://github.com/ReMeizu/android_device_meizu_common).
These builds still require proprietary vendor libraries and firmware.

**LineageOS 22.2 · Android 15**

[Ten board profiles](https://github.com/ReMeizu/android_device_meizu_a15)
share three boot configurations and an experimental [HAL implementation](https://github.com/ReMeizu/android_device_meizu_a15/tree/lineage-22.2/hardware/remeizu).
The [family checker](https://github.com/ReMeizu/android_device_meizu_a15#check-a-family)
matches each product to the device tree in its kernel image. Each board
keeps its own build target and partition sizes.

## Contribute

When reporting a problem, include your model, board revision, build tag,
steps to reproduce and the shortest relevant log excerpt. Remove serial
numbers, SIM identifiers, account details and keys before posting.

ReMeizu is an independent community project.

Product renders by Meizu · [PRO 7](https://openfile.meizu.com/group1/M00/01/B8/Cgbj0Fl4OWuAZ68jAAZbdb543-0423.png) · [MX6](https://m2.res.meizu.com/static/en/products/mx6/spec/images/mobile_silver_white_4d6d25f.png) · [M5c](https://m2.res.meizu.com/static/in/products/m5c/spec/images/mobile_blue_e65323f.png)
