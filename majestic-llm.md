# majestic-llm

External LLM integration tools. Get second opinions from Codex (OpenAI) and Gemini (Google) on architecture and code review. Includes 5 agents and 2 commands.

## Installation

```bash
claude /plugin install majestic-llm
```

## Quick Reference

| I want to... | Use this |
|--------------|----------|
| Get external LLM perspectives | `/majestic-llm:consult "question"` |
| Get external code review | `/majestic-llm:review` |
| Query both LLMs at once | `/majestic-llm:consult --llm all "question"` |
| Use maximum model | `/majestic-llm:consult --codex-model gpt-5.1-codex-max` |

## Prerequisites

Install at least one external LLM CLI:

```bash
# OpenAI Codex
npm install -g @openai/codex
codex login

# Google Gemini
# See: https://github.com/google-gemini/gemini-cli
```

## Agents

| Agent | Description |
|-------|-------------|
| `codex-consult` | Get GPT-5.1 perspectives on architecture/design |
| `gemini-consult` | Get Gemini 3 perspectives on architecture/design |
| `codex-reviewer` | Code review from OpenAI Codex |
| `gemini-reviewer` | Code review from Google Gemini |
| `multi-llm-coordinator` | Orchestrate parallel queries to multiple LLMs |

## Commands

| Command | Description |
|---------|-------------|
| `/majestic-llm:consult` | Get external LLM perspectives on architecture/design |
| `/majestic-llm:review` | Get code review from external LLMs (Codex, Gemini) |

---

## Available Models

### Codex (OpenAI)

| Model | Use Case | Cost |
|-------|----------|------|
| `gpt-5.1-codex-mini` | Fast, cost-effective | Low |
| `gpt-5.1-codex` | Balanced (default for consult) | Medium |
| `gpt-5.1-codex-max` | Maximum intelligence (default for review) | High |

### Gemini (Google)

| Model | Use Case | Cost |
|-------|----------|------|
| `gemini-2.5-flash` | Fast, cost-effective | Low |
| `gemini-2.5-pro` | Balanced | Medium |
| `gemini-3.0-pro-preview` | Latest Gemini 3 (default) | Medium |

---

## Consulting with External LLMs

Get alternative perspectives on architecture and design decisions:

```bash
# Use all available LLMs (default models)
/majestic-llm:consult Should we use Redis or PostgreSQL for caching?

# Use specific LLM
/majestic-llm:consult --llm codex What's the best API structure?

# Use Codex with max model (auto-infers --llm codex)
/majestic-llm:consult --codex-model gpt-5.1-codex-max Critical architecture decision

# Both LLMs with custom models each
/majestic-llm:consult --codex-model gpt-5.1-codex-max --gemini-model gemini-2.5-pro Compare approaches
```

**Output includes:**
- Consensus points (where all LLMs agree)
- Divergent recommendations (needs human judgment)
- Unique insights from each model

---

## Code Review with External LLMs

Get code review feedback from external perspectives:

```bash
# Review uncommitted changes (default)
/majestic-llm:review

# Review staged changes only
/majestic-llm:review --staged

# Review current branch vs main
/majestic-llm:review --branch

# Use specific LLM
/majestic-llm:review --llm gemini

# Use all LLMs with max model
/majestic-llm:review --llm all --model gpt-5.1-codex-max
```

**Output includes:**
- Consensus issues (found by multiple models - high priority)
- Model-specific findings (potential blind spots)
- Combined verdict with issue counts

---

## Multi-LLM Synthesis

When using `--llm all`, responses are synthesized to show:

| Category | Meaning |
|----------|---------|
| **Consensus** | All LLMs agree - high confidence |
| **Divergence** | LLMs disagree - needs human judgment |
| **Unique Insights** | Only one LLM raised - worth considering |

---

## When to Use External LLMs

**Good use cases:**
- High-stakes architecture decisions
- Validating Claude's recommendations
- Getting diverse perspectives on complex problems
- Code review before critical merges

**Skip for:**
- Simple, straightforward tasks
- Speed-critical operations
- Cost-sensitive situations

---

## Usage Examples

```bash
# Architecture consulting
/majestic-llm:consult "Monorepo vs polyrepo for microservices?"
/majestic-llm:consult --llm codex "Best caching strategy for Rails?"

# Code review
/majestic-llm:review --branch
/majestic-llm:review --staged --llm gemini

# High-stakes decisions with max models
/majestic-llm:consult --codex-model gpt-5.1-codex-max "Database migration strategy for 10M rows"
```

[[Home]] | [[Getting-Started]]
