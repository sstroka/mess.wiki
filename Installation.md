# Installation

Requires **Python ≥ 3.11**. The core package only depends on NumPy and SciPy.

```bash
git clone https://github.com/sstroka/mess.git
cd mess
pip install -e .            # core: numpy + scipy
```

Optional extras:

| Extra | Installs | Needed for |
|-------|----------|-----------|
| `io` | `h5py` | `SamplingResult.save()` / `SamplingResult.load()` |
| `examples` | `matplotlib`, `pillow`, `jupyter` | scripts in `examples/`, notebooks |
| `dev` | all of the above + `pytest`, `pytest-cov`, `ruff` | development |

```bash
pip install -e ".[io]"
pip install -e ".[dev]"
```

## Check the installation

```bash
python -c "import mess; print(mess.__version__)"
pytest                      # with the [dev] extra: unit tests + doctests
```

## Run the tutorials and examples

```bash
pip install -e ".[examples]"
jupyter lab notebooks/
python examples/02_burgers_snapshots.py     # figures go to examples/output/
```
