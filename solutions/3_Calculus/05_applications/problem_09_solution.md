# Problem 9. Minimizing the Material Used for a Can

## Question

A closed cylinder has fixed volume $V$.

1. Write the volume constraint.
2. Eliminate one of the variables.
3. Express the surface area as a function of the radius $r$.
4. Find the relation between the height $h$ and the radius $r$ for which the material usage is minimal.

Interpret the obtained relation geometrically.

## Solution

1. Volume constraint:

$$
\pi r^2h=V
$$

2. So $h=\frac{V}{\pi r^2}$.

3. The surface is two circles plus the side:

$$
S(r)=2\pi r^2+2\pi rh=2\pi r^2+\frac{2V}{r},\qquad r>0
$$

4.

$$
S'(r)=4\pi r-\frac{2V}{r^2}=0\quad\Longrightarrow\quad r^3=\frac{V}{2\pi}
$$

$S'$ changes from negative to positive there, so it is a minimum. Then:

$$
h=\frac{V}{\pi r^2}=\frac{2\pi r^3}{\pi r^2}=2r
$$

So the least material is used when the height is equal to the diameter. If we cut the can through its axis, we get a square.
