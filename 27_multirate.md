# Lesson 27 — Multirate and asynchronous systems

## Objectives
Explain the mathematical principle, reproduce the worked example, and identify its assumptions and limitations.

## Theory
A sampled measurement is associated with its acquisition time, not its arrival time. Zero-order hold means the last value is held between updates. Reusing a stale measurement does not create independent evidence. A fast process can evolve between slow observations; aliasing occurs when sampling cannot resolve high-frequency components. A scheduler should distinguish observation, computation and publication events.

## Worked example
A temperature logger samples every 0.3 s while a display refreshes every 0.1 s. At t=0.5 the latest sample is from t=0.3 and its age is 0.2 s.

## Python lab
Requires NumPy and, where imported, SciPy.

```python
import numpy as np
sample_ticks=np.arange(0,13,3)
for tick in range(13):
    last=sample_ticks[sample_ticks<=tick][-1]
    print(tick/10,last/10,(tick-last)/10)
assert sample_ticks[sample_ticks<=5][-1]==3
```

## Exercises and solutions
1. Does a faster display improve sensor bandwidth?
   **Solution:** No.
2. Why use integer ticks here?
   **Solution:** They avoid floating-point equality errors in the demonstration.

## Completion criteria
Run the lab, explain each result, change one parameter and predict the outcome before rerunning. Identify at least one assumption that would invalidate the result.

## Scope
General control theory and laboratory or offline examples only; no aircraft-specific controller implementation or flight validation.
