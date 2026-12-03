# Problem 5. The Chain Rule as Working Through Layers

## Question

For

$$
f(x)=(3x^2-2x+1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

## Solution

The outer function is $u^5$ and the inner function is $u=3x^2-2x+1$. Their derivatives:

$$
(u^5)'=5u^4,\qquad u'=6x-2
$$

The chain rule multiplies them:

$$
f'(x)=5(3x^2-2x+1)^4(6x-2)
$$

The extra factor $(6x-2)$ is the derivative of the inside. It shows how fast the inside changes, and this speed multiplies the change of the outer function.
