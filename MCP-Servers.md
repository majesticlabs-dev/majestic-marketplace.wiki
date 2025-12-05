# MCP Servers

Optional MCP (Model Context Protocol) servers that enhance plugin functionality.

## Sequential Thinking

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

**Location:** `~/.claude/settings.json`

## Perplexity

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

## Linear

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

## Beads

**Used by:** `task-fetcher`, `task-status-updater`, `build-task`

Local issue tracking with dependency management.

```json
{
  "mcpServers": {
    "beads": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-beads"]
    }
  }
}
```

**Installation:**
```bash
curl -fsSL https://raw.githubusercontent.com/steveyegge/beads/main/install.sh | bash
```

## Browser MCP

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

## Applying Changes

After editing `~/.claude/settings.json`, restart Claude Code to load the MCP servers.

[[Home]] | [[Getting-Started]] | [[Environment-Variables]]
