# Exercise 11. Plane Containing a Line and a Point

## Question

Find the equation of the plane containing

$$
(x,y,z)=(1,0,2)+t(1,1,-1)
$$

and the point $P=(0,2,1)$. Check that both the entire line and the point lie in the plane you obtain.

## Solution

The plane has two directions: the direction of the line $d=(1,1,-1)$, and the vector from the point $A=(1,0,2)$ of the line to $P$:

$$
\overrightarrow{AP}=(0,2,1)-(1,0,2)=(-1,2,-1)
$$

These two vectors are not parallel, so their cross product is a normal vector:

$$
n=d\times\overrightarrow{AP}=(1\cdot(-1)-(-1)\cdot2,\ (-1)\cdot(-1)-1\cdot(-1),\ 1\cdot2-1\cdot(-1))=(1,2,3)
$$

So the plane is $x+2y+3z=k$. The point $A$ gives $k=1+0+6=7$:

$$
x+2y+3z=7
$$

Check the point: $0+4+3=7$. Check the whole line: for $(1+t,\ t,\ 2-t)$ we get $1+t+2t+6-3t=7$ for every $t$.
