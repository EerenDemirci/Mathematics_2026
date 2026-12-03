# Exercise 14. A $0/0$ Limit with Trigonometry

## Question

Compute

$$
\lim_{x\to0}\frac{1-\cos x}{x^2}.
$$

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

## Solution

I use the identity $1-\cos x=2\sin^2\frac x2$:

$$
\frac{1-\cos x}{x^2}=\frac{2\sin^2\frac x2}{x^2}=\frac12\left(\frac{\sin\frac x2}{\frac x2}\right)^2
$$

(because $x^2=4\left(\frac x2\right)^2$). When $x\to0$, also $\frac x2\to0$, so the bracket goes to 1:

$$
\lim_{x\to0}\frac{1-\cos x}{x^2}=\frac12\cdot1^2=\frac12
$$
