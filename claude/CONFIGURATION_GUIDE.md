# Claude Code Configuration Mechanisms

**Understanding the different ways to configure Claude Code and when to use each approach.**

*Based on community research and analysis shared on r/ClaudeCode*

---

## Overview

Claude Code offers multiple ways to influence its behavior, each with different scopes, persistence, and use cases. Understanding these mechanisms helps you configure Claude Code effectively without causing context pollution or unexpected behavior.

## The Five Configuration Mechanisms

### 1. CLAUDE.md - Persistent Project Context

**What it is:** Configuration file injected into every conversation turn.

**Scope:** Project-level or global
**Persistence:** Every message in every conversation
**Location:**
- Project: `project-root/.claude/CLAUDE.md`
- Global: `~/.claude/CLAUDE.md`

**How it works:**
```json
{
  "messages": [{
    "role": "user",
    "content": [{
      "type": "text",
      "text": "<system-reminder>\nContents of /path/to/CLAUDE.md:\n\n[your CLAUDE.md content]\n</system-reminder>"
    }]
  }]
}
```

**Use when:**
- Setting project-wide development standards
- Defining team workflows and practices
- Establishing coding conventions
- Configuring behavior for all conversations

**⚠️ Context Impact:** HIGHEST - Injected into every single message

**Best for:** Long-term, project-wide instructions that should always apply

---

### 2. Output Styles - Session System Prompt Modification

**What it is:** Modifies the system prompt for entire session duration.

**Scope:** Session-level
**Persistence:** Until you change the style or restart
**Command:** `/output-style <style-name>`

**How it works:**
```json
{
  "system": [
    {"type": "text", "text": "You are Claude Code..."},
    {"type": "text", "text": "# Output Style: software-architect\n[instructions...]"}
  ],
  "messages": [...]
}
```

**Use when:**
- Switching between different communication modes (technical, concise, verbose)
- Adapting output format for different audiences
- Changing verbosity or detail level temporarily

**⚠️ Context Impact:** MEDIUM - Persists in system prompt until changed

**Best for:** Temporary changes in how Claude communicates

**Gotcha:** Easy to forget which style is active, causing unexpected behavior

---

### 3. Slash Commands - Single-Turn Prompt Injection

**What it is:** Pure string substitution for single interactions.

**Scope:** Single turn
**Persistence:** One message only
**Format:** `/command-name [arguments]`

**How it works:**
```json
{
  "messages": [{
    "role": "user",
    "content": [{
      "type": "text",
      "text": "<command-message>review is running…</command-message>\n[file contents]\nARGUMENTS: @file.js"
    }]
  }]
}
```

**Use when:**
- Running repeatable workflows (review, refactor, test)
- Injecting standardized prompts with dynamic content
- One-off specialized tasks

**⚠️ Context Impact:** LOW - Only affects single message

**Best for:** Explicit, controlled, repeatable workflows

**Examples:** `/review @file.js`, `/refactor @component.tsx`

---

### 4. Skills - Autonomous Tool Invocation

**What it is:** Claude autonomously invokes skills based on semantic match.

**Scope:** Autonomous
**Persistence:** When Claude decides it's relevant
**Location:** `.claude/skills/SKILL_NAME/SKILL.md`

**How it works:**
```javascript
// Step 1: Assistant decides to use skill
{
  "role": "assistant",
  "content": [{
    "type": "tool_use",
    "name": "Skill",
    "input": {"command": "slack-gif-creator"}
  }]
}

// Step 2: Skill content returned (can execute arbitrary code)
{
  "role": "user",
  "content": [{
    "type": "tool_result",
    "content": "[SKILL.md injected]"
  }]
}
```

**Use when:**
- Creating domain-specific capabilities
- Building tools Claude can invoke autonomously
- Extending Claude's capabilities

**⚠️ SECURITY WARNING:** Skills can execute arbitrary bash commands with unstructured I/O. For production use, prefer MCP (Model Context Protocol) which has structured JSON I/O, schema validation, and proper access control.

**⚠️ Context Impact:** VARIABLE - Only when invoked, but can execute code

**Best for:** Personal tooling and experimentation (use MCP for production)

---

### 5. Sub-Agents - Isolated Autonomous Conversations

**What it is:** Separate conversations with independent system prompts.

