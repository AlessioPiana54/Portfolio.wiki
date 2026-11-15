# Accessibility and performance

## Accessibility

- **Semantic HTML**: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`; each section has a heading linked with `aria-labelledby`.
- **Images**: `alt` on every image; covers have a descriptive `coverAlt`. Decorative illustrations (waves, stars, sky) are `aria-hidden="true"`.
- **Cat and street lamp**: the scene is described for screen readers by hidden text linked with `aria-describedby` (not an SVG `<title>`, which the browser would show as a tooltip). The cat is a real `<button>` (*Pet the cat*).
- **Carousel**: the self-scrolling belt has a pause button (WCAG 2.2.2) and stops on mouse hover. Without JavaScript or with *reduced motion* it doesn't scroll by itself: it is scrolled by hand and, with *reduced motion*, the row takes focus and moves with the arrow keys. The copy of the belt is `aria-hidden`.
- **Pause buttons** (carousel and cat): fixed *Pause…* label and `aria-pressed` (pressed = paused). Also switching the label to *Play…* would make screen readers announce "Play, pressed", which contradicts itself.
- **Theme button**: `aria-pressed` tells whether day mode is on.
- **Visible focus** on every interactive element.
- **Touch targets** of at least 24×24px (WCAG 2.5.8), including the *Scroll* indicator on the home page.
- **Headings in order**: the footer columns are `h2`, so no page jumps from `h1` to `h3`.
- **Automatic translation**: the menu, name, email and project names have `translate="no"`. Menu items translated into Italian wrapped onto two lines and broke the bar on mobile.
- **Contrast**: the tokens separate the decorative accent colour (`--accent`) from the text one (`--accent-text`), which is darker by day so it stays readable on the cream background.
- **Reduced motion**: no parallax, no continuous animations, no animated theme switch; entrances stay as fades. The cat stays in its resting pose.

## Performance

| Technique | Detail |
| :--- | :--- |
| Static site | No client framework: the page only receives the small TypeScript modules it uses |
| Images | WebP generated at build time with `astro:assets`; `srcset` and `sizes` where needed |
| Fonts | Self-hosted as `woff2`; the two used above the fold are preloaded |
| CSS | Small stylesheets are inlined (`build.inlineStylesheets: 'auto'`): fewer requests on first load |
| Animations | Only `transform`/`opacity`, in CSS; no layout properties are animated |
| Scroll | `parallax.ts` uses passive listeners, a single `requestAnimationFrame` per frame and no layout reads while scrolling |
| Off screen | Hero, carousel, footer and cat pause their animations when they aren't visible |
| Shadows | Animated glows are separate layers (opacity and scale) instead of repainted `box-shadow`s |

## Audits (November 2026)

- **Lighthouse mobile**: accessibility, best practices and SEO 100 on every page; performance 99 (home, About, detail page) and 94 (Projects). On Projects the LCP time is almost entirely the wait for the cards' entrance animation (the image arrives within a few ms): this is intentional.
- **axe-core** (WCAG 2.2 AA), in both themes at 1440 and 390px: no issues. Only one false positive remains on the cat (*label-content-name-mismatch*): the "visible text" is the decorative *z*s of the sleeping cat, not a label.

> Visual and smoothness checks must also be done on a **real iPhone**: some problems (the repeated sunset, the frozen wave) couldn't be reproduced in Chrome or in desktop WebKit.
