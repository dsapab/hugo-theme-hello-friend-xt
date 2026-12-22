# Hello Friend XT

An extended version (XT) of the [hello-friend-ng](https://github.com/rhazdon/hugo-theme-hello-friend-ng) theme for Hugo. Big thanks to [Djordje Atlialp](https://github.com/rhazdon) and all the original contributors for their work on `hello-friend-ng`.

Upstream is no longer actively maintained, so this repository was detached from the fork network and is now maintained independently here (with occasional cherry-picks if anything lands upstream). The repository has been updated to improve AI-assisted collaboration. Refer to [AGENTS.md](AGENTS.md) for repo structure, build commands, and CSS/theme-switching gotchas.


## Table of Contents

- [Features](#features)
- [How to start](#how-to-start)
- [How to configure](#how-to-configure)
- [Upgrading from SCSS](#upgrading-from-scss)
- [A few extra details](#a-few-extra-details)
  - [Built-in shortcodes](#built-in-shortcodes)
    - [image](#image)
  - [Code highlighting](#code-highlighting)
  - [Favicon](#favicon)
  - [Audio Support](#audio-support)
  - [Social Icons](#social-icons)
  - [How to add a cover image to your posts](#how-to-add-a-cover-image-to-your-posts)
- [Known issues](#known-issues)
- [How to edit the theme](#how-to-edit-the-theme)
- [Changelog](CHANGELOG.md)
- [Licence](#licence)

---

## Features

- Theming: **dark/light mode**, depending on your system preferences or the user's choice
- Great reading experience thanks to [**Inter font**](https://rsms.me/inter/), made by [Rasmus Andersson](https://rsms.me/about/)
- Nice code highlighting thanks to [**PrismJS**](https://prismjs.com)
- An easy way to modify the theme with Hugo tooling
- Fully responsive
- Support for audio in posts (thanks to [@talbotp](https://github.com/talbotp))
- Builtin (enable/disable) multi-language menu
- Support for social icons
- Support for sharing buttons
- Support for [Commento](https://commento.io)
- Support for [Plausible](https://plausible.io) (thanks to [@Joffcom](https://github.com/Joffcom))
- Support for [utterances](https://utteranc.es/) comment system

## How to start

⚠️ **The theme needs at least Hugo v0.158.0.** Any edition works: the styles are plain CSS bundled by Hugo's own [`css.Build`](https://gohugo.io/functions/css/build/), so you don't need Hugo Extended, Dart Sass or Node.

There are three main ways of installing and using themes in Hugo, with [Hugo Modules](https://gohugo.io/hugo-modules/use-modules/) being the recommended approach:

1. as Hugo Module (**recommended**)
2. as a standalone local directory
3. as a git submodule

### Install theme as Hugo Module

This is the recommended way as it uses Go modules for handling dependencies, which integrates cleanly with GitHub. It is the most efficient method for including a remote theme. If you don't intend to apply radical changes to the theme, use this approach.

```bash
# If this is the first time you're using Hugo Modules
# in your project. You have to initiate your own module before
# you fetch the theme module.
# '[your-website-git-url]' is just a placeholder for your module name.
#
hugo mod init [your-website-git-url]
```

Then install the module:
```bash
hugo mod get github.com/dsapab/hugo-theme-hello-friend-xt
```

And finally, add this to your config file:

```toml
[module]
  # this is needed when you fetch the theme as a submodule to your repo.
  # replacements = "github.com/dsapab/hugo-theme-hello-friend-xt -> themes/hello-friend"
[[module.imports]]
  path = 'github.com/dsapab/hugo-theme-hello-friend-xt'
```

If at any stage you update the theme repository, you will need to update local modules to pull the changes. You can do this as follows:

```bash
hugo mod get -u
```

Keep in mind that the theme by default won't show up in the `themes` directory. This means that you are using the theme as it was on the repository at the moment you fetched it. Your local `go.sum` file keeps all the references, so you can commit it to your repository. Read more about Hugo Modules in the [official documentation](https://gohugo.io/hugo-modules/).

⚠️ If you encounter any issues with:

```bash
Error: module "hello-friend" not found; either add it as a Hugo Module or store it in "[...your custom path]/themes".: module does not exist
```
then please try to remove `theme = "hello-friend"` from your config file.

### Install theme locally

```bash
git clone https://github.com/dsapab/hugo-theme-hello-friend-xt.git themes/hello-friend-xt
```

This will clone the repository directly to the `themes/hello-friend-xt` directory. This is good for local development as well as integrating the theme itself as part of your website.


### Install theme as a submodule

```bash
git submodule add -f https://github.com/dsapab/hugo-theme-hello-friend-xt.git themes/hello-friend-xt
```

This will install the repository as a submodule in the `themes/hello-friend-xt` directory. I do not encourage this approach, as dealing with git submodules is not optimal and requires extra steps and two nested repositories. If you intend to keep the theme decoupled, my advice would be to use Hugo Modules (step 1).


## How to configure

The theme doesn't require any advanced configuration. Just copy the following config file.
To see all possible configurations, [check the docs](docs/config.md).
Note: There are more options to configure. Take a look into the `config.toml` in `exampleSite`.

```toml
baseurl      = "localhost"
title        = "My Blog"
locale       = "en-us"
# Omit `theme` when installing as a Hugo Module
theme        = "hello-friend-xt"
pagination.pagerSize = 10

[params]
  dateform        = "Jan 2, 2006"
  dateformShort   = "Jan 2"
  dateformNum     = "2006-01-02"
  dateformNumTime = "2006-01-02 15:04"

  # Subtitle for home
  homeSubtitle = "A simple and beautiful blog"

  # Set disableReadOtherPosts to true in order to hide the links to other posts.
  disableReadOtherPosts = false

  # Enable sharing buttons, if you like
  enableSharingButtons = true
  
  # Show a global language switcher in the navigation bar
  enableGlobalLanguageMenu = true

  # Metadata mostly used in document's head
  description = "My new homepage or blog"
  keywords = "homepage, blog"
  images = [""]

[taxonomies]
    category = "blog"
    tag      = "tags"
    series   = "series"

[languages]
  [languages.en]
    title = "Hello Friend XT"
    keywords = ""
    copyright = '<a href="https://creativecommons.org/licenses/by-nc/4.0/" target="_blank" rel="noopener">CC BY-NC 4.0</a>'
    readOtherPosts = "Read other posts"

  [languages.en.params]
    subtitle  = "A simple theme for Hugo"

    [languages.en.params.logo]
      logoText = "hello friend xt"
      logoHomeLink = "/"
    # or
    #
    # path = "/img/your-example-logo.svg"
    # alt = "Your example logo alt text"

  # And you can even create generic menu
  [[menu.main]]
    identifier = "blog"
    name       = "Blog"
    url        = "/posts"

  # and submenus
  [[menu.main]]
    identifier  = "parent"
    name        = "Parent"
    url         = "/parent"
    hasChildren = true

  [[menu.main]]
    identifier  = "child"
    name        = "Child"
    url         = "/parent/child"
    parent      = "parent"
```

## Upgrading from SCSS

Since commit `500ed9d` (Hugo v0.170+ support), the theme replaced its SCSS sources with plain CSS in `assets/css/` bundled by Hugo's `css.Build`.

- **Style overrides:** Any site override under `assets/scss/` (for example, `assets/scss/_variables.scss`) will silently stop taking effect. Override `assets/css/variables.css` instead, or override the CSS custom properties in `:root` via `params.customCSS`:

  ```css
  :root {
    --dark-background: #1a1b1e;
    --light-color: #111;
  }
  ```

- **Custom head partial:** Layouts moved to Hugo's v0.146+ directory structure. If your site used `layouts/partials/extra-head.html`, move it to `layouts/_partials/extra-head.html`.

## A few extra details

### Built-in shortcodes

Of course you are able to use all default shortcodes from hugo (https://gohugo.io/content-management/shortcodes/).

#### image

Properties:

  - `src` (required)
  - `alt` (optional)
  - `position` (optional, default: `left`, options: [`left`, `center`, `right`])
  - `style`

Example:

``` golang
{{< image src="/img/hello.png" alt="Hello Friend" position="center" style="border-radius: 8px;" >}}
```

### Code highlighting

By default the theme is using PrismJS to color your code syntax. All you need to do is wrap your code like this:

<pre>
``` html
  // your code here
```
</pre>

### Favicon

Check the [docs](docs/favicons.md).

### Audio Support

You wrote an article and recorded it? Or do you have a special music that you would like to put on a certain article? Then you can do this now without further ado.

In your article add to your front matter:

```yaml
audio: path/to/file.mp3
```

### Social Icons

A large variety of social icons are available and can be configured like this:

```toml
[[params.social]]
  name = "<site>"
  url = "<profile_URL>"
```

Take a look into this [list](docs/svgs.md) of available icon options. 

If you need another one, just open an issue or create a pull request with your wished icon. :)

### How to add a cover image to your posts

Adding a cover image to your post is simple and there are two options when you edit your `index.md` file in `content/posts/blog-entry-xy/index.md`:

* Use `cover = "/path/to/absolute/img.jpg"` to link an absolute image
  * Resulting in `https://www.yourpage.com/path/to/absolute/img.jpg`
* Use `cover = "img.jpg"` and `useRelativeCover = true` to link the image relative to the blog post folder
  * Resulting in `https://www.yourpage.com/posts/blog-entry-xy/img.jpg`
* Use `coverAlt = "description of image"` to add custom alt text to the cover image (defaults to post or page title as alt text)
* Use `coverCaption = "Image Credit to [Barry Bluejeans](https://unsplash.com/)"` to add a caption for the cover image.

## Known issues

Nothing here at the moment! 🚀


## How to edit the theme

Just edit it. You don't need any node stuff!

The styles live in `assets/css/` as plain CSS with native nesting. `main.css` imports the rest in cascade order, and `css.Build` bundles, minifies and fingerprints them at build time, flattening the nesting for older browsers. A few things to keep in mind if you are used to Sass:

* Colors and sizes are CSS custom properties in `variables.css`. Breakpoints are written out in each `@media` query (`max-width: 684px` for phones, `900px` for tablets), since media queries can't read `var()`.
* Nesting works like Sass for `&.class`, `&:hover`, `[data-theme=dark] &` and nested `@media`, but not for building class names (`&__inner`). Write the full selector instead.
* A nested rule under a selector list is wrapped in `:is()`, which takes the highest specificity in the list. That's why the button rules write out `button`, `.button` and `a.button` separately.
* Fonts in `assets/fonts/` are published with fingerprinted names. The flag icons are a separate stylesheet, only loaded on translated pages. For site-specific tweaks, prefer overriding theme layouts or `assets/css/variables.css` in your own site repository.

For full repository structure, example site commands, and theme-switching details, see [AGENTS.md](AGENTS.md).


## Licence

The theme is released under the [MIT License](./LICENSE.md). Check the [original theme license](https://github.com/rhazdon/hugo-theme-hello-friend-ng/blob/master/LICENSE.md) for additional licensing information.
