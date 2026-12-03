# Exercise 12. Recognizing a Surface from Cross-Sections

## Question

A certain surface has the following properties:
- the cross-section $z=0$ is a point,
- for $z>0$, the cross-sections $z=\mathrm{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Solution

I propose:

$$
z=x^2+y^2
$$

It has all three properties:

- $z=0$ gives $x^2+y^2=0$, which is only the point $(0,0)$.
- $z=c>0$ gives $x^2+y^2=c$, a circle with radius $\sqrt c$, and this radius grows when $c$ grows.
- A vertical plane through the $Oz$ axis, for example $y=0$, gives $z=x^2$, which is a parabola. Every other such plane gives the same parabola, because the surface is the same in all directions around the $z$-axis.

(Any $z=k(x^2+y^2)$ with $k>0$ also works.)
