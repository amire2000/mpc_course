# Lesson 02 — Prediction mathematics

[← Previous lesson](01_fundamentals.md) ·
[Course contents](README.md) ·
[Next lesson →](03_optimization.md)

> **Big idea:** Prediction matrices let MPC calculate every future state in
> one large matrix equation.

## Learning goals

By the end of this lesson, you should be able to:

- explain what “unrolling” a model means
- calculate the first few predicted states
- separate the effect of the current state from the effect of future commands
- understand the shapes of the prediction matrices $F$ and $G$

## 1. The simple idea

### Layer 0 — one sentence

**Prediction mathematics turns many small time-step updates into one organized
calculation.**

### Layer 1 — a useful analogy

Imagine planning a three-stop trip.

You know where you start. You also have a list of three decisions:

~~~text
start → decision 1 → decision 2 → decision 3
~~~

At each stop, your next location depends on:

1. where you started
2. all the decisions made before that stop

MPC does the same thing with vehicle states. It stores all future states in one
long column and all future commands in another long column.

The analogy breaks here: a trip usually has a map with fixed roads, while the
vehicle model uses matrix multiplication to calculate continuous motion.

### Layer 2 — the two sources of a future state

Every predicted state has two parts:

$$
\text{future state}
=\text{effect of the starting state}
+\text{effect of the commands}.
$$

Later we will call these parts:

- **free response:** what the system does if no future command is added
- **forced response:** what the chosen commands add to that free response

## 2. The model we start with

From the previous lesson, the vehicle model is:

$$
x_{k+1}=Ax_k+Bu_k.
$$

The symbols mean:

| Symbol | Meaning |
| --- | --- |
| $x_k$ | state now |
| $x_{k+1}$ | state one step later |
| $u_k$ | command now |
| $A$ | how the old state carries into the future |
| $B$ | how the command changes the state |

For the vehicle:

$$
x_k=\begin{bmatrix}p_k\\v_k\end{bmatrix}.
$$

The command sequence over three steps is:

$$
U=\begin{bmatrix}u_0\\u_1\\u_2\end{bmatrix}.
$$

## 3. Step-by-step prediction

### Step 1: predict the first state

Start with the model:

$$
x_{k+1}=Ax_k+Bu_k.
$$

Rename the current state as $x_0$ and the first command as $u_0$:

$$
x_1=Ax_0+Bu_0.
$$

This says:

- $Ax_0$ is what the old state does by itself
- $Bu_0$ is what the first command adds

### Step 2: predict the second state

The second state uses the first state and the second command:

$$
x_2=Ax_1+Bu_1.
$$

Now replace $x_1$ with its formula:

$$
x_2=A(Ax_0+Bu_0)+Bu_1.
$$

Distribute $A$:

$$
x_2=A^2x_0+ABu_0+Bu_1.
$$

Notice the timing:

- $u_0$ has two effects, because it has more time to influence $x_2$
- $u_1$ has one effect, because it is used right before $x_2$

### Step 3: predict the third state

Start again:

$$
x_3=Ax_2+Bu_2.
$$

Substitute the formula for $x_2$:

$$
x_3=A(A^2x_0+ABu_0+Bu_1)+Bu_2.
$$

Distribute $A$:

$$
x_3=A^3x_0+A^2Bu_0+ABu_1+Bu_2.
$$

The first command appears with the largest power of $A$ because it has the
longest time to affect the vehicle.

## 4. Visual explanation

The pattern looks like a staircase:

~~~text
future state     starting state       command effects

x₁               A x₀                 B u₀
x₂               A²x₀                A B u₀ + B u₁
x₃               A³x₀                A²B u₀ + A B u₁ + B u₂
~~~

The command effect is triangular because of **causality**:

~~~text
u₀ can affect x₁, x₂, and x₃
u₁ can affect       x₂ and x₃
u₂ can affect              x₃
~~~

> **Common misconception:** a future command cannot change a state from the
> past. That is why the upper-right part of the prediction matrix is zero.

## 5. Stack the states into one equation

Instead of keeping three separate equations, put the predicted states into one
long column:

$$
X=
\begin{bmatrix}
x_1\\
x_2\\
x_3
\end{bmatrix}.
$$

Put the commands into another column:

$$
U=
\begin{bmatrix}
u_0\\
u_1\\
u_2
\end{bmatrix}.
$$

The three equations can now be written as:

$$
X=Fx_0+GU.
$$

This equation has a simple meaning:

1. $Fx_0$ predicts the future caused by the starting state.
2. $GU$ predicts the future caused by the command sequence.
3. Adding them gives every future state.

### The free-response matrix

The matrix $F$ contains the repeated powers of $A$:

$$
F=
\begin{bmatrix}
A\\
A^2\\
A^3
\end{bmatrix}.
$$

### The forced-response matrix

The matrix $G$ contains the command effects:

