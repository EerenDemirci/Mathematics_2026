# Exercise 10. Continuity of a Piecewise Function

## Question

Find $a$ so that

$$
f(x)=
\begin{cases}
ax+1,&x<2, \\
x^2-1,&x\ge2
\end{cases}
$$

is continuous at $x=2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

## Solution

I compute the three values at $x=2$:

$$
\lim_{x\to2^-}f(x)=2a+1,\qquad \lim_{x\to2^+}f(x)=2^2-1=3,\qquad f(2)=3
$$

The function is continuous at $x=2$ when all three are equal:

$$
2a+1=3\quad\Longrightarrow\quad a=1
$$

For $a=1$: left limit $3$, right limit $3$, value $3$. The two pieces meet at the point $(2,3)$.
