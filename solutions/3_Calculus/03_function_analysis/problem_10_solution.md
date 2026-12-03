# Problem 10. Complete Function Analysis

## Question

Perform a complete analysis of

$$
f(x)=\frac{x}{x^2+1}.
$$

Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

## Solution

- **Domain:** all real numbers, because $x^2+1>0$.
- **Symmetry:** $f(-x)=-f(x)$, so the function is odd (symmetric about the origin).
- **Zeros:** only $x=0$.
- **Limits:** $\lim_{x\to\pm\infty}f(x)=0$, so $y=0$ is a horizontal asymptote.

**Monotonicity:**

$$
f'(x)=\frac{(x^2+1)-2x^2}{(x^2+1)^2}=\frac{1-x^2}{(x^2+1)^2}
$$

$f$ is increasing on $(-1,1)$ and decreasing on $(-\infty,-1)$ and $(1,\infty)$. Maximum $f(1)=\frac12$, minimum $f(-1)=-\frac12$.

**Convexity:**

$$
f''(x)=\frac{2x(x^2-3)}{(x^2+1)^3}
$$

The zeros are $x=0$ and $x=\pm\sqrt3$. $f$ is concave on $(-\infty,-\sqrt3)$ and $(0,\sqrt3)$, and convex on $(-\sqrt3,0)$ and $(\sqrt3,\infty)$. The inflection points are at $x=0$ and $x=\pm\sqrt3$, with $f(\pm\sqrt3)=\pm\frac{\sqrt3}4$.

![Sketch of x/(x^2+1)](sketch_10.svg)
