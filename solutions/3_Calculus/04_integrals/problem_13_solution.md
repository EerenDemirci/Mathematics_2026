# Problem 13. An Integral Depending on the Upper Limit

## Question

Let

$$
F(x)=\int_0^x(t^2+1)\,dt.
$$

Determine $F(x)$, compute $F'(x)$, and compare the result with the integrand. Explain in your own words why the height of the function describes the local rate of increase of the accumulated area.

## Solution

$$
F(x)=\int_0^x(t^2+1)\,dt=\left[\frac{t^3}3+t\right]_0^x=\frac{x^3}3+x
$$

$$
F'(x)=x^2+1
$$

This is exactly the function under the integral.

$F(x)$ is the area under the graph from 0 to $x$. If I move $x$ a little to the right by $h$, I add a thin strip with width $h$ and height about $f(x)$. So the area grows by about $f(x)\cdot h$, and the rate of growth is $f(x)$. A higher graph means the area grows faster.
