<p align="center">
  <sub>
    <a href="Installation">English</a> ·
    <a href="Installation.zh">简体中文</a> ·
    <a href="Installation.tr">Türkçe</a> ·
    <a href="Installation.de">Deutsch</a> ·
    <a href="Installation.fr">Français</a> ·
    <b>Svenska</b> ·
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

## Krav

- Rust-toolchain (≥ 1.75)
- Qt 6 (Core, QML, Quick, DBus, QuickControls2, Widgets) + CMake ≥ 3.21
- Linux med kärnmodulerna `msi-ec` och `msi_wmi_platform` för riktig
  hårdvara (både läs- och skrivvägar degraderas på ett kontrollerat sätt
  när de saknas)

## Installera (rekommenderas)

`scripts/setup.sh install` bygger release-versionen av demon, CLI och
Qt-UI och installerar därefter systemd, Polkit, D-Bus-policy,
desktopfilen och (som standard) autostart för sessionen.

```bash
./scripts/setup.sh install
./scripts/setup.sh install --no-autostart
./scripts/setup.sh uninstall
```

`uninstall` tar inte bort `~/.config/msi-linux-center`. Standardprefixet
är `/usr` (åsidosätt med miljövariablerna `PREFIX` och `SYSCONFDIR`).

### Standardopt-in för skrivningar

Den levererade systemd-enheten
([`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service))
aktiverar **battery, fan-mode, cooler-boost, RGB, webcam,
webcam-block och fn-key** som skriv-opt-in som standard. **Super
Battery** och **RGB flash-save** förblir avstängda. Varje skrivning är
fortfarande Polkit-gatead, kräver exakt firmwarematchning och verifieras
med återläsning/rollback i demonen oavsett dessa standardvärden — se
[Säkerhetsmodell](Safety-Model.sv).

Om du vill ha ett helt skrivskyddat standardläge redigerar du enhetsfilen
(kommentera bort eller sätt relevanta rader
`Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES=0` till `0`) **innan** du
kör `install`. Efter installation skrivs den faktiska opt-in-statusen
för den körande tjänsten ut i slutet av `setup.sh install`, och den kan
alltid kontrolleras igen med:

```bash
grep '^Environment=MSI_LINUX_CENTER_ENABLE_'   "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
```

## Bygg från källkod (manuellt)

```bash
cargo build --release
cd crates/msicenter-ui && cmake -S . -B build && cmake --build build -j
```

Standardflödet för cargo gäller när du itererar på Rust-crates:

```bash
cargo build --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
```

## Kör

### Mot den medföljande fixture:n (ingen hårdvara krävs)

```bash
./scripts/run-fixture.sh
./scripts/run-fixture.sh --json
```

Fixture:n använder en fake sysroot (`MSI_LINUX_CENTER_SYSROOT`) så att du
kan utveckla och testa utan att röra riktig hårdvara.

### Skrivskyddat på den riktiga bärbara datorn

```bash
./scripts/run-local-readonly.sh
cargo run -p msicenter-cli -- status [--json]
cargo run -p msicenter-cli -- capabilities
```

**Kör inte CLI:n med sudo.** UI:t och CLI:n är alltid oprivilegierade;
privilegierade skrivningar utförs endast av demonen efter Polkit-
auktorisering.

## Skrivkommandon (gateade)

Se [D-Bus-API](D-Bus-API.sv) för hela kommandolistan och detaljer om
barriärerna.
