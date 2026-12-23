+++
title = "Corners, edges and faces"
date = "2024-12-10"
description = "Count the corners of a solid, subtract the edges, add the faces. You get 2, until someone drills a hole."
tags = ["geometry", "topology"]
categories = ["theorems"]
series = ["Euler"]
[author]
  name = "Jane Doe"
+++

Pick up a die. It has 8 corners, 12 edges and 6 faces, and \(8 - 12 + 6 = 2\). Euler told Christian Goldbach in a letter in 1750 that the same sum works for other solids with flat faces.

$$V - E + F = 2$$

## The five regular solids

| Solid | Corners \(V\) | Edges \(E\) | Faces \(F\) | \(V - E + F\) |
|---|---|---|---|---|
| Tetrahedron | 4 | 6 | 4 | 2 |
| Cube | 8 | 12 | 6 | 2 |
| Octahedron | 6 | 12 | 8 | 2 |
| Dodecahedron | 20 | 30 | 12 | 2 |
| Icosahedron | 12 | 30 | 20 | 2 |

Try it on the drawings. Dashed lines are the edges at the back.

{{< image src="/img/tetrahedron.svg" alt="Tetrahedron with 4 corners, 6 edges and 4 faces" position="left" >}}

{{< image src="/img/cube.svg" alt="Cube with 8 corners, 12 edges and 6 faces" position="center" >}}

{{< image src="/img/octahedron.svg" alt="Octahedron with 6 corners, 12 edges and 8 faces" position="right" style="border-radius: 50%;" >}}

## Two papers and a gap

Euler's first paper on the subject states the rule and admits he can't prove it. The second offers a proof that cuts off one corner at a time until only a tetrahedron is left. Jean-Paul Brasselet and Nguyễn Thị Bích Thủy call that proof incorrect and credit the first correct one to Adrien-Marie Legendre, in 1794.

The rule also fails for some solids. A square picture frame has 16 corners, 32 edges and 16 faces, which gives 0. Simon Lhuilier noticed in the early 1810s that holes break the rule and worked out the correction for a solid with \(g\) of them.

$$V - E + F = 2 - 2g$$

## Sources

- Leonhard Euler, [*Elementa doctrinae solidorum*](https://scholarlycommons.pacific.edu/euler-works/230/) (E230), written in 1750 and published in 1758.
- Leonhard Euler, [*Demonstratio nonnullarum insignium proprietatum*](https://scholarlycommons.pacific.edu/euler-works/231/) (E231), written in 1751 and published in 1758.
- MacTutor History of Mathematics, [*A history of topology*](https://mathshistory.st-andrews.ac.uk/HistTopics/Topology_in_mathematics/), for Goldbach, Lhuilier and the first paper's missing proof.
- Jean-Paul Brasselet and Nguyễn Thị Bích Thủy, [*An elementary proof of Euler's formula using Cauchy's method*](https://arxiv.org/abs/2003.07696), 2020, for the flaw and Legendre.
- Wikipedia, [*Euler characteristic*](https://en.wikipedia.org/wiki/Euler_characteristic), for the table.
