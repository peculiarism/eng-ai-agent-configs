# AI Assistant Config Commons

![Image of a box of AI assistants](public/assets/main.jpg)

A public repository of AI agent configuration files for development teams — like a dotfiles equivalent for Claude Code, Cursor, Windsurf, and other AI-powered editors.

## 🎯 Purpose

This repository provides a curated collection of configuration files for popular AI coding assistants and agents. These configs help teams establish consistent development practices, workflows, and collaboration patterns when working with AI tools.

## 📁 Repository Structure

```
ai-assistant-configs/
├── README.md                     # This file
├── LICENSE                       # GPL-3.0 license
├── NOTICE.md                     # Attribution and provenance
├── CONTRIBUTING.md               # Contribution guidelines
├── index.yml                     # Searchable manifest with tags
│
├── claude/                       # Claude Code (Anthropic)
│   ├── README.md                 # Claude-specific guide
│   ├── CONFIGURATION_GUIDE.md    # Deep dive into Claude Code mechanisms
│   ├── general/                  # Interactive development configs
│   └── specialized/              # Workflow-specific configs
│
├── cursor/                       # Cursor Editor
│   ├── README.md
│   └── .cursorrules/             # Cursor rule files
│
├── codex/                        # Codex & autonomous agents
│   ├── README.md
│   ├── general/                  # Autonomous operation configs
│   └── specialized/              # Coming soon
│
├── cline/                        # Cline (VSCode extension)
│   ├── README.md                 # Coming soon
│   └── .clinerules/              # Memory bank configs
│
└── templates/                    # Config templates (coming soon)
```

**Active Tools:** Claude Code, Cursor, Codex, Cline
**Placeholders:** Windsurf, Devin, Augment Code (contributions welcome!)

## 🚀 Quick Start

### Using a Config

1. Browse the repository to find a config that matches your needs
2. Check the metadata header in each config file for:
   - Purpose and use case
   - Source and attribution
   - License information
3. Copy or adapt the config to your project
4. Customize as needed for your team's workflow

### Examples

**Claude Code - Interactive Development:**
```bash
# Global config for all projects
cp claude/general/global_development.md ~/.claude/CLAUDE.md

# Project-specific workflow
cp claude/specialized/git_workflow_trunk_based.md myproject/.claude/CLAUDE.md
```

**Cursor - Project Rules:**
```bash
# Copy to project root
cp cursor/.cursorrules/comprehensive_development.rules myproject/.cursorrules
```

**Codex - Autonomous Agent:**
```bash
# For autonomous coding sessions
cp codex/general/autonomous_agent_style.md myproject/.codex/agents.md
```

**Cline - Memory Bank:**
```bash
# VSCode extension configuration
cp cline/.clinerules/default_cline.md myproject/.clinerules
```

## 📋 Available Configurations

See [index.yml](index.yml) for a searchable catalog of all available configurations with tags, descriptions, and metadata.

---

### 🤖 Claude Code (Anthropic)

**Interactive AI-assisted development with conversational collaboration**

**📘 New to Claude Code?** Read [claude/CONFIGURATION_GUIDE.md](claude/CONFIGURATION_GUIDE.md) to understand the difference between CLAUDE.md, Output Styles, Slash Commands, Skills, and Sub-Agents. This is essential for avoiding context pollution!

**General Purpose:**
- `global_development.md` - Peer-to-peer collaborative development with planning-first approach
  - Treats AI as colleague, not assistant
  - Surfaces decisions explicitly
  - Technical discussion over validation
  - Test-driven development

**Specialized:**
- `team_tpm_security.md` - Scrum/Kanban hybrid team workflows
  - Role-based team designations (TPM, DevOps, QA, Security)
  - Sprint ceremonies and practices
  - Security integration
  - Definition of done criteria

- `git_workflow_trunk_based.md` - Trunk-based development with GitHub
  - Trunk-based branching strategy
  - Standard development workflow (SDW)
  - GitHub issues integration
  - Session start protocols
  - Technical debt vs technical leap framework

**Best for:** Interactive, collaborative development with back-and-forth discussion

---

### 🖱️ Cursor

**AI-powered code editor with contextual assistance**

**Comprehensive Development:**
- `comprehensive_development.rules` - Complete AI collaboration framework
  - Documentation-first approach
  - Task management and progress tracking
  - Code quality standards (TypeScript, linting)
  - Test-driven development
  - Debugging and troubleshooting
  - Security best practices
  - Version control standards

**Best for:** Teams wanting structured AI assistance with strong documentation practices

---

### 🔄 Codex

**Autonomous coding agents for extended independent work**

**General Purpose:**
- `autonomous_agent_style.md` - Autonomous operation principles
  - Persistent execution until genuinely blocked
  - Intelligent problem-solving with logging
  - Continuous self-verification
  - Safe terminal command handling
  - Work handoff documentation
  - Context management for long sessions

**Best for:** Unattended development sessions, autonomous multi-step tasks, exhaustive debugging

**Key difference:** Emphasizes working independently for long periods vs. collaborative interaction

---

### 🧠 Cline (VSCode Extension)

**Memory bank system for maintaining context across agent resets**

**General Purpose:**
- `default_cline.md` - Memory bank architecture
  - Structured documentation hierarchy (projectbrief, productContext, systemPatterns, etc.)
  - Session continuity protocols
  - Plan mode and Act mode workflows
  - Documentation update triggers

**Best for:** Agents with memory resets, maintaining project knowledge across sessions, structured context management

