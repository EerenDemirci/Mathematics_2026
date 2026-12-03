# Problem 12. Several Rules at Once

## Question

For

$$
f(x)=(x^2+1)^3e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

## Solution

Plan: the whole function is a product of $(x^2+1)^3$ and $e^x$, so I use the product rule. The first factor is a composition, so for it I use the chain rule:

$$
\left((x^2+1)^3\right)'=3(x^2+1)^2\cdot2x
$$

Product rule:

$$
f'(x)=6x(x^2+1)^2e^x+(x^2+1)^3e^x
$$

Both terms have $(x^2+1)^2e^x$, so I take it out:

$$
f'(x)=(x^2+1)^2e^x\,(x^2+6x+1)
$$
