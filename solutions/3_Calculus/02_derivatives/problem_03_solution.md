# Problem 3. The Product Rule — Why Is It Needed?

## Question

For

$$
f(x)=(x^2+1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea

$$
f'(x)\stackrel{?}{=}(2x)e^x
$$

and explain which term is missing.

## Solution

The function is a product of $x^2+1$ and $e^x$, so I use the product rule $(uv)'=u'v+uv'$:

$$
f'(x)=2x\,e^x+(x^2+1)e^x=(x^2+2x+1)e^x=(x+1)^2e^x
$$

The wrong idea $(2x)e^x$ only takes the derivative of the first factor. It forgets the second term $(x^2+1)e^x$, where the first factor stays and the second factor $e^x$ is differentiated.

For example at $x=0$ the correct value is $f'(0)=1$, but the wrong formula gives $0$.
