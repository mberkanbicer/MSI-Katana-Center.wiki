<p align="center">
  <sub>
    <a href="FAQ-and-Troubleshooting">English</a> ·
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
    <b>한국어</b>
  </sub>
</p>

# FAQ 및 문제 해결

## 내 노트북에서 사용해도 안전한가요?

이 프로젝트는 다층 safety gates를 갖추고 있습니다(
[안전 모델](Safety-Model.ko) 참조). 하지만 hardware writes에는 항상
일정한 위험이 따르며, 소프트웨어는 MSI Katana 17 B13VGK
(EC `17L5EMS1.115`)에서만 **physically verified** 되었습니다. 다른
models에서는 사용자의 exact EC firmware string도 검증되지 않았다면
writes는 firmware-gated 상태로 남아 단순히 실행을 거부합니다.
Read-only telemetry는 훨씬 더 넓은 범위에서 동작합니다.
[면책 조항](Home.ko#면책-조항)을 참조하세요.

## 왜 쓰기 명령이 `NotSupported` 로 실패하나요?

필요한 gates 중 하나가 충족되지 않았습니다. 다음 순서로 확인하세요.

1. daemon에서 해당 opt-in이 활성화되어 있나요?
   ```bash
   grep '^Environment=MSI_LINUX_CENTER_ENABLE_'      "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
   ```
2. `msicenter capabilities` 가 감지된 device/firmware에 대해 그
   feature를 supported로 보고하나요? writes는 exact 하게 physically
   verified 된 firmware match에서만 실행됩니다.
3. Polkit prompt가 표시되었고 승인되었나요?

## CLI를 `sudo` 로 실행해야 하나요?

**아니요 — 절대 안 됩니다.** `msicenter` 와 Qt UI는 항상
unprivileged입니다. 이들은 D-Bus를 통해 `msi-daemon`(root로 실행되지만
capabilities는 drop됨)과 통신하며, 모든 write에 대한 Polkit
authorization은 daemon 자체가 시행합니다. CLI를 `sudo` 로 실행하는 것은
불필요하며 지원되지 않습니다.

## 이제 쓰기 opt-ins가 기본적으로 활성화되어 있는데 — 어떻게 끄나요?

`install` 실행 전에
[`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service)
를 수정해 비활성화하려는 `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES`
lines를 `0` 으로 설정하세요. 자세한 내용은
[Installation](Installation.ko#쓰기-옵트인-기본값)을 참조하세요.
opt-in을 비활성화해도 해당 feature의 writes만 중지될 뿐, read-only
telemetry는 영향을 받지 않습니다.

## 하드웨어가 전혀 없어도, 예를 들어 개발이나 테스트에 사용할 수 있나요?

예. `./scripts/run-fixture.sh` 는 fake sysroot
(`MSI_LINUX_CENTER_SYSROOT`)에 대해 완전히 동작하므로 실제 MSI
hardware가 필요하지 않습니다.

## 내 장치가 지원 목록에 없으면 어떻게 되나요?

`msi-ec` 가 data를 노출하는 범위에서는 read-only telemetry를 계속
받을 수 있습니다. write methods는 사용자의 firmware string이 어떤
verified profile과도 일치하지 않기 때문에 거부됩니다. `msicenter
report` 를 실행해(serial numbers/UUIDs를 redact) issue/discussion을
열어 지원 확장에 도움을 주세요. 자세한 내용은
[기여](Contributing.ko#장치-지원-추가-위치)를 참조하세요.

## 왜 RGB flash-save는 RGB color/effects와 별도 opt-in인가요?

`SetRgbColor` / `SetRgbPresetEffect` 는 non-persistent 입니다. 즉시
적용되지만 reboot/power-loss 시 사라지며, 위험도가 낮습니다.
`SaveRgbState()` 는 controller의 flash memory에 write하므로 더
고위험이며, 쓰기 도중 문제가 생기면 되돌리기 어렵습니다. 그래서
AGENTS.md §24는 전용 opt-in
(`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`)과 Polkit action을
요구합니다. 이 기능 역시 아직 실제 검증이 남아 있습니다. 자세한
내용은 [D-Bus API](D-Bus-API.ko)를 참조하세요.

## daemon이 시작되지 않거나 `hidapi` 에서 build가 실패합니다

일부 Ubuntu versions처럼 distro의 packaged
`hidapi`/`libhidapi-libusb` 가 crate가 기대하는 symbols를 export하지
않는 환경에서는, workspace가 distro shared library 대신
`libusb-1.0` 에 대해 hidapi를 statically link 합니다. 따라서
`libhidapi-*` runtime package는 필요하지 않습니다. `libusb-1.0-0-dev`
(또는 배포판의 동등 패키지)와 CMake가 설치되어 있는지 확인한 뒤,
`cargo build --release` 로 다시 빌드하세요.

## 버그는 어디에 보고하고 질문은 어디에서 하나요?

[GitHub repository](https://github.com/mberkanbicer/MSI-Katana-Center/issues)
에 issue를 열어 주세요. 하드웨어 관련 문제라면 `msicenter report`
출력을 포함하세요.
