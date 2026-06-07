---
description: ดู Claude Code ecosystem — plugins, MCP servers, IDE integrations, third-party tools. Invoke as /cc-ecosystem to discover what has been built for and around Claude Code.
---

Use the `claudecode-scout` agent to map the Claude Code ecosystem landscape.

Then invoke the `cc-ecosystem-watch` skill to present findings.

Arguments: $ARGUMENTS

**Behavior by argument:**

| Argument | Output |
|----------|--------|
| *(none)* | Full ecosystem overview (new items + top picks) |
| `mcp` | MCP servers only |
| `plugins` | Skill/agent plugin packages only |
| `ide` | IDE and editor integrations only |
| `workflows` | CI/CD and automation integrations only |
| `new` | New additions in the last 7 days |
| `top` | Most popular/starred ecosystem tools |
| `thai` | Output in Thai |

**Always include:**
- Installation snippets where applicable
- Maintenance status for each tool: [Official | Community-Maintained | Experimental | Archived]
- GitHub stars as credibility signal
