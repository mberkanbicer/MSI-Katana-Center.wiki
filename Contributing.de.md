<p align="center">
  <sub>
    <a href="Contributing">English</a> ·
    <a href="Contributing.zh">简体中文</a> ·
    <a href="Contributing.tr">Türkçe</a> ·
    <b>Deutsch</b> ·
    <a href="Contributing.fr">Français</a> ·
    <a href="Contributing.sv">Svenska</a> ·
    <a href="Contributing.it">Italiano</a> ·
    <a href="Contributing.pt">Português</a> ·
    <a href="Contributing.es">Español</a> ·
    <a href="Contributing.ar">العربية</a> ·
    <a href="Contributing.hi">हिन्दी</a> ·
    <a href="Contributing.ja">日本語</a> ·
    <a href="Contributing.ko">한국어</a>
  </sub>
</p>

# Mitwirken

Lesen Sie vor einem Beitrag [`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md) vollständig — es ist das primäre Regelwerk sowohl für menschliche als auch für KI-Mitwirkende. Diese Seite fasst die wichtigsten Punkte für einen ersten PR zusammen; sie ersetzt das vollständige Dokument nicht.

## Grundprinzip

**Sicherheit und Korrektheit haben Vorrang vor Feature-Geschwindigkeit.** Leiten Sie kein undokumentiertes Hardware-Verhalten ab und fügen Sie keine Hardware-Schreibvorgänge nur deshalb hinzu, weil ein Register oder Protokoll in einem externen Projekt auftaucht (z. B. in Reverse-Engineering-Notizen eines Tools eines anderen Herstellers).

## Regeln für jeden Hardware-Schreibpfad

Ein neuer oder geänderter Schreibpfad muss vor dem Mergen:

1. **Semantisch und funktionsspezifisch** sein — niemals rohe EC-Adressen, beliebige sysfs-Pfade, beliebige ACPI/WMI-Methoden oder beliebige HID-Reports freigeben.
2. **Firmware-gesperrt** sein — nur mit einer exakt physisch verifizierten Firmware-Zeichenfolge arbeiten.
3. **Opt-in** sein — hinter einer eigenen dedizierten `MSI_LINUX_CENTER_ENABLE_*_WRITES`-Umgebungsvariable liegen und nie in ein bestehendes Opt-in gebündelt werden.
4. **Polkit-gesperrt** sein — einer eigenen Polkit action zugeordnet werden.
5. **Read-back-Verifikation und Rollback** haben, wo die Hardware-Schnittstelle das Zurücklesen unterstützt (RGB, das keinen Read-back-Pfad hat, verwendet stattdessen visuelle Verifikation — dokumentiert als Ausnahme, nicht als Abkürzung).
6. Vor der Behauptung, es funktioniere, auf dem Referenz-Laptop **physisch verifiziert** sein (oder klar als unverifiziert/experimentell markiert) und die Verifikation in `docs/phase*-*-validation.md` dokumentieren.
7. Die **provenance** im Geräteprofil (`msi-device-db`) dokumentieren — woher das Register/Verhalten stammt und wie es bestätigt wurde.

PRs, die eine dieser Anforderungen auslassen, werden nicht gemergt, egal wie gut das Feature sonst funktioniert.

## Ohne vorherige Zustimmung verboten

- Phase-5-custom-fan-curve-**code** — nur Design, bis das EC-table-Rollback-Experiment in AGENTS.md §35 auf der Referenz-Firmware erfüllt ist.
- Das Aktivieren von `MSI_LINUX_CENTER_ENABLE_*_WRITES`-Opt-ins oder das Ausführen von Schreibbefehlen auf echter Hardware aus einem automatisierten/Agenten-Kontext ohne ausdrückliche Bestätigung des Benutzers.
- MUX-switching-Implementierung (Phase 10 ist nur Forschung).

## Bauen & Testen

```bash
cargo build --release
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
./scripts/run-fixture.sh          # hardware-free dev/test via fake sysroot
./scripts/run-local-readonly.sh   # read-only on real hardware
```

Qt-UI:

```bash
cmake -S crates/msicenter-ui -B crates/msicenter-ui/build
cmake --build crates/msicenter-ui/build -j
```

Die CI (`.github/workflows/ci.yml`) führt bei jedem Push/PR `cargo test` und clippy aus — halten Sie beides grün.

## Commit-Konventionen

Versehen Sie Commits mit dem Präfix des Bereichs, den sie betreffen:

- `feat:` — neue Funktionalität
- `fix:` — Fehlerbehebungen
- `docs:` — Dokumentation (README, wiki-nahe Dokumente, Kommentare)
- `ui:` — Änderungen an der Qt/QML-UI
- `rgb:` — RGB-/MysticLight-spezifische Änderungen
- `scripts:` — Installations-/Build-/Entwicklungsskripte
- `packaging:` — systemd unit, Polkit policy, D-Bus policy, deb/rpm-Metadaten

## Wo Geräteunterstützung hinzugefügt wird

Neue Geräteprofile liegen in `data/devices/` (`msi-device-db`). Jedes Profil benötigt DMI-Abgleichkriterien, exakt verifizierte Firmware-Zeichenfolgen, eine Support-Stufe pro Feature und provenance-Notizen. Siehe [Hardware-Unterstützung](Hardware-Support.de#neues-gerät-hinzufügen).

## Hilfe bekommen

Öffnen Sie bei Fragen zur Hardware-Unterstützung ein Issue mit der Ausgabe von `msicenter report` (ohne Seriennummern) oder starten Sie für Designfragen eine Diskussion, bevor Sie Code schreiben, der einen neuen Schreibpfad berührt.
