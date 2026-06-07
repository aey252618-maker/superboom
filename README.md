# Superboom — Claude Code Intelligence Plugin

> Your always-on scout for Claude Code news, releases, community pulse, and ecosystem.
> ติดตาม Claude Code แบบครบวงจร — ข่าว, releases, community, ecosystem

---

## What is Superboom?

Superboom is a Claude Code plugin that gives you five specialized intelligence flows, all focused exclusively on **Claude Code** the developer tool — not AI news generally. Whether you're a developer who uses Claude Code daily or a team that wants to stay ahead of updates, superboom surfaces the signal you care about.

Built with bilingual Thai/English support throughout.

---

## Quick Start

### Install via Claude Code (when marketplace is available)
```bash
claude plugin install github:aey252618/superboom
```

### Manual Install (works now)
```bash
# macOS / Linux
git clone https://github.com/aey252618/superboom ~/.claude/plugins/superboom

# Windows (PowerShell)
git clone https://github.com/aey252618/superboom "$env:USERPROFILE\.claude\plugins\superboom"
```

Then restart Claude Code or reload your project.

---

## Skills & Commands

| Command | Skill | What it does |
|---------|-------|--------------|
| `/cc-news` | cc-news-daily | ข่าว Claude Code 24h ล่าสุด |
| `/cc-release` | cc-release-tracker | Version releases + changelogs + upgrade guide |
| `/cc-feature [feature]` | cc-feature-spotlight | Deep-dive into any Claude Code feature |
| `/cc-community` | cc-community-pulse | Community discussions + sentiment |
| `/cc-ecosystem` | cc-ecosystem-watch | Plugins, MCP servers, integrations |

---

## Usage Examples

### Get today's Claude Code news in Thai
```
/cc-news thai
```

### Check latest release for breaking changes
```
/cc-release breaking
```

### Learn how Claude Code hooks work (deep dive)
```
/cc-feature hooks deep
```

### See what bugs the community is reporting
```
/cc-community bugs
```

### Find MCP servers compatible with Claude Code
```
/cc-ecosystem mcp
```

### Compare two versions
```
/cc-release v1.2 vs v1.3
```

### Get a bilingual community pulse
```
/cc-community thai
```

---

## All Argument Modifiers

### `/cc-news`
| Argument | Effect |
|----------|--------|
| *(none)* | Full daily brief (English) |
| `thai` | Full brief in Thai |
| `bilingual` | Thai + English |
| `releases` | Only version releases |
| `community` | Only community discussions |
| `[keyword]` | Filter to topic (e.g., `hooks`, `mcp`) |

### `/cc-release`
| Argument | Effect |
|----------|--------|
| *(none)* | Latest + recent history |
| `latest` | Most recent version full changelog |
| `vX.X` | Specific version changelog |
| `vX.X vs vY.Y` | Version comparison |
| `breaking` | All breaking changes |
| `upgrade` | Step-by-step upgrade guide |
| `history` | All versions timeline |

### `/cc-feature`
| Argument | Effect |
|----------|--------|
| `agents` | Sub-agent system |
| `hooks` | Hook events system |
| `mcp` | MCP server setup |
| `skills` | Skills system |
| `commands` | Slash commands format |
| `permissions` | Allow/deny model |
| `settings` | settings.json reference |
| `deep` | Full technical deep-dive |
| `quick` | Condensed overview |
| `thai` | Output in Thai |

### `/cc-community`
| Argument | Effect |
|----------|--------|
| *(none)* | Full pulse (all platforms) |
| `github` | GitHub only |
| `reddit` | Reddit only |
| `bugs` | Reported bugs only |
| `requests` | Feature requests |
| `showcase` | Community projects |

### `/cc-ecosystem`
| Argument | Effect |
|----------|--------|
| *(none)* | Full overview |
| `mcp` | MCP servers only |
| `plugins` | Plugin packages only |
| `ide` | IDE integrations only |
| `new` | Last 7 days additions |
| `top` | Most popular tools |

---

## Architecture

All five skills follow the same data flow:

```
User command (/cc-*)
       ↓
  claudecode-scout (data gathering agent)
       ↓ raw facts from WebSearch
  cc-* skill (analysis + formatting)
       ↓
  Structured output to user
```

The `claudecode-scout` agent is a shared intelligence-gathering layer — it focuses only on retrieval and leaves analysis to the individual skills. This means the scout can be invoked directly if you need raw data without the formatted output.

---

## Bilingual Support

All skills support Thai output via the `thai` argument modifier. Technical terms (hook, MCP, YAML, file paths, command names) always remain in English for precision. Explanatory text is fully translated.

---

## Permissions Required

Superboom requires `WebSearch` permission to fetch news and data from the web. This is automatically requested when you install the plugin.

---

## Contributing

Found a bug or want to improve a skill? Open an issue or PR at:
[github.com/aey252618/superboom](https://github.com/aey252618/superboom)

---

## License

MIT — © 2026 aey252618
