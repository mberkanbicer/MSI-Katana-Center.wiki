<p align="center">
  <sub>
    <a href="D-Bus-API">English</a> ·
    <a href="D-Bus-API.zh">简体中文</a> ·
    <a href="D-Bus-API.tr">Türkçe</a> ·
    <a href="D-Bus-API.de">Deutsch</a> ·
    <a href="D-Bus-API.fr">Français</a> ·
    <a href="D-Bus-API.sv">Svenska</a> ·
    <a href="D-Bus-API.it">Italiano</a> ·
    <a href="D-Bus-API.pt">Português</a> ·
    <a href="D-Bus-API.es">Español</a> ·
    <a href="D-Bus-API.ar">العربية</a> ·
    <b>हिन्दी</b> ·
    <a href="D-Bus-API.ja">日本語</a> ·
    <a href="D-Bus-API.ko">한국어</a>
  </sub>
</p>

# D-Bus API

- Bus name: `org.msilinux.Center`
- Root object: `/org/msilinux/Center`
- Interface prefix: `org.msilinux.Center1`
- Breaking changes के लिए नई numbered interface आवश्यक है; compatible
  properties और methods को `Center1` में जोड़ा जा सकता है।

पूर्ण संदर्भ:
[`docs/dbus-contract.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/docs/dbus-contract.md)।

## रीड-ओनली इंटरफेस

`org.msilinux.Center1.Device`:

- `Identity` — JSON-encoded DMI identity, serial numbers या UUIDs नहीं
- `MatchedProfile` — profile ID या empty string
- `SupportTier` — `unknown` / `documented` / `experimental` / `verified`
- `RuntimeCapabilities` — semantic feature के अनुसार JSON model
  declaration, backend detection, readability, और support tier
- `DiagnosticReport` — unmatched models के लिए सुरक्षित JSON Phase 9
  support dump

`org.msilinux.Center1.Sensors`:

- `EcState` — JSON semantic `msi-ec` values, अज्ञात vendor values को
  ज्यों का त्यों संरक्षित रखते हुए
- `FanRpm` — JSON hwmon channel names और RPM values
- `Battery` — JSON status, capacity, और उपलब्ध charge thresholds

`Refresh()` read-only state को refresh करता है। `StateChanged()` signal
refreshed property data की घोषणा करता है।

## गेटेड राइट मेथड्स

हर write method के लिए आवश्यक है: exact firmware match, matching
per-feature opt-in environment variable, और Polkit authorization। RGB
को छोड़कर बाकी सभी लागू मान को वापस पढ़ते हैं और write या
verification failure पर rollback करते हैं (देखें
[सुरक्षा मॉडल](Safety-Model.hi#रोलबैक-पैटर्न))।

| मेथड | Opt-in env var | Polkit action | सत्यापित |
|---|---|---|---|
| `SetBatteryThresholds(start, end)` | `MSI_LINUX_CENTER_ENABLE_BATTERY_WRITES=1` | `org.msilinux.Center.set-battery-thresholds` | 2026-09-05 |
| `SetFanMode(mode)` | `MSI_LINUX_CENTER_ENABLE_FAN_MODE_WRITES=1` | `org.msilinux.Center.set-fan-mode` | 2026-09-05 |
| `SetCoolerBoost(enabled)` | `MSI_LINUX_CENTER_ENABLE_COOLER_BOOST_WRITES=1` | `org.msilinux.Center.set-cooler-boost` | 2026-09-05 |
| `SetSuperBattery(enabled)` | `MSI_LINUX_CENTER_ENABLE_SUPER_BATTERY_WRITES=1` | `org.msilinux.Center.set-super-battery` | 2026-09-05 |
| `SetWebcam(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_WRITES=1` | `org.msilinux.Center.set-webcam` | 2026-09-07 |
| `SetWebcamBlock(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_BLOCK_WRITES=1` | `org.msilinux.Center.set-webcam-block` | 2026-09-07 |
| `SetFnKey(position)` | `MSI_LINUX_CENTER_ENABLE_FN_KEY_WRITES=1` | `org.msilinux.Center.set-fn-key` | 2026-09-07 |
| `SetRgbColor(zones, r, g, b)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | 2026-09-06 |
| `SetRgbPresetEffect(zones, mode, speed_cs, color_hex, wave_direction)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | RGB color verification साझा करता है |
| `SaveRgbState()` | `MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1` | `org.msilinux.Center.set-rgb-save` | लंबित |

नोट्स:

- `SetFanMode` `mode` को driver के `available_fan_modes` तक सीमित करता
  है।
- RGB color/effect calls **non-persistent** हैं; केवल `SaveRgbState()`
  flash पर write करता है, इसी कारण इसका अपना अलग opt-in और Polkit
  action है (AGENTS §24 flash writes को अलग और higher-risk रखता है)।
- RGB effect mode values: 1 = steady, 2 = breathing, 3 = cycle, 4 = wave;
  `wave_direction` 0 = right-to-left, 1 = left-to-right। client एक
  `RRGGBB` color भेजता है; daemon companion keyframes (cycle: +180°,
  wave: +120°/+240°) `msi-hardware::rgb::rotate_hue` के माध्यम से
  निकालता है।
- यदि opt-in disabled हो, तो daemon चुपचाप विफल होने के बजाय
  `NotSupported` D-Bus error लौटाता है।
- Raw EC addresses, arbitrary sysfs paths, arbitrary ACPI/WMI methods,
  और arbitrary HID reports कभी expose नहीं किए जाते — केवल semantic,
  feature-specific methods उपलब्ध कराए जाते हैं।

## CLI समकक्ष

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

`msicenter` को कभी `sudo` की आवश्यकता नहीं होती (और इसे कभी उसके साथ
चलाना भी नहीं चाहिए) — यह D-Bus पर privileged daemon से बात करता है,
जो Polkit को स्वयं लागू करता है।

## परिनियोजन नोट्स

Daemon root के रूप में चलता है क्योंकि kernel threshold files root-
owned हैं, लेकिन इसकी systemd unit वे सभी Linux capabilities छोड़ देती
है जिनकी उसे आवश्यकता नहीं है। यह केवल चुनी गई laptop battery की
semantic threshold files expose करता है — कोई arbitrary path या raw
write primitive नहीं। D-Bus policy `org.msilinux.Center` का ownership
केवल root को देती है; unprivileged clients इसे call कर सकते हैं,
जबकि Polkit write methods की रक्षा करता है।
