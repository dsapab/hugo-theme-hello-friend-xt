# Hello Friend XT

![A paint-splattered robot painting the GoHugo.io logo and the Hugo gopher on a canvas](docs/images/cover.jpeg)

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
- [Testing](#testing)
- [Changelog](CHANGELOG.md)
- [Licence](#licence)

---

## Features

- Dark and light theming following OS `prefers-color-scheme`, with an optional manual toggle
- [Inter font](https://rsms.me/inter/) by Rasmus Andersson, bundled and fingerprinted
- Code highlighting via [PrismJS](https://prismjs.com) and Mermaid diagrams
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

## Testing

The [example site](exampleSite/) is also the theme's test site. Testing needs only Hugo.

```bash
cd exampleSite
make check   # both strict builds
make serve   # preview for the browser checks
```

`make check` builds the site twice and fails on any error or warning. The first build uses the demo's own config. The second adds [`config.all-options.toml`](exampleSite/config.all-options.toml), which turns on everything the demo leaves off.

This catches template errors, deprecated Hugo features, clashing paths, invalid LaTeX and broken `ref` links. It does **not** catch a wrong menu URL, a missing image or audio file, or anything that looks wrong, so check those in a browser.

### What covers each feature

| Feature | Where |
|---|---|
| Mermaid, cover image and caption | [Königsberg bridges](exampleSite/content/posts/konigsberg-bridges.md) |
| Table of contents, footnotes, block and inline equations | [Basel problem](exampleSite/content/posts/basel-problem.md) |
| Links between posts with `ref` | [Euler's identity](exampleSite/content/posts/eulers-identity.md) |
| Code highlighting | [Euler's method](exampleSite/content/posts/eulers-method.md), [Getting started](exampleSite/content/posts/getting-started.md) |
| `image` shortcode (left, centre, right, `style`) | [Corners, edges and faces](exampleSite/content/posts/polyhedron-formula.md) |
| Audio player | [Musical intervals](exampleSite/content/posts/theory-of-music.md) |
| Blockquotes, nested lists, emoji | [Letters to a princess](exampleSite/content/posts/letters-to-a-princess.md) |
| Pagination and year groups | Posts list (3 pages in English, 2 in Italian) |
| Languages and flags | Four posts are also in Italian. The rest show a page without translations |
| Submenu and plain pages | About |
| Theme toggle, sharing buttons, social icons, reading time | On across the demo |
| Disqus, Utterances, Google Analytics, Plausible, portrait, background image, git info, custom CSS and JS | `config.all-options.toml`, build only |

### Browser checks

- Light and dark mode, with the theme toggle on and off (`HUGO_PARAMS_ENABLETHEMETOGGLE=false make serve`)
- Widths around 375, 684, 900 and 1280px
- Menu and submenu links, opened from a post in each language
- No 404s for images or audio in the network tab, and the audio plays
- Equations and Mermaid diagrams are readable in both modes

## Licence

The theme is released under the [MIT License](LICENSE.md). Check the [original theme licence](https://github.com/rhazdon/hugo-theme-hello-friend-ng/blob/master/LICENSE.md) for additional licensing information.
