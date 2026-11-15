# Overview and pages

The site is in English and has six routes, all statically generated. The header and footer are shared by every page (`BaseLayout`).

| Route | File | Content |
| :--- | :--- | :--- |
| `/` | `src/pages/index.astro` | Night/day hero scene, short introduction, featured projects |
| `/projects/` | `src/pages/projects/index.astro` | Grid of all projects + "More on the way" card |
| `/projects/<slug>/` | `src/pages/projects/[slug].astro` | Detail page of a project |
| `/about/` | `src/pages/about.astro` | Bio, cat and street lamp, contacts, hobbies carousel |
| `/privacy/` | `src/pages/privacy.astro` | Privacy notice (GDPR) |
| `/404` | `src/pages/404.astro` | "This page has set." — page not found |

## Home

- **Hero**: gradient sky, stars, moon and sun on the same "orbit", three clouds and three hills. Each layer moves at a different speed as you scroll (parallax). The title *Every story needs its light* ends with *–Moon–* or *–Sun–* depending on the theme.
- **Intro**: "Hi, I'm Alessio." with a short text.
- **Selected projects**: projects with `featured: true`, sorted by `order`.

## Projects

All project cards, sorted by `order`, plus a wide **More on the way** card with an illustrated night sky (`coming-soon-sky.png`, served as WebP). Each card shows the cover, title, category and year.

The detail page shows title, category and year, the `summary`, a table with **Role**, **Stack** (tags) and **Links**, the large cover, the Markdown text, the optional `gallery`, and links to the previous and next project (wrapping around: after the last one comes the first).

## About

- Title and bio, with words "marked by hand" by the `Doodle` component (an underline or highlighter that draws itself when it enters the screen).
- **LampCat**: a cat next to a street lamp. At night the lamp is on and the cat hunts a moth it never catches; by day the lamp is off and the cat sleeps while a butterfly lands on its ear. Clicking it makes the cat answer with a speech bubble; a button pauses the scene.
- **Say hello**: contacts (email, GitHub and LinkedIn).
- **Hobbies & side projects**: a continuous belt that scrolls by itself, with a pause button; hovering a card stops it and brings that card forward (see [Animations](Animations#hobbies-carousel-about)). If `src/data/hobbies.ts` is empty it shows six illustrated tiles with the moon phases.

The footer on About does not show the "Go to About" invitation (`showFooterCta={false}`).

## Footer

- Animated top edge: three layered waves and, at night, three little stars (see [Animations](Animations#footer)).
- Invitation to About, columns **Navigate**, **Projects** (generated from the collection), **Elsewhere** (GitHub, LinkedIn), **Contact**.
- **Tonight's real moon phase**, computed in the browser (see [Animations](Animations#moon-phase)).
- Copyright and link to the privacy page.
