# Lesson 41 — Real-time iteration and solver internals

## Objectives
Explain the mathematical principle, reproduce the worked example, and identify its assumptions and limitations.

## Theory
RTI is a computational strategy for nonlinear optimal control that performs a limited local optimization update per cycle, often one SQP step. Its effectiveness relies on good local approximations and suitable regularity; one step is not a general convergence guarantee. Benchmark numerical software with monotonic clocks, warm-up, representative cases, residual checks and tail latency. Report deadline misses as well as average execution time.

## Worked example
A generic numerical benchmark records durations [1,2,3,20] ms. Its mean is 6.5 ms, but a 5 ms budget is missed once.

## Python lab
Requires NumPy and, where imported, SciPy.

```python
import numpy as np
samples=np.array([1.,2.,3.,20.])
print('mean',samples.mean(),'max',samples.max(),'miss fraction',(samples>5).mean())
assert np.isclose(samples.mean(),6.5) and (samples>5).sum()==1
```

## Exercises and solutions
1. Why is mean latency insufficient?
   **Solution:** Rare slow executions may dominate deadline violations.
2. Does one SQP iteration guarantee optimality?
   **Solution:** No.

## Completion criteria
Run the lab, explain each result, change one parameter and predict the outcome before rerunning. Identify at least one assumption that would invalidate the result.

## Scope
General control theory and laboratory or offline examples only; no aircraft-specific controller implementation or flight validation.
