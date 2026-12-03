# Exercise 2. Different Growth Rates

## Question

Compute

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Solution

In the first limit the denominator has the higher degree. I divide by $n^2$:

$$
\frac{3n+1}{n^2+4}=\frac{\frac3n+\frac{1}{n^2}}{1+\frac4{n^2}}\to\frac{0}{1}=0
$$

In the second limit the numerator has the higher degree. I divide by $n^2$:

$$
\frac{2n^3-n}{5n^2+1}=\frac{2n-\frac1n}{5+\frac1{n^2}}\to\infty
$$

because the numerator grows without bound and the denominator goes to 5.

General observation for a quotient of polynomials:

- degree of the numerator smaller → the limit is 0,
- the same degree → the limit is the quotient of the leading coefficients (as in Exercise 1),
- degree of the numerator bigger → the limit is $\pm\infty$.
