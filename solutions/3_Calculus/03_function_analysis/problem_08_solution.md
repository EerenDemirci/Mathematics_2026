# Problem 8. The Second Derivative

## Question

For

$$
f(x)=x^4-4x^2
$$

find the local extrema, intervals of convexity and concavity, and inflection points. Sketch the graph and mark all the identified features on it.

## Solution

First derivative:

$$
f'(x)=4x^3-8x=4x(x^2-2)
$$

The critical points are $x=0$ and $x=\pm\sqrt2$. The sign of $f'$ is $-,+,-,+$ on the four intervals, so $x=0$ is a local maximum ($f(0)=0$) and $x=\pm\sqrt2$ are local minima ($f(\pm\sqrt2)=4-8=-4$).

Second derivative:

$$
f''(x)=12x^2-8=0\quad\Longrightarrow\quad x=\pm\sqrt{\frac23}
$$

- $f''>0$ (convex) for $|x|>\sqrt{\frac23}$,
- $f''<0$ (concave) for $|x|<\sqrt{\frac23}$.

The sign changes at $x=\pm\sqrt{\frac23}$, so these are inflection points, with $f=\frac49-\frac83=-\frac{20}9$.

![Graph with extrema and inflection points](sketch_08.svg)
