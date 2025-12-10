# Writing Effective Skills

A guide to creating Claude Code skills that actually work, based on real-world experience and common pitfalls.

## The Problem with Most Skills

Most skills published online are useless. They contain generic advice like:

```markdown
# Bad Skill Example
You are a professional software engineer.
Think step by step.
Run tests after making changes.
Write clean, maintainable code.
```

**Why this fails:** Claude is trained on the entire internet. It already knows to run tests. It already knows what clean code looks like. Pasting this back into the model adds nothing.

## The Golden Rule

> **Skills must contain NEW information Claude doesn't already know.**

Things you CAN'T find on the internet:
- Information about YOUR project
- Workflows YOU use when working on YOUR project
- Results YOU found through experiments
- Experience YOU gained over time
- Commands YOU use every day
- YOUR internal documentation
- Workflows that only make sense for YOUR specific case

## What Makes Skills Valuable

### ✅ DO Include

| Type | Example |
|------|---------|
| **Project-specific patterns** | "We use `Current.user` pattern, Solid Queue for jobs" |
| **Concrete examples** | Real code snippets, actual commands |
| **Measurable rules** | "Max 5 lines per method" not "keep methods short" |
| **Anti-patterns with specifics** | "Avoid purple gradients" not "don't be generic" |
| **Domain knowledge not on internet** | Internal APIs, proprietary workflows |
| **Synthesized experience** | Lessons from YOUR experiments |

### ❌ DO NOT Include

| Type | Why It Fails |
|------|--------------|
| **Personas** | "You are a professional engineer" - model knows this |
| **Generic advice** | "Think step by step" - model knows this |
| **Philosophy without action** | "Trust your instincts" - not actionable |
| **Vague best practices** | "Write clean code" - too broad |
| **Common frameworks verbatim** | Standard TDD/Agile/SOLID - already trained on these |
| **Motivational content** | "You can do it!" - adds nothing |

## The Litmus Test

Ask: **"Would this help a human contractor on day one?"**

| ❌ Useless | ✅ Valuable |
|-----------|-------------|
| "Run tests after changes" | "Run `bin/rails test test/models/` after touching models" |
| "Be a strategic thinker" | "Here's our quarterly planning template: [actual template]" |
| "Write clean code" | "Max 100 lines per class, 5 lines per method (Sandi Metz rules)" |
| "Think step by step" | "Check these 3 files first: config/routes.rb, then controllers/, then models/" |
| "You are an expert Rails developer" | "We use Current.user pattern, Solid Queue for jobs, and this naming convention..." |

## Skills vs Hooks

**Critical distinction:**

| Use | For | Behavior |
|-----|-----|----------|
| **Skills** | Knowledge/context | Probabilistic - Claude MAY follow |
| **Hooks** | Process enforcement | Deterministic - FORCES behavior |

### When to Use Hooks Instead

If you want Claude to ALWAYS do something:
- Run tests after edits → **Use a hook**
- Check types before commit → **Use a hook**
- Validate schemas → **Use a hook**
- Lint code → **Use a hook**

Don't put process requirements in skills. Claude is probabilistic - it won't follow instructions 100% of the time. Hooks execute automatically and force the behavior you want.

### When Skills Are Right

Skills are for **knowledge Claude needs**, not **processes you want enforced**:
- Coding patterns specific to your project
- API documentation for internal tools
- Team conventions and style guides
- Domain knowledge not available online

## Skills vs Agents

| Use | When |
|-----|------|
| **Skill** | Thinking framework, reference material, ongoing guidance |
| **Agent** | Autonomous work, distinct workflow, produces artifacts |

### Decision Criteria

**Make it a SKILL if:**
- It's a thinking framework to apply across conversation
- It's reference material for ongoing work
- It provides context, not execution
- It doesn't need specific tools

**Make it an AGENT if:**
- It has a distinct workflow (intake → analysis → output)
- It produces a structured artifact or report
- It needs to run autonomously
- It requires specific tool access

### Examples

| Skill (Knowledge) | Agent (Autonomous Work) |
|-------------------|------------------------|
| `first-principles` - 15 thinking prompts | `security-review` - Scans code, returns report |
| `ruby-coder` - Ruby patterns and rules | `gem-research` - Fetches docs, evaluates gems |
| `founder-mode` - Real founder examples | `github-resolver` - Fetches CI logs, implements fixes |

## Good Skill Examples

### Engineering Skill (Concrete Patterns)

```markdown
# Ruby Coder

## Sandi Metz's 4 Rules

1. **Classes ≤ 100 lines**
2. **Methods ≤ 5 lines**
3. **≤ 4 parameters**
4. **Controllers instantiate 1 object**

## Hash Shorthand (Ruby 3.x)

```ruby
# Good
user = { name:, age: }

# Avoid
user = { name: name, age: age }
```
```

**Why it works:** Specific rules with numbers, concrete syntax examples.

### Business Skill (Real Examples)

```markdown
# Founder Mode

## Real Skip-Level Examples

**Brian Chesky at Airbnb:**
- Went from 7 layers of management to 2
- Reviews every major design personally
- Result: Faster decisions, clearer vision

**Patrick Collison at Stripe:**
- Still does code reviews on critical infrastructure
- Personally responds to developer complaints
- Result: Developer trust
```

**Why it works:** Named founders, specific actions, real outcomes.

### Marketing Skill (Actual Numbers)

```markdown
# Pareto Analysis

## Real Case Study: SaaS Revenue

- 22% of customers generated 89% of revenue
- Top 5 customers = 41% of total revenue
- Action: Dedicated success team for top 22%
- Result: 34% revenue increase, 20% cost reduction
```

**Why it works:** Actual percentages, specific actions, measurable results.

## Bad Skill Examples

### Generic Persona ❌

```markdown
# Software Engineer

You are an expert software engineer with 20 years of experience.
You write clean, maintainable code.
You always consider edge cases.
You think before you code.
```

**Why it fails:** Zero new information. Claude already knows this.

### Philosophy Without Action ❌

```markdown
# Strategic Thinking

Think strategically about every decision.
Consider long-term implications.
Balance short-term wins with long-term goals.
Trust your instincts but verify with data.
```

**Why it fails:** Vague advice. No concrete examples or actions.

### Common Framework Verbatim ❌

```markdown
# TDD Workflow

1. Write a failing test (Red)
2. Write minimal code to pass (Green)
3. Refactor (Refactor)
4. Repeat
```

**Why it fails:** This is textbook TDD. Claude was trained on thousands of TDD articles.

## The Self-Growing Knowledge Base Pattern

One effective approach (from the original critique):

1. **One file** concatenated to system prompt
2. **References** to tutorials saved as md files
3. **All in a single folder**
4. **Instruction** telling Claude to save new discoveries to that folder

This creates a self-improving knowledge base of project-specific information that grows as you work.

## Checklist: Before Publishing a Skill

- [ ] Does it contain NEW information not on the internet?
- [ ] Would it help a human contractor on day one?
- [ ] Are there concrete examples, not just principles?
- [ ] Are rules measurable (numbers, not vague)?
- [ ] Should this be a hook instead? (process enforcement)
- [ ] Should this be an agent instead? (autonomous work)
- [ ] Did I avoid personas and generic advice?

## Further Reading

- [[majestic-tools]] - Tools for creating skills and agents
- [[majestic-company]] - Business skills with real examples
- [[Getting-Started]] - Plugin installation guide

---

*"Just tell the model what you would tell another human. It would not be 'you are a software engineer' - for a very good reason."*
