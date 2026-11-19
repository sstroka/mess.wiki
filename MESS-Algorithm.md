# The MESS algorithm

MESS takes a data matrix whose **columns are snapshots** (system states) and
returns a subset of these columns. It keeps a snapshot only if it adds
information, measured by an estimate of the ε-Frobenius entropy of the
selected set.

```python
from mess import MESS

mess = MESS(data, analysis_type="state")   # data: (n_features, n_snapshots)
reduced = mess.sampling()                  # selected columns
mess.indices_                              # their indices
```

## Step 1: distance matrix

**State analysis** (`analysis_type="state"`, default): pairwise euclidean
distances between all snapshots,

$$D_{ij} = \frac{\lVert x_i - x_j \rVert}{\max_{k,l} \lVert x_k - x_l \rVert} \in [0, 1].$$

**Energy analysis** (`analysis_type="energy"`): first compute a scalar
transition energy per step, $e_i = \lVert x_{i+1} - x_i \rVert^2$, then
$D_{ij} = |e_i - e_j| / \max |e_k - e_l|$. This compares *how much the system
changes* rather than *which state it is in*. A selected transition $i$ maps to
snapshot $i$, so the last snapshot is never selected.

The normalized matrix is stored as `mess.state_matrix`.

## Step 2: recurrence matrix

Two states are *recurrent* (treated as the same) if their distance is below the
threshold ε:

$$R_{ij} = D_{ij} < \varepsilon.$$

Available after sampling as `mess.recurrence_matrix`. How to choose ε is
explained on [[Choosing eps|Choosing-eps]].

## Step 3: greedy entropy maximization

The snapshots are visited in order. The first one is always kept. For each
candidate $i$ the algorithm counts how many already kept snapshots it recurs
with, $d = 2\sum_{j \in \text{kept}} R_{ij} + 1$, and keeps it only if

$$d - (2k+1)\,v < 0,$$

where $k$ is the number of kept snapshots and $v$ the running estimate of the
entropy potential, updated after each acceptance by

$$v \leftarrow \frac{k^2 v + d}{(k+1)^2}, \qquad k \leftarrow k + 1.$$

A candidate that recurs with many kept states is redundant and skipped.

## Example: the recurrence matrix of an image

The columns of a grayscale image (1536 × 2040, [[Tutorial 1|Tutorial-1-Image-Compression]])
treated as a sequence. Left: normalized distances. Right: recurrence matrix
for ε = 0.2. Black blocks on the diagonal are runs of similar columns; MESS
keeps only a few columns per block.

![distance and recurrence matrix](images/tutorial_1_fig2.png)

## Implementation notes

- Distances are computed via the Gram matrix ($\lVert a\rVert^2 + \lVert b\rVert^2 - 2a^\top b$,
  one BLAS product) after centering the columns. On the tutorial image this
  takes 0.1 s instead of 1.7 s with `scipy.spatial.distance.pdist`, with
  identical selections. `MESS(..., distance_method="pdist")` uses the exact
  pairwise computation.
- The greedy loop keeps a running recurrence count per snapshot instead of
  re-summing $R_{i,\text{kept}}$ for each candidate.
- Integer data (e.g. `uint8` images) is converted to float before differences
  are taken. Complex data uses the complex modulus.
- Memory: the $n \times n$ distance matrix is stored (8 n² bytes; 33 MB for
  n = 2040).
