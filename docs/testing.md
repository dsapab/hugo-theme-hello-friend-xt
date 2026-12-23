# Testing

The [example site](../exampleSite/) is also the theme's test site. Testing needs only Hugo.

```bash
cd exampleSite
make check   # both strict builds
make serve   # preview for the browser checks
```

`make check` builds the site twice and fails on any error or warning. The first build uses the demo's own config. The second adds [`config.all-options.toml`](../exampleSite/config.all-options.toml), which turns on everything the demo leaves off.

This catches template errors, deprecated Hugo features, clashing paths, invalid LaTeX and broken `ref` links. It does **not** catch a wrong menu URL, a missing image or audio file, or anything that looks wrong, so check those in a browser.

## What covers each feature

| Feature | Where |
|---|---|
| Mermaid, cover image and caption | [Königsberg bridges](../exampleSite/content/posts/konigsberg-bridges.md) |
| Table of contents, footnotes, block and inline equations | [Basel problem](../exampleSite/content/posts/basel-problem.md) |
| Links between posts with `ref` | [Euler's identity](../exampleSite/content/posts/eulers-identity.md) |
| Code highlighting | [Euler's method](../exampleSite/content/posts/eulers-method.md), [Getting started](../exampleSite/content/posts/getting-started.md) |
| `image` shortcode (left, centre, right, `style`) | [Corners, edges and faces](../exampleSite/content/posts/polyhedron-formula.md) |
| Audio player | [Musical intervals](../exampleSite/content/posts/theory-of-music.md) |
| Blockquotes, nested lists, emoji | [Letters to a princess](../exampleSite/content/posts/letters-to-a-princess.md) |
| Pagination and year groups | Posts list (3 pages in English, 2 in Italian) |
| Languages and flags | Four posts are also in Italian. The rest show a page without translations |
| Submenu and plain pages | About |
| Theme toggle, sharing buttons, social icons, reading time | On across the demo |
| Disqus, Utterances, Google Analytics, Plausible, portrait, background image, git info, custom CSS and JS | `config.all-options.toml`, build only |

## Browser checks

- Light and dark mode, with the theme toggle on and off (`HUGO_PARAMS_ENABLETHEMETOGGLE=false make serve`)
- Widths around 375, 684, 900 and 1280px
- Menu and submenu links, opened from a post in each language
- No 404s for images or audio in the network tab, and the audio plays
- Equations and Mermaid diagrams are readable in both modes
