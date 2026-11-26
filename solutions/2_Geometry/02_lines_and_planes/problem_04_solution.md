# Exercise 4. Plane Through Three Points

## Question

Find the equation of the plane through

$$
A=(1,0,0),\quad B=(0,1,0),\quad C=(0,0,1).
$$

First construct two vectors lying in the plane, and then use the cross product. Check the resulting equation on all three points.

## Solution

Two vectors in the plane:

$$
\overrightarrow{AB}=(-1,1,0),\qquad \overrightarrow{AC}=(-1,0,1)
$$

Their cross product is a normal vector of the plane:

$$
n=\overrightarrow{AB}\times\overrightarrow{AC}=(1\cdot1-0\cdot0,\ 0\cdot(-1)-(-1)\cdot1,\ (-1)\cdot0-1\cdot(-1))=(1,1,1)
$$

So the plane is $x+y+z=d$. The point $A$ gives $d=1$:

$$
x+y+z=1
$$

Check: $A$ gives $1+0+0=1$, $B$ gives $0+1+0=1$, $C$ gives $0+0+1=1$. All three points are in the plane.
