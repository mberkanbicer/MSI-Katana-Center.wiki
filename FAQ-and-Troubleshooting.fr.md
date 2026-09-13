<p align="center">
  <sub>
    <a href="FAQ-and-Troubleshooting">English</a> ·
    <a href="FAQ-and-Troubleshooting.zh">简体中文</a> ·
    <a href="FAQ-and-Troubleshooting.tr">Türkçe</a> ·
    <a href="FAQ-and-Troubleshooting.de">Deutsch</a> ·
    <b>Français</b> ·
    <a href="FAQ-and-Troubleshooting.sv">Svenska</a> ·
    <a href="FAQ-and-Troubleshooting.it">Italiano</a> ·
    <a href="FAQ-and-Troubleshooting.pt">Português</a> ·
    <a href="FAQ-and-Troubleshooting.es">Español</a> ·
    <a href="FAQ-and-Troubleshooting.ar">العربية</a> ·
    <a href="FAQ-and-Troubleshooting.hi">हिन्दी</a> ·
    <a href="FAQ-and-Troubleshooting.ja">日本語</a> ·
    <a href="FAQ-and-Troubleshooting.ko">한국어</a>
  </sub>
</p>

# FAQ et dépannage

## Est-ce sûr à utiliser sur mon ordinateur portable ?

Le projet est construit avec des barrières de sécurité superposées (voir
[Modèle de sécurité](Safety-Model.fr)), mais les écritures matérielles
comportent toujours un certain risque, et le logiciel n'est
**physiquement vérifié** que sur le MSI Katana 17 B13VGK
(EC `17L5EMS1.115`). Sur les autres modèles, les écritures sont protégées
par le firmware (elles refusent simplement de s'exécuter) sauf si votre
chaîne exacte de firmware EC a elle aussi été vérifiée. La télémétrie en
lecture seule fonctionne beaucoup plus largement. Voir
l'[Avertissement](Home.fr#avertissement).

## Pourquoi les commandes d'écriture échouent-elles avec `NotSupported` ?

L'une des barrières requises n'est pas satisfaite. Vérifiez, dans cet
ordre :

1. L'opt-in correspondant est-il activé sur le démon ?
   ```bash
   grep '^Environment=MSI_LINUX_CENTER_ENABLE_'      "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
   ```
2. Est-ce que `msicenter capabilities` signale la fonctionnalité comme
   prise en charge pour votre appareil/firmware détecté ? Les écritures
   ne s'exécutent que sur une correspondance exacte et physiquement
   vérifiée du firmware.
3. L'invite Polkit est-elle apparue et a-t-elle été approuvée ?

## Dois-je exécuter la CLI avec `sudo` ?

**Non — jamais.** `msicenter` et l'UI Qt sont toujours non privilégiés.
Ils communiquent avec `msi-daemon` (qui, lui, s'exécute en root, avec
ses capacités supprimées) via D-Bus, et le démon applique lui-même
l'autorisation Polkit pour toute écriture. Exécuter la CLI avec `sudo`
est inutile et non pris en charge.

## Les opt-ins d'écriture sont maintenant activés par défaut — comment les désactiver ?

Modifiez
[`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service)
avant d'exécuter `install`, en réglant à `0` les lignes
`Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES` que vous souhaitez
désactiver. Voir
[Installation](Installation.fr#opt-ins-décriture-par-défaut). Désactiver
un opt-in empêche uniquement les écritures de cette fonctionnalité ; la
télémétrie en lecture seule n'est pas affectée.

## Puis-je l'utiliser sans aucun matériel, par exemple pour développer ou tester ?

Oui — `./scripts/run-fixture.sh` s'exécute entièrement sur un faux
sysroot (`MSI_LINUX_CENTER_SYSROOT`), donc aucun matériel MSI réel n'est
nécessaire.

## Mon appareil n'est pas dans la liste des appareils pris en charge — que se passe-t-il ?

Vous obtenez quand même la télémétrie en lecture seule partout où
`msi-ec` expose des données ; les méthodes d'écriture sont refusées car
votre chaîne de firmware ne correspondra à aucun profil vérifié.
Exécutez `msicenter report` (qui masque les numéros de série/UUID) et
ouvrez une issue/discussion pour aider à étendre la prise en charge —
voir [Contribution](Contributing.fr#où-ajouter-le-support-dun-nouvel-appareil).

## Pourquoi `SaveRgbState()` a-t-il son propre opt-in distinct des couleurs/effets RGB ?

`SetRgbColor` / `SetRgbPresetEffect` sont non persistants — ils prennent
effet immédiatement mais sont perdus au redémarrage/à la coupure
électrique, et présentent peu de risque. `SaveRgbState()` écrit dans la
mémoire flash du contrôleur, ce qui est plus risqué et plus difficile à
annuler si quelque chose se passe mal pendant l'écriture ; AGENTS.md §24
exige donc son propre opt-in
(`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) et sa propre action
Polkit. Sa vérification physique est également toujours en attente. Voir
[API D-Bus](D-Bus-API.fr).

## Le démon ne démarre pas / la compilation échoue sur `hidapi`

Si vous compilez sur une distribution dont le paquet `hidapi` /
`libhidapi-libusb` n'exporte pas les symboles attendus par la crate (cas
observé sur certaines versions d'Ubuntu), l'espace de travail lie
hidapi statiquement à `libusb-1.0` au lieu de la bibliothèque partagée
de la distribution — aucun paquet d'exécution `libhidapi-*` n'est
nécessaire. Assurez-vous que `libusb-1.0-0-dev` (ou l'équivalent de
votre distribution) et CMake sont installés, puis recompilez avec
`cargo build --release`.

## Où signaler des bugs ou poser des questions ?

Ouvrez une issue sur le
[dépôt GitHub](https://github.com/mberkanbicer/MSI-Katana-Center/issues).
Incluez la sortie de `msicenter report` pour les problèmes liés au
matériel.
