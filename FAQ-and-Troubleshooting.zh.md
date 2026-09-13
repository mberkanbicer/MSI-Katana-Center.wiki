<p align="center">
  <sub>
    <a href="FAQ-and-Troubleshooting">English</a> ·
    <b>简体中文</b> ·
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
    <a href="FAQ-and-Troubleshooting.ko">한국어</a>
  </sub>
</p>

# 常见问题与故障排查

## 在我的笔记本上使用它安全吗？

它采用了分层安全门控（参见[安全模型](Safety-Model.zh)），但硬件写入始终存在一定风险，而且该软件只在 MSI Katana 17 B13VGK（EC `17L5EMS1.115`）上完成了**物理验证**。在其他机型上，写入会受到固件门控（也就是会直接拒绝运行），除非你的精确 EC 固件字符串也已经完成验证。只读遥测的适用范围要广得多。参见[免责声明](Home.zh#免责声明)。

## 为什么写入命令会以 `NotSupported` 失败？

这是因为所需门控之一未满足。请按以下顺序检查：

1. 守护进程上是否启用了对应的选择加入？
   ```bash
   grep '^Environment=MSI_LINUX_CENTER_ENABLE_'      "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
   ```
2. `msicenter capabilities` 是否将该功能报告为对你检测到的设备/固件受支持？写入只会在**精确且经过物理验证**的固件匹配时运行。
3. Polkit 提示是否出现并已获批准？

## 我需要用 `sudo` 运行 CLI 吗？

**不需要——绝对不要。** `msicenter` 和 Qt UI 始终是非特权进程。它们通过 D-Bus 与 `msi-daemon`（确实以 root 身份运行，但已移除 capabilities）通信，而守护进程自身会对任何写入强制执行 Polkit 授权。使用 `sudo` 运行 CLI 既没有必要，也不受支持。

## 现在写入选择加入默认启用了——我该如何禁用？

在运行 `install` 之前，编辑[`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service)，将你想禁用的 `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES` 行设置为 `0`。参见[安装](Installation.zh#写入功能默认启用项)。禁用某个选择加入只会阻止该功能的写入；只读遥测不受影响。

## 我可以在没有任何硬件的情况下使用它吗，例如用于开发或测试？

可以——`./scripts/run-fixture.sh` 完全运行在假 sysroot（`MSI_LINUX_CENTER_SYSROOT`）上，因此不需要任何真实的 MSI 硬件。

## 我的设备不在支持列表中——会怎样？

只要 `msi-ec` 能公开数据，你仍然可以获得只读遥测；写入方法会被拒绝，因为你的固件字符串不会匹配任何已验证配置文件。请运行 `msicenter report`（会隐藏序列号/UUID），并提交 issue/发起讨论以帮助扩展支持——参见[贡献指南](Contributing.zh#在哪里添加设备支持)。

## 为什么 RGB flash-save 与 RGB 颜色/效果是分开的选择加入？

`SetRgbColor` / `SetRgbPresetEffect` 是非持久化的——它们会立即生效，但在重启/断电后会丢失，风险较低。`SaveRgbState()` 会写入控制器的闪存，如果在写入过程中出问题，风险更高且更难恢复，因此 AGENTS.md §24 要求它拥有独立的选择加入（`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`）和 Polkit 操作。它目前也仍在等待物理验证。参见[D-Bus API](D-Bus-API.zh)。

## 守护进程无法启动 / 在 `hidapi` 上构建失败

如果你使用的发行版中打包的 `hidapi`/`libhidapi-libusb` 没有导出该 crate 所期望的符号（在某些 Ubuntu 版本上见过），那么工作区会将 hidapi 静态链接到 `libusb-1.0`，而不是使用发行版的共享库——因此不需要 `libhidapi-*` 运行时包。请确保已安装 `libusb-1.0-0-dev`（或发行版中的等效包）和 CMake，然后使用 `cargo build --release` 重新构建。

## 我应该在哪里报告 bug 或提问？

请在 [GitHub repository](https://github.com/mberkanbicer/MSI-Katana-Center/issues) 提交 issue。对于与硬件相关的问题，请附上 `msicenter report` 输出。
