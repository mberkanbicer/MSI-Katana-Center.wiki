<p align="center">
  <sub>
    <b>English</b> ·
    <a href="Installation.zh">简体中文</a> ·
    <a href="Installation.tr">Türkçe</a> ·
    <a href="Installation.de">Deutsch</a> ·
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

## Requirements

- Rust toolchain (≥ 1.75)
- Qt 6 (Core, QML, Quick, DBus, QuickControls2, Widgets) + CMake ≥ 3.21
- Linux with `msi-ec` and `msi_wmi_platform` kernel modules for real
  hardware (both read and write paths degrade gracefully when absent)

## Install (recommended)

`scripts/setup.sh install` builds the release daemon, CLI, and Qt UI,
then installs systemd, Polkit, D-Bus policy, desktop file, and (by
default) session autostart.

```bash
./scripts/setup.sh install
./scripts/setup.sh install --no-autostart
./scripts/setup.sh uninstall
```

`uninstall` does not delete `~/.config/msi-linux-center`. Prefix defaults
to `/usr` (override with the `PREFIX` and `SYSCONFDIR` environment
variables).

### Write opt-in defaults

The shipped systemd unit
([`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service))
enables the **battery, fan-mode, cooler-boost, RGB, webcam,
webcam-block, and fn-key** write opt-ins by default. **Super Battery**
and **RGB flash-save** stay off. Every write remains Polkit-gated,
exact-firmware-matched, and read-back/rollback verified in the daemon
regardless of these defaults — see [Safety Model](Safety-Model).

If you want a fully read-only default, edit the unit file (comment out
or set the relevant `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES=0`
lines) **before** running `install`. After installing, the running
service's actual opt-in state is printed at the end of `setup.sh
install`, and can always be re-checked with:

```bash
grep '^Environment=MSI_LINUX_CENTER_ENABLE_' \
  "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
```

## Build from source (manual)

```bash
cargo build --release
cd crates/msicenter-ui && cmake -S . -B build && cmake --build build -j
```

Standard cargo workflow applies for iterating on the Rust crates:

```bash
cargo build --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
```

## Run

### Against the included fixture (no hardware needed)

```bash
./scripts/run-fixture.sh
./scripts/run-fixture.sh --json
```

The fixture uses a fake sysroot (`MSI_LINUX_CENTER_SYSROOT`) so you can
develop and test without touching real hardware.

### Read-only on the real laptop

```bash
./scripts/run-local-readonly.sh
cargo run -p msicenter-cli -- status [--json]
cargo run -p msicenter-cli -- capabilities
```

**Do not run the CLI with sudo.** The UI and CLI are always
unprivileged; privileged writes are performed only by the daemon after
Polkit authorization.

## Write commands (gated)

See [D-Bus API](D-Bus-API) for the full command list and gating
details.
