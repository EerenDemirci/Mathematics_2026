# Problem 13. A Logarithm and an Asymptote

## Question

Perform a complete analysis of

$$
f(x)=\frac{\ln x}{x},\qquad x>0.
$$

Find the maximum and the behavior at the ends of the domain. Explain which information is necessary for a correct sketch.

## Solution

- **Domain:** $x>0$.
- **Zero:** $\ln x=0$, so $x=1$. The function is negative on $(0,1)$ and positive on $(1,\infty)$.

**Derivative:**

$$
f'(x)=\frac{\frac1x\cdot x-\ln x}{x^2}=\frac{1-\ln x}{x^2}
$$

$f'(x)=0$ for $\ln x=1$, so $x=e$. $f$ is increasing on $(0,e)$ and decreasing on $(e,\infty)$. The maximum is $f(e)=\frac1e$.

**Ends of the domain:**

- $x\to0^+$: $\ln x\to-\infty$ and we divide by a small positive number, so $f(x)\to-\infty$. The line $x=0$ is a vertical asymptote.
- $x\to\infty$: $\frac{\ln x}{x}\to0$, because $x$ grows much faster than $\ln x$. The line $y=0$ is a horizontal asymptote.

For a correct sketch we need the domain, the zero, the maximum, and both end behaviors. Without the end behavior we would not know that the graph goes down to $-\infty$ near 0 and comes back close to 0 (but stays positive) for big $x$.

![Graph of ln(x)/x](sketch_13.svg)
