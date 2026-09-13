<p align="center">
  <sub>
    <b>English</b> ·
    <a href="D-Bus-API.zh">简体中文</a> ·
    <a href="D-Bus-API.tr">Türkçe</a> ·
    <a href="D-Bus-API.de">Deutsch</a> ·
    <a href="D-Bus-API.fr">Français</a> ·
    <a href="D-Bus-API.sv">Svenska</a> ·
    <a href="D-Bus-API.it">Italiano</a> ·
    <a href="D-Bus-API.pt">Português</a> ·
    <a href="D-Bus-API.es">Español</a> ·
    <a href="D-Bus-API.ar">العربية</a> ·
    <a href="D-Bus-API.hi">हिन्दी</a> ·
    <a href="D-Bus-API.ja">日本語</a> ·
    <a href="D-Bus-API.ko">한국어</a>
  </sub>
</p>

# D-Bus API

- Bus name: `org.msilinux.Center`
- Root object: `/org/msilinux/Center`
- Interface prefix: `org.msilinux.Center1`
- Breaking changes require a new numbered interface; compatible
  properties and methods may be added to `Center1`.

Full reference:
[`docs/dbus-contract.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/docs/dbus-contract.md).

## Read-only interfaces

`org.msilinux.Center1.Device`:

- `Identity` — JSON-encoded DMI identity, no serial numbers or UUIDs
- `MatchedProfile` — profile ID or empty string
- `SupportTier` — `unknown` / `documented` / `experimental` / `verified`
- `RuntimeCapabilities` — JSON model declaration, backend detection,
  readability, and support tier per semantic feature
- `DiagnosticReport` — JSON Phase 9 support dump, safe for unmatched
  models

`org.msilinux.Center1.Sensors`:

- `EcState` — JSON semantic `msi-ec` values, preserving unknown vendor
  values verbatim
- `FanRpm` — JSON hwmon channel names and RPM values
- `Battery` — JSON status, capacity, and available charge thresholds

`Refresh()` refreshes read-only state. `StateChanged()` signal announces
refreshed property data.

## Gated write methods

Every write method requires: exact firmware match, the matching
per-feature opt-in environment variable, and Polkit authorization. All
except RGB read back the applied value and roll back on write or
verification failure (see [Safety Model](Safety-Model#rollback-pattern)).

| Method | Opt-in env var | Polkit action | Verified |
|---|---|---|---|
| `SetBatteryThresholds(start, end)` | `MSI_LINUX_CENTER_ENABLE_BATTERY_WRITES=1` | `org.msilinux.Center.set-battery-thresholds` | 2026-09-05 |
| `SetFanMode(mode)` | `MSI_LINUX_CENTER_ENABLE_FAN_MODE_WRITES=1` | `org.msilinux.Center.set-fan-mode` | 2026-09-05 |
| `SetCoolerBoost(enabled)` | `MSI_LINUX_CENTER_ENABLE_COOLER_BOOST_WRITES=1` | `org.msilinux.Center.set-cooler-boost` | 2026-09-05 |
| `SetSuperBattery(enabled)` | `MSI_LINUX_CENTER_ENABLE_SUPER_BATTERY_WRITES=1` | `org.msilinux.Center.set-super-battery` | 2026-09-05 |
| `SetWebcam(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_WRITES=1` | `org.msilinux.Center.set-webcam` | 2026-09-07 |
| `SetWebcamBlock(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_BLOCK_WRITES=1` | `org.msilinux.Center.set-webcam-block` | 2026-09-07 |
| `SetFnKey(position)` | `MSI_LINUX_CENTER_ENABLE_FN_KEY_WRITES=1` | `org.msilinux.Center.set-fn-key` | 2026-09-07 |
| `SetRgbColor(zones, r, g, b)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | 2026-09-06 |
| `SetRgbPresetEffect(zones, mode, speed_cs, color_hex, wave_direction)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | shares RGB color verification |
| `SaveRgbState()` | `MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1` | `org.msilinux.Center.set-rgb-save` | pending |

Notes:

- `SetFanMode` restricts `mode` to the driver's `available_fan_modes`.
- RGB color/effect calls are **non-persistent**; only `SaveRgbState()`
  writes to flash, which is why it has its own opt-in and Polkit action
  (AGENTS §24 keeps flash writes separate and higher-risk).
- RGB effect mode values: 1 = steady, 2 = breathing, 3 = cycle, 4 = wave;
  `wave_direction` 0 = right-to-left, 1 = left-to-right. The client
  sends one `RRGGBB` color; the daemon derives companion keyframes
  (cycle: +180°, wave: +120°/+240°) via `msi-hardware::rgb::rotate_hue`.
- With an opt-in disabled, the daemon refuses with a `NotSupported`
  D-Bus error rather than failing silently.
- Raw EC addresses, arbitrary sysfs paths, arbitrary ACPI/WMI methods,
  and arbitrary HID reports are never exposed — only semantic,
  feature-specific methods.

## CLI equivalents

```bash
msicenter battery-thresholds START END      # e.g. 80 90
msicenter fan-mode auto|silent|advanced
msicenter cooler-boost on|off
msicenter super-battery on|off
msicenter webcam on|off
msicenter webcam-block on|off
msicenter fn-key left|right
msicenter rgb-color ZONE_MASK RRGGBB        # non-persistent
msicenter rgb-effect ZONE_MASK MODE SPEED_S COLORS
msicenter rgb-save                          # persistent flash save (separate opt-in)
msicenter panic-reset                       # Cooler Boost off, Super Battery off, fan auto
msicenter scene list|examples|apply NAME
```

`msicenter` never needs (and must never be run with) `sudo` — it talks
to the privileged daemon over D-Bus, which enforces Polkit itself.

## Deployment notes

The daemon runs as root because the kernel threshold files are
root-owned, but its systemd unit drops all Linux capabilities it doesn't
need. It exposes only the selected laptop battery's semantic threshold
files — no arbitrary paths or raw write primitives. The D-Bus policy
grants only root ownership of `org.msilinux.Center`; unprivileged
clients may call it, while Polkit protects the write methods.
