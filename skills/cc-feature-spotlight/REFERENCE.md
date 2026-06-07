# CC Feature Spotlight — Reference

## Official Documentation Structure
docs.anthropic.com/claude-code sections:
- /overview — what Claude Code is and key concepts
- /getting-started — installation and first run
- /agents — sub-agent system and agent file format
- /hooks — hook events (PreToolUse, PostToolUse, Stop, Notification)
- /mcp — Model Context Protocol configuration
- /settings — settings.json complete reference
- /commands — slash command file format
- /permissions — allow/deny security model
- /skills — skills system and SKILL.md format
- /plugins — plugin architecture

## SKILL.md Frontmatter Schema
```yaml
---
name: skill-name          # required: unique kebab-case identifier
description: string       # required: invocation trigger + what it does
---
```

## Agent Frontmatter Schema
```yaml
---
name: agent-name          # required
description: string       # required: triggers and capabilities
---
```

## Typical .claude/ Project Structure
```
.claude/
├── agents/        # agent .md files
├── commands/      # command .md files (become /command-name)
├── hooks/         # hook scripts (.py, .js, .sh)
├── skills/        # local skill directories
└── settings.local.json
```

## settings.json Key Sections
- `permissions.allow` — array of allowed tool patterns
- `permissions.deny` — array of denied tool patterns
- `hooks.PreToolUse` — array of {matcher, command, timeout}
- `hooks.PostToolUse` — array of {command, timeout}
- `hooks.Stop` — array of {command, timeout}
- `hooks.Notification` — array of {command, timeout}
