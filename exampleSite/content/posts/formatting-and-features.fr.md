+++
title = "Mise en forme, code et diagrammes Mermaid"
date = "2026-12-18"
description = "Aperçu de la typographie, des tableaux, de PrismJS et des diagrammes Mermaid dans Hello Friend XT."
tags = ["markdown", "prism", "mermaid"]
categories = ["features"]
[author]
  name = "Jane Doe"
+++

Cet article présente les éléments Markdown courants rendus par Hello Friend XT.

## Citations et mise en forme

> Une bonne documentation explique ce que fait l'outil, donne un exemple fonctionnel, puis s'arrête.

Utilisez le **gras**, l'*italique* et le `code en ligne`.

## Tableaux

| Fonctionnalité | Implémentation | Chargement |
|---|---|---|
| Styles | CSS natif via `css.Build` | Chaque page |
| Drapeaux | `assets/css/flag-icons.css` | Pages traduites uniquement |
| Mermaid | Import ESM depuis jsDelivr | Pages avec un bloc `mermaid` |
| Coloration syntaxique | PrismJS | Chaque page |

## Blocs de code

```go
package main

import "fmt"

func main() {
    fmt.Println("Bonjour, Friend XT !")
}
```

## Diagrammes Mermaid

```mermaid
graph LR
    Markdown[Article Markdown] --> Hugo[Hugo css.Build]
    Hugo --> Site[HTML statique + CSS/JS]
```
