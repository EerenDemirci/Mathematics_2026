# Exercise 14. Contrast: Intersection and Parallelism

## Question

From the point $P=(0,0,1)$, two lines are drawn with direction vectors

$$
v_1=(2,1,-1),\qquad v_2=(2,1,0).
$$

For each line, analyze its position relative to the plane $z=0$.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

## Solution

The plane $z=0$ has normal $n=(0,0,1)$. I check each direction with $n$.

**First line**, $v_1=(2,1,-1)$: $v_1\cdot n=-1\neq0$, so the line crosses the plane. Its points are $(2t,\ t,\ 1-t)$, and $z=0$ gives $t=1$:

$$
(2,1,0)
$$

**Second line**, $v_2=(2,1,0)$: $v_2\cdot n=0$, so the line is parallel to the plane or lies in it. It starts at $P$ with $z=1$, and the $z$-coordinate of $v_2$ is 0, so $z$ stays 1 for every point. The line never reaches $z=0$, so it is parallel to the plane.

I can see this without solving anything: the third coordinate of $v_2$ is 0.
