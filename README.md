# Hello Friend XT

An extended version (XT) of the [hello-friend-ng](https://github.com/rhazdon/hugo-theme-hello-friend-ng) theme for Hugo. Big thanks to [Djordje Atlialp](https://github.com/rhazdon) and all the original contributors for their work on `hello-friend-ng`.

Upstream is no longer actively maintained, so this repository was detached from the fork network and is now maintained independently here (with occasional cherry-picks if anything lands upstream). The repository has been updated to improve AI-assisted collaboration. Refer to [AGENTS.md](AGENTS.md) for repo structure, build commands, and CSS/theme-switching gotchas.

## Table of Contents

- [Features](#features)
- [Installation](#installation)
  - [Install as a Hugo Module](#install-as-a-hugo-module)
  - [Install locally](#install-locally)
  - [Install as a git submodule](#install-as-a-git-submodule)
- [Quick configuration](#quick-configuration)
- [Upgrading from SCSS](#upgrading-from-scss)
- [Documentation](#documentation)
- [Editing the theme](#editing-the-theme)
- [Changelog](CHANGELOG.md)
- [Licence](#licence)

---

## Features

- **Dark/light theming** following OS `prefers-color-scheme`, with an optional manual theme toggle
- [**Inter font**](https://rsms.me/inter/) by Rasmus Andersson, bundled and fingerprinted
- **Code highlighting** via [PrismJS](https://prismjs.com) and **Mermaid diagrams**
- **Plain CSS** bundled by Hugo's `css.Build` — no Sass, Node, or Hugo Extended required
- **Fully responsive** layout
- **Multi-language menu** with flag icons loaded only on translated pages
- **Audio support** in posts (thanks to [@talbotp](https://github.com/talbotp))
- **Social icons** and **sharing buttons**
- **Comments:** [Commento](https://commento.io), [Utterances](https://utteranc.es/), and Disqus
- **Analytics:** [Plausible](https://plausible.io) (thanks to [@Joffcom](https://github.com/Joffcom)) and Google Analytics

## Installation

> **Requires Hugo v0.158.0 or later.** Any edition works — styles are plain CSS bundled by Hugo's [`css.Build`](https://gohugo.io/functions/css/build/), so you don't need Hugo Extended, Dart Sass, or Node.

Choose one of the three installation methods:

1. [Install as a Hugo Module](#install-as-a-hugo-module) (**recommended**)
2. [Install locally](#install-locally)
3. [Install as a git submodule](#install-as-a-git-submodule)

### Install as a Hugo Module

This is the recommended approach as it uses Go modules for dependency management and keeps the theme cleanly decoupled from your site.

```bash
# If this is your first time using Hugo Modules in your site:
hugo mod init github.com/your-user/your-site

# Fetch the theme module
hugo mod get github.com/dsapab/hugo-theme-hello-friend-xt
```

Add the module import to your site's `config.toml` / `hugo.toml`:

```toml
[module]
  [[module.imports]]
    path = "github.com/dsapab/hugo-theme-hello-friend-xt"
```

To update the theme later:

```bash
hugo mod get -u
```

> If Hugo reports `module "hello-friend" not found`, remove `theme = "..."` from your site config when using Hugo Modules.

### Install locally

```bash
git clone https://github.com/dsapab/hugo-theme-hello-friend-xt.git themes/hello-friend-xt
```

Useful for local development or integrating the theme directly into your site repository.

### Install as a git submodule

```bash
git submodule add -f https://github.com/dsapab/hugo-theme-hello-friend-xt.git themes/hello-friend-xt
```

Submodules require extra steps to keep in sync; prefer [Hugo Modules](#install-as-a-hugo-module) if you want the theme decoupled.

## Quick configuration

Minimal `hugo.toml` / `config.toml` snippet:

```toml
baseURL = "https://example.com/"
title   = "My Blog"
locale  = "en-us"
# Omit `theme` when installing as a Hugo Module
theme   = "hello-friend-xt"

[pagination]
  pagerSize = 10

[params]
  homeSubtitle = "A simple and beautiful blog"
```

See [docs/config.md](docs/config.md) for the full configuration example, or [`exampleSite/config.toml`](exampleSite/config.toml) for every available option.

## Upgrading from SCSS

Since commit `500ed9d` (Hugo v0.170+ support), the theme replaced its SCSS sources with plain CSS in `assets/css/` bundled by Hugo's `css.Build`.

- **Style overrides:** Any site override under `assets/scss/` (for example, `assets/scss/_variables.scss`) will silently stop taking effect. Override `assets/css/variables.css` instead, or override the CSS custom properties in `:root` via `params.customCSS`:

  ```css
  :root {
    --dark-background: #1a1b1e;
    --light-color: #111;
  }
  ```

- **Custom head partial:** Layouts moved to Hugo's v0.146+ directory structure. If your site used `layouts/partials/extra-head.html`, move it to `layouts/_partials/extra-head.html`.

## Documentation

Browse the full documentation index in [docs/README.md](docs/README.md):

- [Configuration](docs/config.md) — full `config.toml` example and theme options
- [Content features](docs/content-features.md) — `image` shortcode, code highlighting, Mermaid diagrams, audio, cover images, and social icons
- [Favicons](docs/favicons.md) — optional favicon files for `static/`
- [Social icons](docs/svgs.md) — exact list of supported icon names

## Editing the theme

Just edit it — no Node, Sass, or external build tools are needed.

Styles live in `assets/css/` as plain CSS with native nesting (`main.css` imports the rest in cascade order, and `css.Build` bundles, minifies, and fingerprints them). Key points:

- Colours and sizes are CSS custom properties in `assets/css/variables.css`. Breakpoints are written directly in each `@media` query (`max-width: 684px` for phones, `900px` for tablets) since media queries cannot read `var()`.
- Native nesting supports `&.class`, `&:hover`, `[data-theme=dark] &`, and nested `@media`, but not Sass-style name building (`&__inner`).
- Nesting under a mixed selector list wraps it in `:is()`, which takes the highest specificity in the list — that is why `assets/css/buttons.css` writes out `button`, `.button`, and `a.button` separately.
- For site-specific tweaks, prefer overriding theme layouts or `assets/css/variables.css` in your own site repository.

For full repository structure, example site commands, and theme-switching details, see [AGENTS.md](AGENTS.md).

## Licence

The theme is released under the [MIT License](LICENSE.md). Check the [original theme licence](https://github.com/rhazdon/hugo-theme-hello-friend-ng/blob/master/LICENSE.md) for additional licensing information.
