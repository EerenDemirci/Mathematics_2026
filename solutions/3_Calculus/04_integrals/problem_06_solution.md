# Problem 6. When Does a Logarithm Appear from an Integral?

## Question

Compute

$$
\int\frac{2x}{x^2+5}\,dx.
$$

Identify the denominator as a candidate for substitution, compare the numerator with its derivative, and explain the source of the logarithm in the result.

## Solution

I take the denominator $u=x^2+5$. Its derivative is $2x$, which is exactly the numerator, so $du=2x\,dx$:

$$
\int\frac{2x}{x^2+5}\,dx=\int\frac{du}{u}=\ln|u|+C=\ln(x^2+5)+C
$$

($x^2+5>0$, so the absolute value is not needed.)

The logarithm appears because the integral has the form "derivative of the denominator over the denominator", which becomes $\int\frac1u\,du$, and $(\ln u)'=\frac1u$.
