# Lesson 34 — Visual-inertial odometry fundamentals

## Objectives
Explain the mathematical principle, reproduce the worked example, and identify its assumptions and limitations.

## Theory
VIO combines visual observations and inertial measurements to estimate motion. Common approaches use filtering or sliding-window optimization. A state can include pose, velocity and inertial biases; camera calibration and time synchronization matter. Monocular vision alone has metric scale ambiguity; inertial information can help under suitable motion and calibration. Global position and heading may remain gauge freedoms without external references. This lab illustrates scale ambiguity using synthetic static geometry, not a navigation implementation.

## Worked example
For normalized image coordinates $(X/Z,Y/Z)$, points (1,2,5) and (2,4,10) both project to (0.2,0.4).

## Python lab
Requires NumPy and, where imported, SciPy.

```python
import numpy as np
p=np.array([1.,2.,5.])
project=lambda q:q[:2]/q[2]
for scale in [.5,1,2,10]:
    assert np.allclose(project(scale*p),project(p))
print(project(p))
```

## Exercises and solutions
1. Can a single monocular projection reveal metric distance?
   **Solution:** Not without additional information.
2. Does VIO guarantee drift-free global pose?
   **Solution:** No.

## Completion criteria
Run the lab, explain each result, change one parameter and predict the outcome before rerunning. Identify at least one assumption that would invalidate the result.

## Scope
General control theory and laboratory or offline examples only; no aircraft-specific controller implementation or flight validation.
