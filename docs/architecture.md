# Architecture

Quartzle Control OS v0.5.1 Stable runs on the Samsung Galaxy Tab E SM-T560NU. This document describes its shipped architecture and the boundaries of its recovery and power handling.

## Hardware and system layers

| Layer | Implementation |
| --- | --- |
| Board | Qualcomm APQ8016 (MSM8916 family), 1.5 GB RAM, 16 GB eMMC |
| Display and input | 800 × 1280 NT51017 LCD through Qualcomm MDSS, Zinitix ZT7554 touchscreen, hardware keys and accelerometer |
| Radio | Qualcomm WCNSS and Pronto for Wi-Fi and Bluetooth |
| Audio and power | Qualcomm PM8916 system PMIC and 8x16 WCD audio path, Silicon Mitus SM5703 charger and fuel gauge |
| Kernel | Device-specific Linux 3.10.108, built with pinned GCC 4.9 and GNU BFD in Docker |
| Userspace | LZMA-compressed Buildroot initramfs, musl, BusyBox, native C supervisor and C/LVGL 9.3 interface |

The device-specific kernel retains Samsung and Qualcomm drivers, with changes for touch IRQ balancing, key lights, Bluetooth, and normal crash reset. Quartzle uses Linux interfaces directly. Android userspace is absent. Radio and audio bring-up continue to use required board firmware and calibration data.

```mermaid
flowchart TB
    subgraph HW["Samsung Galaxy Tab E"]
        D["MDSS LCD and backlight"]
        E["Touchscreen, keys and accelerometer"]
        W["WCNSS radio"]
        A["Qualcomm audio DSP and 8x16 WCD"]
        P["PM8916 and SM5703"]
    end
    K["Linux kernel and board device tree"]
    D --> K
    E --> K
    W --> K
    A --> K
    P --> K
    subgraph Userspace["Buildroot, musl and BusyBox"]
        I["Early init and boot mode selection"]
        B["Native boot animation"]
        S["BusyBox init and services"]
        V["Native C supervisor"]
        U["Native LVGL interface"]
        T["Shared battery and charger state"]
        C["Powered-off charger view"]
        R["Background radio and audio bring-up"]
        M["Storage, USB Ethernet, SSH and time"]
    end
    K --> I
    I -->|"Normal startup"| B
    I -->|"Normal startup"| S
    I -->|"Charger mode"| C
    S --> V --> U
    S --> R
    S --> M
    B -->|"Display handoff"| U
    K -->|"Power supply state and events"| T
    T --> U
    T --> C
    U -->|"Framebuffer and evdev"| K
```

## Initialization and boot sequence

The Samsung bootloader picks BOOT for normal startup and powered-off charging. The recovery key combination selects RECOVERY. Either partition can load the same Stable payload, consisting of the kernel, Qualcomm device-tree table, and the compressed initramfs.

Early init mounts the kernel interfaces and uses BusyBox mdev to populate device nodes. In normal mode it starts the animated Quartzle wordmark on a black framebuffer and hands normal service startup to BusyBox init. The supervisor launches the main interface. The first ready UI frame takes over the display from the animation, so the animation does not enforce a minimum boot delay. Stage diagnostics go to the kernel ring buffer. The Samsung splash can appear before Quartzle gains display control.

```mermaid
sequenceDiagram
    participant BL as Samsung bootloader
    participant K as Linux kernel
    participant I as Early init
    participant S as BusyBox services
    participant V as UI supervisor
    participant D as Native display
    BL->>K: Load selected BOOT or RECOVERY image
    K->>I: Start initramfs and pass boot mode
    I->>I: Mount kernel interfaces and populate device nodes
    alt Powered-off charging requested
        I->>D: Show charging view and sample battery state
        Note over I,D: Normal storage, radio and audio services stay stopped
    else Normal startup or manual RECOVERY boot
        I->>D: Start the Quartzle splash
        I->>S: Hand over normal startup
        S->>S: Initialize hardware, storage and maintenance services
        S->>S: Start Wi-Fi and audio bring-up in background
        S->>V: Start the native supervisor
        V->>D: Launch LVGL interface and take over at first frame
    end
```

## System services

| Service area | Role |
| --- | --- |
| Supervisor | Starts the UI and retries with backoff after an application failure. BusyBox init respawns the supervisor. |
| Settings, storage, and time | Preserve settings and remembered networks, assemble the ext4 Internal Storage volume, and restore clock offset before optional NTP synchronization. Internal Storage spans USERDATA and reclaimed SYSTEM space. |
| Radio | Wi-Fi uses bundled support files and retained read-only board firmware and calibration, with wpa_supplicant and DHCP. BlueZ handles Bluetooth and OBEX. |
| Maintenance | USB Ethernet and key-only Dropbear SSH support local diagnostics and verified installation. |
| Hardware | Sets the CPU governor, initializes input and display devices, and records hardware inventory. |

Stable and Development keep separate settings and file paths. The packaged initramfs is the root filesystem for each bootable image.

## Display, input, and audio

The native UI renders into RAM and uses framebuffer page flipping. It reads touch and keys through evdev, supports rotation and PIN lock, and blanks the physical backlight when the display sleeps. A cold-boot check resumes touch when the Samsung display handoff leaves it disabled. The boot image reserves room for the complete panel identifier appended by Samsung.

A background audio service exposes the signed factory DSP firmware to the vendor loader and starts a native remote-storage service. Factory storage is opened read-only, with writes held in volatile memory. After the DSP and codec bind, the ALSA card becomes available. TinyALSA uses the board’s MI2S speaker route and buffered PCM playback. The bundled sample is accessible from Sound settings, with speaker volume and mute controls.

## Charger and battery state

The shared power reader combines physical USB and AC presence with the battery driver’s charge status and phase. A connected cable can remain visible when charging has paused or completed. Settings also reports signed current in milliamps, voltage, capacity, temperature, and health. Linux power-supply events trigger a resample and confirmed attach or detach edges drive the temporary charger preview. An untouched preview returns the display to its previous off state.

Powered-off charging runs directly from the initramfs. The screen stays neutral while charger detection settles, and Power or Home can bring it back after blanking. A sufficiently long Power press can start normal operation. The vendor charger and safety logic retain control of charge termination, voltage-based recharge, and thermal and electrical safeguards. [Engineering notes](engineering-notes.md) describe the measured USB limits and power behavior.

## Deployment and recovery

BOOT and RECOVERY both contain the verified v0.5.1 Stable image. The release process checks the boot-image layout, device-tree payload, command-line budget, and partition capacities. RECOVERY is written, read back, and boot-tested before BOOT is replaced. Both image prefixes are checked against the expected SHA-256.

If BOOT fails, the operator can start RECOVERY physically and restore the affected partition from a verified copy. Samsung Download mode and Heimdall are available when neither image boots. The supervisor provides application restart, and the boot image configures a normal restart on kernel panic. Automatic slot selection, a dedicated minimal rescue image, and fully qualified recovery from hard lockups remain future work.
