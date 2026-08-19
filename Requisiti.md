# Requisiti di sistema

Qui è meglio essere onesti: non esiste ancora un requisito minimo certificato con prove comparabili su molti computer. I numeri seguenti separano ciò che è stato osservato dalle raccomandazioni pratiche.

## Solo applicazione

Registro, storico, esportazioni, backup e motore di regole sono stati usati anche su Raspberry Pi 4 con 4 GB. Questo rende 4 GB una base prudente già incontrata nella storia del progetto, non un minimo garantito.

L'eseguibile distribuito è Windows a 64 bit. Build e test locali usano Python 3.12. Il registro funziona senza Internet; la connessione serve per NOAA, POTA ed eventuali servizi AI remoti.

## Applicazione, Qwen e RAG insieme

La configurazione attuale usa:

| Componente | Dato osservato |
| --- | --- |
| `qwen3.5:4b` Q4_K_M | download Ollama di circa 3,4 GB |
| Qwen caricato, contesto 4096 | circa 3,1 GB indicati da `ollama ps` |
| `nomic-embed-text` | circa 323 MB indicati da `ollama ps` |
| indice tecnico ChromaDB | circa 20 MB |

In una prova locale, Qwen e il modello embedding caricati insieme hanno occupato circa 4,25 GB di VRAM. Mancano ancora sistema operativo, browser, server RAG e applicazione.

Per questo:

- **8 GB di RAM** sono un punto di partenza pratico da valutare, non un minimo garantito;
- **16 GB di RAM** sono consigliati se app, Qwen e RAG girano sullo stesso computer;
- la GPU non è obbligatoria, ma con la sola CPU i tempi possono allungarsi.

Se l'AI gira su un altro computer, la macchina del Consigliere sostiene soltanto l'applicazione base.

## Installare ciò che serve

Per il Consigliere su Windows usa la [release più recente](https://github.com/111blackeagle111/consigliere-di-stazione/releases/latest). Su Linux segui [Installazione](Installazione).

Per Ollama rimandiamo volutamente alle istruzioni ufficiali, perché installer e supporto hardware possono cambiare:

- [Download Ollama](https://ollama.com/download)
- [Ollama su Windows](https://docs.ollama.com/windows)
- [Ollama su Linux](https://docs.ollama.com/linux)

I comandi stabili per preparare il modello sono:

```text
ollama -v
ollama pull qwen3.5:4b
ollama ls
```

Per il RAG aggiungi `ollama pull nomic-embed-text` e segui la guida del progetto swlbot RAG, che resta in sviluppo.

La versione estesa, compresi i test ancora necessari prima di dichiarare un minimo ufficiale, è in [docs/REQUISITI.md](https://github.com/111blackeagle111/consigliere-di-stazione/blob/main/docs/REQUISITI.md).
