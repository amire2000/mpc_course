# Lesson 36 — Moving Horizon Estimation

## Objectives
Explain the mathematical principle, reproduce the worked example, and identify its assumptions and limitations.

## Theory
MHE estimates a state trajectory over a finite window. A typical objective combines an arrival cost, process residuals and measurement residuals. Unlike an ordinary Kalman filter, MHE naturally accommodates explicit constraints and nonlinear residuals at the price of solving an optimization problem. The arrival cost summarizes information before the window; neglecting it can discard useful evidence.

## Worked example
Estimate a constant laboratory temperature from readings 9, 11, 10 and prior mean 8 with equal unit weights. The least-squares estimate is (9+11+10+8)/4=9.5.

## Python lab
Requires NumPy and, where imported, SciPy.

```python
import numpy as np
z=np.array([9.,11.,10.,8.]); A=np.ones((4,1))
x=np.linalg.lstsq(A,z,rcond=None)[0]
assert np.allclose(x,[9.5])
print(x)
```

## Exercises and solutions
1. How does MHE differ from MPC?
   **Solution:** MHE estimates past/current states; MPC chooses future inputs.
2. What is the arrival cost for?
   **Solution:** Summarizing information before the estimation window.

## Completion criteria
Run the lab, explain each result, change one parameter and predict the outcome before rerunning. Identify at least one assumption that would invalidate the result.

## Scope
General control theory and laboratory or offline examples only; no aircraft-specific controller implementation or flight validation.
