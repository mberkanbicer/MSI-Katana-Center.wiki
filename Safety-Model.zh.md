<p align="center">
  <sub>
    <a href="Safety-Model">English</a> ·
    <b>简体中文</b> ·
    <a href="Safety-Model.tr">Türkçe</a> ·
    <a href="Safety-Model.de">Deutsch</a> ·
    <a href="Safety-Model.fr">Français</a> ·
    <a href="Safety-Model.sv">Svenska</a> ·
    <a href="Safety-Model.it">Italiano</a> ·
    <a href="Safety-Model.pt">Português</a> ·
    <a href="Safety-Model.es">Español</a> ·
    <a href="Safety-Model.ar">العربية</a> ·
    <a href="Safety-Model.hi">हिन्दी</a> ·
    <a href="Safety-Model.ja">日本語</a> ·
    <a href="Safety-Model.ko">한국어</a>
  </sub>
</p>

# 安全模型

MSI Katana Center 通过嵌入式控制器（EC）、Linux `power_supply` 电池接口以及 USB HID RGB 控制器来控制硬件。每一条写入路径在接触硬件之前都必须经过六层门控。

1. **固件门** — 只有当设备的 EC 固件与经过物理验证的固件字符串**完全匹配**时，写入才会运行（参考设备上为 `17L5EMS1.115`）。
2. **选择加入门** — 每个写入类别都有自己独立的守护进程环境变量。随附的 systemd 单元默认启用电池、风扇模式、cooler-boost、RGB、摄像头、摄像头屏蔽和 fn-key；Super Battery 与 RGB flash-save 保持关闭。如何更改请参见[安装](Installation.zh#写入功能默认启用项)。
3. **Polkit 门** — 每个 D-Bus 写入方法都映射到独立的 Polkit 操作；守护进程会在写入前要求授权。
4. **回读验证** — EC 和电池写入在应用后都会回读，并与请求值比较；写入失败或结果不匹配时会回滚到先前状态。
5. **物理验证** — 一条写入路径只有在参考笔记本上实际执行过，并且结果已记录在 `docs/phase4-*-validation.md` 及相关设计文档后，才会随项目发布。
6. **不做猜测** — 永远不会写入未记录的寄存器；每个硬件功能的来源信息都会记录在设备配置文件（`msi-device-db`）中。

## 信任边界

- Qt/QML UI 和 CLI（`msicenter`）**始终是非特权的**。绝不要用 `sudo` 运行它们。
- `msi-daemon` 以 root 身份运行（内核阈值文件归 root 所有），但其 systemd 单元会移除所有不需要的 Linux capabilities。
- 固件门、边界验证、回读和回滚检查都位于守护进程中——绝不会放在 UI 或 CLI 中——因此不会因为客户端被攻破或存在缺陷而绕过信任边界。
- D-Bus 策略只授予 root 对 `org.msilinux.Center` 的所有权；非特权客户端可以调用它，而 Polkit 会逐一保护每个写入方法。

## 回滚模式

`msi-hardware` 中每个受门控的写入函数都遵循相同的模式：

1. 读取先前的值。
2. 写入新值。如果发生 I/O 失败，则尝试回滚到先前值，并返回错误（区分回滚成功与回滚失败）。
3. 回读已应用的值。
4. 与请求值进行比较。如果不匹配，则尝试回滚并返回验证错误。

这适用于电池阈值、风扇模式、Cooler Boost、Super Battery、摄像头、摄像头屏蔽以及 Fn/Win 键写入。RGB 写入则采用视觉验证模型（USB HID 设备不存在回读机制），并且**不会进行 flash-save**，除非启用了单独的、更高风险的 RGB flash 选择加入。

## 延后 / 禁止的工作

- **Phase 5 自定义风扇曲线**：在记录同意门控的 EC 表回滚实验之前，代码**被禁止**（参见 `docs/phase5-fan-curve-design.md` 和 AGENTS.md §35）。仅限设计——不做实现。
- **RGB flash-save**：已实现，但由独立的选择加入（`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`）和 Polkit 操作（`org.msilinux.Center.set-rgb-save`）门控；物理验证仍在等待中。
- **MUX 切换（Phase 10）**：仅限研究，不做实现。参见 `docs/deferred-features-research.md`。

## 免责声明

本软件通过嵌入式控制器（EC）、电池充电接口以及 USB HID RGB 控制器控制笔记本硬件。对这些接口的错误写入可能导致系统不稳定、散热问题、电池寿命缩短、数据丢失，或硬件/固件损坏。

本项目按“原样”提供，不附带任何形式的明示或暗示保证。作者和贡献者对因使用本软件而导致的任何损坏、数据丢失或故障概不承担责任——包括对你的笔记本、电池、键盘或任何其他硬件造成的损坏。

上述缓解措施（固件门控、按功能单独选择加入、Polkit 授权、回读验证、在参考设备上的物理验证）可以降低风险，但不能完全消除风险。它们是尽力而为的工程措施，而不是保证。

- 行为只在 **MSI Katana 17 B13VGK**（EC `17L5EMS1.115`）上进行了物理验证；其他机型虽然受到门控，但尚未验证。
- 不要在你无法承受损坏的笔记本上使用本软件，也不要在关键硬件上启用写入选择加入。
- 如果你不确定，请只使用只读遥测功能。

**请务必谨慎。使用本软件所产生的任何后果均由你自行承担。**
