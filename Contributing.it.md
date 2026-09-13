<p align="center">
  <sub>
    <a href="Contributing">English</a> ·
    <a href="Contributing.zh">简体中文</a> ·
    <a href="Contributing.tr">Türkçe</a> ·
    <a href="Contributing.de">Deutsch</a> ·
    <a href="Contributing.fr">Français</a> ·
    <a href="Contributing.sv">Svenska</a> ·
    <b>Italiano</b> ·
    <a href="Contributing.pt">Português</a> ·
    <a href="Contributing.es">Español</a> ·
    <a href="Contributing.ar">العربية</a> ·
    <a href="Contributing.hi">हिन्दी</a> ·
    <a href="Contributing.ja">日本語</a> ·
    <a href="Contributing.ko">한국어</a>
  </sub>
</p>

# Contribuire

Leggere
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
in modo completo prima di contribuire — è l'insieme di regole primario
sia per i contributori umani sia per quelli AI. Questa pagina riassume
le parti più importanti per una prima PR; non sostituisce il documento
completo.

## Principio fondamentale

**Sicurezza e correttezza hanno la precedenza sulla velocità di rilascio
delle funzionalità.** Non dedurre comportamenti hardware non
documentati e non aggiungere scritture hardware solo perché un registro
o un protocollo compare in un progetto esterno (ad esempio note di
reverse engineering provenienti da uno strumento di un altro vendor).

## Regole per qualsiasi percorso di scrittura hardware

Un percorso di scrittura nuovo o modificato, prima di poter essere
unito, deve:

1. Essere **semantico e specifico per funzionalità** — non esporre mai
   indirizzi EC raw, percorsi sysfs arbitrari, metodi ACPI/WMI arbitrari
   o report HID arbitrari.
2. Essere **gateato dal firmware** — eseguirsi solo su una stringa di
   firmware esatta e verificata fisicamente.
3. Essere **opt-in** — dietro la propria variabile d'ambiente dedicata
   `MSI_LINUX_CENTER_ENABLE_*_WRITES`, mai raggruppato in un opt-in
   esistente.
4. Essere **gateato da Polkit** — mappato sulla propria azione Polkit.
5. Avere **verifica tramite read-back e rollback** ovunque
   l'interfaccia hardware consenta di rileggere il valore (RGB, che non
   ha un percorso di read-back, usa invece la verifica visiva —
   documentata come eccezione, non come scorciatoia).
6. Essere **verificato fisicamente** sul laptop di riferimento (o
   chiaramente marcato come non verificato/sperimentale) prima di essere
   dichiarato funzionante, con la verifica registrata in
   `docs/phase*-*-validation.md`.
7. Avere la **provenienza** registrata nel profilo dispositivo
   (`msi-device-db`) — da dove provengono registro/comportamento e come
   sono stati confermati.

Le PR che saltano uno qualsiasi di questi punti non verranno unite,
indipendentemente da quanto bene la funzionalità funzioni per il resto.

## Vietato senza consenso preventivo

- **Codice** Phase 5 custom fan curve — solo progettazione finché
  l'esperimento di rollback della tabella EC in AGENTS.md §35 non è
  soddisfatto sul firmware di riferimento.
- Abilitare gli opt-in `MSI_LINUX_CENTER_ENABLE_*_WRITES` o eseguire
  comandi di scrittura su hardware reale da un contesto automatizzato/
  agent senza conferma esplicita dell'utente.
- Implementazione del MUX switching (Phase 10 è solo ricerca).

## Build e test

```bash
cargo build --release
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
./scripts/run-fixture.sh          # hardware-free dev/test via fake sysroot
./scripts/run-local-readonly.sh   # read-only on real hardware
```

UI Qt:

```bash
cmake -S crates/msicenter-ui -B crates/msicenter-ui/build
cmake --build crates/msicenter-ui/build -j
```

La CI (`.github/workflows/ci.yml`) esegue `cargo test` e clippy a ogni
push/PR — mantenerli entrambi verdi.

## Convenzioni di commit

Anteporre ai commit il prefisso dell'area toccata:

- `feat:` — nuove funzionalità
- `fix:` — correzioni di bug
- `docs:` — documentazione (README, documenti adiacenti al wiki,
  commenti)
- `ui:` — modifiche alla UI Qt/QML
- `rgb:` — modifiche specifiche RGB/MysticLight
- `scripts:` — script di installazione, build e sviluppo
- `packaging:` — unità systemd, policy Polkit, policy D-Bus, metadati
  deb/rpm

## Dove aggiungere il supporto per nuovi dispositivi

I nuovi profili dispositivo si trovano in `data/devices/`
(`msi-device-db`). Ogni profilo richiede criteri di corrispondenza DMI,
stringa o stringhe esatte di firmware verificato, un livello di supporto
per funzionalità e note di provenienza. Vedere
[Supporto hardware](Hardware-Support.it#dove-aggiungere-il-supporto-per-un-nuovo-dispositivo).

## Ottenere aiuto

Aprire una issue con l'output di `msicenter report` (senza numeri di
serie inclusi) per domande sul supporto hardware, oppure avviare una
discussione per questioni di progettazione prima di scrivere codice che
tocchi un nuovo percorso di scrittura.
