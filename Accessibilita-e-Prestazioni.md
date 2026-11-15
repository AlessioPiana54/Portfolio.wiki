# Accessibilità e prestazioni

## Accessibilità

- **HTML semantico**: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`; ogni sezione ha un titolo collegato con `aria-labelledby`.
- **Immagini**: `alt` su ogni immagine; le copertine hanno un `coverAlt` descrittivo. Le illustrazioni decorative (onde, astri, cielo) sono `aria-hidden="true"`.
- **Gatto e lampione**: la scena è descritta per gli screen reader da un testo nascosto collegato con `aria-describedby` (non un `<title>` SVG, che il browser mostrerebbe come tooltip). Il gatto è un vero `<button>` (*Pet the cat*).
- **Carosello**: il nastro che scorre da solo ha un pulsante pausa (WCAG 2.2.2) e si ferma col mouse sopra. Senza JavaScript o con *riduci movimento* non scorre da solo: si scorre a mano e, con *riduci movimento*, la fila prende il focus e si muove con le frecce. La copia del nastro è `aria-hidden`.
- **Pulsanti pausa** (carosello e gatto): etichetta fissa *Pause…* e `aria-pressed` (premuto = in pausa). Cambiare anche l'etichetta in *Play…* farebbe annunciare "Play, premuto", che si contraddice.
- **Pulsante del tema**: `aria-pressed` indica se è attivo il giorno.
- **Focus visibile** su tutti gli elementi interattivi.
- **Bersagli di tocco** di almeno 24×24px (WCAG 2.5.8), compreso l'indicatore *Scroll* della home.
- **Titoli in ordine**: le colonne del footer sono `h2`, così nessuna pagina salta da `h1` a `h3`.
- **Traduzione automatica**: menu, nome, email e nomi dei progetti hanno `translate="no"`. Le voci del menu tradotte in italiano andavano a capo e scomponevano la barra su mobile.
- **Contrasto**: i token separano il colore d'accento decorativo (`--accent`) da quello per il testo (`--accent-text`), più scuro di giorno per restare leggibile sul crema.
- **Riduci movimento**: niente parallax, niente animazioni continue, nessun cambio tema animato; le entrate restano dissolvenze. Il gatto resta nella posa di riposo.

## Prestazioni

| Tecnica | Dettaglio |
| :--- | :--- |
| Sito statico | Nessun framework client: in pagina arrivano solo i piccoli moduli TypeScript usati |
| Immagini | WebP generate in build con `astro:assets`; `srcset` e `sizes` dove servono |
| Font | Self-hosted in `woff2`; i due usati sopra la piega sono precaricati |
| CSS | I fogli piccoli sono inlineati (`build.inlineStylesheets: 'auto'`): meno richieste al primo caricamento |
| Animazioni | Solo `transform`/`opacity`, in CSS; nessuna proprietà di layout animata |
| Scroll | `parallax.ts` usa listener passivi, un solo `requestAnimationFrame` per fotogramma e nessuna lettura di layout durante lo scroll |
| Fuori schermo | Hero, carosello, footer e gatto mettono in pausa le loro animazioni quando non si vedono |
| Ombre | Gli aloni animati sono livelli separati (opacità e scala) invece di `box-shadow` ridisegnati |

## Verifiche (novembre 2026)

- **Lighthouse mobile**: accessibilità, buone pratiche e SEO 100 su tutte le pagine; prestazioni 99 (home, About, dettaglio) e 94 (Projects). In Projects il tempo dell'LCP è quasi tutto attesa dell'animazione d'entrata delle card (l'immagine arriva in pochi ms): è una scelta voluta.
- **axe-core** (WCAG 2.2 AA), in entrambi i temi a 1440 e 390px: nessun problema. Resta solo un falso positivo sul gatto (*label-content-name-mismatch*): il "testo visibile" sono le *z* decorative del gatto che dorme, non un'etichetta.

> Le verifiche visive e di fluidità vanno fatte anche su un **iPhone vero**: alcuni problemi (il tramonto ripetuto, l'onda ferma) non si riproducevano né su Chrome né su WebKit per desktop.
