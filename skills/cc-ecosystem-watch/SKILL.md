---
name: cc-ecosystem-watch
description: Use when the user asks what plugins are available for Claude Code, wants to find MCP servers that work with Claude Code, asks about IDE integrations, wants to discover third-party tools built for Claude Code, or asks what's new in the Claude Code ecosystem this week.
---

## Overview

Map and monitor the Claude Code ecosystem: plugins, MCP servers, IDE integrations, GitHub Actions, and third-party tools. Surface what's new, what's popular, and what's worth installing.

## When to Use

- User asks: "What MCP servers can I use with Claude Code?", "Any new Claude Code plugins?", "/cc-ecosystem"
- User is setting up a Claude Code workflow and wants to discover available tools
- User asks about IDE integrations beyond the official VS Code extension
- User wants to find automation workflows (GitHub Actions, CI/CD) using Claude Code

## Core Pattern

1. Invoke `claudecode-scout` with Ecosystem Discovery protocol
2. Segment findings: Official / Community-Maintained / Experimental / Archived
3. Always include stars/last-commit date as credibility signals
4. Flag unmaintained tools (no commits > 6 months)

## Quick Reference

| Argument | Behavior |
|----------|----------|
| *(none)* | Full ecosystem overview |
| `mcp` | MCP servers only |
| `plugins` | Skill/agent packages only |
| `ide` | IDE integrations only |
| `workflows` | CI/CD and automation only |
| `new` | New additions this week |
| `top` | Most popular by stars |
| `thai` | Output in Thai |

## Implementation

### Step 1: Gather data
```
claudecode-scout → Ecosystem Discovery protocol
GitHub topics: claude-code, claude-code-plugin, claude-code-mcp
MCP directory: modelcontextprotocol.io/servers
npm: search @anthropic-ai/* + "claude-code"
VS Code Marketplace: "claude code"
```

### Step 2: Output format
```
## Claude Code Ecosystem Watch — [date]

### New This Week
[3-5 new tools/plugins/integrations]

### MCP Server Spotlight
#### [Server Name]
- Repo: [URL] | Stars: [n] | Last commit: [date]
- What it does: [1 sentence]
- Install: [command]
- Status: [Official|Community|Experimental]

### Plugin / Skills Packages
| Name | Author | Stars | Description |

### IDE Integrations
| Editor | Integration | Status |

### Worth Installing Right Now
1. [Tool] — [1-sentence rationale]
2. [Tool] — [1-sentence rationale]
3. [Tool] — [1-sentence rationale]

Ecosystem health: [N] active repos | [N] new this month
```

For `thai`: translate narrative text and rationales; keep repo names, install commands, and URLs in English.

## Common Mistakes
- Recommending tools without verifying they exist on a real public repo
- Not flagging unmaintained tools (last commit > 6 months)
- Conflating MCP servers for general use with MCP servers specifically designed for Claude Code workflows
