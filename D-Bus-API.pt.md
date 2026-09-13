<p align="center">
  <sub>
    <a href="D-Bus-API">English</a> ·
    <a href="D-Bus-API.zh">简体中文</a> ·
    <a href="D-Bus-API.tr">Türkçe</a> ·
    <a href="D-Bus-API.de">Deutsch</a> ·
    <a href="D-Bus-API.fr">Français</a> ·
    <a href="D-Bus-API.sv">Svenska</a> ·
    <a href="D-Bus-API.it">Italiano</a> ·
    <b>Português</b> ·
    <a href="D-Bus-API.es">Español</a> ·
    <a href="D-Bus-API.ar">العربية</a> ·
    <a href="D-Bus-API.hi">हिन्दी</a> ·
    <a href="D-Bus-API.ja">日本語</a> ·
    <a href="D-Bus-API.ko">한국어</a>
  </sub>
</p>

# API D-Bus

- Nome do barramento: `org.msilinux.Center`
- Objeto raiz: `/org/msilinux/Center`
- Prefixo da interface: `org.msilinux.Center1`
- Alterações incompatíveis exigem uma nova interface numerada; propriedades e métodos compatíveis podem ser adicionados a `Center1`.

Referência completa:
[`docs/dbus-contract.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/docs/dbus-contract.md).

## Interfaces somente leitura

`org.msilinux.Center1.Device`:

- `Identity` — identidade DMI codificada em JSON, sem números de série nem UUIDs
- `MatchedProfile` — ID do perfil ou string vazia
- `SupportTier` — `unknown` / `documented` / `experimental` / `verified`
- `RuntimeCapabilities` — declaração do modelo em JSON, detecção de backend, legibilidade e nível de suporte por recurso semântico
- `DiagnosticReport` — despejo de suporte JSON da Phase 9, seguro para modelos não correspondidos

`org.msilinux.Center1.Sensors`:

- `EcState` — valores semânticos JSON de `msi-ec`, preservando valores desconhecidos do fornecedor literalmente
- `FanRpm` — nomes de canais hwmon em JSON e valores de RPM
- `Battery` — status, capacidade e limites de carga disponíveis em JSON

`Refresh()` atualiza o estado somente leitura. O sinal `StateChanged()` anuncia dados atualizados das propriedades.

## Métodos de gravação protegidos

Todo método de gravação exige: correspondência exata de firmware, a variável de ambiente de opt-in por recurso correspondente e autorização do Polkit. Todos, exceto RGB, leem de volta o valor aplicado e fazem reversão em caso de falha na gravação ou verificação (consulte [Modelo de segurança](Safety-Model.pt#padrão-de-reversão)).

| Método | Variável de ambiente de opt-in | Ação do Polkit | Verificado |
|---|---|---|---|
| `SetBatteryThresholds(start, end)` | `MSI_LINUX_CENTER_ENABLE_BATTERY_WRITES=1` | `org.msilinux.Center.set-battery-thresholds` | 2026-09-05 |
| `SetFanMode(mode)` | `MSI_LINUX_CENTER_ENABLE_FAN_MODE_WRITES=1` | `org.msilinux.Center.set-fan-mode` | 2026-09-05 |
| `SetCoolerBoost(enabled)` | `MSI_LINUX_CENTER_ENABLE_COOLER_BOOST_WRITES=1` | `org.msilinux.Center.set-cooler-boost` | 2026-09-05 |
| `SetSuperBattery(enabled)` | `MSI_LINUX_CENTER_ENABLE_SUPER_BATTERY_WRITES=1` | `org.msilinux.Center.set-super-battery` | 2026-09-05 |
| `SetWebcam(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_WRITES=1` | `org.msilinux.Center.set-webcam` | 2026-09-07 |
| `SetWebcamBlock(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_BLOCK_WRITES=1` | `org.msilinux.Center.set-webcam-block` | 2026-09-07 |
| `SetFnKey(position)` | `MSI_LINUX_CENTER_ENABLE_FN_KEY_WRITES=1` | `org.msilinux.Center.set-fn-key` | 2026-09-07 |
| `SetRgbColor(zones, r, g, b)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | 2026-09-06 |
| `SetRgbPresetEffect(zones, mode, speed_cs, color_hex, wave_direction)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | compartilha a verificação de cor RGB |
| `SaveRgbState()` | `MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1` | `org.msilinux.Center.set-rgb-save` | pendente |

Notas:

- `SetFanMode` restringe `mode` aos `available_fan_modes` do driver.
- Chamadas de cor/efeito RGB são **não persistentes**; apenas `SaveRgbState()` grava em flash, por isso ele tem seu próprio opt-in e ação do Polkit (AGENTS §24 mantém gravações em flash separadas e de maior risco).
- Valores do modo de efeito RGB: 1 = steady, 2 = breathing, 3 = cycle, 4 = wave; `wave_direction` 0 = right-to-left, 1 = left-to-right. O cliente envia uma única cor `RRGGBB`; o daemon deriva keyframes complementares (cycle: +180°, wave: +120°/+240°) via `msi-hardware::rgb::rotate_hue`.
- Com um opt-in desativado, o daemon recusa com um erro D-Bus `NotSupported` em vez de falhar silenciosamente.
- Endereços EC brutos, caminhos sysfs arbitrários, métodos ACPI/WMI arbitrários e relatórios HID arbitrários nunca são expostos — apenas métodos semânticos e específicos por recurso.

## Equivalentes na CLI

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

`msicenter` nunca precisa de `sudo` (e jamais deve ser executado com ele) — ele se comunica com o daemon privilegiado via D-Bus, que aplica o Polkit por conta própria.

## Notas de implantação

O daemon é executado como root porque os arquivos de limite do kernel pertencem ao root, mas sua unidade systemd remove todas as capacidades Linux de que não precisa. Ele expõe apenas os arquivos semânticos de limite da bateria selecionada do laptop — sem caminhos arbitrários nem primitivas de gravação brutas. A política D-Bus concede propriedade de `org.msilinux.Center` apenas ao root; clientes sem privilégios podem chamá-lo, enquanto o Polkit protege os métodos de gravação.
