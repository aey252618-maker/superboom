---
name: cc-release-tracker
description: Use when the user asks about Claude Code versions, wants to know what changed in a release, needs to check for breaking changes before upgrading, asks how to upgrade Claude Code, wants the latest version number, or asks to compare two Claude Code versions.
---

## Overview

Track Claude Code releases end-to-end: version numbers, changelogs, breaking changes, migration paths, and upgrade commands. Provide actionable upgrade guidance with exact steps.

## When to Use

- User asks: "What's the latest Claude Code version?", "Any breaking changes in the new release?", "/cc-release"
- User needs to upgrade and wants to know what to expect
- User asks about a specific version: "What changed in v1.3?"
- User wants to compare two versions side-by-side
- Team is evaluating whether to upgrade from current version

## Core Pattern

1. Invoke `claudecode-scout` with Latest Version Check protocol
2. Cross-reference npm + GitHub Releases for authoritative version data
3. Extract: what's new / what changed / breaking changes / migration path
4. Always include the upgrade command and current latest version

## Quick Reference

| Argument | Behavior |
|----------|----------|
| *(none)* | Latest release + recent history (last 5 versions) |
| `latest` | Most recent version with full changelog |
| `vX.X` | Changelog for that specific version |
| `vX.X vs vY.Y` | Side-by-side version comparison |
| `breaking` | All breaking changes across recent releases |
| `upgrade` | Step-by-step upgrade guide to latest |
| `history` | All versions in a timeline table |
| `thai` | Output in Thai (technical terms stay English) |

## Implementation

### Step 1: Gather version data
```
claudecode-scout → Latest Version Check protocol
Sources: npmjs.com/package/@anthropic-ai/claude-code + github.com/anthropics/claude-code/releases
```

### Step 2: Release output format
```
### Claude Code v[VERSION] — [date]
Type: [Major|Minor|Patch] | Upgrade urgency: [Critical|Recommended|Optional]

What's New: [bullet list]
What Changed: [behavioral/API/config changes]
Breaking Changes: [action required + migration steps]
Bug Fixes: [key fixes]

How to Upgrade:
  npm update -g @anthropic-ai/claude-code
  claude --version
```

### Step 3: Breaking change alert
When breaking changes exist:
```
⚠️ BREAKING CHANGE
Version: [X.X] | Affects: [all users|hook users|MCP users]
Change: [what broke]
Action: [exact migration steps]
```

### Version comparison format (`vX.X vs vY.Y`)
```
| Dimension      | vX.X | vY.Y |
|----------------|------|------|
| Agent behavior | ...  | ...  |
| MCP support    | ...  | ...  |
| Hook system    | ...  | ...  |
```

## Common Mistakes
- Reporting community-inferred changes as official release notes without flagging
- Forgetting to include the upgrade command in every output
- Conflating Claude Code version with Claude model version
