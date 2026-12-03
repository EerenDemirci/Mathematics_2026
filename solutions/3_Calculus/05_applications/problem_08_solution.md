# Problem 8. Number of Requests Handled by a Server

## Question

The rate at which requests arrive at a server during the first 5 minutes is described by the function

$$
r(t)=100+20t\quad [\mathrm{requests/min}],\qquad 0\le t\le5.
$$

1. Compute the total number of requests that arrived during this time.
2. Compute the average rate of incoming requests over this interval.
3. Compare the average rate with the values $r(0)$ and $r(5)$.

## Solution

1. The total number is the integral of the rate:

$$
\int_0^5(100+20t)\,dt=\left[100t+10t^2\right]_0^5=500+250=750\ \mathrm{requests}
$$

2. Average rate:

$$
\frac{750}{5}=150\ \mathrm{requests/min}
$$

3. $r(0)=100$ and $r(5)=200$. The average 150 is exactly in the middle, because the rate grows linearly (the graph is a straight line, so the area is a trapezoid).
