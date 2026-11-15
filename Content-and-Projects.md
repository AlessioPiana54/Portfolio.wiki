# Content and projects

There are three kinds of content you can edit without touching the components: **projects** (Markdown), **site data** (`src/data/site.ts`) and **hobbies** (`src/data/hobbies.ts`).

## The `projects` collection

Each project is a file in `src/content/projects/`. **The file name becomes the URL**: `soup.md` → `/projects/soup/`. The schema is defined in `src/content.config.ts` and validated at build time: a missing or wrong field stops the build with a clear error.

| Field | Type | Default | Use |
| :--- | :--- | :--- | :--- |
| `title` | string | — | Project title |
| `category` | string | — | Category shown under the title (e.g. *Full stack*) |
| `year` | integer | — | Year |
| `summary` | string | — | Introductory sentence on the detail page |
| `order` | integer | — | Position in lists (1 = first) |
| `cover` | image | — | Cover, in `src/assets/img/` |
| `coverAlt` | string | — | Alt text of the cover |
| `coverSize` | string | `cover` | `background-size` of the cover in the card |
| `coverPosition` | string | `center` | `background-position` of the cover in the card |
| `featured` | boolean | `false` | Show the project on the home page |
| `role` | string | — | My role (useful for group work or forks) |
| `stack` | string[] | `[]` | Technologies, shown as tags |
| `links` | `{ label, href }[]` | `[]` | External links (repository, demo, documentation). `href` must be a valid URL |
| `gallery` | `{ src, alt }[]` | `[]` | Extra images on the detail page |

### Current projects

| File | Title | Category | On home |
| :--- | :--- | :--- | :--- |
| `soup.md` | SOUP | Web app | yes |
| `rpg-strategy.md` | Tactical RPG | Game | yes |
| `hackhub.md` | HackHub | Full stack | yes |
| `portfolio.md` | This Portfolio | Web design | no |

### Adding a project

1. Put the cover in `src/assets/img/` (1600×800, transparent background like the others).
2. Create `src/content/projects/<slug>.md` by copying an existing project and edit the frontmatter.
3. Write the text below the frontmatter: it is plain Markdown (bold, links, lists).
4. Optional: add a `gallery`.
5. Run `npm run check` and `npm run dev` to check it.

Minimal example:

```markdown
---
title: Project name
category: Web app
year: 2026
order: 5
summary: One sentence explaining what it is.
cover: ../../assets/img/project-name.png
coverAlt: Description of the illustration.
coverSize: auto 100%
stack: [Astro, TypeScript]
links:
  - { label: GitHub, href: 'https://github.com/AlessioPiana54/ProjectName' }
---

Project text.
```

### Covers

Covers are 1600×800 illustrations with a transparent background, a warm glow in the centre, a soft shadow underneath and a few pink dots. Each project is told through **a single metaphor object**: the SOUP bowl whose spaghetti turns into a graph, the isometric model of the Tactical RPG, the HackHub hourglass (code fragments falling into a trophy, with the orbit of the six hackathon states), and the Portfolio glass sphere split into night and day.

Cards only show the **central band** of the image (`coverSize: auto 100%`): everything that must be visible has to stay between x ≈ 600 and x ≈ 1000.

## Site data — `src/data/site.ts`

- `site`: name, title, description (meta), email, CV (`cv: 'cv.pdf'` after putting the PDF in `public/`).
- `socials`: social links. **Entries with an empty `href` are not shown**, so no dead links get published.
- `nav`: menu items (Home, Projects, About).

## Hobbies — `src/data/hobbies.ts`

The illustrations of the About carousel. To add one: put it in `src/assets/img/hobbies/`, import it and add an entry `{ title, image, alt }`. With an empty list the carousel shows six tiles with the moon phases and the note *Photos coming soon.*
