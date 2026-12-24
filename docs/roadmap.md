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

- Return to normal startup after a restart with the charger connected.
- Add a sandboxed local Terminal, an encrypted Credential Vault, and a device lock with PIN or password.
- Add System Monitor, front and rear Camera with capture indicators, and Library for photos, video, and audio.
- Split the system into a compact boot image and a verified read-only OS payload with a pinned fallback and a USB rescue environment.
- Add Network & Internet settings with diagnostics and automatic recovery, and restrict SSH to USB.
- Require pairing and approval on the tablet for incoming Bluetooth files.

## Current stable release

**v0.5.3 Stable · December 24, 2026.** The Native System & Security Update is complete. The same production image was read back and boot-tested on BOOT and RECOVERY. The operator selects RECOVERY using the device keys. The supervisor restarts the UI, and the image configures a normal reboot on kernel panic. The [release history](../CHANGELOG.md) and [engineering notes](engineering-notes.md) summarize the release and its hardware evidence.

## Pending improvements

| Area | Current boundary and next test |
| --- | --- |
| Extended hardware reliability | Qualify long battery standby, repeated suspend and resume, reconnect, and thermal behavior across representative use. |
| Recorder reliability | Test sustained recording with nearly full storage and qualify recovery of partial drafts after sudden power loss. |
| Charger coverage | Exercise cold insertion, unplug and long-press boot on dedicated adapters. Current evidence covers the tested USB SDP input. Dedicated bypass and sustained battery-independent operation remain unverified. |
| Development fallback and watchdog handling | Keep Stable in BOOT while testing Development in RECOVERY. Qualify the Development guard for UI failure and missing heartbeat, then test controlled kernel faults and hard-lockup recovery. |
| Payload and rescue handling | The fallback payload and USB rescue work. Power loss during an installation and a one-step reinstall still need work. |
| Bluetooth transfer | Verify a complete transfer with a real phone, including the refusal of an unpaired device. Add code comparison during pairing. |
| Live network coverage | Test manual IPv4, custom DNS, and switching between two Wi-Fi networks on real networks. |
| Terminal hardening | Add a system-call filter and a storage quota. |
| Video decoding | Investigate hardware decoding. Playback uses software decoding today. |

## Planned releases

These releases are plans. None of their features is part of v0.5.3.

| Release | Planned focus |
| --- | --- |
| v0.5.4 | Secure server connectivity |
| v0.5.5 | Dedicated Ubuntu Server management |
| v0.5.6 | Dedicated Proxmox management |
| v0.5.7 | Unified infrastructure dashboard |
| v0.5.8 | Signed OTA updates and rollback |

Longer-term work includes automatic rollback based on system health, device identity and enrollment, and remote status and commands for self-hosted infrastructure. Local SSH over USB is available today.
