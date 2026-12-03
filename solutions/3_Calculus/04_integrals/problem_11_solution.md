# Problem 11. Choose the Method First

## Question

For each integral, first write which method you choose and how you recognize it, and then compute:

1. $\int\sin(3x)\,dx$,
2. $\int x\ln x\,dx$,
3. $\int\frac{x}{\sqrt{x^2+1}}\,dx$.

## Solution

1. **Substitution**, because there is a simple inner function $3x$. With $u=3x$, $dx=\frac13du$:

$$
\int\sin(3x)\,dx=-\frac13\cos(3x)+C
$$

2. **Integration by parts**, because it is a product and $\ln x$ becomes simpler after differentiation. With $u=\ln x$, $v'=x$:

$$
\int x\ln x\,dx=\frac{x^2}2\ln x-\int\frac{x^2}2\cdot\frac1x\,dx=\frac{x^2}2\ln x-\frac{x^2}4+C
$$

3. **Substitution**, because the numerator $x$ is (half of) the derivative of $x^2+1$. With $u=x^2+1$, $x\,dx=\frac12du$:

$$
\int\frac{x}{\sqrt{x^2+1}}\,dx=\frac12\int u^{-1/2}\,du=\sqrt{u}+C=\sqrt{x^2+1}+C
$$
