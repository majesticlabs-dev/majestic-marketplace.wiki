# majestic-tools

Claude Code customization tools. Includes 1 agent, 13 commands, and 5 skills.

## Installation

```bash
claude /plugin install majestic-tools
```

## Quick Reference

| I want to... | Use this |
|--------------|----------|
| Find the right tool for my task | `/majestic-guide "what I want to do"` |
| See all available commands | `/majestic:commands-hud` |
| Create a new agent | `/majestic-tools:meta:new-agent` |
| Create a new command | `/majestic-tools:meta:new-command` |
| Create a new hook | `/majestic-tools:meta:new-hook` |
| Track token usage | `/majestic-tools:insight:ccusage` |
| Brainstorm ideas | `skill brainstorming` |
| Deep multi-option analysis | `/majestic-tools:workflows:ultra-options` |

> **Note:** Expert panel discussions have moved to [[majestic-experts]].
> **Note:** External LLM integration has moved to [[majestic-llm]].

## Agents

| Agent | Description |
|-------|-------------|
| `reasoning-verifier` | Verify LLM reasoning using RCoT - detect hallucinations |

## Commands

### Standalone
| Command | Description |
|---------|-------------|
| `/majestic-guide` | Guide to the right skill, command, or agent |

### insight
| Command | Description |
|---------|-------------|
| `insight:ccusage` | Analyze Claude Code token usage and costs |
| `insight:reflect` | Suggest improvements to AGENTS.md |
| `insight:spotlight` | Activate aggressive intellectual challenge mode |

### meta
| Command | Description |
|---------|-------------|
| `meta:commands-hud` | Display all commands in a formatted HUD |
| `meta:list-tools` | List all available tools |
| `meta:new-agent` | Generate agents with guidance on what makes agents valuable |
| `meta:new-command` | Generate Claude Code commands |
| `meta:new-hook` | Create and configure hooks |
| `meta:new-prompt` | Build prompts following Anthropic best practices |

### workflows
| Command | Description |
|---------|-------------|
| `workflows:ultra-options` | Deep analysis with multiple solution options |
| `workflows:ultrathink-task` | Plan with multiple agents |

## Skills

| Skill | Description |
|-------|-------------|
| `brainstorming` | Refine rough ideas through collaborative questioning |
| `new-skill` | Create Claude Code skills with guidance on what makes skills valuable |
| `set-title` | Set terminal window title |
| `skill-first` | Check for relevant skills before starting tasks |

## Hooks

### check-file-size
Warns when code files exceed a configurable line limit after Write/Edit operations.

| Setting | Environment Variable | Default |
|---------|---------------------|---------|
| Line limit | `CODE_FILE_SIZE_LIMIT` | 200 |
| Extensions | `CODE_FILE_SIZE_EXTENSIONS` | ts\|js\|py\|go\|rs\|... |

### confetti
Triggers Raycast confetti celebration when Claude completes a task.

**Requires:** macOS + [Raycast](https://raycast.com)

---

## Configuration

### Sequential Thinking MCP Server

The `workflows:ultrathink-task` and `workflows:ultra-options` commands require the Sequential Thinking MCP server.

Add to `~/.claude/settings.json`:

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

## Usage Examples

```bash
# Find the right tool
/majestic-guide "write tests for my Rails model"
/majestic-guide "optimize database queries"

# Create a new agent
/majestic-tools:meta:new-agent "Create an agent for database migrations"

# Create custom hooks
/majestic-tools:meta:new-hook "Add a hook that notifies Slack on PR creation"

# Track token usage
/majestic-tools:insight:ccusage

# Deep analysis with multiple options
/majestic-tools:workflows:ultra-options "How should we implement caching?"

# Brainstorm before implementing
skill majestic-tools:brainstorming
```

[[Home]] | [[Getting-Started]]
