# Lesson 30 — Soft constraints and slack variables

## Objectives
Explain the mathematical principle, reproduce the worked example, and identify its assumptions and limitations.

## Theory
A constraint $g(x)\leq b$ may be softened as $g(x)\leq b+s$, $s\geq0$. Add $\rho s$ or $\rho s^2$ to the cost. Slack represents a deliberate violation of a preference; physical safety limits should not be treated as arbitrary preferences. A linear penalty may be exact under suitable multiplier conditions; a quadratic penalty generally permits a small violation even when zero slack is feasible.

## Worked example
Minimize $(x-3)^2+10s^2$ subject to $x\leq2+s$, $s\geq0$. At the optimum $s=x-2=1/11$ and $x=23/11$.

## Python lab
Requires NumPy and, where imported, SciPy.

```python
import numpy as np
from scipy.optimize import minimize
r=minimize(lambda z:(z[0]-3)**2+10*z[1]**2,[2,0],bounds=[(None,None),(0,None)],constraints=[{'type':'ineq','fun':lambda z:2+z[1]-z[0]}],tol=1e-10)
assert r.success and np.allclose(r.x,[23/11,1/11],atol=1e-5)
print(r.x)
```

## Exercises and solutions
1. What happens as the quadratic penalty increases?
   **Solution:** Violation generally shrinks, but need not vanish at finite penalty.
2. Does slack guarantee overall feasibility?
   **Solution:** No, remaining hard constraints may be incompatible.

## Completion criteria
Run the lab, explain each result, change one parameter and predict the outcome before rerunning. Identify at least one assumption that would invalidate the result.

## Scope
General control theory and laboratory or offline examples only; no aircraft-specific controller implementation or flight validation.
