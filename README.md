# Control OS

**v0.5.3 Stable · December 24, 2026**

Control OS is a native embedded Linux system for the Samsung Galaxy Tab E. The project repurposes consumer hardware as a dedicated control tablet for self-hosted infrastructure and uses that target to explore kernel bring-up, hardware integration, and dependable deployment. The current release provides a local tablet interface with a sandboxed terminal, encrypted credential storage, device lock, system monitoring, camera, media library, and network management. Server enrollment and remote control are future work.

The implementation source code remains private. This public showcase documents the architecture, engineering decisions, and hardware evidence.

## Target hardware

| Component | Configuration |
| --- | --- |
| Tablet | Samsung Galaxy Tab E SM-T560NU |
| SoC | Qualcomm APQ8016, MSM8916 family |
| Memory and storage | 1.5 GB RAM, 16 GB eMMC |
| Display and input | 800 × 1280 LCD, Qualcomm MDSS, Zinitix ZT7554 touch, physical keys |
| Cameras | Front and rear sensors through the Qualcomm camera interface, hardware H.264 encoder |
| Radio and audio | Qualcomm WCNSS Wi-Fi and Bluetooth, built-in microphone and speaker through the Qualcomm 8x16 WCD codec |
| Power | Qualcomm PM8916 system PMIC, Silicon Mitus SM5703 charger and fuel gauge |

## Screenshots

![Control OS v0.5.3 on the tablet: Home, Terminal, Credential Vault, System Monitor, Camera, Library, video player, and Network & Internet](media/gallery.png)

These are framebuffer captures from v0.5.3 Stable running on the tablet. Network identifiers and the camera view are redacted, and the media files are demonstration content. See the [screenshot index](media/README.md) for all 18 screens.

## What runs today

| Area | Capability in v0.5.3 Stable |
| --- | --- |
| Native system | A device-specific Linux kernel starts a compact early root, which verifies and mounts a read-only Buildroot OS image. Android userspace has been removed. Control OS retains the board firmware and calibration data that Linux needs. |
| Terminal | A local BusyBox shell with ANSI emulation, scrollback, and an on-screen keyboard. Each session runs under an unprivileged account in private mount, process, and network namespaces, with no external network interface. |
| Credential Vault | Encrypted local storage for up to 24 SSH keys, server passwords, API tokens, and secure notes. It uses Argon2id and XChaCha20-Poly1305, with timed reveal and automatic locking. |
| Device security | Optional PIN or password lock with Argon2id verification, inactivity and screen-off locking, and increasing delays after failed attempts. |
| System Monitor | Nine live views for CPU, memory, storage, battery, thermal, processes, network, and system information, with charts of the last minute. |
| Camera | Front and rear preview, JPEG photos, and MP4 video with hardware-encoded H.264 and AAC audio from the onboard microphone. |
| Capture indicators | Status bar dots for camera and microphone activity, driven by the state of the kernel capture drivers. |
| Library | One place for photos, video, and audio, with search, sorting, thumbnails, an image viewer, and a player. Media is decoded in a restricted worker process. |
| Network & Internet | Per-network IPv4 and DNS settings, separate gateway, DNS, and internet checks, diagnostics, a short connection history, and automatic recovery. |
| Bluetooth | Pairing and file transfer, off by default. An incoming file requires a paired, trusted device and approval on the tablet. |
| Voice Recorder | 48 kHz mono 16-bit PCM WAV recording with a level meter, pause, and resume, and playback with seeking, volume, and mute. |
| Power | Native powered-off charging screen, shared battery telemetry, and a restart that returns to normal startup with a charger connected. |
| Storage and maintenance | A native file manager on one ext4 Internal Storage volume, time synchronization, and key-only SSH that listens on the USB connection only. |

## Architecture

```mermaid
flowchart TB
    B["Samsung bootloader"] --> P["BOOT or manually selected RECOVERY"]
    P --> K["Linux kernel, board device tree and compact early root"]
    K -->|"Powered-off charging"| C["Native charging view"]
    K -->|"Normal startup"| V{"Verify OS payload by SHA-256"}
    V -->|"Primary matches"| O["Read-only OS root"]
    V -->|"Primary missing or damaged"| F["Pinned fallback payload"]
    V -->|"Neither is valid"| R["USB rescue environment"]
    F --> O
    O --> S["BusyBox services and native supervisor"]
    S --> U["LVGL interface and applications"]
    S --> N["Network service and USB-only SSH"]
    U --> T["Sandboxed Terminal"]
    U --> M["Restricted media worker"]
    U --> A["Audio and camera workers"]
    U --> E["Credential Vault and device lock"]
```

The same production image is installed on **BOOT and RECOVERY**. BOOT handles normal startup and the Samsung powered-off charging entry. The operator selects RECOVERY with hardware keys to restore a failed main installation. Samsung Download mode is the lower-level recovery path. See the [architecture and deployment model](docs/architecture.md).

### Boot image and total storage

| Measurement | v0.5.2 | v0.5.3 |
| --- | ---: | ---: |
| Boot image | 13,428,752 bytes | 9,164,816 bytes |
| Free space in the physical BOOT partition | about 1.5% | about 32.8% |
| Separate OS payload on Internal Storage | none | 64 MiB |
| Pinned fallback payload | none | 64 MiB |

The boot image is about **31.75% smaller** because most of the operating system moved out of it. This makes room in the BOOT partition. It does not make the whole system smaller. With the payload and its fallback, v0.5.3 uses more storage in total than v0.5.2.

## Security model

