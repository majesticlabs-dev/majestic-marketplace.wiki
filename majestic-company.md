# majestic-company

Business operations tools. Includes 3 specialized agents and 22 skills.

## Installation

```bash
claude /plugin install majestic-company
```

## Quick Reference

| I want to... | Use this |
|--------------|----------|
| Identify my blind spots | `agent blind-spot-analyzer` |
| Validate a business idea | `agent idea-validator` |
| Strategic problem analysis | `skill ceo:first-principles` |
| Create interview kit | `agent people-ops` |
| Build a strategic plan | `skill ceo:strategic-planning` |
| Make a business decision | `skill ceo:decision-framework` |
| Design a startup | `skill ceo:startup-blueprint` |
| Launch in 30 days | `skill ceo:30-day-launch` |
| Build financial model | `skill ceo:financial-model` |
| Research competitor pain points | `skill problem-research` |
| Review legal document | `skill legal:document-review` |
| Create elevator pitch | `skill fundraising:elevator-pitch` |

## Agents

| Agent | Description |
|-------|-------------|
| `blind-spot-analyzer` | Identify the most critical blind spot limiting growth |
| `idea-validator` | Validate startup ideas with real market research |
| `people-ops` | Hiring, onboarding, PTO, performance management |

## Skills

### ceo
| Skill | Description |
|-------|-------------|
| `30-day-launch` | Tactical 30-day business launch |
| `ai-advantage` | AI competitive strategies |
| `decision-framework` | First-principles and cost/benefit analysis |
| `decisions` | Tree of Thoughts business decisions |
| `financial-model` | Revenue projections, unit economics, P&L |
| `first-principles` | 15 prompts for breakthrough thinking (Elon Musk methodology) |
| `founder-mode` | Contrarian principles with real founder examples (Jobs, Collison, Chesky) |
| `future-back` | Reverse-engineer from vision to reality |
| `growth-audit` | 360-degree business audit |
| `industry-pulse` | Real-time industry pulse check |
| `industry-research` | Market research and venture design |
| `market-expansion` | Strategic expansion analysis |
| `pareto` | 80/20 analysis with real case studies and numbers |
| `pricing-strategy` | Competitor pricing analysis |
| `startup-blueprint` | Interactive 10-phase startup planning |
| `strategic-planning` | One-page strategic briefs |

### fundraising
| Skill | Description |
|-------|-------------|
| `elevator-pitch` | 30/60/90-second pitches |
| `funding-ask-optimizer` | Compelling asks with comparables |
| `objection-destroyer` | 45-second pitch closings with FOMO |
| `tam-calculator` | TAM/SAM/SOM calculation |

### legal
| Skill | Description |
|-------|-------------|
| `document-review` | Legal document analysis |

### research
| Skill | Description |
|-------|-------------|
| `problem-research` | Competitor pain points from G2, Capterra, Reddit |

## Choosing Between Startup Tools

| Use startup-blueprint when... | Use 30-day-launch when... |
|------------------------------|--------------------------|
| You're exploring business ideas | You already know your business type |
| You want comprehensive planning | You want to launch in 30 days |
| You need product-market fit validation | You need execution templates |
| You're building something new | You're launching a proven model |

## Usage Examples

```bash
# Blind spot analysis
agent majestic-company:blind-spot-analyzer "Help me identify what I'm missing"

# Idea validation
agent majestic-company:idea-validator "AI tool that summarizes meeting notes"

# First-principles thinking (now a skill)
skill majestic-company:ceo:first-principles

# Founder mode with real examples
skill majestic-company:ceo:founder-mode

# Pareto analysis with case studies
skill majestic-company:ceo:pareto

# People operations
agent majestic-company:people-ops "Create interview kit for Senior Engineer"

# CEO skills
skill majestic-company:ceo:strategic-planning
skill majestic-company:ceo:startup-blueprint
skill majestic-company:ceo:30-day-launch

# Fundraising
skill majestic-company:fundraising:elevator-pitch
skill majestic-company:fundraising:tam-calculator
```

## Important Notes

- **Not legal advice** - Consult qualified counsel before implementing policies
- **Jurisdiction-aware** - Agents ask for location to provide appropriate guidance
- **Compliance-focused** - Templates follow labor law best practices

[[Home]] | [[Getting-Started]]
