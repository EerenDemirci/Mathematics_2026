# Problem 13. A Multi-Layer Composition

## Question

For

$$
f(x)=e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

## Solution

The layers are: $x\to x^2\to\sin(x^2)\to e^{\sin(x^2)}$. The chain rule starts with the outside layer and goes inside:

$$
f'(x)=e^{\sin(x^2)}\cdot\cos(x^2)\cdot2x
$$

- $e^{\sin(x^2)}$ is the derivative of the outer layer $e^u$ (it stays the same),
- $\cos(x^2)$ is the derivative of the middle layer $\sin v$,
- $2x$ is the derivative of the inner layer $x^2$.

We go in the reverse order because the function is built from the inside to the outside, and to differentiate we "open" it from the outside: the outer derivative is taken at the inner value, and then multiplied by the derivative of the next layer.
