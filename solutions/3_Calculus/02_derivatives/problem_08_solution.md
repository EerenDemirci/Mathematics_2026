# Problem 8. Two Exponential Functions

## Question

For

$$
f(x)=e^{2x-3}+5^x
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln5$ appears in the second.

## Solution

$$
f'(x)=2e^{2x-3}+5^x\ln5
$$

The factor 2 comes from the chain rule: $e^{2x-3}$ has the inside $2x-3$, and its derivative is 2.

The factor $\ln5$ comes from the base. We can write $5^x=e^{x\ln5}$, and then the chain rule gives the factor $\ln5$ (the derivative of $x\ln5$). Only for the base $e$ this factor is 1, because $\ln e=1$.
