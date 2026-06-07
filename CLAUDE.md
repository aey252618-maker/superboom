# Contributing to Superboom

This document is for contributors — human or AI — submitting changes to the superboom plugin.

## Before You Submit

1. **Read this document completely.** PRs that skip steps here will be closed without review.
2. **Check for existing issues or PRs** (both open and closed) that address the same thing.
3. **Verify the problem is real.** Do not submit speculative improvements.

## What Belongs in Superboom

Superboom covers exactly five intelligence domains for Claude Code:
- **cc-news-daily** — daily news from last 24h
- **cc-release-tracker** — version releases and changelogs
- **cc-feature-spotlight** — feature deep-dives
- **cc-community-pulse** — community sentiment and discussions
- **cc-ecosystem-watch** — plugins, MCP servers, integrations

If your change adds a sixth domain or diverges from these five, open a discussion first.

## Skill File Standards

All `SKILL.md` files must follow these rules:

### Description field
Must start with `Use when`. This is not optional — it is what makes auto-triggering work correctly.

```yaml
# CORRECT
description: Use when the user asks about Claude Code news today...

# WRONG
description: ค้นหาข่าว Claude Code ล่าสุด...
description: A skill that finds Claude Code news...
```

### Token budget
- `SKILL.md` body: under 400 lines
- Frequently-triggered skills: under 200 lines preferred
- Move deep reference material to supporting files (e.g., `sources.md`, `platforms.md`)

### Required sections
Every SKILL.md must have:
- `## Overview` — one paragraph
- `## When to Use` — explicit triggers and anti-triggers
- `## Core Pattern` — 3-5 step flow
- `## Quick Reference` — arguments table
- `## Implementation` — exact steps with format templates
- `## Common Mistakes` — at least 2 items

## Supporting Files

Name supporting files descriptively, not generically:
- `sources.md` — for data sources and search operators
- `platforms.md` — for platform-specific details
- `feature-areas.md` — for feature taxonomy
- `ecosystem-sources.md` — for ecosystem discovery resources

Do NOT name files `REFERENCE.md`, `NOTES.md`, or `TODO.md`.

## No Commands Directory

Superboom does not use a `commands/` directory. Skills are the invocation mechanism. If you need a new user-facing entry point, update the relevant `SKILL.md` description and add to the Quick Reference table.

## Testing Your Skill

Before submitting a skill change:
1. Install the plugin in a test Claude Code project
2. Trigger the skill via natural language (e.g., "what's new in Claude Code today?")
3. Confirm auto-trigger works without explicitly naming the skill
4. Confirm Thai output works with the `thai` argument
5. Confirm `claudecode-scout` agent is invoked correctly

## PR Checklist

- [ ] Skill description starts with "Use when"
- [ ] SKILL.md body under 400 lines
- [ ] All required sections present
- [ ] Supporting files use descriptive names
- [ ] No `commands/` changes
- [ ] Thai output verified
- [ ] plugin.json version bumped if adding a new skill

## Disclosure

If you are an AI assistant submitting this PR:
- Disclose your model and Claude Code version
- Include a brief note on which skills were auto-triggered during development
