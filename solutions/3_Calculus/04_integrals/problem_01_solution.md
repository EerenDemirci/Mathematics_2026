# Problem 1. Antiderivative and Verification

## Question

For

$$
f(x)=3x^2-4x+5
$$

find one antiderivative $F(x)$. Write the entire family of antiderivatives, verify the result by differentiation, and explain the meaning of the constant $C$.

## Solution

I look for a function whose derivative is $f$. I reverse the power rule for each term:

$$
F(x)=x^3-2x^2+5x
$$

The whole family:

$$
\int(3x^2-4x+5)\,dx=x^3-2x^2+5x+C
$$

Check: $(x^3-2x^2+5x+C)'=3x^2-4x+5=f(x)$.

The constant $C$ is there because the derivative of any constant is 0. So there is not only one antiderivative, but infinitely many, and they differ only by a constant (their graphs are moved up or down).
