# Conventions

The full rules are in [`CONTRIBUTING.md`](https://github.com/AlessioPiana54/Portfolio/blob/Website/CONTRIBUTING.md). In short:

| Area | Rule |
| :--- | :--- |
| **HTML** | Semantic: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`, `<article>` instead of generic `<div>`s where it makes sense |
| **CSS** | BEM class names (`.card__title`, `.nav__links`). No `!important` outside the *reduced motion* reset. Styles live in `src/styles/`; small single-page styles may sit in a local `<style>` block |
| **Inline styles** | Only to pass data to CSS as custom properties (e.g. a card's `--cover` from the frontmatter). Never hand-written visual values |
| **Tokens** | Colours, fonts and spacing always go through the semantic tokens in `base.css` (`--bg`, `--text`, `--accent`…), each with a night and a day value |
| **Links** | Internal URLs always built with `url()` from `src/utils/url.ts`, so they work under `/Portfolio/` |
| **JavaScript** | TypeScript modules in `src/scripts/`, imported from the component's `<script>`. The only inline script is the theme bootstrap in `BaseLayout` |
| **Accessibility** | `alt` on every image, visible focus, keyboard support, respect for `prefers-reduced-motion` |
| **Animations** | Only `transform`/`opacity`; continuous ones pause off screen; a variant for *reduced motion* |
| **Comments** | In Italian, to explain the *why* of a non-obvious choice |
| **Commits** | [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `style:`, `refactor:`, `docs:`, `chore:` |

## Tools

The repository includes `.editorconfig`, `.prettierrc` and `.stylelintrc.json` for formatting and CSS linting. `npm run check` runs `astro check` (types of `.astro` and `.ts` files, content schema).
