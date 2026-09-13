<p align="center">
  <sub>
    <a href="Hardware-Support">English</a> ·
    <a href="Hardware-Support.zh">简体中文</a> ·
    <a href="Hardware-Support.tr">Türkçe</a> ·
    <a href="Hardware-Support.de">Deutsch</a> ·
    <a href="Hardware-Support.fr">Français</a> ·
    <a href="Hardware-Support.sv">Svenska</a> ·
    <b>Italiano</b> ·
    <a href="Hardware-Support.pt">Português</a> ·
    <a href="Hardware-Support.es">Español</a> ·
    <a href="Hardware-Support.ar">العربية</a> ·
    <a href="Hardware-Support.hi">हिन्दी</a> ·
    <a href="Hardware-Support.ja">日本語</a> ·
    <a href="Hardware-Support.ko">한국어</a>
  </sub>
</p>

# Supporto hardware

## Dispositivi supportati

| Dispositivo | Stato |
|---|---|
| MSI Katana 17 B13VGK (MS-17L5, EC `17L5EMS1.115`) | dispositivo di riferimento verificato |
| Altri laptop MSI con `msi-ec` | telemetria in sola lettura; scritture gateate da corrispondenza esatta del firmware |
| Modelli non corrispondenti | sola lettura + report diagnostico; supporto della community tramite `msicenter report` |

I livelli di supporto riportati a runtime (`RuntimeCapabilities`
sull'interfaccia D-Bus `Device`) sono: `unknown`, `documented`,
`experimental`, `verified`. La provenienza di ogni funzionalità
semantica viene registrata per dispositivo in `msi-device-db` e nessun
registro non documentato viene mai scritto.

## Stato delle fasi

| Fase | Ambito | Stato |
|---|---|---|
| 0 | ricognizione hardware in sola lettura | completata |
| 1–2 | core in sola lettura, database dispositivi, runtime capabilities, fixture | completate |
| 3 | daemon D-Bus, unità systemd, policy D-Bus, azioni Polkit | completata |
| 4 | scritture semantiche gateate (soglie batteria, modalità ventola, Cooler Boost, Super Battery) | completata — verificata fisicamente il 2026-09-05 |
| 5 | custom fan curves | solo studio di progettazione — nessuna scrittura fino all'esperimento di rollback della tabella EC (AGENTS §35 / `docs/phase5-fan-curve-design.md`) |
| 6 | UI desktop Qt/QML | completata |
| 7 | RGB (MysticLight MS-1565) | `SetRgbColor` verificato fisicamente; modalità effetto implementate; flash-save implementato, test fisico in attesa |
| 8 | scene | completata — CLI + UI validate |
| 9 | diagnostica della community | completata |
| 10 | MUX | solo ricerca — nessuna implementazione |

## Dove aggiungere il supporto per un nuovo dispositivo

Il supporto dei dispositivi è guidato dai dati tramite `msi-device-db`
(profili JSON in `data/devices/`). Ogni profilo registra:

- criteri di corrispondenza DMI (nome scheda, ecc.)
- stringa o stringhe esatte del firmware EC considerate verificate
- livello di supporto per funzionalità e note di provenienza
- (per RGB) USB VID/PID e layout del controller

I nuovi profili dispositivo devono seguire le regole di provenienza in
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
— non si può aggiungere alcun registro o protocollo solo perché compare
in un altro progetto; deve essere documentato o verificato fisicamente.
Vedere [Contribuire](Contributing.it) per la procedura.

## Diagnostica

`msicenter report` produce un dump diagnostico redatto — versione del
kernel, moduli caricati e stato del dispositivo — **senza numeri di
serie né UUID**, pensato per aprire richieste di supporto upstream per
dispositivi non corrispondenti o parzialmente supportati. Vedere
`docs/phase9-diagnostics.md`.
