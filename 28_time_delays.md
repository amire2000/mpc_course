# Lesson 28 — Measurement and computation delays

## Objectives
Explain the mathematical principle, reproduce the worked example, and identify its assumptions and limitations.

## Theory
A pure delay has transfer function $e^{-s\tau}$, magnitude one and phase $-\omega\tau$. Delays can reduce phase margin even when signal amplitude is unchanged. Distinguish transport delay, sampling delay, processing time and jitter. For a fixed discrete delay $d$, a recorded sequence satisfies $y_k=x_{k-d}$. Timestamped logs allow offline comparison without confusing the event time and receipt time.

## Worked example
A laboratory signal at 2 Hz delayed by 0.1 s has phase lag 72 degrees. At 5 Hz the same delay produces 180 degrees.

## Python lab
Requires NumPy and, where imported, SciPy.

```python
import numpy as np
for f in [1,2,5]: print(f,360*f*.1)
x=np.arange(10.)
y=np.r_[np.full(2,np.nan),x[:-2]]
assert np.allclose(y[2:],x[:-2])
print(y)
```

## Exercises and solutions
1. Can a low-pass filter remove transport delay?
   **Solution:** No; it can introduce additional phase lag.
2. What distinguishes jitter from fixed latency?
   **Solution:** Jitter is variation in the latency.

## Completion criteria
Run the lab, explain each result, change one parameter and predict the outcome before rerunning. Identify at least one assumption that would invalidate the result.

## Scope
General control theory and laboratory or offline examples only; no aircraft-specific controller implementation or flight validation.
