# Problem 3. A Rational Function

## Question

Analyze the domain, zeros, asymptotes, and monotonicity of

$$
f(x)=\frac{x+1}{x-2}.
$$

Finally, sketch a graph consistent with all the information obtained.

## Solution

- Domain: $x\neq2$.
- Zero: $x+1=0$, so $x=-1$. The $y$-intercept is $f(0)=-\frac12$.
- Vertical asymptote $x=2$: for $x\to2^-$ the fraction is $\frac{3}{0^-}\to-\infty$, and for $x\to2^+$ it goes to $+\infty$.
- Horizontal asymptote: for $x\to\pm\infty$ the highest terms give $\frac xx=1$, so $y=1$.

Derivative (quotient rule):

$$
f'(x)=\frac{(x-2)-(x+1)}{(x-2)^2}=\frac{-3}{(x-2)^2}<0
$$

So $f$ is decreasing on $(-\infty,2)$ and on $(2,\infty)$, and it has no extrema.

![Graph of the rational function](sketch_03.svg)
