# Problem 4. A Function with Two Vertical Asymptotes

## Question

Analyze

$$
f(x)=\frac1{x^2-1}.
$$

Determine the domain, asymptotes, sign, and monotonicity on the intervals of the domain. Explain why each interval must be analyzed separately.

## Solution

- Domain: $x^2-1\neq0$, so $x\neq\pm1$.
- Vertical asymptotes $x=-1$ and $x=1$. Horizontal asymptote $y=0$, because the denominator grows for $x\to\pm\infty$.
- Sign: $f(x)>0$ for $|x|>1$ and $f(x)<0$ for $-1<x<1$. Near the asymptotes: $x\to1^-$ gives $-\infty$, $x\to1^+$ gives $+\infty$, $x\to-1^-$ gives $+\infty$, $x\to-1^+$ gives $-\infty$.

Derivative:

$$
f'(x)=\frac{-2x}{(x^2-1)^2}
$$

The denominator is positive, so the sign is the sign of $-2x$:

- increasing on $(-\infty,-1)$ and on $(-1,0)$,
- decreasing on $(0,1)$ and on $(1,\infty)$,
- local maximum at $x=0$, with $f(0)=-1$.

Each interval must be analyzed separately, because the function does not exist at $x=\pm1$ and jumps through infinity there. For example $f$ is decreasing on $(0,1)$ and on $(1,\infty)$, but not on their union: $f(0.5)<0<f(2)$.
