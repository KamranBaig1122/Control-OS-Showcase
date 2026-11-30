# Architecture

## Design principles

- **No Android framework** in the final system
- **No browser or general-purpose desktop**: the device does one job
- **No third-party cloud dependency**: it talks only to self-hosted services
- **Minimal attack surface**: few services and key-only remote access
- **Signed and recoverable updates**: a bad update must never brick the device
- **Verified hardware drivers**: every driver is tested on the real device

## Target hardware

| | |
|---|---|
| Device | Samsung Galaxy Tab E (SM-T560NU) |
| SoC | Qualcomm APQ8016 (MSM8916 family) |
| RAM / storage | 1.5 GB / 16 GB eMMC |
| Display | 800 × 1280, MDSS framebuffer |
| Touch | Zinitix zt7554 |
| Radio | Qualcomm WCNSS (Pronto) Wi-Fi + Bluetooth |

## Layers

### 1. Kernel
- Linux 3.10, built in a pinned Docker toolchain (GCC 4.9 + GNU ld) so the build is reproducible and independent of the host OS.
- A small patch set on top: touch IRQ balancing across suspend, touch-key LEDs, and the Bluetooth BR/EDR encryption key size.
- The image is packed with custom boot-image tooling. A separate inspector checks the header, sizes and offsets before anything is flashed.

### 2. Initramfs and `/init`
- Buildroot userspace with musl and BusyBox, compressed with LZMA to fit the 15 MB partition.
- `/init` never exits. It mounts the filesystems, starts the services, and paints a full-screen colour at each stage, so a failed boot can be diagnosed by looking at the screen.

### 3. Services (`init.d`)
| Service | Job |
|---|---|
| settings | Restores the time from an RTC offset and loads persisted settings |
| storage | Mounts the cache and data partitions |
| hw | Sets the CPU governor, brightness and power tuning |
| wifi | Loads WCNSS firmware, sets the MAC, runs wpa_supplicant and DHCP |
| bluetooth | Starts BlueZ for pairing and OBEX file transfer |
| usbnet | Starts the USB Ethernet gadget for wired admin |
| ntp | Starts BusyBox ntpd, triggered by DHCP events |
| sshd | Starts key-only SSH |

Shared state lives on the cache partition. A common helper uses `flock` so the UI and the services never write the same file at the same time.

### 4. Supervisor
A native C process that starts the UI and restarts it with growing delays if it crashes. `init` in turn respawns the supervisor.

### 5. User interface
- Written in C on **LVGL 9.3**, drawing straight to the framebuffer. There is no display server.
- Renders into a RAM buffer and flips pages with `FBIOPAN_DISPLAY`, so there is no tearing.
- Screens: status bar (clock, Wi-Fi, battery), home tile grid, settings, Wi-Fi picker and password entry, Bluetooth, file manager, and a lock screen with PIN.
- Supports rotation, idle lock, the power button and brightness control.

## Boot flow

```mermaid
sequenceDiagram
    participant BL as Bootloader
    participant K as Kernel
    participant I as /init
    participant S as Services
    participant SV as Supervisor
    participant UI as UI

    BL->>K: load boot image (kernel + initramfs)
    K->>I: start /init
    I->>I: paint stage marker
    I->>S: run init.d (settings, storage, hw, Wi-Fi, BT, NTP, SSH)
    I->>SV: start supervisor
    SV->>UI: launch UI
    Note over UI: ~5 s from power-on
    UI-->>SV: crash?
    SV->>UI: restart with back-off
```

## Install and recovery model

During development, Control OS runs from the **recovery** partition and the stock system stays on **boot**. Every flash is verified with a SHA-256 readback, and the bootloader's download mode is always available as a last resort. Low-level firmware partitions (bootloader, modem, calibration) are never touched.
