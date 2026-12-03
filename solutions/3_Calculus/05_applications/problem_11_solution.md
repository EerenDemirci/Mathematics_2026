# Problem 11. Volume of a Solid of Revolution

## Question

The region under the graph

$$
y=\sqrt{x},\qquad x\in[0,4],
$$

is rotated about the $x$-axis.

1. Construct the integral describing the volume using the disk method.
2. Compute the volume.
3. Explain where the factor $\pi y^2$ in the integral comes from.

## Solution

1. Each cross-section perpendicular to the $x$-axis is a disk with radius $y=\sqrt x$:

$$
V=\pi\int_0^4\left(\sqrt x\right)^2dx
$$

2.

$$
V=\pi\int_0^4x\,dx=\pi\left[\frac{x^2}2\right]_0^4=8\pi
$$

3. When the region turns around the $x$-axis, the point at height $y$ draws a circle with radius $y$. So a cross-section is a disk with area $\pi y^2$. A thin slice with thickness $dx$ has volume about $\pi y^2\,dx$, and the integral adds all these slices.
