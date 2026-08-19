# Problemi comuni

Prima di reinstallare tutto, conviene distinguere quale pezzo non sta rispondendo. L'applicazione, NOAA/POTA, Ollama e il RAG sono servizi diversi.

## La pagina non si apre

- Controlla che la finestra nera dell'eseguibile o il terminale siano ancora aperti.
- Prova direttamente `http://127.0.0.1:8080`.
- Verifica che un altro programma non stia già usando la porta 8080.
- Se hai cambiato `CONSIGLIERE_PORT`, usa la nuova porta anche nel browser.

Su Windows, chiudere la scheda non ferma il programma; al contrario, chiudere la finestra nera lo arresta.

## NOAA o POTA non rispondono

Serve una connessione Internet. Un errore temporaneo del servizio pubblico non blocca il registro: se esiste un dato valido precedente, il Consigliere può mostrarlo come cache indicando l'ora della lettura.

Il pulsante **Test** accanto allo stato NOAA aiuta a separare un problema di rete da un problema dell'interfaccia.

## Compare “CONSIGLIO LOCALE”

Non è un guasto dell'applicazione. Significa che Ollama e RAG non sono disponibili, oppure che il testo generato non ha superato la verifica. Il Consigliere è passato alle regole integrate.

Controlla nell'ordine:

1. `ollama -v`
2. `ollama ls` e presenza di `qwen3.5:4b`
3. `http://127.0.0.1:11434`
4. per il RAG, `http://127.0.0.1:8081/health`

Per il significato preciso delle etichette consulta [Ollama, Qwen e RAG](Ollama-Qwen-e-RAG).

## Non trovo i vecchi QSO dopo un aggiornamento

Il database potrebbe essere in una delle due posizioni Windows supportate: accanto al vecchio `.exe` oppure in `%LOCALAPPDATA%\ConsigliereDiStazione`. Non creare nuovi registri a tentativi: chiudi l'app, individua le copie di `swl_logs.db`, conservale entrambe e verifica date e dimensioni prima di sostituire qualcosa.

La pagina [Registro, backup ed esportazioni](Registro-backup-ed-esportazioni) spiega il ripristino prudente.

## SmartScreen segnala l'eseguibile

La build non è firmata digitalmente, quindi Windows può mostrarla come poco conosciuta. Scaricala soltanto dalla release ufficiale e confronta il checksum SHA-256 con il file pubblicato fra gli asset. Se i valori non coincidono, non avviare il programma.

## Il consiglio sembra troppo sicuro

Guarda l'etichetta del percorso usato e confronta il testo con K-index, SFI, spot POTA e segnali ricevuti. Una frase ben scritta non diventa automaticamente un dato radio. Il progetto applica controlli e fallback proprio per ridurre questo rischio, ma la parte AI resta in evoluzione.

Se il problema continua, raccogli messaggio d'errore, sistema operativo, versione del programma e passaggi per riprodurlo; poi apri una [segnalazione su GitHub](https://github.com/111blackeagle111/consigliere-di-stazione/issues).
