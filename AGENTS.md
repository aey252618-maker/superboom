# Agent Integration Guide — Superboom

Superboom works with Claude Code via the `Skill` tool. This document describes how agents and the underlying `claudecode-scout` agent interact with the five skill flows.

## Skill Invocation

Skills are invoked by name via the `Skill` tool:

```
Skill({ skill: "cc-news-daily", args: "thai" })
Skill({ skill: "cc-release-tracker", args: "breaking" })
Skill({ skill: "cc-feature-spotlight", args: "hooks deep" })
Skill({ skill: "cc-community-pulse", args: "bugs" })
Skill({ skill: "cc-ecosystem-watch", args: "mcp" })
```

Skills also auto-trigger when the user's request matches the `description` field in the SKILL.md frontmatter. All descriptions start with "Use when..." to make auto-triggering reliable.

## The claudecode-scout Agent

All five skills delegate data gathering to the `claudecode-scout` agent. It is a **retrieval-only** agent — it searches, fetches, and returns raw facts. It never analyzes or formats output for users.

### When claudecode-scout is invoked
- Automatically by any cc-* skill as Step 1
- Directly invokable if you need raw data without formatted output

### Search protocols it supports

| Protocol | Used by |
|----------|---------|
| Community Scan (24h) | cc-news-daily, cc-community-pulse |
| Latest Version Check | cc-release-tracker |
| Ecosystem Discovery | cc-ecosystem-watch |
| Feature Research | cc-feature-spotlight |

### Data return format
```
### Scout Report: [topic]
Date searched: [date]
Sources checked: [list]
Findings: [bullet list with source attribution]
Data freshness: [newest] to [oldest]
Gaps: [inaccessible or empty sources]
```

## Skill Flow Architecture

```
User request
    ↓
cc-* skill (analysis + formatting layer)
    ↓ invokes
claudecode-scout (data-gathering layer)
    ↓ uses
WebSearch → GitHub, Anthropic docs, Reddit, HN, X, npm, MCP directory
    ↓ returns structured Scout Report
cc-* skill formats and returns to user
```

## Multi-agent Patterns

### Parallel daily sweep
All five skills can be invoked in a single turn for a comprehensive daily report:
```
Invoke cc-news-daily + cc-release-tracker in parallel
→ combine into a morning briefing
```

### Conditional escalation
```
cc-community-pulse bugs
→ if critical bugs found → invoke cc-release-tracker breaking
→ surface both together
```

## Platform Support

Superboom targets Claude Code as the primary runtime. The `claudecode-scout` agent requires WebSearch permission, which must be in the allow list:

```json
{
  "permissions": {
    "allow": ["WebSearch"]
  }
}
```
