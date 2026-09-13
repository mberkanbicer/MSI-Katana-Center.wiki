<p align="center">
  <sub>
    <a href="D-Bus-API">English</a> ·
    <a href="D-Bus-API.zh">简体中文</a> ·
    <a href="D-Bus-API.tr">Türkçe</a> ·
    <a href="D-Bus-API.de">Deutsch</a> ·
    <b>Français</b> ·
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

# API D-Bus

- Nom de bus : `org.msilinux.Center`
- Objet racine : `/org/msilinux/Center`
- Préfixe d'interface : `org.msilinux.Center1`
- Les changements cassants exigent une nouvelle interface numérotée ;
  des propriétés et méthodes compatibles peuvent être ajoutées à
  `Center1`.

Référence complète :
[`docs/dbus-contract.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/docs/dbus-contract.md).

## Interfaces en lecture seule

`org.msilinux.Center1.Device` :

- `Identity` — identité DMI encodée en JSON, sans numéros de série ni UUID
- `MatchedProfile` — ID de profil ou chaîne vide
- `SupportTier` — `unknown` / `documented` / `experimental` / `verified`
- `RuntimeCapabilities` — déclaration JSON du modèle, détection du backend,
  lisibilité et niveau de prise en charge par fonctionnalité sémantique
- `DiagnosticReport` — dump de prise en charge JSON Phase 9, sûr pour les
  modèles non correspondants

`org.msilinux.Center1.Sensors` :

- `EcState` — valeurs JSON sémantiques `msi-ec`, avec conservation telle
  quelle des valeurs fournisseur inconnues
- `FanRpm` — noms de canaux hwmon et valeurs RPM en JSON
- `Battery` — état, capacité et seuils de charge disponibles en JSON

`Refresh()` actualise l'état en lecture seule. Le signal `StateChanged()`
annonce les données de propriétés rafraîchies.

## Méthodes d'écriture protégées

Chaque méthode d'écriture exige : une correspondance exacte du firmware,
la variable d'environnement d'opt-in correspondante par fonctionnalité,
et une autorisation Polkit. Toutes sauf RGB relisent la valeur appliquée
et effectuent un rollback en cas d'échec d'écriture ou de vérification
(voir [Modèle de sécurité](Safety-Model.fr#processus-de-rollback)).

| Méthode | Variable env d'opt-in | Action Polkit | Vérifié |
|---|---|---|---|
| `SetBatteryThresholds(start, end)` | `MSI_LINUX_CENTER_ENABLE_BATTERY_WRITES=1` | `org.msilinux.Center.set-battery-thresholds` | 2026-09-05 |
| `SetFanMode(mode)` | `MSI_LINUX_CENTER_ENABLE_FAN_MODE_WRITES=1` | `org.msilinux.Center.set-fan-mode` | 2026-09-05 |
| `SetCoolerBoost(enabled)` | `MSI_LINUX_CENTER_ENABLE_COOLER_BOOST_WRITES=1` | `org.msilinux.Center.set-cooler-boost` | 2026-09-05 |
| `SetSuperBattery(enabled)` | `MSI_LINUX_CENTER_ENABLE_SUPER_BATTERY_WRITES=1` | `org.msilinux.Center.set-super-battery` | 2026-09-05 |
| `SetWebcam(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_WRITES=1` | `org.msilinux.Center.set-webcam` | 2026-09-07 |
| `SetWebcamBlock(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_BLOCK_WRITES=1` | `org.msilinux.Center.set-webcam-block` | 2026-09-07 |
| `SetFnKey(position)` | `MSI_LINUX_CENTER_ENABLE_FN_KEY_WRITES=1` | `org.msilinux.Center.set-fn-key` | 2026-09-07 |
| `SetRgbColor(zones, r, g, b)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | 2026-09-06 |
| `SetRgbPresetEffect(zones, mode, speed_cs, color_hex, wave_direction)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | partage la vérification de la couleur RGB |
| `SaveRgbState()` | `MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1` | `org.msilinux.Center.set-rgb-save` | en attente |

Remarques :

- `SetFanMode` limite `mode` aux `available_fan_modes` du pilote.
- Les appels couleur/effet RGB sont **non persistants** ; seul
  `SaveRgbState()` écrit en flash, ce qui explique son opt-in et son
  action Polkit séparés (AGENTS §24 maintient les écritures flash comme
  distinctes et plus risquées).
- Valeurs des modes d'effet RGB : 1 = steady, 2 = breathing, 3 = cycle,
  4 = wave ; `wave_direction` 0 = right-to-left, 1 = left-to-right. Le
  client envoie une seule couleur `RRGGBB` ; le démon dérive les images
  clés compagnes (cycle : +180°, wave : +120°/+240°) via
  `msi-hardware::rgb::rotate_hue`.
- Lorsqu'un opt-in est désactivé, le démon refuse avec une erreur D-Bus
  `NotSupported` au lieu d'échouer silencieusement.
- Les adresses EC brutes, chemins sysfs arbitraires, méthodes ACPI/WMI
  arbitraires et rapports HID arbitraires ne sont jamais exposés —
  uniquement des méthodes sémantiques, spécifiques à une fonctionnalité.

## Équivalents CLI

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

`msicenter` n'a jamais besoin de `sudo` (et ne doit jamais être exécuté
avec) — il communique avec le démon privilégié via D-Bus, qui applique
lui-même Polkit.

## Notes de déploiement

Le démon s'exécute en tant que root parce que les fichiers de seuil du
noyau appartiennent à root, mais son unité systemd supprime toutes les
capacités Linux dont il n'a pas besoin. Il n'expose que les fichiers de
seuil sémantiques de la batterie sélectionnée de l'ordinateur portable —
pas de chemins arbitraires ni de primitives d'écriture brutes. La
politique D-Bus n'accorde que la propriété root de
`org.msilinux.Center` ; les clients non privilégiés peuvent l'appeler,
tandis que Polkit protège les méthodes d'écriture.
