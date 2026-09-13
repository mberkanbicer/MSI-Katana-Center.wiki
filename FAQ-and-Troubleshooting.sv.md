<p align="center">
  <sub>
    <a href="FAQ-and-Troubleshooting">English</a> ·
    <a href="FAQ-and-Troubleshooting.zh">简体中文</a> ·
    <a href="FAQ-and-Troubleshooting.tr">Türkçe</a> ·
    <a href="FAQ-and-Troubleshooting.de">Deutsch</a> ·
    <a href="FAQ-and-Troubleshooting.fr">Français</a> ·
    <b>Svenska</b> ·
    <a href="FAQ-and-Troubleshooting.it">Italiano</a> ·
    <a href="FAQ-and-Troubleshooting.pt">Português</a> ·
    <a href="FAQ-and-Troubleshooting.es">Español</a> ·
    <a href="FAQ-and-Troubleshooting.ar">العربية</a> ·
    <a href="FAQ-and-Troubleshooting.hi">हिन्दी</a> ·
    <a href="FAQ-and-Troubleshooting.ja">日本語</a> ·
    <a href="FAQ-and-Troubleshooting.ko">한국어</a>
  </sub>
</p>

# FAQ och felsökning

## Är detta säkert att använda på min bärbara dator?

Det är byggt med flera lager av säkerhetsbarriärer (se
[Säkerhetsmodell](Safety-Model.sv)), men hårdvaruskrivningar innebär
alltid en viss risk, och programvaran är bara **fysiskt verifierad** på
MSI Katana 17 B13VGK (EC `17L5EMS1.115`). På andra modeller är
skrivningar firmware-gateade (de vägrar helt enkelt att köras) om inte
även din exakta EC-firmwaresträng har verifierats. Skrivskyddad
telemetri fungerar betydligt bredare. Se
[Ansvarsfriskrivning](Home.sv#ansvarsfriskrivning).

## Varför misslyckas skrivkommandon med `NotSupported`?

En av de nödvändiga barriärerna är inte uppfylld. Kontrollera, i denna
ordning:

1. Är motsvarande opt-in aktiverat i demonen?
   ```bash
   grep '^Environment=MSI_LINUX_CENTER_ENABLE_'      "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
   ```
2. Rapporterar `msicenter capabilities` att funktionen stöds för din
   upptäckta enhet/firmware? Skrivningar körs endast vid exakt,
   fysiskt verifierad firmwarematchning.
3. Visades Polkit-prompten och godkändes den?

## Behöver jag köra CLI:n med `sudo`?

**Nej — aldrig.** `msicenter` och Qt-UI:t är alltid oprivilegierade. De
kommunicerar med `msi-daemon` (som körs som root, med borttagna
kapabiliteter) via D-Bus, och demonen själv upprätthåller
Polkit-auktorisering för alla skrivningar. Att köra CLI:n med `sudo` är
onödigt och stöds inte.

## Skriv-opt-in är nu aktiverade som standard — hur stänger jag av dem?

Redigera
[`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service)
innan du kör `install`, och sätt de rader
`Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES` som du vill stänga av
till `0`. Se [Installation](Installation.sv#standardopt-in-för-skrivningar).
Att stänga av ett opt-in stoppar endast skrivningar för den funktionen;
skrivskyddad telemetri påverkas inte.

## Kan jag använda detta utan någon hårdvara, till exempel för att utveckla eller testa?

Ja — `./scripts/run-fixture.sh` körs helt mot en fake sysroot
(`MSI_LINUX_CENTER_SYSROOT`), så ingen riktig MSI-hårdvara krävs.

## Min enhet finns inte i listan över stödda enheter — vad händer?

Du får fortfarande skrivskyddad telemetri där `msi-ec` exponerar data;
skrivmetoder nekas eftersom din firmwaresträng inte kommer att matcha
någon verifierad profil. Kör `msicenter report` (maskerar serienummer/
UUID:er) och öppna ett ärende/en diskussion för att hjälpa till att
utöka stödet — se [Bidra](Contributing.sv#var-stöd-för-nya-enheter-läggs-till).

## Varför är RGB flash-save ett separat opt-in från RGB-färg/effekter?

`SetRgbColor` / `SetRgbPresetEffect` är icke beständiga — de träder i
kraft omedelbart men går förlorade vid omstart/strömavbrott och har låg
risk. `SaveRgbState()` skriver till kontrollerns flashminne, vilket är
mer riskfyllt och svårare att återställa om något går fel mitt under
skrivningen, så AGENTS.md §24 kräver att den har sitt eget opt-in
(`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) och sin egen
Polkit-åtgärd. Den väntar också fortfarande på fysisk verifiering. Se
[D-Bus-API](D-Bus-API.sv).

## Demonen startar inte / bygget misslyckas på `hidapi`

Om du bygger på en distribution vars paketerade `hidapi`/
`libhidapi-libusb` inte exporterar symboler som crate:n förväntar sig
(det har setts på vissa Ubuntu-versioner), länkar workspacen hidapi
statiskt mot `libusb-1.0` i stället för distributionens delade bibliotek
— inget `libhidapi-*`-körpaket behövs. Kontrollera att
`libusb-1.0-0-dev` (eller distributionens motsvarighet) och CMake är
installerade och bygg sedan om med `cargo build --release`.

## Var rapporterar jag buggar eller ställer frågor?

Öppna ett ärende i
[GitHub-repositoriet](https://github.com/mberkanbicer/MSI-Katana-Center/issues).
Bifoga utdata från `msicenter report` för hårdvarurelaterade problem.
