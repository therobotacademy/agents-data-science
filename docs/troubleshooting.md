# Troubleshooting Guide

> Common issues and solutions when using Claude Code agents for Data Science infrastructure

## 🔍 Quick Diagnosis

### Is the issue with...

1. **Claude Code itself?** → See [Claude Code Issues](#claude-code-issues)
2. **The agent/prompt?** → See [Agent Issues](#agent-issues)
3. **Your environment?** → See [Environment Issues](#environment-issues)
4. **Package conflicts?** → See [Package Management Issues](#package-management-issues)
5. **Permissions/access?** → See [Permission Issues](#permission-issues)

---

## 🤖 Claude Code Issues

### Claude Code won't start

**Symptoms:**
- `claude-code` command not found
- Command fails to initialize
- Connection errors

**Solutions:**

1. **Verify installation:**
   ```bash
   which claude-code
   claude-code --version
   ```

2. **Check PATH:**
   ```bash
   echo $PATH
   # Ensure Claude Code's installation directory is included
   ```

3. **Reinstall if necessary:**
   ```bash
   # Follow latest installation instructions from:
   # https://docs.claude.com/en/docs/claude-code
   ```

4. **Check Node.js version:**
   ```bash
   node --version
   # Claude Code requires Node.js 18+
   ```

### Claude Code disconnects during execution

**Symptoms:**
- Agent stops mid-execution
- Connection timeout errors
- Incomplete results

**Solutions:**

1. **Check internet connection:**
   - Verify stable internet connectivity
   - Try running a simple test query first

2. **Break down long-running agents:**
   - Split comprehensive audits into smaller chunks
   - Run focused analyses instead of full system scans

3. **Increase timeout (if supported):**
   - Check Claude Code configuration options
   - Look for timeout settings in config files

### Claude Code produces unexpected results

**Symptoms:**
- Agent completes but results don't match expectations
- Missing information in reports
- Incorrect paths or data

**Solutions:**

1. **Verify working directory:**
   ```bash
   pwd
   # Ensure you're in the expected location
   ```

2. **Check prompt clarity:**
   - Rephrase your request more specifically
   - Add explicit constraints or scope

3. **Review Claude's interpretation:**
   - Read the initial response to confirm understanding
   - Clarify before allowing execution

---

## 🎯 Agent Issues

### Agent doesn't find expected information

**Symptoms:**
- "No environments found"
- "Package not detected"
- Empty or minimal reports

**Common Causes & Solutions:**

**1. Wrong tool/manager active:**
```bash
# Check which conda is active:
which conda
conda --version

# If wrong conda, activate the correct one:
export PATH="/path/to/correct/conda/bin:$PATH"
```

**2. Environments in non-standard locations:**
```bash
# List all conda environments:
conda env list
conda info --envs

# Update your prompt to include specific paths:
"Check environments in /custom/path/to/envs"
```

**3. Permission issues preventing access:**
```bash
# Check permissions:
ls -la ~/.conda
ls -la ~/anaconda3/envs

# Fix if needed:
chmod -R u+rw ~/.conda
```

### Agent reports conflicts but they seem incorrect

**Symptoms:**
- False positive package conflicts
- Warnings about packages that work fine
- Overly conservative recommendations

**Understanding the issue:**

1. **Conda vs pip metadata mismatch:**
   - Conda and pip track dependencies differently
   - A working environment can show "conflicts" in metadata

2. **Development vs runtime conflicts:**
   - Some conflicts only matter at development time
   - Others are runtime-critical

**Solutions:**

1. **Test functionality:**
   ```python
   # If the package works, the conflict might be metadata-only
   import problematic_package
   problematic_package.test()  # or relevant function
   ```

2. **Check actual vs reported versions:**
   ```bash
   conda list package_name
   pip show package_name
   python -c "import package_name; print(package_name.__version__)"
   ```

3. **Resolve if necessary:**
   ```bash
   # Export environment:
   conda env export > environment.yml
   
   # Create fresh environment:
   conda env create -n test_env -f environment.yml
   
   # Test functionality in clean environment
   ```

### Agent takes too long to complete

**Symptoms:**
- Agent runs for 5+ minutes
- No progress updates
- Appears stuck

**Solutions:**

1. **Reduce scope:**
   ```
   Instead of: "Audit all environments"
   Try: "Audit environments starting with 'project-'"
   ```

2. **Skip optional checks:**
   ```
   "Audit conda environments but skip disk usage analysis"
   "List packages but don't check for updates"
   ```

3. **Run in stages:**
   ```
   Stage 1: "List all environments and their sizes"
   Stage 2: "Analyze only the top 3 largest environments"
   ```

---

## 🌍 Environment Issues

### Can't activate/find conda environment

**Symptoms:**
- `conda activate env_name` fails
- Environment exists but can't be used
- "Environment not found" errors

**Diagnosis:**

```bash
# Check if environment exists:
conda env list

# Check environment location:
conda info --envs | grep env_name

# Check conda configuration:
conda config --show envs_dirs
```

**Solutions:**

**1. Environment in non-default location:**
```bash
# Activate by full path:
conda activate /full/path/to/env

# Or add to conda's search paths:
conda config --append envs_dirs /custom/path/to/envs
```

**2. Shell not initialized:**
```bash
# Initialize conda for your shell:
conda init bash  # or zsh, fish, etc.

# Restart shell or:
source ~/.bashrc  # or ~/.zshrc
```

**3. Corrupted environment:**
```bash
# Try to fix:
conda install -n env_name --force-reinstall python

# If that fails, recreate:
conda create -n new_env_name --clone env_name
```

### Python packages installed but not importable

**Symptoms:**
- `pip list` shows package
- `import package` fails with ModuleNotFoundError

**Diagnosis:**

```python
# Check Python's search paths:
import sys
print(sys.path)

# Check which Python is running:
import sys
print(sys.executable)
```

```bash
# Compare with which Python you think you're using:
which python
which pip
```

**Solutions:**

**1. Wrong Python/pip combination:**
```bash
# Ensure you're using the right pip:
python -m pip list

# Install using the specific Python:
python -m pip install package_name
```

**2. Multiple Python installations conflict:**
```bash
# Use conda's pip in conda environments:
conda install pip
conda install package_name

# Or explicitly:
/path/to/env/bin/pip install package_name
```

**3. Package installed in user directory:**
```bash
# Check user site-packages:
python -m site

# If needed, install system-wide in the environment:
pip install --no-user package_name
```

---

## 📦 Package Management Issues

### Package installation fails with dependency conflicts

**Symptoms:**
- Conda solver fails or takes forever
- pip reports incompatible dependencies
- "Cannot install X due to Y" errors

**Solutions:**

**1. Use conda-forge consistently:**
```bash
# Set conda-forge as priority:
conda config --add channels conda-forge
conda config --set channel_priority strict

# Install from conda-forge:
conda install -c conda-forge package_name
```

**2. Create fresh environment with all dependencies:**
```bash
# Instead of installing one by one:
conda create -n new_env python=3.9 numpy pandas scipy scikit-learn jupyter

# Or from file:
conda env create -f environment.yml
```

**3. Use mamba for faster solving:**
```bash
# Install mamba:
conda install mamba -n base -c conda-forge

# Use mamba instead of conda:
mamba install package_name
```

**4. Relax version constraints:**
```bash
# If specific versions cause conflicts:
conda install "package_name>=1.0" instead of "package_name==1.2.3"
```

### Mixing conda and pip causes issues

**Symptoms:**
- Packages appear broken after mixed installations
- Dependency resolution failures
- Import errors despite successful installation

**Best Practice Workflow:**

```bash
# 1. Install everything possible with conda first:
conda install numpy pandas scikit-learn

# 2. Only use pip for packages not in conda:
pip install package-not-in-conda

# 3. Export with both tools to capture full state:
conda env export > conda-environment.yml
pip freeze > requirements.txt
```

**Recovery if things break:**

```bash
# 1. Export what you have:
conda list --export > package-list.txt

# 2. Create fresh environment:
conda create -n recovered python=3.9

# 3. Reinstall systematically:
conda activate recovered
conda install --file package-list.txt
```

### "Solving environment" hangs indefinitely

**Symptoms:**
- Conda stuck at "Solving environment..."
- Process takes 10+ minutes
- CPU usage high but no progress

**Solutions:**

**1. Use mamba (faster solver):**
```bash
conda install mamba -n base -c conda-forge
mamba install package_name  # Much faster
```

**2. Simplify the request:**
```bash
# Instead of:
conda install pkg1 pkg2 pkg3 pkg4 pkg5

# Try:
conda install pkg1 pkg2
conda install pkg3 pkg4 pkg5
```

**3. Update conda itself:**
```bash
conda update -n base conda
```

**4. Clean conda cache:**
```bash
conda clean --all
```

---

## 🔐 Permission Issues

### "Permission denied" errors

**Symptoms:**
- Cannot create environments
- Cannot install packages
- Cannot write to directories

**Solutions:**

**1. Check ownership:**
```bash
ls -la ~/anaconda3
ls -la ~/.conda

# Fix ownership if needed:
sudo chown -R $USER:$USER ~/anaconda3
sudo chown -R $USER:$USER ~/.conda
```

**2. Avoid using sudo with conda:**
```bash
# ❌ Don't do this:
sudo conda install package

# ✅ Do this instead:
conda install package

# If it fails, fix the underlying permission issue
```

**3. Install in user directory:**
```bash
# For pip packages:
pip install --user package_name

# For conda, use environments in your home directory
```

### Cannot access system-wide installations

**Symptoms:**
- Need to run agents on system Python
- Can't audit system-installed packages
- Access denied to /usr/local or /opt

**Solutions:**

**1. Use agent in local environment:**
```bash
# Create environment with system packages:
conda create -n system_mirror --clone base

# Run agent on the mirror
```

**2. Run with appropriate permissions:**
```bash
# Only if absolutely necessary and you understand the risks:
sudo claude-code  # Be extremely careful
```

**3. Export system package list:**
```bash
# Alternative approach - export list, analyze separately:
pip freeze > system-packages.txt
dpkg -l > system-system-packages.txt  # Linux
brew list > system-brew-packages.txt  # macOS
```

---

## 🆘 Emergency Recovery

### Nuclear option: Environment is completely broken

```bash
# 1. Export what you can:
conda list --export > broken-env-packages.txt
pip freeze > broken-env-pip.txt

# 2. Deactivate and remove:
conda deactivate
conda env remove -n broken_env

# 3. Recreate from scratch:
conda create -n fixed_env python=3.9

# 4. Reinstall packages systematically:
conda activate fixed_env
# Use the exported lists as reference, but install fresh
```

### Conda itself is broken

```bash
# 1. Backup your environments list:
conda env list > my-environments.txt

# 2. Completely remove and reinstall Anaconda/Miniconda:
# Download fresh installer from:
# https://www.anaconda.com/download or
# https://docs.conda.io/en/latest/miniconda.html

# 3. Recreate environments from your backups
```

---

## 📞 Getting Help

### Before asking for help, gather:

1. **System information:**
   ```bash
   uname -a  # OS version
   python --version
   conda --version
   claude-code --version
   ```

2. **Error messages:**
   - Full error output (not just last line)
   - Steps that led to the error
   - What you expected vs what happened

3. **Environment state:**
   ```bash
   conda info
   conda list
   echo $PATH
   ```

### Where to get help:

1. **This repository:** [Open an issue](https://github.com/yourusername/claude-code-ds-agents/issues)
2. **Claude documentation:** https://docs.claude.com
3. **Conda documentation:** https://docs.conda.io
4. **Stack Overflow:** Tag questions appropriately

---

## 🔄 Prevention Checklist

Avoid future issues by:

- [ ] Regular environment backups (export specifications)
- [ ] Consistent use of conda-forge channel
- [ ] Following conda-first, pip-second rule
- [ ] Keeping environments focused and minimal
- [ ] Documenting custom configurations
- [ ] Using version control for environment files
- [ ] Testing in isolated environments before production
- [ ] Reading agent outputs before approving changes

---

**Last Updated**: 2025-02-12  
**Contributing**: Found a solution to a new issue? Please submit a PR!
