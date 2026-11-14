# Convenzioni

Le regole complete sono in [`CONTRIBUTING.md`](https://github.com/AlessioPiana54/Portfolio/blob/Website/CONTRIBUTING.md). In sintesi:

| Ambito | Regola |
| :--- | :--- |
| **HTML** | Semantico: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`, `<article>` invece di `<div>` generici dove ha senso |
| **CSS** | Classi BEM (`.card__title`, `.nav__links`). Nessun `!important` fuori dal reset di *riduci movimento*. Stili in `src/styles/`; piccoli stili di una sola pagina possono stare in un `<style>` locale |
| **Stili inline** | Solo per passare dati al CSS come custom property (es. `--cover` di una card dal frontmatter). Mai valori visivi scritti a mano |
| **Token** | Colori, font e spazi passano sempre dai token semantici di `base.css` (`--bg`, `--text`, `--accent`…), ognuno con un valore notte e uno giorno |
| **Link** | URL interni sempre con `url()` da `src/utils/url.ts`, così funzionano sotto `/Portfolio/` |
| **JavaScript** | Moduli TypeScript in `src/scripts/`, importati dal `<script>` del componente. L'unico script inline è il bootstrap del tema in `BaseLayout` |
| **Accessibilità** | `alt` su ogni immagine, focus visibile, supporto da tastiera, rispetto di `prefers-reduced-motion` |
| **Animazioni** | Solo `transform`/`opacity`; pausa fuori schermo per quelle continue; variante per *riduci movimento* |
| **Commenti** | In italiano, per spiegare il *perché* di una scelta non ovvia |
| **Commit** | [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `style:`, `refactor:`, `docs:`, `chore:` |

## Strumenti

Nel repository ci sono `.editorconfig`, `.prettierrc` e `.stylelintrc.json` per formattazione e controllo del CSS. `npm run check` esegue `astro check` (tipi di `.astro` e `.ts`, schema dei contenuti).
