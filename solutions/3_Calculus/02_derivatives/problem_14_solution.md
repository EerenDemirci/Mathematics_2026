# Problem 14. Continuity and Differentiability of a Piecewise Function

## Question

Investigate the behavior at $x=0$ of

$$
f(x)=
\begin{cases}
x^2,&x\ge0, \\
ax,&x<0.
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

## Solution

**Continuity.** At $x=0$:

$$
\lim_{x\to0^-}ax=0,\qquad \lim_{x\to0^+}x^2=0,\qquad f(0)=0
$$

All three are equal for every $a$, so the function is continuous for every $a$.

**One-sided derivatives.**

$$
f'_+(0)=\lim_{h\to0^+}\frac{h^2-0}{h}=\lim_{h\to0^+}h=0,\qquad f'_-(0)=\lim_{h\to0^-}\frac{ah-0}{h}=a
$$

Both exist for every $a$, and they are equal only for $a=0$.

**Differentiability.** The function is differentiable at 0 only for $a=0$.

Continuity is not enough: for example for $a=1$ the graph has no jump, but it has a corner at 0 (slope 1 on the left, slope 0 on the right), so there is no single tangent line.
