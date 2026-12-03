# Exercise 9. One-Sided Limits and an Asymptote

## Question

Analyze the left-hand and right-hand limits of

$$
f(x)=\frac1{x-2}
$$

as $x\to2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

## Solution

Near $x=2$ the denominator $x-2$ is very small.

- From the left ($x<2$): $x-2$ is a small negative number, so $\frac{1}{x-2}\to-\infty$.
- From the right ($x>2$): $x-2$ is a small positive number, so $\frac{1}{x-2}\to+\infty$.

The one-sided limits are different (and infinite), so the two-sided limit does not exist.

On the graph, the function goes down to $-\infty$ on the left of $x=2$ and up to $+\infty$ on the right. The line $x=2$ is a vertical asymptote.

![Graph of 1/(x-2)](sketch_09.svg)
