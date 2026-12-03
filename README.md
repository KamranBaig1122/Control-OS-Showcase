# Quartzle Control OS

**v0.5.1 Stable · December 3, 2026**

Quartzle Control OS is a native embedded Linux system for the Samsung Galaxy Tab E. The project repurposes consumer hardware as a dedicated control tablet for self-hosted infrastructure and uses that target to explore kernel bring-up, hardware integration, and dependable deployment. The current release provides a local tablet interface and maintenance tools. Server enrollment and remote control are future work.

The implementation source code remains private. This public showcase documents the architecture, engineering decisions, and hardware evidence.

## Target hardware

| Component | Configuration |
| --- | --- |
| Tablet | Samsung Galaxy Tab E SM-T560NU |
| SoC | Qualcomm APQ8016, MSM8916 family |
| Memory and storage | 1.5 GB RAM, 16 GB eMMC |
| Display and input | 800 × 1280 LCD, Qualcomm MDSS, Zinitix ZT7554 touch, physical keys |
| Radio and audio | Qualcomm WCNSS Wi-Fi and Bluetooth, onboard speaker via the 8x16 WCD audio path |
| Power | Qualcomm PM8916 system PMIC, Silicon Mitus SM5703 charger and fuel gauge |

## Screenshots

![Earlier Quartzle framebuffer captures showing the lock screen, Home, Settings, connectivity, and Files](media/gallery.png)

These earlier framebuffer captures show the native UI layout. See the [screenshot index](media/README.md) for individual screens and details that changed in later releases.

## What runs today

- **Native system.** A device-specific Linux kernel and a Buildroot initramfs run directly on the tablet. Android userspace has been removed. Quartzle retains the board firmware and calibration data that Linux needs.
- **Boot and display.** A black Quartzle wordmark animation hands off to the native LVGL interface. Production startup records diagnostics in kernel logs. The interface supports page flipping, rotation, brightness, idle lock, PIN entry, and physical backlight blanking.
- **Charging and battery.** A native powered-off charging display starts before normal services and waits for reliable charger state. During normal use, connection and disconnection can wake a blank display briefly. Shared battery state drives the status bar, Settings, and charging views, with signed current, voltage, temperature, and health in battery details.
- **Audio.** The Qualcomm DSP initializes automatically after restart. ALSA exposes the onboard playback route. Settings includes a bundled speaker test, volume, and mute.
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
    S --> A["Audio DSP, ALSA, Wi-Fi and maintenance"]
```

The same production image was verified on **BOOT and RECOVERY**. BOOT handles normal startup and the Samsung powered-off charging entry. The operator selects RECOVERY with hardware keys to restore a failed main installation. Samsung Download mode is the lower-level recovery path. See the [architecture and deployment model](docs/architecture.md).

## Engineering highlights

- **Main BOOT without Android.** Bundling the missing Wi-Fi support files and retaining read-only factory radio inputs removed the runtime dependency on Android SYSTEM. The reclaimed sectors extended Internal Storage.
- **A screen that really turns off.** A long test command line truncated the panel identifier appended by the bootloader. The shortened command line restored panel-specific backlight handling. A separate cold-boot fix resumes touch after the display handoff.
- **Speaker after a restart.** Earlier images checked for ALSA while the Qualcomm DSP remained offline. Background DSP startup now prepares the factory firmware and remote storage, then waits for the sound card before playback.
- **Charging under load.** Testing identified the MacBook connection as a standard USB downstream port with a 500 mA input limit. Signed current showed the battery supplying part of the load when the tablet needed more power. Tests also observed hardware-managed termination and voltage-based recharge. Dedicated bypass, dedicated wall-charger behavior, and extended standby remain unverified.

More detail, including the earlier kernel and display bring-up, is in [engineering notes](docs/engineering-notes.md).

## Development timeline

| Release | Milestone |
| --- | --- |
| November 2026, v0.2–v0.3 | Custom kernel and touch on real hardware, followed by Wi-Fi configuration and reconnect |
| November 13, 2026, v0.4.0 | Recovery-based development, native UI, lock screen, rotation, file manager, and Bluetooth transfers |
| December 2, 2026, v0.5.0 Stable | Direct BOOT, working RECOVERY, Android-independent radio startup, off-mode charging, and expanded Internal Storage |
| December 3, 2026, v0.5.1 Stable | Animated startup, corrected charging states, charger-triggered display wake, automatic audio initialization, and shared battery telemetry |

See the [public release history](CHANGELOG.md).

## Hardware validation

The v0.5.1 production image passed structural and capacity checks. RECOVERY was written and verified before BOOT. Both slots matched the expected SHA-256 on readback, booted successfully, and reached the native interface. Checks covered touchscreen initialization, Wi-Fi association, battery telemetry, and speaker playback, gain, and mute. A normal restart selected BOOT and reached the Wi-Fi gateway. Injected Power events verified panel and backlight blanking and wake. The onboard speaker was also heard during manual restart testing of the audio candidate.

## Roadmap

Next work focuses on extended standby and charger coverage, controlled failure tests for the Development recovery guard, and a maintainable recovery and update design. A/B root filesystems, automatic slot rollback, signed OTA, device enrollment, and secure server integration are pending. See the [roadmap](docs/roadmap.md).

## Technology stack

C · Shell · Python · Linux 3.10 · GCC 4.9 and GNU BFD · Docker · Buildroot · musl · BusyBox · LVGL 9.3 · ALSA/TinyALSA · wpa_supplicant · BlueZ · Dropbear · Heimdall

Built by [Kamran Baig](https://github.com/KamranBaig1122). Implementation source is private. Inquiries about interviews and collaboration are welcome.
