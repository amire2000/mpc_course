# Model Predictive Control — from PID to practical MPC

Prerequisites: PID, Python, basic matrix algebra and derivatives. Start with the 1D double-integrator vehicle, then extend it to estimation, nonlinear dynamics and multiple inputs. Read in numerical order. Each lesson includes a worked example, a lab and exercises with answers. All examples are educational simulations, not certified control software.

Setup: `python -m venv .venv`, activate it, then `pip install numpy scipy matplotlib osqp`. Run Python snippets from the course directory; `mpc.py` is the shared implementation introduced in lesson 6. Later lessons reuse it. Units are SI unless otherwise stated.

## Lessons

- [MPC fundamentals](01_fundamentals.md)
- [Prediction mathematics](02_prediction.md)
- [Unconstrained optimization](03_optimization.md)
- [Constrained quadratic programming](04_constrained_qp.md)
- [Receding horizon control](05_receding_horizon.md)
- [Python implementation](06_python_implementation.md)
- [PID vs. MPC](07_pid_comparison.md)
- [MPC tuning](08_tuning.md)
- [Disturbances and model uncertainty](09_disturbances.md)
- [State estimation with Kalman filtering](10_state_estimation.md)
- [Reference trajectory tracking](11_trajectory_tracking.md)
- [Stability and recursive feasibility](12_stability_feasibility.md)
- [Nonlinear MPC](13_nonlinear_mpc.md)
- [Real-time MPC](14_real_time_mpc.md)
- [Multivariable MPC](15_multivariable_mpc.md)

## Extension: lessons 16–25

- [Lesson 16 — Coordinate systems and reference frames](16_coordinate_frames.md)
- [Lesson 17 — Rotational kinematics and attitude representation](17_rotational_kinematics.md)
- [Lesson 18 — Cascaded control architectures and Acro concepts](18_cascaded_control.md)
- [Lesson 19 — Camera projection and calibration](19_camera_projection.md)
- [Lesson 20 — Visual servoing fundamentals](20_visual_servoing.md)
- [Lesson 21 — Observability and identifiability](21_observability.md)
- [Lesson 22 — Discrete-time system identification](22_system_identification.md)
- [Lesson 23 — Output-feedback MPC](23_output_feedback_mpc.md)
- [Lesson 24 — State estimation beyond the linear Kalman filter](24_extended_kalman_filter.md)
- [Lesson 25 — Nonlinear system linearization](25_nonlinear_linearization.md)

All ten extension labs were executed using NumPy and SciPy. Examples are restricted to synthetic geometry and laboratory simulations.

## Shared code

- [mpc.py](mpc.py): prediction, constrained QP and simulation.

## Validation notes

The lesson 5 numerical trajectory was independently checked using SciPy bounded optimization. All Python snippets and the shared module were syntax checked. OSQP was not installed in the authoring environment, so the OSQP-dependent labs were not executed end to end. Install the requirements before running them. The capstone and some advanced extensions are exercises rather than completed implementations.
