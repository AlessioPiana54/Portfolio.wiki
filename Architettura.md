# Architettura

## Vista d'insieme

```mermaid
graph LR
    MD[src/content/projects/*.md] -->|Content Collection + schema Zod| A[Astro build]
    D[src/data/*.ts] --> A
    P[src/pages + layouts + components] --> A
    IMG[src/assets/img] -->|astro:assets → WebP| A
    A -->|HTML + CSS + JS statici| DIST[dist/]
    DIST -->|GitHub Actions| GP[GitHub Pages<br/>/Portfolio/]
```

Il sito è **completamente statico**: Astro genera HTML a build time e nel browser arriva solo il JavaScript dei piccoli moduli in `src/scripts/`, importati dai componenti che ne hanno bisogno. Non c'è un framework client (React, Vue…) né un backend.

## Livelli

| Livello | Dove | Responsabilità |
| :--- | :--- | :--- |
| **Contenuti e dati** | `src/content/`, `src/data/` | Testi dei progetti, dati del sito, hobby, valori del tema. `data/projects.ts` è l'unico punto che legge la collection dei progetti |
| **Layout** | `src/layouts/BaseLayout.astro` | `<head>` (titolo, meta SEO e Open Graph, canonical, favicon, preload dei font), bootstrap del tema, header e footer |
| **Pagine** | `src/pages/` | Una rotta per file; `projects/[slug].astro` genera una pagina per progetto con `getStaticPaths` |
| **Componenti** | `src/components/` | Pezzi riutilizzabili (vedi sotto) |
| **Stili** | `src/styles/` | `base.css` (token, reset, tipografia, transizioni), `components.css` (indice degli stili condivisi in `styles/components/`, un file per componente), CSS per pagina (`home.css`, `projects.css`, `about.css`) |
| **Script** | `src/scripts/` | Moduli TypeScript per le interazioni, uno per comportamento; aiuti condivisi in `scripts/lib/` |
| **Utility** | `src/utils/url.ts` | URL interni che rispettano il base path (`url()`, `projectUrl()`) |

## Componenti

| Componente | Ruolo |
| :--- | :--- |
| `Header.astro` | Logo yin-yang, menu con puntino sotto la voce attiva, pulsante del tema. `translate="no"`: i traduttori automatici lasciano il menu in inglese |
| `ThemeToggle.astro` | Interruttore luna/sole |
| `Footer.astro` | Onde e stelline, invito ad About, colonne di link, fase lunare |
| `ProjectCard.astro` | Card con copertina ottimizzata (`getCoverUrl` → WebP 1200px) passata al CSS come `--cover` |
| `Doodle.astro` | Sottolineatura o evidenziatore "a mano" attorno a una parola |
| `LampCat.astro` | Scena del gatto e del lampione in About |
| `Arrow.astro` | Freccia SVG dei bottoni |

## Script

| Modulo | Cosa fa |
| :--- | :--- |
| `theme.ts` | Cambio tema con rivelazione circolare (View Transitions API) |
| `nav.ts` | Sfondo della barra di navigazione quando la pagina scorre |
| `parallax.ts` | Parallax della hero e pausa delle animazioni quando la hero è fuori schermo |
| `in-view.ts` | Aggiunge `.is-in` agli elementi `[data-inview]` la prima volta che entrano nello schermo |
| `carousel.ts` | Pulsante pausa e pausa fuori schermo del nastro degli hobby; focus da tastiera con *riduci movimento* |
| `lamp-cat.ts` | Pausa della scena del gatto e fumetto al clic |
| `moon-phase.ts` | Calcolo e disegno della fase lunare reale |
| `footer-wave.ts` | Pausa delle animazioni del footer quando è fuori schermo |
| `lib/motion.ts` | Aiuti condivisi: `prefersReducedMotion()`, `onVisibilityChange()`, `pauseWhenOffscreen()`, `bindPauseToggle()` |

## Dati condivisi

Ogni dato ha una sola fonte, e le pagine la usano senza sapere come è fatta:

| Modulo | Cosa offre |
| :--- | :--- |
| `data/projects.ts` | `getProjects()` (ordinati per `order`), `getFeaturedProjects()` (i primi tre in evidenza), `getCoverUrl()` (copertina WebP per le card) |
| `data/theme.ts` | Colori della barra del browser per tema, chiave del `localStorage`, ore del giorno. Li usano sia lo script inline del `<head>` (con `define:vars`) sia `theme.ts`. I colori devono restare uguali a `--bg` in `base.css` |
| `data/site.ts` | Nome, email, CV, social, voci del menu |
| `data/hobbies.ts` | Illustrazioni del carosello in About |

## Base path e URL interni

Il sito è un *project site* di GitHub Pages, quindi vive sotto `/Portfolio/` (`astro.config.mjs`: `site` + `base: '/Portfolio'`, `trailingSlash: 'always'`).

**Tutti i link interni vanno costruiti con `url()`** da `src/utils/url.ts`:

```ts
url('projects/')  // → '/Portfolio/projects/'
url('')           // → '/Portfolio/'
projectUrl('soup') // → '/Portfolio/projects/soup/'
```

`isActive(current, path)` decide quale voce del menu è attiva (Home solo sulla home esatta). Se un giorno si collega un dominio personalizzato basta impostare `site` al dominio e `base` a `'/'`: grazie a `url()` nessun link va modificato.

## Immagini

- Le immagini in `src/assets/` passano per `astro:assets`: in build vengono ridimensionate e convertite in **WebP**, con nomi che contengono un hash (cache lunga senza rischi).
- Le copertine delle card sono generate a 1200px con `getCoverUrl` e passate al CSS come custom property (`--cover`, `--cover-size`, `--cover-position`): è l'unico uso ammesso degli stili inline (vedi [Convenzioni](Convenzioni)). Allo stesso modo il cielo della card *More on the way* passa come `--soon-sky` (da 346 KB in PNG a 18 KB in WebP).
- Nella pagina di dettaglio la copertina usa `<Image>`; la `gallery` genera `srcset` a 480 e 960px.
- I file in `public/` (favicon, `og-cover.png`, `robots.txt`) sono copiati così come sono.
