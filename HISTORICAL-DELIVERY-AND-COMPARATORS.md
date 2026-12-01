# KEF LSX Gen 1 — historical delivery and comparative firmware evidence (M81)

Research snapshot, 1 December 2026. Metadata, original analysis and public source links only. No original firmware, keys, restricted code, extracted vendor sections, or instructions for device modification.

## Historical release
The original [international V02 release note](https://cdn.shopify.com/s/files/1/0013/9326/2681/files/LSX_Firmware_Release_Note_V02_International.pdf?2841) was recovered: 1,124,208 bytes, SHA-256 `5e81bb94f4064a0084082178f251b564dfd5fc8bbba620990e30557193175286`. The manufacturer’s [official release history](https://assets.kef.com/pdf_doc/LSX/LSX-Firmware-Release-Note-International.pdf) dates LSX firmware 4.0 / AirPlay 2 to 3 June 2019. Archived manufacturer support pages from [November 2018](https://web.archive.org/web/20181122102112/http://us.kef.com:80/product-support), [May 2019](https://web.archive.org/web/20190517100859/https://us.kef.com/product-support), [July 2019](https://web.archive.org/web/20190717230942/https://us.kef.com/product-support) and [November 2019](https://web.archive.org/web/20191112204646/https://us.kef.com/product-support) point to app-mediated LSX updating, unlike LS50 Wireless's distinct desktop update process. They identify versions and release-note links; no original 2019 LSX firmware payload was recovered.

## Exact shared byte-window experiment
Cross-comparison of the four previously fingerprinted OEM packages used source-aligned, non-overlapping windows and exact matches anywhere in the corresponding destination record. Low-complexity windows excluded; counts and proportions only. Regional comparisons are positive controls. Synthetic tests, including comparison against independent brute force, passed.

| Record | Window | LS50W → LSX | LSX → LS50W |
|---|---:|---:|---:|
| Runtime | 64 bytes | 26.85% | 25.33% |
| Runtime | 256 bytes | 13.7717% | 13.0090% |
| Runtime | 1,024 bytes | 9.8575% | 9.1553% |
| Configuration | 256 bytes | 93.7908% | 94.1176% |
| Resources | 256 bytes | 99.9073% | 99.5708% |

This reinforces the distinction between extensive shared configuration/resource content and meaningful runtime divergence. These percentages are neither a fraction of reusable executable code nor evidence for an isolated AirPlay 2 module. Exact window matching is sensitive to changed bytes, record layout, and compiler differences. Embedded build labels are not independently verified compilation or release dates.

## Comparator caution
Bose's [published release history](https://support.bose.com/article/cmsp-stwla-adapterlk-software-and-firmware-versions---ka08c000001bufsaaa?language=en_US) identifies an explicitly newer SoundTouch cohort for AirPlay 2 in 2020. Both older and newer packages, independently matched to the [manufacturer's catalogue](https://downloads.bose.com/ced/soundtouch/mr4_22097fe2/index.xml) CRCs, contained the same AirPlay/366.0 string. This is a direct false-positive warning: an isolated protocol/version string cannot establish product-level AirPlay 2 support or locate a transferable receiver.

An independent [Zeppelin Air project, zd1](https://github.com/pawlowskialex/zd1), reports native AirPlay 2 on earlier DM870 hardware. This is maintainer-reported working hardware, not our reproduction. Its [status](https://github.com/pawlowskialex/zd1/blob/main/docs/status.md) and [NOTICE](https://github.com/pawlowskialex/zd1/blob/main/NOTICE.md) describe hardware-specific replacement of both host and module firmware and mixed licensing including vendor binaries. It is interesting feasibility evidence, not a compatible KEF/other-product image or evidence of any cross-device install path.

## Conclusion
Historical notes establish the OTA upgrade; binary comparisons establish shared platform ancestry and runtime variation, not a transplantable AP2 library. Product-specific loader, runtime contracts, drivers, safety controls, rights and recovery remain distinct engineering questions. No device was modified in this research.
