<p align="center">
  <sub>
    <a href="Hardware-Support">English</a> ·
    <a href="Hardware-Support.zh">简体中文</a> ·
    <a href="Hardware-Support.tr">Türkçe</a> ·
    <a href="Hardware-Support.de">Deutsch</a> ·
    <a href="Hardware-Support.fr">Français</a> ·
    <b>Svenska</b> ·
    <a href="Hardware-Support.it">Italiano</a> ·
    <a href="Hardware-Support.pt">Português</a> ·
    <a href="Hardware-Support.es">Español</a> ·
    <a href="Hardware-Support.ar">العربية</a> ·
    <a href="Hardware-Support.hi">हिन्दी</a> ·
    <a href="Hardware-Support.ja">日本語</a> ·
    <a href="Hardware-Support.ko">한국어</a>
  </sub>
</p>

# Hårdvarustöd

## Stödda enheter

| Enhet | Status |
|---|---|
| MSI Katana 17 B13VGK (MS-17L5, EC `17L5EMS1.115`) | verifierad referensenhet |
| Andra MSI-bärbara datorer med `msi-ec` | skrivskyddad telemetri; skrivningar gateas av exakt firmwarematchning |
| Ej matchade modeller | skrivskyddat + diagnostikrapport; community-stöd via `msicenter report` |

Stödnivåer som rapporteras vid körning (`RuntimeCapabilities` på D-Bus-
`Device`-gränssnittet): `unknown`, `documented`, `experimental`,
`verified`. Ursprung för varje semantisk funktion registreras per enhet
i `msi-device-db`, och inga odokumenterade register skrivs någonsin.

## Fasstatus

| Fas | Omfattning | Status |
|---|---|---|
| 0 | skrivskyddad hårdvarurekognosering | klar |
| 1–2 | skrivskyddad kärna, enhetsdatabas, runtime capabilities, fixture | klara |
| 3 | D-Bus-demon, systemd-enhet, D-Bus-policy, Polkit-åtgärder | klar |
| 4 | gateade semantiska skrivningar (batteritrösklar, fläktläge, Cooler Boost, Super Battery) | klar — fysiskt verifierad 2026-09-05 |
| 5 | custom fan curves | endast designstudie — inga skrivningar före experimentet för rollback av EC-tabell (AGENTS §35 / `docs/phase5-fan-curve-design.md`) |
| 6 | Qt/QML-skrivbords-UI | klar |
| 7 | RGB (MysticLight MS-1565) | `SetRgbColor` fysiskt verifierad; effektlägen implementerade; flash-save implementerad, fysisk test väntar |
| 8 | scener | klar — CLI + UI validerade |
| 9 | community-diagnostik | klar |
| 10 | MUX | endast forskning — ingen implementation |

## Var stöd för en ny enhet läggs till

Enhetsstöd är datadrivet via `msi-device-db` (JSON-profiler i
`data/devices/`). Varje profil registrerar:

- DMI-matchningskriterier (kortnamn osv.)
- exakt(a) EC-firmwaresträng(ar) som anses verifierade
- stödnivå per funktion och anteckningar om ursprung
- (för RGB) USB VID/PID och kontrollerns layout

Nya enhetsprofiler måste följa reglerna om ursprung i
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
— inget register eller protokoll får läggas till enbart för att det
förekommer i ett annat projekt; det måste vara dokumenterat eller
fysiskt verifierat. Se [Bidra](Contributing.sv) för processen.

## Diagnostik

`msicenter report` producerar en redigerad diagnostikdump — kärnversion,
laddade moduler och enhetstillstånd — **utan serienummer eller UUID:er**,
avsedd för att öppna uppströms supportärenden för ej matchade eller
delvis stödda enheter. Se `docs/phase9-diagnostics.md`.
