# Exercise 12. Intersection Line of Two Planes

## Question

Find a parametric equation of the line that is the intersection of

$$
x+y+z=3,\qquad x-y+z=1.
$$

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

## Solution

**From the system.** Subtracting the second equation from the first gives $2y=2$, so $y=1$. Then $x+z=2$. With $z=t$:

$$
(x,y,z)=(2-t,\ 1,\ t)=(2,1,0)+t(-1,0,1)
$$

So the direction is $(-1,0,1)$.

**From the normals.** The line lies in both planes, so it is perpendicular to both normals:

$$
n_1\times n_2=(1,1,1)\times(1,-1,1)=(1\cdot1-1\cdot(-1),\ 1\cdot1-1\cdot1,\ 1\cdot(-1)-1\cdot1)=(2,0,-2)
$$

$(2,0,-2)=-2\cdot(-1,0,1)$, so both ways give the same direction (only the length and sign are different).
