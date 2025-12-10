# majestic-experts

Expert panel discussion system for Claude Code. Assemble panels of thought leaders to explore difficult questions from multiple perspectives.

## Installation

```bash
claude /plugin install majestic-experts
```

## Quick Reference

| I want to... | Use this |
|--------------|----------|
| Start an expert discussion | `/expert-panel "topic"` |
| Resume a saved discussion | `/expert-panel --resume <session-id>` |
| List saved sessions | `/expert-panel --list` |
| Export to markdown | `/expert-panel --export <session-id>` |

## Components

### Command

| Command | Description |
|---------|-------------|
| `/expert-panel` | Lead structured expert panel discussions |

### Agents

| Agent | Description |
|-------|-------------|
| `expert-panel-discussion` | Orchestrate multi-round expert panel discussions |
| `expert-perspective` | Simulate an expert's perspective with authentic voice |

## Expert Roster (22 Experts)

### Engineering (6)

| Expert | Subcategories | Known For |
|--------|--------------|-----------|
| DHH | rails, architecture, testing, frontend | Rails, Majestic Monolith |
| Martin Fowler | architecture, refactoring, patterns | Refactoring, Enterprise Patterns |
| Kent Beck | tdd, xp, agile, design | TDD, XP, JUnit |
| Uncle Bob | clean-code, solid, architecture | Clean Code, SOLID |
| Sandi Metz | oo-design, ruby, refactoring | POODR, 99 Bottles |
| Rich Hickey | functional, simplicity, state | Clojure, Simple Made Easy |

### Business (7)

| Expert | Subcategories | Known For |
|--------|--------------|-----------|
| Seth Godin | marketing, branding, content | Purple Cow, Permission Marketing |
| Peter Thiel | startups, strategy, contrarian | Zero to One, PayPal |
| Naval Ravikant | leverage, philosophy, investing | AngelList, Wealth/Happiness |
| Jason Fried | bootstrapping, calm, remote | Basecamp, REWORK |
| Paul Graham | startups, essays, yc | Y Combinator, Essays |
| April Dunford | positioning, b2b, marketing | Obviously Awesome |
| Rand Fishkin | seo, content, marketing | SparkToro, Moz |

### Product (4)

| Expert | Subcategories | Known For |
|--------|--------------|-----------|
| Ryan Singer | shaping, appetite, cycles | Shape Up, Basecamp |
| Julie Zhuo | design, management, leadership | Making of a Manager, Facebook |
| Marty Cagan | product-management, teams, discovery | Inspired, SVPG |
| Alan Cooper | interaction-design, ux, personas | Visual Basic, About Face |

### Pricing & Monetization (3)

| Expert | Subcategories | Known For |
|--------|--------------|-----------|
| Patrick Campbell | pricing, saas, monetization | ProfitWell, Pricing Strategy |
| Rob Walling | saas, bootstrapping, startups | TinySeed, MicroConf |
| Josh Pigford | metrics, bootstrapping, transparency | Baremetrics, Open Startup |

### Security (2)

| Expert | Subcategories | Known For |
|--------|--------------|-----------|
| Troy Hunt | web-security, breaches, education | Have I Been Pwned |
| Tanya Janca | appsec, devsecops, training | We Hack Purple |

---

## Discussion Types

| Type | Format | Duration | Best For |
|------|--------|----------|----------|
| **round-table** | Single round, all perspectives | 5-10 min | Quick viewpoints, no strong disagreement |
| **debate** | 2-3 rounds, opposing camps | 10-20 min | Topics with clear opposing views |
| **consensus-seeking** | 1-3 rounds, iterative refinement | 10-30 min | Decisions needing team alignment |
| **deep-dive** | 3 rounds, sequential deepening | 20-40 min | Complex strategic decisions |

## How It Works

### 1. Expert Selection
- System analyzes your topic and suggests 3-5 experts
- Experts chosen for diversity of perspective and potential disagreement
- You can accept, modify, add, or remove experts

**Examples of expert domains:**
- Rails architecture → DHH, Martin Fowler, Sandi Metz
- Testing philosophy → Kent Beck, Uncle Bob, DHH
- Business strategy → Seth Godin, Peter Thiel, Naval Ravikant
- Product design → Ryan Singer, Julie Zhuo, Alan Cooper
- Pricing strategy → Patrick Campbell, Rob Walling, Josh Pigford
- Security → Troy Hunt, Tanya Janca

