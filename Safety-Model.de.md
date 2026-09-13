<p align="center">
  <sub>
    <a href="Safety-Model">English</a> ·
    <a href="Safety-Model.zh">简体中文</a> ·
    <a href="Safety-Model.tr">Türkçe</a> ·
    <b>Deutsch</b> ·
    <a href="Safety-Model.fr">Français</a> ·
    <a href="Safety-Model.sv">Svenska</a> ·
    <a href="Safety-Model.it">Italiano</a> ·
    <a href="Safety-Model.pt">Português</a> ·
    <a href="Safety-Model.es">Español</a> ·
    <a href="Safety-Model.ar">العربية</a> ·
    <a href="Safety-Model.hi">हिन्दी</a> ·
    <a href="Safety-Model.ja">日本語</a> ·
    <a href="Safety-Model.ko">한국어</a>
  </sub>
</p>

# Sicherheitsmodell

MSI Katana Center steuert Hardware über den Embedded Controller (EC), Linux-`power_supply`-Batterieschnittstellen und einen USB-HID-RGB-Controller. Jeder Schreibpfad durchläuft sechs gestaffelte Sperren, bevor er Hardware berührt.

1. **Firmware-Sperre** — Schreibvorgänge werden nur ausgeführt, wenn die EC-Firmware des Geräts exakt mit einer physisch verifizierten Firmware-Zeichenfolge übereinstimmt (`17L5EMS1.115` auf dem Referenzgerät).
2. **Opt-in-Sperre** — jede Schreibfamilie liegt hinter ihrer eigenen funktionsspezifischen Daemon-Umgebungsvariable. Die mitgelieferte systemd unit aktiviert standardmäßig battery, fan-mode, cooler-boost, RGB, webcam, webcam-block und fn-key (Super Battery und RGB flash-save bleiben aus). Wie Sie das ändern, steht unter [Installation](Installation.de#standardmäßige-schreib-opt-ins).
3. **Polkit-Sperre** — jede D-Bus-Schreibmethode ist einer eigenen Polkit action zugeordnet; der Daemon verlangt vor dem Schreiben eine Autorisierung.
4. **Read-back-Verifikation** — EC- und Batterieschreibvorgänge werden nach dem Anwenden zurückgelesen und mit dem angeforderten Wert verglichen; fehlgeschlagene oder nicht passende Schreibvorgänge werden auf den vorherigen Zustand zurückgesetzt.
5. **Physische Verifikation** — ein Schreibpfad wird erst ausgeliefert, nachdem er auf dem Referenz-Laptop ausgeführt und das Ergebnis in `docs/phase4-*-validation.md` und verwandten Design-Dokumenten festgehalten wurde.
6. **Kein Raten** — undokumentierte Register werden niemals beschrieben; die provenance jedes Hardware-Features wird im Geräteprofil (`msi-device-db`) festgehalten.

## Vertrauensgrenze

- Die Qt/QML-UI und die CLI (`msicenter`) sind **immer unprivilegiert**. Führen Sie sie niemals mit `sudo` aus.
- `msi-daemon` läuft als root (Kernel-Schwellwertdateien gehören root), aber seine systemd unit entzieht alle Linux capabilities, die nicht benötigt werden.
- Firmware-Sperren, Grenzwertvalidierung, Read-back und Rollback-Prüfungen befinden sich vollständig im Daemon — niemals in UI oder CLI — sodass die Vertrauensgrenze nicht durch einen kompromittierten oder fehlerhaften Client umgangen werden kann.
- Die D-Bus policy gewährt nur root den Besitz von `org.msilinux.Center`; unprivilegierte Clients dürfen ihn aufrufen, während Polkit jede Schreibmethode einzeln schützt.

## Rollback-Muster

Jede abgesicherte Schreibfunktion in `msi-hardware` folgt demselben Muster:

1. Vorherigen Wert lesen.
2. Neuen Wert schreiben. Bei einem I/O-Fehler versuchen, auf den vorherigen Wert zurückzusetzen, und einen Fehler zurückgeben (wobei zwischen erfolgreichem und fehlgeschlagenem Rollback unterschieden wird).
3. Den angewendeten Wert zurücklesen.
4. Mit dem angeforderten Wert vergleichen. Bei Abweichung Rollback versuchen und einen Verifikationsfehler zurückgeben.

Das gilt für Batteriegrenzen, Lüftermodus, Cooler Boost, Super Battery, Webcam, Webcam-Block und Fn/Win-Key-Schreibvorgänge. RGB-Schreibvorgänge verwenden stattdessen ein Modell mit visueller Verifikation (auf dem USB-HID-Gerät gibt es kein Read-back) und **kein flash-save**, außer wenn das separate, risikoreichere RGB-flash-Opt-in aktiviert ist.

## Aufgeschobene / verbotene Arbeiten

- **Phase 5 custom fan curves**: Code ist **verboten**, bis ein zustimmungsgesteuertes EC-table-Rollback-Experiment dokumentiert wurde (siehe `docs/phase5-fan-curve-design.md` und AGENTS.md §35). Nur Design — keine Implementierung.
- **RGB flash-save**: ist implementiert, aber hinter einem eigenen Opt-in (`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) und einer eigenen Polkit action (`org.msilinux.Center.set-rgb-save`) abgesichert; die physische Verifikation steht noch aus.
- **MUX switching (Phase 10)**: nur Forschung, keine Implementierung. Siehe `docs/deferred-features-research.md`.

## Haftungsausschluss

Diese Software steuert Laptop-Hardware über den Embedded Controller (EC), Batterie-Ladeschnittstellen und einen USB-HID-RGB-Controller. Falsche Schreibzugriffe auf diese Schnittstellen können zu Instabilität, thermischen Problemen, verringerter Batterielebensdauer, Datenverlust oder Hardware-/Firmware-Schäden führen.

Dieses Projekt wird „wie besehen“ und ohne ausdrückliche oder stillschweigende Gewährleistung bereitgestellt. Die Autoren und Mitwirkenden übernehmen keinerlei Haftung für Schäden, Datenverlust oder Fehlfunktionen, die aus der Nutzung dieser Software entstehen — einschließlich Schäden an Ihrem Laptop, Akku, Ihrer Tastatur oder anderer Hardware.

Die oben genannten Schutzmaßnahmen (Firmware-Sperre, funktionsspezifische Opt-ins, Polkit-Autorisierung, Read-back-Verifikation, physische Verifikation auf dem Referenzgerät) verringern das Risiko, beseitigen es aber nicht. Sie sind nach bestem Wissen umgesetzte technische Maßnahmen, keine Garantien.

- Das Verhalten ist nur auf dem **MSI Katana 17 B13VGK** (EC `17L5EMS1.115`) physisch verifiziert; andere Modelle sind abgesichert, aber nicht verifiziert.
- Verwenden Sie diese Software nicht auf einem Laptop, dessen Beschädigung Sie sich nicht leisten können, und aktivieren Sie Schreib-Opt-ins niemals für kritische Hardware.
- Wenn Sie unsicher sind, verwenden Sie nur die Nur-Lese-Telemetrie.

**Seien Sie vorsichtig. Sie tragen allein die Verantwortung für alle Folgen der Nutzung dieser Software.**
