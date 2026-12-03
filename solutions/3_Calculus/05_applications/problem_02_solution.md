# Problem 2. Maximum Area of a Rectangle

## Question

A rectangle has perimeter $40$.

1. Write its area as a function of the length of one side.
2. Determine the domain of this function resulting from the geometry of the problem.
3. Find the dimensions that give the maximum area.
4. Justify that the point found actually gives a maximum.

## Solution

1. Let one side be $x$. The perimeter is 40, so two sides together are 20 and the other side is $20-x$:

$$
A(x)=x(20-x)=20x-x^2
$$

2. Both sides must be positive, so $0<x<20$.

3.

$$
A'(x)=20-2x=0\quad\Longrightarrow\quad x=10
$$

The other side is also $20-10=10$, so the rectangle is a $10\times10$ square with area 100.

4. $A'(x)>0$ for $x<10$ and $A'(x)<0$ for $x>10$, so the area grows and then falls: $x=10$ is a maximum. (Also $A''(x)=-2<0$, and near the ends of the domain the area goes to 0.)
