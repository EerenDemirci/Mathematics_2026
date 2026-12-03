# Exercise 8. A Square Root in a Function Limit

## Question

Compute

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

## Solution

At $x=4$ we get $\frac00$. I multiply by $\sqrt x+2$ and use $(\sqrt x-2)(\sqrt x+2)=x-4$:

$$
\frac{\sqrt x-2}{x-4}=\frac{\sqrt x-2}{(\sqrt x-2)(\sqrt x+2)}=\frac{1}{\sqrt x+2}
$$

So

$$
\lim_{x\to4}\frac{\sqrt x-2}{x-4}=\frac1{2+2}=\frac14
$$

This is the same idea as in Exercise 3: the formula $(a-b)(a+b)=a^2-b^2$ removes the square root, and then the problem disappears.
