# Problem 4. Substitution as Reversing the Chain Rule

## Question

Compute

$$
\int 2x(x^2+1)^4\,dx.
$$

Before calculating, identify a candidate for the new variable $u$ and show that its derivative appears in the integral. Finally, verify the result by differentiation.

## Solution

I take $u=x^2+1$. Its derivative is $2x$, and $2x$ is exactly the other factor in the integral, so $du=2x\,dx$:

$$
\int2x(x^2+1)^4\,dx=\int u^4\,du=\frac{u^5}5+C=\frac{(x^2+1)^5}5+C
$$

Check with the chain rule:

$$
\left(\frac{(x^2+1)^5}5\right)'=\frac{5(x^2+1)^4\cdot2x}{5}=2x(x^2+1)^4
$$
