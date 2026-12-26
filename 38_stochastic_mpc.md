# Lesson 38 — Stochastic MPC and chance constraints

## Objectives
Explain the mathematical principle, reproduce the worked example, and identify its assumptions and limitations.

## Theory
A chance constraint has form $\Pr(g(x)\leq0)\geq1-\epsilon$. For a scalar Gaussian $X\sim\mathcal N(\mu,\sigma^2)$, $\Pr(X\leq b)\geq1-\epsilon$ is equivalent to $\mu+\Phi^{-1}(1-\epsilon)\sigma\leq b$. This result depends on the Gaussian model. Individual chance constraints do not automatically imply the same joint probability across many events; the union bound is one conservative approach.

## Worked example
For a laboratory reading with mean 8 and standard deviation 1, the 95% one-sided quantile is 9.645. An upper limit of 10 is therefore satisfied under the assumed distribution.

## Python lab
Requires NumPy and, where imported, SciPy.

```python
from scipy.stats import norm
mu,sigma=8,1
q=mu+sigma*norm.ppf(.95)
print(q,norm.cdf((10-mu)/sigma))
assert q<10
```

## Exercises and solutions
1. What if the distribution has heavy tails?
   **Solution:** Gaussian quantiles may underestimate risk.
2. Does 95% per step mean 95% across 10 steps?
   **Solution:** No.

## Completion criteria
Run the lab, explain each result, change one parameter and predict the outcome before rerunning. Identify at least one assumption that would invalidate the result.

## Scope
General control theory and laboratory or offline examples only; no aircraft-specific controller implementation or flight validation.
