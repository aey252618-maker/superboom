---
name: cc-feature-spotlight
description: Use when the user wants to understand how a specific Claude Code feature works, asks for examples of hooks, MCP, agents, skills, permissions, or settings, wants best practices for a Claude Code feature, or asks what changed in a feature area in recent versions.
---

## Overview

Research and explain any Claude Code feature with depth: how it works technically, configuration syntax, minimal and advanced examples, gotchas, recent changes, and best practices.

## When to Use

- User asks: "How do hooks work?", "Show me MCP setup", "What's the skills format?", "/cc-feature hooks"
- User wants examples for a specific Claude Code feature
- User is configuring a feature and needs the correct syntax
- User asks "what changed" in a feature area across recent versions

## Core Pattern

1. Invoke `claudecode-scout` with Feature Research protocol
2. Cite official docs as primary source; community usage as secondary
3. Always include: minimal example + advanced example + gotchas
4. Flag explicitly if a feature is experimental, poorly documented, or recently changed

## Feature Areas

| Keyword | Covers |
|---------|--------|
| `agents` | Agent .md format, YAML frontmatter, invocation patterns |
| `hooks` | PreToolUse/PostToolUse/Stop/Notification, hook scripts |
| `mcp` | MCP server setup, tool definitions, `.mcp.json` config |
| `skills` | SKILL.md format, frontmatter schema, plugin vs. local skills |
| `commands` | Command .md format, `$ARGUMENTS`, slash command system |
| `permissions` | allow/deny lists, tool patterns, settings hierarchy |
| `settings` | settings.json vs settings.local.json, all config keys |
| `memory` | Persistent memory tools, CLAUDE.md project context |
| `compact` | /compact command, context window management |
| `plugins` | Plugin architecture, `.claude-plugin/` format |

## Quick Reference

| Modifier | Effect |
|----------|--------|
| `[feature]` | Deep-dive on that feature |
| *(none)* | List available feature areas |
| `quick` / `tldr` | Condensed 1-page overview |
| `deep` | Full technical deep-dive |
| `thai` | Thai output (code blocks stay English) |
| `examples` | Multiple real-world examples focus |
| `changes` | What changed in recent versions |

## Implementation

### Step 1: Identify feature
If no argument: list all feature areas from the table above and ask user to choose.

### Step 2: Research
```
claudecode-scout → Feature Research protocol
Primary: docs.anthropic.com/claude-code/[feature]
Secondary: github.com/anthropics/claude-code issues + community examples
```

### Step 3: Output format
```
## Claude Code Feature: [FEATURE NAME]

### What it is
[1-paragraph plain-English explanation]

### How it works (technical)
[Architecture, data flow, processing]

### Configuration
[Exact syntax, all options, annotated]

### Example: Minimal
[Simplest working example]

### Example: Advanced
[Production-quality real-world example]

### Common Gotchas
- [Non-obvious behaviors]

### Recent Changes
[Any changes in recent Claude Code versions]

### Best Practices
[Official guidance + community consensus]
```

For `thai`: translate all narrative text, keep code blocks and technical terms in English.

## Common Mistakes
- Documenting unconfirmed config options
- Not flagging when a feature is experimental or beta
- Skipping the "what changed" note when feature has recent history
