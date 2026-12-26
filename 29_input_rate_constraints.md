# Lesson 29 — Input-rate constraints and actuator dynamics

## Objectives
Explain the mathematical principle, reproduce the worked example, and identify its assumptions and limitations.

## Theory
Magnitude constraints bound $u_k$; rate constraints bound $u_k-u_{k-1}$. For stacked scalar inputs, a bidiagonal difference matrix $D$ with diagonal 1 and subdiagonal -1 gives $\Delta U=DU-[u_{-1},0,\ldots]^T$. A rate penalty $\lambda\|\Delta U\|^2$ is quadratic. A first-order actuator model is $a_{k+1}=\alpha a_k+(1-\alpha)u_k$, with $0<\alpha<1$. Rate limits and actuator dynamics are distinct.

## Worked example
A laboratory heater has previous command 1 and maximum change 0.2 per sample. The requested sequence [1.1, 1.3, 1.8] has increments [0.1, 0.2, 0.5]; the final increment violates the limit.

## Python lab
Requires NumPy and, where imported, SciPy.

```python
import numpy as np
u=np.array([1.1,1.3,1.8]); prev=1.
D=np.eye(3)-np.eye(3,k=-1)
delta=D@u-np.array([prev,0,0])
print(delta,np.abs(delta)<=.2+1e-9)
assert np.allclose(delta,[.1,.2,.5])
```

## Exercises and solutions
1. Does bounding magnitude guarantee smoothness?
   **Solution:** No.
2. Why include the previous command?
   **Solution:** The first planned increment starts from the actual prior command.

## Completion criteria
Run the lab, explain each result, change one parameter and predict the outcome before rerunning. Identify at least one assumption that would invalidate the result.

## Scope
General control theory and laboratory or offline examples only; no aircraft-specific controller implementation or flight validation.
