<div align="center">

# Control OS

**A custom embedded Linux operating system built from the kernel up for a dedicated control tablet. No Android framework involved.**

![Status](https://img.shields.io/badge/status-release%200.4.0%20on%20hardware-2EA043?style=flat-square)
![Kernel](https://img.shields.io/badge/kernel-Linux%203.10%20(patched)-FCC624?style=flat-square&logo=linux&logoColor=black)
![Userspace](https://img.shields.io/badge/userspace-Buildroot%20·%20musl%20·%20BusyBox-1F6FEB?style=flat-square)
![UI](https://img.shields.io/badge/UI-LVGL%209.3-8957E5?style=flat-square)
![Source](https://img.shields.io/badge/source-private-6E7681?style=flat-square)

</div>

> This repository is a **project showcase**. The source code is private. Here you will find the architecture, the engineering decisions, the problems solved on real hardware, and the roadmap.

---

## Overview

Control OS turns a consumer Android tablet (**Samsung Galaxy Tab E, SM-T560NU**) into a single-purpose appliance for managing self-hosted infrastructure. I replaced the Android stack with a small, auditable system:

- my own **kernel build** with hardware patches,
- a **Buildroot** userspace (musl + BusyBox),
- a custom **init and process supervisor**,
- a native **LVGL user interface** that draws straight to the framebuffer.

It boots to a usable UI in about **5 seconds** and runs entirely from the device's recovery partition, which keeps the stock system available as a safety net during development.

## Screenshots

<p align="center">
  <img src="media/gallery.png" alt="Control OS screens: lock screen, home, settings, display settings, Wi-Fi, Bluetooth and files" width="100%"/>
</p>

<p align="center"><sub>Captured directly from the device framebuffer at the panel's native 800 × 1280. Network names and addresses are blurred.</sub></p>

<details>
<summary><b>Full-size screens</b></summary>
<br/>

| Lock screen | Home | Settings |
|:---:|:---:|:---:|
| <img src="media/screenshots/01-lock.png" width="260"/> | <img src="media/screenshots/02-home.png" width="260"/> | <img src="media/screenshots/03-settings.png" width="260"/> |
| **Display settings** | **Wi-Fi** | **Bluetooth** |
| <img src="media/screenshots/04-settings-display.png" width="260"/> | <img src="media/screenshots/05-wifi.png" width="260"/> | <img src="media/screenshots/06-bluetooth.png" width="260"/> |
| **Files** | | |
| <img src="media/screenshots/07-files.png" width="260"/> | | |

</details>

## Highlights

| Area | What's built |
|---|---|
| **Kernel** | Linux 3.10 for the Qualcomm MSM8916/APQ8016, built with a pinned GCC 4.9 toolchain in Docker, with custom patches for touch IRQ handling, touch-key LEDs and Bluetooth encryption |
| **Boot** | Custom boot-image tooling (pack and inspect), an LZMA initramfs, and an `/init` that never exits and paints coloured stage markers for debugging on a device with no serial console |
| **Supervisor** | A native C supervisor that launches and restarts the UI with exponential back-off |
| **UI** | LVGL 9.3 on the raw framebuffer with page flipping (no tearing), rotation, a status bar, a home tile grid, settings, a lock screen with PIN, and a file manager |
| **Connectivity** | Wi-Fi (Qualcomm WCNSS/Pronto + wpa_supplicant) with multiple saved networks and auto-reconnect, Bluetooth pairing/OBEX, and a USB Ethernet gadget for wired admin |
| **System services** | NTP time sync, RTC offset restore, persisted settings with file locking, key-only SSH, and power and CPU-governor tuning for heat and battery |
| **Releases** | Versioned release manifests tied to the exact tested images, and every flash verified by SHA-256 readback |

## Architecture

```mermaid
flowchart TB
    subgraph HW["Hardware · Samsung SM-T560NU (APQ8016, 1.5 GB RAM)"]
        FB[MDSS framebuffer]
        TS[zt7554 touch]
        WL[WCNSS Wi-Fi / BT]
        USB[USB gadget]
    end

    subgraph K["Linux 3.10 kernel (custom build + patches)"]
        DRV[Display · Input · Wi-Fi · BT · USB ECM drivers]
    end

    subgraph U["Buildroot userspace (musl · BusyBox)"]
        INIT["/init (stage markers, never exits)"]
        SV[Supervisor]
        SVC["init.d services<br/>Wi-Fi · BT · NTP · SSH · storage · USB net"]
        UI["Control OS UI (C + LVGL 9.3)"]
    end

    HW --> K --> INIT
    INIT --> SVC
    INIT --> SV --> UI
    UI -->|settings / Wi-Fi / BT helpers| SVC
```

More detail in [docs/architecture.md](docs/architecture.md).

## Engineering challenges

Bringing up a custom OS on a locked-down consumer device meant solving problems with almost no debugging tools: no serial console, no ramoops, and no display console. A few of them:

- **Debugging blind:** `/init` paints full-screen colour markers at each boot stage, so a failed boot shows exactly where it stopped.
- **Kernel hang at boot:** traced to the gold linker. Switching to GNU ld in a reproducible Docker toolchain fixed it.
- **Wi-Fi EAPOL frames dropped:** the firmware kept a default MAC. The fix was writing the MAC to the WCNSS driver *before* the radio starts.
- **Display corruption and tearing:** the panel is RGBA with a non-standard byte order. The UI renders to a RAM buffer and pans the framebuffer with page flipping.
- **Touch dying after suspend:** an unbalanced IRQ in the touch driver, fixed with a kernel patch.
- **Overheating:** the kernel's default `performance` governor was replaced with `interactive` at boot.

The full list is in [docs/engineering-notes.md](docs/engineering-notes.md).

## Development timeline

| Milestone | Result |
|---|---|
| Architecture and framebuffer probe | Native code drawing on the tablet's display |
| Own kernel boots | Custom kernel + initramfs boot on hardware |
| Touch fixed | Kernel patch for the touch controller |
| Wi-Fi | Network picker, multiple saved networks, auto-reconnect |
| UI moves to LVGL | Anti-aliased fonts, widgets, no flicker |
| Status bar, clock, NTP | Time sync and battery state on every screen |
| Settings, lock screen, power | PIN lock, idle lock, brightness, power button |
| Bluetooth, file manager, rotation | Release **0.4.0**, running on hardware today |

## Roadmap

The next phase removes Android from the device entirely without making it fragile. See [docs/roadmap.md](docs/roadmap.md).

- [x] Custom kernel, init, supervisor and UI on real hardware
- [x] Wi-Fi, Bluetooth, SSH, NTP, settings, lock screen
- [ ] A/B squashfs root filesystem with a tiny loader initramfs
- [ ] Kernel panic reboot, hardware watchdog and boot counter with slot fallback
- [ ] Standalone rescue system on the recovery partition
- [ ] Signed OTA updates
- [ ] Secure server connection (device enrolment, TLS/WireGuard, remote status and commands)

## Tech stack

`C` · `Shell` · `Python` · `Linux kernel` · `Buildroot` · `BusyBox` · `musl` · `LVGL` · `wpa_supplicant` · `BlueZ` · `Docker` · `Heimdall`

---

<div align="center">
<sub>Built by <a href="https://github.com/KamranBaig1122">Kamran Baig</a>. Source available on request for interviews and collaborations.</sub>
</div>
