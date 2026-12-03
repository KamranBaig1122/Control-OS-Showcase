# Public release history

## v0.5.1 Stable · December 3, 2026

- Replaced development color markers with an animated native boot screen and a coordinated first-frame handoff. Fixed physical backlight blanking and cold-boot touchscreen resume.
- Refined the powered-off charging display and initial charger detection. Added screen wake previews for charger attachment and detachment.
- Unified battery and charger state across native views. Added signed current, voltage, temperature, and health detail, and verified the vendor charging termination and voltage-based recharge behavior under the tested USB conditions.
- Made onboard speaker initialization persistent across restarts through Qualcomm DSP startup and ALSA. Added a bundled speaker test with volume and mute controls.
- Verified the same production payload on BOOT and RECOVERY, including readback integrity, normal startup, and hardware smoke tests.

## v0.5.0 Stable · December 2, 2026

- Moved Quartzle to normal main BOOT and retained a working RECOVERY installation.
- Bundled radio support data for Android-independent operation and reused former SYSTEM space as part of the single Internal Storage volume.
- Added the native powered-off charging display with hardware-key wake and a transition into normal startup.
- Boot-tested Stable from both partitions and verified the installation by SHA-256 readback.

## v0.4.0 · November 13, 2026

- Booted the standalone Linux kernel and native LVGL interface on real hardware through RECOVERY.
- Added the PIN lock screen, brightness and power settings, rotation, native user storage navigation, and Bluetooth transfers in both directions.
- Retained the old BOOT installation during recovery-based hardware development.

## Earlier bring-up · November 2026

- v0.2 milestones established custom kernel boot, a working framebuffer, and touch on the tablet.
- v0.3 milestones qualified Wi-Fi selection, remembered networks, and automatic reconnect on hardware.
