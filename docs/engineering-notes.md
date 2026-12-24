# Engineering notes

Control OS was brought up on a consumer tablet with no available serial console or persistent kernel crash log. Early work relied on observable boot stages, framebuffer captures, USB diagnostics once the system was running, and comparison against known-good images.

## Early bring-up through v0.4.0

| Problem | Verified cause | Solution and result |
| --- | --- | --- |
| Kernel hung before userspace | The build linked with gold failed on this kernel. | Pinned GCC 4.9 and GNU BFD in Docker. The BFD-linked kernel booted on the tablet. |
| Kernel build varied on macOS | A case-insensitive host filesystem conflated case-distinct kernel files. | Built the kernel in a case-sensitive Docker volume. |
| Early boot failure gave no console output | The bootloader supplied a null console and the serial or persistent log paths were unavailable. | Probed the console before redirecting init and used temporary framebuffer stage markers during bring-up. |
| Wrong colors, tearing, and landscape corruption | The display has a board-specific byte layout. An early rotation path reused stale row ranges and could reuse a page before the next refresh. | Rendered in RAM, corrected the color mapping, and made page flipping and rotation repaint safe. |
| Touch stopped after suspend | IRQ enable and disable calls became unbalanced across suspend cycles. | Fixed the ZT7554 IRQ handling in the kernel. |
| Wi-Fi association failed at authentication | The radio firmware kept its default address, so EAPOL frames failed to reach the expected endpoint. | Applied the board’s calibrated address before firmware startup. |
| Tablet ran hot at idle | The kernel defaulted to the performance CPU governor. | Selected the interactive governor and restored low-power idle configuration. |
| Clock reset after restart | The RTC was read-only. | Saved an offset and corrected time with NTP when enabled. |
| Bluetooth pairing failed | BR/EDR encryption key-size handling needed correction in the vendor kernel. | Patched the kernel and verified Bluetooth transfer in both directions during the v0.4.0 work. |
| The initramfs approached the boot partition limit | Service and application packages share the boot image’s finite space. | Used LZMA compression and checked the exact packed size before staging an image. |

## v0.5.0 · Android-independent main BOOT

| Problem | Verified cause | Solution and result |
| --- | --- | --- |
| Normal power-on still selected the old system | The v0.4.0 Control OS image was installed on RECOVERY. BOOT and the charger entry still belonged to the previous operating system. | Qualified direct Control OS BOOT and its early charger path, then verified Stable in both partitions. Physical RECOVERY remained available for repairs. |
| Removing Android SYSTEM would break radio startup | The earlier runtime read three Wi-Fi support files from SYSTEM. | Bundled the required support files and continued using board firmware and calibration read-only. Verified Wi-Fi with SYSTEM absent from the runtime. |
| Retired SYSTEM space was outside Internal Storage | The existing data volume used USERDATA alone. | Combined USERDATA and reclaimed SYSTEM sectors into one ext4 Internal Storage volume. The resulting device reported about 13.9 GiB total after formatting. |
| Charger-started boots needed independent UI and a clean transition to touch | The Samsung bootloader selects BOOT in charger mode, and the vendor kernel skips normal touch initialization in that mode. | Started a native charger view early in init and made a qualified long Power press request a fresh normal boot. The view can be shown again with a hardware key after timeout. |

## v0.5.1 · Boot, display, and speaker

| Problem | Verified cause | Solution and result |
| --- | --- | --- |
| Development colors and blocks appeared at startup | Early init and the UI launcher drew diagnostic stages to the framebuffer. | Moved diagnostics to logs and introduced an animated wordmark with a coordinated handoff at the first UI frame. The bootloader’s earlier vendor splash is outside the UI’s control. |
| Screen lock left a visible glow | An oversized test command line truncated Samsung’s appended panel identifier. The panel-specific callbacks that control the physical backlight did not bind. | Shortened the command line and added a packaging budget check. Verified the full panel identifier and backlight off/on transitions. |
| Some cold boots left touch disabled until lock and wake | The panel handoff could leave the already enumerated touch controller disabled. | Added a readiness check that resumes the controller when needed and returns control to the normal display path. The user verified touch after a cold recovery boot. |
| Charger connection left a blank screen | Per-view battery polling had no transition to wake a blank display. | Added power-supply event handling with confirmation of attach and detach edges. An untouched preview returns to the previous off state. |
| Speaker playback was unavailable after reboot | The early audio service checked ALSA but never started the vendor DSP. With the DSP offline, the onboard ALSA card never registered. | Start read-only factory firmware and native remote storage before requesting DSP startup. Wait for the bound card, then use the established mixer route and buffered PCM playback. Two consecutive candidate recovery boots passed, including a manual listening test. Both production partitions also passed playback, gain, and mute checks. |
| The first speaker test sounded distorted | The exact cause within the early playback path remains uncertain. | Switched to buffered memory-mapped PCM, checked stream completion, and retested audibly. The listener confirmed clear playback after that change. |

