<p align="center">
  <sub>
    <a href="Hardware-Support">English</a> ·
    <a href="Hardware-Support.zh">简体中文</a> ·
    <a href="Hardware-Support.tr">Türkçe</a> ·
    <b>Deutsch</b> ·
    <a href="Hardware-Support.fr">Français</a> ·
    <a href="Hardware-Support.sv">Svenska</a> ·
    <a href="Hardware-Support.it">Italiano</a> ·
    <a href="Hardware-Support.pt">Português</a> ·
    <a href="Hardware-Support.es">Español</a> ·
    <a href="Hardware-Support.ar">العربية</a> ·
    <a href="Hardware-Support.hi">हिन्दी</a> ·
    <a href="Hardware-Support.ja">日本語</a> ·
    <a href="Hardware-Support.ko">한국어</a>
  </sub>
</p>

# Hardware-Unterstützung

## Unterstützte Geräte

| Gerät | Status |
|---|---|
| MSI Katana 17 B13VGK (MS-17L5, EC `17L5EMS1.115`) | verifiziertes Referenzgerät |
| Andere MSI-Laptops mit `msi-ec` | Nur-Lese-Telemetrie; Schreibvorgänge durch exakte Firmware-Übereinstimmung abgesichert |
| Nicht zugeordnete Modelle | Nur-Lese-Modus + Diagnosebericht; Community-Support über `msicenter report` |

Die zur Laufzeit gemeldeten Support-Stufen (`RuntimeCapabilities` auf der D-Bus-`Device`-Schnittstelle): `unknown`, `documented`, `experimental`, `verified`. Die provenance jedes semantischen Features wird pro Gerät in `msi-device-db` festgehalten, und undokumentierte Register werden niemals beschrieben.

## Phasenstatus

| Phase | Scope | Status |
|---|---|---|
| 0 | Nur-Lese-Hardware-Erkundung | abgeschlossen |
| 1–2 | Nur-Lese-Kern, Gerätedatenbank, Laufzeit-Fähigkeiten, Fixture | abgeschlossen |
| 3 | D-Bus-Daemon, systemd unit, D-Bus policy, Polkit actions | abgeschlossen |
| 4 | abgesicherte semantische Schreibvorgänge (battery thresholds, fan mode, Cooler Boost, Super Battery) | abgeschlossen — am 2026-09-05 physisch verifiziert |
| 5 | custom fan curves | nur Design-Studie — keine Schreibzugriffe bis zum EC-table-Rollback-Experiment (AGENTS §35 / `docs/phase5-fan-curve-design.md`) |
| 6 | Qt/QML-Desktop-UI | abgeschlossen |
| 7 | RGB (MysticLight MS-1565) | `SetRgbColor` physisch verifiziert; Effektmodi implementiert; flash-save implementiert, physischer Test ausstehend |
| 8 | Szenen | abgeschlossen — CLI + UI validiert |
| 9 | Community-Diagnostik | abgeschlossen |
| 10 | MUX | nur Forschung — keine Implementierung |

## Neues Gerät hinzufügen

Die Geräteunterstützung ist datengetrieben über `msi-device-db` umgesetzt (JSON-Profile in `data/devices/`). Jedes Profil erfasst:

- DMI-Abgleichkriterien (Board-Name usw.)
- exakte EC-Firmware-Zeichenfolge(n), die als verifiziert gelten
- Support-Stufe pro Feature und provenance-Notizen
- (für RGB) USB-VID/PID und Controller-Layout

Neue Geräteprofile müssen den provenance-Regeln in [`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md) folgen — kein Register und kein Protokoll darf allein deshalb hinzugefügt werden, weil es in einem anderen Projekt auftaucht; es muss dokumentiert oder physisch verifiziert sein. Den Ablauf finden Sie unter [Mitwirken](Contributing.de).

## Diagnose

`msicenter report` erzeugt einen bereinigten Diagnose-Dump — Kernel-Version, geladene Module und Gerätezustand — **ohne Seriennummern oder UUIDs**, gedacht für Upstream-Supportanfragen zu nicht zugeordneten oder teilweise unterstützten Geräten. Siehe `docs/phase9-diagnostics.md`.
