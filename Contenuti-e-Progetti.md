# Contenuti e progetti

I contenuti modificabili senza toccare i componenti sono di tre tipi: i **progetti** (Markdown), i **dati del sito** (`src/data/site.ts`) e gli **hobby** (`src/data/hobbies.ts`).

## Collection `projects`

Ogni progetto è un file in `src/content/projects/`. **Il nome del file diventa l'URL**: `soup.md` → `/projects/soup/`. Lo schema è definito in `src/content.config.ts` e viene validato a build time: un campo mancante o sbagliato blocca la build con un errore chiaro.

| Campo | Tipo | Default | Uso |
| :--- | :--- | :--- | :--- |
| `title` | string | — | Titolo del progetto |
| `category` | string | — | Categoria mostrata sotto il titolo (es. *Full stack*) |
| `year` | intero | — | Anno |
| `summary` | string | — | Frase introduttiva nella pagina di dettaglio |
| `order` | intero | — | Posizione nelle liste (1 = primo) |
| `cover` | immagine | — | Copertina, in `src/assets/img/` |
| `coverAlt` | string | — | Testo alternativo della copertina |
| `coverSize` | string | `cover` | `background-size` della copertina nella card |
| `coverPosition` | string | `center` | `background-position` della copertina nella card |
| `featured` | boolean | `false` | Mostra il progetto nella home |
| `role` | string | — | Il mio ruolo (utile per lavori di gruppo o fork) |
| `stack` | string[] | `[]` | Tecnologie, mostrate come etichette |
| `links` | `{ label, href }[]` | `[]` | Link esterni (repository, demo, documentazione). `href` deve essere un URL valido |
| `gallery` | `{ src, alt }[]` | `[]` | Immagini aggiuntive nella pagina di dettaglio |

### Progetti attuali

| File | Titolo | Categoria | In home |
| :--- | :--- | :--- | :--- |
| `soup.md` | SOUP | Web app | sì |
| `rpg-strategy.md` | Tactical RPG | Game | sì |
| `hackhub.md` | HackHub | Full stack | sì |
| `portfolio.md` | This Portfolio | Web design | no |

### Aggiungere un progetto

1. Metti la copertina in `src/assets/img/` (1600×800, sfondo trasparente come le altre).
2. Crea `src/content/projects/<slug>.md` copiando un progetto esistente e modifica il frontmatter.
3. Scrivi il testo sotto il frontmatter: è Markdown normale (grassetto, link, liste).
4. Facoltativo: aggiungi una `gallery`.
5. `npm run check` e `npm run dev` per controllare.

Esempio minimo:

```markdown
---
title: Nome progetto
category: Web app
year: 2026
order: 5
summary: Una frase che spiega cos'è.
cover: ../../assets/img/nome-progetto.png
coverAlt: Descrizione dell'illustrazione.
coverSize: auto 100%
stack: [Astro, TypeScript]
links:
  - { label: GitHub, href: 'https://github.com/AlessioPiana54/NomeProgetto' }
---

Testo del progetto.
```

### Le copertine

Le copertine sono illustrazioni 1600×800 con sfondo trasparente, un alone caldo al centro, un'ombra morbida sotto e qualche puntino rosa. Ogni progetto è raccontato da **un solo oggetto-metafora**: la ciotola di SOUP i cui spaghetti diventano un grafo, il plastico isometrico del Tactical RPG, la clessidra di HackHub (frammenti di codice che cadono in un trofeo, con l'orbita dei sei stati dell'hackathon), la sfera di vetro del Portfolio divisa in notte e giorno.

Le card mostrano solo la **fascia centrale** dell'immagine (`coverSize: auto 100%`): tutto ciò che deve vedersi va tenuto tra x ≈ 600 e x ≈ 1000.

## Dati del sito — `src/data/site.ts`

- `site`: nome, titolo, descrizione (meta), email, CV (`cv: 'cv.pdf'` dopo aver messo il PDF in `public/`).
- `socials`: link social. **Quelli con `href` vuoto non vengono mostrati**, così non si pubblicano link morti.
- `nav`: voci del menu (Home, Projects, About).

## Hobby — `src/data/hobbies.ts`

Le foto del carosello in About. Per aggiungerne una: mettila in `src/assets/img/hobbies/`, importala e aggiungi una voce `{ title, image, alt }`. Con la lista vuota il carosello mostra sei riquadri con le fasi lunari e la nota *Photos coming soon.*
