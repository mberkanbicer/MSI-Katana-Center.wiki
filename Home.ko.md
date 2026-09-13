<p align="center">
  <sub>
    <a href="Home">English</a> ·
    <a href="Home.zh">简体中文</a> ·
    <a href="Home.tr">Türkçe</a> ·
    <a href="Home.de">Deutsch</a> ·
    <a href="Home.fr">Français</a> ·
    <a href="Home.sv">Svenska</a> ·
    <a href="Home.it">Italiano</a> ·
    <a href="Home.pt">Português</a> ·
    <a href="Home.es">Español</a> ·
    <a href="Home.ar">العربية</a> ·
    <a href="Home.hi">हिन्दी</a> ·
    <a href="Home.ja">日本語</a> ·
    <b>한국어</b>
  </sub>
</p>

# MSI Katana Center

MSI 노트북을 위한 Linux 네이티브 오픈소스 하드웨어 관리
소프트웨어입니다. **MSI Katana 17 B13VGK**(보드 MS-17L5, EC
`17L5EMS1.115`)를 레퍼런스 장치로 삼아 개발되었습니다. Rust 코어,
D-Bus 데몬, Qt/QML 데스크톱 클라이언트로 구성됩니다.

모든 하드웨어 쓰기 작업은 펌웨어 게이트, Polkit 인가, 기능별
opt-in, 읽기 검증을 거치며, 레퍼런스 노트북에서의 실제 검증이
끝난 뒤에만 활성화됩니다. 전체 규칙은 [안전 모델](Safety-Model.ko)
및
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
를 참조하세요.

## 위키 내용

- **[설치](Installation.ko)** — 빌드/설치 단계, 요구 사항, fixture로 실행하기
- **[안전 모델](Safety-Model.ko)** — 6가지 쓰기 게이트와 현재 opt-in 기본값
- **[하드웨어 지원](Hardware-Support.ko)** — 지원 장치와 단계 상태
- **[D-Bus API](D-Bus-API.ko)** — 인터페이스, 메서드, CLI 쓰기 명령
- **[기여](Contributing.ko)** — 하드웨어 쓰기 추가 규칙, 커밋 규약
- **[FAQ 및 문제 해결](FAQ-and-Troubleshooting.ko)** — 자주 묻는 질문과 문제

## 이 프로젝트는 무엇인가

EC shift/fan 상태, 온도, RPM, 배터리 상태를 읽는 데스크톱 Center와
CLI이며, opt-in 시 charge thresholds, fan mode, Cooler Boost, Super
Battery, webcam/Fn keys, MysticLight RGB 같은 검증된 소수의 쓰기
작업을 적용합니다.

## 기능

- **읽기 전용 텔레메트리** — EC shift/fan modes, CPU/GPU 온도,
  코어별 온도/부하, GPU별 온도/부하, fan levels 및 실제 RPM,
  배터리 상태와 charge thresholds, runtime capability reporting
- **게이트 적용 및 검증된 쓰기** — battery charge thresholds,
  fan mode, Cooler Boost, Super Battery, webcam/webcam-block,
  Fn/Win key swap
- **키보드 RGB** — MysticLight MS-1565 고정 색상과 effects
  (breathing, cycle, wave), 기본적으로 non-persistent이며,
  flash-save는 별도 opt-in 뒤에 있음
- **Scenes** — gated writes의 이름 있는 bundles, CLI 및 UI의
  apply/import/export, starter examples (Quiet / Cool / Battery saver /
  Gaming lights), 선택적 startup/AC-battery/battery-level/schedule
  automation(모두 opt-in, 모두 UI-owned)
- **System tray** — live temps/RPM tooltip, quick actions,
  keyboard shortcuts (Ctrl+Shift+C/B/L/P)
- **Desktop UI** — 7개 페이지(Overview, Cooling, Power, Battery,
  Keyboard RGB, Scenes, Diagnostics)
- **Community diagnostics** — upstream support requests를 위한,
  serial numbers 없는 `msicenter report`
- **Fake-sysroot fixture** — `MSI_LINUX_CENTER_SYSROOT`를 통한
  하드웨어 없는 개발 및 테스트

## 저장소 구조

Rust workspace(MSRV 1.75): `msi-core`, `msi-device-db`, `msi-hardware`,
`msi-dbus`, `msi-daemon`, `msicenter-cli`, 그리고 `crates/msicenter-ui`
의 Qt 6 / QML 데스크톱 클라이언트(CMake 사용, Cargo workspace member
아님)로 구성됩니다. IPC는 D-Bus `org.msilinux.Center`이며,
privileged writes는 daemon에만 존재합니다.

## 라이선스

선택에 따라 MIT 또는 Apache-2.0 이중 라이선스로 제공됩니다.

## 면책 조항

이 소프트웨어는 embedded controller (EC), battery charge
interfaces, USB HID RGB controller를 통해 노트북 하드웨어를
제어합니다. 이러한 interfaces에 대한 잘못된 writes는 불안정성,
발열 문제, 배터리 수명 저하, data loss, hardware/firmware damage를
일으킬 수 있습니다. 본 소프트웨어는 어떠한 보증도 없이 "as is"
상태로 제공됩니다. 전체 내용은 README의
[Disclaimer section](https://github.com/mberkanbicer/MSI-Katana-Center#disclaimer--use-at-your-own-risk)
을 참조하세요. **이 소프트웨어 사용으로 인한 모든 결과는 전적으로
사용자 본인의 책임입니다.**
