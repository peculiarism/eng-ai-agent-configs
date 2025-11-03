# Contributing to LLM Config Commons

Thank you for considering contributing to this repository! This guide will help you submit configs safely and properly.

## 🎯 What We're Looking For

We welcome contributions of:

- **AI agent configuration files** for popular tools (Claude Code, Cursor, Windsurf, Devin, etc.)
- **Workflow patterns** and development best practices
- **Team collaboration guides** for working with AI assistants
- **Documentation improvements** and clarifications
- **Bug fixes** and formatting improvements

## ⚖️ Legal Requirements

Before contributing, ensure you meet these requirements:

### You Must Only Submit Configs That:

1. **You own** - Configs you personally created
2. **You have permission to share** - Configs where you have explicit authorization
3. **Are publicly available** - Configs already shared publicly (with proper attribution)
4. **Contain no confidential information** - No proprietary data, trade secrets, or internal company info
5. **Contain no PII** - No personally identifiable information
6. **Are compatible with GPL-3.0** - Content that can be licensed under GPL-3.0

### You Must NOT Submit:

- ❌ Configs from private company repositories without authorization
- ❌ Configs marked as confidential or proprietary
- ❌ Configs containing API keys, credentials, or secrets
- ❌ Configs with restrictive licenses incompatible with GPL-3.0
- ❌ Configs containing personal information
- ❌ Configs you found but don't have permission to share

## 📝 How to Contribute

### Step 1: Choose the Right Category

Determine which tool and category your config belongs to:

- `claude/general/` - General Claude Code configs
- `claude/specialized/` - Specialized workflows (git, team practices, etc.)
- `cursor/.cursorrules/` - Cursor rule files
- `windsurf/` - Windsurf configs
- `devin/configs/` - Devin configs
- `cline/configs/` - Cline configs
- Other tools as applicable

### Step 2: Add Metadata Header

Every config must include a metadata header:

```markdown
# ---
# name: your_config_name.md
# tool: Claude Code | Cursor | Windsurf | etc.
# purpose: Brief description of what this config does (1-2 sentences)
# source: inspired by community configs | original work for this repo
# license: GPL-3.0
# ---
```

**Metadata Guidelines:**

- **name**: Descriptive filename that indicates purpose
- **tool**: Which AI tool this config is for
- **purpose**: Clear, concise description (helps others find it)
- **source**:
  - `inspired by community configs` - Based on community best practices
  - `inspired by community configs shared on [platform]` - If you want to note where (e.g., Reddit, Discord)
  - `original work for this repo` - Completely original creation
- **license**: Always use `GPL-3.0`

**Important**: We prefer original implementations inspired by community patterns rather than direct adaptations. This avoids copyright issues while still benefiting from community wisdom.

### Step 3: Format Your Config

- Use clear, readable markdown
- Include comments explaining complex sections
- Break long files into logical sections
- Test the config before submitting
- Remove any sensitive information (credentials, paths, company names)

### Step 4: Update Documentation

When adding a new config:

1. Add an entry to `index.yml` (see format below)
2. Update the tool-specific README (e.g., `claude/README.md`)
3. Update main `README.md` if adding a new category

### Step 5: Submit a Pull Request

1. Fork the repository
2. Create a feature branch: `git checkout -b add-config-name`
3. Add your config file with metadata header
4. Update `index.yml` and relevant READMEs
5. Commit with clear message: `git commit -m "Add: config_name for [tool]"`
6. Push and create a pull request

## 📋 index.yml Format

Add an entry to `index.yml` for your config:

```yaml
- name: your_config_name.md
  tool: Claude Code
  category: general
  path: claude/general/your_config_name.md
  purpose: Brief description
  license: GPL-3.0
  tags:
    - developer
    - workflow
    - collaboration
```

**Tag Suggestions:**
- General: `developer`, `team`, `collaboration`, `ai-prompting`
- Technical: `git-workflow`, `testing`, `security`, `devops`
- Specific: `scrum`, `kanban`, `trunk-based`, `tdd`

## 🔍 Review Process

Your contribution will be reviewed for:

1. **Legal compliance** - Proper licensing and no confidential info
2. **Quality** - Clear, useful, well-documented
3. **Metadata** - Complete and accurate headers
4. **Formatting** - Follows repository conventions
5. **Safety** - No security risks or harmful patterns

We may ask for clarifications or changes before merging.

## ⚠️ Original Work vs Inspiration

**Preferred Approach**: Create original configs inspired by community patterns

Rather than adapting or copying specific configs, we encourage you to:
1. Observe patterns and best practices in community discussions
2. Identify what makes them effective
3. Write your own original implementation
4. Note in metadata that it's "inspired by community configs"

This approach:
- ✅ Avoids copyright issues
- ✅ Gives credit to community wisdom
- ✅ Ensures clean GPL-3.0 licensing
- ✅ Creates truly original content

Example:
```markdown
# ---
# name: my_cursor_workflow.rules
# tool: Cursor
# purpose: TDD workflow patterns for TypeScript projects
# source: inspired by community configs shared on Reddit
# license: GPL-3.0
# ---
```

## 🛡️ Security & Privacy

### Before Submitting, Review For:

- [ ] No API keys or credentials
- [ ] No internal company paths or URLs
- [ ] No personally identifiable information
- [ ] No proprietary algorithms or trade secrets
- [ ] No customer data or examples
- [ ] No .env file contents
- [ ] No database connection strings

### Use Generic Examples:

❌ **Bad**: `DATABASE_URL=postgres://user:pass@prod.mycompany.com/db`
✅ **Good**: `DATABASE_URL=your_database_url_here`

❌ **Bad**: `/Users/john.smith/mycompany/secret-project/`
✅ **Good**: `/path/to/your/project/`

## 🤝 Code of Conduct

When contributing:

- Be respectful and professional
- Provide constructive feedback
- Focus on the content, not the person
- Help others learn and improve
- Follow community guidelines

## 📧 Questions?

If you're unsure about:
- Whether you can submit a config
- How to attribute sources
- Licensing compatibility
- Anything else

Open an issue tagged `question` or `licensing` and we'll help clarify.

## 🙏 Recognition

All contributors will be recognized in:
- Git commit history
- GitHub contributors page
- NOTICE.md attribution file (for significant contributions)

Thank you for helping build the LLM Config Commons! ✨

---

**License Note**: By contributing to this repository, you agree to license your contributions under GPL-3.0. You certify that you have the right to submit the contribution and that it complies with all requirements above.
