# Public release history

## v0.5.3 Stable · December 24, 2026

**Native System & Security Update**

### Added

- **Terminal.** A native local shell with ANSI emulation, scrollback, and an on-screen keyboard. Sessions run without privileges in private namespaces and have no external network interface.
- **Credential Vault.** Encrypted local storage for SSH keys, passwords, tokens, and notes, based on Argon2id and XChaCha20-Poly1305.
- **Device lock.** PIN or password authentication, configurable automatic locking, and increasing delays after failed attempts that continue across restarts.
- **System Monitor.** Nine live hardware and system views with charts and a sortable process list.
- **Camera.** Front and rear preview, JPEG photos, and MP4 video with hardware-encoded H.264 and AAC audio.
- **Capture indicators.** Status bar dots that follow the camera and microphone state reported by the kernel drivers.
- **Library.** Browsing, search, viewing, and playback for photos, video, and audio, with decoding in a restricted worker.
- **Network & Internet.** Per-network IPv4 and DNS, connection checks, diagnostics, history, and time synchronization status.

### Changed

- Split the system into a compact boot image and a verified, read-only 64 MiB OS payload, with a pinned fallback payload and a USB rescue environment. The boot image went from 13,428,752 to 9,164,816 bytes, about 31.75% smaller. Total OS storage increased.
- Replaced Wi-Fi polling with an event-driven network service that recovers from lost connections and stopped clients.
- Restricted SSH to the USB connection. It was also reachable over Wi-Fi before.
- Required a paired, trusted device and approval on the tablet for every incoming Bluetooth file, and turned off the unused Bluetooth file services.

### Fixed

- Restart now returns to normal startup when a charger is connected.
- A recording that stops early because of low storage, the size limit, or a microphone error is kept.
- The screen stays on during recording and playback.

### Deployment

- Installed on BOOT and RECOVERY. Both readbacks matched the approved image, and existing user data was unchanged.
- Bluetooth transfer from a real phone, manual IPv4, custom DNS, and wall chargers remain unverified.

## v0.5.2 Stable · December 4, 2026

- Enabled the onboard Qualcomm 8x16 WCD microphone through native ALSA capture. The background DSP service prepares both audio directions after boot, and the recorder activates the microphone when needed.
- Added Voice Recorder to Home, with a level meter, pause and resume, and save or discard controls. Saves 48 kHz mono 16-bit PCM WAV files in the persistent Voice Recordings folder.
- Added a native player from Voice Recorder and File Manager with pause, seek, volume, and mute. The recorder, player, and speaker test coordinate access to the audio device.
- Corrected a vendor capture timing issue with memory-mapped reads and verified a two-minute recording, seeking, storage persistence, and audio resource cleanup. The owner approved recording clarity and playback in a manual listening test.
- Deployed a single 13,428,752-byte Stable image to BOOT and RECOVERY. Both SHA-256 readbacks and boot tests passed. A saved WAV played from both boot paths with the same checksum.

## v0.5.1 Stable · December 3, 2026

- Replaced development color markers with an animated native boot screen and a coordinated first-frame handoff. Fixed physical backlight blanking and cold-boot touchscreen resume.
- Refined the powered-off charging display and initial charger detection. Added screen wake previews for charger attachment and detachment.
- Unified battery and charger state across native views. Added signed current, voltage, temperature, and health detail, and verified the vendor charging termination and voltage-based recharge behavior under the tested USB conditions.
- Made onboard speaker initialization persistent across restarts through Qualcomm DSP startup and ALSA. Added a bundled speaker test with volume and mute controls.
- Verified the same production payload on BOOT and RECOVERY, including readback integrity, normal startup, and hardware smoke tests.

## v0.5.0 Stable · December 2, 2026

- Moved Control OS to normal main BOOT and retained a working RECOVERY installation.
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
