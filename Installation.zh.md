<p align="center">
  <sub>
    <a href="Installation">English</a> ·
    <b>简体中文</b> ·
    <a href="Installation.tr">Türkçe</a> ·
    <a href="Installation.de">Deutsch</a> ·
    <a href="Installation.fr">Français</a> ·
    <a href="Installation.sv">Svenska</a> ·
    <a href="Installation.it">Italiano</a> ·
    <a href="Installation.pt">Português</a> ·
    <a href="Installation.es">Español</a> ·
    <a href="Installation.ar">العربية</a> ·
    <a href="Installation.hi">हिन्दी</a> ·
    <a href="Installation.ja">日本語</a> ·
    <a href="Installation.ko">한국어</a>
  </sub>
</p>

# 安装

## 要求

- Rust 工具链（≥ 1.75）
- Qt 6（Core、QML、Quick、DBus、QuickControls2、Widgets）+ CMake ≥ 3.21
- 真实硬件需要 Linux 的 `msi-ec` 和 `msi_wmi_platform` 内核模块（缺失时，读取和写入路径都会优雅降级）

## 安装（推荐）

`scripts/setup.sh install` 会构建发布版守护进程、CLI 和 Qt UI，然后安装 systemd、Polkit、D-Bus 策略、桌面文件，以及（默认情况下）会话自动启动。

```bash
./scripts/setup.sh install
./scripts/setup.sh install --no-autostart
./scripts/setup.sh uninstall
```

`uninstall` 不会删除 `~/.config/msi-linux-center`。前缀默认是 `/usr`（可通过 `PREFIX` 和 `SYSCONFDIR` 环境变量覆盖）。

### 写入功能默认启用项

随附的 systemd 单元（[`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service)）默认启用**电池、风扇模式、cooler-boost、RGB、摄像头、摄像头屏蔽以及 fn-key** 的写入选择加入。**Super Battery** 和 **RGB flash-save** 默认保持关闭。无论这些默认值如何，每一次写入仍然都会在守护进程中经过 Polkit 门控、精确固件匹配，以及回读/回滚验证——参见[安全模型](Safety-Model.zh)。

如果你希望默认完全只读，请在运行 `install` **之前**编辑该单元文件（将相关 `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES=0` 行注释掉或设置为 `0`）。安装后，正在运行的服务实际启用的选择加入状态会在 `setup.sh install` 结束时打印出来，也始终可以通过以下命令重新检查：

```bash
grep '^Environment=MSI_LINUX_CENTER_ENABLE_'   "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
```

## 从源码构建（手动）

```bash
cargo build --release
cd crates/msicenter-ui && cmake -S . -B build && cmake --build build -j
```

在迭代 Rust crate 时，可使用标准 cargo 工作流：

```bash
cargo build --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
```

## 运行

### 使用内置夹具运行（无需硬件）

```bash
./scripts/run-fixture.sh
./scripts/run-fixture.sh --json
```

该夹具使用假 sysroot（`MSI_LINUX_CENTER_SYSROOT`），因此你可以在不接触真实硬件的情况下进行开发和测试。

### 在真实笔记本上以只读方式运行

```bash
./scripts/run-local-readonly.sh
cargo run -p msicenter-cli -- status [--json]
cargo run -p msicenter-cli -- capabilities
```

**不要使用 sudo 运行 CLI。** UI 和 CLI 始终是非特权进程；特权写入只会在通过 Polkit 授权后由守护进程执行。

## 写入命令（受门控保护）

完整命令列表和门控细节请参见[D-Bus API](D-Bus-API.zh)。
