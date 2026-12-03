# Problem 4. Area Between Curves

## Question

Find the area of the region bounded by the graphs

$$
y=x
$$

and

$$
y=x^2.
$$

First find the intersection points and justify which function is greater on the relevant interval.

## Solution

Intersection points:

$$
x=x^2\quad\Longrightarrow\quad x(x-1)=0\quad\Longrightarrow\quad x=0,\ x=1
$$

On $(0,1)$ the line is above the parabola, because for a number between 0 and 1 the square is smaller (for example $\frac12>\frac14$). So:

$$
P=\int_0^1(x-x^2)\,dx=\left[\frac{x^2}2-\frac{x^3}3\right]_0^1=\frac12-\frac13=\frac16
$$

![Region between the two curves](sketch_04.svg)