**Scope:** Isolated conversation
**Persistence:** Duration of sub-agent task
**Tool:** `Task` tool with `subagent_type`

**How it works:**
```javascript
// Main conversation delegates
{
  "role": "assistant",
  "content": [{
    "type": "tool_use",
    "name": "Task",
    "input": {
      "subagent_type": "Explore",
      "prompt": "Analyze auth flows..."
    }
  }]
}

// Sub-agent runs in isolated conversation
{
  "system": "[Explore agent system prompt]",
  "messages": [{"role": "user", "content": "Analyze auth flows..."}]
}

// Results returned
{
  "role": "user",
  "content": [{
    "type": "tool_result",
    "content": "[findings]"
  }]
}
```

**Use when:**
- Delegating complex, multi-step tasks
- Need isolation from main conversation context
- Running specialized analysis or exploration

**Key behavior:** Sub-agents DO receive CLAUDE.md context automatically, preserving project-level standards.

**⚠️ Context Impact:** ISOLATED - Separate conversation with own context

**Best for:** Complex autonomous tasks that benefit from isolation

**Limitation:** Cannot directly reference main conversation history; must pass context explicitly

---

## Quick Reference Table

| Mechanism | Persistence | Context Cost | Control | Best For |
|-----------|-------------|--------------|---------|----------|
| **CLAUDE.md** | Every message | HIGHEST | Explicit | Project standards, always-on rules |
| **Output Styles** | Session | MEDIUM | Explicit | Communication style changes |
| **Slash Commands** | Single turn | LOW | Explicit | Repeatable workflows |
| **Skills** | Autonomous | VARIABLE | Autonomous | Personal tools (use MCP for prod) |
| **Sub-Agents** | Task duration | ISOLATED | Autonomous | Complex delegated tasks |

## Context Pollution Prevention

### Symptoms of Context Pollution

- Unexpected or inconsistent AI responses
- "I don't understand" errors when context is too large
- Slow response times
- Instructions being ignored or contradicted
- Token limit errors

### Best Practices

1. **Start with CLAUDE.md only** - Add other mechanisms as needed
2. **Be selective** - Only include instructions relevant to current work
3. **Avoid redundancy** - Don't repeat instructions across mechanisms
4. **Monitor active styles** - Know which output style is active
5. **Review regularly** - Remove unused configurations
6. **Test individually** - Validate each mechanism before combining
7. **Prefer explicit over autonomous** - Use slash commands over skills when possible

## When to Use What

**For project-wide standards:**
- ✅ CLAUDE.md

**For temporary behavior changes:**
- ✅ Output Styles

**For repeatable workflows:**
- ✅ Slash Commands

**For personal automation:**
- ⚠️ Skills (personal use only)
- ✅ MCP (production use)

**For complex delegated tasks:**
- ✅ Sub-Agents

## Advanced: Combining Mechanisms

You can combine mechanisms, but be aware of interactions:

**Safe combinations:**
- CLAUDE.md + Slash Commands ✅
- CLAUDE.md + Sub-Agents ✅
- Output Styles + Slash Commands ✅

**Potentially conflicting:**
- CLAUDE.md + Output Styles ⚠️ (may have contradictory instructions)
- Multiple Skills + CLAUDE.md ⚠️ (ensure they don't conflict)

**High context cost:**
- CLAUDE.md + Output Styles + Multiple Skills ❌ (likely too much context)

## Security Considerations

**Skills Security Issue:**
- Can execute arbitrary bash commands
- Unstructured I/O (no schema validation)
- No proper access control
- Use only for personal, trusted workflows

**MCP Alternative:**
- Structured JSON I/O
- Schema validation
- Proper access control
- Production-ready

**For production use:** Always prefer MCP over Skills

## Further Reading

- [Claude Code Documentation](https://docs.claude.com/en/docs/claude-code)
- [Output Styles Documentation](https://docs.claude.com/en/docs/claude-code/output-styles)
- [MCP Documentation](https://modelcontextprotocol.io/)
- [Community Analysis Repository](https://github.com/AgiFlow/claude-code-prompt-analysis)

---

**Note:** This guide is based on community research and may evolve as Claude Code updates. Always refer to official documentation for the latest information.

*Last updated: 2025-11-03*