### 2. Discussion Orchestration
- Experts are color-coded (🔴🔵🟢🟡🟣) for visual distinction
- All experts respond in parallel for efficiency
- Orchestrator uses sequential thinking to analyze responses
- Decides whether to continue or conclude based on discussion type

### 3. Synthesis
Final output includes:
- **Consensus Findings** - Points where experts agree (high confidence)
- **Divergent Perspectives** - Areas of disagreement with tradeoff analysis
- **Unique Insights** - Valuable points raised by only one expert
- **Actionable Recommendations** - Specific actions with confidence levels

## Example Sessions

**Architecture Decision (Debate):**
```bash
/expert-panel Hotwire vs React for our frontend?

# Experts: DHH, Rich Hickey, Ryan Singer
# Type: debate (2-3 rounds)
# Output: Both positions clearly stated, tradeoffs identified
# Result: Decision framework based on team size, complexity, time constraints
```

**Pricing Strategy (Consensus-seeking):**
```bash
/expert-panel How should we price our new SaaS product?

# Experts: Patrick Campbell, Rob Walling, Josh Pigford
# Type: consensus-seeking (1-3 rounds)
# Output: Consensus on value-based pricing with usage tiers
# Result: High-confidence pricing framework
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

## When to Use Expert Panels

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

## Cost Considerations

- Round-table (3 experts, 1 round): ~$0.30, 5-10 min
- Debate (3 experts, 2-3 rounds): ~$0.60-0.90, 10-20 min
- Consensus-seeking (3 experts, 1-3 rounds): ~$0.30-0.90, 10-30 min
- Deep-dive (3 experts, 3 rounds): ~$0.90, 20-40 min

Cost scales with:
- Number of experts (3-5 supported)
- Number of rounds (1-3)
- Discussion type

**Tip:** Start with round-table for quick perspective, upgrade to debate/deep-dive if needed.

## Save/Resume Functionality

Expert panel discussions are automatically saved after each round, allowing you to pause and resume long discussions or revisit completed panels.

### Session Management

```bash
# List all saved panel sessions
/expert-panel --list

# Resume an in-progress discussion
/expert-panel --resume 20251209-150000-microservices-migration

# Export completed panel to markdown
/expert-panel --export 20251209-150000-microservices-migration
```

### Automatic Saving
- Sessions are saved to `plugins/majestic-experts/.claude/panels/` directory
- Each round is persisted immediately after completion
- Session files are NOT tracked in git
- Panel ID format: `YYYYMMDD-HHMMSS-topic-slug`

### Resume Behavior
- Loads all previous rounds and expert color assignments
- Reconstructs context from previous round analyses
- Continues from the next round (Round N+1)
- Maintains expert personas and discussion type

### Export Format
- Generates comprehensive markdown report
- Includes all expert responses with color-coded attribution
- Contains consensus findings, divergent perspectives, and unique insights
- Displays actionable recommendations with confidence levels
- Saved to current directory as `expert-panel-{panel-id}.md`

### Example Workflow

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

## Configuration (.agents.yml)

Control which experts are available per project:

```yaml
# .agents.yml
expert_panel:
  # Enable only specific categories
  enabled_categories:
    - engineering
    - product

  # OR disable specific categories
  disabled_categories:
    - business

  # Disable individual experts
  disabled_experts:
    - peter-thiel
    - uncle-bob

  # Add custom experts from your project
  custom_experts_path: "docs/experts/"
```

**Resolution Logic:**
1. If `enabled_categories` specified → only those categories
2. Apply `disabled_categories` → remove those
3. Apply `disabled_experts` → remove individuals
4. Merge `custom_experts_path` if specified
5. Default: all experts enabled

## Adding Custom Experts

Create expert files in your project following this format:

```markdown
---
name: expert-name
display_name: "Display Name"
full_name: "Full Legal Name"
credentials: "Brief credentials"
category: engineering
subcategories:
  - architecture
  - testing
keywords:
  - keyword1
  - keyword2
---

## Philosophy

Their core beliefs and approach...

## Communication Style

- **Tone:** How they communicate
- **Formality:** Level of formality
- **Sentence length:** Typical patterns

## Known Positions

### On Topic 1
- **Position:** Explanation

## Key Phrases

- "Phrase they're known for"

## Context for Responses

When embodying this expert:
1. Guideline 1
2. Guideline 2

## Famous Works

- Work 1
- Work 2

## Debate Tendencies

- How they behave in discussions
```

Configure in `.agents.yml`:

```yaml
expert_panel:
  custom_experts_path: "docs/experts/"
```

Custom experts automatically merge with library experts.

---

[[Home]] | [[Getting-Started]]
