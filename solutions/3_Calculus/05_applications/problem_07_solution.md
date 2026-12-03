# Problem 7. Exponential Growth

## Question

Assume the model

$$
N(t)=N_0e^{kt},\qquad k>0.
$$

1. Verify by differentiation that the model satisfies the relation $N'(t)=kN(t)$.
2. Find the population doubling time.
3. Explain why the doubling time does not depend on $N_0$.

## Solution

1. Chain rule:

$$
N'(t)=N_0e^{kt}\cdot k=k\,N(t)
$$

2. Doubling time $T$: $N(T)=2N_0$.

$$
N_0e^{kT}=2N_0\quad\Longrightarrow\quad e^{kT}=2\quad\Longrightarrow\quad T=\frac{\ln2}{k}
$$

3. $N_0$ cancels in the equation. The growth is always the same percentage of the current value, so the time to get two times bigger is the same for a small or a big starting population.
