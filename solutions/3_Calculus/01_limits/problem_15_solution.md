# Exercise 15. Observation Versus Proof

## Question

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

## Solution

**Sequence:** $a_n=\left(1+\frac1n\right)^n$ from Exercise 5.

| $n$ | 10 | 100 | 1000 | 10000 |
|---|---|---|---|---|
| $a_n$ | 2.59374 | 2.70481 | 2.71692 | 2.71815 |

**Function:** $f(x)=\frac{\sqrt x-2}{x-4}$ from Exercise 8, near $x=4$.

| from the left $x$ | 3.9 | 3.99 | 3.999 |
|---|---|---|---|
| $f(x)$ | 0.251582 | 0.250156 | 0.250016 |

| from the right $x$ | 4.1 | 4.01 | 4.001 |
|---|---|---|---|
| $f(x)$ | 0.248457 | 0.249844 | 0.249984 |

![Sketch of the sequence and the function](sketch_15.svg)

The observations agree with the analytical results: the sequence comes close to $e\approx2.71828$, and the function comes close to $\frac14=0.25$ from both sides.

But this is not a proof. A table shows only finitely many numbers and a sketch shows only a picture. The limit is a statement about all $n$ (or all $x$ close to 4), and something could change between or after the values we checked. Only the algebraic calculation in Exercises 5 and 8 shows the limit for all cases.
