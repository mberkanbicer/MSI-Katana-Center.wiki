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
    <a href="Installation.es">Español</a> ·
    <a href="Installation.ar">العربية</a> ·
    <a href="Installation.hi">हिन्दी</a> ·
    <a href="Installation.ja">日本語</a> ·
    <b>한국어</b>
  </sub>
</p>

# 설치

## 요구 사항

- Rust toolchain (≥ 1.75)
- Qt 6 (Core, QML, Quick, DBus, QuickControls2, Widgets) + CMake ≥ 3.21
- 실제 하드웨어 사용 시 `msi-ec` 및 `msi_wmi_platform` kernel
  modules가 있는 Linux 필요(둘 다 없으면 read / write paths는
  graceful 하게 degrade됨)

## 설치(권장)

`scripts/setup.sh install` 은 release daemon, CLI, Qt UI를 build한
뒤 systemd, Polkit, D-Bus policy, desktop file, 그리고 기본적으로
session autostart를 설치합니다.

```bash
./scripts/setup.sh install
./scripts/setup.sh install --no-autostart
./scripts/setup.sh uninstall
```

`uninstall` 은 `~/.config/msi-linux-center` 를 삭제하지 않습니다.
Prefix 기본값은 `/usr` 이며 (`PREFIX` 와 `SYSCONFDIR` environment
variables로 override 가능) 입니다.

### 쓰기 옵트인 기본값

배포되는 systemd unit
([`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service))
은 **battery, fan-mode, cooler-boost, RGB, webcam, webcam-block,
fn-key** write opt-ins를 기본적으로 활성화합니다. **Super
Battery** 와 **RGB flash-save** 는 비활성 상태로 유지됩니다. 이
기본값과 관계없이 모든 write는 daemon 내부에서 계속 Polkit-gated,
exact-firmware-matched, read-back/rollback-verified 상태로 유지됩니다
— 자세한 내용은 [안전 모델](Safety-Model.ko)을 참조하세요.

완전히 read-only 기본값을 원한다면 `install` 실행 **전에** unit
file을 수정하여 관련
`Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES=0` lines를 주석 처리
하거나 `0` 으로 설정하세요. 설치 후에는 실제로 실행 중인 service의
opt-in 상태가 `setup.sh install` 마지막에 출력되며, 언제든 다음으로
다시 확인할 수 있습니다.

```bash
grep '^Environment=MSI_LINUX_CENTER_ENABLE_'   "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
```

## 소스에서 빌드(수동)

```bash
cargo build --release
cd crates/msicenter-ui && cmake -S . -B build && cmake --build build -j
```

Rust crates를 반복 개발할 때는 표준 cargo workflow를 사용하면 됩니다.

```bash
cargo build --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
```

## 실행

### 포함된 fixture로 실행(하드웨어 불필요)

```bash
./scripts/run-fixture.sh
./scripts/run-fixture.sh --json
```

이 fixture는 fake sysroot(`MSI_LINUX_CENTER_SYSROOT`)를 사용하므로,
실제 하드웨어를 건드리지 않고 개발과 테스트를 수행할 수 있습니다.

### 실제 노트북에서 읽기 전용으로 실행

```bash
./scripts/run-local-readonly.sh
cargo run -p msicenter-cli -- status [--json]
cargo run -p msicenter-cli -- capabilities
```

**CLI를 `sudo` 로 실행하지 마세요.** UI와 CLI는 항상
unprivileged이며, privileged writes는 Polkit authorization 이후에
daemon만 수행합니다.

## 쓰기 명령(게이트 적용)

전체 command list와 gating 세부 사항은 [D-Bus API](D-Bus-API.ko)를
참조하세요.
