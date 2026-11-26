# Exercise 13. Closest Point on a Plane

## Question

Find the point on the plane $x+2y+2z=4$ closest to $P=(3,0,0)$. Give the distance and check that the segment joining the two points is perpendicular to the plane.

## Solution

The closest point is reached by going from $P$ along the normal $n=(1,2,2)$. Points of this line are $(3+t,\ 2t,\ 2t)$:

$$
(3+t)+4t+4t=4\quad\Longrightarrow\quad 9t=1\quad\Longrightarrow\quad t=\frac19
$$

The closest point:

$$
Q=\left(\frac{28}{9},\frac29,\frac29\right)
$$

The distance is $|t|\cdot\|n\|=\frac19\cdot3=\frac13$. The distance formula gives the same: $\frac{|3-4|}{3}=\frac13$.

Check: $\overrightarrow{PQ}=\left(\frac19,\frac29,\frac29\right)=\frac19n$. It is parallel to the normal, so the segment $PQ$ is perpendicular to the plane.
