# Agent notes

Hugo theme, plain CSS and vanilla JS. There is no Sass, Node or package manager: do not add one. The minimum Hugo version is v0.158.0 (set in `hugo.toml`, needed for `css.Build`), and any edition works.

## Structure

| Path | Contents |
|---|---|
| `assets/css/` | Styles. `main.css` is the entry point, and its import order is the cascade order |
| `assets/css/variables.css` | Colours and sizes as custom properties |
| `assets/css/chroma.css` | Code block styles and syntax colours, for the classes Chroma prints |
| `assets/css/flag-icons.css` | Separate bundle, loaded only on translated pages |
| `assets/js/` | `main.js` (theme switching), `menu.js` (mobile menu) |
| `layouts/` | Templates in the Hugo v0.146+ layout: `_partials`, `_shortcodes`, `_markup` |
| `layouts/posts/single.html` | Post page: cover, audio, table of contents, sharing, comments. `layouts/single.html` is for plain pages |
| `layouts/_partials/head.html` | Builds the CSS with `css.Build` |
| `layouts/_partials/javascript.html` | Concatenates, minifies and fingerprints the JS |
| `i18n/` | UI strings, one file per language |
| `data/langFlags.yaml` | Maps each language to its flag in `static/flags/` |
| `THIRD_PARTY_LICENSES.md` | Licences of the bundled libraries |
| `archetypes/` | Front matter for `hugo new` |
| `images/` | Screenshots in the format the Hugo themes site expects |
| `exampleSite/` | Demo and test site |
| `.github/workflows/` | `ci.yml` checks `main` and `dev`, `pages.yml` publishes the demo from `dev` |
| `docs/` | User documentation for config, content, editing, icons and testing |

New stylesheets must be imported in `main.css`. New scripts must be added to the `slice` in `javascript.html`.

## Run and check

Run from the repo root. `--theme` makes the commands work whatever your checkout directory is called. You can drop it if the directory is named `hugo-theme-hello-friend-xt`, as in `exampleSite/config.toml`.

```bash
# Preview with live reload
hugo server --source exampleSite --themesDir ../.. --theme "$(basename "$PWD")"

# Check: must exit 0. Builds the demo, then the demo with every option on.
# Warnings, including deprecations, fail the build
make -C exampleSite check
```

The theme toggle is on in the example site. Prefix the preview command with `HUGO_PARAMS_ENABLETHEMETOGGLE=false` to turn it off.

Your local check only covers the Hugo you have installed, so don't use template features newer than the minimum version. CI runs the same check with the minimum and the latest Hugo, and pushes to `dev` publish the live demo (see `docs/testing.md`). When the minimum version changes, update `hugo.toml`, `.github/workflows/ci.yml`, `exampleSite/Makefile` and the docs that mention it.

There are no other automated tests, and do not add test scripts or tools. The build does not catch wrong menu URLs or missing images and audio. For visual changes, follow the browser checks in `docs/testing.md`.

A new feature needs an example in an `exampleSite` post, or an entry in `exampleSite/config.all-options.toml` if the demo leaves it off. Add it to the coverage table in `docs/testing.md`. Posts about Euler must cite sources you have opened and checked.

## External libraries and tools

No package manager tracks these, so check them by hand. **The files in the repo win over this table.** Before you rely on a version or update one, confirm it with the "Real version" column, and correct the table if it is wrong.

