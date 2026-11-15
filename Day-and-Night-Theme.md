# Day and night theme

The theme is an attribute on the document root: `<html data-theme="dark">` (night, moon) or `data-theme="light"` (day, sun). All colours change through the tokens (see [Design system](Design-System)).

## Initial state, no flash

An **inline** script in the `<head>` of `BaseLayout.astro` picks the theme before the first paint:

1. if the visitor has already chosen, it uses the value saved in `localStorage` (`theme`);
2. otherwise it decides from the local time: **sun from 7 to 19, moon the rest of the time**;
3. it also updates `<meta name="theme-color">` (`#1b1b3a` at night, `#fbf3e6` by day), so the browser bar on mobile follows the theme.

These values come from `src/data/theme.ts`, passed to the script with `define:vars`. It is the only inline script on the site: it has to run before the page is painted.

## Switching theme

`src/scripts/theme.ts` handles the click on the button.

```mermaid
sequenceDiagram
    participant U as User
    participant T as theme.ts
    participant VT as View Transition
    U->>T: click on the button
    T->>T: button centre and radius to the farthest corner → --vt-x, --vt-y, --vt-r
    T->>T: adds .theme-switching to <html>
    T->>VT: document.startViewTransition()
    VT->>T: callback: applyTheme(next)
    Note over VT: the new theme opens as a circle (700ms)<br/>the old one stays underneath for 1.35s
    VT-->>T: finished → removes .theme-switching
```

- The **circular reveal** is a CSS animation on `::view-transition-new(root)` (`theme-reveal`, `clip-path: circle()`), which starts together with the transition. Animating it from JavaScript after `ready` made Safari show one frame with the new theme already complete.
- During `.theme-switching` all CSS transitions are zeroed: colours switch instantly inside the circle. The exceptions are the sunset and sunrise of the moon and sun, and the stars, which still animate.
- Without View Transitions support, or with *reduced motion*, the theme changes instantly.
- The choice is saved in `localStorage`. In private browsing, if storage is blocked, the theme only applies to the current page.

## Moon and sun in the hero

The moon and sun share the same orbit (`.hero__orbit`). The theme decides which one is in the sky; the other has "set": moved down and transparent.

- **Setting distance**: `--set-distance: max(85svh, 560px)`, tied to the screen height rather than the size of the body, so it always ends up behind the hills. At 260% of its own size, on mobile the body stayed halfway up the screen over the text.
- **Movement**: `transform` over 1.3s with `--ease-out`.
- **Asymmetric fade**: the setting body fades in 0.45s, the rising one in 0.9s. This way, on mobile the outgoing one disappears before passing over the text.

## The Safari bug on iPhone

On iOS the sunrise and sunset looked like they happened **twice**: when the View Transition ended, Safari recreated the animations still running and they restarted from the beginning.

The fix (`base.css`): the old theme stays, covered, for **1.35s** (`theme-hold` on `::view-transition-old(root)`), longer than the movement of the moon and sun (1.3s). The transition only ends when nothing is moving any more, so there is nothing to restart. The circle still lasts 700ms.

Accepted side effect: for about 1.35s after the click, clicks on the page don't reach the links.

## Theme-dependent content

- The `.only-dark` and `.only-light` classes show different words per theme without JavaScript (e.g. *–Moon–* / *–Sun–* in the hero title).
- The cat scene on About behaves differently: it hunts at night and sleeps by day.
- The footer stars only appear at night.
