# Problem 15. The Difference Quotient as a Check of the Derivative

## Question

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0+h)-f(x_0)}h
$$

for $h=1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

## Solution

I choose $f(x)=x^2-3x+1$ from Problem 10 and $x_0=2$. The exact derivative is $f'(2)=2\cdot2-3=1$.

The difference quotient:

$$
\frac{f(2+h)-f(2)}{h}=\frac{(2+h)^2-3(2+h)+1-(-1)}{h}=\frac{h+h^2}{h}=1+h
$$

| $h$ | 1 | 0.1 | 0.01 |
|---|---|---|---|
| quotient | 2 | 1.1 | 1.01 |

The values come closer to $1=f'(2)$ when $h$ gets smaller. This agrees with the definition, because the derivative is the limit of the difference quotient for $h\to0$.

But three values are not a proof. They only show three numbers. The proof is the formula $1+h$, which is true for every $h\neq0$, and its limit for $h\to0$ is exactly 1.
