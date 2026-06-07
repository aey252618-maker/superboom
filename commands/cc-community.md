---
description: ตรวจสอบ Claude Code community discussions — GitHub issues, Reddit, Hacker News, X/Twitter. Invoke as /cc-community to see what the Claude Code developer community is talking about right now.
---

Use the `claudecode-scout` agent to scan community platforms for Claude Code activity.

Then invoke the `cc-community-pulse` skill to analyze and present findings.

Arguments: $ARGUMENTS

**Behavior by argument:**

| Argument | Output |
|----------|--------|
| *(none)* | Full community pulse report (all platforms) |
| `github` | GitHub issues and discussions only |
| `reddit` | Reddit activity only |
| `twitter` / `x` | X/Twitter mentions only |
| `hn` | Hacker News only |
| `bugs` | Reported bugs and issues only |
| `requests` | Feature requests gaining traction |
| `showcase` | Community projects and workflows people are sharing |
| `sentiment` | Sentiment analysis summary only |
| `thai` | Full report in Thai |

**Always end with** a one-line "Community Temperature" statement summarizing the overall mood.
