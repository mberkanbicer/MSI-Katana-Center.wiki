<p align="center">
  <sub>
    <a href="Installation">English</a> ·
    <a href="Installation.zh">简体中文</a> ·
    <a href="Installation.tr">Türkçe</a> ·
    <a href="Installation.de">Deutsch</a> ·
    <a href="Installation.fr">Français</a> ·
    <a href="Installation.sv">Svenska</a> ·
    <b>Italiano</b> ·
    <a href="Installation.pt">Português</a> ·
    <a href="Installation.es">Español</a> ·
    <a href="Installation.ar">العربية</a> ·
    <a href="Installation.hi">हिन्दी</a> ·
    <a href="Installation.ja">日本語</a> ·
    <a href="Installation.ko">한국어</a>
  </sub>
</p>

# Installazione

## Requisiti

- Toolchain Rust (≥ 1.75)
- Qt 6 (Core, QML, Quick, DBus, QuickControls2, Widgets) + CMake ≥ 3.21
- Linux con i moduli kernel `msi-ec` e `msi_wmi_platform` per hardware
  reale (sia i percorsi di lettura sia quelli di scrittura degradano in
  modo controllato quando non presenti)

## Installazione (consigliata)

`scripts/setup.sh install` compila daemon, CLI e UI Qt in modalità
release, quindi installa systemd, Polkit, policy D-Bus, file desktop e
(per impostazione predefinita) autostart di sessione.

```bash
./scripts/setup.sh install
./scripts/setup.sh install --no-autostart
./scripts/setup.sh uninstall
```

`uninstall` non elimina `~/.config/msi-linux-center`. Il prefisso
predefinito è `/usr` (sovrascrivibile con le variabili d'ambiente
`PREFIX` e `SYSCONFDIR`).

### Opt-in di scrittura predefiniti

L'unità systemd distribuita
([`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service))
abilita per impostazione predefinita gli opt-in di scrittura **battery,
fan-mode, cooler-boost, RGB, webcam, webcam-block e fn-key**.
**Super Battery** e **RGB flash-save** restano disattivati. Ogni
scrittura rimane protetta da Polkit, vincolata alla corrispondenza
esatta del firmware e verificata tramite read-back/rollback nel daemon,
a prescindere da questi valori predefiniti — vedere
[Modello di sicurezza](Safety-Model.it).

Se si desidera un comportamento predefinito completamente in sola
lettura, modificare il file di unità (commentando o impostando a `0` le
relative righe `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES=0`)
**prima** di eseguire `install`. Dopo l'installazione, lo stato reale
degli opt-in del servizio in esecuzione viene stampato al termine di
`setup.sh install` e può sempre essere ricontrollato con:

```bash
grep '^Environment=MSI_LINUX_CENTER_ENABLE_'   "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
```

## Build dai sorgenti (manuale)

```bash
cargo build --release
cd crates/msicenter-ui && cmake -S . -B build && cmake --build build -j
```

Per iterare sulle crate Rust si applica il normale workflow cargo:

```bash
cargo build --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
```

## Esecuzione

### Contro la fixture inclusa (nessun hardware necessario)

```bash
./scripts/run-fixture.sh
./scripts/run-fixture.sh --json
```

La fixture usa un fake sysroot (`MSI_LINUX_CENTER_SYSROOT`) così da
consentire sviluppo e test senza toccare hardware reale.

### In sola lettura sul laptop reale

```bash
./scripts/run-local-readonly.sh
cargo run -p msicenter-cli -- status [--json]
cargo run -p msicenter-cli -- capabilities
```

**Non eseguire la CLI con sudo.** UI e CLI sono sempre non privilegiate;
le scritture privilegiate vengono eseguite solo dal daemon dopo
l'autorizzazione Polkit.

## Comandi di scrittura (gateati)

Vedere [API D-Bus](D-Bus-API.it) per l'elenco completo dei comandi e i
dettagli dei gate.
