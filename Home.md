# Portfolio — Wiki

**Portfolio** è il sito personale di Alessio Pianaroli: progetti, presentazione e contatti, pubblicato su GitHub Pages all'indirizzo **https://alessiopiana54.github.io/Portfolio/**.

Tutto il sito segue un'unica idea: **due lati della stessa persona, la notte e il giorno**. Il pulsante nell'header scambia la luna con il sole; nella home la luna tramonta dietro le colline mentre sorge il sole, il cielo cambia colore e il footer mostra la fase lunare reale di stasera. Ogni illustrazione è disegnata per il sito, con una palette comune e uno stile piatto e morbido.

Questa wiki descrive il comportamento del codice del branch `Website`: architettura, contenuti, design, animazioni, deploy e scelte di progetto.

---

## Stack tecnologico

| Livello | Tecnologia |
| :--- | :--- |
| Framework | [Astro](https://astro.build) 7 — sito interamente statico, nessun framework client |
| Linguaggi | TypeScript (script e configurazione), CSS puro con custom properties, Markdown per i contenuti |
| Contenuti | Astro Content Collections con schema Zod (`src/content.config.ts`) |
| Immagini | `astro:assets`: ottimizzazione in WebP a build time |
| Font | Klee One, Zen Maru Gothic, Space Mono — self-hosted in `woff2` |
| Integrazioni | `@astrojs/sitemap` |
| Hosting | GitHub Pages (project site, base path `/Portfolio`) |
| CI/CD | GitHub Actions (`withastro/action` + `deploy-pages`) |

## Struttura del repository

```
Portfolio/
├── src/
│   ├── content/projects/   # Un file Markdown per progetto (testo, copertina, inquadratura)
│   ├── content.config.ts   # Schema della collection "projects"
│   ├── data/
│   │   ├── site.ts         # Nome, email, link social, CV, menu
│   │   ├── projects.ts     # getProjects(), getFeaturedProjects(), getCoverUrl()
│   │   ├── theme.ts        # Colori e valori del tema, condivisi da <head> e interruttore
│   │   └── hobbies.ts      # Illustrazioni del carosello in About
│   ├── pages/              # Rotte: home, projects, projects/[slug], about, privacy, 404
│   ├── layouts/            # BaseLayout: <head>, meta SEO, bootstrap del tema
│   ├── components/         # Header, Footer, ThemeToggle, ProjectCard, Doodle, LampCat, Arrow
│   ├── styles/             # base.css (token), components.css → components/*.css, CSS per pagina
│   ├── scripts/            # Tema, nav, parallax, carosello, gatto, fase lunare, onde del footer
│   │   └── lib/motion.ts   # Riduci movimento, pausa fuori schermo, pulsante pausa
│   ├── utils/url.ts        # url() e projectUrl(): URL interni col base path
│   └── assets/             # Font e immagini (ottimizzati in build)
├── public/                 # Copiati così come sono: favicon, og-cover, robots.txt
├── .github/workflows/      # deploy.yml → GitHub Pages
├── astro.config.mjs        # site, base, sitemap
├── CONTRIBUTING.md         # Convenzioni di codice
└── README.md
```

## Indice della wiki

### Il sito
- [Panoramica e pagine](Panoramica-e-Pagine)
- [Contenuti e progetti](Contenuti-e-Progetti)

### Codice
- [Architettura](Architettura)
- [Design system](Design-System)
- [Tema giorno e notte](Tema-Giorno-e-Notte)
- [Animazioni](Animazioni)

### Qualità
- [Accessibilità e prestazioni](Accessibilita-e-Prestazioni)
- [SEO e privacy](SEO-e-Privacy)
- [Convenzioni](Convenzioni)

### Operatività
- [Sviluppo locale e deploy](Sviluppo-Locale-e-Deploy)
- [Scelte di progetto e note](Scelte-di-Progetto-e-Note)

---

## Avvio rapido

Serve Node 22 o successivo.

```bash
npm install
npm run dev       # http://localhost:4321/Portfolio/
npm run build     # sito statico in dist/
npm run preview   # serve la build
npm run check     # controllo dei tipi su .astro e .ts
```

Ogni push sul branch `Website` pubblica il sito (vedi [Sviluppo locale e deploy](Sviluppo-Locale-e-Deploy)).
