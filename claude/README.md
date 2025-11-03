# Claude Code Configurations

This directory contains configuration files for [Claude Code](https://docs.anthropic.com/claude/docs/claude-code), Anthropic's official CLI for Claude.

## 📁 Directory Structure

```
claude/
├── CONFIGURATION_GUIDE.md  # Understanding Claude Code configuration mechanisms
├── general/                # General-purpose configs for all projects
└── specialized/            # Specialized configs for specific workflows
```

## 📘 Understanding Claude Code Configuration

**New to Claude Code configuration?** Start with [CONFIGURATION_GUIDE.md](CONFIGURATION_GUIDE.md)

This guide explains the difference between:
- **CLAUDE.md** - Persistent project context (what these configs are)
- **Output Styles** - Session-level behavior changes
- **Slash Commands** - Single-turn prompt injection
- **Skills** - Autonomous tool invocation
- **Sub-Agents** - Isolated conversations

Understanding these mechanisms helps you avoid context pollution and use Claude Code effectively.

## 🚀 Available Configurations

### General Purpose

**`global_development.md`**
- **Purpose**: Peer-to-peer collaborative development style with planning-first approach
- **Best for**: Individual developers or small teams who want thoughtful, deliberate development
- **Key features**:
  - Planning before implementation
  - Technical discussion over assistant-style responses
  - Constructive criticism and pushback
  - Test-driven development

### Specialized

**`team_tpm_security.md`**
- **Purpose**: Team practices for Scrum/Kanban hybrid workflows with security integration
- **Best for**: Development teams with defined roles (TPM, DevOps, QA, Security)
- **Key features**:
  - Scrum + Kanban hybrid methodology
  - Role-based team designations
  - Security integration in development cycle
  - Definition of done criteria

**`git_workflow_trunk_based.md`**
- **Purpose**: Comprehensive trunk-based development workflow
- **Best for**: Teams practicing trunk-based development with GitHub
- **Key features**:
  - Trunk-based development patterns
  - Standard development workflow (SDW)
  - GitHub issues integration
  - Session start protocols
  - Technical debt vs technical leap decision-making

## 💡 How to Use

### Global Configuration (All Projects)

Copy to your global Claude settings:

```bash
cp claude/general/global_development.md ~/.claude/CLAUDE.md
```

### Project-Specific Configuration

Copy to a specific project:

```bash
cp claude/specialized/git_workflow_trunk_based.md myproject/.claude/
```

### Combining Configurations

You can combine multiple configs by concatenating them:

```bash
cat claude/general/global_development.md \
    claude/specialized/team_tpm_security.md \
    > myproject/.claude/CLAUDE.md
```

## 📖 Configuration Format

Claude Code configurations use markdown format and are typically placed in:
- **Global**: `~/.claude/CLAUDE.md`
- **Project**: `project-root/.claude/CLAUDE.md`

## 🎯 Choosing the Right Config

| If you want... | Use this config |
|---|---|
| Collaborative, thoughtful development | `general/global_development.md` |
| Team-based development with roles | `specialized/team_tpm_security.md` |
| Trunk-based git workflow | `specialized/git_workflow_trunk_based.md` |
| All of the above | Combine multiple configs |

## 🔧 Customization Tips

1. **Team member names**: Replace placeholders like `[Argos]`, `[Meridian]` with actual names
2. **Branching strategy**: Adjust git workflow to match your team's practices
3. **Tools**: Update references to your actual tooling (CI/CD, issue trackers, etc.)
4. **Ceremonies**: Modify sprint cycles and meeting cadence as needed

## 📚 Related Documentation

- [Claude Code Official Docs](https://docs.anthropic.com/claude/docs/claude-code)
- [Main Repository README](../README.md)
- [Contributing Guidelines](../CONTRIBUTING.md)

## 🤝 Contributing

Have a Claude Code config to share? See [CONTRIBUTING.md](../CONTRIBUTING.md) for guidelines.

---

**License**: GPL-3.0 | See [LICENSE](../LICENSE) for details
