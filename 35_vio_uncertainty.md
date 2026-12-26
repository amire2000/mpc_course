# Lesson 35 — VIO uncertainty and sensor fusion

## Objectives
Explain the mathematical principle, reproduce the worked example, and identify its assumptions and limitations.

## Theory
An estimate is incomplete without uncertainty. Covariance encodes variance and correlations. For independent scalar Gaussian observations, precision-weighted fusion has $P=(P_1^{-1}+P_2^{-1})^{-1}$ and $\hat x=P(P_1^{-1}x_1+P_2^{-1}x_2)$. Correlated estimates cannot safely be fused using this independence assumption. Frame conventions, reset behavior and timestamps must be documented.

## Worked example
Two independent laboratory length measurements are 10±1 and 12±2, where ± indicates one standard deviation. The fused mean is 10.4 and variance 0.8.

## Python lab
Requires NumPy and, where imported, SciPy.

```python
import numpy as np
z=np.array([10.,12.]); var=np.array([1.,4.])
P=1/np.sum(1/var); mean=P*np.sum(z/var)
assert np.allclose([mean,P],[10.4,.8])
print(mean,P,np.sqrt(P))
```

## Exercises and solutions
1. Which reading has greater influence?
   **Solution:** The lower-variance reading.
2. Why not fuse two identical estimates as independent?
   **Solution:** It double-counts information.

## Completion criteria
Run the lab, explain each result, change one parameter and predict the outcome before rerunning. Identify at least one assumption that would invalidate the result.

## Scope
General control theory and laboratory or offline examples only; no aircraft-specific controller implementation or flight validation.
