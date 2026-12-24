# Architecture

Control OS v0.5.3 Stable runs on the Samsung Galaxy Tab E SM-T560NU. This document describes its boot and storage layout, native system, application isolation, audio and camera paths, and recovery and power handling.

## Hardware and system layers

| Layer | Implementation |
| --- | --- |
| Board | Qualcomm APQ8016 (MSM8916 family), 1.5 GB RAM, 16 GB eMMC |
| Display and input | 800 × 1280 NT51017 LCD through Qualcomm MDSS, Zinitix ZT7554 touchscreen, hardware keys and accelerometer |
| Camera | Front and rear sensors through the Qualcomm camera interface and VFE, Venus H.264 encoder |
| Radio | Qualcomm WCNSS and Pronto for Wi-Fi and Bluetooth |
| Audio and power | Qualcomm PM8916 system PMIC, 8x16 WCD codec and audio DSP for onboard microphone and speaker, Silicon Mitus SM5703 charger and fuel gauge |
| Kernel | Device-specific Linux 3.10.108, built with pinned GCC 4.9 and GNU BFD in Docker |
| Early root | Compact LZMA initramfs with payload verification, charging view, and USB rescue |
| Userspace | Read-only ext4 Buildroot payload, musl, BusyBox, native C supervisor and C/LVGL 9.3 interface |

The device-specific kernel retains Samsung and Qualcomm drivers, with changes for touch IRQ balancing, key lights, Bluetooth, orderly restart, rear camera startup, capture state reporting, and normal crash reset. Control OS uses Linux interfaces directly. Android userspace is absent. Radio and audio bring-up continue to use required board firmware and calibration data.

```mermaid
flowchart TB
    subgraph HW["Samsung Galaxy Tab E"]
        D["MDSS LCD and backlight"]
        E["Touchscreen, keys and accelerometer"]
        W["WCNSS radio"]
        Cam["Front and rear cameras, VFE and Venus"]
        A["Qualcomm audio DSP and 8x16 WCD"]
        P["PM8916 and SM5703"]
    end
    K["Linux kernel and board device tree"]
    D --> K
    E --> K
    W --> K
    Cam --> K
    A --> K
    P --> K
    subgraph Userspace["Buildroot, musl and BusyBox"]
        I["Early root, boot mode selection and payload verification"]
        OS["Verified read-only OS payload"]
        B["Native boot animation"]
        S["BusyBox init and services"]
        V["Native C supervisor"]
        U["Native LVGL interface"]
        T["Shared battery and charger state"]
        C["Powered-off charger view"]
        R["Network service, Wi-Fi and Bluetooth"]
        Term["Terminal in private namespaces"]
        Lib["Library and restricted media worker"]
        CamW["Camera worker"]
        Vault["Credential Vault and device lock"]
        Mon["System Monitor"]
        AInit["Background DSP and ALSA readiness"]
        Voice["Voice Recorder and WAV player"]
        PCM["Native TinyALSA audio worker"]
        WAV["Voice Recordings on persistent ext4"]
        M["Storage, USB Ethernet, SSH and time"]
    end
    K --> I
    I -->|"Normal startup"| OS
    OS --> B
    OS --> S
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
    U --> Term
    U --> Lib
    U --> CamW
    U --> Vault
    U --> Mon
    CamW <-->|"Frames and encoding"| K
    Lib -->|"PCM"| PCM
    Voice <-->|"Commands and status"| PCM
    PCM <-->|"ALSA capture and playback"| K
    PCM <-->|"Read and save WAV"| WAV
```

## Initialization and boot sequence

The Samsung bootloader picks BOOT for normal startup and powered-off charging. The recovery key combination selects RECOVERY. Both partitions hold the same Stable boot image, consisting of the kernel, the Qualcomm device-tree table, and a compact early root.

### Split boot and OS storage

The complete system no longer fits comfortably in a 13 MiB BOOT partition. Since v0.5.3, the boot image contains only what is needed to start, verify, and rescue the tablet. The operating system is a separate ext4 payload on Internal Storage.

```mermaid
flowchart TD
    A["Boot image: kernel, device tree and early root"] --> B{"Charger mode"}
    B -->|"Yes"| C["Charging view, no storage access"]
    B -->|"No"| D["Mount Internal Storage"]
    D --> E{"Primary payload matches embedded SHA-256"}
    E -->|"Yes"| G["Mount read-only and switch root"]
    E -->|"No"| F{"Fallback payload matches"}
    F -->|"Yes"| G
    F -->|"No"| R["USB rescue with key-only SSH"]
    G --> H["Services and native interface"]
```

