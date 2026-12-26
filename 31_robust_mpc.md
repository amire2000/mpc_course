# Lesson 31 — Robust MPC and uncertainty

## Objectives
Explain the mathematical principle, reproduce the worked example, and identify its assumptions and limitations.

## Theory
Nominal MPC assumes its prediction model is correct. Robust optimization considers an uncertainty set $\mathcal W$ and may minimize worst-case cost $\min_U\max_{w\in\mathcal W}J(U,w)$. Robust feasibility requires constraints to hold for every admissible disturbance. Model uncertainty and measurement noise are different; choosing a set that is too small invalidates guarantees, while a large set may be conservative.

## Worked example
A storage tank prediction is $x^+=x+u+w$, with $x=4$, $w\in[-0.3,0.3]$ and capacity 5. The robust upper bound is $u\leq0.7$, whereas the nominal bound is 1.

## Python lab
Requires NumPy and, where imported, SciPy.

```python
import numpy as np
w=np.linspace(-.3,.3,101)
for u in [.7,1.]: print(u,np.max(4+u+w))
assert np.max(4+.7+w)<=5+1e-9
```

## Exercises and solutions
1. Is worst-case design identical to expected-cost design?
   **Solution:** No.
2. What if the disturbance exceeds its assumed set?
   **Solution:** The stated robust guarantee no longer applies.

## Completion criteria
Run the lab, explain each result, change one parameter and predict the outcome before rerunning. Identify at least one assumption that would invalidate the result.

## Scope
General control theory and laboratory or offline examples only; no aircraft-specific controller implementation or flight validation.