## v0.5.1 · Battery state and power evidence

| Problem | Verified cause | Solution and result |
| --- | --- | --- |
| Initial charger state briefly looked like discharge | USB presence, cable classification, and charge status become valid at different points in the kernel startup sequence. | Wait for coherent readings and show a neutral state while detection settles. Debounce attach and detach changes. |
| The interface needed to distinguish plugging in, actively charging, and finishing a charge | A single charging flag or 100% reading could not represent cable presence, top-off, and confirmed termination. | Use a shared power snapshot and report connection separately from charging. Feed the same interpretation to the status bar, Settings, previews, and the powered-off view. |
| Battery current changed sign with the charger still connected | The MacBook data connection was classified as USB SDP. The SM5703 reported a 500 mA input limit and a 500 mA fast-charge setting throughout the load test. As load increased, the battery supplied the difference. | Verified signed current against the gauge and kept the factory current limits. Under the same two-worker CPU load, the battery supplied around 527 mA with the display awake and accepted around 207 mA after the display blanked. These are battery-side readings. |
| Full charge and recharge needed verification | A reported 100% can precede top-off or termination. The vendor battery driver controls final termination and uses cell voltage to decide when to recharge. | Observed termination with USB still present, followed by automatic recharge when the cell fell below the configured 4.310 V threshold. Control OS exposes the state and leaves the original safety protections in place. |
| Production needed a reliable two-partition rollout | An unverified BOOT write could remove the working normal-boot path. | Validated a single Stable payload against both capacity limits. Wrote and boot-tested RECOVERY before replacing BOOT, then verified both readbacks and a normal restart. Prior compatible images were retained for rollback. |

The Qualcomm PM8916 is the system PMIC. The Silicon Mitus SM5703 provides charger and fuel-gauge functions. The shared telemetry uses positive current for net flow into the battery and negative current for flow out. A brief, near-zero battery reading while connected describes low net battery current during that measurement. Dedicated bypass, sustained battery-independent operation, wall-adapter behavior, and extended standby remain unverified.

## v0.5.2 · Microphone recording and playback

| Problem | Verified cause or constraint | Solution and result |
| --- | --- | --- |
| The built-in microphone needed a native capture path | The board routes the analog handset microphone through the Qualcomm 8x16 WCD codec and DSP over tertiary MI2S. Speaker playback alone did not initialize or verify capture. | Reused the existing DSP startup and checked the ALSA capture endpoint and mixer controls after boot. The microphone path powers up only while recording. |
| Recordings could appear much longer than the session after resuming | The vendor read path could return success when there was no DSP buffer to read. | Used nonblocking memory-mapped capture and checked the frame count against monotonic time. A 12-second probe produced changing microphone samples with no clipped samples in that probe. |
| Capture, playback, and the speaker test share the onboard audio device | The recorder and player use the same card and control the board mixer. | Serialized audio use with a shared lock. Capture released its route on pause. Playback tests confirmed that the PCM and speaker output shut down on completion. |
| Both boot paths needed access to recordings | Stable and Development have separate storage views. A recording stored only in one role would not appear in the other. | Shared the persistent Voice Recordings directory. A clip saved from production RECOVERY kept its checksum and played from normal BOOT. Existing files retained their checksums through deployment. |

