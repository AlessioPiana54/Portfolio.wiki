# Animazioni

Il movimento è parte dell'identità del sito, ma segue regole precise:

- si animano solo **`transform` e `opacity`** (più `clip-path` per la rivelazione del tema), che il browser può comporre sulla GPU senza ricalcolare il layout;
- le animazioni continue sono **CSS**, non `requestAnimationFrame`: restano fluide anche se la pagina è occupata;
- **tutto si ferma fuori schermo** (hero, footer, gatto);
- con **riduci movimento** (`prefers-reduced-motion: reduce`) le animazioni continue si fermano e le entrate diventano semplici dissolvenze.

## Hero

| Elemento | Movimento | Dove |
| :--- | :--- | :--- |
| Colline, nuvole, orbita | Parallax con lo scroll: ognuno dichiara la sua velocità con `data-parallax` o `data-parallax-x` | `parallax.ts` |
| Orbita | Si attenua fino al 50% mentre la hero esce dallo schermo | `parallax.ts` |
| Nuvole | Deriva orizzontale lenta (26–32s, avanti e indietro) | `home.css` |
| Raggi del sole | Rotazione continua (80s) | `home.css` |
| Luna / sole | Tramonto e alba al cambio di tema | vedi [Tema giorno e notte](Tema-Giorno-e-Notte#luna-e-sole-nella-hero) |
| Testo | Entrata una sola volta (`rise`), sfalsata di 0.12s e 0.22s | `home.css` |

`parallax.ts` legge l'altezza della hero solo al resize (non a ogni scroll), raggruppa gli aggiornamenti in un `requestAnimationFrame` e non fa nulla quando la hero è fuori vista. Un `IntersectionObserver` aggiunge `.is-offscreen` alla hero, che mette in pausa nuvole, raggi e indicatore di scroll.

## Segni a mano e entrate

`in-view.ts` aggiunge `.is-in` agli elementi con `[data-inview]` la prima volta che entrano nello schermo. Lo usano i `Doodle` (la sottolineatura o l'evidenziatore che si "disegna") e l'entrata sfalsata del carosello.

## Gatto e lampione (About)

`LampCat.astro` è generato da uno script: i keyframe della falena, della testa, della farfalla e le pose della coda sono calcolati, non scritti a mano. Le animazioni sono CSS su `transform`/`opacity`; la forma della coda è interpolata con un `<animate>` SVG.

`lamp-cat.ts` ferma tutto quando la scena è fuori schermo o la scheda è in background, e quando si preme il pulsante pausa (le animazioni CSS con una classe, la coda con `pauseAnimations()`). Al clic il gatto risponde con un fumetto: *meow!*, *mrrp?*… di notte, *five more minutes…*, *\*yawn\**… di giorno.

## Footer

Il bordo superiore del footer è composto da tre livelli.

### Onde

Tre onde uguali, sfalsate in altezza, che scorrono orizzontalmente a velocità diverse:

| Onda | Colore | Opacità | Durata |
| :--- | :--- | :--- | :--- |
| Lontana | `--footer-heading` (tinta d'accento) | 0.3 | 9s |
| Di mezzo | `--footer-top` | 0.6 | 13s |
| Davanti | `--footer-top` (si fonde col footer) | 1 | 20s |

Ogni onda è un `div` che contiene il suo SVG e si sposta con `translateX`. La forma si ripete ogni 176 unità: il `div` ne contiene due periodi e ne scorre 175, quindi il salto a fine ciclo non si vede. La curva è `cubic-bezier(0.55, 0.5, 0.45, 0.5)`, che dà l'effetto del mare che respira.

> Prima l'onda cambiava forma animando la proprietà CSS `d` del path, che **Safari non supporta**: su iPhone restava ferma. Anche i `<use>` animati *dentro* un unico SVG non vanno bene: Safari li ridisegna a ogni fotogramma invece di comporli sulla GPU.

### Bolle

18 bolle dello stesso colore del footer salgono dal mare e si staccano dall'acqua come gocce. L'effetto viene dal filtro SVG **"goo"** (`#footerGoo`), applicato insieme all'onda davanti e alle bolle: una sfocatura (`stdDeviation 6`) seguita da una soglia sulla trasparenza (`feColorMatrix … 0 0 0 19 -9`). Le forme vicine si fondono e i bordi tornano netti.

- Il contenitore sale con `ease-in` (accelera come una bolla vera); il cerchio dentro tiene la sua misura fino al 75% e poi "scoppia" rimpicciolendo.
- Posizioni, misure, distanze e tempi sono pseudo-casuali ma **fissi** (generatore con seme in `Footer.astro`): ogni build produce le stesse bolle.
- Il livello del filtro sborda ai lati, sopra e sotto, così la sfocatura non mangia i bordi; la parte sotto finisce coperta dal footer. `overflow-x: clip` sul contenitore evita che la pagina diventi più larga dello schermo.
- Con *riduci movimento* le bolle sono nascoste.

### Astri sospesi

Sei piccoli astri galleggiano sopra l'onda, ognuno con tempi propri:

- **deriva a otto**: su e giù e un po' di lato;
- **alone che respira**: un livello separato (`::before`) che anima solo opacità e scala, più economico di un `box-shadow` animato;
- **riflesso sull'acqua**: si accende e si allarga quando l'astro scende, si attenua quando risale.

### Pausa fuori schermo

`footer-wave.ts` osserva il footer con un `IntersectionObserver` (margine di 200px) e aggiunge `.is-offscreen` quando non è visibile: onde, bolle, filtro e astri si mettono in pausa. Il footer è quasi sempre fuori vista, quindi su mobile si risparmia batteria.

## Fase lunare

`moon-phase.ts` calcola la **fase reale della luna** di oggi con la formula di Meeus (*Astronomical Algorithms*, cap. 48): l'angolo di fase dalla posizione media di Sole e Luna più le correzioni principali dell'orbita lunare. L'errore tipico è sotto l'1% di illuminazione e di qualche ora sulle fasi principali. Il footer mostra il disegno della fase, il nome (*New moon*, *Waxing crescent*…) e la percentuale illuminata.
