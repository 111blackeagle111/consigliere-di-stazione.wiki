# NOAA, POTA e i due consigli

Questa è la parte che può creare più confusione, perché i pulsanti lavorano sugli stessi dati ma non fanno lo stesso mestiere.

## Aggiorna Dati Solar (NOAA)

Legge K-index e Solar Flux Index dai servizi NOAA SWPC, mostra una breve interpretazione e salva un record tecnico di tipo `PROP`. Quel record non compare nello storico QSO.

K-index e SFI aiutano a leggere la situazione, ma non garantiscono da soli un'apertura. Vanno confrontati con spot correnti e segnali realmente ricevuti.

## Cerca Stazioni Attive (POTA)

Usa la banda e il modo selezionati e mostra fino a dieci spot correnti corrispondenti. Quando hai impostato il QTH, aggiunge distanza, azimut e direzione agli spot dotati di locator valido.

Il limite di dieci riguarda soltanto l'elenco mostrato nella dashboard. Quando il Consigliere prepara un alert o un consiglio, raccoglie e raggruppa l'attività POTA disponibile su tutte le bande riconosciute. La ricerca POTA non salva QSO.

## Controlla Ora (Genera Alert)

Questo pulsante guarda la situazione attuale:

- aggiorna NOAA;
- consulta POTA su tutte le bande;
- usa il QTH per interpretare gli spot localizzati;
- genera, quando ci sono elementi sufficienti, un alert tecnico.

Non consulta i QSO inseriti a mano. L'eventuale alert viene salvato come record tecnico separato e non appare nello storico operativo.

## Chiedi Consiglio all'IA (usa anche il tuo storico)

Parte dagli stessi dati correnti, ma aggiunge le statistiche aggregate di **tutti** i QSO manuali presenti nel database, senza limite temporale o numerico. I conteggi per banda e modo vengono calcolati direttamente da SQLite: non serve caricare in memoria ogni singola riga e i QSO completi non vengono inseriti nel prompt.

Il consiglio appare nella pagina e non viene salvato come QSO.

## Devo premere prima NOAA e POTA?

No. Entrambi i controlli raccolgono direttamente i dati che servono. Se hai premuto un pulsante pochi secondi prima, riutilizzano la cache ancora valida: 60 secondi per NOAA e 30 per POTA. L'interfaccia mostra l'ora del dato e l'età della cache.

Se un servizio pubblico non risponde ma esiste un valore precedente, l'app può usare l'ultimo dato valido e lo segnala. Questo evita di spacciare un dato vecchio per una lettura appena ricevuta.

**Come viene scritto il testo:** [Ollama, Qwen e RAG](Ollama-Qwen-e-RAG)
