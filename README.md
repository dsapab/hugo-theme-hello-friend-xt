# Hello Friend XT

<p align="center">
  <a href="https://github.com/dsapab/hugo-theme-hello-friend-xt/actions/workflows/ci.yml?query=branch%3Amain"><img alt="CI on main" src="https://img.shields.io/github/actions/workflow/status/dsapab/hugo-theme-hello-friend-xt/ci.yml?branch=main&amp;label=main&amp;logo=github"></a>
  <a href="https://github.com/dsapab/hugo-theme-hello-friend-xt/actions/workflows/ci.yml?query=branch%3Adev"><img alt="CI on dev" src="https://img.shields.io/github/actions/workflow/status/dsapab/hugo-theme-hello-friend-xt/ci.yml?branch=dev&amp;label=dev&amp;logo=github"></a>
  <a href="https://themedemo.pingpablo.com/"><img alt="Live demo" src="https://github.com/dsapab/hugo-theme-hello-friend-xt/actions/workflows/pages.yml/badge.svg?branch=dev"></a>
  <a href="#installation"><img alt="Minimum Hugo version" src="https://img.shields.io/badge/dynamic/toml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fdsapab%2Fhugo-theme-hello-friend-xt%2Fmain%2Fhugo.toml&amp;query=%24.module.hugoVersion.min&amp;label=Hugo&amp;prefix=%E2%89%A5%20v"></a>
  <a href="LICENSE.md"><img alt="Licence: MIT" src="https://img.shields.io/badge/licence-MIT-blue"></a>
</p>

![A paint-splattered robot painting the GoHugo.io logo and the Hugo gopher on a canvas](docs/images/cover.jpeg)

An extended version (XT) of the [hello-friend-ng](https://github.com/rhazdon/hugo-theme-hello-friend-ng) theme for Hugo. Big thanks to [Djordje Atlialp](https://github.com/rhazdon) and all the original contributors for their work on [hugo-theme-hello-friend](https://github.com/panr/hugo-theme-hello-friend).

Upstream is no longer actively maintained, so this repository was detached from the fork network and is now maintained independently here (with occasional cherry-picks if anything lands upstream). The repository has been updated to improve AI-assisted collaboration. Refer to [AGENTS.md](AGENTS.md) for repo structure, build commands, and CSS/theme-switching gotchas.

<h2 align="center">Live demo: <a href="https://themedemo.pingpablo.com/">themedemo.pingpablo.com</a></h2>

## Table of Contents

- [Features](#features)
- [Installation](#installation)
  - [Install as a Hugo Module](#install-as-a-hugo-module)
  - [Install locally](#install-locally)
  - [Install as a git submodule](#install-as-a-git-submodule)
- [Quick configuration](#quick-configuration)
- [Upgrading from SCSS](#upgrading-from-scss)
- [Documentation](#documentation)
- [Testing](#testing)
- [Changelog](CHANGELOG.md)
- [Licence](#licence)

## Features

- Dark and light theming following OS `prefers-color-scheme`, with an optional manual toggle
- [Inter font](https://rsms.me/inter/) by Rasmus Andersson, bundled and fingerprinted
- Code highlighting at build time with [Chroma](https://gohugo.io/content-management/syntax-highlighting/), without JavaScript, and Mermaid diagrams
- LaTeX equations rendered as MathML at build time, with no JavaScript
- Plain CSS bundled by Hugo's `css.Build` (no Sass, Node, or Hugo Extended required)
- Responsive layout
- Multi-language menu with flag icons loaded only on translated pages
- Audio support in posts (thanks to [@talbotp](https://github.com/talbotp))
- Social icons (100 built-in) and sharing buttons
- Comments via [Utterances](https://utteranc.es/) and Disqus
- Analytics via [Plausible](https://plausible.io) (thanks to [@Joffcom](https://github.com/Joffcom)) and Google Analytics

## Installation

> Requires Hugo v0.158.0 or later. Any edition works. Styles are plain CSS bundled by Hugo's [`css.Build`](https://gohugo.io/functions/css/build/), so you do not need Hugo Extended, Dart Sass, or Node.

Choose one of the three installation methods:

1. [Install as a Hugo Module](#install-as-a-hugo-module) (recommended)
2. [Install locally](#install-locally)
3. [Install as a git submodule](#install-as-a-git-submodule)

### Install as a Hugo Module

This is the recommended approach. It uses Go modules for dependency management and keeps the theme decoupled from your site.

```bash
# If this is your first time using Hugo Modules in your site:
hugo mod init github.com/your-user/your-site

# Fetch the theme module
hugo mod get github.com/dsapab/hugo-theme-hello-friend-xt
```

Add the module import to your site's `config.toml` or `hugo.toml`:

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

Submodules require extra steps to keep in sync. Prefer [Hugo Modules](#install-as-a-hugo-module) if you want the theme decoupled.

## Quick configuration

Minimal `hugo.toml` or `config.toml` snippet:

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

- Style overrides under `assets/scss/` (such as `assets/scss/_variables.scss`) silently stop taking effect. Override `assets/css/variables.css` instead, or override the CSS custom properties in `:root` via `params.customCSS`:

  ```css
  :root {
    --dark-background: #1a1b1e;
    --light-color: #111;
  }
  ```

- Layouts moved to Hugo's v0.146+ directory structure. If your site used `layouts/partials/extra-head.html`, move it to `layouts/_partials/extra-head.html`.

## Documentation

Browse the documentation index in [docs/README.md](docs/README.md):

- [Configuration](docs/config.md): full `config.toml` example and theme options
- [Content features](docs/content-features.md): `image` shortcode, code highlighting, Mermaid diagrams, equations, audio, cover images, and social icons
- [Editing the theme](docs/editing.md): CSS structure, `css.Build`, theme switching, and local preview commands
- [Favicons](docs/favicons.md): optional favicon files for `static/`
- [Social icons](docs/svgs.md): exact list of the 100 supported icon names
- [Testing](docs/testing.md): what the example site tests, feature coverage, and browser checks

## Testing

The [example site](exampleSite/) is also the theme's test site. Run `make check` in `exampleSite/` to build it with warnings treated as errors. [docs/testing.md](docs/testing.md) covers what that catches, which post shows each feature and what to check in a browser.

## Licence

The theme is released under the [MIT License](LICENSE.md). Check the [original theme licence](https://github.com/rhazdon/hugo-theme-hello-friend-ng/blob/master/LICENSE.md) for additional licensing information. The bundled fonts and libraries keep their own licences, listed in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
