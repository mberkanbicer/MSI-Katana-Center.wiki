<p align="center">
  <sub>
    <b>English</b> ·
    <a href="Contributing.zh">简体中文</a> ·
    <a href="Contributing.tr">Türkçe</a> ·
    <a href="Contributing.de">Deutsch</a> ·
    <a href="Contributing.fr">Français</a> ·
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

# Contributing

Read
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
in full before contributing — it is the primary rule set for both human
and AI contributors. This page summarizes the parts that matter most for
a first PR; it does not replace the full document.

## Core principle

**Safety and correctness take precedence over feature velocity.** Do not
infer undocumented hardware behavior, and do not add hardware writes
merely because a register or protocol appears in an external project
(e.g. reverse-engineering notes from another vendor's tool).

## Rules for any hardware write path

A new or changed write path must, before it can be merged:

1. Be **semantic and feature-specific** — never expose raw EC addresses,
   arbitrary sysfs paths, arbitrary ACPI/WMI methods, or arbitrary HID
   reports.
2. Be **firmware-gated** — only run against an exact, physically
   verified firmware string.
3. Be **opt-in** — behind its own dedicated
   `MSI_LINUX_CENTER_ENABLE_*_WRITES` environment variable, never bundled
   into an existing opt-in.
4. Be **Polkit-gated** — mapped to its own Polkit action.
5. Have **read-back verification and rollback** wherever the hardware
   interface supports reading the value back (RGB, which has no
   read-back path, uses visual verification instead — documented as an
   exception, not a shortcut).
6. Be **physically verified** on the reference laptop (or clearly marked
   as unverified/experimental) before being claimed as working, with the
   verification recorded in `docs/phase*-*-validation.md`.
7. Have **provenance** recorded in the device profile (`msi-device-db`)
   — where the register/behavior came from and how it was confirmed.

PRs that skip any of these will not be merged, regardless of how well
the feature otherwise works.

## Forbidden without prior consent

- Phase 5 custom fan curve **code** — design-only until the EC-table
  rollback experiment in AGENTS.md §35 is satisfied on the reference
  firmware.
- Enabling `MSI_LINUX_CENTER_ENABLE_*_WRITES` opt-ins or running write
  commands against real hardware from an automated/agent context without
  the user's explicit confirmation.
- MUX switching implementation (Phase 10 is research-only).

## Build & test

```bash
cargo build --release
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
./scripts/run-fixture.sh          # hardware-free dev/test via fake sysroot
./scripts/run-local-readonly.sh   # read-only on real hardware
```

Qt UI:

```bash
cmake -S crates/msicenter-ui -B crates/msicenter-ui/build
cmake --build crates/msicenter-ui/build -j
```

CI (`.github/workflows/ci.yml`) runs `cargo test` and clippy on every
push/PR — keep both green.

## Commit conventions

Prefix commits with the area they touch:

- `feat:` — new functionality
- `fix:` — bug fixes
- `docs:` — documentation (README, wiki-adjacent docs, comments)
- `ui:` — Qt/QML UI changes
- `rgb:` — RGB/MysticLight-specific changes
- `scripts:` — install/build/dev scripts
- `packaging:` — systemd units, Polkit policy, D-Bus policy, deb/rpm
  metadata

## Where to add device support

New device profiles live in `data/devices/` (`msi-device-db`). Each
profile needs DMI match criteria, exact verified firmware string(s), a
per-feature support tier, and provenance notes. See
[Hardware Support](Hardware-Support#adding-a-new-device).

## Getting help

Open an issue with the output of `msicenter report` (no serial numbers
included) for hardware-support questions, or start a discussion for
design questions before writing code for anything touching a new write
path.
