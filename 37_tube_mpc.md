# Lesson 37 — Tube MPC

## Objectives
Explain the mathematical principle, reproduce the worked example, and identify its assumptions and limitations.

## Theory
Tube MPC separates nominal motion from a bounded error system. In the standard linear formulation $x=z+e$ and the error evolves under a stabilizing ancillary law. A robust positively invariant set contains the error for all allowed disturbances. Nominal constraints are tightened using the Pontryagin difference so that the actual state remains inside the original constraints. Existence depends on dynamics and disturbance bounds.

## Worked example
For the abstract scalar error recurrence $e^+=0.5e+w$, $|w|\leq0.2$, the interval [-0.4,0.4] is invariant because $0.5(0.4)+0.2=0.4$. A nominal bound corresponding to actual limit 2 is 1.6.

## Python lab
Requires NumPy and, where imported, SciPy.

```python
import numpy as np
E=.2/(1-.5)
e=np.linspace(-E,E,21); w=np.linspace(-.2,.2,21)
assert np.max(np.abs(.5*e[:,None]+w))<=E+1e-9
print(E,2-E)
```

## Exercises and solutions
1. Why tighten constraints?
   **Solution:** To reserve room for bounded error.
2. Is a bounded disturbance assumption necessary for this interval?
   **Solution:** Yes.

## Completion criteria
Run the lab, explain each result, change one parameter and predict the outcome before rerunning. Identify at least one assumption that would invalidate the result.

## Scope
General control theory and laboratory or offline examples only; no aircraft-specific controller implementation or flight validation.
