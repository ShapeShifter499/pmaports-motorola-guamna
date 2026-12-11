# pmaports — Moto G Play 2021 (guamna) fork

A fork of [Nura (postmarketOS) pmaports](https://gitlab.postmarketos.org/postmarketOS/pmaports)
carrying the device and kernel packages for the **Motorola Moto G Play 2021**
(`motorola-guamna`, SM4250) mainline port, on branch `device-motorola-guamna`.
Upstream's own README follows below.

| package | what it is |
|---|---|
| `device/testing/device-motorola-guamna` | device package: deviceinfo, kernel command line, firmware from the phone's own partitions via msm-firmware-loader |
| `device/testing/linux-motorola-guamna` | mainline kernel (v7.3), pinned to a commit of [`ShapeShifter499/linux-moto-g-play-2021-guamna`](https://github.com/ShapeShifter499/linux-moto-g-play-2021-guamna) |

No vendor firmware is packaged. The Moto bootloader needs its own DTBs in the boot
image's dtb section: boot the image that pmbootstrap builds with `guamna-boot`
from [moto-g-play-2021-guamna-pmos-packages](https://github.com/ShapeShifter499/moto-g-play-2021-guamna-pmos-packages).
Docs and bring-up history: [moto-g-play-2021-port](https://github.com/ShapeShifter499/moto-g-play-2021-port).
Sister port: the LG V30 ([pmaports-lge-joan](https://github.com/ShapeShifter499/pmaports-lge-joan)).

---

# Nura aports repository

This repository contains the APKBUILD files for Nura-specific packages, along with the required patches and scripts, if any.

There are many more packages defined in the [Alpine Linux aports](https://gitlab.alpinelinux.org/alpine/aports/) on which these packages depend.

Helpful resources:

* [Issues](https://gitlab.postmarketos.org/postmarketOS/pmaports/-/work_items)
* [How to create a package](https://wiki.nura.eco/wiki/Create_a_package)
* [APKBUILD reference](https://wiki.alpinelinux.org/wiki/APKBUILD_Reference)
* [pmaports commit style](./COMMITSTYLE.md)
* [Approval rules](docs/merge-requests/approval-rules.md)
* [Alpine Linux aports](https://gitlab.alpinelinux.org/alpine/aports/)
* [Alpine Linux package search](https://pkgs.alpinelinux.org/packages)
* [postmarketOS package search](https://pkgs.nura.eco/packages)

## Git Hooks

You can find some useful git hooks in the `.githooks` directory.
To use them, run the following command after cloning this repository:

```sh
git config --local core.hooksPath .githooks
```
