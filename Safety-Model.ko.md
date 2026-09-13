<p align="center">
  <sub>
    <a href="Safety-Model">English</a> ·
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
    <b>한국어</b>
  </sub>
</p>

# 안전 모델

MSI Katana Center는 embedded controller (EC), Linux `power_supply`
battery interfaces, USB HID RGB controller를 통해 하드웨어를
제어합니다. 모든 write path는 실제 하드웨어를 건드리기 전에 6단계
게이트를 통과합니다.

1. **Firmware gate** — writes는 장치의 EC firmware가 실제 검증된
   firmware string과 정확히 일치할 때만 실행됩니다(레퍼런스 장치의
   경우 `17L5EMS1.115`).
2. **Opt-in gate** — 모든 write family는 daemon의 각 기능별
   environment variable 뒤에 있습니다. 배포되는 systemd unit은 기본값으로
   battery, fan-mode, cooler-boost, RGB, webcam, webcam-block,
   fn-key를 활성화합니다(Super Battery와 RGB flash-save는 비활성).
   변경 방법은 [Installation](Installation.ko#쓰기-옵트인-기본값)을
   참조하세요.
3. **Polkit gate** — 각 D-Bus write method는 자체 Polkit action에
   대응되며, daemon은 쓰기 전에 authorization을 요구합니다.
4. **Read-back verification** — EC 및 battery writes는 적용 후 다시
   읽어 요청값과 비교하며, 실패하거나 값이 다르면 이전 상태로 roll
   back 합니다.
5. **Physical verification** — write path는 레퍼런스 노트북에서 실제로
   시험되고 그 결과가 `docs/phase4-*-validation.md` 및 관련 design docs에
   기록된 뒤에만 ship 됩니다.
6. **No guessing** — undocumented registers에는 절대 write하지
   않습니다. 모든 hardware feature의 provenance는 device profile
   (`msi-device-db`)에 기록됩니다.

## 신뢰 경계

- Qt/QML UI와 CLI(`msicenter`)는 **항상 unprivileged** 입니다.
  절대로 `sudo` 로 실행하지 마세요.
- `msi-daemon` 은 root로 실행되지만(kernel threshold files가
  root-owned), systemd unit은 필요하지 않은 Linux capabilities를
  모두 drop 합니다.
- Firmware gates, bounds validation, read-back, rollback checks는 모두
  daemon에만 존재하며 UI나 CLI에는 없습니다. 따라서 compromised
  또는 buggy client가 trust boundary를 우회할 수 없습니다.
- D-Bus policy는 `org.msilinux.Center` 의 ownership을 root에만
  부여합니다. unprivileged clients도 호출할 수 있지만, 각 write
  method는 Polkit이 개별적으로 보호합니다.

## 롤백 패턴

`msi-hardware` 의 모든 gated write function은 동일한 pattern을
따릅니다.

1. 이전 값을 읽습니다.
2. 새 값을 씁니다. I/O failure가 발생하면 이전 값으로 rollback을
   시도하고, clean rollback과 failed rollback을 구분한 error를
   반환합니다.
3. 적용된 값을 다시 읽습니다.
4. 요청값과 비교합니다. 불일치하면 rollback을 시도하고
   verification error를 반환합니다.

이 패턴은 battery thresholds, fan mode, Cooler Boost, Super Battery,
webcam, webcam-block, Fn/Win key writes에 적용됩니다. RGB writes는
대신 visual-verification model을 사용합니다(USB HID device에는
read-back이 없음). 또한 별도의 더 높은 위험도의 RGB flash opt-in이
활성화되지 않으면 **flash-save는 수행되지 않습니다**.

## 연기됨 / 금지된 작업

- **Phase 5 custom fan curves**: consent-gated EC table rollback
  experiment가 기록되기 전까지 code는 **금지** 입니다(
  `docs/phase5-fan-curve-design.md` 및 AGENTS.md §35 참조).
  Design only이며 implementation은 없습니다.
- **RGB flash-save**: 이미 구현되었지만 별도 opt-in
  (`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) 및 Polkit action
  (`org.msilinux.Center.set-rgb-save`) 뒤에 gated 되어 있습니다.
  실제 검증은 아직 대기 중입니다.
- **MUX switching (Phase 10)**: research only이며 implementation은
  없습니다. `docs/deferred-features-research.md` 를 참조하세요.

## 면책 조항

이 소프트웨어는 embedded controller (EC), battery charge
interfaces, USB HID RGB controller를 통해 노트북 하드웨어를
제어합니다. 이러한 interfaces에 대한 잘못된 writes는 불안정성,
발열 문제, 배터리 수명 저하, data loss, hardware/firmware damage를
일으킬 수 있습니다.

본 프로젝트는 명시적이든 묵시적이든 어떠한 보증도 없이 "as is"
상태로 제공됩니다. 이 소프트웨어 사용으로 인해 발생하는 모든
damage, data loss, malfunction에 대해 작성자와 contributors는 일체의
liability를 지지 않습니다. 여기에는 노트북, 배터리, keyboard,
기타 hardware의 손상도 포함됩니다.

위의 mitigations(펌웨어 게이팅, 기능별 opt-ins, Polkit
authorization, read-back verification, 레퍼런스 장치에서의
physical verification)는 위험을 줄이지만 없애지는 못합니다. 이는
best-effort engineering measures일 뿐 guarantees가 아닙니다.

- 동작이 실제로 검증된 것은 **MSI Katana 17 B13VGK**
  (EC `17L5EMS1.115`) 뿐이며, 다른 models는 gated 되어 있지만
  미검증 상태입니다.
- 손상되어도 괜찮지 않은 노트북에서는 이 소프트웨어를 사용하지 말고,
  중요한 hardware에 write opt-ins를 절대 활성화하지 마세요.
- 확신이 없다면 read-only telemetry features만 사용하세요.

**주의하세요. 이 소프트웨어 사용으로 인한 모든 결과는 전적으로
사용자 본인의 책임입니다.**
