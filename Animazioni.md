# Animazioni

Il movimento è parte dell'identità del sito, ma segue regole precise:

- si animano solo **`transform` e `opacity`** (più `clip-path` per la rivelazione del tema), che il browser può comporre sulla GPU senza ricalcolare il layout;
- le animazioni continue sono **CSS**, non `requestAnimationFrame`: restano fluide anche se la pagina è occupata;
- **tutto si ferma fuori schermo** (hero, carosello, footer, gatto), con l'helper `pauseWhenOffscreen` di `scripts/lib/motion.ts`;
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

`lamp-cat.ts` ferma tutto quando la scena è fuori schermo o la scheda è in background, e quando si preme il pulsante pausa (le animazioni CSS con una classe, la coda con `pauseAnimations()`).

> Edge segnala la scena con un avviso di prestazioni (`EdgeSvgDetectionAnimationWarning`): le trasformazioni sugli elementi *dentro* un SVG non vanno sulla GPU, quindi a ogni fotogramma l'SVG si ridisegna. Misurato: circa 2 ms per fotogramma mentre il gatto si muove, quasi zero in pausa. Basta che si muova un pezzo qualsiasi (anche solo la coda) perché venga ridisegnato tutto, quindi non c'è un ritocco che lo riduca; dato che la scena si ferma quando non si vede, è stato lasciato così. Al clic il gatto risponde con un fumetto: *meow!*, *mrrp?*… di notte, *five more minutes…*, *\*yawn\**… di giorno.

## Carosello degli hobby (About)

Il carosello è un **nastro continuo**: le card scorrono da sole, lentamente (circa 7s per card), e dopo l'ultima ricomincia la prima senza salti.

- La lista è ripetuta due volte e il nastro scorre di `-50%` (una copia esatta), con `animation: linear infinite`. La copia è `aria-hidden`, quindi gli screen reader leggono le card una volta sola.
- La distanza tra le card è un margine su ogni card, non il `gap` del flex: così le due copie sono larghe esattamente uguali e il `-50%` cade preciso.
- **Si ferma**: col mouse sopra (solo dove c'è un puntatore preciso), col pulsante pausa e quando è fuori schermo.
- **Col mouse su una card** questa viene in avanti (si solleva di 6px con bordo luminoso e alone, come le card dei progetti) e le altre si attenuano. Gli effetti stanno su immagine e didascalia, non sulla card, che ha già la sua entrata sfalsata.
- **Riduci movimento o niente JavaScript**: niente nastro. Resta una sola copia che si scorre a mano con lo snap; con *riduci movimento* la fila prende anche il focus da tastiera.

## Footer

Il bordo superiore del footer è fatto di onde a strati e di tre stelline sospese sopra di esse.

### Onde

Tre strati della stessa tinta (`--footer-top`) che scorrono a velocità diverse; quello di mezzo va al contrario. La cresta prende movimento dall'incrocio tra gli strati, senza mai deformare l'SVG:

| Strato | Ampiezza | Creste visibili | Opacità | Durata |
| :--- | :--- | :--- | :--- | :--- |
| Dietro | 10 | 3 | 0.45 | 38s |
| Di mezzo | 8 | 2 | 0.7 | 27s, al contrario |
| Davanti | 6 | 2 | 1 (si fonde col footer) | 19s |

- Ogni strato è un `div` largo il 200% con il suo SVG, che scorre da `0` a `-50%` con `translate3d`: metà `div` è un numero intero di periodi, quindi il giro ricomincia senza salti. I path sono generati in `Footer.astro` (`wavePath`) a partire da altezza, ampiezza e creste visibili.
- I due strati dietro "respirano": salgono e scendono di 3px su `translate`, che si somma al `transform` della deriva invece di sostituirlo.
- `overflow-x: clip` sul contenitore taglia gli strati senza allargare la pagina.

> Prima l'onda cambiava forma animando la proprietà CSS `d` del path, che **Safari non supporta**: su iPhone restava ferma. Anche i `<use>` animati *dentro* un unico SVG non vanno bene: Safari li ridisegna a ogni fotogramma invece di comporli sulla GPU. Una versione successiva gonfiava l'onda con `scaleY`, ma con `preserveAspectRatio="none"` la cresta si deformava.

### Stelline

Tre stelline a quattro punte, solo di notte (di giorno spariscono, come le stelle del footer):

- **fluttuano** piano su e giù sopra la cresta più alta;
- **brillano**: si accendono, si allargano e ruotano di qualche grado, ognuna col suo ritmo;
- l'**alone** è un livello separato (`::before`) che anima solo l'opacità.

Con *riduci movimento* stanno ferme e cambiano solo luminosità.

### Pausa fuori schermo

`footer-wave.ts` usa `pauseWhenOffscreen` (`scripts/lib/motion.ts`, margine di 200px): quando il footer non si vede aggiunge `.is-offscreen` e onde e stelline si mettono in pausa. Il footer è quasi sempre fuori vista, quindi su mobile si risparmia batteria.

## Fase lunare

`moon-phase.ts` calcola la **fase reale della luna** di oggi con la formula di Meeus (*Astronomical Algorithms*, cap. 48): l'angolo di fase dalla posizione media di Sole e Luna più le correzioni principali dell'orbita lunare. L'errore tipico è sotto l'1% di illuminazione e di qualche ora sulle fasi principali. Il footer mostra il disegno della fase, il nome (*New moon*, *Waxing crescent*…) e la percentuale illuminata.
