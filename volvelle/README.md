# Kit per costruire una volvelle di analisi visiva

## Contenuto
- `index.html`: interfaccia HTML/JavaScript pronta da personalizzare.
- `data.json`: dataset di esempio derivato dall'archivio visivo condiviso.
- `images/`: immagini del dataset di esempio.

## Avvio
Caricare l'intera cartella su GitHub Pages. `index.html`, `data.json` e `images/` devono restare nella stessa struttura. Per testare localmente, avviare un server locale (ad esempio l'estensione Live Server di Visual Studio Code); l'apertura diretta con doppio clic può impedire al browser di leggere `data.json`.

## Campi del dataset
Ogni elemento di `data.json` deve contenere:
- `x`, `y`, `z`: coordinate t-SNE numeriche;
- `image`: percorso relativo dell'immagine;
- `id`: identificativo univoco;
- `human_label`: classificazione formulata dalla persona;
- `machine_label`: descrizione/etichetta prodotta dal sistema computazionale;
- `context`: variabile di contesto scelta dal gruppo (es. luogo, periodo, materiale, provenienza).

Altri campi facoltativi: `title`, `subject`, `category`, `author`, `source`, `notes`.

`machine_label` vuoto non equivale a una classificazione: la modalità “Lacuna” consente di individuare le immagini ancora da annotare.
