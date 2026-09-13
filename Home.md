<p align="center">
  <sub>
    <b>English</b> ·
    <a href="Home.zh">简体中文</a> ·
    <a href="Home.tr">Türkçe</a> ·
    <a href="Home.de">Deutsch</a> ·
    <a href="Home.fr">Français</a> ·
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

Linux-native, open-source hardware management for MSI laptops. Developed
against the **MSI Katana 17 B13VGK** (board MS-17L5, EC `17L5EMS1.115`) as
the reference device. Rust core, D-Bus daemon, Qt/QML desktop client.

Every hardware write is firmware-gated, Polkit-authorized, opt-in per
feature, read-back-verified, and only enabled after physical verification
on the reference laptop. See [Safety Model](Safety-Model) and
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
for the full rules.

## Wiki contents

- **[Installation](Installation)** — build/install steps, requirements, running against the fixture
- **[Safety Model](Safety-Model)** — the six write gates and current opt-in defaults
- **[Hardware Support](Hardware-Support)** — supported devices and phase status
- **[D-Bus API](D-Bus-API)** — interfaces, methods, and CLI write commands
- **[Contributing](Contributing)** — rules for adding hardware writes, commit conventions
- **[FAQ & Troubleshooting](FAQ-and-Troubleshooting)** — common questions and issues

## What it is

A desktop Center and CLI that read EC shift/fan state, temperatures, RPM,
and battery status — and, when opted in, apply a small set of verified
writes: charge thresholds, fan mode, Cooler Boost, Super Battery,
webcam/Fn keys, and MysticLight RGB.

## Features

- **Read-only telemetry** — EC shift/fan modes, CPU/GPU temperatures,
  per-core temperature/load, per-GPU temperature/load, fan levels and
  real RPM, battery status and charge thresholds, runtime capability
  reporting
- **Gated, verified writes** — battery charge thresholds, fan mode,
  Cooler Boost, Super Battery, webcam/webcam-block, Fn/Win key swap
- **Keyboard RGB** — MysticLight MS-1565 steady color and effects
  (breathing, cycle, wave), non-persistent by default; flash-save behind
  a separate opt-in
- **Scenes** — named bundles of the gated writes, with CLI and UI
  apply/import/export, starter examples (Quiet / Cool / Battery saver /
  Gaming lights), optional startup/AC-battery/battery-level/schedule
  automation (all opt-in, all UI-owned)
- **System tray** — live temps/RPM tooltip, quick actions, keyboard
  shortcuts (Ctrl+Shift+C/B/L/P)
- **Desktop UI** — seven pages (Overview, Cooling, Power, Battery,
  Keyboard RGB, Scenes, Diagnostics)
- **Community diagnostics** — `msicenter report` with no serial numbers
  for upstream support requests
- **Fake-sysroot fixture** — hardware-free development and testing via
  `MSI_LINUX_CENTER_SYSROOT`

## Repository layout

Rust workspace (MSRV 1.75): `msi-core`, `msi-device-db`, `msi-hardware`,
`msi-dbus`, `msi-daemon`, `msicenter-cli`, plus a Qt 6 / QML desktop
client in `crates/msicenter-ui` (CMake, not a Cargo workspace member).
IPC is D-Bus `org.msilinux.Center`; privileged writes live only in the
daemon.

## License

Dual-licensed under MIT or Apache-2.0, at your option.

## Disclaimer

This software controls laptop hardware through the embedded controller
(EC), battery charge interfaces, and a USB HID RGB controller. Incorrect
writes to these interfaces can cause instability, thermal problems,
reduced battery life, data loss, or hardware/firmware damage. Provided
"as is", without warranty of any kind. See the README's
[Disclaimer section](https://github.com/mberkanbicer/MSI-Katana-Center#disclaimer--use-at-your-own-risk)
for the full text. **You are solely responsible for any consequences of
using this software.**
