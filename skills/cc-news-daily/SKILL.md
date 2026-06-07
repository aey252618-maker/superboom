---
name: cc-news-daily
description: Use when the user wants today's Claude Code news, asks what happened with Claude Code recently, wants a daily brief specifically about Claude Code the developer tool, mentions /cc-news, or asks about recent Anthropic announcements related to the coding CLI (not Claude models generally).
---

## Overview

Surface the most relevant Claude Code news from the last 24 hours — releases, Anthropic blog posts, community highlights, and third-party coverage. Output a structured daily brief.

## When to Use

- User asks: "Any Claude Code news today?", "What's new in Claude Code?", "/cc-news"
- User wants a daily briefing about Claude Code
- User asks about recent Anthropic announcements related to their coding workflow
- Do NOT invoke for general AI news or Claude model releases — those are not Claude Code

## Core Pattern

1. Gather raw data via `claudecode-scout` (Community Scan 24h protocol)
2. Filter strictly: only Claude Code the tool, not Claude AI models
3. Format as structured daily brief with headline + top stories + quick hits
4. If nothing in 24h → expand to 48h, note the expanded window

## Quick Reference

| Argument | Behavior |
|----------|----------|
| *(none)* | Full brief in English |
| `thai` | Full brief in Thai |
| `bilingual` | Thai + English side by side |
| `releases` | Only version release news |
| `community` | Only community discussions |
| `[keyword]` | Filter to topic (e.g., `hooks`, `mcp`, `agents`) |

## Implementation

### Step 1: Data gathering
Invoke `claudecode-scout` with Community Scan (24h) protocol and today's date.

### Step 2: Strict filtering
Accept only: Claude Code CLI updates, Claude Code IDE extension, hooks/MCP/skills/agents feature news.
Reject: Claude model releases, general Anthropic news, AI industry news.

### Step 3: Output format

```
## Claude Code Daily Brief — [date]

### Headline
[Single most important story, 1-2 sentences]

### Top Stories (last 24h)
#### [TITLE]
- Source: [publication] | Date: [date] | Category: [Release|Feature|Tutorial|Community]
- Impact: [High|Medium|Low]
- Summary: [2-3 sentences]
- Why it matters: [1 sentence]

### Quick Hits
- [3-5 minor items]

### Community Buzz
[1-2 notable threads or tips]

*Searched: [timestamp] | Sources: [list]*
```

For `thai` output, translate all narrative text. Keep file paths, commands, and technical terms in English.

## Common Mistakes
- Reporting "Claude 4 released" as Claude Code news — these are different products
- Fabricating URLs or publication dates when sources are thin
- Skipping the data freshness note when expanding beyond 24h
