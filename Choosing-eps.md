# Choosing eps

The recurrence threshold ε is the only parameter of MESS, and it is hard to
pick as an absolute number:

- Distances are normalized by the **largest** distance, so a single outlier
  rescales everything.
- State and energy analysis need thresholds that differ by orders of
  magnitude. In the tutorials, the image needs ε = 0.2 for state analysis and
  ε = 0.002 for energy analysis to keep about the same number of columns.

Since v0.2, `MESS.sampling()` therefore accepts **exactly one** of the
following:

| Call | What it means | When to use |
|------|---------------|-------------|
| `sampling()` | **auto**: ε at the knee of the curve "kept snapshots vs. ε" | first look, clean data |
| `sampling(eps=0.05)` | absolute threshold on the normalized distances | reproducing old results |
| `sampling(quantile=0.02)` | ε = 2 % quantile of all pairwise distances | same setting across data sets |
| `sampling(n_samples=100)` | ε chosen so that ~100 snapshots are kept | fixed memory / compute budget |
| `sampling(keep_ratio=0.1)` | ε chosen so that ~10 % are kept | budget relative to length |
| `sampling(tol=1e-3)` | largest ε whose selection reproduces the full data with relative projection error ≤ 1e-3 | accuracy requirement |

The chosen threshold is stored in `mess.eps_`.

## How the modes work

- **quantile**: ε is the q-quantile of the off-diagonal entries of the
  distance matrix. Scaling or shifting the data does not change the selection.
- **n_samples / keep_ratio**: the number of kept snapshots decreases (almost
  monotonically) with ε. MESS bisects over the *distinct* distance values, so
  the result is exact whenever the target count is attainable; otherwise the
  closest attainable count is returned.
- **tol**: bisection as above; each step projects the full data onto the span
  of the current selection (one SVD of the selection) and checks the relative
  Frobenius error.
- **auto**: MESS evaluates the kept count on 40 log-spaced quantiles between
  0.001 and 0.5 and picks the knee (Kneedle: point furthest below the chord of
  the normalized curve).

## The eps sweep

`mess.eps_sweep()` returns the curve used by the auto mode:

```python
sweep = mess.eps_sweep()      # fields: eps, quantile, n_kept, knee
plt.semilogx(sweep.eps, sweep.n_kept)
plt.semilogx(sweep.eps[sweep.knee], sweep.n_kept[sweep.knee], "o")
```

Synthetic travelling pulse (300 features × 1000 snapshots,
`examples/01_choosing_eps.py`):

![eps sweep](images/01_eps_sweep.png)

The same curve for the tutorial image, state analysis (left) and energy
analysis (right):

| State analysis | Energy analysis |
|---|---|
| ![](images/tutorial_1_fig1.png) | ![](images/tutorial_2_fig1.png) |

## Comparison of the modes

Output of `examples/01_choosing_eps.py` (projection error = relative
Frobenius error of the full data projected onto the selected snapshots):

| Mode | ε | kept | projection error | time |
|------|---|-----:|-----------------:|-----:|
| auto (default) | 0.0555 | 184 | 1.7e-09 | 39 ms |
| `eps=0.05` | 0.0500 | 211 | 1.1e-11 | 0.5 ms |
| `quantile=0.02` | 0.0724 | 148 | 1.9e-09 | 0.9 ms |
| `n_samples=60` | 0.1530 | 60 | 8.7e-07 | 18 ms |
| `keep_ratio=0.1` | 0.1016 | 100 | 1.2e-08 | 15 ms |
| `tol=1e-2` | 0.2852 | 30 | 6.7e-03 | 32 ms |

The quantile is scale-free: the data multiplied by 0.001, 1 or 1000 gives
148 snapshots every time.

On the tutorial image a quantile also behaves the same for both analysis
types: `quantile=0.01` keeps 311 columns (state) and 315 columns (energy),
while the absolute ε for comparable counts differs by a factor of 100.

## Caveat: noisy data

Noise makes many states look new, so the auto mode can be generous. In the
sensor example (`examples/03_rare_events_time_series.py`, 3000 time steps,
four distinct regimes plus noise):

| Mode | kept |
|------|-----:|
| auto | 228 |
| `tol=0.05` | 4 (one per regime) |
| `n_samples=8` | 8 |

Use `tol` or `n_samples` when the data is noisy.
