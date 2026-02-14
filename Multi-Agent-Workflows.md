# Multi-Agent Workflow Patterns

Multi-agent workflows coordinate multiple AI perspectives to tackle complex problems. Instead of a single agent working alone, these patterns orchestrate parallel or sequential agent collaboration.

## Why Multi-Agent?

- **Diverse perspectives** - Different agents see different aspects of a problem
- **Consensus signals quality** - When multiple agents agree, confidence increases
- **Divergence reveals complexity** - Disagreement highlights where human judgment is needed
- **Parallel execution** - Multiple agents work simultaneously, faster than sequential

## Available Patterns

| Pattern | Description | Tools |
|---------|-------------|-------|
| [Architecture Council](#architecture-council) | Multiple architects debate system design | `/expert-panel` |
| [Decision Council](#decision-council) | Structured consensus-building on choices | `/expert-panel --type consensus-seeking` |
| [Red Team](#red-team) | Adversarial analysis to find weaknesses | `/expert-panel --type debate` |
| [Brainstorm](#brainstorm) | Collaborative ideation and refinement | `brainstorming` skill |
| [Code Review](#code-review) | Multi-reviewer quality assessment | `/code-review` |
| [Draft-Critique-Refine](#draft-critique-refine) | Iterative improvement through feedback | `/expert-panel --type deep-dive` |
| [Research-Verify](#research-verify) | Research claims, then verify accuracy | Sequential agents |
| [Deep Research](#deep-research) | Comprehensive multi-source investigation | `best-practices-researcher` |

---

## Architecture Council

**Purpose:** Get multiple architecture perspectives on system design decisions.

**When to use:**
- Major architectural changes
- Technology selection decisions
- Migration planning
- Performance architecture

**How to run:**

```bash
/expert-panel Should we migrate from monolith to microservices?
```

**Recommended experts:**
- DHH (Rails, monolith advocate)
- Martin Fowler (architecture patterns)
- Rich Hickey (simplicity, state management)

**Discussion type:** `debate` or `deep-dive`

**Output:** Consensus on key factors, divergent recommendations with tradeoffs, actionable decision framework.

---

## Decision Council

**Purpose:** Build consensus among diverse perspectives on important decisions.

**When to use:**
- Cross-functional decisions
- Strategic choices with multiple stakeholders
- Decisions needing buy-in

**How to run:**

```bash
/expert-panel How should we price our new product?
# Select: consensus-seeking type
```

**Recommended experts:**
- Patrick Campbell (pricing strategy)
- Rob Walling (SaaS, bootstrapping)
- April Dunford (positioning)

**Discussion type:** `consensus-seeking` (1-3 rounds until >80% agreement or impasse)

**Output:** High-confidence recommendations where consensus exists, clear tradeoffs where it doesn't.

---

## Red Team

**Purpose:** Adversarial analysis to surface weaknesses, risks, and blind spots.

**When to use:**
- Security architecture review
- Business plan stress testing
- Pre-launch risk assessment
- Challenge assumptions

**How to run:**

```bash
/expert-panel [Red team this proposal: <description>]
# Select experts with different viewpoints
# Choose: debate type
```

**Framing tips:**
- Ask experts to find flaws, not validate
- Include skeptics and contrarians
- Request "what could go wrong" perspectives

**Example:**

```bash
/expert-panel Red team our authentication design - what are the security risks?
# Experts: Troy Hunt, Tanya Janca, Rich Hickey
# Type: debate
```

**Output:** Attack vectors identified, prioritized risks, mitigation strategies.

---

## Brainstorm

**Purpose:** Collaborative ideation that refines rough ideas into designs.

**When to use:**
- Early-stage feature exploration
- Creative problem solving
- Before writing implementation plans

**How to run:**

The `brainstorming` skill triggers automatically when you're developing ideas. Just start describing what you want to build:

```
I want to add a notification system to our app...
```

Claude will:
1. Explore project context
2. Ask clarifying questions (one at a time)
3. Propose 2-3 approaches with tradeoffs
4. Present design in small validated sections
5. Save to `docs/plans/`

**Key behaviors:**
- Multiple choice questions preferred
- One question per message
- YAGNI ruthlessly applied
- Incremental validation

---

## Code Review

**Purpose:** Multi-angle quality assessment covering security, performance, simplicity, and conventions.

**When to use:**
- Before merging any significant changes
- After implementing features
- As part of PR process

**How to run:**

```bash
/majestic:code-review
```

**What runs (configurable):**
| Reviewer | Focus |
|----------|-------|
| `security-review` | OWASP, secrets, vulnerabilities |
| `test-reviewer` | Coverage, edge cases, quality |
| `simplicity-reviewer` | Complexity, overengineering |
| `performance-reviewer` | N+1, slow operations |
| `pragmatic-rails-reviewer` | Rails conventions (if Rails) |
| `project-topics-reviewer` | Custom project rules |

**Configuration (.agents.yml):**

```yaml
toolbox:
  quality_gate:
    reviewers:
      - majestic-engineer:qa:security-review
      - majestic-rails:review:pragmatic-rails-reviewer
      - majestic-engineer:qa:test-reviewer
      - majestic-engineer:review:project-topics-reviewer
```

**Output:** Prioritized findings (Critical/Warning/Info), aggregated from all reviewers.

---

## Draft-Critique-Refine

**Purpose:** Iterative improvement through multiple rounds of expert feedback.

**When to use:**
- Complex documents needing polish
- Architecture proposals needing refinement
- Strategy documents
- Technical specs

**How to run:**

```bash
/expert-panel Review and improve this technical proposal: <description>
# Select: deep-dive type (3 rounds)
```

**Round structure:**
1. **Round 1:** Surface-level analysis, major gaps
2. **Round 2:** Deeper exploration, implications, edge cases
3. **Round 3:** Nuanced refinement, final recommendations

**Alternative:** Use `multi-llm-coordinator` for cross-model critique:

```bash
# Get both Codex and Gemini perspectives
agent majestic-llm:multi-llm-coordinator "Review this architecture proposal"
```

---

## Research-Verify

**Purpose:** Research a topic, then verify the findings are accurate.

**When to use:**
- Fact-checking before publishing
- Validating technical claims
- Double-checking AI-generated content

**How to run (sequential):**

```bash
# Step 1: Research
agent majestic-engineer:research:web-research "Current best practices for JWT authentication"

# Step 2: Verify claims
agent majestic-tools:reasoning-verifier "Verify these JWT claims: <paste findings>"
```

**Alternative with fact-checker:**

```bash
agent majestic-marketing:content:fact-checker "Verify this article's technical claims"
```

**Output:** Research findings + verification status (confirmed/unverified/contradicted).

---

## Deep Research

**Purpose:** Comprehensive investigation across multiple sources.

**When to use:**
- Learning new technology
- Due diligence on libraries/tools
- Understanding complex domains
- Before major technical decisions

**How to run:**

```bash
agent majestic-engineer:research:best-practices-researcher "GraphQL vs REST for our API"
```

**What it does:**
- Searches documentation and guides
- Checks GitHub issues and discussions
- Reviews Stack Overflow and Reddit
- Synthesizes with citations

**For gem/library research (Rails):**

```bash
agent majestic-rails:research:gem-research "Evaluate Sidekiq vs GoodJob for background jobs"
```

---

## Multi-LLM Patterns

For high-stakes decisions, get perspectives from multiple AI models:

### Parallel Consultation

```bash
agent majestic-llm:multi-llm-coordinator "Should we use event sourcing?"
```

Queries Codex and Gemini in parallel, synthesizes:
- **Consensus** (high confidence) - Both agree
- **Divergence** (needs judgment) - They disagree
- **Unique insights** - One model saw something the other missed

### When to Use Multi-LLM

- Architecture decisions with significant impact
- Validating Claude's recommendations
- When stuck on a problem
- Security-sensitive changes

---

## Pattern Selection Guide

| Situation | Pattern |
|-----------|---------|
| "Should we use X or Y?" | Architecture Council |
| "How should we do X?" | Decision Council |
| "What could go wrong with X?" | Red Team |
| "I have a rough idea for X" | Brainstorm |
| "Is this code ready to merge?" | Code Review |
| "Make this document better" | Draft-Critique-Refine |
| "Is this information accurate?" | Research-Verify |
| "Tell me everything about X" | Deep Research |

---

## Combining Patterns

Complex projects often chain patterns:

```
Brainstorm (ideation)
    ↓
Architecture Council (design decisions)
    ↓
Deep Research (validate approach)
    ↓
Implementation (build)
    ↓
Code Review (quality check)
    ↓
Red Team (security/risk)
```

---

## Cost & Time Considerations

| Pattern | Typical Cost | Time |
|---------|-------------|------|
| Brainstorm | ~$0.10-0.30 | 10-20 min |
| Code Review | ~$0.30-0.50 | 5-15 min |
| Expert Panel (round-table) | ~$0.30 | 5-10 min |
| Expert Panel (debate) | ~$0.60-0.90 | 10-20 min |
| Expert Panel (deep-dive) | ~$0.90 | 20-40 min |
| Multi-LLM Coordinator | ~$0.50+ | 5-10 min |
| Deep Research | ~$0.30-0.50 | 10-20 min |

**Tip:** Start with lighter patterns, escalate to heavier ones when needed.

---

---

## Agent Teams (Experimental)

All patterns above use **subagents** — workers that report results back to the caller but can't talk to each other. For workflows where agents need direct inter-agent communication, use **Agent Teams** instead.

Agent Teams provide:
- **Shared task lists** with self-claiming and dependency auto-unblock
- **Direct messaging** between teammates (not just back to orchestrator)
- **Independent context windows** per teammate

Best for: parallel review with debate, competing hypotheses, multi-module features with cross-layer coordination.

> See [[Agent-Teams]] for full setup guide, orchestration patterns, and configuration reference.

---

## See Also

- [[Agent-Teams]] - Agent Teams setup and orchestration guide
- [[majestic-experts]] - Expert panel discussion details
- [[majestic-llm]] - Multi-LLM coordination
- [[Workflow-Guide]] - Overall engineering workflow
- [[AI-Capabilities-and-Tools]] - Commands vs Agents vs Skills

[[Home]]
