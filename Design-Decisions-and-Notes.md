# Design decisions and notes

## From static HTML to Astro

The site started as plain HTML, CSS and JavaScript, with the header and footer loaded as *partials* via JavaScript. It was migrated to **Astro** to:

- have projects as **Markdown with a typed schema**: adding a project doesn't require touching the HTML, and a data error stops the build instead of going live;
- **optimise images** at build time (WebP, multiple sizes);
- compose pages from components without shipping JavaScript to the browser;
- get rid of loading partials at runtime, which delayed the header and footer and meant waiting for them before starting the animations.

## No client framework

The interactions are few and small (theme, parallax, carousel, cat, moon phase): each one is a TypeScript module of a few dozen lines. A client framework would add weight with no benefit.

## Theme picked from the time of day

On the first visit the theme follows the local time (sun from 7 to 19). It fits the idea of the site and is overridden as soon as the visitor chooses.

## Circular reveal animated in CSS

The theme-switch circle is a CSS animation on the View Transition pseudo-element, not a JavaScript animation started after `transition.ready`: on Safari the latter showed one frame with the full new theme before the circle.

## The View Transition lasts longer than the circle

On iPhone, Safari recreates animations still running when a View Transition ends: sunrise and sunset restarted from the beginning and looked like they happened twice. The transition now lasts 1.35s (the circle is still 700ms), so it ends when the moon and sun have stopped. Details in [Day and night theme](Day-and-Night-Theme#the-safari-bug-on-iphone).

## Setting distance tied to the screen

The sunset used to be 260% of the size of the body: on desktop that was enough to hide it behind the hills, but on mobile (smaller body) it left it halfway up the screen, faded over the text. It is now `max(85svh, 560px)`.

## Hero title on separate lines

The title uses one block `<span>` per line instead of `<br>`. Automatic browser translators removed the `<br>`s and translated the two variants (*Moon* / *Sun*) differently: during the circular reveal you could read half of one theme and half of the other. With block lines both themes wrap the same way.

## Footer: from a "gooey" edge to waves

1. The first footer had an organic edge with a "goo" filter.
2. It was replaced by a wave that changed shape by animating `d`: **on Safari it stayed still**, because Safari doesn't animate that property.
3. The wave became three waves scrolling with `transform`, and then three `div`s composited on the GPU instead of `<use>` elements inside a single SVG, which Safari repainted on every frame.
4. "Goo" bubbles rising from the wave were tried again (inspired by [this pen](https://codepen.io/z-/pen/zYxdRQy)), but they were removed: the edge stays cleaner with just the waves and the stars, and without the filter, recalculated on every frame, the footer is lighter.
5. The single wave that "swelled" with `scaleY` distorted the crest: it became three parallax layers that never distort. The six blurry orbs with a reflection, which people couldn't tell what they were, became three twinkling four-pointed stars, only at night.

## Continuous belt carousel

The hobbies carousel with arrows and scroll-snap ended at the last card. It is now a belt that scrolls by itself and restarts without a jump, entirely in CSS. The arrows were removed: it stops on mouse hover or with the pause button, and pausing on hover highlights the card under the pointer (otherwise stopping had no point).

## Untranslated menu

With the browser's automatic translation on mobile, the Italian menu items ("Pagina iniziale", "Informazioni su") wrapped onto two lines and broke the bar. The menu has `translate="no"`: *Home*, *Projects* and *About* are understood anyway, and the rest of the page is translated. As a safety net the items also have `white-space: nowrap`.

## One piece of data, one source

The November 2026 refactoring removed duplication: reading and sorting projects (`data/projects.ts`), project links (`projectUrl`), theme values (`data/theme.ts`), off-screen pausing and pause buttons (`scripts/lib/motion.ts`), and the glowing orb style (`.orb`). `components.css` is split into one file per component, imported in the same order so the cascade doesn't change. Each step was verified by comparing screenshots of every page pixel by pixel before and after.

## Illustrations as metaphor objects

Project covers work when they tell the project through **a single object**: the SOUP bowl, the Tactical RPG model, the HackHub hourglass, the Portfolio glass sphere. The first versions of HackHub (a podium with silhouettes) and of the Portfolio (a browser window) were literal and generic and were redrawn.

## Socials without dead links

Socials with an empty `href` in `site.ts` are not shown: entries can be prepared and switched on only once the profile exists.

## Things to remember

- When changing the favicon, increment `?v=` in `BaseLayout.astro`.
- When updating the privacy page, update the *Last updated* date.
- The important parts of a cover must stay in the central band (x ≈ 600–1000 out of 1600), because the cards crop it.
- Animation checks must also be done on a real iPhone.
