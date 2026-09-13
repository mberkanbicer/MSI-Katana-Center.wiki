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
    <b>日本語</b> ·
    <a href="Safety-Model.ko">한국어</a>
  </sub>
</p>

# 安全モデル

MSI Katana Center は、embedded controller (EC)、Linux
`power_supply` battery interfaces、USB HID RGB controller を介して
ハードウェアを制御します。すべての write path は、ハードウェアに
触れる前に 6 層のゲートを通過します。

1. **Firmware gate** — writes は、デバイスの EC firmware が実機で
   検証済みの firmware string と完全一致する場合にのみ実行されます
   （リファレンス機では `17L5EMS1.115`）。
2. **Opt-in gate** — すべての write family は、daemon の
   per-feature environment variable ごとに独立して有効化されます。
   同梱 systemd unit では既定で battery、fan-mode、cooler-boost、
   RGB、webcam、webcam-block、fn-key が有効です（Super Battery と
   RGB flash-save は無効）。変更方法は
   [Installation](Installation.ja#書き込みオプトインの既定値) を参照
   してください。
3. **Polkit gate** — 各 D-Bus write method は専用の Polkit action
   に対応し、daemon は書き込み前に authorization を要求します。
4. **Read-back verification** — EC と battery の writes は適用後に
   再読込され、要求値と比較されます。失敗または不一致の場合は
   以前の状態に roll back します。
5. **Physical verification** — write path は、リファレンス機で実際に
   試され、その結果が `docs/phase4-*-validation.md` や関連する
   design docs に記録された後にのみ ship されます。
6. **No guessing** — undocumented registers には決して書き込み
   ません。すべての hardware feature の provenance は device
   profile（`msi-device-db`）に記録されます。

## 信頼境界

- Qt/QML UI と CLI（`msicenter`）は **常に unprivileged** です。
  `sudo` で実行してはいけません。
- `msi-daemon` は root として動作します（kernel threshold files は
  root-owned）が、systemd unit は不要な Linux capabilities をすべて
  drop します。
- Firmware gates、bounds validation、read-back、rollback checks は
  すべて daemon に存在し、UI や CLI には存在しません。そのため、
  compromised または buggy な client から trust boundary を回避
  できません。
- D-Bus policy は `org.msilinux.Center` の ownership を root のみに
  許可します。unprivileged clients は呼び出せますが、各 write method
  は個別に Polkit によって保護されます。

## ロールバックパターン

`msi-hardware` の各 gated write function は、同じ pattern に従います。

1. 以前の値を読み取る。
2. 新しい値を書き込む。I/O failure の場合は以前の値への rollback を
   試み、clean rollback と failed rollback を区別した error を返す。
3. 適用後の値を読み戻す。
4. 要求値と比較する。不一致なら rollback を試み、verification error
   を返す。

これは battery thresholds、fan mode、Cooler Boost、Super Battery、
webcam、webcam-block、Fn/Win key writes に適用されます。RGB writes
は代わりに visual-verification model を用います（USB HID device に
read-back が存在しないため）。また、より高リスクな RGB flash opt-in
が有効でない限り **flash-save は行いません**。

## 延期 / 禁止された作業

- **Phase 5 custom fan curves**: consent-gated EC table rollback
  experiment が記録されるまで、code は **禁止** です（
  `docs/phase5-fan-curve-design.md` と AGENTS.md §35 を参照）。
  Design only であり、implementation は行いません。
- **RGB flash-save**: すでに実装されていますが、専用 opt-in
  （`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`）と Polkit action
  （`org.msilinux.Center.set-rgb-save`）の背後に gated されています。
  実機検証はまだ保留です。
- **MUX switching (Phase 10)**: research only で、implementation は
  ありません。`docs/deferred-features-research.md` を参照してください。

## 免責事項

このソフトウェアは、embedded controller (EC)、battery charge
interfaces、USB HID RGB controller を介してノートPCのハードウェア
を制御します。これらの interfaces への誤った writes は、不安定化、
熱問題、バッテリー寿命の低下、data loss、hardware/firmware damage
を引き起こす可能性があります。

本プロジェクトは明示・黙示を問わずいかなる保証もなく "as is" で
提供されます。このソフトウェアの使用によって生じるあらゆる damage、
data loss、malfunction について、作者および contributors は一切の
liability を負いません。これには、ノートPC、バッテリー、keyboard、
その他の hardware への損害も含まれます。

上記の mitigations（firmware gating、per-feature opt-ins、Polkit
authorization、read-back verification、リファレンス機での physical
verification）はリスクを低減しますが、なくすものではありません。
これらは best-effort engineering measures であり、guarantees では
ありません。

- 挙動が実機で検証されているのは **MSI Katana 17 B13VGK**
  （EC `17L5EMS1.115`）のみであり、他の models は gated されています
  が未検証です。
- 損傷しても困るノートPCではこのソフトウェアを使用せず、critical
  hardware で write opt-ins を有効化しないでください。
- 不安がある場合は、read-only telemetry features のみを使用して
  ください。

**十分に注意してください。このソフトウェアを使用した結果について
は、すべて利用者自身が責任を負います。**
