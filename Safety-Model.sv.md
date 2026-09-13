<p align="center">
  <sub>
    <a href="Safety-Model">English</a> ·
    <a href="Safety-Model.zh">简体中文</a> ·
    <a href="Safety-Model.tr">Türkçe</a> ·
    <a href="Safety-Model.de">Deutsch</a> ·
    <a href="Safety-Model.fr">Français</a> ·
    <b>Svenska</b> ·
    <a href="Safety-Model.it">Italiano</a> ·
    <a href="Safety-Model.pt">Português</a> ·
    <a href="Safety-Model.es">Español</a> ·
    <a href="Safety-Model.ar">العربية</a> ·
    <a href="Safety-Model.hi">हिन्दी</a> ·
    <a href="Safety-Model.ja">日本語</a> ·
    <a href="Safety-Model.ko">한국어</a>
  </sub>
</p>

# Säkerhetsmodell

MSI Katana Center styr hårdvara via embedded controller (EC), Linux
`power_supply`-gränssnitt för batteri och en USB HID RGB-kontroller.
Varje skrivväg passerar sex lager av barriärer innan den vidrör
hårdvaran.

1. **Firmware-barriär** — skrivningar körs endast när enhetens EC-
   firmware exakt matchar en fysiskt verifierad firmwaresträng
   (`17L5EMS1.115` på referensenheten).
2. **Opt-in-barriär** — varje skrivfamilj ligger bakom sin egen
   miljövariabel i demonen per funktion. Den levererade systemd-enheten
   aktiverar battery, fan-mode, cooler-boost, RGB, webcam,
   webcam-block och fn-key som standard (Super Battery och RGB
   flash-save förblir avstängda). Se
   [Installation](Installation.sv#standardopt-in-för-skrivningar) för
   hur du ändrar detta.
3. **Polkit-barriär** — varje D-Bus-skrivmetod mappas till sin egen
   Polkit-åtgärd; demonen kräver auktorisering innan den skriver.
4. **Verifiering genom återläsning** — EC- och batteriskrivningar läses
   tillbaka efter att de har tillämpats och jämförs med det begärda
   värdet; misslyckade eller avvikande skrivningar rullas tillbaka till
   föregående tillstånd.
5. **Fysisk verifiering** — en skrivväg levereras först efter att den
   har testats på den bärbara referensdatorn och resultatet har
   dokumenterats i `docs/phase4-*-validation.md` och relaterade
   designdokument.
6. **Inga gissningar** — odokumenterade register skrivs aldrig; ursprung
   för varje hårdvarufunktion dokumenteras i enhetsprofilen
   (`msi-device-db`).

## Förtroendegräns

- Qt/QML-UI:t och CLI:n (`msicenter`) är **alltid oprivilegierade**.
  Kör dem aldrig med `sudo`.
- `msi-daemon` körs som root (kärnans tröskelfiler ägs av root) men dess
  systemd-enhet tar bort alla Linux-kapabiliteter den inte behöver.
- Firmware-barriärer, gränsvalidering, återläsning och rollback-kontroller
  finns alla i demonen — aldrig i UI:t eller CLI:n — så att
  förtroendegränsen inte kan kringgås av en komprometterad eller felaktig
  klient.
- D-Bus-policyn ger endast root ägarskap över `org.msilinux.Center`;
  oprivilegierade klienter får anropa den, medan Polkit skyddar varje
  skrivmetod individuellt.

## Rollbackmönster

Varje gatead skrivfunktion i `msi-hardware` följer samma mönster:

1. Läs föregående värde.
2. Skriv det nya värdet. Vid I/O-fel görs ett försök att rulla tillbaka
   till föregående värde och ett fel returneras (med skillnad mellan en
   ren rollback och en misslyckad rollback).
3. Läs tillbaka det tillämpade värdet.
4. Jämför med det begärda värdet. Vid avvikelse görs ett rollback-försök
   och ett verifieringsfel returneras.

Detta gäller batteritrösklar, fläktläge, Cooler Boost, Super Battery,
webbkamera, webcam-block och Fn/Win-skrivningar. RGB-skrivningar
använder i stället en modell med visuell verifiering (ingen återläsning
finns på USB HID-enheten), med **ingen flash-save** om inte det
separata RGB-flash-opt-in med högre risk är aktiverat.

## Uppskjutet / förbjudet arbete

- **Phase 5 custom fan curves**: kod är **förbjuden** tills ett
  samtyckesgateat experiment för rollback av EC-tabell har
  dokumenterats (se `docs/phase5-fan-curve-design.md` och AGENTS.md
  §35). Endast design — ingen implementation.
- **RGB flash-save**: implementerat men gateat bakom sitt eget opt-in
  (`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) och sin egen
  Polkit-åtgärd (`org.msilinux.Center.set-rgb-save`); fysisk verifiering
  väntar fortfarande.
- **MUX switching (Phase 10)**: endast forskning, ingen implementation.
  Se `docs/deferred-features-research.md`.

## Ansvarsfriskrivning

Denna programvara styr den bärbara datorns hårdvara via embedded
controller (EC), batteriladdningsgränssnitt och en USB HID RGB-
kontroller. Felaktiga skrivningar till dessa gränssnitt kan orsaka
instabilitet, termiska problem, försämrad batterilivslängd,
dataförlust eller skada på hårdvara/firmware.

Detta projekt tillhandahålls i "befintligt skick", utan garanti av något
slag, uttrycklig eller underförstådd. Författarna och bidragsgivarna
accepterar inget ansvar alls för någon skada, dataförlust eller
funktionsfel som uppstår genom användning av denna programvara —
inklusive skada på din bärbara dator, ditt batteri, ditt tangentbord
eller annan hårdvara.

Riskminskningarna ovan (firmware-gating, opt-in per funktion,
Polkit-auktorisering, verifiering genom återläsning, fysisk verifiering
på referensenheten) minskar risken men eliminerar den inte. De är
tekniska åtgärder efter bästa förmåga, inte garantier.

- Beteendet är fysiskt verifierat endast på **MSI Katana 17 B13VGK**
  (EC `17L5EMS1.115`); andra modeller är gateade men overifierade.
- Använd inte denna programvara på en bärbar dator du inte har råd att
  skada, och aktivera aldrig skriv-opt-in på kritisk hårdvara.
- Om du är osäker, använd endast funktionerna för skrivskyddad
  telemetri.

**Var försiktig. Du är ensam ansvarig för alla följder av att använda
denna programvara.**
