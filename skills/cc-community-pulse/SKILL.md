---
name: cc-community-pulse
description: Use when the user wants to know what the Claude Code community is talking about, asks what bugs people are reporting, wants to find popular feature requests, asks about community sentiment around Claude Code, or wants to know what developers are building with Claude Code right now.
---

## Overview

Monitor Claude Code community activity across GitHub, Reddit, Hacker News, and X/Twitter. Surface trending bugs, feature requests, sentiment, and community showcases in a structured pulse report.

## When to Use

- User asks: "What's the community saying about Claude Code?", "Any known bugs?", "/cc-community"
- User wants to find feature requests gaining traction before submitting their own
- User wants to know how developers are using Claude Code in the wild
- User asks about community sentiment or mood around Claude Code

## Core Pattern

1. Invoke `claudecode-scout` with Community Scan (24h) protocol
2. Extend to 7 days if daily scan yields fewer than 5 results
3. Classify items: bug / feature request / showcase / question / praise / frustration
4. End every report with a one-line "Community Temperature" summary

## Quick Reference

| Argument | Behavior |
|----------|----------|
| *(none)* | Full pulse (all platforms) |
| `github` | GitHub issues and discussions only |
| `reddit` | Reddit only |
| `x` / `twitter` | X/Twitter only |
| `hn` | Hacker News only |
| `bugs` | Reported bugs only |
| `requests` | Feature requests gaining traction |
| `showcase` | Community projects and workflows |
| `sentiment` | Sentiment analysis summary only |
| `thai` | Full report in Thai |

## Implementation

### Step 1: Gather data
```
claudecode-scout → Community Scan (24h or 7d) protocol
GitHub: repo:anthropics/claude-code issues/discussions
Reddit: r/ClaudeAI + r/AnthropicAI search "Claude Code"
HN: hn.algolia.com/?q=claude+code
X: "Claude Code" public search
```

### Step 2: Output format
```
## Claude Code Community Pulse — [date]

### Sentiment Overview
[2-sentence characterization of overall mood]

### Top GitHub Activity
| #Issue | Type | Engagement | Summary |
|--------|------|-----------|---------|

### Hot Discussions (Reddit/HN/X)
#### [Title] — [Platform]
- Engagement: [count] | Sentiment: [Positive|Negative|Mixed]
- Key insight: [1-2 sentences]

### Trending Complaints  [top 3]
### Trending Praise      [top 3]
### Feature Requests Gaining Traction [top 3]
### Community Showcases [notable projects shared]

---
Community Temperature: [Positive|Mixed|Negative]
Activity level: [High|Normal|Low]
```

For `thai`: translate all narrative sections; keep GitHub issue numbers, command names, and URLs in English.

## Common Mistakes
- Fabricating GitHub issue numbers — always use real `#XXXX` or omit
- Amplifying bad-faith complaints without broader context
- Confusing "Claude Code bug" with "Claude API bug" — these are different systems
- Forgetting to note data freshness when the scan was extended beyond 24h
