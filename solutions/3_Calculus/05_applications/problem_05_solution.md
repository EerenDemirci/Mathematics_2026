# Problem 5. Distance from Velocity

## Question

The velocity of a car during the first five seconds is described by the function

$$
v(t)=4t+2\quad [\mathrm{m/s}].
$$

Compute the distance traveled and explain why the integral of velocity gives the change in position.

Then answer what would have to be changed in the reasoning if the velocity also took negative values.

## Solution

$$
\int_0^5(4t+2)\,dt=\left[2t^2+2t\right]_0^5=50+10=60\,\mathrm{m}
$$

Velocity is the derivative of the position, $v=s'$. So the integral of the velocity is $s(5)-s(0)$, the change in position (fundamental theorem of calculus). Here $v>0$ all the time, so the car never goes back and the distance is also 60 m.

If the velocity were sometimes negative, the integral would give only the displacement (forward minus backward). For the real distance we would need $\int|v(t)|\,dt$: split the time where $v$ changes sign and add the parts as positive numbers.
