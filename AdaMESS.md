# AdaMESS: adaptive snapshot generation

MESS filters a sequence that already exists. **AdaMESS** creates the sequence:
it walks a 1-D parameter range `[start, end]` and decides after every
full-order solve how far to step to the next one. The dense uniform sweep is
never computed, which saves solves and memory.

```python
from mess import AdaMESS, build_pod_basis

def solve(s):
    ...                      # full-order solution vector at parameter s
    return phi

ada = AdaMESS(solve, start=S0, end=S1, target_keep=0.85, beta_grad=1.0)
res = ada.run()
V, sigma = build_pod_basis(res.snapshots)
```

`solve` is a black box: any solver, real or complex output.

## How the step is chosen

AdaMESS keeps a sliding window of the last `chunk_size` snapshots
$P_1, \dots, P_c$. Once the window is full, every new snapshot triggers:

1. **Differences** $\Delta_i = P_{i+1} - P_i$ (optionally divided by the step
   sizes, `normalize_gradients=True`, and taken element-wise absolute,
   `abs_diffs=True`).
2. **Recurrence + MESS on the window**: distances between the $\Delta_i$,
   threshold at the `epsilon_percentile`-th percentile (scale-free), greedy
   MESS gives a keep mask, and the **keep ratio** = fraction kept.
3. **Keep factor** $f_\text{keep} = (\zeta / \text{keep ratio})^{\beta_\text{keep}}$,
   with $\zeta$ = `target_keep`. If the window is more redundant than the
   target (keep ratio < ζ), the step grows; if it is more diverse, it shrinks.
4. **Gradient brake** $f_\text{grad} \in [0.3, 1]$: if the newest gradient
   norm exceeds the median of the previous ones by a ratio $q > 1$,
   $f_\text{grad} = \max(q^{-\beta_\text{grad}}, 0.3)$. It never enlarges
   the step and is switched off in field-poor regions.
5. **Update** $h_\text{raw} = \operatorname{clip}(h \cdot f_\text{keep} f_\text{grad})$,
   smoothed $h \leftarrow (1-\alpha) h + \alpha h_\text{raw}$, clipped to
   `[step_min, step_max]`.

The first `chunk_size` solves (warm-up) use `step_init`. The last step is
shortened so that a snapshot is computed exactly at `end`.

## Parameters

| Parameter | Default | Effect |
|-----------|---------|--------|
| `target_keep` (ζ) | 0.85 | **higher ⇒ larger steps, fewer solves**; lower ⇒ finer sampling |
| `beta_keep` | 4.0 | how strongly the step reacts to the keep ratio |
| `beta_grad` (β) | 1.0 | strength of the gradient brake |
| `chunk_size` | 10 | window length (≥ 3); larger ⇒ smoother, laggier |
| `step_min`, `step_max`, `step_init` | 0.2 %, 5 %, 0.2 % of the span | safety rails |
| `epsilon_percentile` | 10 | recurrence threshold within the window |
| `alpha_smooth` | 0.8 | smoothing of the step update |
| `normalize_gradients` | False | divide differences by the actual step sizes |
| `abs_diffs` | True | element-wise absolute differences (as in the paper) |
| `include_end` | True | sample exactly at `end` |
| `max_solves` | None | hard cap on solver calls |

Effect of ζ on the number of solves (tutorial field, default bounds):

| ζ | 0.6 | 0.7 | 0.8 | 0.85 | 0.9 | 0.95 |
|---|----:|----:|----:|-----:|----:|-----:|
| solves, β_grad = 1 | 501 | 400 | 280 | 79 | 64 | 51 |
| solves, β_grad = 5 | 501 | 486 | 295 | 272 | 244 | 51 |

(501 = every step at `step_min`.)

## Result and diagnostics

`run()` returns a `SamplingResult`:

| Field | Content |
|-------|---------|
| `positions` | parameter values of the solves |
| `snapshots` | `(n_dof, N)` array |
| `step_history` | spacing to the next snapshot |
| `n_fom_solves` | N |
| `diagnostics` | one dict per window: `keep_ratio`, `factor_keep`, `factor_grad`, `factor_total`, `step_old`, `step_new`, `rr`, `epsilon`, `pos` |

```python
res.save("run.h5")                       # needs the [io] extra
res = SamplingResult.load("run.h5")      # diagnostics included
```

## Example: a coil passing over an observation region

`examples/04_adamess_moving_coil.py`: the field of a magnetic dipole that
moves along a straight line at 5 cm height over a 30 × 30 grid (2700 dof).
Top: B_z at the grid centre and the sample positions. Middle: step size.
Bottom: keep ratio and gradient-brake factor per window.

![AdaMESS diagnostics](images/04_adamess_coil.png)

| | solves | POD error, rank 20 | rank 40 | rank 60 |
|---|---:|---:|---:|---:|
| AdaMESS (ζ = 0.85, β_grad = 5) | 271 | 1.7e-03 | 2.2e-06 | 3.0e-07 |
| uniform sweep at `step_min` | 501 | 1.2e-03 | 5.8e-07 | 2.0e-10 |

Errors are measured on 2500 independent coil positions.

The diagnostics show how the controller behaves here: the step stays at
`step_min` from the start until the coil has passed the region (the gradient
brake is active while the field strength grows), then the step grows to
`step_max` within a few windows.

See also [[Tutorial 3|Tutorial-3-AdaMESS]] for the end-to-end notebook.
