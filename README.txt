LEGGI & GIOCA — prototipo iniziale

COSA FA
- Biblioteca locale con importazione PDF ed EPUB.
- Lettura PDF con navigazione pagina per pagina.
- Lettura EPUB con navigazione a pagine/segmenti.
- Conteggio di una pagina/segmento dopo 15 secondi.
- Obiettivo giornaliero e premio registrato.
- Area genitore con PIN iniziale 1234.
- Dati e libri salvati sul dispositivo tramite IndexedDB/localStorage.

LIMITI IMPORTANTI
1. Questo è un prototipo PWA, non un'app Android nativa.
2. Non blocca le altre applicazioni Android e non può sbloccare i giochi.
3. Il premio è un promemoria/registro; il genitore deve gestire manualmente il tempo di gioco.
4. Per il primo caricamento e per i lettori PDF/EPUB serve Internet: le librerie PDF.js ed EPUB.js sono caricate da CDN. L'app shell può essere memorizzata, ma le librerie esterne e la lettura offline completa non sono garantite.
5. Il conteggio è indicativo: il tempo di 15 secondi non prova che il bambino abbia letto o compreso la pagina. Le pagine EPUB sono segmenti di impaginazione, non pagine editoriali uniformi.
6. Il PIN iniziale 1234 va cambiato. Non è una protezione forte: è un blocco delle impostazioni dell'app, non un sistema di sicurezza Android.

COME PUBBLICARLA GRATIS
La PWA deve essere servita da un indirizzo HTTPS per poter essere installata come app. Puoi usare GitHub Pages gratuitamente:
- Crea un account GitHub (se non ne hai uno).
- Crea un repository pubblico chiamato leggi-e-gioca.
- Carica tutti i file e le cartelle di questo pacchetto nella radice del repository.
- In Settings > Pages, seleziona Deploy from a branch, branch main, folder /(root), salva.
- Attendi la pubblicazione. Apri l'indirizzo HTTPS di GitHub Pages sul tablet Samsung con Chrome.
- Menu Chrome (⋮) > Aggiungi a schermata Home / Installa app.

Prima di usarla con un bambino, prova importazione, apertura e avanzamento di PDF ed EPUB. Il progetto è una prima versione dimostrativa e va collaudato sul dispositivo.