| Dependency | Version | Where | Real version | Latest |
|---|---|---|---|---|
| Inter (font) | 4.1 | `assets/fonts/` | Compare hashes, see below | [rsms/inter](https://github.com/rsms/inter/releases) |
| flag-icons | 6.7.0 | `static/flags/`, `assets/css/flag-icons.css` | Compare hashes, see below | [lipis/flag-icons](https://github.com/lipis/flag-icons/releases) |
| normalize.css | 8.0.1, plus theme edits | `assets/css/normalize.css` | First line of the file | [npm](https://www.npmjs.com/package/normalize.css) |
| Mermaid | 13.0.0 | Loaded from jsDelivr | Import URL in `layouts/_partials/javascript.html` | [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid/releases) |
| Hugo | v0.158.0 minimum | Not bundled | `min` in `hugo.toml` | [gohugoio/hugo](https://github.com/gohugoio/hugo/releases) |
| GitHub Actions | Major version tags, on purpose | `.github/workflows/` | `uses:` lines | Each action's releases |

Inter and flag-icons carry no readable version. The fonts and SVGs are unmodified, so their Git hashes match the upstream release they came from. Each pair below prints the same hash twice when the version is right:

```bash
git hash-object assets/fonts/Inter-Regular.woff2
curl -fsSL https://raw.githubusercontent.com/rsms/inter/v4.1/docs/font-files/Inter-Regular.woff2 | git hash-object --stdin

# The whole folder, as last committed: many flags are identical across releases, so one file proves nothing
git rev-parse HEAD:static/flags
gh api repos/lipis/flag-icons/git/trees/v6.7.0 --jq '.tree[] | select(.path == "flags").sha'
```

When you update one:

- Check its security advisories, and replace all of its files from the same release.
- Update this table and `CHANGELOG.md`, and `THIRD_PARTY_LICENSES.md` if the licence or file paths changed.
- Run `make -C exampleSite check`, then the browser checks in `docs/testing.md`.

## Gotchas

### Theme switching

Every themed colour has to work in two modes:

- **Toggle off (default):** `data-theme` is never set. Only `@media (prefers-color-scheme: ...)` applies.
- **Toggle on (`params.enableThemeToggle`):** `main.js` sets `data-theme="dark|light"` on `<html>`, from `localStorage.theme` or else the OS preference. This must override the media queries.

So a themed rule needs a default, both media queries and both attribute selectors:

```css
.example {
  color: var(--light-color);

  @media (prefers-color-scheme: dark) { color: var(--dark-color); }
  @media (prefers-color-scheme: light) { color: var(--light-color); }
  [data-theme=dark] & { color: var(--dark-color); }
  [data-theme=light] & { color: var(--light-color); }
}
```

Clicking the toggle saves the choice and reloads the page.

### CSS nesting

- **Selector lists raise specificity.** Nesting under `button, .button, a.button` wraps the list in `:is()`, which gives every item the specificity of `a.button`. When the items differ in specificity, write the selectors out in full, as `buttons.css` does.
- **No Sass-style name building.** `&__inner` does not work. Write `.header__inner`.

### Code highlighting

Hugo ignores a theme's `markup` settings unless the site opts in, so `noClasses = false` in the theme's `hugo.toml` does nothing. `_markup/render-codeblock.html` and `_shortcodes/highlight.html` pass the option instead. Keep both, or code blocks go back to inline colours that ignore the theme.

### Breakpoints

Media queries cannot read `var()`. Write the values directly: `(max-width: 684px)` for phones, `(max-width: 900px)` for tablets. `--phoneWidth` and `--tabletWidth` in `variables.css` exist for JavaScript, so keep them in sync with the CSS.

### JavaScript

- **One shared scope.** The scripts are concatenated into one classic script, not modules. A top-level `const` name used in two files fails the build with "identifier has already been declared".
- **`window.onload` is taken.** `menu.js` assigns it, so use `addEventListener` for anything new.

### URLs

The site may live in a subfolder or have a language prefix, so new templates must not print a path from the config or front matter as it is.

- Menu links go through `relLangURL`.
- Images and other files go through `absURL`, which drops the subfolder if the value starts with `/`. Write `img/x.png`, not `/img/x.png`, in examples and docs.

### Menus and translations

- Top-level menu items are sorted by `identifier`, not `weight`. Submenu items use `weight`.
- Add a new UI string to `i18n/en.toml` first. Languages without it fall back to the site's default language. A key missing there too prints nothing, and the build still passes.
- A new language needs an `i18n/` file and an entry in `data/langFlags.yaml`.

### Sites depend on these names

Sites override the theme's templates by path and set its `params`. Renaming or removing a template, a param, a CSS custom property or a class can break them without an error. Avoid it, or mark it **Breaking:** in the changelog and say how to migrate.

## Workflow

`dev` and `main` are the two permanent branches. `dev` holds the latest work and publishes the live demo. `main` is the default branch and holds what has been released.

1. **For each change:** branch from `dev`, open a PR into `dev`, choose **Squash and merge**, then delete the branch. `dev` gets one commit per change.
2. **For each release:** open a PR from `dev` into `main` and choose **Create a merge commit**. Never squash this one: the branches would drift apart, and the next release would list the old commits again.
3. **Right after the release:** bring `dev` level with `main`. This never needs a force-push:

   ```bash
   git switch dev && git pull --ff-only && git merge --ff-only origin/main && git push
   ```

- **CI is required.** `dev` and `main` only accept changes that pass both CI checks, `Hugo v0.158.0` and `Hugo latest`. Before bringing `dev` level with `main`, wait for CI to pass on `main`. When the minimum Hugo version changes, so does the first check's name: update it in the `main` and `dev checks` rulesets on GitHub, or PRs will wait forever.
- **Direct pushes to `dev`** are possible for repo admins, who can bypass the checks there. Use them only for typos and small docs edits. Templates, CSS, JavaScript and workflows need a PR. Never use the bypass to merge a PR with failing CI.
- `main` only accepts signed commits. GitHub signs squash merges, but sign anything you push straight to `dev`.
- When a PR has several commits, its title becomes the squashed commit message. Start it with a prefix such as `feat:`, `fix:`, `docs:`, `ci:` or `exampleSite:`.
- `upstream-sync` mirrors the original theme. Never commit to it. Cherry-pick from it into a branch from `dev`.
- Do not commit generated output (`public/`, `resources/`).

## Documentation

- Update `CHANGELOG.md` for changes that affect users, and `README.md` or `docs/` when options change. Name each changelog heading with the UTC timestamp `## YYYY.MM.DD.HH.MM` (generated with `date -u +%Y.%m.%d.%H.%M`).
- Keep one changelog heading per release. Until `dev` is merged into `main`, add to the top entry and update its timestamp.
- Keep `README.md` short. Detailed documentation goes in `docs/`, and the README only summarises it and links there.
