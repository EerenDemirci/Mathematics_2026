# Exercise 1. Dominant Terms in a Sequence

## Question

Compute

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.
$$

Explain why the highest-degree terms determine the result.

## Solution

I divide the numerator and the denominator by $n^2$, the highest power:

$$
\frac{4n^2-3n+1}{2n^2+5n-7}=\frac{4-\frac3n+\frac{1}{n^2}}{2+\frac5n-\frac{7}{n^2}}
$$

When $n\to\infty$, the small fractions $\frac3n$, $\frac1{n^2}$, $\frac5n$, $\frac7{n^2}$ go to 0:

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}=\frac42=2
$$

For big $n$, $n^2$ grows much faster than $n$ or a constant, so the other terms become very small compared with $4n^2$ and $2n^2$. Only the highest-degree terms matter.
