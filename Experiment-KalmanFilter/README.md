# Experiment: 1-D Kalman Filter

## Aim

To implement a 1-D Kalman Filter that estimates a robot's state (e.g., position) by combining motion predictions with noisy sensor measurements using a recursive **Predict–Update** cycle.

## Objectives

- Represent an uncertain state using a mean ($x$) and variance ($P$).
- Implement the `predict(x, P, u, Q)` step to project the state forward with control input $u$ and process noise $Q$.
- Implement the `update(x_pred, P_pred, z, R)` step to fuse a sensor reading $z$ with measurement noise $R$ using the Kalman gain $K$.
- Observe how $P$ grows during prediction and shrinks during update, and how $K$ balances trust between the model and the sensor.

## Theory

The 1-D Kalman Filter tracks a scalar quantity (such as a robot's 1-D position) as a Gaussian distribution:
- **$x$**: Mean (best estimate of the state)
- **$P$**: Variance (uncertainty of the estimate; always non-negative)
- **$u$**: Control input (e.g., commanded displacement)
- **$Q$**: Process-noise variance (uncertainty added by motion)
- **$z$**: Sensor measurement
- **$R$**: Measurement-noise variance (uncertainty of the sensor)

> **Note:** $P$, $Q$, and $R$ are all **variances** (not standard deviations).

Each cycle consists of two steps:

1. **Predict (Time Update):**
   $$\hat{x}_{\text{pred}} = x + u$$
   $$P_{\text{pred}} = P + Q$$
   Motion shifts the estimate by $u$, and process noise $Q$ increases uncertainty.

2. **Update (Measurement Update):**
   $$K = \frac{P_{\text{pred}}}{P_{\text{pred}} + R}$$
   $$x_{\text{new}} = \hat{x}_{\text{pred}} + K(z - \hat{x}_{\text{pred}})$$
   $$P_{\text{new}} = (1 - K) P_{\text{pred}}$$

   - **$K \in [0, 1]$** is the **Kalman gain**, representing how much trust is given to the sensor:
     - Large $R$ (noisy sensor) $\Rightarrow K \approx 0$ (estimate barely moves toward $z$).
     - Small $R$ (accurate sensor) $\Rightarrow K \approx 1$ (estimate jumps toward $z$).
   - **$(z - \hat{x}_{\text{pred}})$** is the **innovation** (measurement residual).
   - Uncertainty $P$ **grows** in `predict` and **shrinks** in `update`.

## Algorithm

1. Initialize the state estimate `x` and variance `P`.
2. For each time step with control `u` and measurement `z`:
   - **Predict**: Call `x_pred, P_pred = predict(x, P, u, Q)`.
   - **Update**: Call `x, P = update(x_pred, P_pred, z, R)`.
3. Pass `(x, P)` into the next cycle.

## Implementation Details

| Component | Description |
|---|---|
| `predict(x, P, u, Q)` | Projects state `x` by control `u` and adds process noise `Q` to `P` |
| `update(x_pred, P_pred, z, R)` | Computes Kalman gain `K`, updates estimate toward `z`, and reduces `P` |
| `K` | Kalman gain (`P_pred / (P_pred + R)`) |

### Function Explanations

- **`predict(x, P, u, Q)`**:
  - **What**: Returns `(x + u, P + Q)`.
  - **Why**: Models the robot's motion; even if the state carries over with control `u`, real-world motion introduces uncertainty `Q`, so `P` increases.
- **`update(x_pred, P_pred, z, R)`**:
  - **What**: Computes `K = P_pred / (P_pred + R)`, then returns `(x_pred + K * (z - x_pred), (1 - K) * P_pred)`.
  - **Why**: Incorporates the new sensor reading `z` weighted by `K` and reduces the state variance `P` because the measurement provides new information.

## Requirements

- Python 3.10 or later
- Standard Python (and optionally `numpy` / `matplotlib` for plotting)

## Worked Example (One Cycle)

Given $x = 2$, $P = 1$, $u = 3$, $Q = 1$, $z = 4.5$, $R = 2$:

1. **Predict**:
   - $x_{\text{pred}} = 2 + 3 = 5$
   - $P_{\text{pred}} = 1 + 1 = 2$
2. **Update**:
   - $K = \frac{2}{2 + 2} = 0.5$
   - $x_{\text{new}} = 5 + 0.5 \times (4.5 - 5) = 4.75$
   - $P_{\text{new}} = (1 - 0.5) \times 2 = 1$

## Observations

1. `P` always increases during `predict` ($+Q$) and decreases during `update` ($\times (1 - K)$).
2. A noisy sensor (large $R$) results in a small Kalman gain $K$, causing the filter to rely more on the prediction.
3. A precise sensor (small $R$) results in $K$ close to $1$, causing the filter to trust the measurement.

## Conclusion

The 1-D Kalman Filter provides an optimal recursive way to estimate a state under uncertainty by alternating between **predicting** motion (which increases uncertainty) and **updating** with sensor measurements (which reduces uncertainty).
