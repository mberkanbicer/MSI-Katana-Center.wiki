<p align="center">
  <sub>
    <a href="D-Bus-API">English</a> ·
    <b>简体中文</b> ·
    <a href="D-Bus-API.tr">Türkçe</a> ·
    <a href="D-Bus-API.de">Deutsch</a> ·
    <a href="D-Bus-API.fr">Français</a> ·
    <a href="D-Bus-API.sv">Svenska</a> ·
    <a href="D-Bus-API.it">Italiano</a> ·
    <a href="D-Bus-API.pt">Português</a> ·
    <a href="D-Bus-API.es">Español</a> ·
    <a href="D-Bus-API.ar">العربية</a> ·
    <a href="D-Bus-API.hi">हिन्दी</a> ·
    <a href="D-Bus-API.ja">日本語</a> ·
    <a href="D-Bus-API.ko">한국어</a>
  </sub>
</p>

# D-Bus API

- 总线名称：`org.msilinux.Center`
- 根对象：`/org/msilinux/Center`
- 接口前缀：`org.msilinux.Center1`
- 破坏性变更需要新的编号接口；兼容的属性和方法可以继续添加到 `Center1`。

完整参考：[`docs/dbus-contract.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/docs/dbus-contract.md)。

## 只读接口

`org.msilinux.Center1.Device`：

- `Identity` — JSON 编码的 DMI 标识，不包含序列号或 UUID
- `MatchedProfile` — 配置文件 ID 或空字符串
- `SupportTier` — `unknown` / `documented` / `experimental` / `verified`
- `RuntimeCapabilities` — 每个语义功能的 JSON 模型声明、后端检测、可读性和支持等级
- `DiagnosticReport` — JSON Phase 9 支持转储，可安全用于未匹配机型

`org.msilinux.Center1.Sensors`：

- `EcState` — JSON 语义化 `msi-ec` 数值，未知的厂商值按原样保留
- `FanRpm` — JSON hwmon 通道名称和 RPM 数值
- `Battery` — JSON 状态、容量和可用的充电阈值

`Refresh()` 用于刷新只读状态。`StateChanged()` 信号会通知属性数据已刷新。

## 受门控保护的写入方法

每个写入方法都要求：精确固件匹配、对应的按功能单独选择加入环境变量，以及 Polkit 授权。除 RGB 外，所有写入都会回读已应用的值，并在写入或验证失败时回滚（参见[安全模型](Safety-Model.zh#回滚模式)）。

| 方法 | 选择加入环境变量 | Polkit 操作 | 已验证 |
|---|---|---|---|
| `SetBatteryThresholds(start, end)` | `MSI_LINUX_CENTER_ENABLE_BATTERY_WRITES=1` | `org.msilinux.Center.set-battery-thresholds` | 2026-09-05 |
| `SetFanMode(mode)` | `MSI_LINUX_CENTER_ENABLE_FAN_MODE_WRITES=1` | `org.msilinux.Center.set-fan-mode` | 2026-09-05 |
| `SetCoolerBoost(enabled)` | `MSI_LINUX_CENTER_ENABLE_COOLER_BOOST_WRITES=1` | `org.msilinux.Center.set-cooler-boost` | 2026-09-05 |
| `SetSuperBattery(enabled)` | `MSI_LINUX_CENTER_ENABLE_SUPER_BATTERY_WRITES=1` | `org.msilinux.Center.set-super-battery` | 2026-09-05 |
| `SetWebcam(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_WRITES=1` | `org.msilinux.Center.set-webcam` | 2026-09-07 |
| `SetWebcamBlock(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_BLOCK_WRITES=1` | `org.msilinux.Center.set-webcam-block` | 2026-09-07 |
| `SetFnKey(position)` | `MSI_LINUX_CENTER_ENABLE_FN_KEY_WRITES=1` | `org.msilinux.Center.set-fn-key` | 2026-09-07 |
| `SetRgbColor(zones, r, g, b)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | 2026-09-06 |
| `SetRgbPresetEffect(zones, mode, speed_cs, color_hex, wave_direction)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | 与 RGB 颜色验证共用 |
| `SaveRgbState()` | `MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1` | `org.msilinux.Center.set-rgb-save` | 待定 |

说明：

- `SetFanMode` 会将 `mode` 限制为驱动程序的 `available_fan_modes`。
- RGB 颜色/效果调用是**非持久化**的；只有 `SaveRgbState()` 会写入闪存，因此它才有独立的选择加入和 Polkit 操作（AGENTS §24 要求将闪存写入单独处理，并视为更高风险）。
- RGB 效果模式值：1 = steady，2 = breathing，3 = cycle，4 = wave；`wave_direction` 0 = right-to-left，1 = left-to-right。客户端发送一个 `RRGGBB` 颜色；守护进程通过 `msi-hardware::rgb::rotate_hue` 推导出配套关键帧（cycle：+180°，wave：+120°/+240°）。
- 当某个选择加入被禁用时，守护进程会以 `NotSupported` D-Bus 错误拒绝，而不是静默失败。
- 永远不会暴露原始 EC 地址、任意 sysfs 路径、任意 ACPI/WMI 方法或任意 HID 报文——只暴露语义化、按功能划分的方法。

## 对应的 CLI 命令

```bash
msicenter battery-thresholds START END      # e.g. 80 90
msicenter fan-mode auto|silent|advanced
msicenter cooler-boost on|off
msicenter super-battery on|off
msicenter webcam on|off
msicenter webcam-block on|off
msicenter fn-key left|right
msicenter rgb-color ZONE_MASK RRGGBB        # non-persistent
msicenter rgb-effect ZONE_MASK MODE SPEED_S COLORS
msicenter rgb-save                          # persistent flash save (separate opt-in)
msicenter panic-reset                       # Cooler Boost off, Super Battery off, fan auto
msicenter scene list|examples|apply NAME
```

`msicenter` 永远不需要（也绝不能用）`sudo` 运行——它通过 D-Bus 与特权守护进程通信，而守护进程自身会强制执行 Polkit。

## 部署说明

守护进程以 root 身份运行，因为内核阈值文件归 root 所有，但其 systemd 单元会移除所有不需要的 Linux capabilities。它只暴露所选笔记本电池的语义阈值文件——不会暴露任意路径或原始写入原语。D-Bus 策略只授予 root 对 `org.msilinux.Center` 的所有权；非特权客户端可以调用它，而 Polkit 会保护写入方法。
