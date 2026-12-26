# Lesson 32 — Measurement quality and dropout

## Objectives
Explain the mathematical principle, reproduce the worked example, and identify its assumptions and limitations.

## Theory
Missing observations must be represented explicitly, not as zero-valued measurements. Confidence scores are not automatically calibrated probabilities. A quality-monitoring system can distinguish valid, stale, missing and implausible data. In a safety-critical system, invalid observations should trigger an independently validated safe state rather than continued reliance on unknown information. This lesson focuses on offline sensor-log analysis.

## Worked example
A laboratory sensor produces [10, NaN, 11, NaN, NaN]. There are two valid samples and three missing samples; the longest missing run is two.

## Python lab
Requires NumPy and, where imported, SciPy.

```python
import numpy as np
z=np.array([10,np.nan,11,np.nan,np.nan])
valid=np.isfinite(z); run=longest=0
for v in valid:
    run=0 if v else run+1
    longest=max(longest,run)
print(valid.mean(),longest)
assert longest==2
```

## Exercises and solutions
1. Why is replacing missing values with zero dangerous?
   **Solution:** Zero may be a valid observation and changes statistics.
2. Can confidence alone establish safety?
   **Solution:** No; calibration and independent validation are needed.

## Completion criteria
Run the lab, explain each result, change one parameter and predict the outcome before rerunning. Identify at least one assumption that would invalidate the result.

## Scope
General control theory and laboratory or offline examples only; no aircraft-specific controller implementation or flight validation.
