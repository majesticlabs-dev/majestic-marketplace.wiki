# MCP Servers

Optional MCP (Model Context Protocol) servers and integrations that enhance plugin functionality.

## osgrep

**Used by:** All codebase exploration and search tasks

Semantic code search with natural language queries - find code by intent, not just keywords. Saves ~20% tokens and provides 30% speedup.

**Installation:**
```bash
npm install -g osgrep
osgrep setup              # Downloads embedding models (~150MB)
osgrep install-claude-code # Integrates with Claude Code
```

The plugin automatically starts/stops the background server via hooks. Index your repo for best results:
```bash
osgrep index
```

**Repository:** [Ryandonofrio3/osgrep](https://github.com/Ryandonofrio3/osgrep)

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
