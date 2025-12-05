# MCP Servers & Recommended Plugins

Optional integrations that enhance plugin functionality.

## Recommended Plugins

Third-party Claude Code plugins that complement the Majestic suite.

### osgrep

Semantic code search with natural language queries - find code by intent, not just keywords. Saves ~20% tokens and provides 30% speedup.

**Installation:**
```bash
npm install -g osgrep
osgrep setup               # Downloads embedding models (~150MB)
osgrep install-claude-code # Adds marketplace + installs plugin
```

Index your repo for best results:
```bash
osgrep index
```

**Repository:** [Ryandonofrio3/osgrep](https://github.com/Ryandonofrio3/osgrep)

### Beads

Dependency-aware issue tracking - issues chained like beads with blocking relationships.

**Installation:**
```bash
# macOS
brew tap steveyegge/beads && brew install bd

# Then in Claude Code:
/plugin marketplace add steveyegge/beads
/plugin install beads
```

**Repository:** [steveyegge/beads](https://github.com/steveyegge/beads)

---

## MCP Servers

Add to `~/.claude/settings.json` and restart Claude Code.

### Sequential Thinking

**Required for:** `ultra-options`, `ultrathink-task`, `new-agent` commands

Deep analysis and multi-step reasoning capabilities.

```json
{
  "mcpServers": {
    "sequential-thinking": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-sequential-thinking"]
    }
  }
}
```

### Perplexity

**Used by:** `best-practices-researcher`, `question` command

Real-time web search for research tasks.

```json
{
  "mcpServers": {
    "perplexity-ask": {
      "command": "npx",
      "args": ["-y", "mcp-perplexity-ask"],
      "env": {
        "PERPLEXITY_API_KEY": "your-api-key"
      }
    }
  }
}
```

### Linear

**Used by:** `backlog-manager` skill (Linear backend)

Task management integration.

```json
{
  "mcpServers": {
    "linear": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.linear.app/mcp"]
    }
  }
}
```

### Browser MCP

**Used by:** `frontend-design` skill, `visual-validator` agent

Browser automation for UI testing and screenshots.

```json
{
  "mcpServers": {
    "browsermcp": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-browsermcp"]
    }
  }
}
```

### Playwright

**Used by:** Browser automation, web testing, screenshot capture

Microsoft's official Playwright MCP server for full browser control.

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"]
    }
  }
}
```

**Or via CLI:**
```bash
claude mcp add playwright npx @playwright/mcp@latest
```

**Repository:** [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)

## Applying Changes

After editing `~/.claude/settings.json`, restart Claude Code to load the MCP servers.

[[Home]] | [[Getting-Started]] | [[Environment-Variables]]
