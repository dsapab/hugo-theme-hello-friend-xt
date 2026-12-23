+++
title = "The Basel problem"
date = "2025-12-05"
description = "Add up the reciprocals of the squares and π appears. Euler's argument took a shortcut that he had to go back and prove."
tags = ["infinite series", "analysis"]
categories = ["theorems"]
series = ["Euler"]
toc = true
[author]
  name = "Jane Doe"
+++

Pietro Mengoli, a seventeenth-century mathematician from Bologna, tried to sum the reciprocals of the square numbers and couldn't. Euler found the exact answer in 1735.[^1]

$$\sum_{n=1}^{\infty} \frac{1}{n^2} = 1 + \frac{1}{4} + \frac{1}{9} + \frac{1}{16} + \cdots = \frac{\pi^2}{6}$$

## Why adding terms doesn't help

The series converges slowly. After 1,000 terms only the first two decimal places are right.

| Terms | Partial sum |
|---|---|
| 10 | 1.549768 |
| 100 | 1.634984 |
| 1,000 | 1.643935 |
| \(\pi^2/6\) | 1.644934 |

## Euler's argument

### Start from the sine

Write \(\sin x\) as a power series and divide by \(x\).

$$\frac{\sin x}{x} = 1 - \frac{x^2}{3!} + \frac{x^4}{5!} - \cdots$$

### Factor it like a polynomial

The left side is zero at \(x = \pm\pi, \pm 2\pi, \pm 3\pi\) and so on. Euler treated the series as a polynomial that never ends and wrote it as a product over those roots.

$$\frac{\sin x}{x} = \left(1 - \frac{x^2}{\pi^2}\right)\left(1 - \frac{x^2}{4\pi^2}\right)\left(1 - \frac{x^2}{9\pi^2}\right)\cdots$$

### Compare the squared terms

Multiplying out the product gives one expression for the coefficient of \(x^2\), and the power series gives another.

$$-\frac{1}{\pi^2}\left(1 + \frac{1}{4} + \frac{1}{9} + \cdots\right) = -\frac{1}{3!}$$

Multiply both sides by \(-\pi^2\) and the sum is \(\pi^2/6\).

## The missing step

A finite polynomial can always be factored over its roots. Nobody had shown that an infinite one can, and in general it can't. Euler's formula matched an approximation he had already worked out, 1.644934066842264364, so he announced it anyway.

Daniel Bernoulli and Gabriel Cramer had doubts. The sine might have had complex roots as well, and Euler hadn't ruled them out. He answered with a proof of the product, published in 1743, and repeated it in his *Introductio* of 1748.[^2]

[^1]: Euler wrote the paper in 1735 and it was published in 1740.
[^2]: Alexander Aycock describes the objection and the proof in section 1.9.4.1 of the paper listed below.

## Sources

- Leonhard Euler, [*De summis serierum reciprocarum*](https://scholarlycommons.pacific.edu/euler-works/41/) (E41), and Jordan Bell's [English translation](https://arxiv.org/abs/math/0506415).
- Leonhard Euler, [*De summis serierum reciprocarum ex potestatibus numerorum naturalium ortarum dissertatio altera*](https://scholarlycommons.pacific.edu/euler-works/61/) (E61), published in 1743.
- MacTutor History of Mathematics, [*Pietro Mengoli*](https://mathshistory.st-andrews.ac.uk/Biographies/Mengoli/) and [*Leonhard Euler*](https://mathshistory.st-andrews.ac.uk/Biographies/Euler/).
- Alexander Aycock, [*Euler and the Gamma Function*](https://arxiv.org/abs/1908.01571), 2020, for the objections and Euler's proof.
