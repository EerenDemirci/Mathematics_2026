# Exercise 13. Fundamental Trigonometric Limit

## Question

Using

$$
\lim_{x\to0}\frac{\sin x}{x}=1,
$$

compute

$$
\lim_{x\to0}\frac{\sin5x}{x},\qquad \lim_{x\to0}\frac{\sin2x}{\sin3x}.
$$

In each case, show how you reduce the expression to the fundamental limit.

## Solution

For the first limit I need $5x$ under the sine and also in the denominator:

$$
\frac{\sin5x}{x}=5\cdot\frac{\sin5x}{5x}\to5\cdot1=5
$$

For the second limit I make two fundamental limits:

$$
\frac{\sin2x}{\sin3x}=\frac{\sin2x}{2x}\cdot\frac{3x}{\sin3x}\cdot\frac{2x}{3x}\to1\cdot1\cdot\frac23=\frac23
$$

In both cases the trick is to have the same expression ($5x$, $2x$, $3x$) under the sine and below it.
