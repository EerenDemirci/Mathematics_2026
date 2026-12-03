# Problem 15. Recovering a Function from Its Derivative and a Condition

## Question

The function $F$ satisfies

$$
F'(x)=2xe^{x^2}
$$

and

$$
F(0)=3.
$$

1. Recognize the method needed to find the function $F$.
2. Determine the entire family of functions with the given derivative.
3. Use the condition $F(0)=3$ to determine the correct constant.
4. Verify the final result by differentiation and substitution of $x=0$.

## Solution

1. I need a function whose derivative is $2xe^{x^2}$, so I integrate. The factor $2x$ is the derivative of $x^2$, so I use substitution with $u=x^2$.

2.

$$
F(x)=\int2xe^{x^2}\,dx=\int e^u\,du=e^{x^2}+C
$$

3. $F(0)=e^0+C=1+C=3$, so $C=2$:

$$
F(x)=e^{x^2}+2
$$

4. Check: $F'(x)=e^{x^2}\cdot2x$, which is the given derivative, and $F(0)=1+2=3$.
