<p align="center">
  <sub>
    <b>English</b> ·
    <a href="Safety-Model.zh">简体中文</a> ·
    <a href="Safety-Model.tr">Türkçe</a> ·
    <a href="Safety-Model.de">Deutsch</a> ·
    <a href="Safety-Model.fr">Français</a> ·
    <a href="Safety-Model.sv">Svenska</a> ·
    <a href="Safety-Model.it">Italiano</a> ·
    <a href="Safety-Model.pt">Português</a> ·
    <a href="Safety-Model.es">Español</a> ·
    <a href="Safety-Model.ar">العربية</a> ·
    <a href="Safety-Model.hi">हिन्दी</a> ·
    <a href="Safety-Model.ja">日本語</a> ·
    <a href="Safety-Model.ko">한국어</a>
  </sub>
</p>

# Safety Model

MSI Katana Center controls hardware through the embedded controller
(EC), Linux `power_supply` battery interfaces, and a USB HID RGB
controller. Every write path goes through six layered gates before it
touches hardware.

1. **Firmware gate** — writes only run when the device's EC firmware
   exactly matches a physically verified firmware string
   (`17L5EMS1.115` on the reference device).
2. **Opt-in gate** — every write family is behind its own per-feature
   daemon environment variable. The shipped systemd unit enables
   battery, fan-mode, cooler-boost, RGB, webcam, webcam-block, and
   fn-key by default (Super Battery and RGB flash-save stay off). See
   [Installation](Installation#write-opt-in-defaults) for how to change
   this.
3. **Polkit gate** — every D-Bus write method maps to its own Polkit
   action; the daemon requires authorization before writing.
4. **Read-back verification** — EC and battery writes are read back
   after being applied and compared against the requested value; failed
   or mismatched writes roll back to the previous state.
5. **Physical verification** — a write path ships only after it has
   been exercised on the reference laptop and the result recorded in
   `docs/phase4-*-validation.md` and related design docs.
6. **No guessing** — undocumented registers are never written;
   provenance for every hardware feature is recorded in the device
   profile (`msi-device-db`).

## Trust boundary

- The Qt/QML UI and the CLI (`msicenter`) are **always unprivileged**.
  Never run them with `sudo`.
- `msi-daemon` runs as root (kernel threshold files are root-owned) but
  its systemd unit drops all Linux capabilities it doesn't need.
- Firmware gates, bounds validation, read-back, and rollback checks all
  live in the daemon — never in the UI or CLI — so the trust boundary
  can't be bypassed by a compromised or buggy client.
- The D-Bus policy grants only root ownership of `org.msilinux.Center`;
  unprivileged clients may call it, while Polkit protects every write
  method individually.

## Rollback pattern

Every gated write function in `msi-hardware` follows the same pattern:

1. Read the previous value.
2. Write the new value. On I/O failure, attempt to roll back to the
   previous value and return an error (distinguishing a clean rollback
   from a failed rollback).
3. Read back the applied value.
4. Compare against the requested value. On mismatch, attempt rollback
   and return a verification error.

This applies to battery thresholds, fan mode, Cooler Boost, Super
Battery, webcam, webcam-block, and Fn/Win key writes. RGB writes use a
visual-verification model instead (no read-back exists on the USB HID
device), with **no flash-save** unless the separate, higher-risk RGB
flash opt-in is enabled.

## Deferred / forbidden work

- **Phase 5 custom fan curves**: code is **forbidden** until a
  consent-gated EC table rollback experiment is recorded (see
  `docs/phase5-fan-curve-design.md` and AGENTS.md §35). Design only —
  no implementation.
- **RGB flash-save**: implemented but gated behind its own opt-in
  (`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) and Polkit action
  (`org.msilinux.Center.set-rgb-save`); physical verification is still
  pending.
- **MUX switching (Phase 10)**: research only, no implementation. See
  `docs/deferred-features-research.md`.

## Disclaimer

This software controls laptop hardware through the embedded controller
(EC), battery charge interfaces, and a USB HID RGB controller. Incorrect
writes to these interfaces can cause instability, thermal problems,
reduced battery life, data loss, or hardware/firmware damage.

This project is provided "as is", without warranty of any kind, express
or implied. The authors and contributors accept no liability whatsoever
for any damage, data loss, or malfunction arising from the use of this
software — including damage to your laptop, battery, keyboard, or any
other hardware.

The mitigations above (firmware gating, per-feature opt-ins, Polkit
authorization, read-back verification, physical verification on the
reference device) reduce risk but do not eliminate it. They are
best-effort engineering measures, not guarantees.

- Behavior is physically verified on the **MSI Katana 17 B13VGK**
  (EC `17L5EMS1.115`) only; other models are gated but unverified.
- Do not use this software on a laptop you cannot afford to damage, and
  never enable write opt-ins on critical hardware.
- If you are unsure, use the read-only telemetry features only.

**Be careful. You are solely responsible for any consequences of using
this software.**
