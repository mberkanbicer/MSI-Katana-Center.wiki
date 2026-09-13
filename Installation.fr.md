<p align="center">
  <sub>
    <a href="Installation">English</a> ·
    <a href="Installation.zh">简体中文</a> ·
    <a href="Installation.tr">Türkçe</a> ·
    <a href="Installation.de">Deutsch</a> ·
    <b>Français</b> ·
    <a href="Installation.sv">Svenska</a> ·
    <a href="Installation.it">Italiano</a> ·
    <a href="Installation.pt">Português</a> ·
    <a href="Installation.es">Español</a> ·
    <a href="Installation.ar">العربية</a> ·
    <a href="Installation.hi">हिन्दी</a> ·
    <a href="Installation.ja">日本語</a> ·
    <a href="Installation.ko">한국어</a>
  </sub>
</p>

# Installation

## Exigences

- Toolchain Rust (≥ 1.75)
- Qt 6 (Core, QML, Quick, DBus, QuickControls2, Widgets) + CMake ≥ 3.21
- Linux avec les modules noyau `msi-ec` et `msi_wmi_platform` pour le
  matériel réel (les chemins de lecture comme d'écriture se dégradent
  proprement en leur absence)

## Installer (recommandé)

`scripts/setup.sh install` compile le démon, la CLI et l'UI Qt en
version release, puis installe systemd, Polkit, la politique D-Bus, le
fichier desktop et (par défaut) l'autostart de session.

```bash
./scripts/setup.sh install
./scripts/setup.sh install --no-autostart
./scripts/setup.sh uninstall
```

`uninstall` ne supprime pas `~/.config/msi-linux-center`. Le préfixe
par défaut est `/usr` (modifiable avec les variables d'environnement
`PREFIX` et `SYSCONFDIR`).

### Opt-ins d'écriture par défaut

L'unité systemd fournie
([`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service))
active par défaut les opt-ins d'écriture **battery, fan-mode,
cooler-boost, RGB, webcam, webcam-block et fn-key**. **Super Battery**
et **RGB flash-save** restent désactivés. Chaque écriture reste protégée
par Polkit, limitée à une correspondance exacte du firmware et vérifiée
par relecture/rollback dans le démon, indépendamment de ces valeurs par
défaut — voir [Modèle de sécurité](Safety-Model.fr).

Si vous souhaitez un comportement entièrement en lecture seule par
défaut, modifiez le fichier d'unité (commentez ou réglez à `0` les
lignes `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES=0` pertinentes)
**avant** d'exécuter `install`. Après l'installation, l'état réel des
opt-ins du service en cours d'exécution est affiché à la fin de
`setup.sh install`, et peut toujours être revérifié avec :

```bash
grep '^Environment=MSI_LINUX_CENTER_ENABLE_'   "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
```

## Compiler depuis les sources (manuel)

```bash
cargo build --release
cd crates/msicenter-ui && cmake -S . -B build && cmake --build build -j
```

Le workflow cargo standard s'applique pour itérer sur les crates Rust :

```bash
cargo build --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
```

## Exécuter

### Avec la fixture incluse (aucun matériel requis)

```bash
./scripts/run-fixture.sh
./scripts/run-fixture.sh --json
```

La fixture utilise un faux sysroot (`MSI_LINUX_CENTER_SYSROOT`) afin de
permettre le développement et les tests sans toucher au matériel réel.

### En lecture seule sur l'ordinateur portable réel

```bash
./scripts/run-local-readonly.sh
cargo run -p msicenter-cli -- status [--json]
cargo run -p msicenter-cli -- capabilities
```

**N'exécutez pas la CLI avec sudo.** L'UI et la CLI sont toujours non
privilégiées ; les écritures privilégiées sont effectuées uniquement par
le démon après autorisation Polkit.

## Commandes d'écriture (protégées)

Voir [API D-Bus](D-Bus-API.fr) pour la liste complète des commandes et
les détails des barrières.
