# Coro Party per Windows x64

[**Scarica Coro-Setup.exe per Windows x64**](https://github.com/lorebotta/coro-updates/releases/latest/download/Coro-Setup.exe) · [Ultima versione e checksum](https://github.com/lorebotta/coro-updates/releases/latest)

Coro è un client indipendente per partecipare ai Party PlayStation dal PC. Non è affiliato a Sony Interactive Entertainment.

## Novità della 0.8.1

- Se PlayStation rifiuta il collegamento mentre il Party si aggiorna, Coro rilegge i dati della chat vocale prima di riprovare.
- Se compare **Voce scollegata**, premi **Rientra in voce** per riconnetterti senza lasciare il Party.
- Sui PC con più schede di rete, Coro controlla quale usa Windows per raggiungere il servizio vocale.

## Novità della 0.8.0

- L’audio del party gestisce meglio i ritardi durante la condivisione e il passaggio alla mini-finestra.
- Con **Apri griglia** puoi guardare fino a quattro dirette e scegliere quale ascoltare.
- **Richiedi schermo** funziona tra utenti Coro che hanno attivato le richieste. Se un amico usa solo PS5, completa la richiesta in PlayStation App.
- **Clip del party** salva gli ultimi 15, 30 o 60 secondi in WAV. Chiedi il consenso di tutti prima di attivarla per la chiamata.
- **Doppia chat** permette di dare priorità al gioco o al party. Per separare i microfoni serve configurare l’audio del gioco sul PC.
- Puoi entrare in **Solo ascolto** senza microfono e consultare la diagnostica in **Audio e voce**.

## Quale versione scaricare

Questa pagina distribuisce la **versione stabile per Windows x64**. Se usi macOS o Linux, il file EXE non è adatto al tuo sistema. Le versioni di collaudo `-dev` hanno un profilo separato e richiedono l’installazione manuale della versione stabile.

## Installazione

1. Chiudi Coro se lo stai usando.
2. Scarica **Coro-Setup.exe** dal link qui sopra. Prima di aprirlo, confronta l’impronta del file con quella pubblicata assieme alla versione.
3. Apri **Coro-Setup.exe** con un doppio clic. Per riaprire l’app cerca **Coro Party** nel menu Start. Se occorre accedere, usa **Accedi con PlayStation** e completa l’accesso sul sito Sony.

### Come verificare il download

Apri [l’elenco delle versioni](https://github.com/lorebotta/coro-updates/releases), scegli la stessa versione dell’installer e scarica **SHA256SUMS.txt**. Nella cartella dei download apri PowerShell ed esegui il comando seguente.

```powershell
(Get-FileHash -LiteralPath .\Coro-Setup.exe -Algorithm SHA256).Hash
```

Confronta tutti i 64 caratteri con l’impronta accanto a **Coro-Setup.exe** nel file di testo. Le maiuscole e le minuscole sono equivalenti. Se i valori differiscono, lascia chiuso il file e scarica di nuovo entrambi gli allegati dalla stessa versione.

## Aggiornamenti

Dalla 0.3.0 Coro cerca gli aggiornamenti all’avvio e ogni quattro ore. Li scarica in background e ne verifica firma e integrità. Per controllare manualmente scegli **Novità**.

Dalla 0.4.0, quando compare **Aggiorna Coro**, puoi scegliere quando installare.

- **Per aggiornare subito**, premi **Aggiorna Coro** e scegli **Riavvia e aggiorna**. Il riavvio interrompe la chiamata. Coro si riapre al termine dell’installazione.
- **Per finire la partita**, continua a usare Coro. L’aggiornamento si installa quando chiudi l’app, che resta chiusa.

Con la 0.3.0 e la 0.3.1, quando compare **Pronto**, chiudi Coro. Si riaprirà dopo l’installazione. Se hai la 0.2.1 o una versione precedente, installa una volta la versione corrente senza disinstallare quella vecchia.

## Sicurezza

L’installer è privo di firma Authenticode. Windows potrebbe mostrare un avviso. Controlla l’origine del file prima di eseguirlo. La firma degli aggiornamenti viene verificata direttamente da Coro.

Non condividere credenziali, codici NPSSO, file di sessione o schermate di accesso. Questa pagina ospita i download pubblici. Gli archivi automatici di GitHub contengono solo questa pagina.

Coro deriva da PartyBridge. L’app contiene la licenza MIT e gli avvisi di terze parti.
