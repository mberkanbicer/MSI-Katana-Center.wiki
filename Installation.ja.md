<p align="center">
  <sub>
    <a href="Installation">English</a> ·
    <a href="Installation.zh">简体中文</a> ·
    <a href="Installation.tr">Türkçe</a> ·
    <a href="Installation.de">Deutsch</a> ·
    <a href="Installation.fr">Français</a> ·
    <a href="Installation.sv">Svenska</a> ·
    <a href="Installation.it">Italiano</a> ·
    <a href="Installation.pt">Português</a> ·
    <a href="Installation.es">Español</a> ·
    <a href="Installation.ar">العربية</a> ·
    <a href="Installation.hi">हिन्दी</a> ·
    <b>日本語</b> ·
    <a href="Installation.ko">한국어</a>
  </sub>
</p>

# インストール

## 要件

- Rust toolchain (≥ 1.75)
- Qt 6 (Core, QML, Quick, DBus, QuickControls2, Widgets) + CMake ≥ 3.21
- 実機では `msi-ec` と `msi_wmi_platform` kernel modules を備えた
  Linux が必要です（存在しない場合でも read / write paths は
  graceful に degrade します）

## インストール（推奨）

`scripts/setup.sh install` は release daemon、CLI、Qt UI を build
し、その後 systemd、Polkit、D-Bus policy、desktop file、
そして既定で session autostart をインストールします。

```bash
./scripts/setup.sh install
./scripts/setup.sh install --no-autostart
./scripts/setup.sh uninstall
```

`uninstall` は `~/.config/msi-linux-center` を削除しません。
Prefix の既定値は `/usr` です（`PREFIX` と `SYSCONFDIR`
environment variables で上書きできます）。

### 書き込みオプトインの既定値

同梱される systemd unit
([`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service))
では、**battery、fan-mode、cooler-boost、RGB、webcam、
webcam-block、fn-key** の write opt-ins が既定で有効です。
**Super Battery** と **RGB flash-save** は無効のままです。これらの
既定値にかかわらず、すべての write は daemon 内で Polkit-gated、
exact-firmware-matched、read-back/rollback-verified のままです —
詳しくは [安全モデル](Safety-Model.ja) を参照してください。

完全に read-only な既定値にしたい場合は、`install` を実行する
**前に** unit file を編集し、該当する
`Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES=0` lines をコメント
アウトするか `0` に設定してください。インストール後は、実際に動作
している service の opt-in 状態が `setup.sh install` の最後に表示
され、いつでも次の方法で再確認できます。

```bash
grep '^Environment=MSI_LINUX_CENTER_ENABLE_'   "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
```

## ソースからビルド（手動）

```bash
cargo build --release
cd crates/msicenter-ui && cmake -S . -B build && cmake --build build -j
```

Rust crates を反復開発する際は、標準の cargo workflow が使えます。

```bash
cargo build --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
```

## 実行

### 付属の fixture に対して実行（ハードウェア不要）

```bash
./scripts/run-fixture.sh
./scripts/run-fixture.sh --json
```

この fixture は fake sysroot（`MSI_LINUX_CENTER_SYSROOT`）を使うため、
実機ハードウェアに触れずに開発とテストができます。

### 実機ノートPCでの読み取り専用実行

```bash
./scripts/run-local-readonly.sh
cargo run -p msicenter-cli -- status [--json]
cargo run -p msicenter-cli -- capabilities
```

**CLI を `sudo` で実行しないでください。** UI と CLI は常に
unprivileged であり、privileged writes は Polkit authorization の後に
daemon のみが実行します。

## 書き込みコマンド（ゲート付き）

完全な command list と gating の詳細は [D-Bus API](D-Bus-API.ja)
を参照してください。
