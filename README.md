# Coro Party per Windows, macOS e Linux

Coro ti permette di partecipare ai Party PlayStation dal computer. È un progetto indipendente, senza affiliazione con Sony Interactive Entertainment.

## Scarica Coro 0.8.3

| Sistema | Download |
| --- | --- |
| Windows x64 | [Coro-Setup.exe](https://github.com/lorebotta/coro-updates/releases/latest/download/Coro-Setup.exe) |
| macOS 14 o successivo con chip Apple | [DMG per Mac](https://github.com/lorebotta/coro-updates/releases/download/v0.8.3/Coro-0.8.3-mac-arm64.dmg) |
| Linux x86-64 | [DEB amd64](https://github.com/lorebotta/coro-updates/releases/download/v0.8.3/Coro-0.8.3-linux-amd64.deb) · [AppImage x86_64](https://github.com/lorebotta/coro-updates/releases/download/v0.8.3/Coro-0.8.3-linux-x86_64.AppImage) |
| Linux ARM64 | [DEB arm64](https://github.com/lorebotta/coro-updates/releases/download/v0.8.3/Coro-0.8.3-linux-arm64.deb) · [AppImage arm64](https://github.com/lorebotta/coro-updates/releases/download/v0.8.3/Coro-0.8.3-linux-arm64.AppImage) |

[Impronte SHA-256 della 0.8.3](https://github.com/lorebotta/coro-updates/releases/download/v0.8.3/SHA256SUMS.txt) · [Ultima versione e tutti i file](https://github.com/lorebotta/coro-updates/releases/latest)

Su Linux, esegui `uname -m` nel terminale. Se leggi `x86_64`, scegli Linux x86-64. Se leggi `aarch64`, scegli Linux ARM64.

## Condividere lo schermo tra due computer

**Aggiornate entrambi Coro alla 0.8.3** ed entrate nella chat vocale dello stesso Party. Potete condividere entrambi lo schermo nello stesso momento. Ogni persona sceglie che cosa mostrare.

1. Chi condivide attiva **Ricevi richieste su Coro**.
2. Chi vuole guardare sceglie **Richiedi schermo** accanto al nome dell’amico.
3. Chi condivide preme **Scegli finestra**, controlla l’anteprima e conferma con **Condividi con…**.
4. Chi ha inviato la richiesta preme **Guarda** nel Party.

**Per mostrarvi entrambi lo schermo**, chi sta guardando attiva **Ricevi richieste su Coro**. Chi sta già trasmettendo può ora premere **Richiedi schermo** accanto a **Interrompi invio**. Ripetete i passaggi 3 e 4 a ruoli invertiti. Puoi interrompere il tuo invio o chiudere il video dell’amico separatamente.

La condivisione diretta trasmette solo il video. Le voci restano nella chiamata. Alcune reti possono impedire il collegamento diretto.

## Salvare le voci dopo una battuta

1. A ogni ingresso chiedi il consenso a tutti e premi **Ho il consenso di tutti · Attiva** nel Party. Coro tiene in RAM fino a un minuto delle voci che ascolti. Per includere la tua voce inviata, scegliere un’altra cartella o abilitare la scorciatoia, apri **Opzioni** prima della conferma.
2. Quando è successo qualcosa che vuoi tenere, premi **15 s**, **30 s** o **60 s**. Coro salva subito le voci precedenti al clic in un WAV in **Musica/Coro** o nella cartella scelta. Se hai confermato da meno tempo, otterrai solo l’audio già disponibile.
3. Puoi salvare altri momenti con un clic o, se abilitata, con la scorciatoia **Ctrl + Maiusc + F10** su Windows e Linux o **⌘ + Maiusc + F10** su Mac. Il salvataggio rapido è impostato su 30 secondi. Premi **•••** per cambiare durata o ritrovare il file.

Il gioco e le dirette restano esclusi. **Ferma e svuota** cancella l’audio in memoria. Se esci o cambiano i partecipanti, Coro svuota la memoria e richiede una nuova conferma. I WAV già salvati restano sul computer.

## Verificare e installare il download

Chiudi Coro. Prima di aprire il file, scarica `SHA256SUMS.txt` dalla [stessa versione](https://github.com/lorebotta/coro-updates/releases) del pacchetto. Nella cartella dei download esegui il comando per il tuo sistema.

| Sistema | Comando |
| --- | --- |
| Windows, in PowerShell | `(Get-FileHash -LiteralPath .\Coro-Setup.exe -Algorithm SHA256).Hash` |
| macOS, nel Terminale | `shasum -a 256 Coro-0.8.3-mac-arm64.dmg` |
| Linux, nel terminale | `sha256sum nome-del-file` sostituendo `nome-del-file` con il nome del pacchetto scaricato |

Confronta tutti i 64 caratteri con l’impronta accanto allo stesso nome in `SHA256SUMS.txt`. Maiuscole e minuscole sono equivalenti. Se i valori differiscono, lascia chiuso il file e scarica di nuovo entrambi gli allegati dalla stessa versione.

- **Windows** — Apri `Coro-Setup.exe` con un doppio clic. Windows potrebbe mostrare un avviso perché manca la firma Authenticode. Per riaprire l’app cerca **Coro Party** nel menu Start.
- **macOS** — Apri il DMG, trascina Coro in **Applicazioni** e aprilo da lì. L’app ha una firma locale, senza Developer ID o notarizzazione. Se macOS la blocca, verifica l’origine e consulta le [indicazioni di Apple](https://support.apple.com/it-it/102445).
- **Linux** — Su Debian o Ubuntu apri il DEB con il gestore dei pacchetti. Per usare l’AppImage, rendila eseguibile nelle proprietà del file e aprila.

Al primo avvio scegli **Accedi con PlayStation** e completa l’accesso sul sito Sony. Su Mac e Linux l’accesso guidato richiede Chrome, Edge o Chromium.

## Aggiornamenti

**macOS e Linux** — Apri **Novità → Apri i download su GitHub** per scaricare la nuova versione. Chiudi Coro e installa il pacchetto come descritto sopra.

**Windows x64** — Dalla 0.3.0 Coro cerca gli aggiornamenti all’avvio e ogni quattro ore. Li scarica in background e ne verifica la firma e l’integrità. Per controllare manualmente scegli **Novità → Controlla aggiornamenti**.

- Dalla 0.4.0 puoi scegliere **Aggiorna Coro → Riavvia e aggiorna**. Il riavvio interrompe la chiamata. Se preferisci finire la partita, l’aggiornamento si installa quando chiudi l’app.
- Con la 0.3.0 e la 0.3.1 attendi **Pronto** e chiudi Coro. Se hai la 0.2.1 o una versione precedente, installa una volta la versione corrente senza disinstallare quella vecchia.

Le versioni di collaudo `-dev` hanno un profilo separato e richiedono l’installazione manuale della versione stabile.

## Sicurezza

Non condividere credenziali, codici NPSSO, file di sessione o schermate di accesso. Questa pagina ospita i download pubblici. Gli archivi automatici di GitHub contengono solo questa guida.

Coro deriva da PartyBridge. L’app contiene la licenza MIT e gli avvisi di terze parti.
