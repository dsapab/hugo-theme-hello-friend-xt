# Configuration

The theme works with a minimal Hugo configuration. For all standard Hugo settings, see [Configure Hugo](https://gohugo.io/configuration/). For additional options (footer customisation, portrait, Utterances, Plausible, etc.), see [`exampleSite/config.toml`](../exampleSite/config.toml).

## Full example

```toml
baseURL = "https://example.com/"
title   = "My Blog"
locale  = "en-us"
# Omit `theme` when installing as a Hugo Module
theme   = "hello-friend-xt"

[pagination]
  pagerSize = 10

[params]
  dateform        = "Jan 2, 2006"
  dateformShort   = "Jan 2"
  dateformNum     = "2006-01-02"
  dateformNumTime = "2006-01-02 15:04"

  # Subtitle for home
  homeSubtitle = "A simple and beautiful blog"

  # Hide links to other posts at the bottom of a post
  disableReadOtherPosts = false

  # Enable light/dark theme toggle (off by default; follows OS prefers-color-scheme)
  enableThemeToggle = false

  # Keep the header visible while scrolling (off by default)
  stickyHeader = false

  # Enable sharing buttons
  enableSharingButtons = true

  # Show reading time on posts
  enableReadingTime = true

  # Show a global language switcher in the navigation bar
  enableGlobalLanguageMenu = true

  # Metadata mostly used in document's head
  description = "My new homepage or blog"
  keywords    = "homepage, blog"

[taxonomies]
  category = "blog"
  tag      = "tags"
  series   = "series"

[languages]
  [languages.en]
    title          = "Hello Friend XT"
    keywords       = ""
    copyright      = '<a href="https://creativecommons.org/licenses/by-nc/4.0/" target="_blank" rel="noopener">CC BY-NC 4.0</a>'
    readOtherPosts = "Read other posts"

  [languages.en.params]
    subtitle = "A simple theme for Hugo"

    [languages.en.params.logo]
      logoText     = "hello friend xt"
      logoHomeLink = "/"
      # Or use an image logo:
      # path = "/img/your-example-logo.svg"
      # alt  = "Your example logo alt text"

  # Generic menu
  [[menu.main]]
    identifier = "blog"
    name       = "Blog"
    url        = "/posts"

  # Submenus
  [[menu.main]]
    identifier  = "parent"
    name        = "Parent"
    url         = "/parent"
    hasChildren = true

  [[menu.main]]
    identifier = "child"
    name       = "Child"
    url        = "/parent/child"
    parent     = "parent"
```
