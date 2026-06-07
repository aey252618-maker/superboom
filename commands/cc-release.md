---
description: ติดตาม Claude Code version releases, changelogs, breaking changes, upgrade paths. Invoke as /cc-release to check what version is latest and what changed.
---

Use the `claudecode-scout` agent to fetch Claude Code release and version data from GitHub and npm.

Then invoke the `cc-release-tracker` skill to present version information.

Arguments: $ARGUMENTS

**Behavior by argument:**

| Argument | Output |
|----------|--------|
| *(none)* | Latest release + recent history (last 5 versions) |
| `latest` | Most recent version with full changelog |
| `vX.X` or `vX.X.X` | Changelog for that specific version |
| `vX.X vs vY.Y` | Side-by-side version comparison |
| `breaking` | All breaking changes across recent releases |
| `upgrade` | Step-by-step upgrade guide to latest |
| `history` | All versions in a timeline table |
| `thai` | Output in Thai (technical terms stay English) |

**Always include:**
1. Current latest stable version number
2. Install/upgrade command
3. Whether any breaking changes require immediate action
