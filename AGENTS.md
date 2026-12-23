# Agent notes

Hugo theme, plain CSS and vanilla JS. There is no Sass, Node or package manager: do not add one. The minimum Hugo version is v0.158.0 (set in `hugo.toml`, needed for `css.Build`), and any edition works.

## Structure

| Path | Contents |
|---|---|
| `assets/css/` | Styles. `main.css` is the entry point, and its import order is the cascade order |
| `assets/css/variables.css` | Colours and sizes as custom properties |
| `assets/css/flag-icons.css` | Separate bundle, loaded only on translated pages |
| `assets/js/` | `main.js` (theme switching), `menu.js` (mobile menu), `prism.js` (vendored, do not edit) |
| `layouts/` | Templates in the Hugo v0.146+ layout: `_partials`, `_shortcodes`, `_markup` |
| `layouts/_partials/head.html` | Builds the CSS with `css.Build` |
| `layouts/_partials/javascript.html` | Concatenates, minifies and fingerprints the JS |
| `i18n/` | UI strings, one file per language |
| `exampleSite/` | Demo and test site |
| `.github/workflows/` | `ci.yml` checks `main` and `dev`, `pages.yml` publishes the demo from `dev` |
| `docs/` | User documentation for config, content, editing, icons and testing |

New stylesheets must be imported in `main.css`. New scripts must be added to the `slice` in `javascript.html`.

## Run and check

Run from the repo root. `--theme` makes the commands work whatever your checkout directory is called. You can drop it if the directory is named `hugo-theme-hello-friend-xt`, as in `exampleSite/config.toml`.

```bash
# Preview with live reload
hugo server --source exampleSite --themesDir ../.. --theme "$(basename "$PWD")"

# Check: must exit 0. Builds the demo, then the demo with every option on.
# Warnings, including deprecations, fail the build
make -C exampleSite check
```

The theme toggle is on in the example site. Prefix the preview command with `HUGO_PARAMS_ENABLETHEMETOGGLE=false` to turn it off.

CI runs the same check with the minimum and the latest Hugo, and pushes to `dev` publish the live demo (see `docs/testing.md`). When the minimum version changes, update `hugo.toml`, `.github/workflows/ci.yml`, `exampleSite/Makefile` and the docs that mention it.

There are no other automated tests, and do not add test scripts or tools. The build does not catch wrong menu URLs or missing images and audio. For visual changes, follow the browser checks in `docs/testing.md`.

A new feature needs an example in an `exampleSite` post, or an entry in `exampleSite/config.all-options.toml` if the demo leaves it off. Add it to the coverage table in `docs/testing.md`. Posts about Euler must cite sources you have opened and checked.

## Gotchas

### Theme switching

Every themed colour has to work in two modes:

- **Toggle off (default):** `data-theme` is never set. Only `@media (prefers-color-scheme: ...)` applies.
- **Toggle on (`params.enableThemeToggle`):** `main.js` sets `data-theme="dark|light"` on `<html>`, from `localStorage.theme` or else the OS preference. This must override the media queries.

So a themed rule needs a default, both media queries and both attribute selectors:

```css
.example {
  color: var(--light-color);

  @media (prefers-color-scheme: dark) { color: var(--dark-color); }
  @media (prefers-color-scheme: light) { color: var(--light-color); }
  [data-theme=dark] & { color: var(--dark-color); }
  [data-theme=light] & { color: var(--light-color); }
}
```

Clicking the toggle saves the choice and reloads the page.

### CSS nesting

- **Selector lists raise specificity.** Nesting under `button, .button, a.button` wraps the list in `:is()`, which gives every item the specificity of `a.button`. When the items differ in specificity, write the selectors out in full, as `buttons.css` does.
- **No Sass-style name building.** `&__inner` does not work. Write `.header__inner`.

### Breakpoints

Media queries cannot read `var()`. Write the values directly: `(max-width: 684px)` for phones, `(max-width: 900px)` for tablets. `--phoneWidth` and `--tabletWidth` in `variables.css` exist for JavaScript, so keep them in sync with the CSS.

## Workflow

- Work on `dev`, or on a branch from it. `main` is the default branch.
- `upstream-sync` mirrors the original theme. Never commit to it. Cherry-pick from it into `dev`.
- Update `CHANGELOG.md` for changes that affect users, and `README.md` or `docs/` when options change. Name each changelog heading with the UTC timestamp `## YYYY.MM.DD.HH.MM` (generated with `date -u +%Y.%m.%d.%H.%M`).
- Keep `README.md` short. Detailed documentation goes in `docs/`, and the README only summarises it and links there.
- Do not commit generated output (`public/`, `resources/`).
