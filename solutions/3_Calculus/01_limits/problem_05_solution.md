# Exercise 5. The Classical Limit Leading to the Number $e$

## Question

Compute

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n.
$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

## Solution

This is the classical limit that defines the number $e$:

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n=e\approx2.71828
$$

Some values:

| $n$ | $\left(1+\frac1n\right)^n$ |
|---|---|
| 1 | 2.00000 |
| 10 | 2.59374 |
| 100 | 2.70481 |
| 1000 | 2.71692 |
| 10000 | 2.71815 |
| 100000 | 2.71827 |

The values grow and come closer to $2.71828$, which agrees with the limit.

But a few values are not a proof. They only show finitely many terms, and the limit is about all terms for $n\to\infty$. The sequence could still change later. A proof needs an argument for every $n$, for example that the sequence is increasing and bounded.
