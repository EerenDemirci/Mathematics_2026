# Exercise 5. Relative Position of Two Lines

## Question

Analyze the position of

$$
L_1:(x,y,z)=(1,1,0)+t(1,2,1),
$$

$$
L_2:(x,y,z)=(2,0,1)+s(0,1,-1).
$$

If they intersect, give the intersection point. If not, determine whether they are parallel or skew. Justify the classification.

## Solution

The directions $(1,2,1)$ and $(0,1,-1)$ are not multiples of each other, so the lines are not parallel.

Now I check if they meet. I set the coordinates equal:

$$
\begin{cases}
1+t=2, \\
1+2t=s, \\
t=1-s.
\end{cases}
$$

The first equation gives $t=1$. Then the second gives $s=3$. But the third equation needs $1=1-3=-2$, which is false. So the lines have no common point.

Lines that are not parallel and do not meet are skew.

Check: the vector between the two points is $(2,0,1)-(1,1,0)=(1,-1,1)$, and $(1,2,1)\times(0,1,-1)=(-3,1,1)$. Their dot product is $-3-1+1=-3\neq0$, so the lines are not in one plane, which confirms that they are skew.
