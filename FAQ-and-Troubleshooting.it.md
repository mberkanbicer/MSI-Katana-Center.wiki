<p align="center">
  <sub>
    <a href="FAQ-and-Troubleshooting">English</a> ·
    <a href="FAQ-and-Troubleshooting.zh">简体中文</a> ·
    <a href="FAQ-and-Troubleshooting.tr">Türkçe</a> ·
    <a href="FAQ-and-Troubleshooting.de">Deutsch</a> ·
    <a href="FAQ-and-Troubleshooting.fr">Français</a> ·
    <a href="FAQ-and-Troubleshooting.sv">Svenska</a> ·
    <b>Italiano</b> ·
    <a href="FAQ-and-Troubleshooting.pt">Português</a> ·
    <a href="FAQ-and-Troubleshooting.es">Español</a> ·
    <a href="FAQ-and-Troubleshooting.ar">العربية</a> ·
    <a href="FAQ-and-Troubleshooting.hi">हिन्दी</a> ·
    <a href="FAQ-and-Troubleshooting.ja">日本語</a> ·
    <a href="FAQ-and-Troubleshooting.ko">한국어</a>
  </sub>
</p>

# FAQ e risoluzione dei problemi

## È sicuro da usare sul mio laptop?

È costruito con gate di sicurezza a più livelli (vedere
[Modello di sicurezza](Safety-Model.it)), ma le scritture hardware
comportano sempre un certo rischio e il software è **verificato
fisicamente** solo su MSI Katana 17 B13VGK (EC `17L5EMS1.115`). Sugli
altri modelli, le scritture sono gateate dal firmware (si limitano a
rifiutarsi di eseguire) a meno che anche la stringa esatta del proprio
firmware EC non sia stata verificata. La telemetria in sola lettura
funziona molto più ampiamente. Vedere
l'[Avvertenza](Home.it#avvertenza).

## Perché i comandi di scrittura falliscono con `NotSupported`?

Uno dei gate richiesti non è soddisfatto. Verificare, nell'ordine:

1. L'opt-in corrispondente è abilitato nel daemon?
   ```bash
   grep '^Environment=MSI_LINUX_CENTER_ENABLE_'      "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
   ```
2. `msicenter capabilities` riporta la funzionalità come supportata per
   il dispositivo/firmware rilevato? Le scritture vengono eseguite solo
   su una corrispondenza del firmware esatta e verificata fisicamente.
3. Il prompt di Polkit è apparso ed è stato approvato?

## Devo eseguire la CLI con `sudo`?

**No — mai.** `msicenter` e la UI Qt sono sempre non privilegiati.
Parlano con `msi-daemon` (che invece gira come root, con capability
rimosse) tramite D-Bus, e il daemon applica direttamente
l'autorizzazione Polkit per qualsiasi scrittura. Eseguire la CLI con
`sudo` è inutile e non supportato.

## Gli opt-in di scrittura ora sono abilitati per impostazione predefinita — come faccio a disabilitarli?

Modificare
[`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service)
prima di eseguire `install`, impostando a `0` le righe
`Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES` che si desidera
disabilitare. Vedere
[Installazione](Installation.it#opt-in-di-scrittura-predefiniti).
Disabilitare un opt-in blocca solo le scritture di quella funzionalità;
la telemetria in sola lettura non viene influenzata.

## Posso usarlo senza hardware, ad esempio per sviluppare o testare?

Sì — `./scripts/run-fixture.sh` viene eseguito interamente contro un
fake sysroot (`MSI_LINUX_CENTER_SYSROOT`), quindi non è richiesto alcun
hardware MSI reale.

## Il mio dispositivo non è nell'elenco dei dispositivi supportati — cosa succede?

Si ottiene comunque la telemetria in sola lettura ovunque `msi-ec`
esponga dati; i metodi di scrittura vengono rifiutati perché la stringa
del firmware non corrisponderà ad alcun profilo verificato. Eseguire
`msicenter report` (redige numeri di serie/UUID) e aprire una issue/
discussione per contribuire ad ampliare il supporto — vedere
[Contribuire](Contributing.it#dove-aggiungere-il-supporto-per-nuovi-dispositivi).

## Perché RGB flash-save è un opt-in separato rispetto a colore/effetti RGB?

`SetRgbColor` / `SetRgbPresetEffect` sono non persistenti — hanno effetto
immediato ma vengono persi al riavvio/in caso di interruzione di
alimentazione e comportano un rischio basso. `SaveRgbState()` scrive
nella memoria flash del controller, operazione più rischiosa e più
difficile da invertire se qualcosa va storto durante la scrittura; per
questo AGENTS.md §24 richiede che abbia un proprio opt-in
(`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) e una propria azione
Polkit. Inoltre è ancora in attesa di verifica fisica. Vedere
[API D-Bus](D-Bus-API.it).

## Il daemon non si avvia / la build fallisce su `hidapi`

Se si compila su una distribuzione il cui pacchetto `hidapi`/
`libhidapi-libusb` non esporta i simboli attesi dalla crate (situazione
osservata su alcune versioni di Ubuntu), il workspace collega hidapi in
modo statico contro `libusb-1.0` invece della libreria condivisa della
distribuzione — non è necessario alcun pacchetto runtime `libhidapi-*`.
Assicurarsi che `libusb-1.0-0-dev` (o l'equivalente della propria
distribuzione) e CMake siano installati, quindi ricompilare con
`cargo build --release`.

## Dove segnalo bug o faccio domande?

Aprire una issue nel
[repository GitHub](https://github.com/mberkanbicer/MSI-Katana-Center/issues).
Includere l'output di `msicenter report` per i problemi legati
all'hardware.
