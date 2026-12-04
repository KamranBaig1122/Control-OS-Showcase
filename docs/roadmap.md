# Roadmap

## Completed milestones

- Boot a custom device-specific kernel with Buildroot, early init, a native supervisor, and an LVGL interface on the Samsung Galaxy Tab E.
- Add Wi-Fi with saved networks, Bluetooth and OBEX, key-only USB SSH, NTP, persistent settings, PIN lock, brightness, rotation, and a local file manager.
- Move from recovery-only development to normal BOOT. Remove the Android userspace dependency, bundle radio support files, and reclaim the former SYSTEM area as part of Internal Storage.
- Install and verify Stable on both BOOT and RECOVERY. Retain physical RECOVERY, Samsung Download mode, and previously verified images for operator-driven rollback.
- Add native powered-off charging, then refine charger detection, display wake on connect and disconnect, and battery and external-power indications.
- Bring up the onboard speaker with automatic Qualcomm DSP initialization, ALSA playback, and volume and mute controls.
- Bring up the onboard microphone through ALSA. Add a native Voice Recorder with pause, resume, and persistent WAV saving, plus seekable playback from File Manager and Voice Recorder.
- Verify automatic audio readiness on both Stable boot paths, recording persistence across them, and microphone clarity and playback through owner listening tests.
- Keep one battery and charger state interpretation across native views. Verify the factory charge termination and voltage-based recharge behavior with the tested USB connection.

## Current stable release

**v0.5.2 Stable · December 4, 2026.** The same production image was read back and boot-tested on BOOT and RECOVERY. The operator selects RECOVERY using the device keys. The supervisor restarts the UI, and the image configures a normal reboot on kernel panic. The [release history](../CHANGELOG.md) and [engineering notes](engineering-notes.md) summarize the release and its hardware evidence.

## Pending improvements

| Area | Current boundary and next test |
| --- | --- |
| Extended hardware reliability | Qualify long battery standby, repeated suspend and resume, reconnect, and thermal behavior across representative use. |
| Recorder reliability | Test sustained recording with nearly full storage and qualify recovery of partial drafts after sudden power loss. The current player supports the recorder's PCM WAV format. |
| Charger coverage | Exercise cold insertion, unplug and long-press boot on dedicated adapters. Current evidence covers the tested USB SDP input. Dedicated bypass and sustained battery-independent operation remain unverified. |
| Development fallback and watchdog handling | Keep Stable in BOOT while testing Development in RECOVERY. Qualify the Development guard for UI failure and missing heartbeat, then test controlled kernel faults and hard-lockup recovery. |
| Dedicated rescue image | RECOVERY can manually restore main BOOT with the existing Stable environment. A smaller, independently maintained rescue image and one-step reinstall are still proposals. |

## Future development

- Design an A/B root filesystem with verified slot health and automatic rollback. The BOOT and RECOVERY installations provide distinct boot paths for the same initramfs release.
- Design signed OTA updates after failure recovery and rollback have been qualified.
- Define device identity and enrollment, secure server communication, and remote status and commands for self-hosted infrastructure. Local USB SSH is available today.
