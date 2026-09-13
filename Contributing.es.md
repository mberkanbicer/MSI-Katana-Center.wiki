<p align="center">
  <sub>
    <a href="Contributing">English</a> ·
    <a href="Contributing.zh">简体中文</a> ·
    <a href="Contributing.tr">Türkçe</a> ·
    <a href="Contributing.de">Deutsch</a> ·
    <a href="Contributing.fr">Français</a> ·
    <a href="Contributing.sv">Svenska</a> ·
    <a href="Contributing.it">Italiano</a> ·
    <a href="Contributing.pt">Português</a> ·
    <b>Español</b> ·
    <a href="Contributing.ar">العربية</a> ·
    <a href="Contributing.hi">हिन्दी</a> ·
    <a href="Contributing.ja">日本語</a> ·
    <a href="Contributing.ko">한국어</a>
  </sub>
</p>

# Contribución

Lee [`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md) por completo antes de contribuir: es el conjunto principal de reglas tanto para colaboradores humanos como para colaboradores de IA. Esta página resume las partes más importantes para un primer PR; no sustituye al documento completo.

## Principio central

**La seguridad y la corrección tienen prioridad sobre la velocidad de entrega de funciones.** No deduzcas comportamientos de hardware no documentados y no añadas escrituras de hardware solo porque un registro o protocolo aparezca en un proyecto externo (por ejemplo, notas de ingeniería inversa de la herramienta de otro proveedor).

## Reglas para cualquier ruta de escritura de hardware

Una ruta de escritura nueva o modificada debe, antes de poder fusionarse:

1. Ser **semántica y específica por función**: nunca exponer direcciones EC sin procesar, rutas sysfs arbitrarias, métodos ACPI/WMI arbitrarios ni informes HID arbitrarios.
2. Estar **restringida por firmware**: ejecutarse solo con una cadena de firmware exacta y verificada físicamente.
3. Ser **opt-in**: estar detrás de su propia variable de entorno dedicada `MSI_LINUX_CENTER_ENABLE_*_WRITES`, nunca agrupada dentro de un opt-in existente.
4. Estar **protegida por Polkit**: asignada a su propia acción de Polkit.
5. Tener **verificación mediante lectura de confirmación y reversión** siempre que la interfaz de hardware permita leer el valor de vuelta (RGB, que no tiene ruta de lectura de confirmación, usa verificación visual en su lugar; se documenta como excepción, no como atajo).
6. Estar **verificada físicamente** en el portátil de referencia (o claramente marcada como no verificada/experimental) antes de afirmarse que funciona, con la verificación registrada en `docs/phase*-*-validation.md`.
7. Tener la **procedencia** registrada en el perfil del dispositivo (`msi-device-db`): de dónde salió el registro/comportamiento y cómo se confirmó.

Los PR que omitan cualquiera de estos puntos no se fusionarán, independientemente de lo bien que funcione el resto de la función.

## Prohibido sin consentimiento previo

- Código de **Phase 5 custom fan curve**: solo diseño hasta que el experimento de reversión de la tabla EC en AGENTS.md §35 se haya completado en el firmware de referencia.
- Habilitar opt-ins `MSI_LINUX_CENTER_ENABLE_*_WRITES` o ejecutar comandos de escritura contra hardware real desde un contexto automatizado/de agente sin la confirmación explícita del usuario.
- Implementación de MUX switching (Phase 10 es solo investigación).

## Compilación y pruebas

```bash
cargo build --release
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
./scripts/run-fixture.sh          # hardware-free dev/test via fake sysroot
./scripts/run-local-readonly.sh   # read-only on real hardware
```

UI de Qt:

```bash
cmake -S crates/msicenter-ui -B crates/msicenter-ui/build
cmake --build crates/msicenter-ui/build -j
```

La CI (`.github/workflows/ci.yml`) ejecuta `cargo test` y clippy en cada push/PR; mantén ambos en verde.

## Convenciones de commits

Usa como prefijo del commit el área que tocan:

- `feat:` — nueva funcionalidad
- `fix:` — correcciones de errores
- `docs:` — documentación (README, documentación adyacente a la wiki, comentarios)
- `ui:` — cambios en la UI Qt/QML
- `rgb:` — cambios específicos de RGB/MysticLight
- `scripts:` — scripts de instalación/compilación/desarrollo
- `packaging:` — unidades systemd, política de Polkit, política D-Bus y metadatos deb/rpm

## Dónde añadir compatibilidad para un nuevo dispositivo

Los nuevos perfiles de dispositivo viven en `data/devices/` (`msi-device-db`). Cada perfil necesita criterios de coincidencia DMI, cadena(s) exacta(s) de firmware verificado, un nivel de soporte por función y notas de procedencia. Consulta [Compatibilidad de hardware](Hardware-Support.es#añadir-un-nuevo-dispositivo).

## Obtener ayuda

Abre una issue con la salida de `msicenter report` (sin números de serie incluidos) para preguntas de compatibilidad de hardware, o inicia una discussion para preguntas de diseño antes de escribir código para cualquier cambio que toque una nueva ruta de escritura.
