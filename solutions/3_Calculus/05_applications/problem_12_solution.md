# Problem 12. Complete Model and Computer Verification

## Question

A museum wants to create a rectangular exhibition room next to an existing straight wall. The side along the wall does not need to be built. The remaining three sides are to be constructed to two different standards: the two sides perpendicular to the wall cost $300\ \mathrm{PLN/m}$ each, while the side parallel to the wall costs $500\ \mathrm{PLN/m}$. The budget is $30\,000\ \mathrm{PLN}$.

Build a model that maximizes the area of the room and prepare a complete analysis containing:

- definition of variables and units,
- mathematical model,
- domain resulting from the problem statement,
- computation of the derivative,
- determination and verification of the optimum,
- interpretation of the result,
- graph of the objective function,
- numerical verification of several values near the optimum found.

Finally, indicate which part of the solution required modeling the problem and which part was only the execution of the calculation. Produce the graph and computer calculations only after completing the mathematical solution, and treat them as verification.

## Solution

**Variables and units.** $x$ = length of each side perpendicular to the wall (m), $y$ = length of the side parallel to the wall (m), $A$ = area (m²).

**Model.** The budget:

$$
2\cdot300x+500y=30000\quad\Longrightarrow\quad y=60-1.2x
$$

The area:

$$
A(x)=xy=60x-1.2x^2
$$

**Domain.** $x>0$ and $y>0$, so $60-1.2x>0$, which gives $0<x<50$.

**Derivative and optimum.**

$$
A'(x)=60-2.4x=0\quad\Longrightarrow\quad x=25
$$

$A''(x)=-2.4<0$, so this is a maximum. Then $y=60-30=30$ and

$$
A=25\cdot30=750\ \mathrm{m}^2
$$

**Interpretation.** The room should be 25 m deep (perpendicular to the wall) and 30 m long along the wall. Cost check: $600\cdot25+500\cdot30=15000+15000=30000$ PLN. At the optimum the money is split equally between the two perpendicular sides and the parallel side.

**Graph of the objective function.**

![Graph of A(x)](sketch_12.svg)

**Numerical check near the optimum.**

```python
for x in [24, 24.5, 25, 25.5, 26]:
    print(x, 60*x - 1.2*x**2)
```

| $x$ | 24 | 24.5 | 25 | 25.5 | 26 |
|---|---|---|---|---|---|
| $A(x)$ | 748.8 | 749.7 | 750 | 749.7 | 748.8 |

The largest value is at $x=25$, as calculated.

**Modeling and calculation.** Modeling was choosing the variables, writing the budget equation with two different prices, getting $y=60-1.2x$, and finding the domain $0<x<50$. The rest (derivative, solving $A'=0$, checking the maximum) was only calculation.
