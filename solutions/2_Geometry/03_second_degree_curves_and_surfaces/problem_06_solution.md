# Exercise 6. Shifted Ellipse

## Question

Reduce

$$
4x^2+9y^2-16x+18y-11=0
$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

## Solution

I group $x$ and $y$ and complete the squares:

$$
4(x^2-4x)+9(y^2+2y)=11
$$

$$
4\left((x-2)^2-4\right)+9\left((y+1)^2-1\right)=11\quad\Longrightarrow\quad 4(x-2)^2+9(y+1)^2=36
$$

Dividing by 36:

$$
\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1
$$

The center is $(2,-1)$, the semiaxes are $3$ (along $x$) and $2$ (along $y$).

Check: from the steps above, the left side of the original equation is equal to $4(x-2)^2+9(y+1)^2-36$. At the center this is $-36$. Directly: $4\cdot4+9\cdot1-32-18-11=-36$. The two values agree.
