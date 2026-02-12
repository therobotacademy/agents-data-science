# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

This is a Miniconda3 installation on Windows 11 used for data science work. It is **not** a software project — it is an environment management root. The primary workflow is auditing, upgrading, and managing conda environments for DS/ML tasks.

## Running Conda Commands

Conda is not on PATH in the bash shell. Always invoke via PowerShell:

```bash
powershell.exe -Command "& 'C:\Users\brjap\miniconda3\Scripts\conda.exe' <subcommand>"
```

Examples:
```bash
# List environments
powershell.exe -Command "& 'C:\Users\brjap\miniconda3\Scripts\conda.exe' env list"

# List packages in a specific environment
powershell.exe -Command "& 'C:\Users\brjap\miniconda3\Scripts\conda.exe' list -n daa"

# Install a package
powershell.exe -Command "& 'C:\Users\brjap\miniconda3\Scripts\conda.exe' install -n daa scipy"
```

For pip operations inside an environment, use the environment's own pip:
```bash
powershell.exe -Command "& 'C:\Users\brjap\miniconda3\envs\daa\python.exe' -m pip install <package>"
```

## Environment Architecture

| Environment | Python | Role |
|---|---|---|
| **base** | 3.13 | Conda management + JupyterLab. No DS libs — kept clean by design. |
| **daa** | 3.11 | Data Analysis & Algorithms. Lightweight: numpy, pandas, matplotlib, openpyxl, memory-profiler. Uses numpy 2.x. |
| **nlp_mc** | 3.11 | NLP & Deep Learning. Heaviest env: PyTorch + HuggingFace (transformers, datasets, tokenizers) + spaCy + NLTK + gensim + scikit-learn + statsmodels. |
| **xgnn_mc** | 3.9 | Explainable Graph Neural Networks. PyTorch + PyG (torch-geometric, scatter, sparse) + networkx + python-louvain. Python 3.9 constrained by PyG. |

There is also a sibling Anaconda3 installation at `C:\Users\brjap\anaconda3` with its own environments (visible in `conda env list`). Do not modify those unless explicitly asked.

## Known Constraints

- **numpy ABI split**: `daa` runs numpy 2.x; `nlp_mc` and `xgnn_mc` run numpy 1.26.x. Libraries compiled against one major version may crash on the other. Do not casually upgrade numpy in nlp_mc/xgnn_mc without checking all compiled dependencies.
- **TensorFlow GPU on Windows**: Native CUDA support was removed in TF 2.11. Options are CPU-only TF, WSL2, or the paused DirectML plugin. PyTorch has no such limitation.
- **Python 3.9 EOL**: xgnn_mc is on Python 3.9 (EOL October 2025), kept there for PyG compatibility.
- **Non-admin install**: The `.nonadmin` flag is present — no system-level PATH changes.

## Audit Workflow

Audit reports and upgrade plans live in `.audit/`:

- `miniconda-audit-2026-02-12.md` — Library-by-environment matrix with observations
- `miniconda-upgrade-2026-02.12.md` — In-progress upgrade plan for adding TensorFlow to `daa`

When generating new audit reports, follow the established format: header with date/scope/platform, environment inventory table, categorized library matrix, environment profiles, and observations section. Store in `.audit/` with date-stamped filenames.

## Conda Configuration

`.condarc` uses only the `defaults` channel. If a package requires `conda-forge`, the user's other environments already use it — add with `-c conda-forge` per-command rather than modifying `.condarc` globally.