$$
G=
\begin{bmatrix}
B&0&0\\
AB&B&0\\
A^2B&AB&B
\end{bmatrix}.
$$

The zeros are important. They say that a command cannot affect an earlier
state.

## 6. Vehicle example with actual matrices

For the vehicle with $T=1$:

$$
A=\begin{bmatrix}1&1\\0&1\end{bmatrix},
\qquad
B=\begin{bmatrix}0.5\\1\end{bmatrix}.
$$

For $N=3$, the prediction matrices are:

$$
F=
\begin{bmatrix}
1&1\\
0&1\\
1&2\\
0&1\\
1&3\\
0&1
\end{bmatrix},
$$

$$
G=
\begin{bmatrix}
0.5&0&0\\
1&0&0\\
1.5&0.5&0\\
1&1&0\\
2.5&1.5&0.5\\
1&1&1
\end{bmatrix}.
$$

Each pair of rows represents one future state:

| Rows | State |
| --- | --- |
| 1–2 | $x_1=[p_1,v_1]^T$ |
| 3–4 | $x_2=[p_2,v_2]^T$ |
| 5–6 | $x_3=[p_3,v_3]^T$ |

### Matrix dimensions

Suppose:

- the horizon has $N$ steps
- the system has $n$ state values
- the system has $m$ input values

Then:

$$
F\in\mathbb{R}^{Nn\times n},
\qquad
G\in\mathbb{R}^{Nn\times Nm}.
$$

Why?

- $X$ has $Nn$ values, because there are $N$ states with $n$ values each.
- $F$ turns the $n$ starting-state values into $Nn$ predicted values.
- $U$ has $Nm$ values, because there are $N$ commands with $m$ values each.
- $G$ turns those $Nm$ commands into $Nn$ predicted values.

## 7. Worked example

Use:

$$
x_0=\begin{bmatrix}1\\2\end{bmatrix},
\qquad
U=\begin{bmatrix}2\\-1\\-2\end{bmatrix}.
$$

### Step 1: calculate the free response

Multiply the starting state by $F$:

$$
Fx_0=
\begin{bmatrix}
3\\
2\\
5\\
2\\
7\\
2
\end{bmatrix}.
$$

This is what the vehicle would do from its initial state before adding the
chosen command sequence.

### Step 2: calculate the forced response

Multiply the command sequence by $G$:

$$
GU=
\begin{bmatrix}
1\\
2\\
2.5\\
1\\
2.5\\
-1
\end{bmatrix}.
$$

This is the extra effect created by $u_0=2$, $u_1=-1$, and $u_2=-2$.

### Step 3: add the responses

$$
X=Fx_0+GU=
\begin{bmatrix}
4\\
4\\
7.5\\
3\\
9.5\\
1
\end{bmatrix}.
$$

Read the result in pairs:

| Future step | Position | Velocity |
| --- | ---: | ---: |
| $x_1$ | 4 m | 4 m/s |
| $x_2$ | 7.5 m | 3 m/s |
| $x_3$ | 9.5 m | 1 m/s |

## 8. Python lab

~~~python
import numpy as np

from mpc import vehicle, prediction

A, B = vehicle()
F, G = prediction(A, B, 3)

x = np.array([1.0, 2.0])
U = np.array([2.0, -1.0, -2.0])

X = (F @ x + G @ U).reshape(3, 2)

for i, u in enumerate(U):
    x = A @ x + B[:, 0] * u
    np.testing.assert_allclose(x, X[i])

print(F, G, X, sep="\\n")
~~~

The assertion checks that the stacked matrix prediction agrees with applying
the commands one step at a time.

## 9. Exercises and solutions

### Exercise 1 — follow the command effect

Find $AB$ and $A^2B$ for the vehicle model.

**Solution:**

$$
AB=\begin{bmatrix}1.5\\1\end{bmatrix},
\qquad
A^2B=\begin{bmatrix}2.5\\1\end{bmatrix}.
$$

The second result is larger because the command has had another time step to
affect position.

### Exercise 2 — find the dimensions

For $N=10$, $n=4$, and $m=2$, find the dimensions of $F$ and $G$.

**Solution:**

$$
F:40\times4,
\qquad
G:40\times20.
$$

### Exercise 3 — explain the zeros

Why is $G$ lower block triangular?

**Solution:** A future command cannot affect an earlier state. The zeros record
that causality rule.

### Exercise 4 — check your understanding

If a command $u_2$ is applied after $x_1$ has already happened, can $u_2$
change $x_1$?

**Answer:** No. It can affect $x_2$ and later states, but not the past state
$x_1$.

## You can now

Explain $X=Fx_0+GU$ as:

> predicted future = starting-state effect + command effect

You can also read the zero blocks in $G$ as a picture of causality.

## Next lesson

We will use the predicted states to build the optimization problem and choose
the command sequence with the lowest cost.
