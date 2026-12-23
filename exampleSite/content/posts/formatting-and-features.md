+++
title = "Formatting, code blocks, and Mermaid diagrams"
date = "2026-12-18"
description = "A tour of typography, tables, PrismJS syntax highlighting, and Mermaid diagrams in Hello Friend XT."
tags = ["markdown", "prism", "mermaid"]
categories = ["features"]
[author]
  name = "Jane Doe"
+++

This post demonstrates common Markdown elements rendered by Hello Friend XT.

## Blockquotes and inline formatting

> Good documentation says what a tool does, shows a working example, and stops.

Use **bold**, *italic*, and `inline code` freely.

## Tables

| Feature | Implementation | Loaded when |
|---|---|---|
| Styles | Plain CSS via `css.Build` | Every page |
| Flag icons | `assets/css/flag-icons.css` | Translated pages only |
| Mermaid | ESM import from jsDelivr | Pages with a `mermaid` block |
| Syntax highlighting | PrismJS | Every page |

## Code blocks

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, Friend XT!")
}
```

## Mermaid diagrams

```mermaid
graph LR
    Markdown[Markdown Post] --> Hugo[Hugo css.Build]
    Hugo --> Site[Static HTML + Fingerprinted CSS/JS]
```
