# Exercise 6. Angle Between Planes

## Question

Given

$$
\Pi_1:x+y+z=1,\qquad \Pi_2:x-y=2.
$$

First use the normal vectors to decide whether the planes are parallel. If not, compute the angle between them and explain why the normal vectors alone are enough for this calculation.

## Solution

The normal vectors are the numbers in front of $x$, $y$, $z$:

$$
n_1=(1,1,1),\qquad n_2=(1,-1,0)
$$

They are not multiples of each other, so the planes are not parallel.

The angle between the planes is the angle between their normals:

$$
\cos\varphi=\frac{|n_1\cdot n_2|}{\|n_1\|\,\|n_2\|}=\frac{|1-1+0|}{\sqrt3\cdot\sqrt2}=0\quad\Longrightarrow\quad\varphi=90^\circ
$$

So the planes are perpendicular.

The normals are enough because each normal is fixed to its plane: if a plane turns, its normal turns by the same angle. The numbers on the right side (1 and 2) only move a plane, they do not turn it, so they do not change the angle.