| Component | Size | Location |
| --- | ---: | --- |
| Boot image | 9,164,816 bytes | BOOT and RECOVERY, one copy each |
| Primary OS payload | 64 MiB | Internal Storage |
| Pinned fallback payload | 64 MiB | Internal Storage |
| BOOT partition | 13,631,488 bytes | About 32.8% free |

The v0.5.2 boot image was 13,428,752 bytes and contained the whole system. The new boot image is about 31.75% smaller, while the total storage used by the OS is larger. System growth now goes into the payload instead of the BOOT partition.

The digest check detects a damaged payload, or one changed without also changing the boot image. It is not a signature chain and does not start in the bootloader, so it does not provide verified boot. The fallback is a second OS payload. It is not an A/B partition scheme, and the system does not switch to it because an application is unhealthy.

Early init mounts the kernel interfaces and uses BusyBox mdev to populate device nodes. In normal mode it verifies and mounts the OS payload. The payload starts the animated wordmark on a black framebuffer and BusyBox init starts the services. The supervisor launches the main interface. The first ready UI frame takes over the display from the animation, so the animation does not enforce a minimum boot delay. Stage diagnostics go to the kernel ring buffer. The Samsung splash can appear before Control OS gains display control.

```mermaid
sequenceDiagram
    participant BL as Samsung bootloader
    participant K as Linux kernel
    participant I as Early root
    participant S as BusyBox services
    participant V as UI supervisor
    participant D as Native display
    participant A as Background audio service
    BL->>K: Load selected BOOT or RECOVERY image
    K->>I: Start early root and pass boot mode
    I->>I: Mount kernel interfaces and populate device nodes
    alt Powered-off charging requested
        I->>D: Show charging view and sample battery state
        Note over I,D: Normal storage, radio and audio services stay stopped
    else Normal startup or manual RECOVERY boot
        I->>I: Verify the OS payload and mount it read-only
        I->>S: Switch to the OS root
        S->>D: Start the splash screen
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
| Network | An event-driven service manages Wi-Fi association, addressing, DNS, recovery, and connection checks on top of wpa_supplicant and DHCP. Wi-Fi uses retained read-only board firmware and calibration. |
| Bluetooth | BlueZ handles pairing and Object Push. Bluetooth is off by default, and each incoming file needs a paired, trusted device and approval on the tablet. |
| Audio | Starts the factory DSP and checks both onboard ALSA directions. An on-demand worker handles recording and playback while sharing access with the speaker test. |
| Maintenance | USB Ethernet and key-only Dropbear SSH support local diagnostics and verified installation. SSH listens on the USB connection only. |
| Hardware | Sets the CPU governor, initializes input and display devices, and records hardware inventory. |

Stable and Development keep separate settings, saved Wi-Fi networks, and general file paths. They share the Voice Recordings directory, the Credential Vault, and the device lock.

## Applications and isolation

| Component | Boundary |
| --- | --- |
| Terminal | Unprivileged account, private mount, process, and network namespaces, a small root directory, and no capabilities. It sees its own workspace, not the vault, system services, or block devices. |
| Media worker | Receives one read-only file descriptor. It runs without privileges in an empty root and a private network namespace, with bounded memory and image sizes. |
| Credential Vault | Argon2id derives the key, and XChaCha20-Poly1305 encrypts and authenticates the whole file. The interface clears session data on lock, screen-off, and navigation. |
| Device lock | A separate Argon2id verifier. Failed attempts are recorded before the comparison, and delays continue after a restart. Locking also seals the vault. |
| System Monitor | Read-only sampling about once per second, only while it is visible. It shows no process arguments, serial numbers, or MAC addresses. |

The native interface itself is privileged and draws the output of these components. Terminal has no system-call filter or storage quota. There is no full-disk encryption or hardware-backed key storage, and privileged USB access is outside the lock boundary.

## Network & Internet

Each saved network can use DHCP or a manual IPv4 address, and automatic or custom DNS. New settings for the connected network are tried first and saved only after the gateway answers. The interface reports the gateway, DNS, and internet results separately. When a connection fails, the service renews the lease, reconnects Wi-Fi, and requests a new address, then continues with slower checks. Ping, traceroute, and DNS lookup run on request with time limits. The connection history stays in memory and contains no passwords.

Only IPv4 is supported. VPN, enterprise Wi-Fi, WPA3-only networks, and captive-portal sign-in are not available.

## Display, input, and audio

The native UI renders into RAM and uses framebuffer page flipping. It reads touch and keys through evdev, supports rotation and PIN lock, and blanks the physical backlight when the display sleeps. A cold-boot check resumes touch when the Samsung display handoff leaves it disabled. The boot image reserves room for the complete panel identifier appended by Samsung.

### Onboard microphone and playback

A background audio service exposes the signed factory DSP firmware to the vendor loader and starts a native remote-storage service. Factory storage is opened read-only, with writes held in volatile memory. After the DSP and codec bind, ALSA exposes microphone capture and speaker playback. The analog handset microphone is biased by the Qualcomm 8x16 WCD codec. Its ADC output reaches the DSP over the tertiary MI2S transmit route and is exposed as an ALSA PCM capture endpoint. The speaker uses the board’s MI2S playback route.

The LVGL interface sends commands to a small native worker over a local socket. The worker uses TinyALSA and buffered memory-mapped PCM for capture and output, so audio work stays outside the UI thread. The microphone input powers down on pause or stop. A shared lock coordinates recording, playback, and the bundled speaker test. Completion or navigation away from playback releases the speaker path.

Recordings use 48 kHz mono 16-bit PCM WAV. Stop finalizes the draft. Save publishes it to Voice Recordings on ext4. Voice Recorder and File Manager open the same files with the native player. Recordings survive normal BOOT and RECOVERY. A sudden loss of power can leave a hidden partial draft.

## Camera, Library, and capture indicators

A camera worker drives the front and rear sensors through the kernel interfaces. Photos are JPEG files at the sensor frame size, 1280 × 960 for the rear camera. Video is a 640 × 480 MP4 with hardware-encoded H.264 and AAC-LC audio at roughly 10 frames per second. Leaving the app, locking, or turning off the display stops capture and releases the sensor.

Library finds supported media by file signature and keeps no database or thumbnail files. A handler per media type feeds a shared viewer and player.

| Type | Formats |
| --- | --- |
| Images | JPEG and PNG |
| Video | MP4 with H.264 and AAC-LC, AVI with MJPEG and PCM |
| Audio | PCM WAV, MP3, AAC, and M4A |

Playback uses software decoding. Hardware decoding on this board is unverified.

The status bar shows a green dot for camera capture and an orange dot for microphone capture. The kernel camera and ALSA drivers report the actual stream state, and the interface reads it about five times per second. The dots are software indicators and cannot cover a capture path outside these drivers or a compromised kernel.

## Charger and battery state

The shared power reader combines physical USB and AC presence with the battery driver’s charge status and phase. A connected cable can remain visible when charging has paused or completed. Settings also reports signed current in milliamps, voltage, capacity, temperature, and health. Linux power-supply events trigger a resample and confirmed attach or detach edges drive the temporary charger preview. An untouched preview returns the display to its previous off state.

Powered-off charging runs directly from the early root, before storage is touched. The screen stays neutral while charger detection settles, and Power or Home can bring it back after blanking. A sufficiently long Power press can start normal operation. An orderly restart passes the normal boot reason through a warm reset, so a connected charger no longer leads to the charging view. The vendor charger and safety logic retain control of charge termination, voltage-based recharge, and thermal and electrical safeguards. [Engineering notes](engineering-notes.md) describe the measured USB limits and power behavior.

## Deployment and recovery

BOOT and RECOVERY both contain the verified v0.5.3 Stable image. The 9,164,816-byte image fits BOOT at 13,631,488 bytes and RECOVERY at 15,728,640 bytes. The release process checks the boot-image layout, device-tree payload, command-line budget, partition capacities, and the embedded payload digests. OS payloads are installed and verified before a boot image that needs them. RECOVERY is written, read back, and boot-tested before BOOT is replaced.

| Failure | Recovery path |
| --- | --- |
| Primary payload missing or damaged | The early root starts the pinned fallback payload |
| Both payloads unusable | The boot image starts a USB rescue environment that can install a verified payload |
| BOOT does not start | The operator starts RECOVERY with the hardware keys and restores BOOT from a verified copy |
| Neither partition starts | Samsung Download mode and Heimdall |

The fallback and rescue paths were started on the tablet during development. The supervisor provides application restart, and the boot image configures a normal restart on kernel panic. Automatic slot selection, health-based rollback, signed updates, and fully qualified recovery from hard lockups remain future work. Power loss during a payload installation has not been tested on hardware.
