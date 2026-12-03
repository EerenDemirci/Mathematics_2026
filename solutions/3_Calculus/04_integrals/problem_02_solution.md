# Problem 2. Powers, Roots, and the Domain

## Question

Compute

$$
\int\left(2\sqrt{x}+\frac{3}{x^2}-x^{1/3}\right)\,dx.
$$

First rewrite the terms as powers, determine the domain of the original expression, and verify the result by differentiation.

## Solution

With powers:

$$
2x^{1/2}+3x^{-2}-x^{1/3}
$$

Domain: $\sqrt x$ needs $x\ge0$ and $\frac3{x^2}$ needs $x\neq0$, so together $x>0$.

Power rule for integrals, $\int x^k\,dx=\frac{x^{k+1}}{k+1}$:

$$
\int\left(2x^{1/2}+3x^{-2}-x^{1/3}\right)dx=\frac43x^{3/2}-\frac3x-\frac34x^{4/3}+C
$$

Check:

$$
\left(\frac43x^{3/2}-3x^{-1}-\frac34x^{4/3}\right)'=2x^{1/2}+3x^{-2}-x^{1/3}
$$
