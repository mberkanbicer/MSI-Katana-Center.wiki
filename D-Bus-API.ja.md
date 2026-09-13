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
    <b>日本語</b> ·
    <a href="D-Bus-API.ko">한국어</a>
  </sub>
</p>

# D-Bus API

- Bus name: `org.msilinux.Center`
- Root object: `/org/msilinux/Center`
- Interface prefix: `org.msilinux.Center1`
- Breaking changes には新しい numbered interface が必要です。
  compatible properties と methods は `Center1` に追加できます。

完全なリファレンス:
[`docs/dbus-contract.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/docs/dbus-contract.md)。

## 読み取り専用インターフェース

`org.msilinux.Center1.Device`:

- `Identity` — JSON-encoded DMI identity。serial numbers や UUIDs は含まない
- `MatchedProfile` — profile ID または empty string
- `SupportTier` — `unknown` / `documented` / `experimental` / `verified`
- `RuntimeCapabilities` — semantic feature ごとの JSON model
  declaration、backend detection、readability、support tier
- `DiagnosticReport` — unmatched models 向けの安全な JSON Phase 9
  support dump

`org.msilinux.Center1.Sensors`:

- `EcState` — JSON semantic `msi-ec` values。未知の vendor values は
  そのまま保持します
- `FanRpm` — JSON hwmon channel names と RPM values
- `Battery` — JSON status、capacity、利用可能な charge thresholds

`Refresh()` は read-only state を更新します。`StateChanged()` signal
は更新後の property data を通知します。

## ゲート付き書き込みメソッド

各 write method には、exact firmware match、対応する per-feature
opt-in environment variable、Polkit authorization が必要です。RGB
を除くすべては適用値を読み戻し、write failure または verification
failure 時に rollback します（[安全モデル](Safety-Model.ja#ロールバックパターン)
を参照）。

| メソッド | Opt-in env var | Polkit action | 検証 |
|---|---|---|---|
| `SetBatteryThresholds(start, end)` | `MSI_LINUX_CENTER_ENABLE_BATTERY_WRITES=1` | `org.msilinux.Center.set-battery-thresholds` | 2026-09-05 |
| `SetFanMode(mode)` | `MSI_LINUX_CENTER_ENABLE_FAN_MODE_WRITES=1` | `org.msilinux.Center.set-fan-mode` | 2026-09-05 |
| `SetCoolerBoost(enabled)` | `MSI_LINUX_CENTER_ENABLE_COOLER_BOOST_WRITES=1` | `org.msilinux.Center.set-cooler-boost` | 2026-09-05 |
| `SetSuperBattery(enabled)` | `MSI_LINUX_CENTER_ENABLE_SUPER_BATTERY_WRITES=1` | `org.msilinux.Center.set-super-battery` | 2026-09-05 |
| `SetWebcam(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_WRITES=1` | `org.msilinux.Center.set-webcam` | 2026-09-07 |
| `SetWebcamBlock(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_BLOCK_WRITES=1` | `org.msilinux.Center.set-webcam-block` | 2026-09-07 |
| `SetFnKey(position)` | `MSI_LINUX_CENTER_ENABLE_FN_KEY_WRITES=1` | `org.msilinux.Center.set-fn-key` | 2026-09-07 |
| `SetRgbColor(zones, r, g, b)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | 2026-09-06 |
| `SetRgbPresetEffect(zones, mode, speed_cs, color_hex, wave_direction)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | RGB color verification を共有 |
| `SaveRgbState()` | `MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1` | `org.msilinux.Center.set-rgb-save` | 保留 |

注記:

- `SetFanMode` は `mode` を driver の `available_fan_modes` に限定します。
- RGB color/effect calls は **non-persistent** です。flash に write
  するのは `SaveRgbState()` だけなので、専用の opt-in と Polkit
  action が必要です（AGENTS §24 では flash writes を分離し、
  higher-risk としています）。
- RGB effect mode values: 1 = steady, 2 = breathing, 3 = cycle, 4 = wave;
  `wave_direction` 0 = right-to-left, 1 = left-to-right。client は1つの
  `RRGGBB` color を送信し、daemon は companion keyframes（cycle:
  +180°、wave: +120°/+240°）を `msi-hardware::rgb::rotate_hue` で
  導出します。
- opt-in が disabled の場合、daemon は黙って失敗するのではなく
  `NotSupported` D-Bus error を返します。
- Raw EC addresses、arbitrary sysfs paths、arbitrary ACPI/WMI methods、
  arbitrary HID reports は決して公開せず、semantic で
  feature-specific な methods のみを公開します。

## CLI 対応コマンド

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

`msicenter` に `sudo` は不要であり、また使ってはいけません。これは
D-Bus 経由で privileged daemon と通信し、その daemon 自身が Polkit
を適用します。

## デプロイ上の注意

Daemon は kernel threshold files が root-owned であるため root として
動作しますが、systemd unit は不要な Linux capabilities をすべて
drop します。また、選択された laptop battery の semantic threshold
files のみを公開し、arbitrary paths や raw write primitives は公開
しません。D-Bus policy は `org.msilinux.Center` の ownership を root
のみに許可します。unprivileged clients は呼び出せますが、write
methods は Polkit によって保護されます。
