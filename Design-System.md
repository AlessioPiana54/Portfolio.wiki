# Design system

The design revolves around the **night / day** contrast: every colour has two values, one per theme. The visual style is that of an illustrated book: flat, soft shapes, light gradients, warm glows, small hand-drawn details.

## Tokens

All values go through the custom properties in `src/styles/base.css`. Night values live in `:root`, day values in `html[data-theme='light']`. **Component CSS never hard-codes colours**: it always uses a semantic token.

### Main colours

| Token | Night | Day | Use |
| :--- | :--- | :--- | :--- |
| `--bg` | `#1b1b3a` | `#fbf3e6` | Page background |
| `--bg-raised` | `#2e2a5c` | `#f5e6cd` | Raised surfaces |
| `--text` | `#fbf6ec` | `#2b2450` | Text |
| `--text-muted` | 74% | 78% | Secondary text |
| `--heading` | `#fff` | `#2b2450` | Headings |
| `--accent` | `#fff3d6` (moon) | `#ffd166` (sun) | Accent, celestial bodies, buttons |
| `--accent-text` | `#fff3d6` | `#a8481a` | Links and accent text (readable contrast) |
| `--glow` | moonlight 25% | sunlight 35% | Glows |
| `--pink`, `--teal` | `#f2a6b0`, `#7cc2b5` | `#b8405f`, `#2a7a64` | Secondary colours |

### Token groups by area

- **Hero sky**: `--sky-top`, `--sky-mid`, `--sky-low`, `--sky-horizon`, `--sky-halo`, `--star-opacity` (0 by day).
- **Hills and clouds**: `--hill-1…3`, `--cloud-1…3`, `--cloud-opacity`.
- **Hero text**: `--hero-heading`, `--hero-text`, `--hero-word`, `--hero-veil`.
- **Cards**: `--card-top`, `--card-bottom`, `--card-scrim`.
- **Footer**: `--footer-top`, `--footer-bottom`, `--footer-text`, `--footer-muted`, `--footer-heading`. At night the footer is night purple, by day sea blue.

### Typography

| Token | Font | Use |
| :--- | :--- | :--- |
| `--font-display` | Klee One 600 | Headings: calligraphic, "handwritten" stroke |
| `--font-body` | Zen Maru Gothic 300–700 | Body text: rounded and soft |
| `--font-mono` | Space Mono 400/700 | Labels, menu, buttons, metadata |

Fonts are self-hosted in `src/assets/fonts/` (`woff2`); Klee One and Zen Maru Gothic 300 are preloaded in `BaseLayout`.

### Spacing, shapes, motion

- Spacing: `--gutter` (fluid side margin), `--space-xs` → `--space-2xl`.
- Radii: `--radius-md` (18px), `--radius-full`.
- Curves: `--ease-out` (`cubic-bezier(0.22, 1, 0.36, 1)`), `--ease-swing` (with a slight bounce).
- `--theme-duration` (0.6s): duration of theme-related colour changes.
- `--motion`: 1, or 0 with *reduced motion* (entrances stay as fades without movement).

## Illustrations

All illustrations are drawn for the site and share:

- the palette: night blue `#2e2a5e → #1b1838`, peach `#ffd9a8`, orange `#f2a25a`, pink `#eeb3c0`, mint `#9fd6c4`, light blue `#a9d5ee`, lavender `#c8bfe0`;
- a warm glow in the centre, a soft elliptical shadow underneath and a few scattered pink dots;
- a single main object, with some depth.

The brand mark is a **moon and sun yin-yang**: a crescent moon among the stars on one side, a small sun on the other. It appears in the logo, the favicon and on the base of the Portfolio glass sphere.
