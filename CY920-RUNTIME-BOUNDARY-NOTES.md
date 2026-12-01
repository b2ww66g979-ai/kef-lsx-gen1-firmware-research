# CY920 runtime compatibility — separating kernel execution from application loading

Research note, 2026-12-01. This is an independent interoperability investigation, not an installation guide. No production device, vendor SDK, firmware, credentials or security bypass was used.

- Microchip's CY920 Getting Started Guide (DS50002260B) documents an evaluation platform, its running application and basic audio/network configuration. The guide is not a third-party application deployment specification. Its pre-AirPlay-2 demonstrations do not establish later protocol support or a field upgrade mechanism.
- The open-source Eclipse ThreadX kernel and its optional dynamic module framework are distinct. In the pinned public 6.5.2.202603b archive (commit b2868c3d2849aab95d04cedcf8885d3f81798c86), ordinary kernel ports include ARM9 and Cortex-A5, while the separate ports_module inventory does not include either. A successful independent generic ARM kernel experiment therefore does not imply a compatible stock module loader.
- A documented runtime entry and its precise ABI, device initialization, driver ownership, memory layout, audio clock contract and recovery procedure are independent prerequisites. Identical CPU instruction-set support or module model numbers alone do not establish those facts.
- Independent portable code should use an explicit binding with bounded queues, monotonic time, backend completion records, and quiescence confirmation. Transport loss, missing receipts or ambiguous ownership must prevent storage reuse. An independent synthetic test does not establish a production device's DMA behavior.

Public references:
- Microchip CY920 evaluation guide (manufacturer-authored public regulatory exhibit): https://fcc.report/FCC-ID/ZQO-CY920C/2626455.pdf
- Eclipse ThreadX official Module Manager requirements: https://threadx.io/releases/6.5.1/threadx-modules/main/chapter3.html
- Pinned upstream source: https://github.com/eclipse-threadx/threadx/tree/b2868c3d2849aab95d04cedcf8885d3f81798c86
- Prior generic execution evidence: [CY920 independent execution feasibility](CY920-INDEPENDENT-EXECUTION-FEASIBILITY.md)

No target-specific entry directions, proprietary firmware, personal data or claimed native AirPlay 2 implementation are included.
