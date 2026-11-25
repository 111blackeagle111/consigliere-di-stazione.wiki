# Benvenuto nel Consigliere di Stazione 📡

[English](English) · [Quick Start in English](Quick-Start)

Il Consigliere di Stazione nasce da un'idea semplice: avere nello shack un compagno che guarda i dati solari, osserva l'attività POTA e prova a dare un consiglio utile, senza spedire il registro QSO su servizi esterni.

L'app funziona già come registro locale, pannello NOAA/POTA e assistente basato su regole. L'integrazione con Qwen e con il corpus tecnico RAG è facoltativa ed è ancora **in lavorazione**: quando entra in gioco un modello, l'interfaccia indica chiaramente quale percorso è stato usato.

## Da dove vuoi partire?

- **[Installazione](Installazione)** — Windows, Linux e Raspberry Pi, senza dare per scontato che tu conosca Python.
- **[Primi passi](Primi-passi)** — imposta nominativo e locator, registra il primo QSO e orientati nella dashboard.
- **[NOAA, POTA e i due consigli](NOAA-POTA-e-consigli)** — cosa fanno davvero i pulsanti e quali dati consultano.
- **[Ollama, Qwen e RAG](Ollama-Qwen-e-RAG)** — come funziona la parte AI locale e cosa significano gli avvisi.
- **[Registro, backup ed esportazioni](Registro-backup-ed-esportazioni)** — storico completo, CSV, ADIF e database SQLite.
- **[Requisiti di sistema](Requisiti)** — numeri verificati, indicazioni pratiche e installazione dei componenti facoltativi.
- **[Problemi comuni](Problemi-comuni)** — i controlli da fare quando qualcosa non parte o non risponde.

## Tre cose da sapere subito

1. Il registro resta sul tuo computer, in un database SQLite.
2. Per usare QSO, storico, esportazioni, NOAA, POTA e consigli locali non servono account o abbonamenti.
3. L'eseguibile Windows non contiene Ollama, Qwen o swlbot RAG: sono componenti separati e facoltativi.

Il server ascolta normalmente solo su `127.0.0.1:8080`. L'accesso dalla rete locale si può abilitare volontariamente, ma l'app non ha utenti o password e non va esposta direttamente a Internet.

## Documentazione completa e download

La Wiki serve per trovare rapidamente la strada giusta. Per tutti i dettagli rimangono disponibili il [README](https://github.com/111blackeagle111/consigliere-di-stazione/blob/main/README.md), il [manuale utente](https://github.com/111blackeagle111/consigliere-di-stazione/blob/main/docs/MANUALE_UTENTE.txt) e la [guida rapida per Windows](https://github.com/111blackeagle111/consigliere-di-stazione/blob/main/docs/GUIDA_WINDOWS.txt).

Per scaricare il programma vai alla [release più recente](https://github.com/111blackeagle111/consigliere-di-stazione/releases/latest).

> Un consiglio radio resta un consiglio: confrontalo sempre con NOAA, gli spot POTA e soprattutto con quello che senti davvero in banda.
