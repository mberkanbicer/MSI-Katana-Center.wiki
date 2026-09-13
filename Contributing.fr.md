<p align="center">
  <sub>
    <a href="Contributing">English</a> ·
    <a href="Contributing.zh">简体中文</a> ·
    <a href="Contributing.tr">Türkçe</a> ·
    <a href="Contributing.de">Deutsch</a> ·
    <b>Français</b> ·
    <a href="Contributing.sv">Svenska</a> ·
    <a href="Contributing.it">Italiano</a> ·
    <a href="Contributing.pt">Português</a> ·
    <a href="Contributing.es">Español</a> ·
    <a href="Contributing.ar">العربية</a> ·
    <a href="Contributing.hi">हिन्दी</a> ·
    <a href="Contributing.ja">日本語</a> ·
    <a href="Contributing.ko">한국어</a>
  </sub>
</p>

# Contribution

Lisez
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
en entier avant de contribuer — c'est l'ensemble de règles principal
pour les contributeurs humains comme IA. Cette page résume les points
les plus importants pour une première PR ; elle ne remplace pas le
document complet.

## Principe fondamental

**La sécurité et la correction priment sur la vitesse de livraison des
fonctionnalités.** N'inférez pas un comportement matériel non documenté,
et n'ajoutez pas d'écritures matérielles simplement parce qu'un registre
ou un protocole apparaît dans un projet externe (par exemple des notes
de rétro-ingénierie issues de l'outil d'un autre fournisseur).

## Règles pour tout chemin d'écriture matérielle

Un nouveau chemin d'écriture, ou un chemin modifié, doit pouvoir être
fusionné uniquement s'il respecte les conditions suivantes :

1. Être **sémantique et spécifique à la fonctionnalité** — n'exposez
   jamais d'adresses EC brutes, de chemins sysfs arbitraires, de
   méthodes ACPI/WMI arbitraires ni de rapports HID arbitraires.
2. Être **protégé par le firmware** — ne s'exécuter que sur une chaîne
   de firmware exacte et vérifiée physiquement.
3. Être **en opt-in** — derrière sa propre variable d'environnement
   dédiée `MSI_LINUX_CENTER_ENABLE_*_WRITES`, jamais regroupée dans un
   opt-in existant.
4. Être **protégé par Polkit** — associé à sa propre action Polkit.
5. Disposer d'une **vérification par relecture et d'un rollback** partout
   où l'interface matérielle permet de relire la valeur (RGB, qui ne
   possède pas de chemin de relecture, utilise à la place une
   vérification visuelle — documentée comme exception, pas comme
   raccourci).
6. Être **vérifié physiquement** sur l'ordinateur portable de référence
   (ou clairement marqué comme non vérifié/expérimental) avant d'être
   présenté comme fonctionnel, avec une vérification consignée dans
   `docs/phase*-*-validation.md`.
7. Avoir sa **provenance** consignée dans le profil d'appareil
   (`msi-device-db`) — origine du registre/comportement et mode de
   confirmation.

Les PR qui ignorent l'un de ces points ne seront pas fusionnées, même si
la fonctionnalité fonctionne par ailleurs très bien.

## Interdit sans consentement préalable

- Le **code** Phase 5 custom fan curve — conception uniquement tant que
  l'expérience de rollback de table EC d'AGENTS.md §35 n'est pas
  satisfaite sur le firmware de référence.
- Activer les opt-ins `MSI_LINUX_CENTER_ENABLE_*_WRITES` ou exécuter des
  commandes d'écriture sur du matériel réel depuis un contexte
  automatisé/agent sans confirmation explicite de l'utilisateur.
- L'implémentation du MUX switching (la Phase 10 est recherche
  uniquement).

## Compiler et tester

```bash
cargo build --release
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
./scripts/run-fixture.sh          # hardware-free dev/test via fake sysroot
./scripts/run-local-readonly.sh   # read-only on real hardware
```

UI Qt :

```bash
cmake -S crates/msicenter-ui -B crates/msicenter-ui/build
cmake --build crates/msicenter-ui/build -j
```

La CI (`.github/workflows/ci.yml`) exécute `cargo test` et clippy à
chaque push/PR — gardez les deux au vert.

## Conventions de commit

Préfixez les commits avec la zone concernée :

- `feat:` — nouvelles fonctionnalités
- `fix:` — corrections de bugs
- `docs:` — documentation (README, docs adjacentes au wiki, commentaires)
- `ui:` — changements d'UI Qt/QML
- `rgb:` — changements spécifiques à RGB/MysticLight
- `scripts:` — scripts d'installation, de build et de développement
- `packaging:` — unités systemd, politique Polkit, politique D-Bus,
  métadonnées deb/rpm

## Où ajouter le support d'un nouvel appareil

Les nouveaux profils d'appareil résident dans `data/devices/`
(`msi-device-db`). Chaque profil nécessite des critères de
correspondance DMI, une ou plusieurs chaînes exactes de firmware
vérifié, un niveau de prise en charge par fonctionnalité et des notes de
provenance. Voir
[Prise en charge matérielle](Hardware-Support.fr#ajouter-la-prise-en-charge-dun-nouvel-appareil).

## Obtenir de l'aide

Ouvrez une issue avec la sortie de `msicenter report` (sans numéros de
série inclus) pour les questions de prise en charge matérielle, ou
lancez une discussion pour les questions de conception avant d'écrire du
code touchant à un nouveau chemin d'écriture.
