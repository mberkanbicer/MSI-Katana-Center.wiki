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
    <a href="D-Bus-API.hi">हिन्दी</a> ·
    <a href="D-Bus-API.ja">日本語</a> ·
    <b>한국어</b>
  </sub>
</p>

# D-Bus API

- Bus name: `org.msilinux.Center`
- Root object: `/org/msilinux/Center`
- Interface prefix: `org.msilinux.Center1`
- Breaking changes에는 새로운 numbered interface가 필요하며,
  compatible properties 및 methods는 `Center1` 에 추가할 수 있습니다.

전체 참조:
[`docs/dbus-contract.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/docs/dbus-contract.md).

## 읽기 전용 인터페이스

`org.msilinux.Center1.Device`:

- `Identity` — JSON-encoded DMI identity, serial numbers 또는 UUIDs 없음
- `MatchedProfile` — profile ID 또는 empty string
- `SupportTier` — `unknown` / `documented` / `experimental` / `verified`
- `RuntimeCapabilities` — semantic feature별 JSON model declaration,
  backend detection, readability, support tier
- `DiagnosticReport` — unmatched models에 안전한 JSON Phase 9
  support dump

`org.msilinux.Center1.Sensors`:

- `EcState` — JSON semantic `msi-ec` values, 알려지지 않은 vendor
  values를 그대로 보존
- `FanRpm` — JSON hwmon channel names 및 RPM values
- `Battery` — JSON status, capacity, 사용 가능한 charge thresholds

`Refresh()` 는 read-only state를 새로 고칩니다. `StateChanged()`
signal은 새로 고친 property data를 알립니다.

## 게이트 적용 쓰기 메서드

각 write method에는 exact firmware match, 해당 per-feature opt-in
environment variable, Polkit authorization이 필요합니다. RGB를 제외한
모든 항목은 적용값을 다시 읽고 write failure 또는 verification
failure 시 rollback 합니다(자세한 내용은
[안전 모델](Safety-Model.ko#롤백-패턴) 참조).

| 메서드 | Opt-in env var | Polkit action | 검증 |
|---|---|---|---|
| `SetBatteryThresholds(start, end)` | `MSI_LINUX_CENTER_ENABLE_BATTERY_WRITES=1` | `org.msilinux.Center.set-battery-thresholds` | 2026-09-05 |
| `SetFanMode(mode)` | `MSI_LINUX_CENTER_ENABLE_FAN_MODE_WRITES=1` | `org.msilinux.Center.set-fan-mode` | 2026-09-05 |
| `SetCoolerBoost(enabled)` | `MSI_LINUX_CENTER_ENABLE_COOLER_BOOST_WRITES=1` | `org.msilinux.Center.set-cooler-boost` | 2026-09-05 |
| `SetSuperBattery(enabled)` | `MSI_LINUX_CENTER_ENABLE_SUPER_BATTERY_WRITES=1` | `org.msilinux.Center.set-super-battery` | 2026-09-05 |
| `SetWebcam(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_WRITES=1` | `org.msilinux.Center.set-webcam` | 2026-09-07 |
| `SetWebcamBlock(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_BLOCK_WRITES=1` | `org.msilinux.Center.set-webcam-block` | 2026-09-07 |
| `SetFnKey(position)` | `MSI_LINUX_CENTER_ENABLE_FN_KEY_WRITES=1` | `org.msilinux.Center.set-fn-key` | 2026-09-07 |
| `SetRgbColor(zones, r, g, b)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | 2026-09-06 |
| `SetRgbPresetEffect(zones, mode, speed_cs, color_hex, wave_direction)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | RGB color verification 공유 |
| `SaveRgbState()` | `MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1` | `org.msilinux.Center.set-rgb-save` | 대기 중 |

참고:

- `SetFanMode` 는 `mode` 를 driver의 `available_fan_modes` 로 제한합니다.
- RGB color/effect calls는 **non-persistent** 입니다. flash에 write하는
  것은 `SaveRgbState()` 뿐이므로 별도 opt-in 및 Polkit action이
  필요합니다(AGENTS §24는 flash writes를 분리하고 higher-risk로 취급함).
- RGB effect mode values: 1 = steady, 2 = breathing, 3 = cycle, 4 = wave;
  `wave_direction` 0 = right-to-left, 1 = left-to-right. client는 하나의
  `RRGGBB` color를 보내고, daemon은 companion keyframes(cycle: +180°,
  wave: +120°/+240°)를 `msi-hardware::rgb::rotate_hue` 로 계산합니다.
- opt-in이 disabled 되어 있으면 daemon은 조용히 실패하지 않고
  `NotSupported` D-Bus error를 반환합니다.
- Raw EC addresses, arbitrary sysfs paths, arbitrary ACPI/WMI methods,
  arbitrary HID reports는 절대 노출하지 않으며, semantic 하고
  feature-specific 한 methods만 제공합니다.

## CLI 대응 명령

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

`msicenter` 는 `sudo` 가 전혀 필요 없고, 또한 절대로 그렇게 실행하면
안 됩니다. 이 도구는 D-Bus를 통해 privileged daemon과 통신하며,
Polkit 적용은 daemon이 직접 수행합니다.

## 배포 참고 사항

Daemon은 kernel threshold files가 root-owned 이기 때문에 root로
실행되지만, systemd unit은 필요하지 않은 Linux capabilities를 모두
drop 합니다. 또한 선택된 laptop battery의 semantic threshold files만
노출하며 arbitrary paths나 raw write primitives는 제공하지 않습니다.
D-Bus policy는 `org.msilinux.Center` 의 ownership을 root에만 부여합니다.
unprivileged clients도 호출할 수 있지만 write methods는 Polkit이
보호합니다.
