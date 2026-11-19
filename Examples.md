# Examples

Runnable scripts in [`examples/`](https://github.com/sstroka/mess/tree/main/examples).
Each prints its results and writes a figure to `examples/output/`.

```bash
pip install -e ".[examples]"
python examples/02_burgers_snapshots.py
```

| Script | Topic |
|--------|-------|
| `01_choosing_eps.py` | all eps modes compared → [[Choosing eps|Choosing-eps]] |
| `02_burgers_snapshots.py` | MESS before POD on a PDE trajectory (below) |
| `03_rare_events_time_series.py` | keeping a rare event in sensor data (below) |
| `04_adamess_moving_coil.py` | AdaMESS with diagnostics → [[AdaMESS]] |

---

## MESS before POD: Burgers shock trajectory

Viscous Burgers equation $u_t + u u_x = \nu u_{xx}$ on a periodic domain
(256 grid points, ν = 0.004), initial condition $\sin x$, 2000 time steps up
to t = 10. The initial wave steepens into a shock at x = π around t ≈ 1,
which then stays in place and decays slowly. A uniform time sampling spends
most snapshots on the slow decay.

From the 2000 snapshots, 40 are kept by uniform subsampling, random
subsampling and MESS (`sampling(n_samples=40)`). A POD basis built from each
subset is then used to reconstruct the **full** trajectory.

![Burgers trajectory and POD error](images/02_burgers.png)

Left: the trajectory; vertical lines are the MESS snapshots, dense while the
shock forms and sparse during the decay. Right: reconstruction error vs. POD
rank.

| POD rank | uniform | random | MESS |
|---------:|--------:|-------:|-----:|
| 5 | 3.7e-03 | 3.7e-03 | 4.1e-03 |
| 10 | 2.1e-04 | 7.4e-05 | 7.0e-05 |
| 20 | 1.5e-05 | 7.6e-07 | 1.5e-07 |
| 30 | 1.4e-06 | 4.0e-07 | 4.4e-09 |
| 40 | 5.0e-07 | 3.2e-07 | **2.6e-09** |

For low ranks all subsets are equivalent (the dominant modes are in every
subset). For higher ranks the MESS subset is up to two orders of magnitude
more accurate, because it contains the transient states that uniform sampling
skips.

---

## Rare events in sensor time series

A machine with 40 sensors switches between three operating regimes (idle,
load, high load) that recur several times. Once, for 30 of 3000 time steps
(1 %), a fault with its own sensor signature occurs. The signals carry a small
oscillation and noise.

Budget: 8 time steps. Which ones to keep?

![rare events](images/03_rare_events.png)

Top: five of the 40 signals, the fault shaded red, the time steps chosen by
MESS (▼) and by uniform sampling (▲). Bottom: per-time-step reconstruction
error with a POD basis from the 8 kept steps.

| Method (8 time steps) | Regimes captured | Mean error | Error during the fault |
|-----------------------|------------------|-----------:|-----------------------:|
| MESS | idle, load, high load, **fault** | 0.023 | **0.028** |
| uniform | idle, load, high load | 0.031 | 0.893 |
| random | idle, load, high load | 0.032 | 0.945 |

MESS keeps states that are *not* recurrent, so a one-off event is selected even
with a tiny budget. Uniform and random sampling see the fault with a
probability of roughly 8 %.

This example also shows that the automatic eps is generous on noisy data
(228 snapshots), while `tol=0.05` finds the 4 distinct states; see
[[Choosing eps|Choosing-eps]].

---

## AdaMESS for a moving coil

See [[AdaMESS#example-a-coil-passing-over-an-observation-region|AdaMESS]].
