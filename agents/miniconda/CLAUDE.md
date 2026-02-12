# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

This is a Miniconda3 installation used for data science work. It is **not** a software project — it is an environment management root. The primary workflow is auditing, upgrading, and managing conda environments for DS/ML tasks.

<!-- SETUP: Set your working directory to your Miniconda root folder before starting Claude Code:
     cd C:\Users\<you>\miniconda3   (Windows)
     cd ~/miniconda3                (Linux/macOS)
-->

## Running Conda Commands

<!-- NOTE FOR WINDOWS USERS:
     Claude Code's bash shell cannot call conda directly on Windows.
     All conda commands must be wrapped through PowerShell as shown below.
     Replace <CONDA_ROOT> with your actual Miniconda path.

     NOTE FOR LINUX/macOS USERS:
     If conda is on your PATH (e.g. via `conda init bash`), you can call
     conda directly. Delete the PowerShell examples and uncomment the
     direct examples at the bottom of this section.
-->

### Windows (required wrapper)

```bash
powershell.exe -Command "& '<CONDA_ROOT>\Scripts\conda.exe' <subcommand>"
```

Examples:
```bash
# List environments
powershell.exe -Command "& '<CONDA_ROOT>\Scripts\conda.exe' env list"

# List packages in a specific environment
powershell.exe -Command "& '<CONDA_ROOT>\Scripts\conda.exe' list -n <ENV_NAME>"

# Install a package via conda
powershell.exe -Command "& '<CONDA_ROOT>\Scripts\conda.exe' install -n <ENV_NAME> <package>"

# Install a package via pip (use the environment's own Python)
powershell.exe -Command "& '<CONDA_ROOT>\envs\<ENV_NAME>\python.exe' -m pip install <package>"
```

<!--
### Linux / macOS (direct calls)

```bash
conda env list
conda list -n <ENV_NAME>
conda install -n <ENV_NAME> <package>
<CONDA_ROOT>/envs/<ENV_NAME>/bin/python -m pip install <package>
```
-->

## Environment Architecture

<!-- CUSTOMIZE: Replace the table below with your actual environments.
     Run `conda env list` and `conda list -n <env>` to populate.
     Keep the base environment clean — no DS libraries. -->

| Environment | Python | Role |
|---|---|---|
| **base** | x.xx | Conda management + JupyterLab. Keep clean — no DS libs. |
| **env_1** | x.xx | _(describe purpose and key libraries)_ |
| **env_2** | x.xx | _(describe purpose and key libraries)_ |

<!-- If you have sibling Anaconda/Miniconda installs, note them here
     and instruct Claude not to modify them unless asked. -->

## Known Constraints

<!-- CUSTOMIZE: Review and keep only the items that apply to your setup.
     Add any constraints specific to your environments. -->

- **numpy ABI split**: If some environments use numpy 2.x and others use 1.x, libraries compiled against one major version will crash on the other. Do not upgrade numpy without checking all compiled C-extension dependencies (torch, scikit-learn, scipy, etc.).
- **TensorFlow GPU on Windows**: Native CUDA support was removed in TF 2.11. Options are CPU-only TF, WSL2, or the paused DirectML plugin. PyTorch has no such limitation on Windows.
- **Python EOL versions**: If any environment uses a Python version past end-of-life, note it here with the reason (e.g. library compatibility). Flag for future upgrade.
- **Non-admin install**: If installed without admin privileges, no system-level PATH changes are possible. Conda must be invoked by full path.
- **Channel policy**: Note which channels are in `.condarc` (defaults, conda-forge, etc.) and whether to add channels globally or per-command.

## Audit Workflow

Audit reports and upgrade plans are stored in `.audit/` with date-stamped filenames.

### Generating an Audit Report

When asked to audit, produce a markdown file with:

1. **Header** — date, scope, platform, conda root
2. **Summary** — one-line description per environment
3. **Environment inventory** — table with env name, Python version, path
4. **Library matrix** — libraries grouped by category (core numerical, ML, deep learning, NLP, visualization, graph/network, data I/O, utilities) as an environment-column table. Use `-` for absent libraries.
5. **Environment profiles** — role, DS footprint, key libraries, and notes per environment
6. **Observations** — version divergences, EOL warnings, missing GPU checks, shared libraries across envs

Filename convention: `.audit/<report-type>-YYYY-MM-DD.md`

### Generating an Upgrade Plan

When asked to plan an upgrade or add a framework, produce a markdown file with:

1. Current state of the target environment (Python version, key library versions)
2. Compatibility matrix — what the new framework requires vs what's installed
3. Platform-specific caveats (GPU support, OS limitations)
4. Recommended installation commands
5. Status marker at the top: `NOT DONE YET` or `COMPLETED`

## Quick Reference: Common Tasks

```text
TASK                          COMMAND PATTERN
──────────────────────────────────────────────────────────────────
List all environments         conda env list
List DS libs in an env        conda list -n <ENV> | grep -E "numpy|pandas|torch|..."
Full package list             conda list -n <ENV>
Check Python version          conda list -n <ENV> python
Create new environment        conda create -n <NAME> python=<VER>
Clone an environment          conda create -n <NEW> --clone <OLD>
Export env to YAML            conda env export -n <ENV> > env.yml
Check GPU (PyTorch)           python -c "import torch; print(torch.cuda.is_available())"
Check GPU (TensorFlow)        python -c "import tensorflow as tf; print(tf.config.list_physical_devices('GPU'))"
```

<!-- On Windows, remember to wrap all the above with the PowerShell pattern. -->
