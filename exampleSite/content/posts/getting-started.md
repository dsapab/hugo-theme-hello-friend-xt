+++
title = "Getting started with Hello Friend XT"
date = "2026-12-22"
description = "Install Hello Friend XT as a Hugo Module and configure a site in under five minutes."
tags = ["hugo", "theme", "setup"]
categories = ["guides"]
[author]
  name = "Jane Doe"
+++

Hello Friend XT requires **Hugo v0.158.0 or later** (any edition). Styles are plain CSS bundled by Hugo's built-in `css.Build`, so you do not need Hugo Extended, Dart Sass, or Node.

## Install as a Hugo Module

Initialise a module in your site repository and fetch the theme:

```bash
hugo mod init github.com/your-user/your-site
hugo mod get github.com/dsapab/hugo-theme-hello-friend-xt
```

Then import it in `hugo.toml`:

```toml
[module]
  [[module.imports]]
    path = "github.com/dsapab/hugo-theme-hello-friend-xt"
```

## Minimal configuration

```toml
baseURL = "https://example.com/"
title   = "My Blog"
locale  = "en-us"

[pagination]
  pagerSize = 10

[params]
  homeSubtitle      = "A simple and fast blog"
  enableThemeToggle = true
```

Run `hugo server` and open `http://localhost:1313` to preview your site.
