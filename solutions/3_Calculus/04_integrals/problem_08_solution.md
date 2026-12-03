# Problem 8. Choosing the Factors in Integration by Parts

## Question

Compute

$$
\int x\cos x\,dx.
$$

Before calculating, justify why it is convenient to differentiate $x$ and integrate $\cos x$, rather than the other way around.

## Solution

If I differentiate $x$, it becomes 1, which is simpler. Integrating $\cos x$ gives $\sin x$, which is not harder. The other way round, $x$ would become $\frac{x^2}2$ and the new integral would be more difficult.

So $u=x$, $v'=\cos x$, $u'=1$, $v=\sin x$:

$$
\int x\cos x\,dx=x\sin x-\int\sin x\,dx=x\sin x+\cos x+C
$$

Check: $(x\sin x+\cos x)'=\sin x+x\cos x-\sin x=x\cos x$.
