# Problem 15. Find the Error in the Monotonicity Analysis

## Question

For the function

$$
f(x)=x^3-3x
$$

the derivative was correctly computed as

$$
f'(x)=3(x-1)(x+1).
$$

However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty,-1)\cup(1,\infty)$, increasing on $(-1,1)$, has a local minimum at $x=-1$, and a local maximum at $x=1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

## Solution

1. The zeros of the derivative only show where the sign can change. They do not show which sign is on which interval. The student guessed the signs and got them the wrong way round: $f'(x)=3(x-1)(x+1)$ is an upward parabola (positive leading coefficient), so it is negative between its zeros and positive outside them.

2. Correct sign chart:

| interval | $(-\infty,-1)$ | $(-1,1)$ | $(1,\infty)$ |
|---|---|---|---|
| $f'(x)$ | $+$ | $-$ | $+$ |

3. $f$ is increasing on $(-\infty,-1)$ and on $(1,\infty)$, and decreasing on $(-1,1)$. So there is a local maximum at $x=-1$, with $f(-1)=-1+3=2$, and a local minimum at $x=1$, with $f(1)=1-3=-2$.

4. Test points:

- $x=-2$: $f'(-2)=3\cdot(-3)\cdot(-1)=9>0$, increasing.
- $x=0$: $f'(0)=3\cdot(-1)\cdot1=-3<0$, decreasing.
- $x=2$: $f'(2)=3\cdot1\cdot3=9>0$, increasing.
