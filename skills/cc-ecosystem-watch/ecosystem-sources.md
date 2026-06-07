# CC Ecosystem Watch — Reference

## Ecosystem Discovery URLs
- GitHub Topic (claude-code): https://github.com/topics/claude-code
- GitHub Topic (plugin): https://github.com/topics/claude-code-plugin
- MCP Servers list: https://modelcontextprotocol.io/servers
- npm search (claude-code): https://www.npmjs.com/search?q=claude-code
- VS Code Marketplace: https://marketplace.visualstudio.com/search?term=claude+code

## MCP Server Categories
- **Filesystem** — file read/write/search (official: @modelcontextprotocol/server-filesystem)
- **Database** — PostgreSQL, SQLite, MongoDB connectors
- **Web** — browser automation, web fetch (official: @modelcontextprotocol/server-puppeteer)
- **APIs** — GitHub, Slack, Gmail, Calendar (official Anthropic MCP servers)
- **Search** — web search, Brave, Tavily

## Plugin Installation Paths
- Windows: `%USERPROFILE%\.claude\plugins\<plugin-name>\`
- macOS/Linux: `~/.claude/plugins/<plugin-name>/`
- Project-level: `.claude/plugins/<plugin-name>/`

## Ecosystem Health Signals
| Stars | Status |
|-------|--------|
| > 500 | Established, widely used |
| 100–500 | Growing, stable |
| 20–100 | Experimental, active |
| < 20 | Early stage |
| Last commit > 6 months | Potentially unmaintained |

## Official Anthropic MCP Servers
- @anthropic-ai/mcp-server-filesystem
- @anthropic-ai/mcp-server-brave-search
- @anthropic-ai/mcp-server-puppeteer
- @anthropic-ai/mcp-server-github
- @anthropic-ai/mcp-server-slack
