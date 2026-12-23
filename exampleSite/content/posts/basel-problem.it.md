+++
title = "Il problema di Basilea"
date = "2025-12-05"
description = "Sommando i reciproci dei quadrati compare π. Eulero prese una scorciatoia che dovette poi dimostrare."
tags = ["serie infinite", "analisi"]
categories = ["teoremi"]
series = ["Eulero"]
toc = true
[author]
  name = "Jane Doe"
+++

Pietro Mengoli, matematico bolognese del Seicento, cercò di sommare i reciproci dei numeri quadrati e non ci riuscì. Eulero trovò il valore esatto nel 1735.[^1]

$$\sum_{n=1}^{\infty} \frac{1}{n^2} = 1 + \frac{1}{4} + \frac{1}{9} + \frac{1}{16} + \cdots = \frac{\pi^2}{6}$$

## Perché sommare i termini non basta

La serie converge lentamente. Dopo 1000 termini sono corrette solo le prime due cifre decimali.

| Termini | Somma parziale |
|---|---|
| 10 | 1,549768 |
| 100 | 1,634984 |
| 1000 | 1,643935 |
| \(\pi^2/6\) | 1,644934 |

## Il ragionamento di Eulero

### Partire dal seno

Si scrive \(\sin x\) come serie di potenze e si divide per \(x\).

$$\frac{\sin x}{x} = 1 - \frac{x^2}{3!} + \frac{x^4}{5!} - \cdots$$

### Scomporlo come un polinomio

Il primo membro si annulla per \(x = \pm\pi, \pm 2\pi, \pm 3\pi\) e così via. Eulero trattò la serie come un polinomio senza fine e la scrisse come prodotto sulle sue radici.

$$\frac{\sin x}{x} = \left(1 - \frac{x^2}{\pi^2}\right)\left(1 - \frac{x^2}{4\pi^2}\right)\left(1 - \frac{x^2}{9\pi^2}\right)\cdots$$

### Confrontare i termini quadratici

Sviluppando il prodotto si ottiene un'espressione per il coefficiente di \(x^2\). La serie di potenze ne fornisce un'altra.

$$-\frac{1}{\pi^2}\left(1 + \frac{1}{4} + \frac{1}{9} + \cdots\right) = -\frac{1}{3!}$$

Moltiplicando entrambi i membri per \(-\pi^2\), la somma risulta \(\pi^2/6\).

## Il passaggio mancante

Un polinomio finito si può sempre scomporre sulle sue radici. Nessuno aveva dimostrato che valesse anche per uno infinito, e in generale non vale. La formula di Eulero coincideva con un'approssimazione che aveva già calcolato, 1,644934066842264364, e quindi la annunciò comunque.

Daniel Bernoulli e Gabriel Cramer avevano dei dubbi. Il seno avrebbe potuto avere anche radici complesse, ed Eulero non le aveva escluse. Rispose con una dimostrazione del prodotto, pubblicata nel 1743, e la ripeté nell'*Introductio* del 1748.[^2]

[^1]: Eulero scrisse l'articolo nel 1735, che fu pubblicato nel 1740.
[^2]: Alexander Aycock descrive l'obiezione e la dimostrazione nella sezione 1.9.4.1 dell'articolo indicato sotto.

## Fonti

- Leonhard Euler, [*De summis serierum reciprocarum*](https://scholarlycommons.pacific.edu/euler-works/41/) (E41), e la [traduzione inglese](https://arxiv.org/abs/math/0506415) di Jordan Bell.
- Leonhard Euler, [*De summis serierum reciprocarum ex potestatibus numerorum naturalium ortarum dissertatio altera*](https://scholarlycommons.pacific.edu/euler-works/61/) (E61), pubblicato nel 1743.
- MacTutor History of Mathematics, [*Pietro Mengoli*](https://mathshistory.st-andrews.ac.uk/Biographies/Mengoli/) e [*Leonhard Euler*](https://mathshistory.st-andrews.ac.uk/Biographies/Euler/) (in inglese).
- Alexander Aycock, [*Euler and the Gamma Function*](https://arxiv.org/abs/1908.01571), 2020, per le obiezioni e la dimostrazione di Eulero (in inglese).
