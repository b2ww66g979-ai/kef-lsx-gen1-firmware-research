# CY920-family independent execution feasibility (M82)

Independent research snapshot, 1 December 2026. This note reports original generic-ARM software tests and public manufacturer documentation, not a vendor firmware patch or device installation procedure.

## Generic executable experiment

The independently authored PCM ownership, packet-staging and nominal frame-clock routines were compiled as a code-only capsule with a deliberately independent test function table. GCC 14.2.1 and Clang 23.1.0 built ARMv5TE ARM and Thumb configurations. Each artifact's identical bytes executed at two distinct virtual memory locations in a QEMU Linux-user fixture under generic ARM926 and Cortex-A9 CPU models.

All eight compiler/instruction/CPU combinations passed. Text sizes were 3,756–5,848 bytes; the synthetic caller workspace was 32,056 bytes. All four builds had no unresolved symbols or ELF relocation records and only a nonempty allocated text section. Each configuration checked 256 synthetic 4,096-frame packets, including queue-full retry, exact byte integrity, 44.1/48 kHz and nominal tick wrap. These are repeated functional stress cases, not real DAC output, receiver performance or precision-time synchronization. A test-specific synchronous completion callback is not a real audio-driver receipt.

This is evidence of portable original audio-boundary logic under our deliberately defined test ABI. It is not an exact DM920 CPU identification, a validated production runtime/loader, AirPlay 2 protocol implementation, or a basis for cross-device firmware installation.

## Manufacturer documentation and limitations

The manufacturer's [2014 CY920 CE2 evaluation guide](https://fccid.io/m/8f11d2dd4bcad620026f7fce23a6c60dda0712b1f1e3712162141ae4cdfce2c3.pdf) distinguishes a reference evaluation-board environment from an OEM product. It documents booting a valid application and development diagnostics; it does not document arbitrary third-party production firmware loading. The earlier [2011 DM870 SDK brief](https://ww1.microchip.com/downloads/jp/DeviceDoc/jukeblox2_1fs.pdf#page=6) describes its own bootloaders, tooling and chipset-specific drivers. Those are predecessor-platform facts, not evidence of a compatible DM920 board support package.

Microchip's [2015 MPLAB Harmony license](https://ww1.microchip.com/downloads/cn/DeviceDoc/cn584519.pdf#page=2) expressly excludes CX870 and CY920 from that agreement. Independent public upstream components must be assessed under their own licenses; generic framework availability does not convey rights to the target's proprietary SDK, firmware or drivers.

The existing [zd1 comparator](https://github.com/pawlowskialex/zd1) reports native AirPlay 2 on earlier DM870 hardware, but depends on a board-specific Linux environment and a mixed-license stack. Its existence does not establish CY920 interchangeability. Device-specific board support, host controls, clock and audio drivers, exact ABI, authorized runtime loading and supported restoration remain essential.

No device was accessed, no firmware or restricted source is redistributed, and no native device execution or installation is claimed.
