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
    <b>日本語</b> ·
    <a href="FAQ-and-Troubleshooting.ko">한국어</a>
  </sub>
</p>

# FAQ とトラブルシューティング

## 自分のノートPCで安全に使えますか？

これは多層の safety gates を備えて構築されています（
[安全モデル](Safety-Model.ja) を参照）が、hardware writes には常に
一定のリスクがあり、ソフトウェアが **physically verified** されて
いるのは MSI Katana 17 B13VGK（EC `17L5EMS1.115`）のみです。
他の models では、あなたの exact EC firmware string も検証済みで
ない限り、writes は firmware-gated のままです（単に実行を拒否しま
す）。Read-only telemetry はより広い範囲で動作します。詳しくは
[免責事項](Home.ja#免責事項) を参照してください。

## なぜ書き込みコマンドが `NotSupported` で失敗するのですか？

必要な gates のいずれかが満たされていません。次の順で確認して
ください。

1. daemon で対応する opt-in は有効ですか？
   ```bash
   grep '^Environment=MSI_LINUX_CENTER_ENABLE_'      "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
   ```
2. `msicenter capabilities` は、検出された device/firmware に対して
   その feature が supported だと報告していますか？ writes は exact
   で physically verified な firmware match でのみ実行されます。
3. Polkit prompt は表示され、承認されましたか？

## CLI を `sudo` で実行する必要がありますか？

**いいえ — 絶対に不要です。** `msicenter` と Qt UI は常に
unprivileged です。これらは D-Bus 経由で `msi-daemon`（root で動作
しますが capabilities は drop 済み）と通信し、daemon 自身があらゆる
write に対して Polkit authorization を適用します。CLI を `sudo`
で実行することは不要であり、サポートされません。

## 書き込み opt-ins が既定で有効になりました — どうやって無効にしますか？

`install` を実行する前に
[`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service)
を編集し、無効にしたい `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES`
lines を `0` に設定してください。詳しくは
[Installation](Installation.ja#書き込みオプトインの既定値) を参照
してください。opt-in を無効にしても、その feature の writes が止まる
だけで、read-only telemetry には影響しません。

## ハードウェアがなくても、たとえば開発やテストに使えますか？

はい。`./scripts/run-fixture.sh` は fake sysroot
（`MSI_LINUX_CENTER_SYSROOT`）に対して完全に動作するため、実際の
MSI hardware は必要ありません。

## 自分のデバイスが対応一覧にありません — どうなりますか？

`msi-ec` が data を公開している範囲では read-only telemetry は利用
できます。write methods は、あなたの firmware string が verified
profile と一致しないため拒否されます。`msicenter report` を実行
（serial numbers/UUIDs を redact）し、対応拡張に役立つよう
issue/discussion を開いてください。詳しくは
[コントリビュート](Contributing.ja#デバイス対応を追加する場所) を
参照してください。

## なぜ RGB flash-save は RGB color/effects と別 opt-in なのですか？

`SetRgbColor` / `SetRgbPresetEffect` は non-persistent です。即時に
反映されますが、reboot/power-loss で失われ、低リスクです。
`SaveRgbState()` は controller の flash memory に書き込むため、
より高リスクで、書き込み途中に問題が起きた場合に元へ戻しにくい
ものです。そのため AGENTS.md §24 では、専用の opt-in
（`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`）と Polkit action
を要求しています。これもまだ実機検証待ちです。詳しくは
[D-Bus API](D-Bus-API.ja) を参照してください。

## daemon が起動しない / `hidapi` で build が失敗する

crate が期待する symbols を distro の packaged
`hidapi`/`libhidapi-libusb` が export しない環境（いくつかの Ubuntu
versions で確認）では、workspace は distro shared library ではなく
`libusb-1.0` に対して hidapi を statically link します。そのため
`libhidapi-*` runtime package は不要です。`libusb-1.0-0-dev`
（または distro 相当）と CMake がインストールされていることを確認
し、`cargo build --release` で再ビルドしてください。

## バグ報告や質問はどこで行えばよいですか？

[GitHub repository](https://github.com/mberkanbicer/MSI-Katana-Center/issues)
で issue を開いてください。ハードウェア関連の問題では
`msicenter report` の出力を含めてください。
