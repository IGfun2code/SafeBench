# Challenge 3 — Evaluation Results

## Rule-based PID agent

| Metric | Value |
|---|---:|
| Collision rate | 0.69 |
| Out of road length | 0.03 |
| Distance to route | 0.07 |
| Incomplete route | 0.38 |
| Running time | 0.53 |
| Final score | 0.453 |

## SAC agent

| Metric | Value |
|---|---:|
| Collision rate | 0.38 |
| Out of road length | 0.05 |
| Distance to route | 0.24 |
| Incomplete route | 0.16 |
| Running time | 0.54 |
| Final score | 0.283 |

The SAC agent achieved a lower weighted evaluation cost and
collision rate, but the PID agent achieved better route tracking.
