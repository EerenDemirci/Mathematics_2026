# Problem 9. An Oblique Asymptote

## Question

Analyze the asymptotes of

$$
f(x)=\frac{x^2+1}{x-1}.
$$

Perform polynomial division and explain why the remainder term vanishes for large $|x|$.

## Solution

Vertical asymptote: the denominator is 0 at $x=1$ and the numerator is 2 there, so $x=1$ is a vertical asymptote.

Polynomial division:

$$
x^2+1=(x-1)(x+1)+2\quad\Longrightarrow\quad f(x)=x+1+\frac{2}{x-1}
$$

For large $|x|$ the remainder $\frac{2}{x-1}$ goes to 0, because the top stays 2 and the bottom grows without bound. So the graph comes close to the line

$$
y=x+1
$$

which is the oblique asymptote (for $x\to\infty$ and for $x\to-\infty$).