On the approved recovery candidate, the recorder saved **120.020 seconds** in **121.49 seconds** of elapsed time, including a one-second pause. The recorder worker used **628 KiB RSS** and **6.541 CPU-seconds**, about **5.4% of one core** over that run. The player worker also used **628 KiB RSS** during a separate **12.100-second** playback test that paused, sought to **1.700 seconds**, resumed, and finished. These measurements cover the audio workers in the stated tests.

The owner manually approved speech clarity, playback, and the Voice Recorder controls on the candidate. The same audio implementation passed automated capture, playback, speaker startup, touchscreen, Wi-Fi, storage, and live USB charging checks on the production BOOT and RECOVERY installations. Both image readbacks matched the expected SHA-256. Dedicated wall adapters, powered-off charger insertion, extended standby, and dedicated battery bypass were outside the 0.5.2 validation. The WAV player supports the recorder’s 48 kHz mono 16-bit PCM format.

## v0.5.3 · Native system and security update

| Problem | Verified cause or constraint | Solution and result |
| --- | --- | --- |
| Restart with a charger connected ended in the charging view | An ordinary restart used a hard reset that skipped the Samsung restart reason. The bootloader then chose charging mode. | Passed the normal reason to the existing reset handler, which uses a warm reset. Restart with the charger returned to normal startup on hardware. |
| Terminal input lagged and lost touches during heavy output | Output processing competed with touch and keyboard events. | Queued touch transitions, gave keyboard input priority, and limited redraws during output floods. |
| The image outgrew the BOOT partition | Development builds with the new applications exceeded BOOT by 14,352 bytes. | Split the system into a compact boot image and a verified OS payload. BOOT now has about 32.8% free. |
| The rear camera sometimes failed to reopen | A failed probe or incomplete shutdown left the sensor in a state that affected the next start. | Added explicit reset and wake timing, exact sensor identification, and cleanup after a failed probe. |
| Applications could show capture state only by their own claim | An indicator set by the application says nothing about other capture. | Added read-only state reports to the camera and ALSA drivers and drew the indicators from those. |
| Playback could stall | The speaker stream used blocking writes with a short buffer. | Used bounded nonblocking writes, a longer ring, and controlled underrun recovery. |
| Network status was late and sometimes misleading | A shell loop polled every 3 seconds, and one marker stood for time synchronization after a single success. | Introduced an event-driven service and separate gateway, DNS, internet, and time results. A stopped Wi-Fi client recovered in 7.75 seconds on the tablet. |
| SSH was reachable over Wi-Fi | The server listened on every interface. | Bound it to the USB interface and address. A check over Wi-Fi confirmed that the port was closed. |
| Some interrupted recordings were deleted | The camera worker treated an early stop as a failure. | The worker now finalizes the file. A recording with the microphone process stopped after about 12 seconds was saved and decoded cleanly. |
| A nearby device could send files without pairing while Bluetooth was on | The transfer service accepted files automatically. | Required an encrypted link, a paired and trusted device, and approval on the tablet for each file. Turned off the unused file services. |

### Qualification

- **Boot and storage.** The fallback payload and the USB rescue environment were started on the tablet during development. The final image and both payloads were verified from BOOT and RECOVERY.
- **Media.** 270 decoder runs with valid, truncated, and damaged files ended without a crash. A recording of 5 minutes 25 seconds had equal audio and video length and a longest frame gap of 220 ms.
- **Vault.** Unlocking took about one second on the tablet, mostly for key derivation. A test store, separate from user data, rejected a wrong password and a modified byte.
- **Network.** 58 automated checks covered addressing, conflicts, recovery, and failures in emulation. The tablet checks covered the saved network, diagnostics, recovery, and a short suspend.
- **Power.** Restart and power-off with and without the charger, the charging screen, and starting from it were confirmed on the tablet with USB power.

### Remaining limits

- The Bluetooth approval logic passed automated checks. The owner approved its behavior, but no device log confirms a transfer from a real phone, so that remains unverified.
- During the three-minute visibility period, pairing does not ask the owner to compare codes. Each file still needs approval.
- Manual IPv4, custom DNS on a live network, a second Wi-Fi network, wall chargers, removable storage, and long standby remain untested.
- Verified boot, full-disk encryption, hardware-backed keys, and signed updates are not implemented.
