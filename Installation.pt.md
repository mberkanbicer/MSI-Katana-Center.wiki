<p align="center">
  <sub>
    <a href="Installation">English</a> ·
    <a href="Installation.zh">简体中文</a> ·
    <a href="Installation.tr">Türkçe</a> ·
    <a href="Installation.de">Deutsch</a> ·
    <a href="Installation.fr">Français</a> ·
    <a href="Installation.sv">Svenska</a> ·
    <a href="Installation.it">Italiano</a> ·
    <b>Português</b> ·
    <a href="Installation.es">Español</a> ·
    <a href="Installation.ar">العربية</a> ·
    <a href="Installation.hi">हिन्दी</a> ·
    <a href="Installation.ja">日本語</a> ·
    <a href="Installation.ko">한국어</a>
  </sub>
</p>

# Instalação

## Requisitos

- Toolchain Rust (≥ 1.75)
- Qt 6 (Core, QML, Quick, DBus, QuickControls2, Widgets) + CMake ≥ 3.21
- Linux com os módulos de kernel `msi-ec` e `msi_wmi_platform` para hardware real (os caminhos de leitura e gravação se degradam com segurança quando estão ausentes)

## Instalação (recomendada)

`scripts/setup.sh install` compila o daemon, a CLI e a UI Qt em modo release e depois instala systemd, Polkit, política D-Bus, arquivo desktop e (por padrão) autostart da sessão.

```bash
./scripts/setup.sh install
./scripts/setup.sh install --no-autostart
./scripts/setup.sh uninstall
```

`uninstall` não exclui `~/.config/msi-linux-center`. O prefixo padrão é `/usr` (substituível com as variáveis de ambiente `PREFIX` e `SYSCONFDIR`).

### Padrões de opt-in de gravação

A unidade systemd fornecida ([`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service)) habilita por padrão os opt-ins de gravação de **battery, fan-mode, cooler-boost, RGB, webcam, webcam-block e fn-key**. **Super Battery** e **RGB flash-save** permanecem desativados. Toda gravação continua protegida por Polkit, vinculada a correspondência exata de firmware e verificada por leitura de retorno/reversão no daemon independentemente desses padrões — consulte [Modelo de segurança](Safety-Model.pt).

Se você quiser um padrão totalmente somente leitura, edite o arquivo da unidade (comente ou defina como `0` as linhas relevantes `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES=0`) **antes** de executar `install`. Após a instalação, o estado real de opt-in do serviço em execução é exibido no final de `setup.sh install` e sempre pode ser verificado novamente com:

```bash
grep '^Environment=MSI_LINUX_CENTER_ENABLE_' \
  "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
```

## Compilar a partir do código-fonte (manual)

```bash
cargo build --release
cd crates/msicenter-ui && cmake -S . -B build && cmake --build build -j
```

O fluxo de trabalho padrão do cargo se aplica para iterar nos crates Rust:

```bash
cargo build --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
```

## Executar

### Com a fixture incluída (sem hardware necessário)

```bash
./scripts/run-fixture.sh
./scripts/run-fixture.sh --json
```

A fixture usa um sysroot falso (`MSI_LINUX_CENTER_SYSROOT`), para que você possa desenvolver e testar sem tocar no hardware real.

### Somente leitura no laptop real

```bash
./scripts/run-local-readonly.sh
cargo run -p msicenter-cli -- status [--json]
cargo run -p msicenter-cli -- capabilities
```

**Não execute a CLI com sudo.** A UI e a CLI são sempre sem privilégios; gravações privilegiadas são realizadas apenas pelo daemon após autorização do Polkit.

## Comandos de gravação (protegidos)

Consulte [API D-Bus](D-Bus-API.pt) para ver a lista completa de comandos e os detalhes de proteção.
