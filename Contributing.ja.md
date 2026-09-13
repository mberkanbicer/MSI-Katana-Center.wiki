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
    <b>日本語</b> ·
    <a href="Contributing.ko">한국어</a>
  </sub>
</p>

# コントリビュート

コントリビュートする前に
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
を必ず全文読んでください。これは人間と AI の contributors の両方に
対する主要な rule set です。このページは最初の PR で特に重要な点を
要約したものであり、完全な文書の代替ではありません。

## 基本原則

**機能追加の速度よりも、安全性と正確性を優先します。**
undocumented な hardware behavior を推測してはいけません。また、
外部 project に register や protocol が現れるという理由だけで
hardware writes を追加してはいけません（たとえば他 vendor tool の
reverse-engineering notes など）。

## あらゆるハードウェア書き込みパスのルール

新しい、または変更された write path は、merge される前に次を満たす
必要があります。

1. **Semantic かつ feature-specific** であること — raw EC
   addresses、arbitrary sysfs paths、arbitrary ACPI/WMI methods、
   arbitrary HID reports を公開しないこと。
2. **Firmware-gated** であること — exact かつ physically verified な
   firmware string でのみ動作すること。
3. **Opt-in** であること — 専用の
   `MSI_LINUX_CENTER_ENABLE_*_WRITES` environment variable の背後に
   置かれ、既存の opt-in に bundled しないこと。
4. **Polkit-gated** であること — 専用の Polkit action に対応して
   いること。
5. hardware interface が値の読み戻しをサポートする場合は、
   **read-back verification と rollback** を備えること（read-back
   path を持たない RGB は代わりに visual verification を使いますが、
   これは shortcut ではなく documented exception です）。
6. 参照ラップトップで **physically verified** されること（あるいは
   unverified/experimental と明示すること）。検証結果は
   `docs/phase*-*-validation.md` に記録すること。
7. device profile（`msi-device-db`）に **provenance** を記録すること
   — register/behavior の出所と、確認方法を示すこと。

これらのいずれかを満たさない PR は、機能自体がどれだけうまく動作
していても merge されません。

## 事前同意なしで禁止されること

- Phase 5 custom fan curve **code** — AGENTS.md §35 の EC-table
  rollback experiment がリファレンス firmware で満たされるまで
  design-only です。
- `MSI_LINUX_CENTER_ENABLE_*_WRITES` opt-ins を有効化すること、または
  automated/agent context から実機に対して write commands を実行する
  こと（ユーザーの明示的確認なし）。
- MUX switching implementation（Phase 10 は research-only）。

## ビルドとテスト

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

CI（`.github/workflows/ci.yml`）は各 push/PR で `cargo test` と clippy
を実行します。両方を green のまま保ってください。

## コミット規約

Commits には、変更対象の area を示す prefix を付けます。

- `feat:` — 新機能
- `fix:` — バグ修正
- `docs:` — documentation（README、wiki 隣接 docs、comments）
- `ui:` — Qt/QML UI changes
- `rgb:` — RGB/MysticLight-specific changes
- `scripts:` — install/build/dev scripts
- `packaging:` — systemd units、Polkit policy、D-Bus policy、deb/rpm
  metadata

## デバイス対応を追加する場所

新しい device profiles は `data/devices/`（`msi-device-db`）に置かれ
ます。各 profile には DMI match criteria、exact verified firmware
string(s)、per-feature support tier、provenance notes が必要です。
詳しくは [ハードウェア対応](Hardware-Support.ja#新しいデバイスの追加)
を参照してください。

## 支援を受けるには

ハードウェア対応に関する質問は、`msicenter report` の出力（serial
numbers は含まれません）を添えて issue を開いてください。新しい
write path に触れる code を書く前に、design questions については
discussion を始めてください。
