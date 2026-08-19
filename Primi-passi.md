# Primi passi

Al primo avvio non serve configurare tutto. Imposta nominativo e QTH, registra un QSO di prova e poi esplora i dati in tempo reale.

## Nominativo e QTH

In cima alla dashboard trovi il nominativo dell'operatore. Cliccalo, scrivi il tuo e premi Invio.

Accanto trovi **QTH: Imposta locator**. Inserisci un locator Maidenhead di 4 o 6 caratteri, per esempio `JN65` o `JN65ER`. Il programma ne ricava localmente il centro geografico: latitudine e longitudine servono per stimare distanza, azimut e direzione degli spot POTA che contengono un locator valido.

Il locator del tuo QTH e quello inserito nel modulo **Nuovo QSO** non sono la stessa cosa: il primo descrive la tua stazione, il secondo la stazione collegata o ascoltata.

## Registra il primo QSO

Nel riquadro **Nuovo QSO** inserisci:

- frequenza in MHz, per esempio `14.250` o `7.074`;
- modo;
- nominativo;
- RST ricevuto, locator e note se disponibili.

Premi **Salva QSO**. La banda viene ricavata automaticamente dalla frequenza e il record compare fra gli ultimi dieci QSO.

I dati sono controllati anche dal server. Frequenze negative, modi non previsti, locator errati e campi troppo lunghi vengono rifiutati anche se qualcuno prova a costruire la richiesta a mano.

## Orientarsi nella dashboard

La pagina è divisa in tre zone principali:

1. registro e riepilogo dello storico;
2. dati NOAA e attività POTA;
3. alert e consiglio operativo.

Gli aggiornamenti NOAA e gli alert sono record tecnici: rimangono nel database, ma non si mescolano ai QSO inseriti a mano. I pulsanti POTA e consiglio non creano QSO automaticamente.

Quando avrai più di dieci collegamenti, usa **Apri storico completo**. Lo storico cerca in nominativi, locator e note, filtra per banda o modo e mostra 50 righe per pagina.

**Per capire bene i pulsanti:** [NOAA, POTA e i due consigli](NOAA-POTA-e-consigli)
