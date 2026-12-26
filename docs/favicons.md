# Favicons

Use [RealFaviconGenerator](https://realfavicongenerator.net/) to generate favicon files and place them in your site's `static/` folder:

- `android-chrome-192x192.png`
- `android-chrome-512x512.png`
- `apple-touch-icon.png`
- `favicon-16x16.png`
- `favicon-32x32.png`
- `favicon.ico`
- `mstile-150x150.png`
- `safari-pinned-tab.svg`
- `site.webmanifest`

Every file is optional. The theme only emits `<link>` and `<meta>` tags for favicon files that exist in your site.

Set the colours in your site config. The two `<meta>` tags are left out if they have no colour:

```toml
[params.favicon.color]
  mask          = "#1b1c1d" # Safari pinned tab, used with safari-pinned-tab.svg
  msapplication = "#1b1c1d" # Windows tile
  theme         = "#1b1c1d" # Browser interface. params.themeColor overrides it
```
