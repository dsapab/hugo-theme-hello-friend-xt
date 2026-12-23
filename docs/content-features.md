# Content features

- [Built-in shortcodes](#built-in-shortcodes)
  - [image](#image)
- [Code highlighting](#code-highlighting)
- [Mermaid diagrams](#mermaid-diagrams)
- [Audio support](#audio-support)
- [Cover images](#cover-images)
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

The theme uses [PrismJS](https://prismjs.com) for syntax highlighting. Wrap code blocks in fenced Markdown with a language tag:

````markdown
```html
<!-- your code here -->
```
````

## Mermaid diagrams

Fenced `mermaid` code blocks render automatically using Mermaid.js, loaded from jsDelivr only on pages that contain a diagram:

````markdown
```mermaid
graph LR
  A --> B
```
````

## Audio support

Add an `audio` list to a post's front matter to render one HTML5 audio player per file:

```yaml
audio: ["/audio/file.mp3"]
```

Use a list even for a single file. Hugo's Open Graph template also reads `audio`, and a plain string fails the build on sites that enable the `series` taxonomy.

## Cover images

Add a `cover` field (and optional `coverCaption`) to a post or page's front matter:

```yaml
cover: "/path/to/img.jpg"
coverCaption: "Image credit to [Author](https://example.com/)"
```

`cover` is resolved through Hugo's `absURL`, and the image `alt` attribute uses the page title.

## Social icons

Configure social icons on the home page via `[[params.social]]` in your site config:

```toml
[[params.social]]
  name = "github"
  url  = "https://github.com/your-user"
```

See [svgs.md](svgs.md) for the full list of supported `name` values.
