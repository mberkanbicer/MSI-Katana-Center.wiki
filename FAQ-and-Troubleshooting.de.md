<p align="center">
  <sub>
    <a href="FAQ-and-Troubleshooting">English</a> ·
    <a href="FAQ-and-Troubleshooting.zh">简体中文</a> ·
    <a href="FAQ-and-Troubleshooting.tr">Türkçe</a> ·
    <b>Deutsch</b> ·
    <a href="FAQ-and-Troubleshooting.fr">Français</a> ·
    <a href="FAQ-and-Troubleshooting.sv">Svenska</a> ·
    <a href="FAQ-and-Troubleshooting.it">Italiano</a> ·
    <a href="FAQ-and-Troubleshooting.pt">Português</a> ·
    <a href="FAQ-and-Troubleshooting.es">Español</a> ·
    <a href="FAQ-and-Troubleshooting.ar">العربية</a> ·
    <a href="FAQ-and-Troubleshooting.hi">हिन्दी</a> ·
    <a href="FAQ-and-Troubleshooting.ja">日本語</a> ·
    <a href="FAQ-and-Troubleshooting.ko">한국어</a>
  </sub>
</p>

# FAQ & Fehlerbehebung

## Ist die Nutzung auf meinem Laptop sicher?

Es ist mit gestaffelten Sicherheitssperren aufgebaut (siehe [Sicherheitsmodell](Safety-Model.de)), aber Hardware-Schreibzugriffe bergen immer ein gewisses Risiko, und die Software ist nur auf dem MSI Katana 17 B13VGK (EC `17L5EMS1.115`) **physisch verifiziert**. Auf anderen Modellen sind Schreibvorgänge firmwaregesperrt (sie verweigern die Ausführung einfach), sofern nicht auch Ihre exakte EC-Firmware-Zeichenfolge verifiziert wurde. Nur-Lese-Telemetrie funktioniert deutlich breiter. Siehe den [Haftungsausschluss](Home.de#haftungsausschluss).

## Warum schlagen Schreibbefehle mit `NotSupported` fehl?

Eine der erforderlichen Sperren ist nicht erfüllt. Prüfen Sie der Reihe nach:

1. Ist das passende Opt-in im Daemon aktiviert?
   ```bash
   grep '^Environment=MSI_LINUX_CENTER_ENABLE_'      "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
   ```
2. Meldet `msicenter capabilities`, dass das Feature für Ihr erkanntes Gerät/Ihre Firmware unterstützt wird? Schreibvorgänge laufen nur bei einer exakten, physisch verifizierten Firmware-Übereinstimmung.
3. Ist der Polkit-Dialog erschienen und wurde bestätigt?

## Muss ich die CLI mit `sudo` ausführen?

**Nein — niemals.** `msicenter` und die Qt-UI sind immer unprivilegiert. Sie sprechen über D-Bus mit `msi-daemon` (der zwar als root läuft, aber mit reduzierten capabilities) und der Daemon selbst erzwingt für jeden Schreibvorgang die Polkit-Autorisierung. Die CLI mit `sudo` auszuführen ist unnötig und nicht unterstützt.

## Die Schreib-Opt-ins sind jetzt standardmäßig aktiviert — wie deaktiviere ich sie?

Bearbeiten Sie vor dem Ausführen von `install` [`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service) und setzen Sie die `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES`-Zeilen, die Sie deaktivieren möchten, auf `0`. Siehe [Installation](Installation.de#standardmäßige-schreib-opt-ins). Das Deaktivieren eines Opt-ins verhindert nur die Schreibvorgänge dieses Features; die Nur-Lese-Telemetrie bleibt unbeeinflusst.

## Kann ich das ohne Hardware verwenden, z. B. für Entwicklung oder Tests?

Ja — `./scripts/run-fixture.sh` läuft vollständig gegen ein fake sysroot (`MSI_LINUX_CENTER_SYSROOT`), daher ist keine echte MSI-Hardware erforderlich.

## Mein Gerät steht nicht in der unterstützten Liste — was passiert dann?

Sie erhalten weiterhin Nur-Lese-Telemetrie, überall dort, wo `msi-ec` Daten bereitstellt; Schreibmethoden werden verweigert, weil Ihre Firmware-Zeichenfolge zu keinem verifizierten Profil passt. Führen Sie `msicenter report` aus (maskiert Seriennummern/UUIDs) und öffnen Sie ein Issue/eine Diskussion, um die Unterstützung zu erweitern — siehe [Mitwirken](Contributing.de#wo-geräteunterstützung-hinzugefügt-wird).

## Warum ist RGB flash-save ein separates Opt-in gegenüber RGB-Farbe/-Effekten?

`SetRgbColor` / `SetRgbPresetEffect` sind nicht persistent — sie wirken sofort, gehen aber nach Neustart/Stromverlust verloren und sind risikoarm. `SaveRgbState()` schreibt in den Flash-Speicher des Controllers; das ist risikoreicher und schwerer rückgängig zu machen, wenn während des Schreibens etwas schiefgeht. Deshalb verlangt AGENTS.md §24 ein eigenes Opt-in (`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) und eine eigene Polkit action. Außerdem steht die physische Verifikation noch aus. Siehe [D-Bus-API](D-Bus-API.de).

## Der Daemon startet nicht / der Build schlägt bei `hidapi` fehl

Wenn Sie auf einer Distribution bauen, deren paketiertes `hidapi`/`libhidapi-libusb` die vom Crate erwarteten Symbole nicht exportiert (beobachtet bei einigen Ubuntu-Versionen), bindet der Workspace hidapi statisch gegen `libusb-1.0` statt gegen die Shared Library der Distribution — ein `libhidapi-*`-Runtime-Paket ist dann nicht erforderlich. Stellen Sie sicher, dass `libusb-1.0-0-dev` (oder das entsprechende Paket Ihrer Distribution) und CMake installiert sind, und bauen Sie dann mit `cargo build --release` neu.

## Wo melde ich Fehler oder stelle Fragen?

Öffnen Sie ein Issue im [GitHub repository](https://github.com/mberkanbicer/MSI-Katana-Center/issues). Fügen Sie bei hardwarebezogenen Problemen die Ausgabe von `msicenter report` hinzu.
