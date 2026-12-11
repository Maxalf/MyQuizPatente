# Quiz Patente B — flash card

PWA per smartphone per allenarsi ai quiz ministeriali della patente B: ogni domanda è una carta,
**swipe a destra = VERO**, **swipe a sinistra = FALSO**, swipe in alto = salta (free flow).

## Funzioni
- **Simulazione esame**: 30 domande (distribuite su tutti i 25 capitoli), 20 minuti, max 3 errori — tutto configurabile; timer disattivabile.
  Come all'esame vero, la correzione arriva solo alla consegna e dalla griglia ▦ puoi rivedere e cambiare le risposte.
- **Free flow**: domande a oltranza con correzione immediata, contatore visibile/nascosto, resoconto 📋 in qualsiasi momento.
- **Per argomento** e **Ripasso errori**, con ripetizione spaziata (Leitner): gli errori tornano dopo pochi minuti, le domande consolidate dopo giorni.
- **📖 Dove studiarla**: link agli articoli del Codice della strada (D.Lgs. 285/1992) e del Regolamento (DPR 495/1992) su Normattiva, per capitolo e, dove possibile, per sottoargomento.
- **🔖 Segnalibri**: cartella dedicata, studiabile come mazzo.
- **Statistiche**: risposte, % corrette, sessioni con data ed esito, attività negli ultimi 30 giorni, copertura del database,
  andamento per capitolo, sottoargomenti e domande sbagliate più spesso, tempo medio, probabilità stimata di superare l'esame.
- Offline dopo il primo avvio, tema chiaro/scuro, vibrazione, frecce da tastiera su PC.

## Dati
Domande e immagini vengono lette dalla repository [Ed0ardo/QuizPatenteB](https://github.com/Ed0ardo/QuizPatenteB)
(licenza MIT, 7139 domande, aggiornata al 2023) tramite jsDelivr, a un commit fissato (`DATA_REF` in `index.html`).
Per aggiornare il dataset basta cambiare `DATA_REF`, oppure indicare un'altra sorgente dalle Impostazioni.
Le statistiche sono legate a un hash del testo della domanda, quindi sopravvivono agli aggiornamenti.

I progressi restano nel browser del dispositivo (localStorage).

## Pubblicazione su GitHub Pages
1. Crea una repository e carica il contenuto di questa cartella.
2. Settings → Pages → Deploy from branch → `main` / root.
3. Apri l'indirizzo dal telefono e scegli "Aggiungi a schermata Home".

In locale: `python3 -m http.server` nella cartella e apri `http://localhost:8000`.
