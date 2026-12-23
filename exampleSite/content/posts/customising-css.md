+++
title = "Customising colours and light/dark mode"
date = "2026-12-10"
description = "How to override CSS custom properties in Hello Friend XT without Sass."
tags = ["css", "theming"]
categories = ["guides"]
[author]
  name = "Jane Doe"
+++

Hello Friend XT defines its palette as CSS custom properties in `assets/css/variables.css`.

## Overriding variables

To customise colours in your site, add a stylesheet via `params.customCSS` (or override `assets/css/variables.css` directly) and redefine the properties you want to change:

```css
:root {
  --dark-background: #1a1b1e;
  --dark-color: #d4d4dc;
  --light-background: #ffffff;
  --light-color: #222222;
}
```

## How theme switching works

- **Toggle off (default):** The theme follows the browser's `prefers-color-scheme` media query.
- **Toggle on (`enableThemeToggle = true`):** Clicking the header icon stores the choice in `localStorage` and sets `data-theme="dark"` or `data-theme="light"` on `<html>`.
