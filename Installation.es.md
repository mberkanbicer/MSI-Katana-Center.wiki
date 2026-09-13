<p align="center">
  <sub>
    <a href="Installation">English</a> ·
    <a href="Installation.zh">简体中文</a> ·
    <a href="Installation.tr">Türkçe</a> ·
    <a href="Installation.de">Deutsch</a> ·
    <a href="Installation.fr">Français</a> ·
    <a href="Installation.sv">Svenska</a> ·
    <a href="Installation.it">Italiano</a> ·
    <a href="Installation.pt">Português</a> ·
    <b>Español</b> ·
    <a href="Installation.ar">العربية</a> ·
    <a href="Installation.hi">हिन्दी</a> ·
    <a href="Installation.ja">日本語</a> ·
    <a href="Installation.ko">한국어</a>
  </sub>
</p>

# Instalación

## Requisitos

- Toolchain de Rust (≥ 1.75)
- Qt 6 (Core, QML, Quick, DBus, QuickControls2, Widgets) + CMake ≥ 3.21
- Linux con los módulos del kernel `msi-ec` y `msi_wmi_platform` para hardware real (tanto las rutas de lectura como las de escritura se degradan de forma segura cuando faltan)

## Instalación (recomendada)

`scripts/setup.sh install` compila el daemon, la CLI y la UI de Qt en release y luego instala systemd, Polkit, la política de D-Bus, el archivo desktop y (por defecto) el autostart de sesión.

```bash
./scripts/setup.sh install
./scripts/setup.sh install --no-autostart
./scripts/setup.sh uninstall
```

`uninstall` no elimina `~/.config/msi-linux-center`. El prefijo por defecto es `/usr` (se puede sobrescribir con las variables de entorno `PREFIX` y `SYSCONFDIR`).

### Valores predeterminados de opt-in para escrituras

La unidad systemd distribuida ([`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service)) habilita por defecto los opt-ins de escritura de **battery, fan-mode, cooler-boost, RGB, webcam, webcam-block y fn-key**. **Super Battery** y **RGB flash-save** siguen desactivados. Todas las escrituras siguen estando protegidas por Polkit, limitadas a una coincidencia exacta de firmware y verificadas mediante lectura de confirmación/reversión en el daemon con independencia de estos valores predeterminados; consulta [Modelo de seguridad](Safety-Model.es).

Si quieres un comportamiento completamente de solo lectura por defecto, edita el archivo de la unidad (comenta o establece en `0` las líneas correspondientes `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES=0`) **antes** de ejecutar `install`. Después de instalar, el estado real de opt-in del servicio en ejecución se muestra al final de `setup.sh install`, y siempre se puede volver a comprobar con:

```bash
grep '^Environment=MSI_LINUX_CENTER_ENABLE_' \
  "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
```

## Compilar desde el código fuente (manual)

```bash
cargo build --release
cd crates/msicenter-ui && cmake -S . -B build && cmake --build build -j
```

El flujo de trabajo estándar de cargo se aplica para iterar sobre los crates de Rust:

```bash
cargo build --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
```

## Ejecutar

### Con la fixture incluida (no se necesita hardware)

```bash
./scripts/run-fixture.sh
./scripts/run-fixture.sh --json
```

La fixture usa un sysroot falso (`MSI_LINUX_CENTER_SYSROOT`), por lo que puedes desarrollar y probar sin tocar hardware real.

### Solo lectura en el portátil real

```bash
./scripts/run-local-readonly.sh
cargo run -p msicenter-cli -- status [--json]
cargo run -p msicenter-cli -- capabilities
```

**No ejecutes la CLI con sudo.** La UI y la CLI son siempre no privilegiadas; las escrituras privilegiadas solo las realiza el daemon después de la autorización de Polkit.

## Comandos de escritura (protegidos)

Consulta la [API de D-Bus](D-Bus-API.es) para ver la lista completa de comandos y los detalles de protección.
