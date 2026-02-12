# CLAUDE.md — Anaconda Environment Manager Template

> **How to use this template:** Place this file as `CLAUDE.md` in your Anaconda root
> directory (e.g. `C:\Users\<you>\anaconda3\`). Then run Claude Code and ask it to
> "populate this CLAUDE.md by auditing my installation." Claude will fill in the
> placeholder sections marked with `<!-- POPULATE -->` by scanning your actual
> environments, measuring disk usage, and identifying cleanup opportunities.
>
> Alternatively, fill in the sections manually and delete these instructions.

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

This is an **Anaconda3** installation on <!-- POPULATE: OS, e.g. "Windows 11" --> used for data science work. It is **not** a software project — it is an environment management root. The primary workflow is auditing, upgrading, and managing conda environments for DS/ML tasks.

**Disk footprint is a first-class concern.** Full Anaconda is significantly heavier than Miniconda. Every install, upgrade, or new environment should consider space impact. Prefer `pip install` over `conda install` when both work, to avoid inflating the shared `pkgs/` cache.

## Running Conda Commands

<!-- Choose the section that matches your OS. Delete the other. -->

### Windows (conda not on PATH in bash)

Conda is not on PATH in the bash shell used by Claude Code. Always invoke via PowerShell:

```bash
powershell.exe -Command "& '<ANACONDA_ROOT>\Scripts\conda.exe' <subcommand>"
```

Examples:
```bash
# List environments
powershell.exe -Command "& '<ANACONDA_ROOT>\Scripts\conda.exe' env list"

# List packages in a specific environment
powershell.exe -Command "& '<ANACONDA_ROOT>\Scripts\conda.exe' list -n <ENV_NAME>"

# Install a package via pip in a specific env
powershell.exe -Command "& '<ANACONDA_ROOT>\Scripts\conda.exe' run -n <ENV_NAME> pip install <package>"
```

For complex PowerShell scripts with `$` variables, write a `.ps1` file first and execute with:
```bash
powershell.exe -ExecutionPolicy Bypass -File "<ANACONDA_ROOT>\script.ps1"
```
This avoids bash eating `$` signs in inline PowerShell.

### macOS / Linux (conda on PATH or via init)

```bash
# If conda is initialized in the shell:
conda <subcommand>

# If not, source it first:
eval "$('<ANACONDA_ROOT>/bin/conda' shell.bash hook)"
conda <subcommand>
```

## Environment Architecture

<!-- POPULATE: Run `conda env list` and `conda list -n <env>` for each environment.
     Measure sizes with disk usage tools. Fill in the table below. -->

| Environment | Python | Size | Role |
|---|---|---|---|
| **base** | x.xx | ?? GB | Full Anaconda distribution. <!-- Note package count, bloat --> |
<!-- | **env_name** | x.xx | ?? GB | Description of purpose and key libraries | -->

<!-- If you have sibling installations (e.g. Miniconda), note them here: -->
<!-- There is also a sibling **Miniconda3** installation at `<path>`. Do not modify those unless explicitly asked. -->

## Disk Budget

<!-- POPULATE: Use the audit scripts below or ask Claude to measure. -->

| Component | Size |
|---|---|
| `envs/` (N environments) | ?? GB |
| `pkgs/` (shared package cache) | ?? GB |
| `base` (Lib + Library on Windows, lib on Linux/macOS) | ?? GB |
| Other (Scripts, DLLs, etc.) | ?? GB |
| **Total** | **?? GB** |

### Immediately Reclaimable Space

Run `conda clean --all` to see reclaimable cache:
- Tarballs: ?? GB
- Unused extracted packages: ?? GB

**Dry-run command (safe):**
```bash
# Windows
powershell.exe -Command "& '<ANACONDA_ROOT>\Scripts\conda.exe' clean --dry-run --all"

# macOS / Linux
conda clean --dry-run --all
```

**Reclaim command (requires user approval):**
```bash
# Windows
powershell.exe -Command "& '<ANACONDA_ROOT>\Scripts\conda.exe' clean --all -y"

# macOS / Linux
conda clean --all -y
```

### Cleanup Targets

<!-- POPULATE: Identify unused components in your installation. Common candidates: -->

1. **Anaconda Navigator** — GUI launcher. If you use JupyterLab or VS Code directly, this is dead weight. Packages: `anaconda-navigator`, `navigator-updater`.

2. **Spyder** — Desktop IDE. If you use another editor, removable. Packages: `spyder`, `spyder-kernels`, and related plugins.

3. **conda-build + conda-verify** — Only needed if building custom conda packages.

4. **`_anaconda_depends` meta-package** — Pins hundreds of packages in base. Removing it allows trimming base but breaks `conda update anaconda`. Consider carefully.

5. **Redundant environments** — Look for environments with heavily overlapping libraries. Consolidate where possible.

6. **EOL Python environments** — Environments on Python versions past end-of-life should be migrated when dependencies allow.

## Known Constraints

<!-- POPULATE: Identify constraints specific to your setup. Common ones: -->

- **Conda version**: Check with `conda --version`. If outdated, upgrade with `conda update -n base conda`. The `_anaconda_depends` meta-package may block this.
- **numpy ABI split**: numpy 1.x and 2.x are binary-incompatible. Libraries compiled against one will crash on the other. Track which environments use which.
- **TensorFlow GPU on Windows**: Native CUDA support was removed in TF 2.11. Options: CPU-only TF, WSL2, or DirectML plugin. PyTorch has no such limitation.
- **Python EOL versions**: Python 3.8 (EOL Oct 2024), 3.9 (EOL Oct 2025). Check your environments.
- **Non-admin install**: If `.nonadmin` flag is present, no system-level PATH changes are possible.
- **Channel config**: Check `.condarc` (local and `~/.condarc`) for channel configuration. Note any `conda-forge` dependencies.

## Audit Workflow

Audit reports, upgrade plans, and library maps are stored in `.audit/` with date-stamped filenames.

### Report Format

When generating audit reports, include:
1. Header with date, scope, and platform
2. Environment inventory table (name, Python version, size, package count)
3. Categorized DS library matrix across all environments
4. Per-environment profiles with key libraries and versions
5. Observations and recommendations

### Useful Audit Scripts

**Disk usage per directory** (Windows — save as `.ps1` and run):
```powershell
$dirs = Get-ChildItem '<ANACONDA_ROOT>' -Directory
foreach ($d in $dirs) {
    $size = (Get-ChildItem $d.FullName -Recurse -ErrorAction SilentlyContinue |
             Measure-Object -Property Length -Sum).Sum
    $mb = [math]::Round($size/1MB,1)
    Write-Output "$mb MB  $($d.Name)"
}
```

**Disk usage per environment** (Windows — save as `.ps1` and run):
```powershell
$envDir = '<ANACONDA_ROOT>\envs'
$envs = Get-ChildItem $envDir -Directory
foreach ($e in $envs) {
    $size = (Get-ChildItem $e.FullName -Recurse -ErrorAction SilentlyContinue |
             Measure-Object -Property Length -Sum).Sum
    $mb = [math]::Round($size/1MB,0)
    Write-Output "$mb MB  $($e.Name)"
}
```

**Disk usage** (macOS / Linux):
```bash
du -sh <ANACONDA_ROOT>/envs/*/
du -sh <ANACONDA_ROOT>/pkgs/
```

### Audit Commands

```bash
# Per-env package counts (Windows)
powershell.exe -Command "(& '<ANACONDA_ROOT>\Scripts\conda.exe' list -n ENV_NAME).Count"

# Check reclaimable cache (Windows)
powershell.exe -Command "& '<ANACONDA_ROOT>\Scripts\conda.exe' clean --dry-run --all"

# Export environment for reproducibility (Windows)
powershell.exe -Command "& '<ANACONDA_ROOT>\Scripts\conda.exe' list -n ENV_NAME --export"

# Same commands on macOS / Linux
conda list -n ENV_NAME | wc -l
conda clean --dry-run --all
conda list -n ENV_NAME --export
```

## Rules for This Installation

1. **Always check disk impact** before installing packages or creating environments.
2. **Prefer pip** over conda for Python-only packages to avoid inflating the `pkgs/` cache.
3. **Run `conda clean --all`** after batch installs or environment removals.
4. **Do not modify base** unless explicitly asked — full Anaconda base has hundreds of coupled packages.
5. **Do not remove environments** without explicit user approval.
6. **Document changes** in `.audit/` with dated filenames.
7. **Check numpy version compatibility** before upgrading numpy in any environment — compiled dependencies may break.
