+++
title = "Euler scores a musical interval"
date = "2024-11-21"
description = "In 1739 Euler published a formula for how pleasant two notes sound together. Listen and see if you agree."
tags = ["music", "number theory"]
categories = ["curiosities"]
series = ["Euler"]
audio = ["/audio/euler-intervals.m4a"]
[author]
  name = "Jane Doe"
+++

The player above has four pairs of notes over the same low note. They are an octave, a fifth, a fourth and a major third, in that order. Euler's *Tentamen novae theoriae musicae* of 1739 gives each one a score, and lower means easier on the ear.

## How the score works

Write the interval as a ratio of frequencies in lowest terms, then take the least common multiple of the two numbers. If its prime factorisation is \(p_1^{m_1} \cdots p_k^{m_k}\), the score is

$$\Gamma = 1 + \sum_{i=1}^{k} m_i \, (p_i - 1)$$

A fourth has the ratio 3:4. The least common multiple is \(12 = 2^2 \cdot 3\), so \(\Gamma = 1 + 2 \cdot 1 + 1 \cdot 2 = 5\).

| Order | Interval | Ratio | Multiple | Score |
|---|---|---|---|---|
| 1 | Octave | 1:2 | 2 | 2 |
| 2 | Fifth | 2:3 | 6 | 4 |
| 3 | Fourth | 3:4 | 12 | 5 |
| 4 | Major third | 4:5 | 20 | 7 |

Large primes are expensive, which is why the major third with its 5 does worst of the four. Plenty of listeners would put it higher.

The same book contains an early *Tonnetz*, a grid that links notes by fifths and major thirds. It found few readers. Louis Gustave du Pasquier's verdict was that musicians found too much mathematics in it and mathematicians too much music.

## Sources

- Leonhard Euler, [*Tentamen novae theoriae musicae*](https://scholarlycommons.pacific.edu/euler-works/33/) (E33), St Petersburg, 1739.
- Xenharmonic Wiki, [*Gradus suavitatis*](https://en.xen.wiki/w/Gradus_suavitatis), for the formula. The scores in the table are calculated from it.
- MacTutor History of Mathematics, [*Leonhard Euler*](https://mathshistory.st-andrews.ac.uk/Biographies/Euler/), for du Pasquier.
- Wikipedia, [*Tonnetz*](https://en.wikipedia.org/wiki/Tonnetz).
- The recording was generated for this site with pure ratios above 264 Hz.
