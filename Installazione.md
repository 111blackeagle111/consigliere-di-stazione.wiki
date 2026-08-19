# Installazione

Il modo più semplice dipende dal sistema operativo. Su Windows basta l'eseguibile della release; su Linux e Raspberry Pi si parte dal codice sorgente. In entrambi i casi il Consigliere si apre nel browser, ma lavora come applicazione locale.

## Windows

1. Apri la pagina della [release più recente](https://github.com/111blackeagle111/consigliere-di-stazione/releases/latest).
2. Scarica `ConsigliereDiStazione.exe` e il relativo file `.sha256`.
3. Salvali nella stessa cartella e avvia l'eseguibile con un doppio clic.
4. Lascia aperta la finestra nera: il browser dovrebbe aprirsi su `http://localhost:8080`.

Python non serve. Se SmartScreen mostra un avviso, verifica che il file provenga dalla release ufficiale e confronta il checksum seguendo la [guida rapida per Windows](https://github.com/111blackeagle111/consigliere-di-stazione/blob/main/docs/GUIDA_WINDOWS.txt).

Per spegnere davvero l'app premi Invio nella finestra nera oppure chiudila. Chiudere la sola scheda del browser non arresta il server.

## Linux e Raspberry Pi

Da terminale:

```bash
git clone https://github.com/111blackeagle111/consigliere-di-stazione.git
cd consigliere-di-stazione
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python src/main.py
```

Poi apri `http://localhost:8080`. Per fermare il programma usa `Ctrl+C` nel terminale.

La versione verificata durante lo sviluppo è Python 3.12. Altre versioni possono funzionare, ma non sono ancora dichiarate come supportate senza prove specifiche.

## Accesso dalla rete locale

Per impostazione predefinita il server ascolta soltanto su `127.0.0.1`, quindi è raggiungibile dal computer su cui gira. Su una rete fidata puoi avviarlo con `CONSIGLIERE_HOST=0.0.0.0` per aprirlo anche da un altro dispositivo.

Usa questa modalità con cautela: il Consigliere non gestisce account o password e non va esposto direttamente a Internet.

## E la parte AI?

Ollama, Qwen e swlbot RAG non sono compresi nell'eseguibile. Sono facoltativi: senza di loro funzionano comunque registro, storico, esportazioni, NOAA, POTA e consigli basati sulle regole. Se vuoi aggiungerli, continua con [Ollama, Qwen e RAG](Ollama-Qwen-e-RAG).

**Passo successivo:** [Primi passi](Primi-passi)
