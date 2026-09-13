<p align="center">
  <sub>
    <a href="Home">English</a> ·
    <a href="Home.zh">简体中文</a> ·
    <a href="Home.tr">Türkçe</a> ·
    <b>Deutsch</b> ·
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

Linux-native, quelloffene Hardware-Verwaltung für MSI-Laptops. Entwickelt am **MSI Katana 17 B13VGK** (Board MS-17L5, EC `17L5EMS1.115`) als Referenzgerät. Mit Rust-Kern, D-Bus-Daemon und Qt/QML-Desktop-Client.

Jeder Hardware-Schreibzugriff ist firmwaregesteuert abgesichert, Polkit-autorisiert, pro Funktion separat opt-in, per Read-back verifiziert und wird erst nach physischer Verifikation auf dem Referenz-Laptop aktiviert. Die vollständigen Regeln finden Sie im [Sicherheitsmodell](Safety-Model.de) und in [`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md).

## Wiki-Inhalte

- **[Installation](Installation.de)** — Schritte zum Bauen/Installieren, Anforderungen, Ausführung mit der Fixture
- **[Sicherheitsmodell](Safety-Model.de)** — die sechs Schreibsperren und die aktuellen Standard-Opt-ins
- **[Hardware-Unterstützung](Hardware-Support.de)** — unterstützte Geräte und Phasenstatus
- **[D-Bus-API](D-Bus-API.de)** — Schnittstellen, Methoden und CLI-Schreibbefehle
- **[Mitwirken](Contributing.de)** — Regeln zum Hinzufügen von Hardware-Schreibpfaden, Commit-Konventionen
- **[FAQ & Fehlerbehebung](FAQ-and-Troubleshooting.de)** — häufige Fragen und Probleme

## Was es ist

Ein Desktop-Center und eine CLI, die EC-Shift-/Lüfterstatus, Temperaturen, RPM und Batteriestatus lesen — und bei aktivem Opt-in einen kleinen Satz verifizierter Schreibvorgänge anwenden: Ladegrenzen, Lüftermodus, Cooler Boost, Super Battery, Webcam/Fn-Tasten und MysticLight RGB.

## Funktionen

- **Nur-Lese-Telemetrie** — EC-Shift-/Lüftermodi, CPU/GPU-Temperaturen, Temperatur/Last pro Kern, Temperatur/Last pro GPU, Lüfterstufen und echte RPM, Batteriestatus und Ladegrenzen, Laufzeit-Fähigkeitsberichte
- **Abgesicherte, verifizierte Schreibvorgänge** — Batterie-Ladegrenzen, Lüftermodus, Cooler Boost, Super Battery, Webcam/Webcam-Block, Fn/Win-Tastentausch
- **Tastatur-RGB** — MysticLight MS-1565 mit statischer Farbe und Effekten (breathing, cycle, wave), standardmäßig nicht persistent; flash-save liegt hinter einem separaten Opt-in
- **Szenen** — benannte Bündel abgesicherter Schreibvorgänge, mit CLI- und UI-Unterstützung für apply/import/export, Starter-Beispielen (Quiet / Cool / Battery saver / Gaming lights) sowie optionaler Automatisierung für Start, AC/Batterie-Wechsel, Batteriestand und Zeitplan (alles opt-in, alles UI-eigen)
- **System-Tray** — Live-Temperatur-/RPM-Tooltip, Schnellaktionen, Tastenkürzel (Ctrl+Shift+C/B/L/P)
- **Desktop-UI** — sieben Seiten (Overview, Cooling, Power, Battery, Keyboard RGB, Scenes, Diagnostics)
- **Community-Diagnostik** — `msicenter report` ohne Seriennummern für Upstream-Supportanfragen
- **Fake-sysroot-Fixture** — Entwicklung und Tests ohne Hardware über `MSI_LINUX_CENTER_SYSROOT`

## Repository-Struktur

Rust-Workspace (MSRV 1.75): `msi-core`, `msi-device-db`, `msi-hardware`, `msi-dbus`, `msi-daemon`, `msicenter-cli` sowie ein Qt-6-/QML-Desktop-Client in `crates/msicenter-ui` (CMake, kein Cargo-Workspace-Mitglied). Die IPC erfolgt über D-Bus `org.msilinux.Center`; privilegierte Schreibvorgänge liegen ausschließlich im Daemon.

## Lizenz

Doppelt lizenziert unter MIT oder Apache-2.0, nach Ihrer Wahl.

## Haftungsausschluss

Diese Software steuert Laptop-Hardware über den Embedded Controller (EC), Batterie-Ladeschnittstellen und einen USB-HID-RGB-Controller. Falsche Schreibzugriffe auf diese Schnittstellen können zu Instabilität, thermischen Problemen, verringerter Batterielebensdauer, Datenverlust oder Hardware-/Firmware-Schäden führen. Die Software wird „wie besehen“ und ohne Gewähr jeglicher Art bereitgestellt. Den vollständigen Text finden Sie im README unter [Disclaimer section](https://github.com/mberkanbicer/MSI-Katana-Center#disclaimer--use-at-your-own-risk). **Sie tragen allein die Verantwortung für alle Folgen der Nutzung dieser Software.**
