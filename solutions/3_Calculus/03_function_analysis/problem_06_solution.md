# Problem 6. A Logarithmic Function

## Question

Analyze the domain, zero, and monotonicity of

$$
f(x)=\ln x-x+1.
$$

Explain why the analysis must begin with the domain.

## Solution

- Domain: $\ln x$ needs $x>0$.
- Zero: $f(1)=0-1+1=0$, so $x=1$.

Derivative:

$$
f'(x)=\frac1x-1=\frac{1-x}{x}
$$

For $x>0$: $f'(x)>0$ on $(0,1)$ and $f'(x)<0$ on $(1,\infty)$. So $f$ increases, has a maximum at $x=1$ (value 0), and then decreases. This means $f(x)\le0$ for all $x>0$, and $x=1$ is the only zero.

The analysis must start with the domain, because the formula $\frac1x-1$ also makes sense for negative $x$, but the function itself does not exist there. Without the domain we could make wrong conclusions about $x<0$.
