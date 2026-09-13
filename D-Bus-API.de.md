<p align="center">
  <sub>
    <a href="D-Bus-API">English</a> ·
    <a href="D-Bus-API.zh">简体中文</a> ·
    <a href="D-Bus-API.tr">Türkçe</a> ·
    <b>Deutsch</b> ·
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

# D-Bus-API

- Bus-Name: `org.msilinux.Center`
- Wurzelobjekt: `/org/msilinux/Center`
- Schnittstellenpräfix: `org.msilinux.Center1`
- Inkompatible Änderungen erfordern eine neue nummerierte Schnittstelle; kompatible Eigenschaften und Methoden können zu `Center1` hinzugefügt werden.

Vollständige Referenz: [`docs/dbus-contract.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/docs/dbus-contract.md).

## Nur-Lese-Schnittstellen

`org.msilinux.Center1.Device`:

- `Identity` — JSON-kodierte DMI-Identität ohne Seriennummern oder UUIDs
- `MatchedProfile` — Profil-ID oder leere Zeichenfolge
- `SupportTier` — `unknown` / `documented` / `experimental` / `verified`
- `RuntimeCapabilities` — JSON-Modellbeschreibung, Backend-Erkennung, Lesbarkeit und Support-Stufe pro semantischem Feature
- `DiagnosticReport` — JSON-Phase-9-Supportdump, sicher für nicht zugeordnete Modelle

`org.msilinux.Center1.Sensors`:

- `EcState` — JSON-semantische `msi-ec`-Werte, unbekannte Herstellerwerte werden unverändert beibehalten
- `FanRpm` — JSON-hwmon-Kanalnamen und RPM-Werte
- `Battery` — JSON-Status, Kapazität und verfügbare Ladegrenzen

`Refresh()` aktualisiert den Nur-Lese-Zustand. Das Signal `StateChanged()` kündigt aktualisierte Eigenschaftsdaten an.

## Abgesicherte Schreibmethoden

Jede Schreibmethode erfordert: exakte Firmware-Übereinstimmung, die passende funktionsspezifische Opt-in-Umgebungsvariable und Polkit-Autorisierung. Alle außer RGB lesen den angewendeten Wert zurück und setzen bei Schreib- oder Verifikationsfehlern zurück (siehe [Sicherheitsmodell](Safety-Model.de#rollback-muster)).

| Methode | Opt-in-Umgebungsvariable | Polkit action | Verifiziert |
|---|---|---|---|
| `SetBatteryThresholds(start, end)` | `MSI_LINUX_CENTER_ENABLE_BATTERY_WRITES=1` | `org.msilinux.Center.set-battery-thresholds` | 2026-09-05 |
| `SetFanMode(mode)` | `MSI_LINUX_CENTER_ENABLE_FAN_MODE_WRITES=1` | `org.msilinux.Center.set-fan-mode` | 2026-09-05 |
| `SetCoolerBoost(enabled)` | `MSI_LINUX_CENTER_ENABLE_COOLER_BOOST_WRITES=1` | `org.msilinux.Center.set-cooler-boost` | 2026-09-05 |
| `SetSuperBattery(enabled)` | `MSI_LINUX_CENTER_ENABLE_SUPER_BATTERY_WRITES=1` | `org.msilinux.Center.set-super-battery` | 2026-09-05 |
| `SetWebcam(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_WRITES=1` | `org.msilinux.Center.set-webcam` | 2026-09-07 |
| `SetWebcamBlock(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_BLOCK_WRITES=1` | `org.msilinux.Center.set-webcam-block` | 2026-09-07 |
| `SetFnKey(position)` | `MSI_LINUX_CENTER_ENABLE_FN_KEY_WRITES=1` | `org.msilinux.Center.set-fn-key` | 2026-09-07 |
| `SetRgbColor(zones, r, g, b)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | 2026-09-06 |
| `SetRgbPresetEffect(zones, mode, speed_cs, color_hex, wave_direction)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | teilt sich die RGB-Farbverifikation |
| `SaveRgbState()` | `MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1` | `org.msilinux.Center.set-rgb-save` | ausstehend |

Hinweise:

- `SetFanMode` beschränkt `mode` auf die `available_fan_modes` des Treibers.
- RGB-Farb-/Effektaufrufe sind **nicht persistent**; nur `SaveRgbState()` schreibt in den Flash, weshalb es ein eigenes Opt-in und eine eigene Polkit action hat (AGENTS §24 behandelt Flash-Schreibzugriffe separat und als risikoreicher).
- RGB-Effektmoduswerte: 1 = steady, 2 = breathing, 3 = cycle, 4 = wave; `wave_direction` 0 = right-to-left, 1 = left-to-right. Der Client sendet eine `RRGGBB`-Farbe; der Daemon leitet per `msi-hardware::rgb::rotate_hue` begleitende Keyframes ab (cycle: +180°, wave: +120°/+240°).
- Ist ein Opt-in deaktiviert, verweigert der Daemon mit einem `NotSupported`-D-Bus-Fehler, statt still zu scheitern.
- Rohe EC-Adressen, beliebige sysfs-Pfade, beliebige ACPI/WMI-Methoden und beliebige HID-Reports werden niemals freigegeben — nur semantische, funktionsspezifische Methoden.

## CLI-Entsprechungen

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

`msicenter` benötigt niemals `sudo` (und darf niemals damit ausgeführt werden) — es spricht über D-Bus mit dem privilegierten Daemon, der Polkit selbst durchsetzt.

## Hinweise zur Bereitstellung

Der Daemon läuft als root, weil die Kernel-Schwellwertdateien root gehören; seine systemd unit entzieht jedoch alle Linux capabilities, die er nicht benötigt. Er stellt nur die semantischen Schwellwertdateien des ausgewählten Laptop-Akkus bereit — keine beliebigen Pfade und keine rohen Schreibprimitive. Die D-Bus policy gewährt nur root den Besitz von `org.msilinux.Center`; unprivilegierte Clients dürfen ihn aufrufen, während Polkit die Schreibmethoden schützt.
