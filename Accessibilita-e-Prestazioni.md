# Accessibilità e prestazioni

## Accessibilità

- **HTML semantico**: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`; ogni sezione ha un titolo collegato con `aria-labelledby`.
- **Immagini**: `alt` su ogni immagine; le copertine hanno un `coverAlt` descrittivo. Le illustrazioni decorative (onde, astri, cielo) sono `aria-hidden="true"`.
- **Gatto e lampione**: la scena è descritta per gli screen reader da un testo nascosto collegato con `aria-describedby` (non un `<title>` SVG, che il browser mostrerebbe come tooltip). Il gatto è un vero `<button>` (*Pet the cat*).
- **Carosello**: pulsanti *Previous*/*Next* con `aria-label`, traccia focalizzabile (`tabindex="0"`) e navigabile con le frecce; i pulsanti si disattivano all'inizio e alla fine.
- **Pulsante del tema**: `aria-pressed` indica se è attivo il giorno.
- **Focus visibile** su tutti gli elementi interattivi.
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
| Fuori schermo | Hero, footer e gatto mettono in pausa le loro animazioni quando non si vedono |
| Ombre | Gli aloni animati sono livelli separati (opacità e scala) invece di `box-shadow` ridisegnati |

> Le verifiche visive e di fluidità vanno fatte anche su un **iPhone vero**: alcuni problemi (il tramonto ripetuto, l'onda ferma) non si riproducevano né su Chrome né su WebKit per desktop.
