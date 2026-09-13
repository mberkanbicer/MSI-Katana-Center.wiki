<p align="center">
  <sub>
    <a href="Home">English</a> ·
    <a href="Home.zh">简体中文</a> ·
    <a href="Home.tr">Türkçe</a> ·
    <a href="Home.de">Deutsch</a> ·
    <b>Français</b> ·
    <a href="Home.sv">Svenska</a> ·
    <a href="Home.it">Italiano</a> ·
    <a href="Home.pt">Português</a> ·
    <a href="Home.es">Español</a> ·
    <a href="Home.ar">العربية</a> ·
    <a href="Home.hi">हिन्दी</a> ·
    <a href="Home.ja">日本語</a> ·
    <a href="Home.ko">한국어</a>
  </sub>
</p>

# MSI Katana Center

Plateforme de gestion matérielle open source, native pour Linux, pour les
ordinateurs portables MSI. Développée avec le **MSI Katana 17 B13VGK**
(carte mère MS-17L5, EC `17L5EMS1.115`) comme appareil de référence.
Cœur en Rust, démon D-Bus, client bureau Qt/QML.

Chaque écriture matérielle est soumise à une barrière de firmware, une
autorisation Polkit, une activation explicite par fonctionnalité, une
vérification par relecture, et n'est activée qu'après vérification
physique sur l'ordinateur portable de référence. Voir le
[Modèle de sécurité](Safety-Model.fr) et
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
pour l'ensemble des règles.

## Contenu du wiki

- **[Installation](Installation.fr)** — étapes de compilation et d'installation, exigences, exécution avec la fixture
- **[Modèle de sécurité](Safety-Model.fr)** — les six barrières d'écriture et les valeurs par défaut actuelles des opt-ins
- **[Prise en charge matérielle](Hardware-Support.fr)** — appareils pris en charge et état des phases
- **[API D-Bus](D-Bus-API.fr)** — interfaces, méthodes et commandes d'écriture CLI
- **[Contribution](Contributing.fr)** — règles pour ajouter des écritures matérielles, conventions de commit
- **[FAQ et dépannage](FAQ-and-Troubleshooting.fr)** — questions et problèmes courants

## Qu'est-ce que c'est ?

Un Center de bureau et une CLI qui lisent l'état EC du profil et du mode
de ventilation, les températures, les RPM et l'état de la batterie — et,
lorsqu'ils sont activés explicitement, appliquent un petit ensemble
d'écritures vérifiées : seuils de charge, mode de ventilation, Cooler
Boost, Super Battery, webcam/touches Fn et RGB MysticLight.

## Fonctionnalités

- **Télémétrie en lecture seule** — profils EC et modes de ventilation,
  températures CPU/GPU, température/charge par cœur, température/charge
  par GPU, niveaux de ventilation et RPM réels, état de la batterie et
  seuils de charge, rapport des capacités à l'exécution
- **Écritures vérifiées et protégées** — seuils de charge de la batterie,
  mode de ventilation, Cooler Boost, Super Battery, webcam/webcam-block,
  inversion des touches Fn/Win
- **RGB du clavier** — couleur fixe et effets MysticLight MS-1565
  (breathing, cycle, wave), non persistants par défaut ; enregistrement
  flash derrière un opt-in séparé
- **Scènes** — ensembles nommés d'écritures protégées, avec
  application/import/export via CLI et UI, exemples de départ
  (Quiet / Cool / Battery saver / Gaming lights), automatisation
  facultative au démarrage/au passage secteur-batterie/au niveau de
  batterie/à l'horaire (tout en opt-in, tout géré par l'UI)
- **Zone de notification** — info-bulle temps/RPM en direct, actions
  rapides, raccourcis clavier (Ctrl+Shift+C/B/L/P)
- **Interface bureau** — sept pages (Overview, Cooling, Power, Battery,
  Keyboard RGB, Scenes, Diagnostics)
- **Diagnostics communautaires** — `msicenter report` sans numéros de
  série pour les demandes d'assistance en amont
- **Fixture faux sysroot** — développement et tests sans matériel via
  `MSI_LINUX_CENTER_SYSROOT`

## Structure du dépôt

Espace de travail Rust (MSRV 1.75) : `msi-core`, `msi-device-db`,
`msi-hardware`, `msi-dbus`, `msi-daemon`, `msicenter-cli`, plus un
client bureau Qt 6 / QML dans `crates/msicenter-ui` (CMake, pas membre
 de l'espace de travail Cargo). L'IPC est le D-Bus `org.msilinux.Center` ;
les écritures privilégiées résident uniquement dans le démon.

## Licence

Double licence MIT ou Apache-2.0, à votre choix.

## Avertissement

Ce logiciel contrôle le matériel de l'ordinateur portable via
l'embedded controller (EC), les interfaces de charge de la batterie et
un contrôleur RGB USB HID. Des écritures incorrectes sur ces interfaces
peuvent provoquer de l'instabilité, des problèmes thermiques, une
réduction de la durée de vie de la batterie, une perte de données ou des
dommages matériels/firmware. Fourni « tel quel », sans garantie d'aucune
sorte. Voir la
[section Disclaimer du README](https://github.com/mberkanbicer/MSI-Katana-Center#disclaimer--use-at-your-own-risk)
pour le texte complet. **Vous êtes seul responsable de toutes les
conséquences liées à l'utilisation de ce logiciel.**
