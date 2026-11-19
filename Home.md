# MESS & AdaMESS

**Maximum Entropy Snapshot Sampling** for memory-efficient reduced-basis
generation, in Python.

| | |
|---|---|
| **MESS** | picks a compact, information-rich subset of columns from a data sequence (time series, simulation trajectory, image) by greedily maximizing the ε-Frobenius entropy. Recurring states are dropped. |
| **AdaMESS** | turns MESS into an *adaptive generator*: it walks a parameter axis and decides where the next expensive full-order solve should happen, so the dense uniform sweep never has to be computed. |

```python
from mess import MESS
reduced = MESS(data).sampling()            # eps chosen automatically
```

## Contents

**Getting started**
- [[Installation]]
- [[MESS algorithm|MESS-Algorithm]]: how the selection works, state vs. energy analysis
- [[Choosing eps|Choosing-eps]]: the six ways to set the only parameter of MESS
- [[AdaMESS]]: adaptive snapshot generation, step control, diagnostics

**Tutorials (notebooks) with results**
- [[Tutorial 1: Image compression|Tutorial-1-Image-Compression]]
- [[Tutorial 2: Energy analysis|Tutorial-2-Energy-Analysis]]
- [[Tutorial 3: AdaMESS|Tutorial-3-AdaMESS]]

**More**
- [[Examples]]: Burgers shock trajectory, rare events in sensor data, moving coil
- [[API reference|API-Reference]]

## Results at a glance

| Case | Result | Page |
|------|--------|------|
| Burgers trajectory, 2000 time steps → 40 snapshots | POD error at rank 40: **2.6e-9** (MESS) vs. 5.0e-7 (uniform) vs. 3.2e-7 (random) | [[Examples]] |
| Sensor time series, rare fault (1 % of the time), 8 snapshots | MESS keeps the fault: error on the fault **0.03** vs. 0.89 (uniform) / 0.95 (random) | [[Examples]] |
| Image 1536 × 2040, state analysis | 203 columns kept; MESS + SVD 0.12 s vs. full SVD 0.58 s | [[Tutorial 1|Tutorial-1-Image-Compression]] |
| Synthetic field, AdaMESS | 528 / 131 solves instead of 1251 for the uniform sweep at the minimum step | [[Tutorial 3|Tutorial-3-AdaMESS]] |

All numbers on these pages come from the notebooks and scripts in the
repository (v0.2.0) and can be reproduced with them.

## References

- F. Kasolis and M. Clemens, *Maximum Entropy Snapshot Sampling for Reduced
  Basis Generation*, [arXiv:2005.01280](https://arxiv.org/abs/2005.01280), 2020.
- S. Stroka *et al.*, *Adaptive Maximum Entropy Snapshot Sampling for Memory
  Efficient Reduced-Basis Generation*, IEEE CEFC 2026.
- Software: [doi:10.5281/zenodo.17101989](https://doi.org/10.5281/zenodo.17101989)
