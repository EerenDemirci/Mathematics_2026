# Exercise 6. From a Sequence to a Function — Limit at Infinity

## Question

Compute

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.
$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

## Solution

I divide by $x^2$, the highest power, as in Exercise 1:

$$
\frac{3x^2-x+1}{5x^2+4x-2}=\frac{3-\frac1x+\frac1{x^2}}{5+\frac4x-\frac2{x^2}}\to\frac35
$$

The method is the same: the highest-degree terms decide the result. What changes is that $x$ is a real number, so it goes through all real values and not only $1,2,3,\ldots$ For functions we can also look at $x\to-\infty$; here it gives the same value $\frac35$.
