<p align="center">
  <sub>
    <a href="Home">English</a> ·
    <a href="Home.zh">简体中文</a> ·
    <a href="Home.tr">Türkçe</a> ·
    <a href="Home.de">Deutsch</a> ·
    <a href="Home.fr">Français</a> ·
    <a href="Home.sv">Svenska</a> ·
    <a href="Home.it">Italiano</a> ·
    <a href="Home.pt">Português</a> ·
    <b>Español</b> ·
    <a href="Home.ar">العربية</a> ·
    <a href="Home.hi">हिन्दी</a> ·
    <a href="Home.ja">日本語</a> ·
    <a href="Home.ko">한국어</a>
  </sub>
</p>

# MSI Katana Center

Gestión de hardware de código abierto y nativa de Linux para portátiles MSI. Desarrollado tomando como dispositivo de referencia el **MSI Katana 17 B13VGK** (placa MS-17L5, EC `17L5EMS1.115`). Núcleo en Rust, daemon D-Bus y cliente de escritorio Qt/QML.

Toda escritura de hardware está restringida por firmware, autorizada por Polkit, habilitada mediante opt-in por función, verificada mediante lectura de confirmación y solo se activa tras una verificación física en el portátil de referencia. Consulta [Modelo de seguridad](Safety-Model.es) y [`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md) para ver las reglas completas.

## Contenido de la wiki

- **[Instalación](Installation.es)** — pasos de compilación/instalación, requisitos y ejecución con la fixture
- **[Modelo de seguridad](Safety-Model.es)** — las seis barreras de escritura y los opt-ins predeterminados actuales
- **[Compatibilidad de hardware](Hardware-Support.es)** — dispositivos compatibles y estado de las fases
- **[API de D-Bus](D-Bus-API.es)** — interfaces, métodos y comandos de escritura de la CLI
- **[Contribución](Contributing.es)** — reglas para añadir escrituras de hardware y convenciones de commits
- **[Preguntas frecuentes y solución de problemas](FAQ-and-Troubleshooting.es)** — preguntas e incidencias habituales

## Qué es

Un Center de escritorio y una CLI que leen el estado de shift/fan del EC, temperaturas, RPM y estado de la batería y que, cuando se habilitan mediante opt-in, aplican un pequeño conjunto de escrituras verificadas: umbrales de carga, modo de ventilador, Cooler Boost, Super Battery, webcam/teclas Fn y RGB MysticLight.

## Características

- **Telemetría de solo lectura** — modos de shift/fan del EC, temperaturas de CPU/GPU, temperatura/carga por núcleo, temperatura/carga por GPU, niveles de ventilador y RPM reales, estado de la batería y umbrales de carga, informe de capacidades en tiempo de ejecución
- **Escrituras protegidas y verificadas** — umbrales de carga de la batería, modo de ventilador, Cooler Boost, Super Battery, webcam/webcam-block e intercambio de teclas Fn/Win
- **RGB del teclado** — color fijo y efectos MysticLight MS-1565 (breathing, cycle, wave), no persistentes por defecto; guardado en flash detrás de un opt-in independiente
- **Escenas** — conjuntos con nombre de las escrituras protegidas, con aplicar/importar/exportar en CLI y UI, ejemplos iniciales (Quiet / Cool / Battery saver / Gaming lights), automatización opcional al arranque/al cambiar AC-batería/al nivel de batería/por horario (todo con opt-in y controlado por la UI)
- **Bandeja del sistema** — información emergente con temperaturas/RPM en vivo, acciones rápidas y atajos de teclado (Ctrl+Shift+C/B/L/P)
- **UI de escritorio** — siete páginas (Overview, Cooling, Power, Battery, Keyboard RGB, Scenes, Diagnostics)
- **Diagnóstico comunitario** — `msicenter report` sin números de serie para solicitudes de soporte upstream
- **Fixture con sysroot falso** — desarrollo y pruebas sin hardware mediante `MSI_LINUX_CENTER_SYSROOT`

## Estructura del repositorio

Workspace de Rust (MSRV 1.75): `msi-core`, `msi-device-db`, `msi-hardware`, `msi-dbus`, `msi-daemon`, `msicenter-cli`, además de un cliente de escritorio Qt 6 / QML en `crates/msicenter-ui` (CMake, no es miembro del workspace Cargo). La IPC es D-Bus `org.msilinux.Center`; las escrituras privilegiadas existen solo en el daemon.

## Licencia

Doble licencia MIT o Apache-2.0, a tu elección.

## Descargo de responsabilidad

Este software controla el hardware del portátil mediante el embedded controller (EC), las interfaces de carga de la batería y un controlador RGB USB HID. Las escrituras incorrectas en estas interfaces pueden causar inestabilidad, problemas térmicos, reducción de la vida útil de la batería, pérdida de datos o daños en el hardware/firmware. Se proporciona "tal cual", sin garantía de ningún tipo. Consulta la [sección de descargo de responsabilidad](https://github.com/mberkanbicer/MSI-Katana-Center#disclaimer--use-at-your-own-risk) del README para ver el texto completo. **Tú eres el único responsable de cualquier consecuencia derivada del uso de este software.**
