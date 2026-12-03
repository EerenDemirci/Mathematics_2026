# Problem 5. The Same Substitution in a Different Context

## Question

Compute

$$
\int xe^{x^2}\,dx.
$$

First compare the structure with Problem 4 and explain what is common despite the different appearance of the function.

## Solution

The structure is the same as in Problem 4: there is an inner function $x^2$, and its derivative $2x$ (up to the factor 2) is also in the integral. Only the outer function is different ($e^u$ instead of $u^4$).

$u=x^2$, $du=2x\,dx$, so $x\,dx=\frac12du$:

$$
\int xe^{x^2}\,dx=\frac12\int e^u\,du=\frac12e^{x^2}+C
$$

Check: $\left(\frac12e^{x^2}\right)'=\frac12e^{x^2}\cdot2x=xe^{x^2}$.
