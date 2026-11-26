# Exercise 10. Projection of a Point onto a Plane

## Question

Find the orthogonal projection of $P=(2,1,3)$ onto the plane $x+y+z=3$, and then find the reflection of $P$ across this plane. Check that the midpoint of the segment joining the point and its reflection lies on the plane.

## Solution

I go from $P$ along the normal $n=(1,1,1)$. The points of this line are $(2+t,\ 1+t,\ 3+t)$. I put them into the plane:

$$
(2+t)+(1+t)+(3+t)=3\quad\Longrightarrow\quad 6+3t=3\quad\Longrightarrow\quad t=-1
$$

The projection is the point for $t=-1$:

$$
P'=(1,0,2)
$$

The reflection is two times as far, so $t=-2$:

$$
P''=(0,-1,1)
$$

Check: the midpoint of $P$ and $P''$ is $\left(\frac{2+0}{2},\frac{1-1}{2},\frac{3+1}{2}\right)=(1,0,2)$, and $1+0+2=3$, so it lies on the plane.
