# Lesson 26 — Linear time-varying MPC

## Objectives
Explain the mathematical principle, reproduce the worked example, and identify its assumptions and limitations.

## Theory
A time-varying linear system has $x_{k+1}=A_kx_k+B_ku_k+c_k$. Unlike LTI prediction, the matrices are ordered products. For two steps, $x_2=A_1A_0x_0+A_1B_0u_0+B_1u_1+A_1c_0+c_1$. The stacked prediction remains affine in the commands when the matrix schedule is fixed. A quadratic tracking cost therefore remains a QP. If the schedule depends on the unknown decision variables, this is no longer generally true. In successive linearization, a nominal trajectory is fixed while each local QP is solved.

## Worked example
Consider a laboratory thermal chamber with $a_0=0.8,a_1=0.9$, input gains $b_0=0.2,b_1=0.1$, and initial temperature deviation 5. With zero input, predictions are 4 and 3.6. The second-step input coefficients are 0.18 and 0.1. For reference zero and input penalty 0.1, solve $(G^TG+0.1I)U=-G^TFx_0$.

## Python lab
Requires NumPy and, where imported, SciPy.

```python
import numpy as np
F=np.array([.8,.9*.8])[:,None]
G=np.array([[.2,0],[.9*.2,.1]])
x=np.array([5.])
u=np.linalg.solve(G.T@G+.1*np.eye(2),-G.T@F@x)
y=F@x+G@u
assert np.allclose(y,[.8*5+.2*u[0],.9*y[0]+.1*u[1]])
print(u,y)
```

## Exercises and solutions
1. Why does matrix multiplication order matter?
   **Solution:** Matrix products generally do not commute.
2. Compare against a fixed model with a=0.8.
   **Solution:** The second free prediction becomes 3.2 rather than 3.6.

## Completion criteria
Run the lab, explain each result, change one parameter and predict the outcome before rerunning. Identify at least one assumption that would invalidate the result.

## Scope
General control theory and laboratory or offline examples only; no aircraft-specific controller implementation or flight validation.
