# Portfolio — Wiki

**Portfolio** is Alessio Pianaroli's personal website: projects, an introduction and contacts, published on GitHub Pages at **https://alessiopiana54.github.io/Portfolio/**.

The whole site follows one idea: **two sides of the same person, night and day**. The button in the header swaps the moon for the sun; on the home page the moon sets behind the hills while the sun rises, the sky changes colour, and the footer shows tonight's real moon phase. Every illustration is drawn for the site, with a shared palette and a flat, soft style.

This wiki describes how the code on the `Website` branch behaves: architecture, content, design, animations, deployment and design decisions.

---

## Tech stack

| Layer | Technology |
| :--- | :--- |
| Framework | [Astro](https://astro.build) 7 — a fully static site, no client framework |
| Languages | TypeScript (scripts and configuration), plain CSS with custom properties, Markdown for content |
| Content | Astro Content Collections with a Zod schema (`src/content.config.ts`) |
| Images | `astro:assets`: optimised to WebP at build time |
| Fonts | Klee One, Zen Maru Gothic, Space Mono — self-hosted as `woff2` |
| Integrations | `@astrojs/sitemap` |
| Hosting | GitHub Pages (project site, base path `/Portfolio`) |
| CI/CD | GitHub Actions (`withastro/action` + `deploy-pages`) |

## Repository structure

```
Portfolio/
├── src/
│   ├── content/projects/   # One Markdown file per project (text, cover, framing)
│   ├── content.config.ts   # Schema of the "projects" collection
│   ├── data/
│   │   ├── site.ts         # Name, email, social links, CV, menu
│   │   ├── projects.ts     # getProjects(), getFeaturedProjects(), getCoverUrl()
│   │   ├── theme.ts        # Theme colours and values, shared by <head> and the toggle
│   │   └── hobbies.ts      # Illustrations for the About carousel
│   ├── pages/              # Routes: home, projects, projects/[slug], about, privacy, 404
│   ├── layouts/            # BaseLayout: <head>, SEO meta, theme bootstrap
│   ├── components/         # Header, Footer, ThemeToggle, ProjectCard, Doodle, LampCat, Arrow
│   ├── styles/             # base.css (tokens), components.css → components/*.css, per-page CSS
│   ├── scripts/            # Theme, nav, parallax, carousel, cat, moon phase, footer waves
│   │   └── lib/motion.ts   # Reduced motion, pause off screen, pause button
│   ├── utils/url.ts        # url() and projectUrl(): internal URLs with the base path
│   └── assets/             # Fonts and images (optimised at build time)
├── public/                 # Copied as-is: favicon, og-cover, robots.txt
├── .github/workflows/      # deploy.yml → GitHub Pages
├── astro.config.mjs        # site, base, sitemap
├── CONTRIBUTING.md         # Code conventions
└── README.md
```

## Wiki index

### The site
- [Overview and pages](Overview-and-Pages)
- [Content and projects](Content-and-Projects)

### Code
- [Architecture](Architecture)
- [Design system](Design-System)
- [Day and night theme](Day-and-Night-Theme)
- [Animations](Animations)

### Quality
- [Accessibility and performance](Accessibility-and-Performance)
- [SEO and privacy](SEO-and-Privacy)
- [Conventions](Conventions)

### Operations
- [Local development and deploy](Local-Development-and-Deploy)
- [Design decisions and notes](Design-Decisions-and-Notes)

---

## Quick start

Requires Node 22 or newer.

```bash
npm install
npm run dev       # http://localhost:4321/Portfolio/
npm run build     # static site in dist/
npm run preview   # serve the build
npm run check     # type-check .astro and .ts files
```

Every push to the `Website` branch publishes the site (see [Local development and deploy](Local-Development-and-Deploy)).
