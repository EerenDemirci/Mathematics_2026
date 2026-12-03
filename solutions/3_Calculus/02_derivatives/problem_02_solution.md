# Problem 2. Powers, Roots, and the Domain

## Question

For

$$
f(x)=2\sqrt{x}-\frac{3}{x^2}+x^{3/2}
$$

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

## Solution

1. With powers:

$$
f(x)=2x^{1/2}-3x^{-2}+x^{3/2}
$$

2. $\sqrt x$ needs $x\ge0$ and $\frac{3}{x^2}$ needs $x\neq0$, so the domain is $x>0$.

3. Power rule for each term:

$$
f'(x)=2\cdot\frac12x^{-1/2}+6x^{-3}+\frac32x^{1/2}=\frac1{\sqrt x}+\frac6{x^3}+\frac32\sqrt x
$$

4. The derivative also needs $x>0$ (because of $\frac1{\sqrt x}$ and $\frac6{x^3}$). So here the domain of $f'$ is the same as the domain of $f$.
