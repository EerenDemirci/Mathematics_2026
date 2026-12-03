# Problem 9. Definite Integral and Geometric Area

## Question

Compute

$$
\int_{-1}^{2}x\,dx.
$$

Then separately compute the areas of the parts of the graph below and above the $x$-axis and explain the difference between the definite integral and geometric area.

## Solution

$$
\int_{-1}^{2}x\,dx=\left[\frac{x^2}2\right]_{-1}^{2}=2-\frac12=\frac32
$$

The graph $y=x$ is below the axis on $[-1,0]$ and above it on $[0,2]$. Both parts are triangles:

- below the axis: $\frac12\cdot1\cdot1=\frac12$,
- above the axis: $\frac12\cdot2\cdot2=2$.

The geometric area is $2+\frac12=\frac52$. The definite integral is $2-\frac12=\frac32$, because it counts the part below the axis as negative. So the integral is a signed sum, and the area is always positive.

![Graph of y = x on [-1, 2]](sketch_09.svg)
