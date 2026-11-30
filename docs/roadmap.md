# Roadmap

## Done
- Custom kernel with hardware patches, a Buildroot userspace, `/init` and a supervisor
- LVGL UI: status bar, home grid, settings, lock screen, file manager, rotation
- Wi-Fi with multiple saved networks, Bluetooth, USB networking, SSH, NTP
- Versioned releases (0.2 → 0.4) with SHA-256-verified installs

## Next: run without Android

The goal is to remove Android from the device while making it **more** robust, not less.

1. **Own the firmware:** keep the Wi-Fi and Bluetooth configuration files in a location owned by the OS, so nothing depends on the old system partition.
2. **A/B root filesystem:** move most of the system into two squashfs slots. The boot image shrinks to a tiny loader (BusyBox, mount, fallback shell, SSH).
3. **Crash handling:**
   - reboot on kernel panic,
   - a hardware watchdog fed by the supervisor,
   - a boot counter that falls back to the other slot after 3 failed boots.
4. **Rescue system:** a minimal, rarely changed image on the recovery partition, with networking, SSH and one-tap reinstall.
5. **Charger mode:** a charging screen when the device is powered on by the charger.
6. **Updater:** download, verify (SHA-256, later signatures), write to the inactive slot, reboot, and mark the slot good after a health check.
7. **Long-run tests:** 24 h on battery, suspend/resume cycles, heat, and Wi-Fi reconnects.

### Recovery ladder

| Failure | Recovery |
|---|---|
| UI crashes | The supervisor restarts it |
| Kernel panic or hang | Panic timeout + watchdog reboot |
| New root filesystem slot fails | The boot counter falls back to the previous slot |
| Main image broken | Boot into the rescue system and reinstall |
| Rescue broken too | Bootloader download mode, then reflash from a computer |

## Then: connect to the server
- Device identity and enrolment
- A secure channel (TLS or WireGuard)
- Remote status and commands
- Server-driven OTA updates through the updater
- Server tiles on the home screen
