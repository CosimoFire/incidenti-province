# Energia idroelettrica in Italia

Grafici interattivi nello stile Radar QN (skill `radar-dataviz`), pubblicati con GitHub Pages: https://cosimofire.github.io/incidenti-province/idroelettrico/

| Cartella | Grafico |
|---|---|
| `01-prezzo-calmierato` | Come funziona il prezzo calmierato dell'idroelettrico |
| `02-regioni` | La produzione idroelettrica per regione |
| `03-tipi-di-centrale` | Come funzionano i quattro tipi di centrale idroelettrica |
| `04-centrali` | Le centrali più potenti e quelle che producono di più |
| `05-tipologie` | Quante sono le centrali idroelettriche e quanta potenza hanno |
| `06-produzione` | La produzione idroelettrica per tipo di centrale, 1996-2025 |
| `07-timeline` | Storia dell'energia idroelettrica in Italia in 12 tappe |
| `08-concentrazione` | Quanto è concentrata la produzione idroelettrica |

## Struttura
- `NN-nome/index.html`: una pagina per grafico
- `assets/`: stile e funzioni Radar, logo, disegni delle centrali, colori delle scene animate (`scena.css`)
- `data/`: i dati in CSV, separatore `;` e decimali con la virgola
- `snippet/`: il codice da incollare nel CMS, un file per grafico
- `snippet-cms.html`: tutti i codici insieme, con lo script una volta sola

## Fonti e dati
- **`regioni-2025.csv`, `produzione-tipologia.csv`**: Terna, Download Center e annuari statistici, produzione lorda. Il pompaggio dal 2000 viene da Eurostat ed è compreso nel serbatoio
- **`tipologie-2025.csv`**: Terna, Impianti di generazione 2025, situazione al 31 dicembre 2025. La potenza è quella efficiente lorda. Il serbatoio è diviso in due righe, con e senza pompaggio
- **`classi-potenza-2025.csv`**: Terna, Impianti di generazione 2025 (tabella 21) e Produzione 2025 (tabella 34), solo fonti rinnovabili, quindi senza i pompaggi
- **`centrali.csv`**: RSE, Atlante Integrato, impianti al 31 dicembre 2024. La produzione è una media di più anni. Per Presenzano si usa il valore della nota di RSE, circa 300 GWh. Gli impianti che RSE indica come «pompaggio» sono riportati come «A serbatoio, con pompaggio», secondo le categorie di Terna
- **`quota-idroelettrico.csv`**: Terna, Dati storici (fino al 2023) e Produzione 2025
- **`timeline.csv`**: Edison, Enel Green Power, Normattiva, Terna, Università di Padova
- **Prezzo calmierato**: testo della commissione Bilancio della Camera sul disegno di legge di bilancio 2027. I prezzi del grafico sono ipotetici. Da ricontrollare dopo l'approvazione definitiva
