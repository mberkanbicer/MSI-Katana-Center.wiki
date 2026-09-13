<p align="center">
  <sub>
    <a href="Hardware-Support">English</a> ·
    <b>简体中文</b> ·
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
    <a href="Hardware-Support.ko">한국어</a>
  </sub>
</p>

# 硬件支持

## 受支持的设备

| 设备 | 状态 |
|---|---|
| MSI Katana 17 B13VGK (MS-17L5, EC `17L5EMS1.115`) | 已验证的参考设备 |
| 其他带有 `msi-ec` 的 MSI 笔记本 | 只读遥测；写入受精确固件匹配门控 |
| 未匹配的机型 | 只读 + 诊断报告；通过 `msicenter report` 获得社区支持 |

在运行时报告的支持等级（D-Bus `Device` 接口上的 `RuntimeCapabilities`）：`unknown`、`documented`、`experimental`、`verified`。每个语义功能的来源信息都会按设备记录在 `msi-device-db` 中，且绝不会写入未记录的寄存器。

## 阶段状态

| Phase | Scope | Status |
|---|---|---|
| 0 | 只读硬件勘察 | 完成 |
| 1–2 | 只读核心、设备数据库、运行时能力、夹具 | 完成 |
| 3 | D-Bus 守护进程、systemd 单元、D-Bus 策略、Polkit 操作 | 完成 |
| 4 | 受门控的语义写入（电池阈值、风扇模式、Cooler Boost、Super Battery） | 完成 — 已于 2026-09-05 完成物理验证 |
| 5 | 自定义风扇曲线 | 仅设计研究 — 在进行 EC 表回滚实验之前不允许写入（AGENTS §35 / `docs/phase5-fan-curve-design.md`） |
| 6 | Qt/QML 桌面 UI | 完成 |
| 7 | RGB (MysticLight MS-1565) | `SetRgbColor` 已完成物理验证；效果模式已实现；flash-save 已实现，等待物理测试 |
| 8 | 场景 | 完成 — CLI + UI 已验证 |
| 9 | 社区诊断 | 完成 |
| 10 | MUX | 仅研究 — 不做实现 |

## 添加新设备

设备支持通过 `msi-device-db` 实现数据驱动（JSON 配置文件位于 `data/devices/`）。每个配置文件记录：

- DMI 匹配条件（主板名称等）
- 视为已验证的精确 EC 固件字符串
- 每项功能的支持等级和来源说明
- （针对 RGB）USB VID/PID 和控制器布局

新的设备配置文件必须遵循[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)中的来源规则——不能仅因为某个寄存器或协议出现在其他项目中就将其加入；它必须有文档依据或经过物理验证。流程请参见[贡献指南](Contributing.zh)。

## 诊断

`msicenter report` 会生成经过脱敏处理的诊断转储——内核版本、已加载模块和设备状态——**不包含序列号或 UUID**，用于为未匹配或仅部分支持的设备提交上游支持请求。参见 `docs/phase9-diagnostics.md`。
