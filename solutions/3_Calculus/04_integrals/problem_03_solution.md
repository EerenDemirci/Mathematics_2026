# Problem 3. Recognizing Basic Antiderivatives

## Question

Compute

$$
\int\left(2e^x+3\cos x-4\sin x\right)\,dx.
$$

Match each term with a known derivative and verify the entire result with one differentiation.

## Solution

I use known derivatives:

- $(e^x)'=e^x$, so $\int2e^x\,dx=2e^x$,
- $(\sin x)'=\cos x$, so $\int3\cos x\,dx=3\sin x$,
- $(\cos x)'=-\sin x$, so $\int(-4\sin x)\,dx=4\cos x$.

$$
\int(2e^x+3\cos x-4\sin x)\,dx=2e^x+3\sin x+4\cos x+C
$$

Check: $(2e^x+3\sin x+4\cos x)'=2e^x+3\cos x-4\sin x$.
