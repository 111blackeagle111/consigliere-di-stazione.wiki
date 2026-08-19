# Registro, backup ed esportazioni

Il registro vive in un database SQLite locale. Gli ultimi dieci QSO restano in vista nella dashboard; il resto si apre solo quando serve, così la pagina non diventa un muro di righe.

## Storico completo

Con **Apri storico completo** puoi:

- consultare tutti i QSO manuali, 50 per pagina;
- cercare in nominativo, locator e note;
- filtrare per banda e modo;
- modificare o eliminare un QSO inserito a mano.

La cancellazione è definitiva. Prima di una pulizia importante conviene scaricare un backup.

I record tecnici generati da NOAA e dagli alert rimangono separati: non compaiono tra gli ultimi QSO e non entrano nello storico operativo.

## CSV, ADIF o backup?

- **CSV** esporta tutti i QSO manuali e contiene sia l'ora locale sia UTC. È comodo per fogli di calcolo e controlli.
- **ADIF** esporta i QSO manuali in UTC ed è pensato per lo scambio con software radioamatoriali.
- **Backup database** scarica una copia coerente dell'intero SQLite, comprese impostazioni, dati tecnici NOAA e alert.

Il backup è la scelta giusta per ripristinare tutto. CSV e ADIF servono invece a portare altrove il registro operativo.

## Dove si trova il database

Nelle nuove installazioni:

- Windows: `%LOCALAPPDATA%\ConsigliereDiStazione\swl_logs.db`
- Linux: `${XDG_DATA_HOME:-~/.local/share}/consigliere-di-stazione/swl_logs.db`

Per compatibilità, se l'eseguibile Windows trova un vecchio `swl_logs.db` accanto al file `.exe`, continua a usare quello. Così un aggiornamento non fa sparire dalla vista il registro già esistente.

## Ripristino prudente

1. Chiudi il Consigliere.
2. Conserva una copia del database attuale.
3. Sostituisci `swl_logs.db` nella posizione realmente usata dall'installazione.
4. Riavvia e controlla nominativo, numero di QSO e ultime righe.

I vecchi timestamp non vengono riscritti durante l'aggiornamento. L'interfaccia li mostra nell'ora locale, mentre le esportazioni mantengono anche il riferimento UTC dove previsto.
