# Historical AirPlay 2 update follow-up (2026-12-01)

This is a source-backed extension to the first-generation LSX research. No firmware, APK, device identifiers, proprietary code, raw logs or modification procedures are reproduced. All cited firmware identifiers are public product-version metadata.

## 2019 release timeline

- KEF [November 2018 product sheet](https://assets.kef.com/documents/lsx/LSX_Info_sheet_EN_20181101.pdf) announced the original LSX with forthcoming AirPlay 2 support.
- The [original manufacturer's release notes](https://assets.kef.com/pdf_doc/LSX/LSX_Firmware_Release_Note_V04_International.pdf) and [later release history](https://assets.kef.com/pdf_doc/LSX/LSX-Firmware-Release-Note-International.pdf) identify v3.0 (19 Nov 2018), v4.0 (3 Jun 2019, AirPlay 2), v4.1 (10 Oct 2019), and v5.1 (4 Jan 2021). The 2019 manual's network onboarding distinguishes devices with and without AirPlay 2.
- Archived Android KEF Control 2.4.3 (1 Apr 2019) and 2.5.1 (31 May 2019) were recovered for read-only provenance research. The latter release note says some controls require LSX v4.0 or later. Both refer to the same public legacy manifest URL previously found in the 2020 app. The APKs' checksums match third-party archive metadata, not independent OEM signing verification; neither app is the firmware itself. The legacy endpoint still serves v5.2. Neither an authenticated original v4.0 package nor a preceding v3.0 package has been located.

## Public version fingerprints

| Release family | Reported identifier | Provenance |
|---|---|---|
| 4.0 | p20.4031905270.105243 | [August 2019 owner report, corroborated by another owner](https://community.roonlabs.com/t/kef-lsx-drops-disappears-comes-back-with-core-restart/74790/14) |
| 4.1 | p20.4101909240.105243 | [Home Assistant KEF integration](https://www.home-assistant.io/integrations/kef/) |
| 5.1 | p20.5102011250.105243 | [October 2021 owner report](https://community.roonlabs.com/t/kef-lsx-no-longer-showing-in-roon/175127) |

The shared suffix across three release families is consistent with separately versioned components and evolving host/product builds. It does not establish unchanged network bytes, a separate AirPlay binary, or the exact 2019 SDK image. The early 4.0 identifier is a useful archive-search discriminator, not an inferred update filename. No authenticated historical version pair.

## Earlier BridgeCo-family positive precedent

Naim [announced first-generation Mu-so Qb and Mu-so AirPlay 2 upgrades](https://forums.naimaudio.com/topic.php?coid=159503632588890&oid=77878162231088316) on 12 and 14 November 2018. The company's [software director](https://community.naimaudio.com/t/qobuz/6080/88) subsequently identified this as a major BridgeCo-platform engineering project, and [the same engineer](https://community.naimaudio.com/t/any-update-on-the-vtuner-outage-please-jan-2025/38768/359) identified the first-generation pair as CX870. The manufacturer [2021 v2.0.0 release](https://community.naimaudio.com/t/mu-so-mu-so-qb-1st-gen-firmware-2-0-0-update/18974) also describes updating the AirPlay 2 library.

The earlier CX870 is not identical to CY920/DM920. These are independently documented legacy-platform upgrades, not interchangeability, a donor image, a freely usable implementation or a port to other products.

## Processor runtime interpretation

The existing LSX image contains a legacy ThreadX ARM9/RVDS software-port identifier. Separately, the Bluetooth stack supplier [SEARAN lists CY920 as Cortex-A5](https://searanllc.com/platforms/). Neither datum is proof of the installed physical DM920 core/ABI: software port names can outlive a processor generation, and a supplier table is less authoritative than a complete SoC technical reference. Treat ARM9 compatibility and Cortex-A5 as research hypotheses, not interchangeable BSPs. Modern [Microchip-supported ThreadX examples](https://github.com/Microchip-MPLAB-Harmony/eclipse_threadx_apps/tree/3a09a46bb2816b5ee75c1810435d6d54febd8e8e/apps/threadx/basic_threadx) cover independent SAM9X60 and SAMA5D29 platforms; these are not CY920 SDKs.

## Limits

No hardware accessed, firmware flashed or cross-product native execution established. No third-party code, binary or private project details published. The precise OEM SDK, approved original-code execution, authentic stock recovery, and relevant licensing remain separate gates.
