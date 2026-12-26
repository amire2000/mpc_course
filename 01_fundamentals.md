# Lesson 01 — MPC fundamentals

> **Big idea:** MPC is like a driver who looks a few steps ahead, chooses a
> safe plan, takes only the first step, and then looks again.

## Learning goals

By the end of this lesson, you should be able to:

- explain the difference between PID and MPC
- describe the MPC feedback loop
- build a simple model of a vehicle moving in a straight line
- calculate the vehicle's next position and velocity

## 1. The simple idea

### Layer 0 — one sentence

**MPC predicts several possible futures and chooses the best future that obeys
the rules.**

### Layer 1 — a useful analogy

Imagine driving a small car toward a stop sign.

You do not decide only from where the car is right now. You also think:

- “If I keep accelerating, will I pass the sign?”
- “If I brake now, where will I stop?”
- “Which action keeps me safe and gets me closest to the sign?”

MPC does the same thing with a mathematical model. It tries several short
plans, scores them, and chooses one.

The analogy breaks in one important place: a human driver uses vision and
experience, while MPC uses measured numbers and an explicit model.

### Layer 2 — the repeated control loop

MPC follows this cycle:

1. Measure the vehicle.
2. Predict what each possible command sequence would do.
3. Reject sequences that break a limit.
4. Score the remaining sequences.
5. Apply only the first command from the best sequence.
6. Measure again and repeat.

~~~text
                 predicted future commands
                         |
                         v
measurement --> MPC optimizer --> first command --> vehicle
     ^                                               |
     +-------------------- new state ----------------+
~~~

This is called **receding-horizon control**. The plan keeps moving forward as
new measurements arrive.

![Three-step static illustration of MPC measuring a vehicle state, comparing
future commands, and applying only the first command.](assets/01_mpc_prediction_sequence.svg)

*Figure 1. MPC measures the current state, predicts several valid futures, and
applies only the first command before measuring again.*

### PID: a useful contrast

A PID controller mainly reacts to the current error. It uses three clues:

| Clue | What it means |
| --- | --- |
| **P**roportional | How large is the error right now? |
| **I**ntegral | Has the error lasted for a long time? |
| **D**erivative | Is the error getting bigger or smaller? |

PID is not “bad MPC.” They are different tools. PID reacts using error signals.
MPC predicts using a model, compares possible plans, and handles constraints.

> **Common misconception:** MPC does not plan once and then blindly follow the
> plan. It throws away the old plan after applying its first command and plans
> again.

## 2. A vehicle as the running example

Imagine a small vehicle on a straight road. It must travel to position 10 m
and stop there.

~~~text
start                                                    target
  0 m --------------------------------------------------> 10 m
  stopped                                                stopped
~~~

We describe the vehicle with two numbers, called its **state**:

| Symbol | Meaning | Unit |
| --- | --- | --- |
| $p$ | position | m |
| $v$ | velocity | m/s |

### What does “state” mean?

The state is the smallest useful snapshot of the vehicle. If we know position
and velocity, we have enough information to predict the next step in this
simple model.

Put those numbers into one column:

$$
x = \begin{bmatrix}p\\v\end{bmatrix}.
$$

The command is acceleration:

$$
u = a.
$$

For this lesson, use a sample interval of $T=1$ second. The acceleration may
be between $-2$ and $2$ m/s$^2$.

## 3. Deriving the vehicle model

We assume acceleration stays constant during one time interval.

### Step 1: update the velocity

Acceleration tells us how much velocity changes:

$$
\text{velocity change}
= \text{acceleration}\times\text{time}.
$$

So:

$$
v_{k+1}=v_k+Tu_k.
$$

Read it from left to right:

1. $v_k$ is the velocity now.
2. $Tu_k$ is the velocity change during the interval.
3. $v_{k+1}$ is the velocity one interval later.

Here, $k$ means “now” and $k+1$ means “one sample later.”

### Step 2: update the position

The vehicle travels two kinds of distance:

1. distance caused by the velocity it already had
2. extra distance caused by acceleration

That gives:

$$
p_{k+1}=p_k+Tv_k+\frac{1}{2}T^2u_k.
$$

The pieces mean:

| Piece | Meaning |
| --- | --- |
| $p_k$ | where the vehicle starts |
| $Tv_k$ | distance from its starting velocity |
| $\frac{1}{2}T^2u_k$ | extra distance from acceleration |

> **Common misconception:** $Tv_k$ is not the whole distance when the vehicle
> accelerates. The final term adds the extra distance created by acceleration.

### Step 3: put both updates together

The two equations can be written in a shorter matrix form:

$$
x_{k+1}=Ax_k+Bu_k.
$$

For this vehicle:

$$
A=\begin{bmatrix}1&T\\0&1\end{bmatrix},
\qquad
B=\begin{bmatrix}\frac{1}{2}T^2\\T\end{bmatrix}.
$$

The matrix notation is not a new physical rule. It is a compact way to perform
the same position and velocity updates:

