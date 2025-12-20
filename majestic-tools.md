# majestic-tools

Claude Code customization tools. Includes 6 agents, 15 commands, and 5 skills.

## Installation

```bash
claude /plugin install majestic-tools
```

## Quick Reference

| I want to... | Use this |
|--------------|----------|
| Find the right tool for my task | `/majestic-guide "what I want to do"` |
| See all available commands | `/majestic:commands-hud` |
| Get external LLM perspectives | `/external-llm:brainstorm "question"` |
| Get external code review | `/external-llm:review` |
| Create a new agent | `/majestic-tools:meta:new-agent` |
| Create a new command | `/majestic-tools:meta:new-command` |
| Create a new hook | `/majestic-tools:meta:new-hook` |
| Track token usage | `/majestic-tools:insight:ccusage` |
| Brainstorm ideas | `skill brainstorming` |
| Deep multi-option analysis | `/majestic-tools:workflows:ultra-options` |

> **Note:** Expert panel discussions have moved to [[majestic-experts]].

## Agents

| Agent | Description |
|-------|-------------|
| `reasoning-verifier` | Verify LLM reasoning using RCoT - detect hallucinations |
| `codex-consult` | Get GPT-5.1 perspectives on architecture/design |
| `gemini-consult` | Get Gemini 3 perspectives on architecture/design |
| `codex-reviewer` | Code review from OpenAI Codex |
| `gemini-reviewer` | Code review from Google Gemini |
| `multi-llm-coordinator` | Orchestrate parallel queries to multiple LLMs |

## Commands

### Standalone
| Command | Description |
|---------|-------------|
| `/majestic-guide` | Guide to the right skill, command, or agent |

### external-llm
| Command | Description |
|---------|-------------|
| `external-llm:brainstorm` | Get external LLM perspectives on architecture/design |
| `external-llm:review` | Get code review from external LLMs (Codex, Gemini) |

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

## External LLM Integration

Get alternative AI perspectives from OpenAI Codex and Google Gemini CLIs.

### Prerequisites

Install at least one external LLM CLI:

```bash
# OpenAI Codex
npm install -g @openai/codex
codex login

# Google Gemini
# See: https://github.com/google-gemini/gemini-cli
```

### Available Models

#### Codex (OpenAI)
| Model | Use Case | Cost |
|-------|----------|------|
| `gpt-5.1-codex-mini` | Fast, cost-effective | Low |
| `gpt-5.1-codex` | Balanced (default for brainstorm) | Medium |
| `gpt-5.1-codex-max` | Maximum intelligence (default for review) | High |

#### Gemini (Google)
| Model | Use Case | Cost |
|-------|----------|------|
| `gemini-2.5-flash` | Fast, cost-effective | Low |
| `gemini-2.5-pro` | Balanced | Medium |
| `gemini-3.0-pro-preview` | Latest Gemini 3 (default) | Medium |

### Brainstorming with External LLMs

Get alternative perspectives on architecture and design decisions:

```bash
# Use all available LLMs (default models)
/external-llm:brainstorm Should we use Redis or PostgreSQL for caching?

# Use specific LLM
/external-llm:brainstorm --llm codex What's the best API structure?

# Use Codex with max model (auto-infers --llm codex)
/external-llm:brainstorm --codex-model gpt-5.1-codex-max Critical architecture decision

# Both LLMs with custom models each
/external-llm:brainstorm --codex-model gpt-5.1-codex-max --gemini-model gemini-2.5-pro Compare approaches
```

**Output includes:**
- Consensus points (where all LLMs agree)
- Divergent recommendations (needs human judgment)
- Unique insights from each model

### Code Review with External LLMs

Get code review feedback from external perspectives:

```bash
# Review uncommitted changes (default)
/external-llm:review

# Review staged changes only
/external-llm:review --staged

# Review current branch vs main
/external-llm:review --branch

# Use specific LLM
/external-llm:review --llm gemini

# Use all LLMs with max model
/external-llm:review --llm all --model gpt-5.1-codex-max
```

**Output includes:**
- Consensus issues (found by multiple models - high priority)
- Model-specific findings (potential blind spots)
- Combined verdict with issue counts

### Multi-LLM Synthesis

When using `--llm all`, responses are synthesized to show:

| Category | Meaning |
|----------|---------|
| **Consensus** | All LLMs agree - high confidence |
| **Divergence** | LLMs disagree - needs human judgment |
| **Unique Insights** | Only one LLM raised - worth considering |

### When to Use External LLMs

✅ **Good use cases:**
- High-stakes architecture decisions
- Validating Claude's recommendations
- Getting diverse perspectives on complex problems
- Code review before critical merges

❌ **Skip for:**
- Simple, straightforward tasks
- Speed-critical operations
- Cost-sensitive situations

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

# Get external LLM perspectives
/external-llm:brainstorm "Monorepo vs polyrepo for microservices?"
/external-llm:review --branch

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
