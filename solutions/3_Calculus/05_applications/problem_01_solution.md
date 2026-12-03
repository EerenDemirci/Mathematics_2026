# Problem 1. Motion — from Position to Velocity

## Question

The position of a point is described by

$$
s(t)=t^3-6t^2+9t+2,\qquad t\ge0.
$$

1. Determine the velocity and acceleration.
2. Find the times at which the point stops.
3. Determine on which intervals the point moves in the positive direction of the axis and on which intervals it moves in the negative direction.

## Solution

1. Velocity is the derivative of the position, and acceleration is the derivative of the velocity:

$$
v(t)=s'(t)=3t^2-12t+9=3(t-1)(t-3),\qquad a(t)=v'(t)=6t-12
$$

2. The point stops when $v(t)=0$, so at $t=1$ and $t=3$.

3. The sign of $v$:

| time | $0\le t<1$ | $1<t<3$ | $t>3$ |
|---|---|---|---|
| $v(t)$ | $+$ | $-$ | $+$ |
| motion | positive direction | negative direction | positive direction |

So the point moves forward, stops at $t=1$, moves back until $t=3$, stops again, and then moves forward again.
