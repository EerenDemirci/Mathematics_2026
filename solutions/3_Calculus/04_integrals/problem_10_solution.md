# Problem 10. Definite Integral and Checking the Result

## Question

Before carrying out the exact calculation, estimate the possible range of values of the integral

$$
\int_0^2(x^2+1)\,dx,
$$

using

$$
1\le x^2+1\le5
$$

on $[0,2]$. Only then compute the integral exactly, compare the result with the earlier estimate, and explain what type of computational error such a check can detect.

## Solution

Estimate: the interval $[0,2]$ has length 2, and $1\le x^2+1\le5$ there. So the integral is between $2\cdot1$ and $2\cdot5$:

$$
2\le\int_0^2(x^2+1)\,dx\le10
$$

Exact calculation:

$$
\int_0^2(x^2+1)\,dx=\left[\frac{x^3}3+x\right]_0^2=\frac83+2=\frac{14}3\approx4.67
$$

$4.67$ is between 2 and 10, so the result agrees with the estimate.

This check finds big mistakes, for example a wrong sign, a forgotten term, a wrong power in the antiderivative, or wrong limits. It does not find small mistakes, if the wrong result is still between 2 and 10.
