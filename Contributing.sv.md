<p align="center">
  <sub>
    <a href="Contributing">English</a> ·
    <a href="Contributing.zh">简体中文</a> ·
    <a href="Contributing.tr">Türkçe</a> ·
    <a href="Contributing.de">Deutsch</a> ·
    <a href="Contributing.fr">Français</a> ·
    <b>Svenska</b> ·
    <a href="Contributing.it">Italiano</a> ·
    <a href="Contributing.pt">Português</a> ·
    <a href="Contributing.es">Español</a> ·
    <a href="Contributing.ar">العربية</a> ·
    <a href="Contributing.hi">हिन्दी</a> ·
    <a href="Contributing.ja">日本語</a> ·
    <a href="Contributing.ko">한국어</a>
  </sub>
</p>

# Bidra

Läs
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
i sin helhet innan du bidrar — det är den primära regelsamlingen för
både mänskliga och AI-bidragsgivare. Den här sidan sammanfattar de delar
som är viktigast för en första PR; den ersätter inte hela dokumentet.

## Grundprincip

**Säkerhet och korrekthet går före funktionstempo.** Dra inte slutsatser
om odokumenterat hårdvarubeteende och lägg inte till hårdvaruskrivningar
bara för att ett register eller protokoll förekommer i ett externt
projekt (t.ex. reverse engineering-anteckningar från ett annat
leverantörsverktyg).

## Regler för varje hårdvaruskrivväg

En ny eller ändrad skrivväg måste, innan den kan mergas:

1. Vara **semantisk och funktionsspecifik** — exponera aldrig råa EC-
   adresser, godtyckliga sysfs-sökvägar, godtyckliga ACPI/WMI-metoder
   eller godtyckliga HID-rapporter.
2. Vara **firmware-gatead** — endast köras mot en exakt, fysiskt
   verifierad firmwaresträng.
3. Vara **opt-in** — bakom sin egen dedikerade miljövariabel
   `MSI_LINUX_CENTER_ENABLE_*_WRITES`, aldrig ihopslagen med ett
   befintligt opt-in.
4. Vara **Polkit-gatead** — mappad till sin egen Polkit-åtgärd.
5. Ha **verifiering genom återläsning och rollback** där
   hårdvarugränssnittet stödjer återläsning av värdet (RGB, som saknar
   återläsningsväg, använder i stället visuell verifiering —
   dokumenterad som undantag, inte som genväg).
6. Vara **fysiskt verifierad** på den bärbara referensdatorn (eller
   tydligt markerad som overifierad/experimentell) innan den utges för
   att fungera, med verifieringen dokumenterad i
   `docs/phase*-*-validation.md`.
7. Ha **ursprung** registrerat i enhetsprofilen (`msi-device-db`) — var
   registret/beteendet kom ifrån och hur det bekräftades.

PR:er som hoppar över något av detta kommer inte att mergas, oavsett hur
väl funktionen annars fungerar.

## Förbjudet utan föregående samtycke

- **Kod** för Phase 5 custom fan curve — endast design tills experimentet
  för rollback av EC-tabell i AGENTS.md §35 har uppfyllts på
  referensfirmware.
- Att aktivera opt-in `MSI_LINUX_CENTER_ENABLE_*_WRITES` eller köra
  skrivkommandon mot riktig hårdvara från ett automatiserat/agentbaserat
  sammanhang utan uttrycklig bekräftelse från användaren.
- Implementation av MUX switching (Phase 10 är endast forskning).

## Bygg och testa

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

CI (`.github/workflows/ci.yml`) kör `cargo test` och clippy på varje
push/PR — håll båda gröna.

## Commit-konventioner

Prefixa commits med området de berör:

- `feat:` — ny funktionalitet
- `fix:` — buggfixar
- `docs:` — dokumentation (README, wiki-nära dokument, kommentarer)
- `ui:` — ändringar i Qt/QML-UI
- `rgb:` — RGB-/MysticLight-specifika ändringar
- `scripts:` — installations-, bygg- och utvecklingsskript
- `packaging:` — systemd-enheter, Polkit-policy, D-Bus-policy, deb/rpm-
  metadata

## Var stöd för nya enheter läggs till

Nya enhetsprofiler finns i `data/devices/` (`msi-device-db`). Varje
profil behöver DMI-matchningskriterier, exakt(a) verifierad(e)
firmwaresträng(ar), en stödnivå per funktion och anteckningar om
ursprung. Se
[Hårdvarustöd](Hardware-Support.sv#var-stöd-för-en-ny-enhet-läggs-till).

## Få hjälp

Öppna ett ärende med utdata från `msicenter report` (inga serienummer
inkluderas) för frågor om hårdvarustöd, eller starta en diskussion om
designfrågor innan du skriver kod som berör en ny skrivväg.
