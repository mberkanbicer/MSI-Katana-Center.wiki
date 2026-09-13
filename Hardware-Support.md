<p align="center">
  <sub>
    <b>English</b> ·
    <a href="Hardware-Support.zh">简体中文</a> ·
    <a href="Hardware-Support.tr">Türkçe</a> ·
    <a href="Hardware-Support.de">Deutsch</a> ·
    <a href="Hardware-Support.fr">Français</a> ·
    <a href="Hardware-Support.sv">Svenska</a> ·
    <a href="Hardware-Support.it">Italiano</a> ·
    <a href="Hardware-Support.pt">Português</a> ·
    <a href="Hardware-Support.es">Español</a> ·
    <a href="Hardware-Support.ar">العربية</a> ·
    <a href="Hardware-Support.hi">हिन्दी</a> ·
    <a href="Hardware-Support.ja">日本語</a> ·
    <a href="Hardware-Support.ko">한국어</a>
  </sub>
</p>

# Hardware Support

## Supported devices

| Device | Status |
|---|---|
| MSI Katana 17 B13VGK (MS-17L5, EC `17L5EMS1.115`) | verified reference device |
| Other MSI laptops with `msi-ec` | read-only telemetry; writes gated by exact firmware match |
| Unmatched models | read-only + diagnostics report; community support via `msicenter report` |

Support tiers reported at runtime (`RuntimeCapabilities` on the D-Bus
`Device` interface): `unknown`, `documented`, `experimental`, `verified`.
Provenance for every semantic feature is recorded per-device in
`msi-device-db`, and no undocumented register is ever written.

## Phase status

| Phase | Scope | Status |
|---|---|---|
| 0 | read-only hardware reconnaissance | complete |
| 1–2 | read-only core, device database, runtime capabilities, fixture | complete |
| 3 | D-Bus daemon, systemd unit, D-Bus policy, Polkit actions | complete |
| 4 | gated semantic writes (battery thresholds, fan mode, Cooler Boost, Super Battery) | complete — physically verified 2026-09-05 |
| 5 | custom fan curves | design study only — no writes until the EC-table rollback experiment (AGENTS §35 / `docs/phase5-fan-curve-design.md`) |
| 6 | Qt/QML desktop UI | complete |
| 7 | RGB (MysticLight MS-1565) | `SetRgbColor` physically verified; effect modes implemented; flash-save implemented, physical test pending |
| 8 | scenes | complete — CLI + UI validated |
| 9 | community diagnostics | complete |
| 10 | MUX | research only — no implementation |

## Adding a new device

Device support is data-driven through `msi-device-db` (JSON profiles in
`data/devices/`). Each profile records:

- DMI match criteria (board name, etc.)
- exact EC firmware string(s) considered verified
- per-feature support tier and provenance notes
- (for RGB) the USB VID/PID and controller layout

New device profiles must follow the provenance rules in
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md) —
no register or protocol may be added purely because it appears in
another project; it must be documented or physically verified. See
[Contributing](Contributing) for the process.

## Diagnostics

`msicenter report` produces a redacted diagnostics dump — kernel version,
loaded modules, and device state — with **no serial numbers or UUIDs**,
intended for opening upstream support requests for unmatched or
partially-supported devices. See `docs/phase9-diagnostics.md`.
