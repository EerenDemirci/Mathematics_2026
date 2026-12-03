# Problem 11. A Parameter and the Number of Extrema

## Question

For

$$
f_a(x)=x^3-3ax
$$

depending on $a$, determine the number of critical points and their character. Separate the parameter cases and justify why the structure of the graph changes.

## Solution

$$
f_a'(x)=3x^2-3a=3(x^2-a)
$$

**Case $a<0$:** $x^2-a>0$ for every $x$, so $f_a'>0$. There are no critical points and the function is always increasing.

**Case $a=0$:** $f_0'(x)=3x^2\ge0$. There is one critical point $x=0$, but the sign does not change (positive on both sides), so it is not an extremum. The function is still increasing.

**Case $a>0$:** $x^2=a$ gives two critical points $x=\pm\sqrt a$. The derivative is positive outside them and negative between them, so:

- local maximum at $x=-\sqrt a$, with $f_a(-\sqrt a)=2a\sqrt a$,
- local minimum at $x=\sqrt a$, with $f_a(\sqrt a)=-2a\sqrt a$.

The structure changes at $a=0$ because the quadratic $x^2-a$ has no roots for $a<0$, one double root for $a=0$, and two roots for $a>0$. Only for $a>0$ the derivative really changes sign, so only then the graph has a "hill" and a "valley".
