<p align="center">
  <sub>
    <a href="D-Bus-API">English</a> ·
    <a href="D-Bus-API.zh">简体中文</a> ·
    <a href="D-Bus-API.tr">Türkçe</a> ·
    <a href="D-Bus-API.de">Deutsch</a> ·
    <a href="D-Bus-API.fr">Français</a> ·
    <a href="D-Bus-API.sv">Svenska</a> ·
    <b>Italiano</b> ·
    <a href="D-Bus-API.pt">Português</a> ·
    <a href="D-Bus-API.es">Español</a> ·
    <a href="D-Bus-API.ar">العربية</a> ·
    <a href="D-Bus-API.hi">हिन्दी</a> ·
    <a href="D-Bus-API.ja">日本語</a> ·
    <a href="D-Bus-API.ko">한국어</a>
  </sub>
</p>

# API D-Bus

- Nome bus: `org.msilinux.Center`
- Oggetto radice: `/org/msilinux/Center`
- Prefisso interfaccia: `org.msilinux.Center1`
- Le modifiche incompatibili richiedono una nuova interfaccia numerata;
  proprietà e metodi compatibili possono essere aggiunti a `Center1`.

Riferimento completo:
[`docs/dbus-contract.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/docs/dbus-contract.md).

## Interfacce in sola lettura

`org.msilinux.Center1.Device`:

- `Identity` — identità DMI codificata in JSON, senza numeri di serie o UUID
- `MatchedProfile` — ID profilo o stringa vuota
- `SupportTier` — `unknown` / `documented` / `experimental` / `verified`
- `RuntimeCapabilities` — dichiarazione JSON del modello, rilevamento backend,
  leggibilità e livello di supporto per ogni funzionalità semantica
- `DiagnosticReport` — dump JSON di supporto Phase 9, sicuro per modelli
  non corrispondenti

`org.msilinux.Center1.Sensors`:

- `EcState` — valori semantici `msi-ec` in JSON, con i valori vendor
  sconosciuti preservati letteralmente
- `FanRpm` — nomi dei canali hwmon e valori RPM in JSON
- `Battery` — stato, capacità e soglie di carica disponibili in JSON

`Refresh()` aggiorna lo stato in sola lettura. Il segnale
`StateChanged()` annuncia dati di proprietà aggiornati.

## Metodi di scrittura gateati

Ogni metodo di scrittura richiede: corrispondenza esatta del firmware,
variabile d'ambiente di opt-in corrispondente per funzionalità e
autorizzazione Polkit. Tutti tranne RGB rileggono il valore applicato ed
eseguono il rollback in caso di errore di scrittura o verifica (vedere
[Modello di sicurezza](Safety-Model.it#schema-di-rollback)).

| Metodo | Variabile env di opt-in | Azione Polkit | Verificato |
|---|---|---|---|
| `SetBatteryThresholds(start, end)` | `MSI_LINUX_CENTER_ENABLE_BATTERY_WRITES=1` | `org.msilinux.Center.set-battery-thresholds` | 2026-09-05 |
| `SetFanMode(mode)` | `MSI_LINUX_CENTER_ENABLE_FAN_MODE_WRITES=1` | `org.msilinux.Center.set-fan-mode` | 2026-09-05 |
| `SetCoolerBoost(enabled)` | `MSI_LINUX_CENTER_ENABLE_COOLER_BOOST_WRITES=1` | `org.msilinux.Center.set-cooler-boost` | 2026-09-05 |
| `SetSuperBattery(enabled)` | `MSI_LINUX_CENTER_ENABLE_SUPER_BATTERY_WRITES=1` | `org.msilinux.Center.set-super-battery` | 2026-09-05 |
| `SetWebcam(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_WRITES=1` | `org.msilinux.Center.set-webcam` | 2026-09-07 |
| `SetWebcamBlock(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_BLOCK_WRITES=1` | `org.msilinux.Center.set-webcam-block` | 2026-09-07 |
| `SetFnKey(position)` | `MSI_LINUX_CENTER_ENABLE_FN_KEY_WRITES=1` | `org.msilinux.Center.set-fn-key` | 2026-09-07 |
| `SetRgbColor(zones, r, g, b)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | 2026-09-06 |
| `SetRgbPresetEffect(zones, mode, speed_cs, color_hex, wave_direction)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | condivide la verifica del colore RGB |
| `SaveRgbState()` | `MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1` | `org.msilinux.Center.set-rgb-save` | in attesa |

Note:

- `SetFanMode` limita `mode` agli `available_fan_modes` del driver.
- Le chiamate colore/effetto RGB sono **non persistenti**; solo
  `SaveRgbState()` scrive in flash, per questo ha un opt-in e un'azione
  Polkit separati (AGENTS §24 mantiene le scritture flash separate e a
  rischio più elevato).
- Valori delle modalità effetto RGB: 1 = steady, 2 = breathing,
  3 = cycle, 4 = wave; `wave_direction` 0 = right-to-left,
  1 = left-to-right. Il client invia un solo colore `RRGGBB`; il daemon
  deriva i keyframe complementari (cycle: +180°, wave: +120°/+240°)
  tramite `msi-hardware::rgb::rotate_hue`.
- Con un opt-in disabilitato, il daemon rifiuta con un errore D-Bus
  `NotSupported` invece di fallire silenziosamente.
- Indirizzi EC raw, percorsi sysfs arbitrari, metodi ACPI/WMI arbitrari
  e report HID arbitrari non vengono mai esposti — solo metodi
  semantici e specifici per funzionalità.

## Equivalenti CLI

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

`msicenter` non richiede mai `sudo` (e non deve mai essere eseguito con
esso) — comunica con il daemon privilegiato tramite D-Bus, che applica
Polkit direttamente.

## Note di distribuzione

Il daemon gira come root perché i file di soglia del kernel sono di
proprietà di root, ma la sua unità systemd rimuove tutte le capability
Linux non necessarie. Espone solo i file semantici di soglia della
batteria selezionata del laptop — nessun percorso arbitrario né
primitive di scrittura raw. La policy D-Bus concede solo a root la
proprietà di `org.msilinux.Center`; i client non privilegiati possono
invocarlo, mentre Polkit protegge i metodi di scrittura.
