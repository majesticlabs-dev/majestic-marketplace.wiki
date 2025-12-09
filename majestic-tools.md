# majestic-tools

Claude Code customization tools. Includes 8 agents, 15 commands, 5 skills, and 2 hooks.

## Installation

```bash
claude /plugin install majestic-tools
```

## Quick Reference

| I want to... | Use this |
|--------------|----------|
| Find the right tool for my task | `/majestic-guide "what I want to do"` |
| Get expert perspectives on difficult questions | `/expert-panel "topic"` |
| Get external LLM perspectives | `/external-llm:brainstorm "question"` |
| Get external code review | `/external-llm:review` |
| Create a new agent | `/majestic-tools:meta:new-agent` |
| Create a new command | `/majestic-tools:meta:new-command` |
| Create a new hook | `/majestic-tools:meta:new-hook` |
| Track token usage | `/majestic-tools:insight:ccusage` |
| Brainstorm ideas | `skill brainstorming` |
| Deep multi-option analysis | `/majestic-tools:workflows:ultra-options` |

## Agents

| Agent | Description |
|-------|-------------|
| `reasoning-verifier` | Verify LLM reasoning using RCoT - detect hallucinations |
| `expert-perspective` | Simulate an expert's perspective with authentic voice |
| `expert-panel-discussion` | Orchestrate multi-round expert panel discussions |
| `codex-brainstorm` | Get GPT-5.1 perspectives on architecture/design |
| `gemini-brainstorm` | Get Gemini 3 perspectives on architecture/design |
| `codex-reviewer` | Code review from OpenAI Codex |
| `gemini-reviewer` | Code review from Google Gemini |
| `multi-llm-coordinator` | Orchestrate parallel queries to multiple LLMs |

## Commands

### Standalone
| Command | Description |
|---------|-------------|
| `/majestic-guide` | Guide to the right skill, command, or agent |
| `/expert-panel` | Lead a panel of experts to explore difficult questions |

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
| `meta:list-tools` | List all available tools |
| `meta:new-agent` | Generate new agent configuration files |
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
| `new-skill` | Create Claude Code skills following best practices |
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

## Expert Panel Discussion System

Assemble a panel of thought leaders to explore difficult questions from multiple perspectives. Get consensus findings, divergent viewpoints, and actionable recommendations through structured expert discussions.

### Quick Start

```bash
# Ask a difficult question
/expert-panel Should we migrate from monolith to microservices?

# The system will:
# 1. Suggest 3-5 relevant experts based on topic
# 2. Confirm expert list with you
# 3. Suggest appropriate discussion type
# 4. Confirm discussion type with you
# 5. Run structured multi-round discussion
# 6. Synthesize findings with consensus, divergence, and recommendations
```

### Discussion Types

| Type | Format | Duration | Best For |
|------|--------|----------|----------|
| **round-table** | Single round, all perspectives | 5-10 min | Quick viewpoints, no strong disagreement |
| **debate** | 2-3 rounds, opposing camps | 10-20 min | Topics with clear opposing views |
| **consensus-seeking** | 1-3 rounds, iterative refinement | 10-30 min | Decisions needing team alignment |
| **deep-dive** | 3 rounds, sequential deepening | 20-40 min | Complex strategic decisions |

### How It Works

**1. Expert Selection**
- System analyzes your topic and suggests 3-5 experts
- Experts chosen for diversity of perspective and potential disagreement
- You can accept, modify, add, or remove experts

**Examples of expert domains:**
- Rails architecture → DHH, Martin Fowler, Sandi Metz
- Testing philosophy → Kent Beck, Uncle Bob, DHH
- Business strategy → Seth Godin, Peter Thiel, Naval Ravikant
- Product design → Ryan Singer, Julie Zhuo, Alan Cooper
- Security → Troy Hunt, Tanya Janca, Bruce Schneier

**2. Discussion Orchestration**
- Experts are color-coded (🔴🔵🟢🟡🟣) for visual distinction
- All experts respond in parallel for efficiency
- Orchestrator uses sequential thinking to analyze responses
- Decides whether to continue or conclude based on discussion type

**3. Synthesis**
Final output includes:
- **Consensus Findings** - Points where experts agree (high confidence)
- **Divergent Perspectives** - Areas of disagreement with tradeoff analysis
- **Unique Insights** - Valuable points raised by only one expert
- **Actionable Recommendations** - Specific actions with confidence levels

