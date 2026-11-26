# Exercise 1. Line Through Two Points

## Question

Find the equation of the line through $A=(1,2)$ and $B=(4,-1)$ in parametric and general form. Identify a direction vector and an example of a normal vector. Check that both points satisfy the equation you obtain.

## Solution

A direction vector is the vector from $A$ to $B$:

$$
d=B-A=(3,-3)
$$

So the parametric form is:

$$
(x,y)=(1,2)+t(3,-3)
$$

A normal vector must be perpendicular to $d$. I take $n=(1,1)$, because $(1,1)\cdot(3,-3)=3-3=0$. Then the general form is $x+y+c=0$. The point $A$ gives $1+2+c=0$, so $c=-3$:

$$
x+y-3=0
$$

Check: for $A$, $1+2-3=0$; for $B$, $4-1-3=0$. Both points are on the line.
