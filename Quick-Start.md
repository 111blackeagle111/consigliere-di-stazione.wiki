# Quick Start

[English home](English) · [Italian installation guide](Installazione)

## Install and open the dashboard

On **Windows**, download `ConsigliereDiStazione.exe` and `ConsigliereDiStazione.exe.sha256` from the [latest release](https://github.com/111blackeagle111/consigliere-di-stazione/releases/latest). In PowerShell, run the following command in the download folder and compare the result with the hash in the `.sha256` file. If they match, open the executable. Leave its console window open while you use the dashboard.

```powershell
(Get-FileHash .\ConsigliereDiStazione.exe -Algorithm SHA256).Hash
```

On **Linux or Raspberry Pi**, run:

```bash
git clone https://github.com/111blackeagle111/consigliere-di-stazione.git
cd consigliere-di-stazione
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python src/main.py
```

Open `http://localhost:8080`. On Linux, press Ctrl+C in the terminal to stop the app. On Windows, press Enter in the console or close it.

## Log your first QSO

At the top of the dashboard, click the callsign next to **Operatore** to set your own callsign. Click the locator next to **QTH** to set your station's Maidenhead locator. The locator in the log form is for the other station.

Under **Nuovo QSO** (New QSO), enter the frequency in MHz, choose a mode and enter the station's callsign. Add the received report, locator and notes if you have them. Click **Salva QSO** (Save QSO).

The dashboard shows your ten latest contacts. Use **Apri storico completo** (Open full history) to search, filter, edit or delete entries. **Esporta CSV** and **Esporta ADIF** download the contact log. **Backup database** downloads a copy of the full SQLite database, including settings and technical records.

## Check the bands

**Controlla Ora (Genera Alert)** gets current NOAA readings and POTA activity across the bands. The alert is based on current conditions and can be saved as a technical record. It uses your QTH when spots have a locator.

**Chiedi Consiglio all'IA (usa anche il tuo storico)** also uses counts by band and mode from your entire manual QSO history. The advice appears on screen. Both buttons fetch NOAA and POTA data themselves and reuse recent results when available.

The built-in rules can provide advice without installing a model. If you've set up Ollama and see **CONSIGLIO QWEN SENZA RAG**, the answer came from Qwen without access to the technical reference material. Whatever the source, check the suggestion against the spots and what you actually hear on the band.
