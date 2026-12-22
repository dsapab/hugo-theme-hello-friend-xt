# CHANGELOG

## 2026.12.22

- Detach repository from the `hello-friend-ng` fork network, rename default branch from `master` to `main`, reset `dev`, and add an `upstream-sync` mirror branch
- Add `AGENTS.md` with repo structure, build commands, and CSS/theme-switching gotchas for coding agents
- Reorganise `README.md` into a lean getting-started guide with linkable installation subsections and an Upgrading from SCSS section
- Add `docs/README.md` index, `docs/content-features.md`, and `docs/editing.md`
- Replace the obsolete `docs/config.md` (`paginate` stub) with the full configuration example
- Regenerate `docs/svgs.md` from `layouts/_partials/svg.html` with all 100 exact, case-sensitive icon names, and note in `docs/favicons.md` that every favicon file is optional

## 2026.12.12.22.34

- Support Hugo v0.170.0 and later, which removed LibSass and the extended edition. The theme now needs Hugo v0.158.0 or later, in any edition
- Replace the SCSS sources with plain CSS in `assets/css/`, bundled by Hugo's native `css.Build`: no Sass, Node or Hugo Extended needed
- Convert Sass variables to CSS custom properties in `variables.css`, and Sass-only nesting (`&__inner`, `&-title`) to full selectors
- Write out the `button`, `.button` and `a.button` rules separately, so nesting doesn't raise their specificity through `:is()` and change the dark mode cascade
- Fix the scrollbar thumb hover color, which nested CSS can't express under a pseudo-element
- Fix the ambiguous `@import "main"` in the old SCSS entry point, which Dart Sass rejects
- Move the flag icons out of the main stylesheet into their own bundle, loaded only on translated pages. The main stylesheet drops from 53.8 KB to 28.5 KB
- Move the Inter fonts into `assets/fonts` so they're published with fingerprinted names, and drop the legacy `.woff` fallbacks
- Remove the unused `static/css/flag-icons.min.css`
- Move layouts to Hugo's current template structure (`_partials`, `_shortcodes`, `_markup`, `home.html`, no `_default`)
- Replace `_internal` templates with Hugo's embedded partials (schema, Twitter cards, Open Graph, Google Analytics, Disqus)
- Fix builds for translated posts, which failed on `.Site.Data` (removed in Hugo v0.156.0). Use `hugo.Data` instead
- Replace deprecated `.Params.Description` with `.Description`, and `.Site.LanguageCode` with `.Site.Language.Locale` in the RSS template
- Fix the `extra-head.html` hook lookup for the new `_partials` folder
- Only link favicon files the site actually provides. Sites without `site.webmanifest` no longer get a 404 in the browser console on every page load
- Add `go.mod` and a theme `hugo.toml` declaring the minimum Hugo version, and drop `min_version` from `theme.toml`
- Use `locale` instead of the deprecated `languageCode` in the example site and README
- Document the CSS setup and its gotchas for Sass users in the README

## 2026.01.24.15.36

- Sync with upstream [hello-friend-ng](https://github.com/rhazdon/hugo-theme-hello-friend-ng) up to November 2025
- Disable the old Google Analytics hook, broken on newer Hugo. The upstream merge restored it in its working form, which only renders when `services.googleAnalytics.ID` is set
- Improve `.gitignore`
- Update the theme repository URL in the README
