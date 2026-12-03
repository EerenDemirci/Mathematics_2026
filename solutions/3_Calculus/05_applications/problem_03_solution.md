# Problem 3. A Box Made from Cardboard

## Question

From a $30\,\mathrm{cm}\times40\,\mathrm{cm}$ sheet, squares of side length $x$ are cut from the corners and the edges are folded up to form an open box.

Write the volume as a function of $x$, determine the physically meaningful domain, and find the value of $x$ for which the volume is greatest.

## Solution

After cutting squares with side $x$, the bottom of the box is $(40-2x)\times(30-2x)$ and the height is $x$:

$$
V(x)=x(30-2x)(40-2x)=4x^3-140x^2+1200x
$$

Domain: all lengths must be positive, so $x>0$ and $30-2x>0$, which gives $0<x<15$.

$$
V'(x)=12x^2-280x+1200=4(3x^2-70x+300)=0
$$

$$
x=\frac{70\pm\sqrt{4900-3600}}{6}=\frac{35\pm5\sqrt{13}}{3}
$$

This gives $x\approx5.66$ or $x\approx17.68$. Only $x\approx5.66$ is in the domain.

$V'$ is positive before $5.66$ and negative after it, so this is a maximum:

$$
x=\frac{35-5\sqrt{13}}{3}\approx5.66\,\mathrm{cm},\qquad V\approx3032\,\mathrm{cm}^3
$$

Check with values near it: $V(5)=3000$, $V(5.5)=3030.5$, $V(6)=3024$, all smaller.
