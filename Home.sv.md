<p align="center">
  <sub>
    <a href="Home">English</a> ·
    <a href="Home.zh">简体中文</a> ·
    <a href="Home.tr">Türkçe</a> ·
    <a href="Home.de">Deutsch</a> ·
    <a href="Home.fr">Français</a> ·
    <b>Svenska</b> ·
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

Linux-inbyggd, öppen källkodsbaserad hårdvaruhantering för MSI-bärbara
datorer. Utvecklad med **MSI Katana 17 B13VGK** (kort MS-17L5,
EC `17L5EMS1.115`) som referensenhet. Rust-kärna, D-Bus-demon,
Qt/QML-skrivbordsklient.

Varje hårdvaruskrivning är firmware-gatead, Polkit-auktoriserad,
opt-in per funktion, verifierad genom återläsning och aktiveras först
eftersom den har verifierats fysiskt på referensdatorn. Se
[Säkerhetsmodell](Safety-Model.sv) och
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
för de fullständiga reglerna.

## Wikins innehåll

- **[Installation](Installation.sv)** — bygg-/installationssteg, krav, körning mot fixture
- **[Säkerhetsmodell](Safety-Model.sv)** — de sex skrivbarriärerna och aktuella standardvärden för opt-in
- **[Hårdvarustöd](Hardware-Support.sv)** — stödda enheter och fasstatus
- **[D-Bus-API](D-Bus-API.sv)** — gränssnitt, metoder och CLI-skrivkommandon
- **[Bidra](Contributing.sv)** — regler för att lägga till hårdvaruskrivningar, commit-konventioner
- **[FAQ och felsökning](FAQ-and-Troubleshooting.sv)** — vanliga frågor och problem

## Vad det är

Ett skrivbords-Center och en CLI som läser EC-lägen för shift/fläkt,
temperaturer, RPM och batteristatus — och, när de uttryckligen har
aktiverats, tillämpar ett litet antal verifierade skrivningar:
laddningströsklar, fläktläge, Cooler Boost, Super Battery,
webbkamera/Fn-tangenter och MysticLight RGB.

## Funktioner

- **Skrivskyddad telemetri** — EC shift-/fläktlägen, CPU/GPU-
  temperaturer, temperatur/belastning per kärna, temperatur/belastning
  per GPU, fläktnivåer och verkliga RPM, batteristatus och
  laddningströsklar, körningstidsrapportering av kapabiliteter
- **Gateade, verifierade skrivningar** — batteriets laddningströsklar,
  fläktläge, Cooler Boost, Super Battery, webbkamera/webcam-block,
  byte mellan Fn/Win-tangenter
- **Tangentbords-RGB** — MysticLight MS-1565 fast färg och effekter
  (breathing, cycle, wave), icke beständiga som standard; flash-save
  bakom ett separat opt-in
- **Scener** — namngivna buntar av gateade skrivningar, med
  apply/import/export i CLI och UI, startexempel (Quiet / Cool /
  Battery saver / Gaming lights), valfri automation vid start,
  växling mellan nät/batteri, batterinivå och schema (allt opt-in,
  allt ägt av UI:t)
- **System tray** — verktygstips med live-temp/RPM, snabbåtgärder,
  tangentbordsgenvägar (Ctrl+Shift+C/B/L/P)
- **Skrivbords-UI** — sju sidor (Overview, Cooling, Power, Battery,
  Keyboard RGB, Scenes, Diagnostics)
- **Community-diagnostik** — `msicenter report` utan serienummer för
  uppströms supportärenden
- **Fake-sysroot-fixture** — hårdvarufri utveckling och testning via
  `MSI_LINUX_CENTER_SYSROOT`

## Repositoriets layout

Rust-workspace (MSRV 1.75): `msi-core`, `msi-device-db`, `msi-hardware`,
`msi-dbus`, `msi-daemon`, `msicenter-cli`, plus en Qt 6 / QML-
skrivbordsklient i `crates/msicenter-ui` (CMake, inte medlem i Cargo-
workspacen). IPC är D-Bus `org.msilinux.Center`; privilegierade
skrivningar finns endast i demonen.

## Licens

Dubbellicensierat under MIT eller Apache-2.0, efter eget val.

## Ansvarsfriskrivning

Denna programvara styr den bärbara datorns hårdvara via embedded
controller (EC), batteriladdningsgränssnitt och en USB HID RGB-
kontroller. Felaktiga skrivningar till dessa gränssnitt kan orsaka
instabilitet, termiska problem, försämrad batterilivslängd,
dataförlust eller skada på hårdvara/firmware. Tillhandahålls i
"befintligt skick", utan någon form av garanti. Se README:s
[Disclaimer section](https://github.com/mberkanbicer/MSI-Katana-Center#disclaimer--use-at-your-own-risk)
för den fullständiga texten. **Du är ensam ansvarig för alla följder av
att använda denna programvara.**
