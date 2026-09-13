<p align="center">
  <sub>
    <b>English</b> ·
    <a href="FAQ-and-Troubleshooting.zh">简体中文</a> ·
    <a href="FAQ-and-Troubleshooting.tr">Türkçe</a> ·
    <a href="FAQ-and-Troubleshooting.de">Deutsch</a> ·
    <a href="FAQ-and-Troubleshooting.fr">Français</a> ·
    <a href="FAQ-and-Troubleshooting.sv">Svenska</a> ·
    <a href="FAQ-and-Troubleshooting.it">Italiano</a> ·
    <a href="FAQ-and-Troubleshooting.pt">Português</a> ·
    <a href="FAQ-and-Troubleshooting.es">Español</a> ·
    <a href="FAQ-and-Troubleshooting.ar">العربية</a> ·
    <a href="FAQ-and-Troubleshooting.hi">हिन्दी</a> ·
    <a href="FAQ-and-Troubleshooting.ja">日本語</a> ·
    <a href="FAQ-and-Troubleshooting.ko">한국어</a>
  </sub>
</p>

# FAQ & Troubleshooting

## Is this safe to use on my laptop?

It's built with layered safety gates (see [Safety Model](Safety-Model)),
but hardware writes always carry some risk, and the software is only
**physically verified** on the MSI Katana 17 B13VGK
(EC `17L5EMS1.115`). On other models, writes are firmware-gated (they
simply refuse to run) unless your exact EC firmware string has also
been verified. Read-only telemetry works much more broadly. See the
[Disclaimer](Home#disclaimer).

## Why do write commands fail with `NotSupported`?

One of the required gates isn't satisfied. Check, in order:

1. Is the matching opt-in enabled on the daemon?
   ```bash
   grep '^Environment=MSI_LINUX_CENTER_ENABLE_' \
     "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
   ```
2. Does `msicenter capabilities` report the feature as supported for
   your detected device/firmware? Writes only run on an exact,
   physically verified firmware match.
3. Did the Polkit prompt appear and get approved?

## Do I need to run the CLI with `sudo`?

**No — never.** `msicenter` and the Qt UI are always unprivileged. They
talk to `msi-daemon` (which does run as root, with capabilities dropped)
over D-Bus, and the daemon itself enforces Polkit authorization for any
write. Running the CLI with `sudo` is unnecessary and unsupported.

## The write opt-ins are enabled by default now — how do I disable them?

Edit
[`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service)
before running `install`, setting the `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES`
lines you want to disable to `0`. See
[Installation](Installation#write-opt-in-defaults). Disabling an opt-in
only stops that feature's writes; read-only telemetry is unaffected.

## Can I use this without any hardware, e.g. to develop or test?

Yes — `./scripts/run-fixture.sh` runs entirely against a fake sysroot
(`MSI_LINUX_CENTER_SYSROOT`), so no real MSI hardware is required.

## My device isn't in the supported list — what happens?

You still get read-only telemetry wherever `msi-ec` exposes data; write
methods are refused because your firmware string won't match any
verified profile. Run `msicenter report` (redacts serial numbers/UUIDs)
and open an issue/discussion to help extend support — see
[Contributing](Contributing#where-to-add-device-support).

## Why is RGB flash-save a separate opt-in from RGB color/effects?

`SetRgbColor` / `SetRgbPresetEffect` are non-persistent — they take
effect immediately but are lost on reboot/power-loss, and are low risk.
`SaveRgbState()` writes to the controller's flash memory, which is
higher-risk and harder to reverse if something goes wrong mid-write, so
AGENTS.md §24 requires it to have its own opt-in
(`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) and Polkit action. It is
also still pending physical verification. See [D-Bus API](D-Bus-API).

## The daemon won't start / build fails on `hidapi`

If you're building on a distro whose packaged `hidapi`/`libhidapi-libusb`
doesn't export symbols the crate expects (seen on some Ubuntu versions),
the workspace links hidapi statically against `libusb-1.0` instead of
the distro shared library — no `libhidapi-*` runtime package is needed.
Make sure `libusb-1.0-0-dev` (or your distro's equivalent) and CMake are
installed, then rebuild with `cargo build --release`.

## Where do I report bugs or ask questions?

Open an issue on the
[GitHub repository](https://github.com/mberkanbicer/MSI-Katana-Center/issues).
Include `msicenter report` output for hardware-related issues.