**Key feature:** Solves the "agent amnesia" problem with comprehensive documentation system

---

### 🌊 Other Tools

**Coming Soon:**
- Windsurf
- Devin
- Augment Code

**Want to contribute?** See [CONTRIBUTING.md](CONTRIBUTING.md)

## 🤝 Contributing

We welcome contributions! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:

- Submitting new configs
- Attribution requirements
- License compatibility
- Quality standards
- Confidentiality considerations

**Important**: Only submit configs you own or have permission to share.

## ⚖️ License & Attribution

This repository is licensed under **GNU General Public License v3.0 (GPL-3.0)**.

All configs are **original works** inspired by community best practices and discussions on platforms like Reddit, Discord, and developer forums. We've written fresh implementations rather than copying to avoid copyright issues while still benefiting from community wisdom.

See [NOTICE.md](NOTICE.md) for detailed provenance and [LICENSE](LICENSE) for full legal terms.

## 📖 Metadata Format

Each config includes a metadata header:

```markdown
# ---
# name: config_name.md
# tool: Claude Code | Cursor | Windsurf | etc.
# purpose: Brief description of what this config does
# source: inspired by community configs | original work for this repo
# license: GPL-3.0
# ---
```

This ensures transparency, attribution, and auditability.

## 🔍 Finding Configs

**By Tool**: Navigate to the tool-specific directory (e.g., `claude/`, `cursor/`)

**By Purpose**: Check `index.yml` for tags like:
- `developer`, `onboarding`, `ai-prompting`
- `coding`, `editor`, `collaboration`
- `git-workflow`, `testing`, `security`

**By Search**: Use GitHub's search or grep:
```bash
grep -r "purpose:" --include="*.md" .
```

## 🛡️ Safety & Best Practices

### ⚠️ Important: Context Pollution Warning

**These configuration files can significantly impact your AI assistant's behavior and token usage.**

Before adding configs to your AI assistant:

- **Understand token/context limits** - Config files consume part of your AI's context window
- **Start small** - Begin with one config and evaluate before adding more
- **Be selective** - Only use configs relevant to your current work
- **Monitor behavior** - Watch for unexpected AI responses or errors
- **Review regularly** - Remove configs you're no longer using

**Context pollution occurs when:**
- Too many configs are loaded simultaneously
- Conflicting instructions exist across multiple files
- Large configs consume excessive context space
- Instructions become unclear or contradictory

**Best practices:**
- Use project-specific configs rather than global ones when possible
- Combine multiple configs into one consolidated file if needed
- Remove or comment out sections that don't apply to your workflow
- Test configs individually before combining them

### General Safety Guidelines

Before using any config:

1. **Review the content** - Understand what the config instructs the AI to do
2. **Check attribution** - See NOTICE.md for provenance details
3. **Verify compatibility** - Ensure it works with your tool version
4. **Remove sensitive info** - Never include credentials, API keys, or proprietary data
5. **Test in isolation** - Try configs in a test project first
6. **Be aware of context usage** - Large configs reduce available context for your actual code

## 🆚 Choosing the Right Config

| If you want... | Use this tool/config |
|---|---|
| Back-and-forth planning and discussion | Claude Code - `global_development.md` |
| Team workflows with defined roles | Claude Code - `team_tpm_security.md` |
| Trunk-based git practices | Claude Code - `git_workflow_trunk_based.md` |
| Documentation-first AI collaboration | Cursor - `comprehensive_development.rules` |
| Autonomous work sessions (minimal interruption) | Codex - `autonomous_agent_style.md` |
| Agent to exhaust options before asking | Codex - `autonomous_agent_style.md` |
| Maintaining context across agent resets | Cline - `default_cline.md` |
| Structured project memory system | Cline - `default_cline.md` |

## 📚 Resources

**Official Documentation:**
- [Claude Code](https://docs.anthropic.com/claude/docs/claude-code)
- [Cursor](https://cursor.sh/docs)
- [Cline (VSCode Extension)](https://github.com/cline/cline)

**Community Resources:**
- [Claude Code Configuration Analysis](https://github.com/AgiFlow/claude-code-prompt-analysis)
- [r/ClaudeCode](https://reddit.com/r/ClaudeCode) - Community discussions
- [r/Cursor](https://reddit.com/r/cursor) - Cursor community

**This Repository:**
- [CONFIGURATION_GUIDE.md](claude/CONFIGURATION_GUIDE.md) - Understanding Claude Code mechanisms
- [NOTICE.md](NOTICE.md) - Provenance and attribution
- [CONTRIBUTING.md](CONTRIBUTING.md) - How to contribute

## 🙏 Acknowledgments

This repository exists thanks to the broader AI development community, including contributors on Reddit, Discord, and other forums who have shared their configs and best practices. All configurations in this repository are original works inspired by community wisdom.

**Special Thanks:**
- The r/ClaudeCode community for sharing configuration insights
- [wshobson/agents](https://github.com/wshobson/agents) for inspiring agent configuration frameworks
- All developers who openly share their AI development workflows

See [NOTICE.md](NOTICE.md) for detailed provenance.

## 📧 Questions or Feedback?

- Open an [issue](https://github.com/yourusername/llm-configs/issues) for questions or suggestions
- Submit a [pull request](https://github.com/yourusername/llm-configs/pulls) for new configs
- Share your experience using these configs in [discussions](https://github.com/yourusername/llm-configs/discussions)

---

**Generated by the community, for the community** ✨

*Last updated: 2025-11-03*
