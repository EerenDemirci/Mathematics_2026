# Exercise 15. Complete Classification of a Line Relative to a Plane

## Question

Let

$$
L:p+tv,\qquad \Pi:n\cdot x=d.
$$

State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane. Then illustrate each case with your own simple numerical example.

## Solution

The answer depends on $n\cdot v$ and on whether the point $p$ is in the plane:

- $n\cdot v\neq0$: exactly one intersection point, for $t=\frac{d-n\cdot p}{n\cdot v}$.
- $n\cdot v=0$ and $n\cdot p\neq d$: the line is parallel to the plane and has no common points.
- $n\cdot v=0$ and $n\cdot p=d$: the line lies in the plane.

If $n\cdot v=0$, the line goes along the plane, so it is enough to check one point.

Examples with the plane $z=0$, so $n=(0,0,1)$ and $d=0$:

1. $L:(0,0,1)+t(0,0,1)$. Here $n\cdot v=1\neq0$, and $t=-1$ gives the intersection point $(0,0,0)$.
2. $L:(0,0,1)+t(1,0,0)$. Here $n\cdot v=0$ and $n\cdot p=1\neq0$, so the line is parallel with no common points.
3. $L:(0,0,0)+t(1,0,0)$. Here $n\cdot v=0$ and $n\cdot p=0=d$, so the line lies in the plane.
