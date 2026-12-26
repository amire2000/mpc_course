# Lesson 33 — Simulation and validation

## Objectives
Explain the mathematical principle, reproduce the worked example, and identify its assumptions and limitations.

## Theory
Verification asks whether code implements its specification; validation asks whether the model represents the intended physical system. Use deterministic unit tests, randomized scenarios with fixed seeds, boundary tests, and regression tests. Report distributions, not just mean performance. A simulation passing its tests is not evidence of hardware safety unless model fidelity and operational assumptions are established.

## Worked example
A laboratory temperature model is $x^+=0.9x$. For x=10 after three steps the result must be 7.29. Test the recurrence and compare to the analytical formula.

## Python lab
Requires NumPy and, where imported, SciPy.

```python
import numpy as np
rng=np.random.default_rng(42)
for x0 in rng.uniform(-10,10,100):
    x=x0
    for _ in range(3): x=.9*x
    assert np.isclose(x,x0*.9**3)
print('100 recurrence tests passed')
```

## Exercises and solutions
1. Why fix the random seed?
   **Solution:** Reproducibility of failures.
2. Does passing this test validate a physical heater?
   **Solution:** No, it verifies only the mathematical recurrence.

## Completion criteria
Run the lab, explain each result, change one parameter and predict the outcome before rerunning. Identify at least one assumption that would invalidate the result.

## Scope
General control theory and laboratory or offline examples only; no aircraft-specific controller implementation or flight validation.
