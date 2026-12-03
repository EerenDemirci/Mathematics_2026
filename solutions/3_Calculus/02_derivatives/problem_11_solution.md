# Problem 11. Derivative from the Definition

## Question

Using only

$$
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,
$$

find the derivative of $f(x)=x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

## Solution

I put $f(x)=x^2$ into the definition:

$$
\frac{(x+h)^2-x^2}{h}=\frac{x^2+2xh+h^2-x^2}{h}=\frac{2xh+h^2}{h}=2x+h
$$

Now the limit for $h\to0$:

$$
f'(x)=\lim_{h\to0}(2x+h)=2x
$$

The power rule gives the same: $(x^2)'=2x^1=2x$.

The limit is used only in the last step. Before that, $h$ is a normal nonzero number, so I am allowed to divide by $h$.
