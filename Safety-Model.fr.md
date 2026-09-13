<p align="center">
  <sub>
    <a href="Safety-Model">English</a> ·
    <a href="Safety-Model.zh">简体中文</a> ·
    <a href="Safety-Model.tr">Türkçe</a> ·
    <a href="Safety-Model.de">Deutsch</a> ·
    <b>Français</b> ·
    <a href="Safety-Model.sv">Svenska</a> ·
    <a href="Safety-Model.it">Italiano</a> ·
    <a href="Safety-Model.pt">Português</a> ·
    <a href="Safety-Model.es">Español</a> ·
    <a href="Safety-Model.ar">العربية</a> ·
    <a href="Safety-Model.hi">हिन्दी</a> ·
    <a href="Safety-Model.ja">日本語</a> ·
    <a href="Safety-Model.ko">한국어</a>
  </sub>
</p>

# Modèle de sécurité

MSI Katana Center contrôle le matériel via l'embedded controller (EC),
les interfaces de batterie Linux `power_supply` et un contrôleur RGB USB
HID. Chaque chemin d'écriture traverse six barrières superposées avant
de toucher au matériel.

1. **Barrière de firmware** — les écritures ne s'exécutent que lorsque
   le firmware EC de l'appareil correspond exactement à une chaîne de
   firmware vérifiée physiquement (`17L5EMS1.115` sur l'appareil de
   référence).
2. **Barrière d'opt-in** — chaque famille d'écriture est derrière sa
   propre variable d'environnement du démon, par fonctionnalité.
   L'unité systemd fournie active par défaut battery, fan-mode,
   cooler-boost, RGB, webcam, webcam-block et fn-key (Super Battery et
   RGB flash-save restent désactivés). Voir
   [Installation](Installation.fr#opt-ins-décriture-par-défaut) pour
   savoir comment modifier cela.
3. **Barrière Polkit** — chaque méthode d'écriture D-Bus est associée à
   sa propre action Polkit ; le démon exige une autorisation avant
   d'écrire.
4. **Vérification par relecture** — les écritures EC et batterie sont
   relues après application et comparées à la valeur demandée ; les
   écritures échouées ou divergentes reviennent à l'état précédent.
5. **Vérification physique** — un chemin d'écriture n'est publié qu'après
   avoir été exercé sur l'ordinateur portable de référence et après
   consignation du résultat dans `docs/phase4-*-validation.md` et les
   documents de conception associés.
6. **Pas de suppositions** — les registres non documentés ne sont jamais
   écrits ; la provenance de chaque fonctionnalité matérielle est
   consignée dans le profil d'appareil (`msi-device-db`).

## Frontière de confiance

- L'UI Qt/QML et la CLI (`msicenter`) sont **toujours non
  privilégiées**. Ne les exécutez jamais avec `sudo`.
- `msi-daemon` s'exécute en tant que root (les fichiers de seuil du
  noyau appartiennent à root) mais son unité systemd supprime toutes les
  capacités Linux dont il n'a pas besoin.
- Les barrières de firmware, la validation des bornes, les contrôles de
  relecture et de rollback résident tous dans le démon — jamais dans
  l'UI ou la CLI — afin que la frontière de confiance ne puisse pas être
  contournée par un client compromis ou bogué.
- La politique D-Bus n'accorde que la propriété root de
  `org.msilinux.Center` ; les clients non privilégiés peuvent l'appeler,
  tandis que Polkit protège chaque méthode d'écriture individuellement.

## Processus de rollback

Chaque fonction d'écriture protégée de `msi-hardware` suit le même
schéma :

1. Lire la valeur précédente.
2. Écrire la nouvelle valeur. En cas d'échec d'E/S, tenter un rollback
   vers la valeur précédente et renvoyer une erreur (en distinguant un
   rollback propre d'un rollback échoué).
3. Relire la valeur appliquée.
4. Comparer avec la valeur demandée. En cas de divergence, tenter un
   rollback et renvoyer une erreur de vérification.

Cela s'applique aux seuils de batterie, au mode de ventilation, à
Cooler Boost, à Super Battery, à la webcam, à webcam-block et aux
écritures Fn/Win. Les écritures RGB utilisent à la place un modèle de
vérification visuelle (aucune relecture n'existe sur le périphérique USB
HID), avec **aucun flash-save** tant que l'opt-in flash RGB séparé, à
plus haut risque, n'est pas activé.

## Travail différé / interdit

- **Phase 5 custom fan curves** : le code est **interdit** tant qu'une
  expérience de rollback de table EC soumise à consentement n'est pas
  consignée (voir `docs/phase5-fan-curve-design.md` et AGENTS.md §35).
  Conception uniquement — aucune implémentation.
- **RGB flash-save** : implémenté mais protégé derrière son propre
  opt-in (`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) et sa propre
  action Polkit (`org.msilinux.Center.set-rgb-save`) ; la vérification
  physique est toujours en attente.
- **MUX switching (Phase 10)** : recherche uniquement, aucune
  implémentation. Voir `docs/deferred-features-research.md`.

## Avertissement

Ce logiciel contrôle le matériel de l'ordinateur portable via
l'embedded controller (EC), les interfaces de charge de la batterie et
un contrôleur RGB USB HID. Des écritures incorrectes sur ces interfaces
peuvent provoquer de l'instabilité, des problèmes thermiques, une
réduction de la durée de vie de la batterie, une perte de données ou des
dommages matériels/firmware.

Ce projet est fourni « tel quel », sans garantie d'aucune sorte,
expresse ou implicite. Les auteurs et contributeurs déclinent toute
responsabilité pour tout dommage, perte de données ou dysfonctionnement
résultant de l'utilisation de ce logiciel — y compris des dommages à
votre ordinateur portable, à la batterie, au clavier ou à tout autre
matériel.

Les mesures d'atténuation ci-dessus (barrière de firmware, opt-ins par
fonctionnalité, autorisation Polkit, vérification par relecture,
vérification physique sur l'appareil de référence) réduisent le risque
sans l'éliminer. Ce sont des mesures d'ingénierie prises au mieux, pas
des garanties.

- Le comportement n'est physiquement vérifié que sur le **MSI Katana 17
  B13VGK** (EC `17L5EMS1.115`) ; les autres modèles sont protégés mais
  non vérifiés.
- N'utilisez pas ce logiciel sur un ordinateur portable que vous ne
  pouvez pas vous permettre d'endommager, et n'activez jamais les
  opt-ins d'écriture sur un matériel critique.
- En cas de doute, utilisez uniquement les fonctionnalités de
  télémétrie en lecture seule.

**Soyez prudent. Vous êtes seul responsable de toutes les conséquences
liées à l'utilisation de ce logiciel.**
