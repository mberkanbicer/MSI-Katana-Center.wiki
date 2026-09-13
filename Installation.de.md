<p align="center">
  <sub>
    <a href="Installation">English</a> ·
    <a href="Installation.zh">简体中文</a> ·
    <a href="Installation.tr">Türkçe</a> ·
    <b>Deutsch</b> ·
    <a href="Installation.fr">Français</a> ·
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

## Voraussetzungen

- Rust-Toolchain (≥ 1.75)
- Qt 6 (Core, QML, Quick, DBus, QuickControls2, Widgets) + CMake ≥ 3.21
- Linux mit den Kernel-Modulen `msi-ec` und `msi_wmi_platform` für echte Hardware (sowohl Lese- als auch Schreibpfade degradieren sauber, wenn sie fehlen)

## Installation (empfohlen)

`scripts/setup.sh install` baut den Release-Daemon, die CLI und die Qt-UI und installiert anschließend systemd, Polkit, D-Bus policy, desktop file und standardmäßig den session autostart.

```bash
./scripts/setup.sh install
./scripts/setup.sh install --no-autostart
./scripts/setup.sh uninstall
```

`uninstall` löscht `~/.config/msi-linux-center` nicht. Das Standard-Präfix ist `/usr` (überschreibbar mit den Umgebungsvariablen `PREFIX` und `SYSCONFDIR`).

### Standardmäßige Schreib-Opt-ins

Die mitgelieferte systemd unit ([`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service)) aktiviert standardmäßig die Schreib-Opt-ins für **battery, fan-mode, cooler-boost, RGB, webcam, webcam-block und fn-key**. **Super Battery** und **RGB flash-save** bleiben deaktiviert. Unabhängig von diesen Standardwerten bleibt jeder Schreibzugriff im Daemon Polkit-geschützt, auf exakte Firmware abgestimmt und per Read-back/Rollback verifiziert — siehe [Sicherheitsmodell](Safety-Model.de).

Wenn Sie standardmäßig ein vollständig nur lesendes Verhalten möchten, bearbeiten Sie die Unit-Datei **vor** dem Ausführen von `install` (kommentieren Sie die relevanten `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES=0`-Zeilen aus oder setzen Sie sie auf `0`). Nach der Installation wird der tatsächliche Opt-in-Status des laufenden Dienstes am Ende von `setup.sh install` ausgegeben und kann jederzeit erneut geprüft werden mit:

```bash
grep '^Environment=MSI_LINUX_CENTER_ENABLE_'   "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
```

## Aus dem Quellcode bauen (manuell)

```bash
cargo build --release
cd crates/msicenter-ui && cmake -S . -B build && cmake --build build -j
```

Für die Arbeit an den Rust-Crates gilt der Standard-Cargo-Workflow:

```bash
cargo build --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
```

## Ausführen

### Mit der mitgelieferten Fixture (keine Hardware erforderlich)

```bash
./scripts/run-fixture.sh
./scripts/run-fixture.sh --json
```

Die Fixture verwendet ein fake sysroot (`MSI_LINUX_CENTER_SYSROOT`), sodass Sie entwickeln und testen können, ohne echte Hardware zu berühren.

### Nur lesend auf dem echten Laptop

```bash
./scripts/run-local-readonly.sh
cargo run -p msicenter-cli -- status [--json]
cargo run -p msicenter-cli -- capabilities
```

**Führen Sie die CLI nicht mit `sudo` aus.** UI und CLI sind immer unprivilegiert; privilegierte Schreibvorgänge werden ausschließlich nach Polkit-Autorisierung durch den Daemon ausgeführt.

## Schreibbefehle (abgesichert)

Die vollständige Befehlsliste und alle Details zu den Absicherungen finden Sie unter [D-Bus-API](D-Bus-API.de).
