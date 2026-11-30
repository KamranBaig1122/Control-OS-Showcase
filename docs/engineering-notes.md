# Engineering notes

Problems found and solved while bringing Control OS up on real hardware. This device has **no serial console, no ramoops/pstore and no display console**, so most of these had to be debugged indirectly.

| Problem | Root cause | Fix |
|---|---|---|
| Kernel hangs early in boot | The gold linker produced a broken image for this kernel | Pinned the toolchain to GCC 4.9 + GNU ld in Docker |
| Kernel build fails on macOS | The host filesystem is case-insensitive | Kernel source and build live in a case-sensitive Docker volume |
| No way to see where boot fails | No serial console and no persistent logs | `/init` paints a colour marker for each stage, plus a diagnostic boot flag and SSH + `dmesg` once networking is up |
| Boot hangs on console redirection | `console=null` leaves `/dev/console` unusable | `/init` checks the console before redirecting to it |
| Wrong colours and tearing on screen | Panel byte order is RGBA (R0 G8 B16), and drawing straight to the visible buffer tears | Render to a RAM buffer, then flip pages with `FBIOPAN_DISPLAY` |
| Touch stops working after suspend | IRQ enable/disable became unbalanced across suspend cycles | Kernel patch for the zt7554 driver |
| Wi-Fi connects but never authenticates | The firmware kept a default MAC, so EAPOL frames never reached `wpa_supplicant` | Write the MAC to the WCNSS driver before the radio starts |
| Tablet overheats | The kernel defaulted to the `performance` CPU governor | Switch to `interactive` at boot |
| Clock resets on every boot | The RTC is read-only | Store an offset and restore the time at boot, then correct it with NTP |
| Bluetooth pairing fails | Encryption key size was not set for BR/EDR links | Kernel patch |
| Image too large for the partition | Every new package grows the initramfs | LZMA compression and a size check in the release script, with a plan to move to a squashfs root |
| Risk of bricking during development | Experimental images on a consumer device | Run from recovery only, verify every flash by SHA-256 readback, and never touch firmware partitions |

## Practices

- **Every change is tested on hardware** before it counts as done. Each test image gets a build ID and a written result.
- **Releases are reproducible:** the manifest records the exact kernel, patches and UI version that were tested.
- **Safety first:** each write to the device is a deliberate, verified step. Nothing is flashed on assumption.
