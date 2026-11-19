# Tutorial 3: AdaMESS end to end

Notebook: [`notebooks/tutorial_3_adamess.ipynb`](https://github.com/sstroka/mess/blob/main/notebooks/tutorial_3_adamess.ipynb)

The notebook runs [[AdaMESS]] on a cheap synthetic "solver" so that it runs
anywhere, compares the cost with a dense uniform sweep and builds a POD basis
from the samples. Replace `solve(s)` with your own full-order model to apply it
to a real problem.

## 1. The synthetic full-order model

200 degrees of freedom, parameter range s ∈ [0, 4000] (e.g. a coil position in
mm). A Gaussian peak moves from x = 0 to x = 1 along a sharp tanh profile, on
top of a static secondary bump. The peak moves fastest around s = 2000 and is
almost at rest near both ends of the range.

```python
def solve(s):
    sn = (s - START) / SPAN
    center = 0.5 * (1.0 + np.tanh(8.0 * (sn - 0.5)))
    field  = np.exp(-((x - center) ** 2) / 0.004)
    field += 0.20 * np.exp(-((x - 0.15) ** 2) / 0.03)
    return field
```

![solutions across the range](images/tutorial_3_adamess_fig1.png)

## 2. Running AdaMESS

Two target keep ratios, β_grad = 5, step bounds 0.08 % … 10 % of the span:

```python
for zeta in (0.9, 0.8):
    ada = AdaMESS(solve, start=0.0, end=4000.0,
                  target_keep=zeta, beta_keep=4.0, beta_grad=5.0,
                  chunk_size=10, epsilon_percentile=10.0,
                  step_min=3.2, step_max=400.0, step_init=3.2)
    runs[zeta] = ada.run()
```

| Strategy | Full-order solves | Snapshot memory* | vs. uniform |
|----------|------------------:|-----------------:|------------:|
| uniform sweep at `step_min` | 1251 | 3.8 MB | 100 % |
| AdaMESS ζ = 0.8 | 528 | 1.6 MB | 42 % |
| AdaMESS ζ = 0.9 | 131 | 0.4 MB | 10.5 % |

\* N × 200 dof × 16 bytes (complex double, as in a real field problem). For a
problem with 10⁶ dof the same ratios apply to gigabytes.

As described on the [[AdaMESS]] page, a **higher** ζ lets the step grow sooner
and therefore needs fewer solves.

## 3. Where the samples go

![snapshot distribution](images/tutorial_3_adamess_fig2.png)

Both runs start at `step_min` and enlarge the step along the range; the last
part of the range is covered with steps close to `step_max`.

![cost reduction](images/tutorial_3_adamess_fig3.png)

## 4. POD basis from the samples

```python
V, sigma = build_pod_basis(res.snapshots)    # truncated at 1 - 1e-6 energy
```

Singular-value decay of the three snapshot sets (normalized by σ₁):

![POD singular value decay](images/tutorial_3_adamess_fig4.png)

How well does each basis represent the solution at 3000 random, unseen
parameter values? (relative projection error)

| Snapshot set | rank 10 | rank 20 | rank 30 | rank 40 |
|--------------|--------:|--------:|--------:|--------:|
| uniform, N = 1251 | 1.7e-01 | 9.0e-03 | 1.1e-04 | 3.2e-07 |
| AdaMESS ζ = 0.8, N = 528 | 2.6e-01 | 1.3e-02 | 1.6e-04 | 4.9e-07 |
| AdaMESS ζ = 0.9, N = 131 | 2.0e-01 | 1.1e-02 | 4.0e-04 | 3.8e-05 |

With ζ = 0.8 the basis is practically as accurate as the one from the full
uniform sweep, at 42 % of the solves. With ζ = 0.9 the singular values break
off after about 35 modes and the error levels out around 4e-5: the coarser
sampling does not contain the finest modes.

## 5. Use it on your own problem

```python
from mess import AdaMESS, build_pod_basis

ada = AdaMESS(solve, start=S0, end=S1, target_keep=0.85, beta_grad=1.0)
res = ada.run()
V, sigma = build_pod_basis(res.snapshots)
res.save("run.h5")
```
