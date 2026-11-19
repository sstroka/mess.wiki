# API reference

Everything below is importable from the top-level package: `from mess import ...`.

## `MESS`

```python
MESS(sequence, analysis_type="state", distance_method="gram")
```

| Argument | Description |
|----------|-------------|
| `sequence` | `(n_features, n_snapshots)` array; columns are snapshots. Real, integer or complex. |
| `analysis_type` | `"state"` (compare snapshots) or `"energy"` (compare transition energies) |
| `distance_method` | `"gram"` (fast, default) or `"pdist"` (exact pairwise) |

### `MESS.sampling(eps=None, *, quantile=None, n_samples=None, keep_ratio=None, tol=None)`

Runs the selection and returns the kept columns `sequence[:, indices_]`. At
most one argument may be given; none means automatic. See
[[Choosing eps|Choosing-eps]].

### `MESS.eps_sweep(quantiles=None) -> EpsSweep`

Kept count for a range of thresholds. `EpsSweep` is a named tuple with
`eps`, `quantile`, `n_kept`, `knee`.

### `MESS.resolve_eps(...) -> float`

Same arguments as `sampling`; only returns the absolute threshold.

### `MESS.eps_from_quantile(q) -> float`

### Attributes

| Attribute | Description |
|-----------|-------------|
| `state_matrix` | normalized distance matrix in [0, 1] |
| `recurrence_matrix` | `state_matrix < eps_` (computed on access) |
| `eps_` | threshold of the last `sampling` call |
| `mask_` | boolean keep-mask over the columns |
| `indices_` | indices of the kept columns |
| `sampled_sequence_elements` | the kept columns |

---

## `AdaMESS`

```python
AdaMESS(solve, start, end, target_keep=0.85, beta_keep=4.0, beta_grad=1.0,
        chunk_size=10, step_min=None, step_max=None, step_init=None,
        epsilon_percentile=10.0, alpha_smooth=0.8, normalize_gradients=False,
        abs_diffs=True, include_end=True, max_solves=None)
```

Parameters are explained on the [[AdaMESS]] page.

### `AdaMESS.run(variant_name="AdaMESS") -> SamplingResult`

## `SamplingResult`

Dataclass with `variant`, `positions`, `snapshots`, `step_history`,
`n_fom_solves`, `diagnostics`.

- `save(path)`: write to HDF5 (needs `h5py`)
- `SamplingResult.load(path)`: read it back

---

## Functions

| Function | Description |
|----------|-------------|
| `build_pod_basis(snapshots, rank=None, energy_threshold=1-1e-6)` | POD basis via SVD, returns `(V, sigma)`; truncates by energy if `rank` is None |
| `greedy_mess(R)` | greedy MESS core on a boolean `(n, n)` recurrence matrix, returns a keep-mask |
| `normalized_distance_matrix(columns, method="gram")` | column distances scaled to [0, 1] |
| `recurrence_matrix_from_columns(M, percentile=10.0, use_abs=True)` | `(R, epsilon, recurrence_rate)` with a percentile threshold (used inside AdaMESS) |
| `mess_local(R)` | alias of `greedy_mess` |
| `gradient_brake_normalized(grad_norms, beta_grad=1.0, min_factor=0.3, quiet_rel=1e-3)` | brake factor in (0, 1] |
| `update_step_symmetric(step, keep_mask, grad_norms, ...)` | one AdaMESS step update, returns `(step_new, diagnostics)` |
