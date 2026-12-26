# Lesson 40 — Numerical optimal-control transcriptions

## Objectives
Explain the mathematical principle, reproduce the worked example, and identify its assumptions and limitations.

## Theory
Single shooting eliminates states by integrating the dynamics from the initial condition. Multiple shooting introduces intermediate states and continuity constraints. Direct collocation introduces state values within intervals and enforces dynamics through polynomial defects. These formulations trade decision dimension, sparsity, numerical conditioning and integration accuracy. They are general numerical methods, not interchangeable guarantees of global optimality.

## Worked example
For $x^+=0.8x+u$, initial state 2 and inputs [0.1,0.2], single shooting yields [1.7,1.56]. In multiple shooting, those values satisfy both continuity defects exactly.

## Python lab
Requires NumPy and, where imported, SciPy.

```python
import numpy as np
u=np.array([.1,.2]); x=[2.]
for a in u: x.append(.8*x[-1]+a)
x=np.array(x); defect=x[1:]-.8*x[:-1]-u
assert np.allclose(defect,0)
print(x,defect)
```

## Exercises and solutions
1. Why does multiple shooting introduce more variables?
   **Solution:** Intermediate states become optimization variables.
2. What must be checked after collocation?
   **Solution:** Defect accuracy and independent integration error.

## Completion criteria
Run the lab, explain each result, change one parameter and predict the outcome before rerunning. Identify at least one assumption that would invalidate the result.

## Scope
General control theory and laboratory or offline examples only; no aircraft-specific controller implementation or flight validation.
