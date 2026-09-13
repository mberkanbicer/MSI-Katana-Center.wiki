<p align="center">
  <sub>
    <a href="Home">English</a> ·
    <b>简体中文</b> ·
    <a href="Home.tr">Türkçe</a> ·
    <a href="Home.de">Deutsch</a> ·
    <a href="Home.fr">Français</a> ·
    <a href="Home.sv">Svenska</a> ·
    <a href="Home.it">Italiano</a> ·
    <a href="Home.pt">Português</a> ·
    <a href="Home.es">Español</a> ·
    <a href="Home.ar">العربية</a> ·
    <a href="Home.hi">हिन्दी</a> ·
    <a href="Home.ja">日本語</a> ·
    <a href="Home.ko">한국어</a>
  </sub>
</p>

# MSI Katana Center

面向 MSI 笔记本的 Linux 原生开源硬件管理工具。以 **MSI Katana 17 B13VGK**（主板 MS-17L5，EC `17L5EMS1.115`）作为参考设备开发。采用 Rust 核心、D-Bus 守护进程和 Qt/QML 桌面客户端。

每一次硬件写入都受到固件门控、Polkit 授权、按功能单独选择加入、写后回读验证，并且只有在参考笔记本上完成物理验证后才会启用。完整规则请参见[安全模型](Safety-Model.zh)和[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)。

## Wiki 内容

- **[安装](Installation.zh)** — 构建/安装步骤、依赖要求、如何基于夹具运行
- **[安全模型](Safety-Model.zh)** — 六层写入门控以及当前默认启用项
- **[硬件支持](Hardware-Support.zh)** — 支持的设备与阶段状态
- **[D-Bus API](D-Bus-API.zh)** — 接口、方法和 CLI 写入命令
- **[贡献指南](Contributing.zh)** — 添加硬件写入路径的规则、提交约定
- **[常见问题与故障排查](FAQ-and-Troubleshooting.zh)** — 常见问题与故障

## 项目简介

这是一个桌面控制中心和 CLI，可读取 EC 档位/风扇状态、温度、RPM 和电池状态；在启用相应选项后，还可以执行一小组已经验证过的写入操作：充电阈值、风扇模式、Cooler Boost、Super Battery、摄像头/Fn 键以及 MysticLight RGB。

## 功能

- **只读遥测** — EC 档位/风扇模式、CPU/GPU 温度、每核心温度/负载、每 GPU 温度/负载、风扇档位和实际 RPM、电池状态与充电阈值、运行时能力报告
- **受门控并经验证的写入** — 电池充电阈值、风扇模式、Cooler Boost、Super Battery、摄像头/摄像头屏蔽、Fn/Win 键交换
- **键盘 RGB** — MysticLight MS-1565 固定颜色和效果（呼吸、循环、波浪），默认非持久化；写入闪存保存需要单独选择加入
- **场景** — 对受门控写入的具名组合，支持 CLI 和 UI 的应用/导入/导出，提供入门示例（Quiet / Cool / Battery saver / Gaming lights），并支持可选的启动时/交流电与电池切换/电量级别/定时自动化（全部为选择加入，且完全由 UI 管理）
- **系统托盘** — 实时温度/RPM 工具提示、快捷操作、键盘快捷键（Ctrl+Shift+C/B/L/P）
- **桌面 UI** — 七个页面（Overview、Cooling、Power、Battery、Keyboard RGB、Scenes、Diagnostics）
- **社区诊断** — `msicenter report` 不包含序列号，可用于上游支持请求
- **假 sysroot 夹具** — 通过 `MSI_LINUX_CENTER_SYSROOT` 实现无需硬件的开发与测试

## 仓库结构

Rust 工作区（MSRV 1.75）：`msi-core`、`msi-device-db`、`msi-hardware`、`msi-dbus`、`msi-daemon`、`msicenter-cli`，以及位于 `crates/msicenter-ui` 中的 Qt 6 / QML 桌面客户端（使用 CMake，不属于 Cargo 工作区成员）。IPC 使用 D-Bus `org.msilinux.Center`；特权写入仅存在于守护进程中。

## 许可证

采用 MIT 或 Apache-2.0 双许可证，你可自行选择其一。

## 免责声明

本软件通过嵌入式控制器（EC）、电池充电接口以及 USB HID RGB 控制器控制笔记本硬件。对这些接口的错误写入可能导致系统不稳定、散热问题、电池寿命缩短、数据丢失，或硬件/固件损坏。软件按“原样”提供，不附带任何形式的保证。完整文本请参见 README 中的[免责声明部分](https://github.com/mberkanbicer/MSI-Katana-Center#disclaimer--use-at-your-own-risk)。**使用本软件所产生的任何后果均由你自行承担。**
