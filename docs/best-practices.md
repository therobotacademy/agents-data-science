# Best Practices for Claude Code Agents

> Guidelines for safely and effectively using Claude Code agents in Data Science environments

## 🎯 General Principles

### 1. Safety First

**Always review before execution**
- Read through Claude's proposed actions carefully
- Understand what commands will be executed
- Check which files will be modified or created
- Verify paths and targets are correct

**Use version control**
- Commit your work before running destructive agents
- Create feature branches for experimental changes
- Document what agents you ran and when

**Test in isolation**
- Use virtual environments for testing
- Run agents on non-production systems first
- Keep backup copies of critical configurations

### 2. Environment Hygiene

**Separate concerns**
- Keep project environments isolated
- Don't mix production and development environments
- Use dedicated environments for testing agents

**Regular maintenance**
- Run auditing agents monthly or after major changes
- Clean up unused environments periodically
- Update packages and dependencies regularly

**Documentation**
- Keep track of environment purposes
- Document custom configurations
- Maintain a changelog of agent runs and their outcomes

### 3. Effective Prompting

**Be specific**
```
❌ "Check my Python setup"
✅ "Audit my Anaconda installation, listing all environments, checking for 
   package conflicts, and identifying environments that haven't been used 
   in 3+ months"
```

**Provide context**
- Mention your OS and version
- Specify what you're trying to accomplish
- Include any error messages or symptoms you've observed

**Set boundaries**
```
Good examples:
- "Only analyze, don't make any changes"
- "Propose changes but wait for my approval"
- "Focus on environments starting with 'project-'"
```

## 🔧 Agent-Specific Best Practices

### Environment Auditing Agents

**Before running:**
- Close Jupyter notebooks and IDEs using the environments
- Deactivate any active conda/virtual environments
- Note which environments are currently in use

**Interpreting results:**
- Pay attention to package conflict warnings
- Check for security vulnerabilities in outdated packages
- Review disk space usage for large environments

**Taking action:**
- Don't delete environments without verifying they're unused
- Update packages incrementally, not all at once
- Test critical workflows after making changes

### Package Management Agents

**Dependency resolution:**
- Always create environment.yml or requirements.txt backups
- Test package updates in a cloned environment first
- Document why specific package versions are pinned

**Installation order matters:**
- Install conda packages before pip packages
- Use conda-forge channel consistently
- Avoid mixing conda and pip for the same package

### System Configuration Agents

**Know your baseline:**
- Document your current working configuration
- Keep track of environment variables and PATH settings
- Save copies of configuration files (.condarc, .bashrc, etc.)

**Rollback plan:**
- Know how to restore previous configurations
- Keep installation logs
- Document manual customizations that agents might not detect

## 📊 Workflow Recommendations

### 1. Regular Auditing Schedule

**Weekly:**
- Quick environment health check
- Check for security updates

**Monthly:**
- Full environment audit
- Cleanup unused packages and environments
- Review disk space usage

**Quarterly:**
- Deep system audit
- Update base installations (Python, Anaconda, etc.)
- Review and update documentation

### 2. Before Major Changes

**Pre-flight checklist:**
- [ ] Run full environment audit
- [ ] Export current environment specifications
- [ ] Commit all code changes
- [ ] Document current state
- [ ] Create system restore point (if applicable)

### 3. After Issues

**Troubleshooting workflow:**
1. Run relevant auditing agent to capture current state
2. Review error messages and logs
3. Use agent to identify conflicts or missing dependencies
4. Test proposed solutions in isolated environment
5. Document the issue and solution

## 🚫 Common Pitfalls to Avoid

### Antipattern 1: Running agents blindly
```
❌ Copy-paste agent prompt → accept all changes → hope for the best
✅ Understand the agent → review proposals → test changes → verify results
```

### Antipattern 2: Ignoring warnings
```
❌ "It's just a warning, probably fine..."
✅ Investigate warnings → understand implications → address proactively
```

### Antipattern 3: Over-reliance on automation
```
❌ Using agents without understanding what they do
✅ Learn the underlying tools → use agents to augment knowledge
```

### Antipattern 4: Skipping backups
```
❌ "This agent should be safe..."
✅ Always backup before major changes
```

### Antipattern 5: Mixing package managers carelessly
```
❌ Installing some packages via conda, others via pip randomly
✅ Follow a consistent strategy (conda first, then pip for unavailable packages)
```

## 🎓 Learning and Improvement

### Understanding Agent Outputs

**Learn from the reports:**
- Study how agents analyze your system
- Understand the metrics and checks they perform
- Use outputs as learning opportunities

**Build mental models:**
- Understand dependency relationships
- Learn about package ecosystems
- Develop intuition for common issues

### Customizing Agents

**Start simple:**
- Use agents as-is to understand their behavior
- Note what works well for your use case
- Identify what could be improved

**Iterate thoughtfully:**
- Modify one aspect at a time
- Test changes thoroughly
- Document your customizations

### Sharing Knowledge

**Contribute back:**
- Document issues you encounter
- Share solutions that worked for you
- Suggest improvements to existing agents

## 🔒 Security Considerations

### Credential Safety

**Never commit:**
- API keys or tokens
- Passwords or secrets
- Private environment variables

**When using agents:**
- Review commands for credential exposure
- Be cautious with agents that access network resources
- Don't share agent outputs that might contain sensitive data

### Code Review

**Before running any agent:**
- Understand what system access it requires
- Check for network calls or external dependencies
- Verify it doesn't request unnecessary permissions

### Data Privacy

**Be mindful of:**
- Package names that might reveal proprietary work
- Environment names that expose project details
- Paths that might contain sensitive information

## 📈 Performance Tips

### Optimize Agent Execution

**For faster results:**
- Limit scope when possible (specific environments only)
- Skip unnecessary checks if you know the state
- Cache results when running similar agents repeatedly

**For thorough analysis:**
- Allow more time for comprehensive audits
- Include all optional checks
- Generate detailed reports for documentation

### Resource Management

**During agent execution:**
- Close unnecessary applications
- Free up disk space if checking large environments
- Monitor system resources for long-running agents

## ✅ Checklist: Before Running Any Agent

- [ ] I understand what this agent will do
- [ ] I've backed up any critical configurations
- [ ] I've committed my code changes
- [ ] I know how to undo changes if needed
- [ ] I'm in the correct directory/environment
- [ ] I have time to review the results properly
- [ ] I'm prepared to investigate any issues found

---

**Remember**: Claude Code agents are powerful tools to augment your workflow, not replace your understanding. Use them to save time and catch issues, but always maintain awareness of your development environment's state.

**Last Updated**: 2025-02-12
