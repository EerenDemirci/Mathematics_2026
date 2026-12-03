# Problem 14. Reconstructing Information from the Derivative

## Question

It is known that

$$
f'(x)=(x-1)(x+2).
$$

Determine the monotonicity and the locations of the extrema, and sketch a possible qualitative shape of the function. Then, for

$$
g(x)=\frac{x^3}{3}+\frac{x^2}{2}-2x
$$

verify that $g'(x)=(x-1)(x+2)$, and compare the specific graph with the earlier qualitative sketch.

## Solution

The zeros of $f'(x)=(x-1)(x+2)$ are $x=-2$ and $x=1$. It is an upward parabola, so:

| interval | $x<-2$ | $-2<x<1$ | $x>1$ |
|---|---|---|---|
| $f'(x)$ | $+$ | $-$ | $+$ |
| $f$ | increasing | decreasing | increasing |

So $f$ has a local maximum at $x=-2$ and a local minimum at $x=1$. The qualitative shape is: going up, then down, then up again, like a cubic.

Check for $g$:

$$
g'(x)=x^2+x-2=(x-1)(x+2)
$$

So $g$ is one of these functions. Its values: $g(-2)=-\frac83+2+4=\frac{10}3$ (maximum) and $g(1)=\frac13+\frac12-2=-\frac76$ (minimum). The graph of $g$ has exactly the shape from the sign chart. (Other functions with the same derivative are only $g$ moved up or down.)

![Graph of g](sketch_14.svg)
