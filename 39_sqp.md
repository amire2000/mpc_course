# Lesson 39 — Sequential Quadratic Programming

## Objectives
Explain the mathematical principle, reproduce the worked example, and identify its assumptions and limitations.

## Theory
SQP approximates a smooth constrained nonlinear program with successive QPs. At iterate $z_j$, use a quadratic model of the Lagrangian and linearized constraints. Solve for step $d$, then update $z_{j+1}=z_j+\alpha d$. Merit functions, trust regions or line search can improve globalization. Local convergence does not imply a global optimum.

## Worked example
For unconstrained $f(z)=z^4+z^2$, Newton method is the unconstrained SQP special case: $d=-(4z^3+2z)/(12z^2+2)$. Starting from 1, the first step is -3/7.

## Python lab
Requires NumPy and, where imported, SciPy.

```python
z=1.
for i in range(8):
    d=-(4*z**3+2*z)/(12*z*z+2)
    z+=d
    print(i,z)
assert abs(z)<1e-8
```

## Exercises and solutions
1. Why approximate constraints linearly?
   **Solution:** To obtain a tractable local QP.
2. Why might full steps fail?
   **Solution:** The approximation may be poor far from the solution.

## Completion criteria
Run the lab, explain each result, change one parameter and predict the outcome before rerunning. Identify at least one assumption that would invalidate the result.

## Scope
General control theory and laboratory or offline examples only; no aircraft-specific controller implementation or flight validation.