### Example Sessions

**Architecture Decision (Debate):**
```bash
/expert-panel Hotwire vs React for our frontend?

# Experts: DHH, Rich Harris, Ryan Singer
# Type: debate (2-3 rounds)
# Output: Both positions clearly stated, tradeoffs identified
# Result: Decision framework based on team size, complexity, time constraints
```

**Security Strategy (Consensus-seeking):**
```bash
/expert-panel Best authentication strategy for our SaaS app?

# Experts: Troy Hunt, Tanya Janca, DHH
# Type: consensus-seeking (1-3 rounds)
# Output: Consensus on Devise + 2FA, OAuth for enterprise
# Result: High-confidence implementation path
```

**Strategic Planning (Deep-dive):**
```bash
/expert-panel How should we approach technical debt?

# Experts: Martin Fowler, Uncle Bob, Sandi Metz
# Type: deep-dive (3 rounds)
# Round 1: Surface-level analysis
# Round 2: Deeper exploration of implications
# Round 3: Nuanced insights and long-term considerations
```

### When to Use Expert Panels

✅ **Good use cases:**
- Important decisions with multiple valid approaches
- Need diverse perspectives to see tradeoffs
- Validating or challenging your current thinking
- Exploring complex topics with many facets
- High-stakes architectural or strategic decisions

❌ **Skip for:**
- Simple questions with clear answers
- Already know the answer, just need execution
- Speed-critical situations (use direct questions instead)
- Topics where consensus is obvious

### Cost Considerations

- Round-table (3 experts, 1 round): ~$0.30, 5-10 min
- Debate (3 experts, 2-3 rounds): ~$0.60-0.90, 10-20 min
- Consensus-seeking (3 experts, 1-3 rounds): ~$0.30-0.90, 10-30 min
- Deep-dive (3 experts, 3 rounds): ~$0.90, 20-40 min

Cost scales with:
- Number of experts (3-5 supported)
- Number of rounds (1-3)
- Discussion type

**Tip:** Start with round-table for quick perspective, upgrade to debate/deep-dive if needed.

### Save/Resume Functionality

Expert panel discussions are automatically saved after each round, allowing you to pause and resume long discussions or revisit completed panels.

**Session Management:**

```bash
# List all saved panel sessions
/expert-panel --list

# Resume an in-progress discussion
/expert-panel --resume 20251209-150000-microservices-migration

# Export completed panel to markdown
/expert-panel --export 20251209-150000-microservices-migration
```

**Automatic Saving:**
- Sessions are saved to `.claude/panels/` directory
- Each round is persisted immediately after completion
- Session files are NOT tracked in git (see `.claude/panels/.gitignore`)
- Panel ID format: `YYYYMMDD-HHMMSS-topic-slug`

**Resume Behavior:**
- Loads all previous rounds and expert color assignments
- Reconstructs context from previous round analyses
- Continues from the next round (Round N+1)
- Maintains expert personas and discussion type

**Export Format:**
- Generates comprehensive markdown report
- Includes all expert responses with color-coded attribution
- Contains consensus findings, divergent perspectives, and unique insights
- Displays actionable recommendations with confidence levels
- Saved to current directory as `expert-panel-{panel-id}.md`

**Use Cases:**
- Pause deep-dive discussions and resume later
- Archive important architectural decisions
- Share panel discussions with team members
- Review past expert recommendations

**Example Workflow:**

```bash
# Day 1: Start complex deep-dive discussion
/expert-panel How should we architect our payment system?
# ... Round 1 completes, auto-saved ...
# ... Round 2 completes, auto-saved ...
# (Need to step away)

# Day 2: Check saved sessions
/expert-panel --list
# 📋 20251209-150000-payment-system-architecture
#    Status: in_progress | Rounds: 2 | ...

# Resume the discussion
/expert-panel --resume 20251209-150000-payment-system-architecture
# ... Round 3 completes, status → completed ...

# Export for team review
/expert-panel --export 20251209-150000-payment-system-architecture
# ✅ Exported to: expert-panel-20251209-150000-payment-system-architecture.md
```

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

# Get expert panel perspectives
/expert-panel "Should we migrate from monolith to microservices?"
/expert-panel "What's the best authentication strategy?"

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
