# Design system

Il design ruota attorno al contrasto **notte / giorno**: ogni colore ha due valori, uno per tema. Lo stile visivo è quello di un libro illustrato: forme piatte e morbide, gradienti leggeri, aloni caldi, piccoli dettagli disegnati a mano.

## Token

Tutti i valori passano dalle custom properties in `src/styles/base.css`. I valori notturni stanno in `:root`, quelli diurni in `html[data-theme='light']`. **Nel CSS dei componenti non si scrivono colori a mano**: si usa sempre un token semantico.

### Colori principali

| Token | Notte | Giorno | Uso |
| :--- | :--- | :--- | :--- |
| `--bg` | `#1b1b3a` | `#fbf3e6` | Sfondo della pagina |
| `--bg-raised` | `#2e2a5c` | `#f5e6cd` | Superfici rialzate |
| `--text` | `#fbf6ec` | `#2b2450` | Testo |
| `--text-muted` | 74% | 78% | Testo secondario |
| `--heading` | `#fff` | `#2b2450` | Titoli |
| `--accent` | `#fff3d6` (luna) | `#ffd166` (sole) | Accento, astri, bottoni |
| `--accent-text` | `#fff3d6` | `#a8481a` | Link e testo d'accento (contrasto leggibile) |
| `--glow` | luce lunare 25% | luce solare 35% | Aloni |
| `--pink`, `--teal` | `#f2a6b0`, `#7cc2b5` | `#b8405f`, `#2a7a64` | Colori secondari |

### Gruppi di token per zona

- **Cielo della hero**: `--sky-top`, `--sky-mid`, `--sky-low`, `--sky-horizon`, `--sky-halo`, `--star-opacity` (0 di giorno).
- **Colline e nuvole**: `--hill-1…3`, `--cloud-1…3`, `--cloud-opacity`.
- **Testo della hero**: `--hero-heading`, `--hero-text`, `--hero-word`, `--hero-veil`.
- **Card**: `--card-top`, `--card-bottom`, `--card-scrim`.
- **Footer**: `--footer-top`, `--footer-bottom`, `--footer-text`, `--footer-muted`, `--footer-heading`. Di notte il footer è viola notte, di giorno blu mare.

### Tipografia

| Token | Font | Uso |
| :--- | :--- | :--- |
| `--font-display` | Klee One 600 | Titoli: tratto calligrafico, "scritto a mano" |
| `--font-body` | Zen Maru Gothic 300–700 | Testo: arrotondato e morbido |
| `--font-mono` | Space Mono 400/700 | Etichette, menu, bottoni, metadati |

I font sono self-hosted in `src/assets/fonts/` (`woff2`); Klee One e Zen Maru Gothic 300 sono precaricati in `BaseLayout`.

### Spazi, forme, movimento

- Spazi: `--gutter` (margine laterale fluido), `--space-xs` → `--space-2xl`.
- Raggi: `--radius-md` (18px), `--radius-full`.
- Curve: `--ease-out` (`cubic-bezier(0.22, 1, 0.36, 1)`), `--ease-swing` (con un leggero rimbalzo).
- `--theme-duration` (0.6s): durata dei cambi di colore legati al tema.
- `--motion`: 1, oppure 0 con *riduci movimento* (le entrate restano dissolvenze senza spostamento).

## Illustrazioni

Tutte le illustrazioni sono disegnate per il sito e condividono:

- la palette: blu notte `#2e2a5e → #1b1838`, pesca `#ffd9a8`, arancio `#f2a25a`, rosa `#eeb3c0`, menta `#9fd6c4`, azzurro `#a9d5ee`, lavanda `#c8bfe0`;
- un alone caldo al centro, un'ombra ellittica morbida sotto e qualche puntino rosa sparso;
- un solo oggetto protagonista, con un po' di profondità.

Il marchio è uno **yin-yang di luna e sole**: una falce di luna tra le stelle da un lato, un piccolo sole dall'altro. Compare nel logo, nella favicon e sulla base della sfera di vetro del Portfolio.
