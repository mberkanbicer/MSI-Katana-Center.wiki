<p align="center">
  <sub>
    <a href="D-Bus-API">English</a> ·
    <a href="D-Bus-API.zh">简体中文</a> ·
    <a href="D-Bus-API.tr">Türkçe</a> ·
    <a href="D-Bus-API.de">Deutsch</a> ·
    <a href="D-Bus-API.fr">Français</a> ·
    <a href="D-Bus-API.sv">Svenska</a> ·
    <a href="D-Bus-API.it">Italiano</a> ·
    <a href="D-Bus-API.pt">Português</a> ·
    <b>Español</b> ·
    <a href="D-Bus-API.ar">العربية</a> ·
    <a href="D-Bus-API.hi">हिन्दी</a> ·
    <a href="D-Bus-API.ja">日本語</a> ·
    <a href="D-Bus-API.ko">한국어</a>
  </sub>
</p>

# API de D-Bus

- Nombre del bus: `org.msilinux.Center`
- Objeto raíz: `/org/msilinux/Center`
- Prefijo de interfaz: `org.msilinux.Center1`
- Los cambios incompatibles requieren una nueva interfaz numerada; las propiedades y métodos compatibles pueden añadirse a `Center1`.

Referencia completa:
[`docs/dbus-contract.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/docs/dbus-contract.md).

## Interfaces de solo lectura

`org.msilinux.Center1.Device`:

- `Identity` — identidad DMI codificada en JSON, sin números de serie ni UUID
- `MatchedProfile` — ID del perfil o cadena vacía
- `SupportTier` — `unknown` / `documented` / `experimental` / `verified`
- `RuntimeCapabilities` — declaración del modelo en JSON, detección de backend, legibilidad y nivel de soporte por función semántica
- `DiagnosticReport` — volcado JSON de soporte de la Phase 9, seguro para modelos no coincidentes

`org.msilinux.Center1.Sensors`:

- `EcState` — valores semánticos JSON de `msi-ec`, conservando literalmente los valores desconocidos del proveedor
- `FanRpm` — nombres de canales hwmon y valores RPM en JSON
- `Battery` — estado, capacidad y umbrales de carga disponibles en JSON

`Refresh()` actualiza el estado de solo lectura. La señal `StateChanged()` anuncia datos actualizados de las propiedades.

## Métodos de escritura protegidos

Cada método de escritura requiere: coincidencia exacta de firmware, la variable de entorno de opt-in por función correspondiente y autorización de Polkit. Todos, excepto RGB, leen de nuevo el valor aplicado y revierten ante fallos de escritura o verificación (consulta [Modelo de seguridad](Safety-Model.es#patrón-de-reversión)).

| Método | Variable de entorno de opt-in | Acción de Polkit | Verificado |
|---|---|---|---|
| `SetBatteryThresholds(start, end)` | `MSI_LINUX_CENTER_ENABLE_BATTERY_WRITES=1` | `org.msilinux.Center.set-battery-thresholds` | 2026-09-05 |
| `SetFanMode(mode)` | `MSI_LINUX_CENTER_ENABLE_FAN_MODE_WRITES=1` | `org.msilinux.Center.set-fan-mode` | 2026-09-05 |
| `SetCoolerBoost(enabled)` | `MSI_LINUX_CENTER_ENABLE_COOLER_BOOST_WRITES=1` | `org.msilinux.Center.set-cooler-boost` | 2026-09-05 |
| `SetSuperBattery(enabled)` | `MSI_LINUX_CENTER_ENABLE_SUPER_BATTERY_WRITES=1` | `org.msilinux.Center.set-super-battery` | 2026-09-05 |
| `SetWebcam(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_WRITES=1` | `org.msilinux.Center.set-webcam` | 2026-09-07 |
| `SetWebcamBlock(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_BLOCK_WRITES=1` | `org.msilinux.Center.set-webcam-block` | 2026-09-07 |
| `SetFnKey(position)` | `MSI_LINUX_CENTER_ENABLE_FN_KEY_WRITES=1` | `org.msilinux.Center.set-fn-key` | 2026-09-07 |
| `SetRgbColor(zones, r, g, b)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | 2026-09-06 |
| `SetRgbPresetEffect(zones, mode, speed_cs, color_hex, wave_direction)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | comparte la verificación de color RGB |
| `SaveRgbState()` | `MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1` | `org.msilinux.Center.set-rgb-save` | pendiente |

Notas:

- `SetFanMode` restringe `mode` a los `available_fan_modes` del controlador.
- Las llamadas de color/efecto RGB son **no persistentes**; solo `SaveRgbState()` escribe en flash, por eso tiene su propio opt-in y acción de Polkit (AGENTS §24 mantiene las escrituras en flash separadas y con mayor riesgo).
- Valores del modo de efecto RGB: 1 = steady, 2 = breathing, 3 = cycle, 4 = wave; `wave_direction` 0 = right-to-left, 1 = left-to-right. El cliente envía un único color `RRGGBB`; el daemon deriva keyframes complementarios (cycle: +180°, wave: +120°/+240°) mediante `msi-hardware::rgb::rotate_hue`.
- Con un opt-in desactivado, el daemon rechaza la operación con un error D-Bus `NotSupported` en lugar de fallar silenciosamente.
- Nunca se exponen direcciones EC sin procesar, rutas sysfs arbitrarias, métodos ACPI/WMI arbitrarios ni informes HID arbitrarios; solo métodos semánticos y específicos por función.

## Equivalentes en la CLI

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

`msicenter` nunca necesita `sudo` (y no debe ejecutarse con él) porque se comunica con el daemon privilegiado mediante D-Bus, que aplica Polkit por sí mismo.

## Notas de despliegue

El daemon se ejecuta como root porque los archivos de umbral del kernel pertenecen a root, pero su unidad systemd elimina todas las capacidades de Linux que no necesita. Solo expone los archivos semánticos de umbral de la batería seleccionada del portátil; no ofrece rutas arbitrarias ni primitivas de escritura sin procesar. La política de D-Bus concede la propiedad de `org.msilinux.Center` únicamente a root; los clientes no privilegiados pueden llamarlo, mientras que Polkit protege los métodos de escritura.
