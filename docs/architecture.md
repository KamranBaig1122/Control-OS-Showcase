# Architecture

Quartzle Control OS v0.5.2 Stable runs on the Samsung Galaxy Tab E SM-T560NU. This document describes its native system, audio path, and recovery and power handling.

## Hardware and system layers

| Layer | Implementation |
| --- | --- |
| Board | Qualcomm APQ8016 (MSM8916 family), 1.5 GB RAM, 16 GB eMMC |
| Display and input | 800 × 1280 NT51017 LCD through Qualcomm MDSS, Zinitix ZT7554 touchscreen, hardware keys and accelerometer |
| Radio | Qualcomm WCNSS and Pronto for Wi-Fi and Bluetooth |
| Audio and power | Qualcomm PM8916 system PMIC, 8x16 WCD codec and audio DSP for onboard microphone and speaker, Silicon Mitus SM5703 charger and fuel gauge |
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
        R["Background Wi-Fi and Bluetooth"]
        AInit["Background DSP and ALSA readiness"]
        Voice["Voice Recorder and WAV player"]
        PCM["Native TinyALSA audio worker"]
        WAV["Voice Recordings on persistent ext4"]
        M["Storage, USB Ethernet, SSH and time"]
    end
    K --> I
    I -->|"Normal startup"| B
    I -->|"Normal startup"| S
    I -->|"Charger mode"| C
    S --> V --> U
    S --> R
    S --> AInit
    S --> M
    B -->|"Display handoff"| U
    K -->|"Power supply state and events"| T
    T --> U
    T --> C
    U -->|"Framebuffer and evdev"| K
    AInit -->|"Prepare onboard audio"| K
    U --> Voice
    Voice <-->|"Commands and status"| PCM
    PCM <-->|"ALSA capture and playback"| K
    PCM <-->|"Read and save WAV"| WAV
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
    participant A as Background audio service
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
        S->>S: Start Wi-Fi in background
        S-)A: Start signed factory DSP firmware and wait for ALSA
        S->>V: Start the native supervisor
        V->>D: Launch LVGL interface and take over at first frame
        A->>A: Verify capture PCM and speaker readiness
        Note over A: The microphone stays off until the user starts recording
    end
```

## System services

| Service area | Role |
| --- | --- |
| Supervisor | Starts the UI and retries with backoff after an application failure. BusyBox init respawns the supervisor. |
| Settings, storage, and time | Preserve settings and remembered networks, assemble the ext4 Internal Storage volume, and restore clock offset before optional NTP synchronization. Internal Storage spans USERDATA and reclaimed SYSTEM space. |
| Radio | Wi-Fi uses bundled support files and retained read-only board firmware and calibration, with wpa_supplicant and DHCP. BlueZ handles Bluetooth and OBEX. |
| Audio | Starts the factory DSP and checks both onboard ALSA directions. An on-demand worker handles recording and playback while sharing access with the speaker test. |
| Maintenance | USB Ethernet and key-only Dropbear SSH support local diagnostics and verified installation. |
| Hardware | Sets the CPU governor, initializes input and display devices, and records hardware inventory. |

Stable and Development keep separate settings and general file paths. The persistent Voice Recordings directory is shared between roles. The packaged initramfs is the root filesystem for each bootable image.

## Display, input, and audio

The native UI renders into RAM and uses framebuffer page flipping. It reads touch and keys through evdev, supports rotation and PIN lock, and blanks the physical backlight when the display sleeps. A cold-boot check resumes touch when the Samsung display handoff leaves it disabled. The boot image reserves room for the complete panel identifier appended by Samsung.

### Onboard microphone and playback

A background audio service exposes the signed factory DSP firmware to the vendor loader and starts a native remote-storage service. Factory storage is opened read-only, with writes held in volatile memory. After the DSP and codec bind, ALSA exposes microphone capture and speaker playback. The analog handset microphone is biased by the Qualcomm 8x16 WCD codec. Its ADC output reaches the DSP over the tertiary MI2S transmit route and is exposed as an ALSA PCM capture endpoint. The speaker uses the board’s MI2S playback route.

The LVGL interface sends commands to a small native worker over a local socket. The worker uses TinyALSA and buffered memory-mapped PCM for capture and output, so audio work stays outside the UI thread. The microphone input powers down on pause or stop. A shared lock coordinates recording, playback, and the bundled speaker test. Completion or navigation away from playback releases the speaker path.

Recordings use 48 kHz mono 16-bit PCM WAV. Stop finalizes the draft. Save publishes it to Voice Recordings on ext4. Voice Recorder and File Manager open the same files with the native player. Recordings survive normal BOOT and RECOVERY. A sudden loss of power can leave a hidden partial draft.

## Charger and battery state

The shared power reader combines physical USB and AC presence with the battery driver’s charge status and phase. A connected cable can remain visible when charging has paused or completed. Settings also reports signed current in milliamps, voltage, capacity, temperature, and health. Linux power-supply events trigger a resample and confirmed attach or detach edges drive the temporary charger preview. An untouched preview returns the display to its previous off state.

Powered-off charging runs directly from the initramfs. The screen stays neutral while charger detection settles, and Power or Home can bring it back after blanking. A sufficiently long Power press can start normal operation. The vendor charger and safety logic retain control of charge termination, voltage-based recharge, and thermal and electrical safeguards. [Engineering notes](engineering-notes.md) describe the measured USB limits and power behavior.

## Deployment and recovery

BOOT and RECOVERY both contain the verified v0.5.2 Stable image. The 13,428,752-byte image fits BOOT at 13,631,488 bytes and RECOVERY at 15,728,640 bytes. The release process checks the boot-image layout, device-tree payload, command-line budget, and partition capacities. RECOVERY is written, read back, and boot-tested before BOOT is replaced. Both image prefixes are checked against the expected SHA-256.

If BOOT fails, the operator can start RECOVERY physically and restore the affected partition from a verified copy. Samsung Download mode and Heimdall are available when neither image boots. The supervisor provides application restart, and the boot image configures a normal restart on kernel panic. Automatic slot selection, a dedicated minimal rescue image, and fully qualified recovery from hard lockups remain future work.
