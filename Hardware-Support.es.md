<p align="center">
  <sub>
    <a href="Hardware-Support">English</a> ·
    <a href="Hardware-Support.zh">简体中文</a> ·
    <a href="Hardware-Support.tr">Türkçe</a> ·
    <a href="Hardware-Support.de">Deutsch</a> ·
    <a href="Hardware-Support.fr">Français</a> ·
    <a href="Hardware-Support.sv">Svenska</a> ·
    <a href="Hardware-Support.it">Italiano</a> ·
    <a href="Hardware-Support.pt">Português</a> ·
    <b>Español</b> ·
    <a href="Hardware-Support.ar">العربية</a> ·
    <a href="Hardware-Support.hi">हिन्दी</a> ·
    <a href="Hardware-Support.ja">日本語</a> ·
    <a href="Hardware-Support.ko">한국어</a>
  </sub>
</p>

# Compatibilidad de hardware

## Dispositivos compatibles

| Dispositivo | Estado |
|---|---|
| MSI Katana 17 B13VGK (MS-17L5, EC `17L5EMS1.115`) | dispositivo de referencia verificado |
| Otros portátiles MSI con `msi-ec` | telemetría de solo lectura; escrituras protegidas por coincidencia exacta de firmware |
| Modelos no coincidentes | solo lectura + informe de diagnóstico; soporte comunitario mediante `msicenter report` |

Los niveles de soporte informados en tiempo de ejecución (`RuntimeCapabilities` en la interfaz D-Bus `Device`) son: `unknown`, `documented`, `experimental`, `verified`. La procedencia de cada función semántica se registra por dispositivo en `msi-device-db`, y nunca se escribe un registro no documentado.

## Estado de las fases

| Fase | Alcance | Estado |
|---|---|---|
| 0 | reconocimiento de hardware de solo lectura | completado |
| 1–2 | núcleo de solo lectura, base de datos de dispositivos, capacidades en tiempo de ejecución, fixture | completado |
| 3 | daemon D-Bus, unidad systemd, política D-Bus, acciones de Polkit | completado |
| 4 | escrituras semánticas protegidas (umbrales de batería, modo de ventilador, Cooler Boost, Super Battery) | completado — verificado físicamente el 2026-09-05 |
| 5 | curvas de ventilador personalizadas | solo estudio de diseño — sin escrituras hasta el experimento de reversión de la tabla EC (AGENTS §35 / `docs/phase5-fan-curve-design.md`) |
| 6 | UI de escritorio Qt/QML | completado |
| 7 | RGB (MysticLight MS-1565) | `SetRgbColor` verificado físicamente; modos de efecto implementados; flash-save implementado, prueba física pendiente |
| 8 | escenas | completado — CLI + UI validadas |
| 9 | diagnóstico comunitario | completado |
| 10 | MUX | solo investigación — sin implementación |

## Añadir un nuevo dispositivo

La compatibilidad con dispositivos se basa en datos mediante `msi-device-db` (perfiles JSON en `data/devices/`). Cada perfil registra:

- criterios de coincidencia DMI (nombre de la placa, etc.)
- cadena(s) exacta(s) de firmware EC consideradas verificadas
- nivel de soporte por función y notas de procedencia
- (para RGB) el USB VID/PID y el diseño del controlador

Los nuevos perfiles de dispositivos deben seguir las reglas de procedencia de [`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md): no puede añadirse ningún registro ni protocolo solo porque aparezca en otro proyecto; debe estar documentado o verificado físicamente. Consulta [Contribución](Contributing.es) para ver el proceso.

## Diagnóstico

`msicenter report` genera un volcado de diagnóstico redactado — versión del kernel, módulos cargados y estado del dispositivo — **sin números de serie ni UUID**, pensado para abrir solicitudes de soporte upstream para dispositivos no coincidentes o parcialmente compatibles. Consulta `docs/phase9-diagnostics.md`.
