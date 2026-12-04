# Quartzle Control OS

**v0.5.2 Stable · December 4, 2026**

Quartzle Control OS is a native embedded Linux system for the Samsung Galaxy Tab E. The project repurposes consumer hardware as a dedicated control tablet for self-hosted infrastructure and uses that target to explore kernel bring-up, hardware integration, and dependable deployment. The current release provides a local tablet interface and maintenance tools. Server enrollment and remote control are future work.

The implementation source code remains private. This public showcase documents the architecture, engineering decisions, and hardware evidence.

## Target hardware

| Component | Configuration |
| --- | --- |
| Tablet | Samsung Galaxy Tab E SM-T560NU |
| SoC | Qualcomm APQ8016, MSM8916 family |
| Memory and storage | 1.5 GB RAM, 16 GB eMMC |
| Display and input | 800 × 1280 LCD, Qualcomm MDSS, Zinitix ZT7554 touch, physical keys |
| Radio and audio | Qualcomm WCNSS Wi-Fi and Bluetooth, built-in microphone and speaker through the Qualcomm 8x16 WCD codec |
| Power | Qualcomm PM8916 system PMIC, Silicon Mitus SM5703 charger and fuel gauge |

## Screenshots

![Earlier Quartzle framebuffer captures showing the lock screen, Home, Settings, connectivity, and Files](media/gallery.png)

These earlier framebuffer captures show the native UI layout. See the [screenshot index](media/README.md) for individual screens and details that changed in later releases.

## What runs today

- **Native system.** A device-specific Linux kernel and a Buildroot initramfs run directly on the tablet. Android userspace has been removed. Quartzle retains the board firmware and calibration data that Linux needs.
- **Boot and display.** A black Quartzle wordmark animation hands off to the native LVGL interface. Production startup records diagnostics in kernel logs. The interface supports page flipping, rotation, brightness, idle lock, PIN entry, and physical backlight blanking.
- **Charging and battery.** A native powered-off charging display starts before normal services and waits for reliable charger state. During normal use, connection and disconnection can wake a blank display briefly. Shared battery state drives the status bar, Settings, and charging views, with signed current, voltage, temperature, and health in battery details.
- **Audio.** The Qualcomm DSP initializes automatically after restart. The Home screen’s Voice Recorder tile opens a native app with a level meter and record, pause, resume, stop, and save controls. It saves 48 kHz mono 16-bit PCM WAV files to the persistent Voice Recordings folder. Voice Recorder and File Manager both open the native player, with seeking, volume, and mute. Settings retains the bundled speaker test.
- **Connectivity and storage.** Wi-Fi with saved networks, Bluetooth pairing and OBEX transfer, key-only USB SSH, NTP, and a native file manager. One ext4 Internal Storage volume uses USERDATA and the space reclaimed from the former Android SYSTEM partition.

## Architecture

```mermaid
flowchart TB
    B["Samsung bootloader"] --> P["BOOT or manually selected RECOVERY"]
    P --> K["Linux kernel and board device tree"]
    K --> I["Buildroot initramfs and early init"]
    I -->|"Powered-off charging"| C["Native charging view"]
    I -->|"Normal startup"| S["Boot animation and BusyBox services"]
    S --> U["Native supervisor and LVGL UI"]
    K -->|"Power supply state and events"| C
    K -->|"Display, input and power interfaces"| U
    S --> A["Background DSP startup and ALSA readiness"]
    S --> N["Wi-Fi and maintenance"]
    U -->|"Record or play"| W["Native TinyALSA audio worker"]
    W <-->|"Microphone capture and speaker playback"| A
    W <-->|"PCM WAV files"| F["Persistent Voice Recordings folder"]
```

The same production image was verified on **BOOT and RECOVERY**. BOOT handles normal startup and the Samsung powered-off charging entry. The operator selects RECOVERY with hardware keys to restore a failed main installation. Samsung Download mode is the lower-level recovery path. See the [architecture and deployment model](docs/architecture.md).

## Engineering highlights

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

See the [public release history](CHANGELOG.md).

## Hardware validation

The v0.5.2 production image is **13,428,752 bytes**, 10,240 bytes larger than v0.5.1 and 202,736 bytes below the smaller BOOT partition’s capacity. Structural and capacity checks passed. RECOVERY was written, read back, and boot-tested before BOOT. Both slots matched the production SHA-256 on readback. Automated checks covered audio startup, recording and playback, touchscreen input, Wi-Fi association, persistent storage, and USB charging. A clip recorded from RECOVERY played after a normal BOOT with the same checksum, and existing files retained their checksums.

On the release candidate, a 120.020-second recording took 121.49 seconds of elapsed time, including a one-second pause. The recorder worker used 628 KiB RSS and averaged about 5.4% of one CPU core during that run. The playback worker also used 628 KiB RSS in the short playback and seek test. The owner manually approved speech clarity, audio playback, and the recorder controls before the same audio implementation was promoted to Stable. See the [test details and remaining limits](docs/engineering-notes.md#v052--microphone-recording-and-playback).

## Roadmap

Next work focuses on extended standby and charger coverage, controlled failure tests for the Development recovery guard, and a maintainable recovery and update design. A/B root filesystems, automatic slot rollback, signed OTA, device enrollment, and secure server integration are pending. See the [roadmap](docs/roadmap.md).

## Technology stack

C · Shell · Python · Linux 3.10 · GCC 4.9 and GNU BFD · Docker · Buildroot · musl · BusyBox · LVGL 9.3 · ALSA/TinyALSA · wpa_supplicant · BlueZ · Dropbear · Heimdall

Built by [Kamran Baig](https://github.com/KamranBaig1122). Implementation source is private. Inquiries about interviews and collaboration are welcome.
