# Problem 5. An Exponential Function with a Maximum

## Question

Analyze the monotonicity and extrema of

$$
f(x)=xe^{-x}.
$$

Also examine the behavior as $x\to\infty$ and explain how the limit affects the shape of the graph on the right-hand side.

## Solution

Product rule:

$$
f'(x)=e^{-x}-xe^{-x}=(1-x)e^{-x}
$$

$e^{-x}$ is always positive, so the sign is the sign of $1-x$: $f$ is increasing for $x<1$ and decreasing for $x>1$. There is a maximum at $x=1$, with $f(1)=\frac1e$.

For $x\to\infty$:

$$
\lim_{x\to\infty}xe^{-x}=\lim_{x\to\infty}\frac{x}{e^x}=0
$$

because $e^x$ grows much faster than $x$. So on the right side the graph goes down after the maximum and comes close to the line $y=0$ (it stays positive). This line is a horizontal asymptote.
