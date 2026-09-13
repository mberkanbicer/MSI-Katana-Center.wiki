<p align="center">
  <sub>
    <a href="Contributing">English</a> ·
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
    <b>한국어</b>
  </sub>
</p>

# 기여

기여하기 전에
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
를 끝까지 읽어 주세요. 이 문서는 사람과 AI contributors 모두를
위한 기본 rule set입니다. 이 페이지는 첫 PR에 특히 중요한 부분만
요약하며, 전체 문서를 대체하지는 않습니다.

## 핵심 원칙

**기능 개발 속도보다 안전성과 정확성이 우선합니다.** undocumented
hardware behavior를 추론하지 마세요. 또한 외부 project에 register나
protocol이 보인다는 이유만으로 hardware writes를 추가해서도 안
됩니다(예: 다른 vendor 도구의 reverse-engineering notes).

## 모든 하드웨어 쓰기 경로에 대한 규칙

새롭거나 변경된 write path는 merge되기 전에 다음을 충족해야 합니다.

1. **Semantic 하고 feature-specific** 해야 합니다 — raw EC addresses,
   arbitrary sysfs paths, arbitrary ACPI/WMI methods, arbitrary HID
   reports를 절대 노출하지 마세요.
2. **Firmware-gated** 여야 합니다 — exact 하게 physically verified 된
   firmware string에서만 동작해야 합니다.
3. **Opt-in** 이어야 합니다 — 전용
   `MSI_LINUX_CENTER_ENABLE_*_WRITES` environment variable 뒤에 두고,
   기존 opt-in에 bundled 하지 마세요.
4. **Polkit-gated** 여야 합니다 — 전용 Polkit action에 매핑되어야
   합니다.
5. hardware interface가 값을 다시 읽는 기능을 지원하는 곳에서는
   **read-back verification 및 rollback** 이 있어야 합니다(RGB는
   read-back path가 없으므로 visual verification을 사용하지만,
   shortcut이 아니라 documented exception입니다).
6. 동작한다고 주장하기 전에 레퍼런스 노트북에서 **physically
   verified** 되어야 하며(또는 unverified/experimental임을 명확히
   표시해야 하며), 그 검증이 `docs/phase*-*-validation.md` 에 기록되어야
   합니다.
7. device profile(`msi-device-db`)에 **provenance** 가 기록되어야
   합니다 — register/behavior가 어디서 왔고 어떻게 확인했는지
   포함해야 합니다.

이 항목들 중 하나라도 빠진 PR은, 기능이 아무리 잘 동작해도 merge되지
않습니다.

## 사전 동의 없이는 금지됨

- Phase 5 custom fan curve **code** — AGENTS.md §35의 EC-table
  rollback experiment가 레퍼런스 firmware에서 충족되기 전까지는
  design-only 입니다.
- 사용자의 명시적 확인 없이 `MSI_LINUX_CENTER_ENABLE_*_WRITES`
  opt-ins를 활성화하거나 automated/agent context에서 실제 하드웨어에
  write commands를 실행하는 것.
- MUX switching implementation (Phase 10은 research-only).

## 빌드 및 테스트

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

CI(`.github/workflows/ci.yml`)는 모든 push/PR마다 `cargo test` 와
clippy를 실행합니다 — 둘 다 green 상태를 유지하세요.

## 커밋 규약

Commits에는 변경 영역을 나타내는 prefix를 붙이세요.

- `feat:` — 새 기능
- `fix:` — 버그 수정
- `docs:` — documentation (README, wiki-adjacent docs, comments)
- `ui:` — Qt/QML UI changes
- `rgb:` — RGB/MysticLight-specific changes
- `scripts:` — install/build/dev scripts
- `packaging:` — systemd units, Polkit policy, D-Bus policy, deb/rpm
  metadata

## 장치 지원 추가 위치

새 device profiles는 `data/devices/` (`msi-device-db`)에 있습니다. 각
profile에는 DMI match criteria, exact verified firmware string(s),
기능별 support tier, provenance notes가 필요합니다. 자세한 내용은
[하드웨어 지원](Hardware-Support.ko#새-장치-추가)을 참조하세요.

## 도움 받기

하드웨어 지원 질문은 `msicenter report` 출력(serial numbers 제외)을
포함해 issue를 열고, 새로운 write path와 관련된 code를 작성하기
전에는 design questions에 대해 discussion을 시작하세요.
