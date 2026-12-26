# Content features

- [Built-in shortcodes](#built-in-shortcodes)
  - [image](#image)
- [Code highlighting](#code-highlighting)
- [Mermaid diagrams](#mermaid-diagrams)
- [Equations](#equations)
- [Audio support](#audio-support)
- [Cover images](#cover-images)
- [Comments](#comments)
- [Social icons](#social-icons)

## Built-in shortcodes

All default [Hugo shortcodes](https://gohugo.io/content-management/shortcodes/) work out of the box, plus the theme's `image` shortcode.

### image

Properties:

- `src` (required)
- `alt` (optional)
- `position` (optional, default `left`, options `left`, `center`, `right`)
- `style` (optional)

Example:

```go-html-template
{{< image src="/img/hello.png" alt="Hello Friend" position="center" style="border-radius: 8px;" >}}
```

## Code highlighting

Hugo's built-in highlighter, [Chroma](https://gohugo.io/content-management/syntax-highlighting/), colours code while it builds the site, so pages need no JavaScript for it. You don't need to change your site config. Wrap code blocks in fenced Markdown with a [supported language](https://gohugo.io/content-management/syntax-highlighting/#languages):

````markdown
```html
<!-- your code here -->
```
````

Hovering over a block shows its language. Add options after the language for line numbers and highlighted lines:

````markdown
```python {linenos=true, hl_lines=[2, "4-5"]}
# your code here
```
````

Hugo's `highlight` shortcode takes the [same options](https://gohugo.io/functions/transform/highlight/#options). The theme always uses CSS classes, so `noClasses` and `style` have no effect.

### Changing the colours

The colours follow the light and dark modes. To change them, redefine the custom properties listed at the top of [`chroma.css`](../assets/css/chroma.css) in a stylesheet loaded through `params.customCSS`:

```css
:root {
  --light-code-keyword: #a626a4;
  --dark-code-keyword: #c678dd;
}
```

### Migrating from Prism

The theme used PrismJS until December 2026. Most sites only see new colours. Check these if you customised it:

| Before | Now |
|---|---|
| CSS for `.token.keyword`, `.token.string` and other `.token` classes | The custom properties above, or Chroma's short classes such as `.chroma .k`. Run `hugo gen chromastyles --style=github` to list them |
| CSS for `pre[class*="language-"]` | `pre.chroma`, or `pre` to include blocks without a language |
| CSS for `.code-toolbar` and `.toolbar-item` | `.highlight` for the block, `.highlight code[data-lang]::after` for the language label |
| `line-numbers` class | `{linenos=true}` |
| `data-line` attribute | `{hl_lines=[2, "4-5"]}` |
| Scripts that use `window.Prism` | Load your own copy of Prism through `params.customJS` |
| Your own copy of `javascript.html` or `main.css` from the theme | Remove the lines that load `prism.js` and `prism.css`, and import `chroma.css` in `main.css` |
| Code written as raw HTML, such as `<pre><code class="language-js">` | A fenced block or the `highlight` shortcode. Chroma does not colour raw HTML |
| `markup` or `wasm` as a language | `html` or `wat` |

Chroma does not support a few of Prism's languages, including Haml, Less and PureScript. Those blocks still appear, without colours.

## Mermaid diagrams

Fenced `mermaid` code blocks render automatically using Mermaid.js, loaded from jsDelivr only on pages that contain a diagram:

````markdown
```mermaid
graph LR
  A --> B
```
````

## Equations

The theme turns LaTeX into MathML while Hugo builds the site, so pages need no maths JavaScript, stylesheet or CDN. Turn it on by enabling Goldmark's passthrough extension in your site config:

```toml
[markup.goldmark.extensions.passthrough]
  enable = true
  [markup.goldmark.extensions.passthrough.delimiters]
    block  = [['\[', '\]'], ['$$', '$$']]
    inline = [['\(', '\)']]
```

Then write equations in any page:

```markdown
Inline: \(e^{i\pi} + 1 = 0\)

$$\sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}$$
```

Hugo supports the [KaTeX functions](https://katex.org/docs/supported.html), and invalid LaTeX fails the build. Browsers draw MathML themselves, so spacing and fonts vary slightly between them. Keep equations out of headings, because Hugo prints the raw LaTeX in the table of contents.

If your site already renders passthrough maths in the browser with KaTeX or MathJax, remove those scripts. To keep them instead, add your own `layouts/_markup/render-passthrough.html`, which takes priority over the theme's:

```go-html-template
{{- if eq .Type "block" }}\[{{ .Inner }}\]{{ else }}\({{ .Inner }}\){{ end -}}
```

## Audio support

Add an `audio` list to a post's front matter to render one HTML5 audio player per file:

```yaml
audio: ["audio/file.mp3"]
```

Use a list even for a single file. Hugo's Open Graph template also reads `audio`, and a plain string fails the build on sites that enable the `series` taxonomy.

Leave out the leading slash. Hugo treats a path that starts with `/` as relative to the domain, so on a site in a subfolder, such as `https://example.com/blog/`, the file would not be found.

## Cover images

Add a `cover` field (and optional `coverCaption`) to a post or page's front matter:

```yaml
cover: "path/to/img.jpg"
coverCaption: "Image credit to [Author](https://example.com/)"
```

`cover` is resolved through Hugo's `absURL`, and the image `alt` attribute uses the page title. Leave out the leading slash here too, and in `images`, for the same reason.

## Comments

Posts show comments when the site config sets up Disqus (`services.disqus.shortname`) or Utterances (`params.utterances`). To turn them off for one post, so that it loads nothing from either service, add this to its front matter:

```yaml
comments: false
```

## Social icons

Configure social icons on the home page via `[[params.social]]` in your site config:

```toml
[[params.social]]
  name = "github"
  url  = "https://github.com/your-user"
```

See [svgs.md](svgs.md) for the full list of supported `name` values.
