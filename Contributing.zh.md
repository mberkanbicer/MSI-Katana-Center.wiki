<p align="center">
  <sub>
    <a href="Contributing">English</a> ·
    <b>简体中文</b> ·
    <a href="Contributing.tr">Türkçe</a> ·
    <a href="Contributing.de">Deutsch</a> ·
    <a href="Contributing.fr">Français</a> ·
    <a href="Contributing.sv">Svenska</a> ·
    <a href="Contributing.it">Italiano</a> ·
    <a href="Contributing.pt">Português</a> ·
    <a href="Contributing.es">Español</a> ·
    <a href="Contributing.ar">العربية</a> ·
    <a href="Contributing.hi">हिन्दी</a> ·
    <a href="Contributing.ja">日本語</a> ·
    <a href="Contributing.ko">한국어</a>
  </sub>
</p>

# 贡献指南

在开始贡献之前，请完整阅读[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)——它是人类贡献者和 AI 贡献者的主要规则集。本页总结了首次提交 PR 最需要关注的部分；它不能替代完整文档。

## 核心原则

**安全性和正确性优先于功能交付速度。** 不要推断未记录的硬件行为，也不要仅因为某个寄存器或协议出现在外部项目中，就添加硬件写入（例如来自其他厂商工具的逆向工程笔记）。

## 任何硬件写入路径的规则

一条新增或修改的写入路径在合并之前必须满足以下要求：

1. **语义化且按功能划分** —— 绝不暴露原始 EC 地址、任意 sysfs 路径、任意 ACPI/WMI 方法或任意 HID 报文。
2. **受固件门控** —— 只能在经过物理验证的精确固件字符串上运行。
3. **必须选择加入** —— 必须有自己专用的 `MSI_LINUX_CENTER_ENABLE_*_WRITES` 环境变量，绝不能并入现有选择加入项。
4. **受 Polkit 门控** —— 必须映射到独立的 Polkit 操作。
5. **具备回读验证和回滚** —— 只要硬件接口支持回读，就必须这样做（RGB 没有回读路径，因此改用视觉验证——这是有文档记录的例外，不是捷径）。
6. **经过物理验证** —— 在声称可用之前，必须已经在参考笔记本上完成验证（或明确标记为未验证/实验性），并将验证记录在 `docs/phase*-*-validation.md` 中。
7. **记录来源信息** —— 必须在设备配置文件（`msi-device-db`）中记录寄存器/行为的来源以及确认方式。

任何跳过上述任一项的 PR 都不会被合并，无论该功能本身工作得多好。

## 未经事先同意禁止的事项

- Phase 5 自定义风扇曲线**代码** —— 在 AGENTS.md §35 中的 EC 表回滚实验于参考固件上满足之前，仅限设计。
- 在没有用户明确确认的自动化/代理上下文中，启用 `MSI_LINUX_CENTER_ENABLE_*_WRITES` 选择加入项，或在真实硬件上运行写入命令。
- MUX 切换实现（Phase 10 仅限研究）。

## 构建与测试

```bash
cargo build --release
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
./scripts/run-fixture.sh          # hardware-free dev/test via fake sysroot
./scripts/run-local-readonly.sh   # read-only on real hardware
```

Qt UI：

```bash
cmake -S crates/msicenter-ui -B crates/msicenter-ui/build
cmake --build crates/msicenter-ui/build -j
```

CI（`.github/workflows/ci.yml`）会在每次 push/PR 上运行 `cargo test` 和 clippy——请确保两者始终保持绿色。

## 提交约定

提交前缀应与其所触及的领域对应：

- `feat:` — 新功能
- `fix:` — 缺陷修复
- `docs:` — 文档（README、wiki 相关文档、注释）
- `ui:` — Qt/QML UI 变更
- `rgb:` — RGB/MysticLight 相关变更
- `scripts:` — 安装/构建/开发脚本
- `packaging:` — systemd 单元、Polkit 策略、D-Bus 策略、deb/rpm 元数据

## 在哪里添加设备支持

新的设备配置文件位于 `data/devices/`（`msi-device-db`）中。每个配置文件都需要 DMI 匹配条件、精确验证过的固件字符串、按功能划分的支持等级以及来源说明。参见[硬件支持](Hardware-Support.zh#添加新设备)。

## 获取帮助

对于硬件支持问题，请附上 `msicenter report` 的输出（不包含序列号），然后提交 issue；对于设计问题，请在为任何涉及新写入路径的内容编写代码之前先发起讨论。
