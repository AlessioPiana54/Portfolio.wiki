# Panoramica e pagine

Il sito è in inglese ed è composto da sei rotte, tutte generate staticamente. Header e footer sono comuni a ogni pagina (`BaseLayout`).

| Rotta | File | Contenuto |
| :--- | :--- | :--- |
| `/` | `src/pages/index.astro` | Scena hero notte/giorno, presentazione breve, progetti in evidenza |
| `/projects/` | `src/pages/projects/index.astro` | Griglia di tutti i progetti + card "More on the way" |
| `/projects/<slug>/` | `src/pages/projects/[slug].astro` | Pagina di dettaglio di un progetto |
| `/about/` | `src/pages/about.astro` | Biografia, gatto e lampione, contatti, carosello degli hobby |
| `/privacy/` | `src/pages/privacy.astro` | Informativa privacy (GDPR) |
| `/404` | `src/pages/404.astro` | "This page has set." — pagina non trovata |

## Home

- **Hero**: cielo a gradiente, stelle, luna e sole sulla stessa "orbita", tre nuvole e tre colline. Ogni livello si muove a velocità diverse con lo scroll (parallax). Il titolo *Every story needs its light* termina con *–Moon–* o *–Sun–* a seconda del tema.
- **Intro**: "Hi, I'm Alessio." con un breve testo.
- **Selected projects**: i progetti con `featured: true`, ordinati per `order`.

## Projects

Tutte le card dei progetti, ordinate per `order`, più una card larga **More on the way** con un cielo notturno illustrato (`coming-soon-sky.png`, servito in WebP). Ogni card mostra copertina, titolo, categoria e anno.

La pagina di dettaglio mostra titolo, categoria e anno, `summary`, una tabella con **Role**, **Stack** (etichette) e **Links**, la copertina grande, il testo Markdown, l'eventuale `gallery` e i collegamenti al progetto precedente e successivo (in modo circolare: dopo l'ultimo viene il primo).

## About

- Titolo e biografia, con parole "segnate a mano" dal componente `Doodle` (sottolineatura o evidenziatore che si disegna quando entra nello schermo).
- **LampCat**: un gatto accanto a un lampione. Di notte il lampione è acceso e il gatto caccia una falena senza mai prenderla; di giorno il lampione è spento e il gatto dorme mentre una farfalla gli si posa sull'orecchio. Cliccandolo risponde con un fumetto; un pulsante mette in pausa la scena.
- **Say hello**: contatti (email, GitHub e LinkedIn).
- **Hobbies & side projects**: nastro continuo che scorre da solo, con pulsante pausa; col mouse su una card si ferma e la card viene in avanti (vedi [Animazioni](Animazioni#carosello-degli-hobby-about)). Se `src/data/hobbies.ts` è vuoto mostra sei riquadri illustrati con le fasi lunari.

Il footer in About non mostra l'invito "Go to About" (`showFooterCta={false}`).

## Footer

- Bordo superiore animato: tre onde a strati e, di notte, tre stelline (vedi [Animazioni](Animazioni#footer)).
- Invito verso About, colonne **Navigate**, **Projects** (generata dalla collection), **Elsewhere** (GitHub, LinkedIn), **Contact**.
- **Fase lunare reale** di stasera, calcolata nel browser (vedi [Animazioni](Animazioni#fase-lunare)).
- Copyright e link alla privacy.
