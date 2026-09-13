<p align="center">
  <sub>
    <a href="FAQ-and-Troubleshooting">English</a> ·
    <a href="FAQ-and-Troubleshooting.zh">简体中文</a> ·
    <a href="FAQ-and-Troubleshooting.tr">Türkçe</a> ·
    <a href="FAQ-and-Troubleshooting.de">Deutsch</a> ·
    <a href="FAQ-and-Troubleshooting.fr">Français</a> ·
    <a href="FAQ-and-Troubleshooting.sv">Svenska</a> ·
    <a href="FAQ-and-Troubleshooting.it">Italiano</a> ·
    <a href="FAQ-and-Troubleshooting.pt">Português</a> ·
    <b>Español</b> ·
    <a href="FAQ-and-Troubleshooting.ar">العربية</a> ·
    <a href="FAQ-and-Troubleshooting.hi">हिन्दी</a> ·
    <a href="FAQ-and-Troubleshooting.ja">日本語</a> ·
    <a href="FAQ-and-Troubleshooting.ko">한국어</a>
  </sub>
</p>

# Preguntas frecuentes y solución de problemas

## ¿Es seguro usar esto en mi portátil?

Está construido con barreras de seguridad en capas (consulta [Modelo de seguridad](Safety-Model.es)), pero las escrituras de hardware siempre conllevan cierto riesgo, y el software solo está **verificado físicamente** en el MSI Katana 17 B13VGK (EC `17L5EMS1.115`). En otros modelos, las escrituras quedan restringidas por firmware (simplemente se niegan a ejecutarse) a menos que también se haya verificado tu cadena exacta de firmware EC. La telemetría de solo lectura funciona de forma mucho más amplia. Consulta el [Descargo de responsabilidad](Home.es#descargo-de-responsabilidad).

## ¿Por qué fallan los comandos de escritura con `NotSupported`?

Una de las barreras requeridas no se ha cumplido. Comprueba, en este orden:

1. ¿Está habilitado el opt-in correspondiente en el daemon?
   ```bash
   grep '^Environment=MSI_LINUX_CENTER_ENABLE_' \
     "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
   ```
2. ¿`msicenter capabilities` informa la función como compatible para tu dispositivo/firmware detectado?
   Las escrituras solo se ejecutan con una coincidencia exacta de firmware verificada físicamente.
3. ¿Apareció el aviso de Polkit y fue aprobado?

## ¿Necesito ejecutar la CLI con `sudo`?

**No, nunca.** `msicenter` y la UI de Qt son siempre no privilegiados. Se comunican con `msi-daemon` (que sí se ejecuta como root, con capacidades eliminadas) mediante D-Bus, y el propio daemon aplica la autorización de Polkit para cualquier escritura. Ejecutar la CLI con `sudo` es innecesario y no es compatible.

## Los opt-ins de escritura ahora vienen habilitados por defecto. ¿Cómo los desactivo?

Edita [`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service) antes de ejecutar `install`, estableciendo en `0` las líneas `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES` que quieras desactivar. Consulta [Instalación](Installation.es#valores-predeterminados-de-opt-in-para-escrituras). Desactivar un opt-in solo detiene las escrituras de esa función; la telemetría de solo lectura no se ve afectada.

## ¿Puedo usar esto sin ningún hardware, por ejemplo para desarrollar o probar?

Sí: `./scripts/run-fixture.sh` se ejecuta completamente contra un sysroot falso (`MSI_LINUX_CENTER_SYSROOT`), así que no se necesita hardware MSI real.

## Mi dispositivo no aparece en la lista de compatibles. ¿Qué ocurre?

Seguirás obteniendo telemetría de solo lectura allí donde `msi-ec` exponga datos; los métodos de escritura se rechazan porque tu cadena de firmware no coincidirá con ningún perfil verificado. Ejecuta `msicenter report` (redacta números de serie/UUID) y abre una issue/discussion para ayudar a ampliar la compatibilidad; consulta [Contribución](Contributing.es#dónde-añadir-compatibilidad-para-un-nuevo-dispositivo).

## ¿Por qué RGB flash-save es un opt-in independiente de color/efectos RGB?

`SetRgbColor` / `SetRgbPresetEffect` son no persistentes: aplican el efecto de inmediato, pero se pierden al reiniciar o ante un corte de energía y su riesgo es bajo. `SaveRgbState()` escribe en la memoria flash del controlador, lo que implica más riesgo y es más difícil de revertir si algo falla durante la escritura, por eso AGENTS.md §24 exige que tenga su propio opt-in (`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) y acción de Polkit. Además, su verificación física sigue pendiente. Consulta [API de D-Bus](D-Bus-API.es).

## El daemon no arranca / la compilación falla en `hidapi`

Si estás compilando en una distro cuyo `hidapi`/`libhidapi-libusb` empaquetado no exporta los símbolos que espera el crate (visto en algunas versiones de Ubuntu), el workspace enlaza `hidapi` estáticamente contra `libusb-1.0` en lugar de usar la biblioteca compartida de la distro; no se necesita ningún paquete runtime `libhidapi-*`. Asegúrate de que `libusb-1.0-0-dev` (o el equivalente de tu distro) y CMake estén instalados, y vuelve a compilar con `cargo build --release`.

## ¿Dónde informo de errores o hago preguntas?

Abre una issue en el [repositorio de GitHub](https://github.com/mberkanbicer/MSI-Katana-Center/issues). Incluye la salida de `msicenter report` para problemas relacionados con hardware.
