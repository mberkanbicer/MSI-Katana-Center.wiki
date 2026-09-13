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
    <b>日本語</b> ·
    <a href="Home.ko">한국어</a>
  </sub>
</p>

# MSI Katana Center

MSIノートPC向けのLinuxネイティブなオープンソースハードウェア管理
ツールです。リファレンス機として **MSI Katana 17 B13VGK**
（ボード MS-17L5、EC `17L5EMS1.115`）を基準に開発されています。
Rustコア、D-Busデーモン、Qt/QMLデスクトップクライアントで構成
されています。

すべてのハードウェア書き込みは、ファームウェアゲート、Polkit認可、
機能ごとのopt-in、読み戻し検証を経て、リファレンス機での実機検証
完了後にのみ有効化されます。完全なルールは
[安全モデル](Safety-Model.ja) と
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
を参照してください。

## Wiki の内容

- **[インストール](Installation.ja)** — ビルド/インストール手順、要件、fixture での実行
- **[安全モデル](Safety-Model.ja)** — 6つの書き込みゲートと現在の opt-in 既定値
- **[ハードウェア対応](Hardware-Support.ja)** — 対応デバイスと各フェーズの状態
- **[D-Bus API](D-Bus-API.ja)** — インターフェース、メソッド、CLI 書き込みコマンド
- **[コントリビュート](Contributing.ja)** — ハードウェア書き込み追加ルール、コミット規約
- **[FAQ とトラブルシューティング](FAQ-and-Troubleshooting.ja)** — よくある質問と問題

## これは何か

EC の shift/fan 状態、温度、RPM、バッテリー状態を読み取る
デスクトップ Center と CLI です。opt-in すると、充電しきい値、
ファンモード、Cooler Boost、Super Battery、webcam/Fn keys、
MysticLight RGB といった、検証済みの小規模な書き込みセットを
適用できます。

## 機能

- **読み取り専用テレメトリ** — EC shift/fan modes、CPU/GPU温度、
  コアごとの温度/負荷、GPUごとの温度/負荷、fan levels と実RPM、
  バッテリー状態と charge thresholds、runtime capability
  reporting
- **ゲート付き・検証済み書き込み** — battery charge thresholds、
  fan mode、Cooler Boost、Super Battery、webcam/webcam-block、
  Fn/Win key swap
- **キーボードRGB** — MysticLight MS-1565 の固定色と effects
  （breathing、cycle、wave）。既定では non-persistent で、
  flash-save は別 opt-in の背後にあります
- **Scenes** — gated writes の名前付き bundles。CLI と UI による
  apply/import/export、starter examples（Quiet / Cool /
  Battery saver / Gaming lights）、任意の startup/AC-battery/
  battery-level/schedule automation（すべて opt-in、すべて UI-owned）
- **System tray** — live temps/RPM tooltip、quick actions、
  keyboard shortcuts（Ctrl+Shift+C/B/L/P）
- **Desktop UI** — 7ページ（Overview、Cooling、Power、Battery、
  Keyboard RGB、Scenes、Diagnostics）
- **Community diagnostics** — upstream support request 向けの、
  serial numbers を含まない `msicenter report`
- **Fake-sysroot fixture** — `MSI_LINUX_CENTER_SYSROOT` による、
  ハードウェア不要の開発とテスト

## リポジトリ構成

Rust workspace（MSRV 1.75）: `msi-core`、`msi-device-db`、
`msi-hardware`、`msi-dbus`、`msi-daemon`、`msicenter-cli`、
加えて `crates/msicenter-ui` に Qt 6 / QML デスクトップクライアント
があります（CMake、Cargo workspace member ではありません）。
IPC は D-Bus `org.msilinux.Center` で、privileged writes は daemon
のみに存在します。

## ライセンス

MIT または Apache-2.0 のデュアルライセンスです。

## 免責事項

このソフトウェアは、embedded controller (EC)、battery charge
interfaces、USB HID RGB controller を介してノートPCのハード
ウェアを制御します。これらの interfaces への誤った writes は、
不安定化、熱問題、バッテリー寿命の低下、data loss、あるいは
hardware/firmware damage を引き起こす可能性があります。本ソフト
ウェアは一切の保証なしに "as is" で提供されます。全文は README の
[Disclaimer section](https://github.com/mberkanbicer/MSI-Katana-Center#disclaimer--use-at-your-own-risk)
を参照してください。**このソフトウェアの使用によるいかなる結果も、
すべて利用者自身の責任です。**
