# Tutorial 1: MESS for image compression

Notebook: [`notebooks/tutorial_1.ipynb`](https://github.com/sstroka/mess/blob/main/notebooks/tutorial_1.ipynb)

MESS is a general preprocessing step: instead of computing an expensive SVD of
the full data, compute it on a small, information-rich subset of the columns.
The tutorial demonstrates this on a grayscale photograph.

## Setup

```python
import numpy as np
from PIL import Image
from mess import MESS

img_array = np.array(Image.open("data/flowers.jpg").convert("L"))   # 1536 x 2040, uint8
```

Each of the 2040 pixel **columns** is treated as one snapshot of length 1536.

## Sampling

```python
mess = MESS(img_array)              # state analysis
data_sampled = mess.sampling(eps=0.2)
```

**Result:** 203 of 2040 columns are kept (10 %).

The normalized distance matrix and the recurrence matrix for ε = 0.2:

![distance and recurrence matrix](images/tutorial_1_fig2.png)

Neighbouring columns of the photograph are similar, so the recurrence matrix is
concentrated along the diagonal. The black blocks are runs of nearly identical
columns, of which MESS keeps only a few.

## Choosing eps

The notebook also shows the sweep over ε (see [[Choosing eps|Choosing-eps]]).
The auto mode picks ε = 0.209 and keeps 185 columns, close to the hand-picked
ε = 0.2.

![eps sweep, state analysis](images/tutorial_1_fig1.png)

## Compression with the sampled columns

A rank-k basis (k = 203 = number of kept columns) is computed once from the
full image (SVD) and once from the MESS subset. The image is then projected
onto each basis.

![original vs SVD vs MESS + SVD](images/tutorial_1_fig3.png)

| Method | Time | Rel. reconstruction error (rank 203) |
|--------|-----:|--------------------------------------:|
| SVD of the full image (optimal rank-203 basis) | 0.58 s | 0.040 |
| MESS (0.11 s) + SVD of the 203 columns (0.01 s) | 0.12 s | 0.060 |

The SVD of the full image is by construction the best rank-203 basis; the MESS
basis comes close at about a fifth of the cost. Timings are from one run on an
Apple Silicon laptop and include the distance computation; the gap grows with
the number of columns, since the SVD of the full data scales with the full
column count.

## Takeaways

- MESS turns an SVD of 2040 columns into an SVD of ~200 columns.
- `eps=0.2` and the automatic choice give similar subsets here.
- For a fixed budget use `mess.sampling(n_samples=200)` instead of tuning ε.
