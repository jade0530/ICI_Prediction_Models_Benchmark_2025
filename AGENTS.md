# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is
This is a computational-biology analysis project (`ICI_Prediction_Models_Benchmark_2025`)
benchmarking gene-expression predictors of immune-checkpoint-inhibitor (ICI) therapy
response. It is **not a deployable service** — there is no web server, API, or database.
The "product" is the set of Jupyter notebooks under `code/` (single-cell + bulk RNA-seq
preprocessing, Phase-1 integration, and gene-set discovery). There are no automated
tests, linters, or build steps in the repo.

### Environment / how to run
- Dependencies live in a Python venv at `/workspace/.venv` (created by the startup update
  script from `requirements.txt`). There is no upstream dependency manifest; `requirements.txt`
  was added for this environment. The notebooks were originally authored on a conda env named
  `precise_env` (Python 3.8); here they run on Python 3.12 with a coherent
  `numpy<2 / pandas<2.3 / matplotlib<3.9`-era stack.
- A Jupyter kernel named **`precise_env`** is registered (via `ipykernel`) so the notebooks'
  saved `kernelspec` resolves. Run notebooks with this kernel.
- Start JupyterLab (the app) with:
  `/workspace/.venv/bin/jupyter lab --no-browser --ip=0.0.0.0 --port=8888 --ServerApp.token="" --ServerApp.password=""`
- Run a notebook headless (imports/first cells) with:
  `/workspace/.venv/bin/jupyter nbconvert --to notebook --execute --ExecutePreprocessor.kernel_name=precise_env code/<notebook>.ipynb`

### Important gotchas
- **The notebooks cannot run end-to-end here.** They read input datasets from hardcoded
  absolute macOS paths (e.g. `/Users/z5155527/Desktop/Benchmark-2025-Sep/...`) that are NOT
  in the repo. Only the import/setup cells and any cells operating on library toy data will
  succeed; data-loading cells fail with FileNotFoundError. To fully run a notebook you must
  supply the referenced data and edit those paths.
- `scanpy`'s `sc.tl.leiden` needs `igraph` + `leidenalg` (both installed); `bbknn` also
  relies on `igraph`.
- Version pinning matters: the latest `scanpy`/`anndata` (which require numpy>=2, pandas>=2.3,
  matplotlib>=3.10) break `upsetplot` rendering used in `run_geneset_discovery.ipynb`. Keep the
  pinned `requirements.txt` stack rather than upgrading to bleeding-edge.
- System packages `python3.12-venv` and `build-essential` are required to build the venv/native
  wheels; they are provided by the base image, not the update script.