$$
\begin{bmatrix}p_{k+1}\\v_{k+1}\end{bmatrix}
=
\begin{bmatrix}1&T\\0&1\end{bmatrix}
\begin{bmatrix}p_k\\v_k\end{bmatrix}
+
\begin{bmatrix}\frac{1}{2}T^2\\T\end{bmatrix}u_k.
$$

## 4. What MPC tries to optimize

The desired final state is:

$$
r=\begin{bmatrix}10\\0\end{bmatrix}.
$$

That means position 10 m and velocity 0 m/s.

### What is a prediction horizon?

Suppose MPC looks ahead $N=3$ intervals. It considers three future moves:

$$
u_0,\qquad u_1,\qquad u_2.
$$

The horizon is like looking through three windows into the future. It does not
always mean three seconds, because the sample time might not be one second.

### What is the cost?

For a possible plan, MPC calculates a score:

$$
J=
\sum_{i=1}^{N}\left[(p_i-10)^2+v_i^2\right]
+0.1\sum_{i=0}^{N-1}u_i^2.
$$

Read the score step by step:

1. $p_i-10$ is the position error at future step $i$.
2. Squaring it, $(p_i-10)^2$, makes large errors much more expensive.
3. $v_i^2$ makes high velocity near the target expensive.
4. $u_i^2$ discourages large acceleration commands.
5. The sums add the costs across the prediction horizon.
6. MPC chooses the valid plan with the smallest total cost.

The number $0.1$ is a **weight**. It says that smooth acceleration matters,
but less than position error in this example.

### Cost versus constraint

These two ideas sound similar, but they are different:

| Idea | Meaning |
| --- | --- |
| Cost penalty | “Please avoid this if possible.” |
| Hard constraint | “This is forbidden.” |

For example, the cost can discourage large acceleration, while the hard bound

$$
-2\leq u_k\leq2
$$

forbids acceleration outside the safe range.

> **Common misconception:** the lowest-cost plan is not automatically allowed.
> MPC first removes plans that break hard constraints, then compares the plans
> that remain.

## 5. A short prediction by hand

Start at rest:

$$
p_0=0,\qquad v_0=0.
$$

Use acceleration $u_0=2$ for one second.

### First, calculate velocity

$$
v_1=v_0+Tu_0
$$

Substitute the numbers:

$$
v_1=0+1\times2=2.
$$

### Next, calculate position

$$
p_1=p_0+Tv_0+\frac{1}{2}T^2u_0
$$

Substitute the numbers:

$$
p_1=0+1\times0+\frac{1}{2}\times1^2\times2=1.
$$

The vehicle is now at:

$$
(p_1,v_1)=(1,2).
$$

Apply $u_1=2$ again. The state becomes $(4,4)$. Then apply $u_2=-2$ to brake.
The state becomes $(7,2)$.

~~~text
step 0             step 1             step 2             step 3
(0 m, 0 m/s) -->  (1 m, 2 m/s) -->  (4 m, 4 m/s) -->  (7 m, 2 m/s)
  u = 2              u = 2              u = -2
~~~

The vehicle starts braking before reaching 10 m because it is already moving.

> **Where the model breaks down:** the real vehicle may have friction, delayed
> commands, hills, sensor noise, or changing acceleration. The prediction is
> conditional on the model and the chosen commands, not a guarantee.

## Python lab

~~~python
import numpy as np

A = np.array([[1.0, 1.0], [0.0, 1.0]])
B = np.array([0.5, 1.0])
x = np.zeros(2)

for u in [2.0, 2.0, -2.0]:
    x = A @ x + B * u
    print(x)
~~~

Expected output:

~~~text
[1. 2.]
[4. 4.]
[7. 2.]
~~~

## Exercises and solutions

### 1. Update one state

What happens when $T=0.5$, $x=[1,2]^T$, and $u=-2$?

**Solution:** Start with velocity:

$$
v_{k+1}=2+0.5\times(-2)=1.
$$

Now calculate position:

$$
p_{k+1}=1+0.5\times2+\frac{1}{2}(0.5)^2(-2)=1.75.
$$

The new state is $[1.75,1]^T$.

### 2. Penalty or limit?

Is a cost penalty the same as an acceleration limit?

**Solution:** No. A penalty discourages a value. A hard limit forbids a value.

### 3. Why keep velocity in the state?

**Solution:** Position alone is not enough to predict the next position. A
vehicle at 5 m could be stopped or moving quickly. Those two cases have
different futures.

### 4. Check your understanding

The vehicle is at 8 m and moving at 4 m/s. Why might MPC choose to brake even
though the target is 10 m away?

**Answer:** Because position is not the only goal. The vehicle must also arrive
with velocity close to zero, and its current velocity means it may pass the
target if it waits too long.

## You can now

Explain MPC as “predict several short futures, reject unsafe ones, choose the
best remaining plan, apply only the first command, and measure again.”

## Next lesson

We will write all predicted states as one matrix equation.
