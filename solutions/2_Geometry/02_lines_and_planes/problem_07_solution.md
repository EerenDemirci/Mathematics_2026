# Exercise 7. A Line Relative to a Plane

## Question

For

$$
L:(x,y,z)=(1,1,0)+t(1,-1,0),\qquad \Pi:x+y+z=2,
$$

determine whether the line intersects the plane at one point, is parallel to it, or lies in it. Explain the role of the dot product of the direction vector and the normal vector.

## Solution

The direction of the line is $v=(1,-1,0)$ and the normal of the plane is $n=(1,1,1)$:

$$
v\cdot n=1-1+0=0
$$

So $v$ is perpendicular to the normal, which means the line goes along the plane. Then the line is either parallel to the plane or lies in it.

I check the point of the line $(1,1,0)$: $1+1+0=2$. It satisfies the plane equation, so the line lies in the plane.

The dot product $v\cdot n$ is the test: if it is not 0, the line crosses the plane in one point; if it is 0, the line is parallel or inside the plane, and one point of the line decides which.
