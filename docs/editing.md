# Editing the theme

You do not need Node, Sass, or an external bundler to work on this theme. Hugo handles everything.

## Stylesheets

Styles live in `assets/css/` as plain CSS with native nesting. `assets/css/main.css` is the entry point, and its `@import` order is the cascade order. At build time, `layouts/_partials/head.html` runs `css.Build` to bundle, minify, fingerprint, and lower native nesting for older browsers.

A few things to keep in mind:

- Colours and sizes are CSS custom properties in `assets/css/variables.css`. The syntax colours are in `assets/css/chroma.css`.
- To change colours in your own site, load a stylesheet through `params.customCSS` that redefines them:

  ```css
  :root {
    --dark-background: #1a1b1e;
    --light-color: #222222;
  }
  ```
- Media queries cannot read `var()`, so breakpoints are written directly in each `@media` rule (`max-width: 684px` for phones, `max-width: 900px` for tablets). Keep `--phoneWidth` and `--tabletWidth` in `variables.css` in sync, as `assets/js/menu.js` reads them via `getComputedStyle`.
- Native nesting supports `&.class`, `&:hover`, `[data-theme=dark] &`, and nested `@media`, but not Sass-style name building (`&__inner`). Write full class names like `.header__inner`.
- Nesting under a mixed selector list wraps it in `:is()`, which gives every item the highest specificity in the list. That is why `assets/css/buttons.css` writes out `button`, `.button`, and `a.button` separately.
- New stylesheets must be imported in `assets/css/main.css`.

## Theme switching

Every themed colour works in two modes:

- Toggle off (default): `data-theme` is never set on `<html>`, so only `@media (prefers-color-scheme: ...)` applies.
- Toggle on (`params.enableThemeToggle = true`): `assets/js/main.js` sets `data-theme="dark"` or `"light"` on `<html>` from `localStorage.theme` or the OS preference, overriding the media queries.

A themed rule therefore needs a default, both media queries, and both `[data-theme=...]` selectors.

## Fonts, flags, and scripts

- Inter fonts live in `assets/fonts/` and are published with fingerprinted names.
- Flag icons (`assets/css/flag-icons.css`) are a separate CSS bundle loaded only on translated pages.
- Scripts live in `assets/js/` (`main.js` and `menu.js`). New scripts must be added to the `slice` in `layouts/_partials/javascript.html`.

## Previewing changes locally

Run from the repository root (you can drop `--theme` if your checkout directory is named `hugo-theme-hello-friend-xt`):

```bash
# Live reload preview
hugo server --source exampleSite --themesDir ../.. --theme "$(basename "$PWD")"

# Strict build check (fails on any warning)
hugo --source exampleSite --themesDir ../.. --theme "$(basename "$PWD")" --printPathWarnings --panicOnWarning
```

The example site has the theme toggle on. Prefix either command with `HUGO_PARAMS_ENABLETHEMETOGGLE=false` to test with it off.

For site-specific tweaks, prefer overriding theme layouts or `assets/css/variables.css` in your own site repository. For full repo layout and contributor notes, see [AGENTS.md](../AGENTS.md).