- **Isolation.** Terminal sessions and media decoding run without privileges, separated from the vault, the device lock data, and the network.
- **Encryption.** The vault contents are encrypted with a key derived from the master password. The device lock uses a separate credential and never opens the vault.
- **Integrity.** The early root compares the OS payload with a digest embedded in the boot image. This detects corruption and changes to the payload alone.
- **Exposure.** SSH accepts keys only and listens on USB only.

The bootloader does not verify Control OS, so this is **not verified boot**. There is no full-disk encryption, hardware-backed key storage, or signed update. Someone with physical access to the storage or privileged access over USB is outside the protection of the device lock. The Terminal has no system-call filter or storage quota. Capture indicators are software indicators based on driver state, not a hardware light.

## Engineering highlights

- **A boot image with room to grow.** The complete system had outgrown the BOOT partition during v0.5.3 development. Splitting it into a compact boot image and a verified OS payload restored about a third of the partition as free space.
- **Restart with a charger attached.** The original reset path lost the restart reason, so the bootloader chose charging mode. A kernel change now passes the normal reason through a warm reset.
- **Cameras without the vendor service.** Control OS drives both sensors through the kernel interfaces and encodes video with the Qualcomm hardware encoder. Explicit reset timing and clean shutdown fixed a rear camera that sometimes failed to reopen.
- **Network state that means something.** An event-driven service replaced a polling loop. It reports gateway, DNS, and internet results separately and restores a stopped Wi-Fi client without input.
- **Main BOOT without Android.** Bundling the missing Wi-Fi support files and retaining read-only factory radio inputs removed the runtime dependency on Android SYSTEM. The reclaimed sectors extended Internal Storage.
- **A screen that really turns off.** A long test command line truncated the panel identifier appended by the bootloader. The shortened command line restored panel-specific backlight handling. A separate cold-boot fix resumes touch after the display handoff.
- **Speaker after a restart.** Earlier images checked for ALSA while the Qualcomm DSP remained offline. Background DSP startup now prepares the factory firmware and remote storage, then waits for the sound card before playback.
- **Reliable recording after pause.** Early capture could report audio that the DSP had yet to provide, inflating recording duration. Memory-mapped capture and a monotonic clock check aligned recorded frame counts with elapsed time.
- **Charging under load.** Testing identified the MacBook connection as a standard USB downstream port with a 500 mA input limit. Signed current showed the battery supplying part of the load when the tablet needed more power. Tests also observed hardware-managed termination and voltage-based recharge. Dedicated bypass, dedicated wall-charger behavior, and extended standby remain unverified.

More detail, including the earlier kernel and display bring-up, is in [engineering notes](docs/engineering-notes.md).

## Development timeline

| Release | Milestone |
| --- | --- |
| November 2026, v0.2–v0.3 | Custom kernel and touch on real hardware, followed by Wi-Fi configuration and reconnect |
| November 13, 2026, v0.4.0 | Recovery-based development, native UI, lock screen, rotation, file manager, and Bluetooth transfers |
| December 2, 2026, v0.5.0 Stable | Direct BOOT, working RECOVERY, Android-independent radio startup, off-mode charging, and expanded Internal Storage |
| December 3, 2026, v0.5.1 Stable | Animated startup, corrected charging states, charger-triggered display wake, automatic audio initialization, and shared battery telemetry |
| December 4, 2026, v0.5.2 Stable | Native microphone capture, Voice Recorder, shared persistent WAV storage, integrated playback, and verified production deployment to BOOT and RECOVERY |
| December 24, 2026, v0.5.3 Stable | Native System & Security Update with Terminal, Credential Vault, device lock, System Monitor, split boot, Camera, Library, and Network & Internet |

See the [public release history](CHANGELOG.md).

## Hardware validation

The v0.5.3 image was installed on RECOVERY and qualified there before BOOT was replaced. Both partitions matched the approved image on readback, and the primary and fallback payloads were verified from both boot paths. User files, settings, the vault file, and the device lock file kept their checksums through the BOOT deployment.

| Area | Evidence |
| --- | --- |
| Startup | Normal BOOT and RECOVERY both started v0.5.3. SSH was available 20 seconds after a restart with the charger connected |
| Power | Restart and power-off with and without the charger, the charging screen, and starting from it passed on USB power. The owner confirmed these checks on the tablet |
| Recording | A clip of 5 minutes 25 seconds decoded cleanly, with equal audio and video length |
| Media robustness | 270 decoder runs with valid, truncated, and damaged files caused no crash |
| Network | 58 automated checks passed in emulation. On the tablet, a stopped Wi-Fi client recovered in 7.75 seconds |
| Kernel | No critical kernel error in the final checks |

Some areas remain **unverified**: a Bluetooth file transfer from a real phone, manual IPv4 and custom DNS on a live network, a second Wi-Fi network, dedicated wall chargers, and long battery standby. Video playback uses software decoding. The [engineering notes](docs/engineering-notes.md#v053--native-system-and-security-update) give the details.

## Roadmap

v0.5.4 is planned to focus on secure server connectivity. Dedicated server management, Proxmox management, a unified dashboard, and signed OTA updates are planned for later releases. None of them is available today. See the [roadmap](docs/roadmap.md).

## Technology stack

C · Shell · Python · Linux 3.10 · GCC 4.9 and GNU BFD · Docker · Buildroot · musl · BusyBox · LVGL 9.3 · libsodium · libvterm · FFmpeg · ALSA/TinyALSA · wpa_supplicant · BlueZ · Dropbear · Heimdall

Built by [Kamran Baig](https://github.com/KamranBaig1122). Implementation source is private. Inquiries about interviews and collaboration are welcome.
