<p align="center">
  <sub>
    <a href="Hardware-Support">English</a> ·
    <a href="Hardware-Support.zh">简体中文</a> ·
    <a href="Hardware-Support.tr">Türkçe</a> ·
    <a href="Hardware-Support.de">Deutsch</a> ·
    <a href="Hardware-Support.fr">Français</a> ·
    <a href="Hardware-Support.sv">Svenska</a> ·
    <a href="Hardware-Support.it">Italiano</a> ·
    <a href="Hardware-Support.pt">Português</a> ·
    <a href="Hardware-Support.es">Español</a> ·
    <a href="Hardware-Support.ar">العربية</a> ·
    <a href="Hardware-Support.hi">हिन्दी</a> ·
    <a href="Hardware-Support.ja">日本語</a> ·
    <b>한국어</b>
  </sub>
</p>

# 하드웨어 지원

## 지원 장치

| 장치 | 상태 |
|---|---|
| MSI Katana 17 B13VGK (MS-17L5, EC `17L5EMS1.115`) | 검증된 레퍼런스 장치 |
| Other MSI laptops with `msi-ec` | 읽기 전용 텔레메트리; writes는 exact firmware match로 gated |
| Unmatched models | 읽기 전용 + diagnostics report; `msicenter report` 를 통한 community support |

Runtime에서 보고되는 support tiers(`Device` D-Bus interface의
`RuntimeCapabilities`): `unknown`, `documented`, `experimental`,
`verified` 입니다. 모든 semantic feature의 provenance는 장치별로
`msi-device-db` 에 기록되며, undocumented register에는 절대 write하지
않습니다.

## 단계 상태

| 단계 | 범위 | 상태 |
|---|---|---|
| 0 | read-only hardware reconnaissance | 완료 |
| 1–2 | read-only core, device database, runtime capabilities, fixture | 완료 |
| 3 | D-Bus daemon, systemd unit, D-Bus policy, Polkit actions | 완료 |
| 4 | gated semantic writes (battery thresholds, fan mode, Cooler Boost, Super Battery) | 완료 — 2026-09-05 실제 검증 완료 |
| 5 | custom fan curves | design study only — EC-table rollback experiment 전까지 writes 없음 (AGENTS §35 / `docs/phase5-fan-curve-design.md`) |
| 6 | Qt/QML desktop UI | 완료 |
| 7 | RGB (MysticLight MS-1565) | `SetRgbColor` 실제 검증 완료; effect modes 구현됨; flash-save 구현됨, 실제 테스트 대기 |
| 8 | scenes | 완료 — CLI + UI 검증됨 |
| 9 | community diagnostics | 완료 |
| 10 | MUX | research only — implementation 없음 |

## 새 장치 추가

장치 지원은 `msi-device-db` 를 통한 data-driven 방식입니다
(`data/devices/` 의 JSON profiles). 각 profile에는 다음이 기록됩니다.

- DMI match criteria (board name 등)
- verified로 간주되는 exact EC firmware string(s)
- 기능별 support tier 및 provenance notes
- (RGB의 경우) USB VID/PID 및 controller layout

새 device profiles는
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
의 provenance rules를 따라야 합니다. 다른 project에 나타난다는 이유만으로
register나 protocol을 추가해서는 안 되며, documented 또는 physically
verified 되어 있어야 합니다. 절차는 [기여](Contributing.ko)를
참조하세요.

## 진단

`msicenter report` 는 kernel version, loaded modules, device state를
포함한 redacted diagnostics dump를 생성하며, **serial numbers 또는
UUIDs는 포함하지 않습니다**. 이는 unmatched 또는 partially-
supported devices에 대한 upstream support requests를 열기 위한
것입니다. `docs/phase9-diagnostics.md` 를 참조하세요.
