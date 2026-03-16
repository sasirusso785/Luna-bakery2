# Luna Bakery – Sito vetrina

Sito vetrina statico per **Luna Bakery**, pasticceria moderna artigianale a Napoli, specializzata in:

- torte personalizzate
- dessert per eventi
- colazioni artigianali
- monoporzioni
- catering dolce per compleanni, battesimi e piccoli eventi

## Struttura del progetto

- `index.html` – pagina principale con tutte le sezioni:
  - Home / Hero
  - Chi siamo
  - Servizi (panoramica e dettaglio)
  - Galleria
  - Come ordinare
  - Contatti (dati + form dimostrativo)
- `styles.css` – stile elegante, moderno e responsive (mobile friendly)
- `README.md` – questo file di descrizione

Per ora il sito è **statico** (HTML + CSS) e non richiede nessuna dipendenza o backend. In un secondo momento potremo:

- collegare il form di contatto a una casella email o a un servizio esterno
- aggiungere un pulsante WhatsApp reale
- creare più pagine (es. galleria completa, blog con novità, listino, ecc.)

## Come visualizzare il sito

1. Apri la cartella del progetto `Luna Bakery`.
2. Fai doppio clic su `index.html` per aprirlo nel browser.

Oppure, da un piccolo server locale (consigliato per lo sviluppo):

```bash
cd "Luna Bakery"
python -m http.server 8000
```

e apri `http://localhost:8000` nel browser.

