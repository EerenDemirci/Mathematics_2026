# Exercise 3. A Square Root and Removing an Indeterminate Form

## Question

Compute

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

## Solution

This is "$\infty-\infty$", so I cannot see the answer directly. I multiply and divide by the conjugate $\sqrt{n^2+5n}+n$:

$$
\sqrt{n^2+5n}-n=\frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n}=\frac{5n}{\sqrt{n^2+5n}+n}
$$

Now I divide by $n$:

$$
\frac{5}{\sqrt{1+\frac5n}+1}\to\frac{5}{1+1}=\frac52
$$

The conjugate works because of $(a-b)(a+b)=a^2-b^2$: the square root disappears from the difference, and the two big terms $n^2$ cancel. What is left is a simple quotient.
