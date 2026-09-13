<p align="center">
  <sub>
    <a href="Safety-Model">English</a> ·
    <a href="Safety-Model.zh">简体中文</a> ·
    <a href="Safety-Model.tr">Türkçe</a> ·
    <a href="Safety-Model.de">Deutsch</a> ·
    <a href="Safety-Model.fr">Français</a> ·
    <a href="Safety-Model.sv">Svenska</a> ·
    <b>Italiano</b> ·
    <a href="Safety-Model.pt">Português</a> ·
    <a href="Safety-Model.es">Español</a> ·
    <a href="Safety-Model.ar">العربية</a> ·
    <a href="Safety-Model.hi">हिन्दी</a> ·
    <a href="Safety-Model.ja">日本語</a> ·
    <a href="Safety-Model.ko">한국어</a>
  </sub>
</p>

# Modello di sicurezza

MSI Katana Center controlla l'hardware tramite embedded controller (EC),
interfacce batteria Linux `power_supply` e un controller RGB USB HID.
Ogni percorso di scrittura attraversa sei gate stratificati prima di
raggiungere l'hardware.

1. **Gate del firmware** — le scritture vengono eseguite solo quando il
   firmware EC del dispositivo corrisponde esattamente a una stringa di
   firmware verificata fisicamente (`17L5EMS1.115` sul dispositivo di
   riferimento).
2. **Gate di opt-in** — ogni famiglia di scritture è dietro una propria
   variabile d'ambiente del daemon per funzionalità. L'unità systemd
   distribuita abilita per impostazione predefinita battery, fan-mode,
   cooler-boost, RGB, webcam, webcam-block e fn-key (Super Battery e RGB
   flash-save restano disattivati). Vedere
   [Installazione](Installation.it#opt-in-di-scrittura-predefiniti) per
   cambiare questa impostazione.
3. **Gate Polkit** — ogni metodo di scrittura D-Bus è mappato sulla
   propria azione Polkit; il daemon richiede l'autorizzazione prima di
   scrivere.
4. **Verifica tramite lettura di conferma** — le scritture EC e batteria
   vengono rilette dopo l'applicazione e confrontate con il valore
   richiesto; scritture fallite o non corrispondenti eseguono il
   rollback allo stato precedente.
5. **Verifica fisica** — un percorso di scrittura viene rilasciato solo
   dopo essere stato provato sul laptop di riferimento e dopo che il
   risultato è stato registrato in `docs/phase4-*-validation.md` e nei
   relativi documenti di progettazione.
6. **Nessuna supposizione** — i registri non documentati non vengono mai
   scritti; la provenienza di ogni funzionalità hardware è registrata nel
   profilo dispositivo (`msi-device-db`).

## Confine di fiducia

- La UI Qt/QML e la CLI (`msicenter`) sono **sempre non privilegiate**.
  Non eseguirle mai con `sudo`.
- `msi-daemon` gira come root (i file di soglia del kernel sono di root)
  ma la sua unità systemd rimuove tutte le capability Linux non
  necessarie.
- Gate del firmware, validazione dei limiti, controlli di read-back e
  rollback risiedono tutti nel daemon — mai nella UI o nella CLI —
  così il confine di fiducia non può essere aggirato da un client
  compromesso o difettoso.
- La policy D-Bus concede solo a root la proprietà di
  `org.msilinux.Center`; i client non privilegiati possono invocarlo,
  mentre Polkit protegge singolarmente ogni metodo di scrittura.

## Schema di rollback

Ogni funzione di scrittura gateata in `msi-hardware` segue lo stesso
schema:

1. Leggere il valore precedente.
2. Scrivere il nuovo valore. In caso di errore di I/O, tentare il
   rollback al valore precedente e restituire un errore (distinguendo un
   rollback pulito da un rollback fallito).
3. Rileggere il valore applicato.
4. Confrontarlo con il valore richiesto. In caso di mancata
   corrispondenza, tentare il rollback e restituire un errore di
   verifica.

Questo vale per soglie batteria, modalità ventola, Cooler Boost, Super
Battery, webcam, webcam-block e scritture Fn/Win. Le scritture RGB
usano invece un modello di verifica visiva (non esiste read-back sul
dispositivo USB HID), con **nessun flash-save** a meno che non sia
abilitato il separato opt-in flash RGB, a rischio più elevato.

## Lavoro rinviato / vietato

- **Phase 5 custom fan curves**: il codice è **vietato** finché non
  viene registrato un esperimento di rollback della tabella EC con
  consenso esplicito (vedere `docs/phase5-fan-curve-design.md` e
  AGENTS.md §35). Solo progettazione — nessuna implementazione.
- **RGB flash-save**: implementato ma gateato dietro il proprio opt-in
  (`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) e la propria azione
  Polkit (`org.msilinux.Center.set-rgb-save`); la verifica fisica è
  ancora in attesa.
- **MUX switching (Phase 10)**: solo ricerca, nessuna implementazione.
  Vedere `docs/deferred-features-research.md`.

## Avvertenza

Questo software controlla l'hardware del laptop tramite embedded
controller (EC), interfacce di ricarica della batteria e un controller
RGB USB HID. Scritture errate su queste interfacce possono causare
instabilità, problemi termici, riduzione della durata della batteria,
perdita di dati o danni hardware/firmware.

Questo progetto è fornito "così com'è", senza alcuna garanzia, espressa
o implicita. Autori e contributori non accettano alcuna responsabilità
per danni, perdita di dati o malfunzionamenti derivanti dall'uso di
questo software — inclusi danni al laptop, alla batteria, alla tastiera
o a qualsiasi altro componente hardware.

Le mitigazioni sopra descritte (gating del firmware, opt-in per
funzionalità, autorizzazione Polkit, verifica tramite read-back,
verifica fisica sul dispositivo di riferimento) riducono il rischio ma
non lo eliminano. Sono misure ingegneristiche di best effort, non
garanzie.

- Il comportamento è verificato fisicamente solo su **MSI Katana 17
  B13VGK** (EC `17L5EMS1.115`); gli altri modelli sono gateati ma non
  verificati.
- Non usare questo software su un laptop che non puoi permetterti di
  danneggiare e non abilitare mai gli opt-in di scrittura su hardware
  critico.
- In caso di dubbio, usare solo le funzionalità di telemetria in sola
  lettura.

**Agire con cautela. L'utente è l'unico responsabile di qualsiasi
conseguenza derivante dall'uso di questo software.**
