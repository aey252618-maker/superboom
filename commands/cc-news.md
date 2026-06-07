---
description: ดึงข่าว Claude Code ล่าสุดวันนี้ — releases, announcements, community highlights. Invoke as /cc-news for the daily Claude Code intelligence brief.
---

Use the `claudecode-scout` agent to gather Claude Code news from the last 24 hours.

Then invoke the `cc-news-daily` skill to format and present the results as a structured daily brief.

Arguments: $ARGUMENTS

**Behavior by argument:**

| Argument | Output |
|----------|--------|
| *(none)* | Full daily brief in English, all categories |
| `thai` | Full daily brief in Thai |
| `bilingual` | Thai + English side by side |
| `releases` | Only version releases and changelogs |
| `community` | Only community discussions and buzz |
| `[keyword]` | Filter to that topic (e.g., `/cc-news hooks`, `/cc-news mcp`, `/cc-news agents`) |

**Rules:**
- If no news found in last 24h, automatically expand to 48h and note the expanded window
- Always end with a one-line "Today's signal" summary
- Never fabricate stories — if truly nothing happened, say so
