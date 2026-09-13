<p align="center">
  <sub>
    <a href="D-Bus-API">English</a> ·
    <a href="D-Bus-API.zh">简体中文</a> ·
    <a href="D-Bus-API.tr">Türkçe</a> ·
    <a href="D-Bus-API.de">Deutsch</a> ·
    <a href="D-Bus-API.fr">Français</a> ·
    <b>Svenska</b> ·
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

- Bussnamn: `org.msilinux.Center`
- Rotobjekt: `/org/msilinux/Center`
- Gränssnittsprefix: `org.msilinux.Center1`
- Brytande ändringar kräver ett nytt numrerat gränssnitt; kompatibla
  egenskaper och metoder kan läggas till i `Center1`.

Fullständig referens:
[`docs/dbus-contract.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/docs/dbus-contract.md).

## Skrivskyddade gränssnitt

`org.msilinux.Center1.Device`:

- `Identity` — JSON-kodad DMI-identitet, utan serienummer eller UUID:er
- `MatchedProfile` — profil-ID eller tom sträng
- `SupportTier` — `unknown` / `documented` / `experimental` / `verified`
- `RuntimeCapabilities` — JSON-modellbeskrivning, backend-detektering,
  läsbarhet och stödnivå per semantisk funktion
- `DiagnosticReport` — JSON-dump för Phase 9-stöd, säker för ej matchade
  modeller

`org.msilinux.Center1.Sensors`:

- `EcState` — semantiska `msi-ec`-värden i JSON, med okända
  leverantörsvärden bevarade ordagrant
- `FanRpm` — hwmon-kanalnamn och RPM-värden i JSON
- `Battery` — status, kapacitet och tillgängliga laddningströsklar i JSON

`Refresh()` uppdaterar skrivskyddat tillstånd. Signalen `StateChanged()`
meddelar uppdaterade egenskapsdata.

## Gateade skrivmetoder

Varje skrivmetod kräver: exakt firmwarematchning, motsvarande miljö-
variabel för opt-in per funktion samt Polkit-auktorisering. Alla utom
RGB läser tillbaka det tillämpade värdet och rullar tillbaka vid skriv-
eller verifieringsfel (se
[Säkerhetsmodell](Safety-Model.sv#rollbackmönster)).

| Metod | Opt-in-miljövariabel | Polkit-åtgärd | Verifierad |
|---|---|---|---|
| `SetBatteryThresholds(start, end)` | `MSI_LINUX_CENTER_ENABLE_BATTERY_WRITES=1` | `org.msilinux.Center.set-battery-thresholds` | 2026-09-05 |
| `SetFanMode(mode)` | `MSI_LINUX_CENTER_ENABLE_FAN_MODE_WRITES=1` | `org.msilinux.Center.set-fan-mode` | 2026-09-05 |
| `SetCoolerBoost(enabled)` | `MSI_LINUX_CENTER_ENABLE_COOLER_BOOST_WRITES=1` | `org.msilinux.Center.set-cooler-boost` | 2026-09-05 |
| `SetSuperBattery(enabled)` | `MSI_LINUX_CENTER_ENABLE_SUPER_BATTERY_WRITES=1` | `org.msilinux.Center.set-super-battery` | 2026-09-05 |
| `SetWebcam(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_WRITES=1` | `org.msilinux.Center.set-webcam` | 2026-09-07 |
| `SetWebcamBlock(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_BLOCK_WRITES=1` | `org.msilinux.Center.set-webcam-block` | 2026-09-07 |
| `SetFnKey(position)` | `MSI_LINUX_CENTER_ENABLE_FN_KEY_WRITES=1` | `org.msilinux.Center.set-fn-key` | 2026-09-07 |
| `SetRgbColor(zones, r, g, b)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | 2026-09-06 |
| `SetRgbPresetEffect(zones, mode, speed_cs, color_hex, wave_direction)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | delar verifieringen för RGB-färg |
| `SaveRgbState()` | `MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1` | `org.msilinux.Center.set-rgb-save` | väntar |

Kommentarer:

- `SetFanMode` begränsar `mode` till drivrutinens `available_fan_modes`.
- RGB-anrop för färg/effekt är **icke beständiga**; endast
  `SaveRgbState()` skriver till flash, vilket är anledningen till att den
  har ett eget opt-in och en egen Polkit-åtgärd (AGENTS §24 håller
  flash-skrivningar separata och mer riskfyllda).
- Värden för RGB-effektlägen: 1 = steady, 2 = breathing, 3 = cycle,
  4 = wave; `wave_direction` 0 = right-to-left, 1 = left-to-right.
  Klienten skickar en enda `RRGGBB`-färg; demonen härleder medföljande
  nyckelbilder (cycle: +180°, wave: +120°/+240°) via
  `msi-hardware::rgb::rotate_hue`.
- När ett opt-in är avstängt vägrar demonen med ett D-Bus-fel
  `NotSupported` i stället för att misslyckas tyst.
- Råa EC-adresser, godtyckliga sysfs-sökvägar, godtyckliga ACPI/WMI-
  metoder och godtyckliga HID-rapporter exponeras aldrig — endast
  semantiska, funktionsspecifika metoder.

## CLI-motsvarigheter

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

`msicenter` behöver aldrig `sudo` (och får aldrig köras med det) — det
pratar med den privilegierade demonen över D-Bus, som själv upprätthåller
Polkit.

## Driftsättningsanteckningar

Demonen körs som root eftersom kärnans tröskelfiler ägs av root, men
dess systemd-enhet tar bort alla Linux-kapabiliteter den inte behöver.
Den exponerar endast den valda bärbara datorns semantiska tröskelfiler
för batteriet — inga godtyckliga sökvägar eller råa skrivprimitiver.
D-Bus-policyn ger endast root ägarskap över `org.msilinux.Center`;
oprivilegierade klienter får anropa den, medan Polkit skyddar
skrivmetoderna.
