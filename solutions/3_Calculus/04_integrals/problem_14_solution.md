# Problem 14. A Piecewise-Defined Function

## Question

Let

$$
f(x)=
\begin{cases}
x+1,&-1\le x<1, \\
2,&1\le x\le3.
\end{cases}
$$

Sketch the graph, decide where to split the integral, compute

$$
\int_{-1}^{3}f(x)\,dx
$$

and verify the result geometrically.

## Solution

The formula changes at $x=1$, so I split the integral there:

$$
\int_{-1}^{3}f(x)\,dx=\int_{-1}^{1}(x+1)\,dx+\int_{1}^{3}2\,dx
$$

$$
\int_{-1}^{1}(x+1)\,dx=\left[\frac{x^2}2+x\right]_{-1}^{1}=\frac32-\left(-\frac12\right)=2,\qquad \int_1^3 2\,dx=4
$$

So the integral is $2+4=6$.

Geometric check: on $[-1,1]$ the graph and the axis make a triangle with base 2 and height 2, area $\frac12\cdot2\cdot2=2$. On $[1,3]$ they make a rectangle $2\times2$, area 4. Together $6$.

![Graph of the piecewise function](sketch_14.svg)
