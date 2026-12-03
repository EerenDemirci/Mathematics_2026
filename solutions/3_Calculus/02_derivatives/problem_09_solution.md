# Problem 9. A Logarithm and the Chain Rule

## Question

For

$$
f(x)=\ln(x^2+1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

## Solution

Chain rule with the outer function $\ln u$ and the inside $u=x^2+1$:

$$
f'(x)=\frac{1}{x^2+1}\cdot2x=\frac{2x}{x^2+1}
$$

The denominator is always positive, so the sign is the sign of $2x$:

- $x<0$: $f'(x)<0$, the function decreases.
- $x=0$: $f'(0)=0$.
- $x>0$: $f'(x)>0$, the function increases.

So the function goes down until $x=0$ and then goes up. It has a minimum at $x=0$, where $f(0)=\ln1=0$.
