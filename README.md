# Claude Code Agents for Data Science Infrastructure

> A curated collection of Claude Code agents for auditing, maintaining, and optimizing Data Science development environments

[![Work in Progress](https://img.shields.io/badge/status-work%20in%20progress-yellow.svg)](https://github.com/yourusername/claude-code-ds-agents)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## 🎯 Overview

This repository contains a growing collection of Claude Code agents designed to streamline infrastructure management and maintenance tasks for Data Science workflows. These agents automate common auditing, troubleshooting, and optimization tasks for Python environments, package managers, and development tools.

## 📋 Available Agents

### Environment Managers
- **[Anaconda Auditor](agents/anaconda-auditor.md)** - Comprehensive audit of Anaconda installation, environments, and package health
- **[Miniconda Auditor](agents/miniconda-auditor.md)** - Lightweight audit for Miniconda setups with environment analysis

### Coming Soon
- Pip dependency analyzer
- Jupyter environment optimizer
- Python version manager
- GPU/CUDA setup validator
- Docker environment builder
- Git repository health checker

## 🚀 Getting Started

### Prerequisites
- [Claude Code](https://docs.claude.com/en/docs/claude-code) installed and configured
- Basic familiarity with command-line tools
- Data Science development environment (Anaconda, Miniconda, or Python)

### Using an Agent

1. Navigate to the agent's documentation in the `agents/` directory
2. Copy the agent prompt
3. Run Claude Code in your terminal:
   ```bash
   claude-code
   ```
4. Paste the agent prompt and let Claude execute the audit/task

## 📁 Repository Structure

```
.
├── README.md
├── agents/
│   ├── anaconda-auditor.md
│   ├── miniconda-auditor.md
│   └── [future-agents].md
├── templates/
│   └── agent-template.md
├── outputs/
│   └── sample-reports/
└── docs/
    ├── best-practices.md
    └── troubleshooting.md
```

## 🤝 Contributing

This is a personal collection that I'm sharing publicly. However, contributions are welcome!

### How to Contribute
1. Fork the repository
2. Create a new branch (`git checkout -b feature/new-agent`)
3. Add your agent following the [template](templates/agent-template.md)
4. Test the agent thoroughly
5. Submit a pull request with a clear description

### Agent Guidelines
- Each agent should be self-contained and well-documented
- Include expected outputs and potential issues
- Provide clear use cases and prerequisites
- Follow the established template format

## 📝 Agent Template

Each agent should include:
- **Purpose**: What the agent does
- **Prerequisites**: Required tools/setup
- **Prompt**: The exact prompt to use with Claude Code
- **Expected Output**: What results to expect
- **Use Cases**: When to use this agent
- **Troubleshooting**: Common issues and solutions

See [template](templates/agent-template.md) for details.

## 🔍 Use Cases

These agents are particularly useful for:
- **Environment Audits**: Regular health checks of Python environments
- **Onboarding**: Setting up new team members' development environments
- **Troubleshooting**: Diagnosing package conflicts and installation issues
- **Documentation**: Generating reports on current infrastructure state
- **Cleanup**: Identifying unused packages and environments
- **Migration**: Assessing environments before upgrades or changes

## 🛠️ Best Practices

- Run agents in a safe environment before production use
- Review Claude's proposed changes before execution
- Keep agents updated as tools evolve
- Document any customizations you make
- Share insights and improvements with the community

## ⚠️ Disclaimer

These agents interact with your system's Python environments and package managers. Always:
- Review the actions Claude proposes before confirming
- Backup important environments before major changes
- Test in isolated environments when possible
- Understand what each agent does before running it

## 📚 Resources

- [Claude Code Documentation](https://docs.claude.com/en/docs/claude-code)
- [Anaconda Documentation](https://docs.anaconda.com/)
- [Conda Documentation](https://docs.conda.io/)
- [Python Package Management Best Practices](https://packaging.python.org/)

## 📊 Roadmap

- [ ] Create template for new agents
- [ ] Add pip-focused agents
- [ ] Develop Jupyter optimization agents
- [ ] Create GPU/CUDA validation suite
- [ ] Build containerization helpers
- [ ] Add CI/CD integration examples
- [ ] Develop cross-platform compatibility guides

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with [Claude](https://claude.ai) by Anthropic
- Inspired by the Data Science community's need for better infrastructure tooling
- Thanks to all contributors and users providing feedback

## 📬 Contact

Issues, questions, or suggestions? Please [open an issue](https://github.com/yourusername/claude-code-ds-agents/issues) or start a [discussion](https://github.com/yourusername/claude-code-ds-agents/discussions).

---

**Note**: This is an active work in progress. Agents are added as I develop and test them for my own Data Science workflows. Star ⭐ the repo to follow updates!
