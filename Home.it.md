<p align="center">
  <sub>
    <a href="Home">English</a> ·
    <a href="Home.zh">简体中文</a> ·
    <a href="Home.tr">Türkçe</a> ·
    <a href="Home.de">Deutsch</a> ·
    <a href="Home.fr">Français</a> ·
    <a href="Home.sv">Svenska</a> ·
    <b>Italiano</b> ·
    <a href="Home.pt">Português</a> ·
    <a href="Home.es">Español</a> ·
    <a href="Home.ar">العربية</a> ·
    <a href="Home.hi">हिन्दी</a> ·
    <a href="Home.ja">日本語</a> ·
    <a href="Home.ko">한국어</a>
  </sub>
</p>

# MSI Katana Center

Gestione hardware open source, nativa per Linux, per laptop MSI.
Sviluppato usando **MSI Katana 17 B13VGK** (scheda MS-17L5,
EC `17L5EMS1.115`) come dispositivo di riferimento. Core Rust,
daemon D-Bus, client desktop Qt/QML.

Ogni scrittura hardware è soggetta a gating del firmware,
autorizzazione Polkit, opt-in per funzionalità, verifica tramite
lettura di conferma ed è abilitata solo dopo la verifica fisica sul
laptop di riferimento. Per le regole complete vedere
[Modello di sicurezza](Safety-Model.it) e
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md).

## Contenuto del wiki

- **[Installazione](Installation.it)** — passaggi di build/installazione, requisiti, esecuzione con la fixture
- **[Modello di sicurezza](Safety-Model.it)** — i sei gate di scrittura e gli opt-in predefiniti correnti
- **[Supporto hardware](Hardware-Support.it)** — dispositivi supportati e stato delle fasi
- **[API D-Bus](D-Bus-API.it)** — interfacce, metodi e comandi CLI di scrittura
- **[Contribuire](Contributing.it)** — regole per aggiungere scritture hardware, convenzioni di commit
- **[FAQ e risoluzione dei problemi](FAQ-and-Troubleshooting.it)** — domande e problemi comuni

## Che cos'è

Un Center desktop e una CLI che leggono stato EC di shift/ventola,
temperature, RPM e stato della batteria — e, quando esplicitamente
abilitati, applicano un piccolo insieme di scritture verificate: soglie
di carica, modalità ventola, Cooler Boost, Super Battery, webcam/tasti
Fn e RGB MysticLight.

## Funzionalità

- **Telemetria in sola lettura** — modalità shift/ventola EC,
  temperature CPU/GPU, temperatura/carico per core,
  temperatura/carico per GPU, livelli ventola e RPM reali, stato della
  batteria e soglie di carica, report delle capacità a runtime
- **Scritture verificate e gateate** — soglie di carica della batteria,
  modalità ventola, Cooler Boost, Super Battery, webcam/webcam-block,
  scambio dei tasti Fn/Win
- **RGB della tastiera** — colore fisso ed effetti MysticLight MS-1565
  (breathing, cycle, wave), non persistenti per impostazione predefinita;
  salvataggio in flash dietro un opt-in separato
- **Scene** — insiemi nominati di scritture gateate, con
  apply/import/export tramite CLI e UI, esempi iniziali (Quiet / Cool /
  Battery saver / Gaming lights), automazione opzionale all'avvio,
  sul cambio AC/batteria, sul livello batteria e su pianificazione
  (tutto opt-in, tutto di proprietà dell'UI)
- **System tray** — tooltip con temperature/RPM in tempo reale,
  azioni rapide, scorciatoie da tastiera (Ctrl+Shift+C/B/L/P)
- **UI desktop** — sette pagine (Overview, Cooling, Power, Battery,
  Keyboard RGB, Scenes, Diagnostics)
- **Diagnostica della community** — `msicenter report` senza numeri di
  serie per richieste di supporto upstream
- **Fixture fake-sysroot** — sviluppo e test senza hardware tramite
  `MSI_LINUX_CENTER_SYSROOT`

## Struttura del repository

Workspace Rust (MSRV 1.75): `msi-core`, `msi-device-db`, `msi-hardware`,
`msi-dbus`, `msi-daemon`, `msicenter-cli`, più un client desktop Qt 6 /
QML in `crates/msicenter-ui` (CMake, non membro del workspace Cargo).
L'IPC è D-Bus `org.msilinux.Center`; le scritture privilegiate esistono
solo nel daemon.

## Licenza

Con doppia licenza MIT o Apache-2.0, a scelta dell'utente.

## Avvertenza

Questo software controlla l'hardware del laptop tramite embedded
controller (EC), interfacce di ricarica della batteria e un controller
RGB USB HID. Scritture errate su queste interfacce possono causare
instabilità, problemi termici, riduzione della durata della batteria,
perdita di dati o danni hardware/firmware. Fornito "così com'è", senza
alcuna garanzia. Vedere la
[Disclaimer section del README](https://github.com/mberkanbicer/MSI-Katana-Center#disclaimer--use-at-your-own-risk)
per il testo completo. **L'utente è l'unico responsabile di qualsiasi
conseguenza derivante dall'uso di questo software.**
