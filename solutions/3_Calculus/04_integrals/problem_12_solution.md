# Problem 12. Symmetry, Sign, and Absolute Value

## Question

Compare

$$
\int_{-2}^{2}x\,dx
$$

and

$$
\int_{-2}^{2}|x|\,dx.
$$

Before calculating, predict the results from symmetry and a sketch, then carry out the calculation and explain the difference.

## Solution

Prediction: $y=x$ is symmetric about the origin, so the triangle below the axis on $[-2,0]$ and the triangle above on $[0,2]$ cancel. I expect 0. The graph $y=|x|$ is above the axis everywhere, so the two triangles (each with area 2) add up. I expect 4.

Calculation:

$$
\int_{-2}^{2}x\,dx=\left[\frac{x^2}2\right]_{-2}^{2}=2-2=0
$$

$$
\int_{-2}^{2}|x|\,dx=2\int_0^2x\,dx=2\left[\frac{x^2}2\right]_0^2=4
$$

The difference: in the first integral the negative values on the left cancel the positive values on the right. The absolute value makes all values positive, so nothing cancels.

![Sketch of y = x and y = |x|](sketch_12.svg)
