+++
title = "The seven bridges of Königsberg"
date = "2026-11-15"
description = "Seven bridges, one walk, and the paper that started graph theory without drawing a graph."
tags = ["graph theory", "topology"]
categories = ["puzzles"]
series = ["Euler"]
cover = "/img/konigsberg-bridges.svg"
coverCaption = "Simplified map, not to scale. The letters follow [Hopkins and Wilson](https://bez.unibas.ch/fileadmin/user_upload/bez/Koenigsberg.pdf)."
images = ["/img/konigsberg-bridges.png"]
[author]
  name = "Jane Doe"
+++

The river Pregel split Königsberg into four land areas joined by seven bridges. Could you walk around the city and cross each bridge exactly once? Leonhard Euler presented his answer to the St Petersburg Academy on 26 August 1735. You can't.

## Count the bridges, forget the map

Distances and street names don't matter here. Only the connections do, so the city shrinks to four dots and seven lines.

```mermaid
graph LR
    C((C)) --- A((A))
    C --- A
    A --- B((B))
    A --- B
    A --- D((D))
    C --- D
    B --- D
```

Every time you enter an area by one bridge, you need another bridge to leave it. An area in the middle of your walk therefore uses up bridges in pairs. Only the start and the finish can have an odd number.

| Area | Bridges | Odd or even |
|---|---|---|
| A, the island | 5 | Odd |
| B, south bank | 3 | Odd |
| C, north bank | 3 | Odd |
| D, east | 3 | Odd |

Four areas are odd and at most two are allowed. The walk is impossible whichever bridge you try first.

## The graph Euler never drew

Euler's paper is often called the first work on graph theory, but the diagram above isn't in it. Hopkins and Wilson point out that graphs of this kind only appeared in the second half of the nineteenth century. Euler worked with letters for the areas and counted how often each letter had to appear in a route.

He also left a gap. He stated that a walk does exist when no area, or exactly two, have an odd count, and Carl Hierholzer supplied the proof later.

## Sources

- Leonhard Euler, [*Solutio problematis ad geometriam situs pertinentis*](https://scholarlycommons.pacific.edu/euler-works/53/) (E53), written in 1735 and published in 1741.
- Brian Hopkins and Robin J. Wilson, [*The Truth about Königsberg*](https://bez.unibas.ch/fileadmin/user_upload/bez/Koenigsberg.pdf), The College Mathematics Journal 35 (2004), reprinted from page 5 of the PDF.
- Wikipedia, [*Seven Bridges of Königsberg*](https://en.wikipedia.org/wiki/Seven_Bridges_of_K%C3%B6nigsberg), for Hierholzer's proof.
