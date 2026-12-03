# Exercise 7. Limit at a Point and Canceling a Factor

## Question

Compute

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}.
$$

Explain why the value of the function at $x=3$ is not needed to compute the limit.

## Solution

At $x=3$ we get $\frac00$, so I factor the numerator:

$$
x^2-4x+3=(x-1)(x-3)
$$

For $x\neq3$:

$$
\frac{(x-1)(x-3)}{x-3}=x-1
$$

So

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}=\lim_{x\to3}(x-1)=2
$$

The function is not even defined at $x=3$. That is fine, because the limit only looks at $x$ close to 3, not at $x=3$ itself.
