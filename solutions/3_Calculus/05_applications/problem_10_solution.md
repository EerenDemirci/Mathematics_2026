# Problem 10. A Cable Through Water and Land

## Question

Point $A$ lies on one bank of a river of width $100$ m, and point $B$ lies on the other bank, $500$ m along the bank from the point directly opposite $A$.

The cost per meter of cable underwater is twice the cost per meter of cable on land.

Build a cost function depending on the point where the cable comes out of the water, determine the domain, and find the solution that minimizes the cost.

## Solution

Let $O$ be the point on the other bank directly opposite $A$. The cable goes under water from $A$ to a point $P$ on the other bank, $x$ meters from $O$ towards $B$, and then on land from $P$ to $B$.

- under water: $\sqrt{100^2+x^2}$ m,
- on land: $500-x$ m.

If land costs $c$ per meter, water costs $2c$:

$$
C(x)=2c\sqrt{10000+x^2}+c(500-x),\qquad 0\le x\le500
$$

$$
C'(x)=c\left(\frac{2x}{\sqrt{10000+x^2}}-1\right)=0\quad\Longrightarrow\quad 2x=\sqrt{10000+x^2}\quad\Longrightarrow\quad x^2=\frac{10000}3
$$

So $x=\frac{100}{\sqrt3}\approx57.7$ m. I compare with the ends of the domain:

$$
C(0)=700c,\qquad C\left(\frac{100}{\sqrt3}\right)=(500+100\sqrt3)c\approx673.2c,\qquad C(500)\approx1019.8c
$$

The cheapest way: the cable comes out of the water about 57.7 m from the point opposite $A$, and then goes on land to $B$.
