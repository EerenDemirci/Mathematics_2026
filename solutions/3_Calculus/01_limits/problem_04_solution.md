# Exercise 4. Powers and Oscillation

## Question

Analyze

$$
\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.
$$

For each sequence, describe the type of behavior and justify your answer.

## Solution

- $\left(\frac23\right)^n$: the base is between $-1$ and $1$, so every power is smaller. It converges to 0.
- $\left(\frac32\right)^n$: the base is bigger than 1, so the terms grow without bound. It diverges to $+\infty$.
- $(-1)^n$: the terms are $-1,1,-1,1,\ldots$ They jump between two values and do not come close to one number, so the sequence diverges (oscillates).
- $\frac{(-1)^n}{n}$: the sign changes, but $\left|\frac{(-1)^n}{n}\right|=\frac1n\to0$. So the terms come closer and closer to 0, and the sequence converges to 0.

The last two show that oscillation alone does not decide: if the jumps get smaller and go to 0, the sequence still converges.
