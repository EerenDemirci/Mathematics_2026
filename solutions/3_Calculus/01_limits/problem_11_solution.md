# Exercise 11. An n-th Root

## Question

Compute

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

## Solution

$5^n$ grows faster than $2^n$, so I take $5^n$ out of the root:

$$
\sqrt[n]{5^n+2^n}=\sqrt[n]{5^n\left(1+\left(\frac25\right)^n\right)}=5\cdot\sqrt[n]{1+\left(\frac25\right)^n}
$$

The number under the last root is between 1 and 2, so the root is between $1$ and $\sqrt[n]2$, and $\sqrt[n]2\to1$. So the last root goes to 1:

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}=5
$$

With a quotient of polynomials I divided by the biggest power. Here there is an $n$-th root, so instead I take the biggest term out as a factor, because $\sqrt[n]{5^n}=5$.
