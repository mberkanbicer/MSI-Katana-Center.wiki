<p align="center">
  <sub>
    <a href="Hardware-Support">English</a> ·
    <a href="Hardware-Support.zh">简体中文</a> ·
    <a href="Hardware-Support.tr">Türkçe</a> ·
    <a href="Hardware-Support.de">Deutsch</a> ·
    <b>Français</b> ·
    <a href="Hardware-Support.sv">Svenska</a> ·
    <a href="Hardware-Support.it">Italiano</a> ·
    <a href="Hardware-Support.pt">Português</a> ·
    <a href="Hardware-Support.es">Español</a> ·
    <a href="Hardware-Support.ar">العربية</a> ·
    <a href="Hardware-Support.hi">हिन्दी</a> ·
    <a href="Hardware-Support.ja">日本語</a> ·
    <a href="Hardware-Support.ko">한국어</a>
  </sub>
</p>

# Prise en charge matérielle

## Appareils pris en charge

| Appareil | Statut |
|---|---|
| MSI Katana 17 B13VGK (MS-17L5, EC `17L5EMS1.115`) | appareil de référence vérifié |
| Autres ordinateurs portables MSI avec `msi-ec` | télémétrie en lecture seule ; écritures protégées par correspondance exacte du firmware |
| Modèles non correspondants | lecture seule + rapport de diagnostic ; prise en charge communautaire via `msicenter report` |

Les niveaux de prise en charge rapportés à l'exécution
(`RuntimeCapabilities` sur l'interface D-Bus `Device`) sont : `unknown`,
`documented`, `experimental`, `verified`. La provenance de chaque
fonctionnalité sémantique est enregistrée par appareil dans
`msi-device-db`, et aucun registre non documenté n'est jamais écrit.

## État des phases

| Phase | Portée | Statut |
|---|---|---|
| 0 | reconnaissance matérielle en lecture seule | terminée |
| 1–2 | cœur en lecture seule, base d'appareils, capacités à l'exécution, fixture | terminées |
| 3 | démon D-Bus, unité systemd, politique D-Bus, actions Polkit | terminée |
| 4 | écritures sémantiques protégées (seuils de batterie, mode de ventilation, Cooler Boost, Super Battery) | terminée — vérifiée physiquement le 2026-09-05 |
| 5 | custom fan curves | étude de conception uniquement — aucune écriture avant l'expérience de rollback de table EC (AGENTS §35 / `docs/phase5-fan-curve-design.md`) |
| 6 | interface bureau Qt/QML | terminée |
| 7 | RGB (MysticLight MS-1565) | `SetRgbColor` vérifié physiquement ; modes d'effet implémentés ; flash-save implémenté, test physique en attente |
| 8 | scènes | terminée — CLI + UI validées |
| 9 | diagnostics communautaires | terminée |
| 10 | MUX | recherche uniquement — aucune implémentation |

## Ajouter la prise en charge d'un nouvel appareil

La prise en charge des appareils est pilotée par les données via
`msi-device-db` (profils JSON dans `data/devices/`). Chaque profil
consigne :

- les critères de correspondance DMI (nom de carte, etc.)
- la ou les chaînes exactes de firmware EC considérées comme vérifiées
- le niveau de prise en charge par fonctionnalité et les notes de provenance
- (pour le RGB) le VID/PID USB et la disposition du contrôleur

Les nouveaux profils d'appareil doivent suivre les règles de provenance
de
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
— aucun registre ni protocole ne peut être ajouté simplement parce qu'il
apparaît dans un autre projet ; il doit être documenté ou vérifié
physiquement. Voir [Contribution](Contributing.fr) pour la procédure.

## Diagnostics

`msicenter report` produit un dump de diagnostics expurgé — version du
noyau, modules chargés et état de l'appareil — **sans numéros de série
ni UUID**, destiné à l'ouverture de demandes d'assistance en amont pour
les appareils non correspondants ou partiellement pris en charge. Voir
`docs/phase9-diagnostics.md`.
