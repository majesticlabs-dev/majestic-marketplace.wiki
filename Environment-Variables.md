# Environment Variables

Environment variables that configure plugin behavior.

## majestic-tools

### CODE_FILE_SIZE_LIMIT

Maximum lines before the `check-file-size` hook warns.

```bash
export CODE_FILE_SIZE_LIMIT=200  # default
export CODE_FILE_SIZE_LIMIT=300  # increase limit
```

### CODE_FILE_SIZE_EXTENSIONS

File extensions to check (pipe-separated).

```bash
# Default
export CODE_FILE_SIZE_EXTENSIONS="ts|js|py|go|rs|java|cpp|c|cs|php|rb|swift|kt|scala|clj|hs|elm|dart|vue|svelte|jsx|tsx"

# Add more
export CODE_FILE_SIZE_EXTENSIONS="ts|js|py|rb|ex|exs"
```

### CLAUDE_TITLE_PREFIX

Prefix for terminal window titles set by `set-title` skill.

```bash
export CLAUDE_TITLE_PREFIX="🤖"  # Shows: 🤖 Working on feature X
```

## majestic-engineer

### AGENTS_CONFIG

Override the default `.agents.yml` config filename.

```bash
export AGENTS_CONFIG=".my-config.yml"
```

All commands and scripts respect this override:
```bash
TECH=$(grep "tech_stack:" "${AGENTS_CONFIG:-.agents.yml}" 2>/dev/null | awk '{print $2}')
```

## MCP Server Variables

### PERPLEXITY_API_KEY

Required for Perplexity MCP server.

```bash
export PERPLEXITY_API_KEY="pplx-..."
```

Or in MCP config:
```json
{
  "mcpServers": {
    "perplexity-ask": {
      "env": {
        "PERPLEXITY_API_KEY": "pplx-..."
      }
    }
  }
}
```

## Setting Variables

### Per-session
```bash
export CODE_FILE_SIZE_LIMIT=300
```

### Permanently (add to shell config)
```bash
# ~/.zshrc or ~/.bashrc
export CODE_FILE_SIZE_LIMIT=300
export CLAUDE_TITLE_PREFIX="🚀"
```

### Per-project (direnv)
```bash
# .envrc
export AGENTS_CONFIG=".custom-agents.yml"
```

[[Home]] | [[MCP-Servers]] | [[Global-CLAUDE-MD]]
