# Tutorial 2: Energy-variation MESS (EV-MESS)

Notebook: [`notebooks/tutorial_2.ipynb`](https://github.com/sstroka/mess/blob/main/notebooks/tutorial_2.ipynb)

Same image and workflow as [[Tutorial 1|Tutorial-1-Image-Compression]], but with
the **energy analysis**: instead of comparing columns directly, MESS compares
the transition energies $e_i = \lVert x_{i+1} - x_i \rVert^2$ between
neighbouring columns. Transitions with an energy similar to an already kept one
count as recurrent.

## Sampling

```python
mess = MESS(img_array, analysis_type="energy")
data_sampled = mess.sampling(eps=0.002)
```

**Result:** 207 of 2040 columns are kept.

Note the much smaller ε than in tutorial 1 (0.002 vs. 0.2) for a similar
number of columns. The transition energies are normalized by their largest
difference, which is dominated by a few strong edges in the image. A
scale-free alternative is `mess.sampling(quantile=0.01)` (315 columns), see
[[Choosing eps|Choosing-eps]].

![distance and recurrence matrix, energy analysis](images/tutorial_2_fig2.png)

![eps sweep, energy analysis](images/tutorial_2_fig1.png)

## Compression with the sampled columns

![original vs SVD vs EV-MESS + SVD](images/tutorial_2_fig3.png)

| Method | Time | Rel. reconstruction error (rank 207) |
|--------|-----:|--------------------------------------:|
| SVD of the full image | 0.58 s | 0.040 |
| EV-MESS (0.08 s) + SVD of the 207 columns (0.01 s) | 0.09 s | 0.122 |

The energy analysis selects columns by how strongly the image changes at that
position, not by how different the columns themselves are. For compressing a
static image this is the less suitable criterion: the reconstruction shows
streaks in regions where similar transitions occur over very different
content, and the error is three times that of the optimal basis
(state analysis: 1.5 times, [[Tutorial 1|Tutorial-1-Image-Compression]]).
The energy analysis is intended for dynamic sequences where high-change
transitions matter.

> **Changed in v0.2:** the notebook passes the image as `uint8`. In v0.1,
> `np.diff` on `uint8` data wrapped around (e.g. 3 − 5 = 254), so the
> transition energies were wrong and ε = 0.002 kept 276 columns. v0.2 converts
> to float first; the numbers above are the corrected ones.
