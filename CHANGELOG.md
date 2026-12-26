# CHANGELOG

## 2026.12.26.01.00

- Add `params.stickyHeader`, off by default, which keeps the header visible while scrolling. Anchor links stop below the header. If your header is taller than usual, raise the `--sticky-header-offset` CSS custom property
- **Privacy:** `comments: false` in a post's front matter now turns off both Disqus and Utterances. Before, Disqus ignored the unquoted value and Utterances ignored the setting. **Posts that already set it lose their comments:** remove the line to keep them
- Fix inline code, which had no background or padding
- Fix the colours in `params.favicon.color`, which were ignored. Colour tags without a value are no longer printed
- Remove the obsolete `X-UA-Compatible` and `noodp` meta tags, `shrink-to-fit`, and `font-display` outside `@font-face`
- Point `theme.toml` at this repository, and add `SECURITY.md` with how to report a vulnerability
- **Breaking:** replace PrismJS with Chroma, Hugo's built-in highlighter, which colours code at build time. The JavaScript on every page drops from 183.8 KB to 2.0 KB (63.8 KB to 0.8 KB gzipped). Sites need no config change, but `.token` styles, `window.Prism`, the `line-numbers` class and `data-line` no longer work, code in raw HTML is no longer coloured, and `assets/js/prism.js` and `assets/css/prism.css` are gone. See [Migrating from Prism](docs/content-features.md#migrating-from-prism)
- Code blocks now follow light and dark mode instead of always being dark. Their colours are CSS custom properties
- Style line numbers and highlighted lines, which come from Hugo's own `linenos` and `hl_lines` options
- Fix blocks without a language, and Mermaid diagrams, which had no background when the theme toggle was off
- **Security:** escape the contents of `mermaid` code blocks. Raw HTML in a diagram, including `<script>`, reached the page and the RSS feed even when Goldmark's `unsafe` option was off. Diagrams that use `<br/>` in labels still work
- **Security:** pin Mermaid to 13.0.0. Pages with a diagram used to load whatever version was published last
- Fix the RSS `<link>` in the page head, which broke when the site title contained double quotes
- Update the Inter fonts from 3.19 to 4.1. The file names and weights are the same, but some letter shapes and spacing change slightly
- Fix the Ukrainian flag, which pointed to a file that doesn't exist, and add the missing flag for Lombard
- Add `THIRD_PARTY_LICENSES.md` with the licences of the bundled libraries, and the Inter licence next to its fonts. `AGENTS.md` now lists every external library with its version and how to verify it
- Remove the unused `.eslintrc.yml`, and update the `extra-head.html` path in `.gitignore` to the `_partials` folder

## 2026.12.23.23.05

- Add equations: LaTeX becomes MathML at build time, with no JavaScript or CDN. Sites opt in with Goldmark's passthrough extension (see [Content features](docs/content-features.md#equations)). **Sites that already enable passthrough for client-side KaTeX or MathJax now get MathML instead.** The docs show how to keep the old behaviour
- Fix the audio player, which printed a broken `src` when `audio` was a list. A plain string still works on sites without the `series` taxonomy, but the docs now use a list because Hugo's Open Graph template needs one
- Audio paths without a leading slash now work, so the player finds its files on sites hosted in a subfolder. Paths that start with `/` behave as before. The docs now recommend `cover`, `images` and `audio` paths without the leading slash
- Fix submenu links, which were relative to the current page and ignored the language. They now go through `relLangURL`, like the top-level menu items
- Fix the `author` meta tag for posts that define `author` as a table with a `name`
- Fix Mermaid diagrams, which used light colours in dark mode until the visitor clicked the theme toggle
- Fix tables that made pages scroll sideways on phones. Wide tables now scroll on their own
- Remove `images = [""]` from the example configuration. It set the social sharing image to the site's base URL
- Rebuild `exampleSite/` around posts about Leonhard Euler, with sources. They now cover pagination, the `image` shortcode, covers, audio, tables of contents, `series` and equations. Italian replaces French as the second language
- `make check` in `exampleSite/` also builds with `config.all-options.toml`, which turns on comments, analytics and the other options the demo leaves off
- Add CI on `main` and `dev`, with the minimum supported Hugo and the latest release, and publish the example site from `dev` as a [live demo](https://themedemo.pingpablo.com/)
- Move the testing details from the README to [docs/testing.md](docs/testing.md), and add badges and a link to the live demo to the README
- Point `CONTRIBUTING.md` at this repository instead of upstream, with pull requests against `dev`

## 2026.12.23.02.39

- Detach repository from the `hello-friend-ng` fork network, rename default branch from `master` to `main`, reset `dev`, and add an `upstream-sync` mirror branch
- **Breaking:** remove Commento support. Sites that set `params.commento.url`, including self-hosted ones, lose their comments when they update. To keep Commento, copy `layouts/posts/single.html` into your site and add the embed code back. The hosted service at commento.io has been offline since December 2025 (see [Disfora](https://disfora.com/commento-alternative)), and the code has been unmaintained since February 2021 (see the last commit on [GitLab](https://gitlab.com/commento/commento) and the [GitHub mirror](https://github.com/adtac/commento)). The maintained successor is [Comentario](https://gitlab.com/comentario/comentario). Keep Utterances ([utterance/utterances](https://github.com/utterance/utterances)), dormant since August 2024 but still operational
- Add `AGENTS.md` with repo structure, build commands, and CSS/theme-switching gotchas for coding agents
- Reorganise `README.md` into a lean getting-started guide with linkable installation subsections and an Upgrading from SCSS section
- Add `docs/README.md` index, `docs/content-features.md`, and `docs/editing.md`
- Replace the obsolete `docs/config.md` (`paginate` stub) with the full configuration example
- Regenerate `docs/svgs.md` from `layouts/_partials/svg.html` with all 100 exact, case-sensitive icon names, and note in `docs/favicons.md` that every favicon file is optional
- Refresh `exampleSite/`: fix `theme` name and remove dead pre-Goldmark settings in `config.toml`, enable theme toggle, fix `/about/` page collision (`about/_index.md`), replace the 2014 boilerplate posts with 2026 EN/FR demo posts, remove stale committed `resources/`, and add `exampleSite/Makefile` and `exampleSite/README.md`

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
