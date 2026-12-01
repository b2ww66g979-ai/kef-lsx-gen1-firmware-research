# Why similar AV receivers are not interchangeable firmware targets

## Verified platform transition

Denon's EU conformity documents identify different network module families in closely related AV receivers. The 2016 AVR-X3300W document identifies CY920 software; the 2017 AVR-X2400H document identifies AIOS 4.0 (LEGO). These are OEM regulatory records, not download manifests or proof of interchangeability.

- [Denon AVR-X3300W declaration, p. 2](https://manuals.denon.com/CEdeclaration/pdf/AVR-X3300W_CE_DoC_R3.pdf)
- [Denon AVR-X2400H declaration, p. 2](https://manuals.denon.com/CEdeclaration/pdf/AVR-X2400H_CE_DoC_R4.pdf)
- [Arcadyan AIOS 4.0 integrator manual, pp. 3, 5](https://fccid.io/RAX-AIOS4-0S/User-Manual/OEM-Manual-2780275.pdf)
- [CY920 manufacturer data sheet](https://fccid.io/m/0dba9ffcef09b5d5c9a1e7a6ca747db5e3f0f87137b24467891c24e283e230f7.pdf)

The AIOS family documentation describes a Broadcom BCM58305, 256 MB DDR3L RAM and 4 Gbit NAND. CY920 documentation instead identifies DM920 with 64 MB DDR2 and 16 MB serial flash. Nominal memory capacity is not application-available memory, nor is NAND interchangeable with serial flash.

## KEF first-generation LSX remains the relevant comparison

[KEF's official LSX release notes](https://assets.kef.com/pdf_doc/LSX/LSX_Firmware_Release_Note_V04_International.pdf#page=1) date the AirPlay 2 addition to version 4.0 on 3 June 2019. The first-generation speaker is a valuable product-level precedent; the fact of an update does not supply a portable executable, a target SDK, device authentication, or a supported deployment interface.

## Independent interoperability research

Treat host control, network/audio transport, clock estimation, audio rendering, and firmware recovery as separate engineering boundaries. Independently authored bounded audio and clock components may be tested in generic environments, but such tests cannot establish physical hardware compatibility or protocol conformance.

This note deliberately contains only source-backed architecture observations and public documentation links. No vendor binaries, firmware URLs, credentials, target entry instructions, or proprietary source are supplied. Cross-model firmware installation is not recommended on this evidence.
