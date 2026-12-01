# Original KEF LSX and LS50 Wireless: network section comparison

Research snapshot: 2026-12-01. Independent read-only investigation; no affiliation with KEF, Microchip or Apple. See [the main research note](README.md) and [historical AirPlay 2 evidence](HISTORICAL-AIRPLAY2.md).

## LSX 5.2 network section boundaries

The official [original LSX 5.2 firmware](https://assets.kef.com/pm/pm_firmware/lsx/KEF_LSX_V520_S270_D100.fw) was fetched again. Its SHA-256 matches the previous observation: 991b19704770cdcda2e5865a564ec5596b13e85bca78f57200e13fd5c8737179. The three previously identified CRC-checked network records have these additional static properties:

| Observation | Record 1 | Record 2 | Record 3 |
|---|---:|---:|---:|
| Record body bytes | 8,464,788 | 78,648 | 1,233,288 |
| Exact receiver/runtime ID markers (eight types) | All eight present | None | None |
| Generic AirPlay token hits | 73 | 0 | 2 |
| Generic AirTunes token hits | 115 | 3 | 7 |
| Configuration-like attribute metadata | Not assigned | Present | Not assigned |
| Resource-rich HTML/image signatures | Not assigned | Not assigned | Present |

The exact marker types are previously reported identifiers for the receiver version, AirTunes service and processor, precision timing, DM920 HAL, JukeBlox build and ThreadX ARM9. Their concentration in record 1 is stronger evidence than generic keyword searches. Record 2 appears configuration-like; record 3 contains HTML and numerous image signatures. These are inferred functions, not exclusive classifications. Record 1 contains an integrated software environment, not a demonstrated standalone AirPlay 2 library.

## Original LS50 Wireless regional comparator (not LSX)

KEF's [original LS50 Wireless support page](https://uk.kef.com/pages/ls50w-product-support) links a desktop updater. Inspection of its public manifest reference led to three official version 300 regional network packages. The [release notes](https://assets.kef.com/pdf_doc/ls50w/LS50-Wireless-Firmware-Release-Note.pdf) date Wi-Fi v3.0.0 to 19 November 2019; the CDN Last-Modified header is 18 November. February date-like filenames are not evidence of earlier publication.

| Observation | LS50 Wireless v3.0.0 (US/EU/TW) | LSX v5.2 |
|---|---:|---:|
| Whole package bytes | 9,292,320 | 10,022,944 |
| Record 1 bytes | 7,974,876 | 8,464,788 |
| Record 2 bytes | 78,592 / 78,612 / 78,608 | 78,648 |
| Record 3 bytes | 1,205,616 | 1,233,288 |
| Receiver version marker | AirPlay/190.9 | AirPlay/366.0 |
| DM920 HAL and ThreadX ARM9 | Both present | Both present |

All three LS50W primary runtime records are byte-identical across regions, as are the resource records. Only record 2 varies among the network records; a separate companion area also differs by six bytes between each regional pair. Outer and record CRCs match, and ETags match the MD5 digests of the retrieved packages. These are integrity checks, not OEM digital signature verification.

| Region | Whole-package SHA-256 |
|---|---|
| US | a5ea1adc3a7f4ea0d2ee747c344202e1abe8080354b3407f1b8ce2284d6c23e5 |
| EU | e495ae97515d1a2fdfbb3f8d31d18f499fdadb355d68b8487d5eb2b4a86b6181 |
| TW | 000bd45f6c015ca6d50bd9c3b34d441fdb1f15e7b2b6c3133316251a89418a53 |

All three have the same header-reported record capacities as the LSX snapshot and contain JukeBlox build identifiers ending 104721 and 105243. The latter is also observed in historical LSX version tuples, so that suffix alone cannot demonstrate AirPlay 2 support or whole-binary identity. The LS50W runtime lacks the exact 5.2 receiver and precision-timing markers. The 489,912-byte runtime size difference is not a measurement of AirPlay 2's size: products, features and releases are confounded. This is an older receiver-generation sibling comparison, not the original LSX pre/post-AirPlay 2 pair. Exact original LSX 3.0 and 4.0 files remain unrecovered.

## Platform lineage and constraints

The official [JukeBlox 3.0 platform guide](https://ww1.microchip.com/downloads/en/DeviceDoc/jukeblox3_0po.pdf) describes AirPlay middleware, distinct standalone and host-controlled embedded product profiles, bootloader binaries and SDK libraries. Configuration-only changes differ from changes requiring recompilation. This is v3.0 precedent, not proof of v4.x interchangeability.

The older [Harmony ThreadX examples licence](https://microchip-mplab-harmony.github.io/azure-rtos-threadx/mplab_harmony_license.html) expressly excludes CX870 and CY920. The [newer example licence](https://github.com/Microchip-MPLAB-Harmony/eclipse_threadx_apps/blob/3a09a46bb2816b5ee75c1810435d6d54febd8e8e/Microchip_SLA001.md) uses different restrictive terms. The [independent upstream Eclipse ThreadX kernel](https://github.com/eclipse-threadx/threadx) is MIT-licensed, but does not supply chip-specific OEM drivers, receiver libraries or a compatible loader.

The original Naim Mu-so and Mu-so Qb FCC exhibits ([Mu-so p8](https://fccid.io/2ACURMUSO/Internal-Photos/Internal-Photos-2401885.pdf#page=8), [Qb p4](https://fccid.io/2ACURMUSOQB/Internal-Photos/Internal-Photos-pdf-2820502.pdf#page=4)) identify the same CX870-3B-D network module. Naim's [2016 release announcement](https://forums.naimaudio.com/topic.php?coid=159503632588889&oid=61543321015167581) documents an earlier AirPlay library update, and a [2022 owner report](https://community.naimaudio.com/t/firmware-update-to-1st-gen-muso-qb-not-being-downloded-installed/26033) describes separate model-specific support files. Network record identity in those files is unverified. The [DM870 data brief](https://ww1.microchip.com/downloads/cn/DeviceDoc/dm870db.pdf) describes a 240 MHz ARM926EJ system core and separate processing engines; not a DM920 datasheet.

Apple's [March 2025 AirPlay audio SDK security update](https://support.apple.com/en-am/122403) is a further reason to treat historical receiver firmware as research artifacts, not a deployment recommendation; the LSX's affected status is unknown.

## Scope

No proprietary binaries, extracted code or resources, credentials, raw logs, private project information or device modification procedures are published. No third-party software rights are granted or assumed. No cross-product compatibility, native execution, installation or certification is claimed.
