# First-generation KEF LSX firmware research

Independent, read-only research into the original 2018 KEF LSX, not LSX II or LS50 Wireless. No affiliation with KEF, Microchip, Apple or other manufacturers. Research snapshot: 2026-12-01.

## Main finding

KEF [introduced AirPlay 2 in firmware 4.0 on 3 June 2019](https://assets.kef.com/pdf_doc/LSX/LSX-Firmware-Release-Note-International.pdf). A later official 5.2 package contains a distinct BridgeCo bCoD network image with DM920, JukeBlox SDK, ThreadX ARM9 and AirPlay receiver identifiers, separate from host, system and DSP firmware. This is evidence that the CY920/DM920 hardware family supported AirPlay 2 in a shipping product, not proof of portability or permission to reuse firmware.

## Provenance

| Artifact | Verified observation |
|---|---|
| [Official original LSX manifest](https://assets.kef.com/pm/pm_firmware/lsx/LSXUpdate.json) | 189 bytes, version 520, SHA-256 d33e62c0a0937d9d46a1698a47ac8bedcccc408a89d5601ab85771c1b7332539 |
| [Official firmware](https://assets.kef.com/pm/pm_firmware/lsx/KEF_LSX_V520_S270_D100.fw) | KEF_LSX_V520_S270_D100.fw, 10,022,944 bytes |
| SHA-256 | 991b19704770cdcda2e5865a564ec5596b13e85bca78f57200e13fd5c8737179 |
| Integrity | Outer payload CRC and three internal section CRCs independently match |

The package was downloaded from KEF on 2026-12-01. The independent [zarif98/kef-lsx-notes research](https://github.com/zarif98/kef-lsx-notes/blob/master/tools/README.md) reports exactly the same digest. No external project code copied. A historical public OTA endpoint identified in older KEF Control app archives also returns the byte-identical latest manifest. The archived app versions suggest a change from the old manifest host between 2.5.27 (December 2022) and 2.5.28 (March 2023); manifests have June 2022 modification dates. Third-party APK archives were not independently authenticated. The historical firmware 4.0 itself has not been located. The later 5.2 release cannot prove exactly which components changed in the 2019 upgrade.

## Firmware architecture

| Candidate role | Size | Evidence |
|---|---:|---|
| Outer header | 32 bytes | Bounds reconcile |
| DM920 network | 9,777,152 bytes | bCoD v1; three CRC-valid sections, SDK/runtime and AirPlay identifiers |
| Wi-Fi host MCU | 57,344 bytes | Distinct Cortex-M vector table and host role |
| System/DSP MCU | 106,496 bytes | Separate STM32-like controller image |
| DSP 48 kHz candidate | 40,960 bytes | V1.00, 72 bounded register/program records |
| DSP 96 kHz candidate | 40,960 bytes | V1.00, 79 bounded records |

The DSP record payload sizes are 36,470 and 28,356 bytes. Converging rate-specific diagnostic labels, register semantics and KEF's stated output modes strongly support 48/96 kHz variants rather than primary/secondary assignment. Two trailing bytes remain uncharacterized. The CRCs establish integrity, not cryptographic authentication or installability.

[Public FCC internal photographs](https://fccid.io/m/6a2da6e8e44129b3e0b413145e094ef5614d5733c158988c7b160dd77ccacf8d.pdf) and [first-hand 2024 teardown](https://www.audiosciencereview.com/forum/index.php?threads=kef-lsx-teardown-and-repair.55697/#post-2027506) independently document CY920-C, separate controller positions, ADAU1451, WM8805, CS4272, PCM1754 and CC8520. Public [CY920 module datasheet](https://fccid.io/ZQO-CY92024C/User-Manual/User-Manual-I-2322212.pdf) and [Microchip 2014 JB4 announcement](https://ir.microchip.com/news-events/press-releases/detail/657/microchip-releases-fourth-generation-jukeblox-wi-fi-platform-for-the-ultimate-streaming-audio-entertainment-experience) corroborate the DM920 platform. Hardware sticker versions vary across certification and retail samples.

The Wi-Fi host firmware matches the distinctive peripheral organization documented for [NXP LPC11U6x/E6x](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/lpc/32233/1/UM10732.pdf), at family-level confidence only. The system controller's photographed 64-pin STM32F030 package and observed code address range strongly favor [STM32F030RC](https://www.st.com/resource/en/datasheet/stm32f030r8.pdf). Exact suffixes and physical routing remain unverified. The two DSP images are consistent with [Analog Devices ADAU1451 program/data/register organization](https://www.analog.com/media/en/technical-documentation/data-sheets/ADAU1452_1451_1450.pdf#page=32).

## SDK and receiver software lineage

The pinned network region contains JBSDK4_2_2_edmp_64MB-105706, ThreadX ARM9/RVDS, DM920_HAL, KnOS/3.2, AirPlay 2.0.2, revision 366.0, receiver-server/session queue, media processor, clock and precision-time-protocol identifiers. April 2019 build-like metadata precedes the June 2019 product update; the companion host 5.2 metadata is later. This is a static observation, not a live trace, full original compiler ABI, or a portable AirPlay library. The complete ThreadX point release and exact DM920 CPU subtype are unknown.

The [2011 SMSC JukeBlox 2.1 brief](https://ww1.microchip.com/downloads/jp/DeviceDoc/jukeblox2_1fs.pdf) and [2012 JukeBlox 3.0 overview](https://ww1.microchip.com/downloads/en/DeviceDoc/jukeblox3_0po.pdf) independently document ThreadX and the host-controlled eDMP profile. The latter identifies ARM926EJ on DM870A, a predecessor, not DM920. Microchip's 2014 JB4 launch predates AirPlay 2, introduced by [Apple in 2018](https://www.apple.com/newsroom/2018/05/ios-11-4-brings-stereo-pairs-and-multi-room-audio-with-airplay-2/). The 2019 LSX release is the product-specific positive precedent.

Current [Eclipse ThreadX hardware support](https://threadx.io/releases/6.5.2/home/main/hardware-support.html) includes ARM9 via AC5/GNU/IAR, but its [support policy](https://threadx.io/releases/6.5.1/home/main/releases-and-support.html) explicitly excludes legacy Express Logic ThreadX 5.x and older from open sourcing. Current ThreadX and generic ARM9-class emulation support independent tests, not an exact DM920 model or reuse of the original product runtime. The complete DS60001278 DM920 data sheet, DS70005181 SDK guide and exact vendor SDK were not obtained.

## Audio and interoperability

The network image contains separate receiver latency, playout and timeline compensation concepts; the companion regions identify downstream speaker-link modes and DSP/audio interface status. In its [Gen1 manual p60](https://assets.kef.com/pdf_doc/LSX/LSX-manual-EN.pdf#page=60), KEF states the speaker-link output regimes are 24-bit/48 kHz wireless and 24-bit/96 kHz cable, with media resampling. These are not necessarily the incoming AirPlay transport format or measured receiver latency. Network synchronization, local media output and downstream audio timing must be treated separately. Internal configuration values are omitted.

The [community first-generation control protocol](https://github.com/grgsim/pykef-w1/blob/master/docs/PROTOCOL.md) and [Home Assistant integration](https://www.home-assistant.io/integrations/kef/) independently document local product controls and firmware-version namespaces. Static host/system controller evidence corroborates the separation. No live device was accessed or queried; exact route and command mapping are not established.

## Comparators

- [Pioneer VSX-930-K teardown](https://www.digitalvideoht.it/prove/audio/sorgenti-ht/sintoamplificatori/pioneer-vsx-930-k.html): independently identified CY920-C with distinct DSP; [WFA57235](https://device.report/wifi/WFA57235) names ThreadX 5.5; [historical Pioneer firmware listing](https://www.pioneer-audiovisual.de/eu/firmware_update/63/) exists, but direct download was not verified. No AirPlay 2 established.
- [Pioneer VSX-830 certification WFA57232](https://device.report/wifi/WFA57232): ThreadX 5.5, no verified AirPlay 2.
- KEF LS50 Wireless: [WFA65558](https://device.report/wifi/WFA65558) identifies KnOS; [official product support](https://uk.kef.com/pages/ls50w-product-support) differentiates Wi-Fi, MCU and DSP versions. Not an original LSX or verified AP2 donor.

No second exact product with independently verified CY920-family hardware and downloadable AirPlay 2 firmware was found. Same hardware family or suppliers do not prove interchangeability.

## Scope and limitations

This is independent documentation, public citations, minimized identification metadata, and read-only analysis; not a firmware replacement, updater, recovery tool, bypass, access guide or AirPlay implementation. No vendor firmware, proprietary or third-party code/resources, secrets, confidential diagrams, personal/device identifiers, raw logs, internal configuration values, vulnerability details or modification procedures are redistributed. No device was flashed, no original-program execution, hardware recovery, exact runtime ABI, cross-product portability, or Apple certification proved. See [Apple MFi](https://mfi.apple.com/en/how-it-works) for separate AirPlay technology rights. No repository code license has been selected. Contributions should identify primary evidence, reproducible static observations and inference, and contain sanitized data only.
