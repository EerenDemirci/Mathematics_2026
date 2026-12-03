# Exercise 13. Intersection of a Sphere and a Plane

## Question

Given the sphere

$$
x^2+y^2+z^2=25
$$

and the plane $z=3$, find the equation of the intersection curve and its radius. Then describe what happens for $z=c$ depending on $c$.

## Solution

I put $z=3$ into the sphere:

$$
x^2+y^2+9=25\quad\Longrightarrow\quad x^2+y^2=16
$$

The intersection is a circle in the plane $z=3$, with center $(0,0,3)$ and radius $4$.

For a general $z=c$:

$$
x^2+y^2=25-c^2
$$

- If $|c|<5$: a circle with radius $\sqrt{25-c^2}$. It is biggest for $c=0$ (radius 5).
- If $|c|=5$: only one point, $(0,0,5)$ or $(0,0,-5)$. The plane touches the sphere.
- If $|c|>5$: no points. The plane misses the sphere.
