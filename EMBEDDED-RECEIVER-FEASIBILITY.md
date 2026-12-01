# Embedded receiver feasibility — independent reference experiments

Research note, 1 December 2026. First-generation KEF LSX remains the architectural reference; independent portable experiments do not establish compatibility with its firmware or any other product.

## Results

- Public embedded references show that compact RTOS audio systems can combine networking, buffering, clocks, media decoding and serial digital audio output. Microchip SAM9X60 is an ARM926EJ-S example; it is not evidence that another processor shares its BSP or binary interfaces.
- A separate, pinned fixed-point AAC-LC decoder comparison (FAAD2 2.11.4, GPL-2.0-or-later) decoded eight synthetic stereo 44.1/48 kHz fixture combinations on ARM926EJ-S under QEMU. Host/ARM maximum sample difference was one signed-16 LSB. Measured decoder-only text/read-only size was 72,633 bytes at -Os, peak requested heap 22,764 bytes and observed stack touch 45,916 bytes. These are scoped measurements, not a production RAM limit, real-time benchmark or target-device test. Version 2.12.0 explicitly removes the former fixed-point support.
- Original generic application components compiled together as ARM926 relocatable objects: 18,826 bytes text at -Os and 37,032 bytes illustrative aggregate state. Compiler/library helpers, operating system, drivers, media transport/security, extra buffers and physical interfaces are not included.
- Original normalizer successfully exercised bounded 10 ms block delivery on host and an emulated public ARM926 ThreadX configuration. A separate host composition delivered 16,320 stereo frames of real synthetic decoded PCM with exact byte comparison; 64 incomplete-block frames remained explicitly retained.
- Independent continuous scheduling model, lifecycle state machine and host UDP/RTOS tests passed their scoped fixtures. The timing result is a synthetic model, not proof of synchronized speakers.

## Sources and caveats

- Microchip SAM9X60 product information: https://www.microchip.com/en-us/product/SAM9X60
- FAAD2 upstream and version change: https://github.com/FreewareAdvancedAudio/faad2/releases/tag/2.12.0
- Eclipse ThreadX: https://github.com/eclipse-threadx/threadx

No proprietary firmware, vendor binaries, third-party source, keys, device credentials or target deployment material are included. The decoder comparison is not an authorization to combine or redistribute code under incompatible terms. No firmware image has been built or applied; no real Apple-authenticated session or physical playback has been demonstrated. Actual device entry, ABI, resource availability, supported rollback, codecs and audio handoff remain independent verification gates.
