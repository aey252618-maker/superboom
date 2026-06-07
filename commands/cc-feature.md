---
description: Deep dive ลงใน Claude Code feature ที่ระบุ — agents, hooks, MCP, skills, commands, permissions, settings. Invoke as /cc-feature [feature-name] for a thorough explanation with examples.
---

Use the `claudecode-scout` agent to research the specified Claude Code feature from official docs and community sources.

Then invoke the `cc-feature-spotlight` skill to produce a structured deep-dive.

Feature to spotlight: $ARGUMENTS

**If no argument provided**, ask the user which feature they want to explore and list:
- `agents` — sub-agent system and agent .md file format
- `hooks` — PreToolUse/PostToolUse/Stop/Notification hook system
- `mcp` — Model Context Protocol servers and tool definitions
- `skills` — skills system and SKILL.md format
- `commands` — slash command .md file format and $ARGUMENTS
- `permissions` — allow/deny list and security model
- `settings` — settings.json hierarchy and all config keys
- `memory` — persistent memory and CLAUDE.md project context
- `compact` — context window management and /compact command
- `plugins` — plugin architecture and .claude-plugin/ format

**Depth modifiers (combine with feature name):**

| Modifier | Output |
|----------|--------|
| *(none)* | Balanced overview with examples |
| `quick` / `tldr` | Condensed 1-page summary |
| `deep` | Full technical deep-dive with all examples |
| `thai` | Output in Thai (code blocks stay English) |
| `examples` | Focus on real-world usage examples |
| `changes` | Focus on what changed in recent versions |

Example: `/cc-feature hooks deep` or `/cc-feature mcp thai`
