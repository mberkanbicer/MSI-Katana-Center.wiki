<p align="center">
  <sub>
    <a href="Safety-Model">English</a> ·
    <a href="Safety-Model.zh">简体中文</a> ·
    <a href="Safety-Model.tr">Türkçe</a> ·
    <a href="Safety-Model.de">Deutsch</a> ·
    <a href="Safety-Model.fr">Français</a> ·
    <a href="Safety-Model.sv">Svenska</a> ·
    <a href="Safety-Model.it">Italiano</a> ·
    <a href="Safety-Model.pt">Português</a> ·
    <b>Español</b> ·
    <a href="Safety-Model.ar">العربية</a> ·
    <a href="Safety-Model.hi">हिन्दी</a> ·
    <a href="Safety-Model.ja">日本語</a> ·
    <a href="Safety-Model.ko">한국어</a>
  </sub>
</p>

# Modelo de seguridad

MSI Katana Center controla el hardware mediante el embedded controller (EC), las interfaces Linux `power_supply` de batería y un controlador RGB USB HID. Toda ruta de escritura pasa por seis barreras en capas antes de tocar el hardware.

1. **Barrera de firmware** — las escrituras solo se ejecutan cuando el firmware EC del dispositivo coincide exactamente con una cadena de firmware verificada físicamente (`17L5EMS1.115` en el dispositivo de referencia).
2. **Barrera de opt-in** — cada familia de escrituras está detrás de su propia variable de entorno del daemon por función. La unidad systemd distribuida habilita por defecto battery, fan-mode, cooler-boost, RGB, webcam, webcam-block y fn-key (Super Battery y RGB flash-save siguen desactivados). Consulta [Instalación](Installation.es#valores-predeterminados-de-opt-in-para-escrituras) para saber cómo cambiarlo.
3. **Barrera de Polkit** — cada método de escritura de D-Bus se asigna a su propia acción de Polkit; el daemon exige autorización antes de escribir.
4. **Verificación mediante lectura de confirmación** — las escrituras del EC y de la batería se leen de nuevo después de aplicarse y se comparan con el valor solicitado; las escrituras fallidas o no coincidentes revierten al estado anterior.
5. **Verificación física** — una ruta de escritura solo se distribuye después de haberse probado en el portátil de referencia y de haberse registrado el resultado en `docs/phase4-*-validation.md` y en la documentación de diseño relacionada.
6. **Sin adivinaciones** — nunca se escriben registros no documentados; la procedencia de cada función de hardware se registra en el perfil del dispositivo (`msi-device-db`).

## Límite de confianza

- La UI de Qt/QML y la CLI (`msicenter`) son **siempre no privilegiadas**. No las ejecutes nunca con `sudo`.
- `msi-daemon` se ejecuta como root (los archivos de umbral del kernel pertenecen a root), pero su unidad systemd elimina todas las capacidades de Linux que no necesita.
- Las barreras de firmware, la validación de límites, la lectura de confirmación y las comprobaciones de reversión viven en el daemon — nunca en la UI ni en la CLI — para que el límite de confianza no pueda ser eludido por un cliente comprometido o defectuoso.
- La política de D-Bus concede la propiedad de `org.msilinux.Center` únicamente a root; los clientes no privilegiados pueden llamarlo, mientras que Polkit protege cada método de escritura de forma individual.

## Patrón de reversión

Cada función de escritura protegida en `msi-hardware` sigue el mismo patrón:

1. Leer el valor anterior.
2. Escribir el valor nuevo. Si hay un fallo de I/O, intentar revertir al valor anterior y devolver un error (distinguiendo una reversión limpia de una reversión fallida).
3. Leer de nuevo el valor aplicado.
4. Compararlo con el valor solicitado. Si no coincide, intentar la reversión y devolver un error de verificación.

Esto se aplica a las escrituras de umbrales de batería, modo de ventilador, Cooler Boost, Super Battery, webcam, webcam-block y teclas Fn/Win. Las escrituras RGB usan en su lugar un modelo de verificación visual (no existe lectura de confirmación en el dispositivo USB HID), con **sin flash-save** a menos que esté habilitado el opt-in independiente y de mayor riesgo para escritura en flash RGB.

## Trabajo aplazado / prohibido

- **Phase 5 custom fan curves**: el código está **prohibido** hasta que se registre un experimento de reversión de tabla EC con consentimiento (consulta `docs/phase5-fan-curve-design.md` y AGENTS.md §35). Solo diseño, sin implementación.
- **RGB flash-save**: implementado, pero protegido por su propio opt-in (`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) y acción de Polkit (`org.msilinux.Center.set-rgb-save`); la verificación física sigue pendiente.
- **MUX switching (Phase 10)**: solo investigación, sin implementación. Consulta `docs/deferred-features-research.md`.

## Descargo de responsabilidad

Este software controla el hardware del portátil mediante el embedded controller (EC), las interfaces de carga de la batería y un controlador RGB USB HID. Las escrituras incorrectas en estas interfaces pueden causar inestabilidad, problemas térmicos, reducción de la vida útil de la batería, pérdida de datos o daños en el hardware/firmware.

Este proyecto se proporciona "tal cual", sin garantía de ningún tipo, expresa o implícita. Los autores y colaboradores no aceptan responsabilidad alguna por daños, pérdida de datos o fallos derivados del uso de este software, incluidos los daños a tu portátil, batería, teclado o cualquier otro hardware.

Las mitigaciones anteriores (barreras de firmware, opt-ins por función, autorización de Polkit, verificación mediante lectura de confirmación, verificación física en el dispositivo de referencia) reducen el riesgo, pero no lo eliminan. Son medidas de ingeniería de mejor esfuerzo, no garantías.

- El comportamiento solo está verificado físicamente en el **MSI Katana 17 B13VGK** (EC `17L5EMS1.115`); otros modelos están protegidos, pero no verificados.
- No uses este software en un portátil que no puedas permitirte dañar y nunca habilites opt-ins de escritura en hardware crítico.
- Si no estás seguro, usa solo las funciones de telemetría de solo lectura.

**Ten cuidado. Tú eres el único responsable de cualquier consecuencia derivada del uso de este software.**
