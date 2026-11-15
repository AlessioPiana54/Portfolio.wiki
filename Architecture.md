# Architecture

## Overview

```mermaid
graph LR
    MD[src/content/projects/*.md] -->|Content Collection + Zod schema| A[Astro build]
    D[src/data/*.ts] --> A
    P[src/pages + layouts + components] --> A
    IMG[src/assets/img] -->|astro:assets → WebP| A
    A -->|static HTML + CSS + JS| DIST[dist/]
    DIST -->|GitHub Actions| GP[GitHub Pages<br/>/Portfolio/]
```

The site is **fully static**: Astro generates HTML at build time and the browser only receives the JavaScript of the small modules in `src/scripts/`, imported by the components that need them. There is no client framework (React, Vue…) and no backend.

## Layers

| Layer | Where | Responsibility |
| :--- | :--- | :--- |
| **Content and data** | `src/content/`, `src/data/` | Project texts, site data, hobbies, theme values. `data/projects.ts` is the only place that reads the projects collection |
| **Layout** | `src/layouts/BaseLayout.astro` | `<head>` (title, SEO and Open Graph meta, canonical, favicon, font preloads), theme bootstrap, header and footer |
| **Pages** | `src/pages/` | One route per file; `projects/[slug].astro` generates a page per project with `getStaticPaths` |
| **Components** | `src/components/` | Reusable pieces (see below) |
| **Styles** | `src/styles/` | `base.css` (tokens, reset, typography, transitions), `components.css` (index of the shared styles in `styles/components/`, one file per component), per-page CSS (`home.css`, `projects.css`, `about.css`) |
| **Scripts** | `src/scripts/` | TypeScript modules for interactions, one per behaviour; shared helpers in `scripts/lib/` |
| **Utilities** | `src/utils/url.ts` | Internal URLs that respect the base path (`url()`, `projectUrl()`) |

## Components

| Component | Role |
| :--- | :--- |
| `Header.astro` | Yin-yang logo, menu with a dot under the active item, theme button. `translate="no"`: automatic translators leave the menu in English |
| `ThemeToggle.astro` | Moon/sun switch |
| `Footer.astro` | Waves and little stars, invitation to About, link columns, moon phase |
| `ProjectCard.astro` | Card with an optimised cover (`getCoverUrl` → 1200px WebP) passed to CSS as `--cover` |
| `Doodle.astro` | "Hand-drawn" underline or highlighter around a word |
| `LampCat.astro` | The cat and street lamp scene on About |
| `Arrow.astro` | SVG arrow for buttons |

## Scripts

| Module | What it does |
| :--- | :--- |
| `theme.ts` | Theme switch with a circular reveal (View Transitions API) |
| `nav.ts` | Background of the navigation bar when the page scrolls |
| `parallax.ts` | Hero parallax and pausing animations when the hero is off screen |
| `in-view.ts` | Adds `.is-in` to `[data-inview]` elements the first time they enter the screen |
| `carousel.ts` | Pause button and off-screen pause of the hobbies belt; keyboard focus with *reduced motion* |
| `lamp-cat.ts` | Pausing the cat scene and the speech bubble on click |
| `moon-phase.ts` | Computing and drawing the real moon phase |
| `footer-wave.ts` | Pausing the footer animations when it is off screen |
| `lib/motion.ts` | Shared helpers: `prefersReducedMotion()`, `onVisibilityChange()`, `pauseWhenOffscreen()`, `bindPauseToggle()` |

## Shared data

Each piece of data has a single source, and pages use it without knowing how it is built:

| Module | What it provides |
| :--- | :--- |
| `data/projects.ts` | `getProjects()` (sorted by `order`), `getFeaturedProjects()` (the first three featured), `getCoverUrl()` (WebP cover for the cards) |
| `data/theme.ts` | Browser bar colours per theme, `localStorage` key, daytime hours. Used both by the inline `<head>` script (via `define:vars`) and by `theme.ts`. The colours must match `--bg` in `base.css` |
| `data/site.ts` | Name, email, CV, socials, menu items |
| `data/hobbies.ts` | Illustrations for the About carousel |

## Base path and internal URLs

The site is a GitHub Pages *project site*, so it lives under `/Portfolio/` (`astro.config.mjs`: `site` + `base: '/Portfolio'`, `trailingSlash: 'always'`).

**All internal links must be built with `url()`** from `src/utils/url.ts`:

```ts
url('projects/')   // → '/Portfolio/projects/'
url('')            // → '/Portfolio/'
projectUrl('soup') // → '/Portfolio/projects/soup/'
```

`isActive(current, path)` decides which menu item is active (Home only on the exact home page). If a custom domain is connected one day, just set `site` to the domain and `base` to `'/'`: thanks to `url()` no link needs to change.

## Images

- Images in `src/assets/` go through `astro:assets`: at build time they are resized and converted to **WebP**, with file names containing a hash (long caching without risk).
- Card covers are generated at 1200px with `getCoverUrl` and passed to CSS as custom properties (`--cover`, `--cover-size`, `--cover-position`): this is the only allowed use of inline styles (see [Conventions](Conventions)). In the same way, the sky of the *More on the way* card is passed as `--soon-sky` (from 346 KB as PNG to 18 KB as WebP).
- On the detail page the cover uses `<Image>`; the `gallery` generates `srcset` at 480 and 960px.
- Files in `public/` (favicon, `og-cover.png`, `robots.txt`) are copied as they are.
