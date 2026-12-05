# Warm Smoke Floating Material

Shared visual style for Warm Smoke projects: **Web Hub** (site) and **Storefront** (desktop launcher).

Plain CSS: no framework, no build step. Open `demo.html` in a browser to see every piece.

## The idea

- Dark, calm, gray. No bright accent colors: state is shown by light vs gray text and soft white overlays.
- Main elements **float**: a `#2c2c2c` panel with a 1px `#4c4c4c` border, a soft glow of the same color and a big radius (`1.3rem`).
- Elements inside panels are **glass**: barely visible white overlay with a thin light border.
- The active item gets a **thumb**: a light overlay with a shadow that slides to it.
- Motion is short and smooth (`--ease`, `--ease-out`). Respects `prefers-reduced-motion`.
- Font: Ubuntu Sans.

## Install

```bash
pnpm add git+https://dev-git.warmsmoke.org/Warm-Smoke/floating-material.git#v0.1.1
```

To update, change the tag and run `pnpm install`.

## Use

In the project's `main.css`:

```css
@import '@warmsmoke/floating-material';

/* desktop apps only (Tauri): no text selection, hidden scrollbars, no page scroll */
@import '@warmsmoke/floating-material/app.css';
```

Load the font yourself, the kit doesn't:

- site: Google Fonts `Ubuntu Sans`
- app (works offline): `pnpm add @fontsource-variable/ubuntu-sans` and `@import '@fontsource-variable/ubuntu-sans';`

## What's inside

| File | What |
| --- | --- |
| `src/tokens.css` | All values as CSS variables: colors, borders, radii, glow, statuses, easing, fonts |
| `src/base.css` | Font, heading color and margin, `.muted`, `.num`, `.mono`, reduced motion |
| `src/surfaces.css` | `.floating`, `.glass`, `.stagger` |
| `src/controls.css` | `.btn` (`.ghost`, `.danger`, `.icon`), `.chip-btn`, `.segmented`, `.input` |
| `app.css` | Optional desktop-app layer |

### Main tokens

| Token | Value | Use |
| --- | --- | --- |
| `--color-bg` | `#1f1f1f` | page background |
| `--color-bg-nav` | `#2c2c2c` | floating panels |
| `--color-bg-deep` | `#141414` | the darkest layer: footer, app background |
| `--float-border` | `#4c4c4c` | panel border and glow |
| `--float-radius` | `1.3rem` | panel radius |
| `--glass` / `--glass-border` | white 4% / 8% | glass panels |
| `--gray` / `--gray-light` | `#a3a3a3` / `#f5f5f5` | secondary / active text |
| `--radius-sm/md/lg/pill` | 12px / 16px / 1.3rem / 999px | radii |

### Classes

```html
<nav class="floating">…</nav>
<div class="glass">…</div>

<button class="btn">Install</button>
<button class="btn ghost">Cancel</button>
<button class="btn danger">Delete</button>
<button class="btn icon"><svg>…</svg></button>

<button class="chip-btn active">4 GB</button>

<div class="segmented" role="tablist">
  <span class="segmented-thumb" style="width: 120px; transform: translateX(0)"></span>
  <button class="segmented-btn" aria-selected="true">Games</button>
  <button class="segmented-btn" aria-selected="false">Apps</button>
</div>

<input class="input" placeholder="Search" />

<!-- items appear one by one -->
<div class="stagger" style="--i: 0"></div>
<div class="stagger" style="--i: 1"></div>
```

## What stays in the project

Layout and page-specific things: heading sizes, alignment, content width, navbars, sidebars, titlebars, cards. The kit is the visual language, not the components.

## Rules

- Never hard-code `#4c4c4c`, `1.3rem` and the rest: use the tokens.
- Need a new value in two projects? Add a token here, release a new tag.
- Need it in one project? Keep it in that project.
- Breaking change (renamed token or class) → bump the minor version while in 0.x, and note it below.

## Changelog

### 0.1.1

Open source: Mozilla Public License 2.0.

### 0.1.0

First draft, taken from Storefront styles.

## License

[Mozilla Public License 2.0](LICENSE).
