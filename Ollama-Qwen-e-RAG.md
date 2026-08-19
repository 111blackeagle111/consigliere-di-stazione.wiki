# Ollama, Qwen e RAG

La parte AI è locale e facoltativa. Il progetto non vuole nascondere quando manca il corpus tecnico o quando una risposta generata non supera i controlli: per questo gli avvisi sono visibili nella dashboard.

L'integrazione con il modello linguistico locale dell'autore è ancora **work in progress**. Registro, NOAA, POTA e motore di regole sono già utilizzabili anche senza installarla.

## L'ordine dei tentativi

Quando serve formulare un alert o un consiglio, il Consigliere prova nell'ordine:

1. **swlbot RAG**, che unisce i dati correnti al corpus tecnico locale;
2. **Qwen diretto tramite Ollama**, se il RAG non risponde;
3. **regole deterministiche integrate**, se non è disponibile alcun modello o se i testi generati non sono affidabili.

Le risposte di RAG e Qwen attraversano una verifica locale. Frequenze assenti dai dati disponibili e affermazioni non supportate su MUF, rumore, DX o aperture vengono scartate.

## Cosa significano gli avvisi

- **CONSIGLIO QWEN SENZA RAG**: Qwen ha risposto, ma non ha consultato il corpus tecnico.
- **CONSIGLIO QWEN DOPO VERIFICA RAG**: il RAG ha risposto, però il suo testo non ha superato il controllo; Qwen ha riformulato i dati verificati.
- **CONSIGLIO LOCALE DOPO VERIFICA AI**: anche l'ultimo testo AI è stato respinto e il risultato proviene soltanto dalle regole locali.

Un'etichetta non è un giudizio estetico sul testo: racconta da dove arriva e quanto è stato possibile verificarlo.

## Installare Ollama e Qwen

Ollama aggiorna nel tempo installer e requisiti. Usa quindi la [pagina ufficiale di download](https://ollama.com/download) e le guide per [Windows](https://docs.ollama.com/windows) o [Linux](https://docs.ollama.com/linux).

Dopo l'installazione:

```text
ollama -v
ollama pull qwen3.5:4b
ollama ls
ollama run qwen3.5:4b
```

L'API locale predefinita è `http://127.0.0.1:11434/api/chat`. Il Consigliere usa normalmente il modello `qwen3.5:4b`.

## Aggiungere swlbot RAG

Il RAG è un progetto separato e non è incluso nella release Windows. Richiede anche il modello di embedding:

```text
ollama pull nomic-embed-text
```

Il servizio atteso dal Consigliere è `http://127.0.0.1:8081/api/advice`; lo stato si può verificare su `http://127.0.0.1:8081/health`.

Le variabili principali sono `SWLBOT_RAG_URL`, `SWLBOT_RAG_TIMEOUT`, `DIRECT_LLM_URL`, `DIRECT_LLM_MODEL` e `DIRECT_LLM_TIMEOUT`. L'elenco completo è nel [README](https://github.com/111blackeagle111/consigliere-di-stazione/blob/main/README.md#modello-locale-e-rag-facoltativi).

## Privacy con endpoint remoti

Gli indirizzi predefiniti usano `localhost`. Se li cambi verso un altro computer, il riepilogo inviato può comprendere QTH, statistiche aggregate per banda e modo e dati NOAA/POTA. I singoli QSO non fanno parte del prompt attuale.

Per memoria e spazio necessari consulta [Requisiti](Requisiti).
