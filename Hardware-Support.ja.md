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
    <b>日本語</b> ·
    <a href="Hardware-Support.ko">한국어</a>
  </sub>
</p>

# ハードウェア対応

## 対応デバイス

| デバイス | 状態 |
|---|---|
| MSI Katana 17 B13VGK (MS-17L5, EC `17L5EMS1.115`) | 検証済みのリファレンス機 |
| Other MSI laptops with `msi-ec` | 読み取り専用テレメトリ; writes は exact firmware match で gated |
| Unmatched models | 読み取り専用 + diagnostics report; `msicenter report` による community support |

Runtime で報告される support tiers（D-Bus `Device` interface 上の
`RuntimeCapabilities`）は `unknown`、`documented`、`experimental`、
`verified` です。各 semantic feature の provenance はデバイスごとに
`msi-device-db` に記録され、undocumented register には決して write
しません。

## フェーズ状況

| フェーズ | 範囲 | 状態 |
|---|---|---|
| 0 | read-only hardware reconnaissance | 完了 |
| 1–2 | read-only core, device database, runtime capabilities, fixture | 完了 |
| 3 | D-Bus daemon, systemd unit, D-Bus policy, Polkit actions | 完了 |
| 4 | gated semantic writes (battery thresholds, fan mode, Cooler Boost, Super Battery) | 完了 — 2026-09-05 に実機検証済み |
| 5 | custom fan curves | design study のみ — EC-table rollback experiment 実施まで writes なし (AGENTS §35 / `docs/phase5-fan-curve-design.md`) |
| 6 | Qt/QML desktop UI | 完了 |
| 7 | RGB (MysticLight MS-1565) | `SetRgbColor` は実機検証済み; effect modes は実装済み; flash-save は実装済みだが実機テスト待ち |
| 8 | scenes | 完了 — CLI + UI 検証済み |
| 9 | community diagnostics | 完了 |
| 10 | MUX | research only — implementation なし |

## 新しいデバイスの追加

デバイス対応は `msi-device-db`（`data/devices/` の JSON profiles）に
よる data-driven 方式です。各 profile には次が記録されます。

- DMI match criteria（board name など）
- verified と見なされる exact EC firmware string(s)
- per-feature support tier と provenance notes
- （RGB の場合）USB VID/PID と controller layout

新しい device profiles は
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
の provenance rules に従う必要があります。別 project に現れると
いう理由だけで register や protocol を追加してはいけません。
documented であるか、physically verified である必要があります。
手順については [コントリビュート](Contributing.ja) を参照してくだ
さい。

## 診断

`msicenter report` は、kernel version、loaded modules、device state
を含む redacted diagnostics dump を生成します。**serial numbers や
UUIDs は含みません**。これは unmatched または partially-supported
な devices に対する upstream support requests を開くためのものです。
`docs/phase9-diagnostics.md` を参照してください。
