# Mobile First — Code Audit & Refactor

Technical refactor of a mobile-first HTML/CSS page. All original content is preserved — only bad practices were fixed.

## Project structure

```
project/
├── index.html          Markup only, no inline styles
├── css/
│   └── styles.css      All styles, 13 documented sections
└── README.md
```

## What changed

**Semantics & SEO**
- `<a href="#">` → `<button type="button">` (correct element for actions)
- Added `<meta name="description">` and `<meta name="theme-color">`
- `lang="fr"` → `lang="fr-FR"` (full BCP 47 subtag)
- Added `<footer>` with `role="contentinfo"`

**Accessibility**
- Added skip-to-content link for keyboard users
- Added `:focus-visible` outline on button
- Added `aria-labelledby` on `<section>` and `<aside>`
- Added `prefers-reduced-motion` support

**CSS**
- Separated CSS into external file (`css/styles.css`)
- Extracted hardcoded colors into CSS custom properties
- Replaced Arial with DM Sans + DM Serif Display
- Added dark mode via `prefers-color-scheme`
- Added hover/active/focus transitions on button and cards
- Replaced fixed font sizes with `clamp()`
- Added second breakpoint at 1024px
- Extended reset to `::before` / `::after`
- Introduced spacing tokens (`--space-sm` through `--space-2xl`)

**Performance**
- Added `preconnect` for Google Fonts
- Enabled `font-display: swap`
- Enabled font smoothing

## What was already correct

- Mobile-first approach with `min-width` queries
- CSS Grid layout
- Semantic HTML5 (`<header>`, `<main>`, `<section>`, `<aside>`)
- `box-sizing: border-box` reset

## Getting started

1. Extract the `.zip`
2. Open `project/` in VS Code → `File → Open Folder`
3. Install **Live Server** extension
4. Right-click `index.html` → **Open with Live Server**

## Commit

```
refactor: fix semantics, separate CSS, add tokens, dark mode, a11y, transitions
```
