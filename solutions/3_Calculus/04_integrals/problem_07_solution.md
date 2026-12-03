# Problem 7. Integration by Parts as Reversing the Product Rule

## Question

Compute

$$
\int xe^x\,dx.
$$

First write the product differentiation rule and, on that basis, explain the meaning of the integration-by-parts formula. Verify the result by differentiation.

## Solution

The product rule is $(uv)'=u'v+uv'$. If I integrate both sides and move one term, I get the integration-by-parts formula:

$$
\int uv'\,dx=uv-\int u'v\,dx
$$

So integration by parts is the product rule used backwards.

I take $u=x$ and $v'=e^x$, so $u'=1$ and $v=e^x$:

$$
\int xe^x\,dx=xe^x-\int e^x\,dx=xe^x-e^x+C=(x-1)e^x+C
$$

Check: $\left((x-1)e^x\right)'=e^x+(x-1)e^x=xe^x$.
