# Exercise 15. Recognition and Sketch Without a Given Name

## Question

Consider the two equations:

$$
4x^2+9y^2-8x+36y+4=0,
$$

$$
4x^2+y^2=z^2.
$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z=c$ and the cross-sections by the planes $x=0$ and $y=0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

## Solution

**First equation.** I complete the squares:

$$
4(x^2-2x)+9(y^2+4y)+4=0\quad\Longrightarrow\quad 4(x-1)^2-4+9(y+2)^2-36+4=0
$$

$$
4(x-1)^2+9(y+2)^2=36\quad\Longrightarrow\quad \frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1
$$

This is an ellipse with center $(1,-2)$, semiaxes $3$ (horizontal) and $2$ (vertical). Its vertices are $(4,-2)$, $(-2,-2)$, $(1,0)$ and $(1,-4)$.

**Second equation**, $4x^2+y^2=z^2$. First the cross-sections:

- $z=c$: $4x^2+y^2=c^2$, so $\frac{x^2}{c^2/4}+\frac{y^2}{c^2}=1$. This is an ellipse with semiaxis $\frac{|c|}{2}$ along $x$ and $|c|$ along $y$. For $c=0$ it is only a point. The ellipses grow when $|c|$ grows.
- $x=0$: $y^2=z^2$, two lines $y=\pm z$.
- $y=0$: $4x^2=z^2$, two lines $x=\pm\frac z2$. They are steeper than in the plane $x=0$, because of the factor 4.

Straight lines through the origin and growing ellipses at every height: this is a cone with an elliptic cross-section (elliptic cone), narrower in the $x$ direction.

![Sketch of the ellipse and the elliptic cone](sketch_15.svg)
