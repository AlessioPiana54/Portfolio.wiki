# Scelte di progetto e note

## Da HTML statico ad Astro

Il sito è nato in HTML, CSS e JavaScript semplici, con header e footer caricati come *partials* via JavaScript. È stato migrato ad **Astro** per:

- avere i progetti come **Markdown con uno schema tipizzato**: aggiungere un progetto non richiede di toccare l'HTML, e un errore nei dati blocca la build invece di finire online;
- **ottimizzare le immagini** in build (WebP, più misure);
- comporre le pagine con componenti senza mandare JavaScript al browser;
- eliminare il caricamento dei partials a runtime, che ritardava header e footer e obbligava ad aspettarli prima di avviare le animazioni.

## Nessun framework client

Le interazioni sono poche e piccole (tema, parallax, carosello, gatto, fase lunare): ognuna è un modulo TypeScript di poche decine di righe. Un framework client aggiungerebbe peso senza benefici.

## Tema scelto dall'ora del giorno

Al primo accesso il tema segue l'ora locale (sole dalle 7 alle 19). È coerente con l'idea del sito e viene sovrascritto non appena il visitatore sceglie.

## Rivelazione circolare animata in CSS

Il cerchio del cambio tema è un'animazione CSS sul pseudo-elemento della View Transition, non un'animazione JavaScript avviata dopo `transition.ready`: su Safari quest'ultima mostrava un fotogramma col nuovo tema intero prima del cerchio.

## La View Transition dura più del cerchio

Su iPhone Safari ricrea le animazioni ancora in corso quando una View Transition finisce: alba e tramonto ripartivano da capo e sembravano fatti due volte. La transizione ora dura 1.35s (il cerchio resta di 700ms), così termina quando gli astri sono fermi. Dettagli in [Tema giorno e notte](Tema-Giorno-e-Notte#il-bug-di-safari-su-iphone).

## Distanza di tramonto legata allo schermo

Il tramonto era il 260% della dimensione dell'astro: su desktop bastava a nasconderlo dietro le colline, su mobile (astro più piccolo) lo lasciava a metà schermo, sbiadito sopra il testo. Ora è `max(85svh, 560px)`.

## Titolo della hero a righe separate

Il titolo usa uno `<span>` a blocco per riga invece di `<br>`. I traduttori automatici del browser eliminavano i `<br>` e traducevano diversamente le due varianti (*Moon* / *Sun*): durante la rivelazione circolare si leggevano metà di un tema e metà dell'altro. Con righe a blocco i due temi vanno a capo allo stesso modo.

## Footer: da bordo "gooey" a onde

1. Il primo footer aveva un bordo organico con un filtro "goo".
2. È stato sostituito da un'onda che cambiava forma animando `d`: **su Safari restava ferma**, perché Safari non anima quella proprietà.
3. L'onda è diventata tre onde che scorrono con `transform`, e poi tre `div` composti sulla GPU invece di `<use>` dentro un unico SVG, che Safari ridisegnava a ogni fotogramma.
4. Sono state provate di nuovo delle bolle "goo" che salivano dall'onda (ispirate a [questa pen](https://codepen.io/z-/pen/zYxdRQy)), ma sono state tolte: il bordo resta più pulito con le sole onde e gli astri, e senza il filtro, da ricalcolare a ogni fotogramma, il footer è più leggero.
5. L'onda unica che si "gonfiava" con `scaleY` deformava la cresta: è diventata tre strati in parallasse che non si deformano mai. I sei astri sfumati con riflesso, che non si capiva cosa fossero, sono diventati tre stelline a quattro punte che brillano, solo di notte.

## Carosello a nastro continuo

Il carosello degli hobby con frecce e scroll-snap finiva all'ultima card. Ora è un nastro che scorre da solo e ricomincia senza salti, tutto in CSS. Le frecce sono state tolte: si ferma col mouse sopra o col pulsante pausa, e la pausa al passaggio del mouse mette in risalto la card puntata (altrimenti fermarsi non serviva a niente).

## Menu non tradotto

Con la traduzione automatica del browser su mobile, le voci del menu in italiano ("Pagina iniziale", "Informazioni su") andavano a capo e scomponevano la barra. Il menu ha `translate="no"`: *Home*, *Projects* e *About* si capiscono comunque, e il resto della pagina si traduce. Per sicurezza le voci hanno anche `white-space: nowrap`.

## Un dato, una fonte

Il refactoring di novembre 2026 ha tolto le duplicazioni: lettura e ordinamento dei progetti (`data/projects.ts`), link ai progetti (`projectUrl`), valori del tema (`data/theme.ts`), pausa fuori schermo e pulsanti pausa (`scripts/lib/motion.ts`), lo stile dell'astro luminoso (`.orb`). `components.css` è diviso in un file per componente, importati nello stesso ordine per non cambiare la cascata. Ogni passo è stato verificato confrontando pixel per pixel gli screenshot di tutte le pagine prima e dopo.

## Illustrazioni come oggetti-metafora

Le copertine dei progetti funzionano quando raccontano il progetto con **un solo oggetto**: la ciotola di SOUP, il plastico del Tactical RPG, la clessidra di HackHub, la sfera di vetro del Portfolio. Le prime versioni di HackHub (un podio con delle sagome) e del Portfolio (la finestra di un browser) erano letterali e generiche e sono state ridisegnate.

## Social senza link morti

I social con `href` vuoto in `site.ts` non vengono mostrati: si possono preparare le voci e attivarle solo quando il profilo esiste.

## Cose da ricordare

- Cambiando la favicon, incrementa `?v=` in `BaseLayout.astro`.
- Aggiornando la privacy, aggiorna la data *Last updated*.
- Le parti importanti di una copertina devono stare nella fascia centrale (x ≈ 600–1000 su 1600), perché le card la ritagliano.
- Le verifiche delle animazioni vanno fatte anche su un iPhone vero.
