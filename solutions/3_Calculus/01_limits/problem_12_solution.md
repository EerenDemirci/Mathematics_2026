# Exercise 12. Exponential Function Limit

## Question

Compute

$$
\lim_{x\to0}(1+3x)^{1/x}.
$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

## Solution

The function form of Exercise 5 is $\lim_{u\to0}(1+u)^{1/u}=e$. I want to see this pattern with $u=3x$:

$$
(1+3x)^{1/x}=\left((1+3x)^{\frac{1}{3x}}\right)^3
$$

When $x\to0$, also $u=3x\to0$, so the bracket goes to $e$:

$$
\lim_{x\to0}(1+3x)^{1/x}=e^3
$$
