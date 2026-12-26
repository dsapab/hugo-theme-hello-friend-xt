+++
title = "Euler's method in 10 lines of Python"
date = "2025-06-20"
description = "How to approximate a differential equation by taking small straight steps, and what those steps cost."
tags = ["python", "numerical methods"]
categories = ["code"]
series = ["Euler"]
[author]
  name = "Jane Doe"
+++

Suppose you know where a curve starts and how steep it is at every point, but have no formula for it. Take a small step in the current direction, work out the new direction, and repeat.

$$y_{n+1} = y_n + h \, f(t_n, y_n)$$

Here \(h\) is the step size and \(f\) gives the slope. Euler described the method in his textbook on integral calculus, whose first volume came out in 1768.

## The code

This solves \(y' = y\) with \(y(0) = 1\). The exact answer at \(t = 1\) is \(e\), so the error is easy to measure. The highlighted line is the whole method.

```python {linenos=true, hl_lines=[6]}
import math

def euler(f, t, y, end, steps):
    h = (end - t) / steps
    for _ in range(steps):
        y += h * f(t, y)
        t += h
    return y

for steps in (1, 10, 100, 1000):
    approx = euler(lambda t, y: y, t=0, y=1, end=1, steps=steps)
    print(f"{steps:>5} steps: {approx:.5f}  error {math.e - approx:.5f}")
```

## The results

```text
    1 steps: 2.00000  error 0.71828
   10 steps: 2.59374  error 0.12454
  100 steps: 2.70481  error 0.01347
 1000 steps: 2.71692  error 0.00136
```

Ten times the work buys about one more correct digit, because the total error shrinks in proportion to \(h\). That is a poor deal. Use a Runge-Kutta method such as `scipy.integrate.solve_ivp` for real problems and keep this one for learning.

## Sources

- Leonhard Euler, [*Institutionum calculi integralis volumen primum*](https://scholarlycommons.pacific.edu/euler-works/342/) (E342), St Petersburg, 1768.
- Ian Bruce's [English translation](https://www.17centurymaths.com/contents/euler/intcalvol1/part2ch7.pdf) of the chapter with the method, which starts at section 650.
- Wikipedia, [*Euler method*](https://en.wikipedia.org/wiki/Euler_method), for the formula and error order.
- SciPy documentation, [*solve_ivp*](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html).
