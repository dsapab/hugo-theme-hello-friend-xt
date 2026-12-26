# Testing

The [example site](../exampleSite/) is also the theme's test site. Testing needs only Hugo.

```bash
cd exampleSite
make check   # both strict builds
make serve   # preview for the browser checks
```

`make check` builds the site twice and fails on any error or warning. The first build uses the demo's own config. The second adds [`config.all-options.toml`](../exampleSite/config.all-options.toml), which turns on everything the demo leaves off.

This catches template errors, deprecated Hugo features, clashing paths, invalid LaTeX and broken `ref` links. It does **not** catch a wrong menu URL, a missing image or audio file, or anything that looks wrong, so check those in a browser.

## Continuous integration

GitHub Actions runs the same `make` targets, so you can reproduce a failure locally.

| Workflow | Runs on | Does |
|---|---|---|
| [CI](../.github/workflows/ci.yml) | Pushes and pull requests to `main` and `dev` | `make check` with Hugo v0.158.0, the minimum supported version, and with the latest release |
| [Demo](../.github/workflows/pages.yml) | Pushes to `dev` | `make check` with the latest Hugo, then publishes the [live demo](https://themedemo.pingpablo.com/) |

The live demo always shows `dev`, not `main`. If the check fails, the previous demo stays online.

A new Hugo release can break the "latest" build without any change in this repository. That is deliberate, because it shows what users will hit when they update.

## What covers each feature

| Feature | Where |
|---|---|
| Mermaid, cover image and caption | [Königsberg bridges](../exampleSite/content/posts/konigsberg-bridges.md) |
| Table of contents, footnotes, block and inline equations | [Basel problem](../exampleSite/content/posts/basel-problem.md) |
| Links between posts with `ref` | [Euler's identity](../exampleSite/content/posts/eulers-identity.md) |
| Code highlighting, line numbers and a highlighted line | [Euler's method](../exampleSite/content/posts/eulers-method.md) |
| Code highlighting in other languages | [Getting started](../exampleSite/content/posts/getting-started.md) |
| `image` shortcode (left, centre, right, `style`) | [Corners, edges and faces](../exampleSite/content/posts/polyhedron-formula.md) |
| Audio player | [Musical intervals](../exampleSite/content/posts/theory-of-music.md) |
| Blockquotes, nested lists, emoji | [Letters to a princess](../exampleSite/content/posts/letters-to-a-princess.md) |
| Pagination and year groups | Posts list (3 pages in English, 2 in Italian) |
| Languages and flags | Four posts are also in Italian. The rest show a page without translations |
| Submenu and plain pages | About |
| Theme toggle, sticky header, sharing buttons, social icons, reading time | On across the demo |
| Disqus, Utterances, Google Analytics, Plausible, portrait, background image, git info, custom CSS and JS | `config.all-options.toml`, build only |

## Browser checks

- Light and dark mode, with the theme toggle on and off (`HUGO_PARAMS_ENABLETHEMETOGGLE=false make serve`)
- Sticky header, on by default in the demo (`HUGO_PARAMS_STICKYHEADER=false make serve` turns it off): table of contents and footnote links stop below the header, and the mobile menu opens while scrolled
- Widths around 375, 684, 900 and 1280px
- Menu and submenu links, opened from a post in each language
- No 404s for images or audio in the network tab, and the audio plays
- Code blocks, equations and Mermaid diagrams are readable in both modes
- Long lines of code scroll inside their block, and hovering over a block shows its language
