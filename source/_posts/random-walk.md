---
title: A random walk
description: How far does a walker travel in a hundred steps?
date: 2026-03-01
tags: [probability, mathematics]
---
Toss a coin. For heads, take one step to the right. For tails, take one step to the left. After a hundred tosses, how far from home would you expect to be?

<!--more-->

Let $X_i$ denote the $i$th step and $S_n$ the position after $n$ independent tosses of a fair coin.

$$
S_n = \sum_{i=1}^n X_i, \qquad X_i \in \{-1,1\}.
$$

Since both directions are equally likely, the expected position is zero. But when we square the position, the contributions from the individual steps add up. The cross terms vanish by independence.

$$
\langle S_n^2\rangle = \sum_{i=1}^n \langle X_i^2\rangle = n.
$$

The root mean square distance is therefore $\sqrt n$. After a hundred steps it is ten. The **mean absolute distance** is a little smaller, about eight steps.

| Steps | Root mean square distance |
| ---: | ---: |
| 1 | 1 |
| 100 | 10 |
| 10,000 | 100 |

## A simulation

We can estimate the mean absolute distance by repeating the walk many times.

```js
function walk(steps) {
  let x = 0
  for (let i = 0; i < steps; i++) {
    x += Math.random() < 0.5 ? -1 : 1
  }
  return x
}

const distances = Array.from({ length: 10000 }, () => Math.abs(walk(100)))
console.log(distances.reduce((a, b) => a + b) / distances.length)
```

Try increasing the number of steps from 100 to 400. The mean absolute distance roughly doubles.
