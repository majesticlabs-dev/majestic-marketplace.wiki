# Workflow Guide: Spec → Plan → Work → Assess → Reflect

Engineers don't type code anymore. They orchestrate agents.

## The Shift

- **Coding is no longer the bottleneck** - AI writes code faster than humans
- **Planning and review matter more** - Quality comes from process, not typing speed
- **Each feature compounds** - Lessons learned make future work easier
- **Context is everything** - Well-structured rules files make agents dramatically better

## The 5-Step Loop

```
┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐
│  SPEC   │ ──▶ │  PLAN   │ ──▶ │  WORK   │ ──▶ │ ASSESS  │ ──▶ │ REFLECT │
└─────────┘     └─────────┘     └─────────┘     └─────────┘     └─────────┘
     ▲                                                               │
     └───────────────────────────────────────────────────────────────┘
                           (lessons feed back)
```

---

## 0. Spec (New Products/Features)

**Goal:** Co-create requirements with AI before any implementation planning.

### Why Spec First?

- AI interviews you until edge cases surface
- Forces clarity on requirements before committing to architecture
- Creates shared reference document for entire team
- Prevents "I know it when I see it" scope creep

### Key Tools

| Tool | Purpose |
|------|---------|
| `/majestic:prd` | Batch questions → generate PRD |
| `/majestic:prd --guided` | One question at a time, interactive discovery |
| Reasoning model | Turn spec into implementation milestones |

### Workflow

1. **Start with fuzzy idea**
   ```bash
   /majestic:prd --guided "Mobile app for tracking fitness goals"
   ```

2. **AI interviews you**
   - Goals and success metrics
   - User personas and journeys
   - Edge cases and constraints
   - Non-functional requirements

3. **Co-create spec.md**
   - Architecture overview
   - Data models and APIs
   - Testing strategy
   - Out of scope (explicit boundaries)

4. **Convert to milestones**
   - Ask AI to break spec into implementation steps
   - Each step = one `/majestic:blueprint` task
   - Iterate until coherent

### When to Skip

- Bug fixes → go directly to Plan
- Small improvements → go directly to Plan
- Clear requirements already documented → go directly to Plan

---

## 1. Plan

**Goal:** Research the codebase and best practices, produce a detailed implementation plan before writing code.

### Why Plan First?

- Agents explore faster than humans can read
- Best practices research prevents reinventing wheels
- Plans catch architectural issues before they're coded
- User approval ensures alignment before investment

### Key Tools

| Tool | Purpose |
|------|---------|
| `/majestic:blueprint` | Transform feature descriptions into structured implementation plans |
| `architect` agent | Design implementation approaches with trade-off analysis |
| `best-practices-researcher` agent | Research external documentation and patterns |
| `docs-researcher` agent | Fetch up-to-date library documentation |

### Workflow

1. **Start with `/majestic:blueprint [description]`**
   - Agent explores codebase structure
   - Researches relevant patterns and libraries
   - Identifies files that need changes
   - Produces step-by-step implementation plan

2. **Review the plan**
   - Check architectural decisions
   - Verify approach aligns with project conventions
   - Approve or request revisions

3. **Plan is saved to `docs/plans/`**
   - Becomes reference during implementation
   - Documents decisions for future reference

### Example

```bash
/majestic:blueprint Add user authentication with OAuth2 support
```

Output: A detailed plan covering database schema, OAuth provider setup, controller actions, and test strategy.

---

## 2. Work

**Goal:** Agents write code, tests, and iterate using real app feedback until the feature works.

### Why Agent-Driven Work?

- Agents maintain context across files
- Tests verify correctness as they go
- Real app feedback catches integration issues
- Humans review, agents iterate

### Key Tools

| Tool | Purpose |
|------|---------|
| `/majestic:build-task [task-ref]` | Autonomous implementation from task management |
| Coder skills | Framework-specific implementation guidance |
| `test-create` agent | Write comprehensive tests for new code |
| `visual-validator` agent | Verify UI changes achieve their goals |

### Workflow

1. **Start with plan reference**
   ```bash
   /majestic:build-task GH-123
   ```

2. **Agent implements iteratively**
   - Writes code following the plan
   - Runs tests, fixes failures
   - Checks linting, fixes violations
   - Continues until feature works

3. **Human reviews progress**
   - Agent reports completion
   - Human verifies against requirements
   - Request adjustments if needed

### Coder Skills by Framework

| Framework | Skill | Focus |
|-----------|-------|-------|
| Rails | `dhh-coder`, `ruby-coder` | Rails conventions, Ruby idioms |
| Python | `python-coder`, `fastapi-coder` | Modern Python patterns |
| React | `react-coder` | Component patterns, hooks |
| Generic | `frontend-design` | UI/UX implementation |

---

## 3. Assess

**Goal:** Multi-angle review covering security, performance, simplicity, and project conventions.

### Why Multi-Angle Review?

- Single reviewers have blind spots
- Security issues hide in business logic
- Performance problems emerge at scale
- Simplicity prevents future maintenance burden

### Key Tools

| Tool | Purpose |
|------|---------|
| `/majestic:code-review` | Orchestrate review based on tech stack |
| `quality-gate` agent | Run parallel reviewers, aggregate findings |
| `security-review` agent | OWASP Top 10, secrets, vulnerabilities |
| `simplicity-reviewer` agent | Identify overengineering and complexity |
| `project-topics-reviewer` agent | Check custom project conventions |

### Available Reviewers

| Reviewer | Focus Area |
|----------|------------|
| `security-review` | Vulnerabilities, secrets, OWASP |
| `test-reviewer` | Coverage, quality, edge cases |
| `simplicity-reviewer` | Complexity, YAGNI violations |
| `performance-reviewer` | N+1 queries, slow operations |
| `pragmatic-rails-reviewer` | Rails conventions (Rails projects) |
| `data-integrity-reviewer` | Migration safety, constraints |
| `project-topics-reviewer` | Custom rules from `review_topics_path` |

### Workflow

1. **Run code review**
   ```bash
   /majestic:code-review
   ```

2. **Review findings by severity**
   - 🔴 Critical: Must fix before merge
   - 🟠 Warning: Should fix, blocking
   - 🟡 Info: Consider fixing

3. **Address findings**
   - Agent can fix most issues automatically
   - Human decides on trade-off questions

4. **Re-run until clean**
   - Iterate until quality gate passes

### Configuring Reviewers

In `.agents.yml`:

```yaml
toolbox:
  quality_gate:
    reviewers:
      - majestic-engineer:qa:security-review
      - majestic-rails:review:pragmatic-rails-reviewer
      - majestic-engineer:qa:test-reviewer
      - majestic-engineer:qa:simplicity-reviewer
      - majestic-engineer:review:project-topics-reviewer
```

### Multi-Model Review (Second Opinions)

When stuck or uncertain, get a fresh perspective from a different model:

| Tool | Purpose |
|------|---------|
| `/majestic-llm:consult` | Quick architecture question to external LLM |
| `codex-code-reviewer` agent | Code review from OpenAI Codex |
| `gemini-code-reviewer` agent | Code review from Google Gemini |
| `codex-architect` agent | Architecture consultation from Codex |

**When to use:**
- Significant architectural decisions
- Code that feels over-engineered but you're not sure
- Security-sensitive changes needing validation
- When primary model keeps making the same mistake

```bash
# Get Codex opinion on architecture
agent majestic-llm:consult:codex-architect "Review the auth system design"

# Get Gemini code review
agent majestic-llm:review:gemini-code-reviewer
```

**Rule:** If you can't explain code the AI generated, ask a different model to explain or rewrite it until it's simple enough to own.

---

## 4. Reflect

**Goal:** Analyze session patterns and capture lessons so future agents never repeat mistakes.

### Why Reflect?

- Patterns emerge across sessions
- Corrections indicate missing guidance
- Captured lessons compound over time
- Future agents start smarter

### Key Tools

| Tool | Purpose |
|------|---------|
| `/majestic-tools:insight:reflect` | Auto-discover lessons from conversation |
| `/majestic:add-lesson` | Manually capture a specific lesson |
| `project-topics-reviewer` | Enforce captured lessons during reviews |

### Two Reflection Approaches

#### Automatic: `/majestic-tools:insight:reflect`

Analyzes the entire conversation to find:
- Corrections you made to Claude's output
- Patterns that repeated multiple times
- Preferences that emerged during work
- Gaps in AGENTS.md that caused issues

Output: Proposed additions to AGENTS.md with reasoning.

#### Manual: `/majestic:add-lesson`

When you know a specific lesson to capture:
- Quick, targeted addition
- Goes to `review_topics_path` file
- Checked during every code review

### Workflow

1. **End of session, run reflect**
   ```bash
   /majestic-tools:insight:reflect
   ```

2. **Review suggested improvements**
   - Each has reasoning based on conversation
   - Approve relevant ones

3. **Lessons are persisted**
   - AGENTS.md for general guidance
   - Review topics for code review checks

4. **Future sessions benefit**
   - Agents read AGENTS.md at start
   - Code reviews check lessons automatically

### Example Captured Lessons

```markdown
### Security
- Always sanitize user input before SQL interpolation
- Never log sensitive fields (password, token, ssn)

### Performance
- Use `includes()` for any association accessed in loops
- Paginate all list endpoints, default 25 items

### Conventions
- Controllers max 5 public methods
- Service objects for multi-model operations
```

---

## The Compounding Effect

```
Session 1: Build feature, learn 3 lessons
Session 2: Start with 3 lessons, learn 2 more
Session 3: Start with 5 lessons, learn 2 more
...
Session N: Agents start with accumulated wisdom
```

Each session:
- Builds on previous lessons
- Catches issues earlier (in Plan, not Assess)
- Spends less time on repeated mistakes
- Produces higher quality faster

---

## Quick Reference

### Commands

| Command | Step | Purpose |
|---------|------|---------|
| `/majestic:prd` | Spec | Generate PRD from requirements |
| `/majestic:prd --guided` | Spec | Interactive discovery mode |
| `/majestic:blueprint [desc]` | Plan | Create implementation blueprint |
| `/majestic:build-task [ref]` | Work | Implement from task |
| `/majestic:code-review` | Assess | Multi-angle review (auto-detects tech stack) |
| `/majestic:quality-gate` | Assess | Run parallel reviewers with tech-stack awareness |
| `/majestic-llm:consult` | Assess | Get second opinion from external LLM |
| `/majestic:pr-review` | Assess | Resolve CI failures and PR comments |
| `/majestic-tools:insight:reflect` | Reflect | Auto-discover lessons |
| `/majestic:add-lesson` | Reflect | Manual lesson capture |

### Configuration

```yaml
# .agents.yml
tech_stack: rails
review_topics_path: docs/agents/review-topics.md

toolbox:
  quality_gate:
    reviewers:
      - majestic-engineer:qa:security-review
      - majestic-rails:review:pragmatic-rails-reviewer
      - majestic-engineer:qa:test-reviewer
      - majestic-engineer:review:project-topics-reviewer
```

### Files

| File | Purpose |
|------|---------|
| `AGENTS.md` | Human-readable guidance for Claude |
| `.agents.yml` | Machine-readable config |
| `docs/agents/review-topics.md` | Captured lessons for review |
| `docs/plans/*.md` | Implementation plans |

---

## CI & Git Guardrails

These practices apply across all steps:

### Branch Discipline

- **Short branches per feature/task** - One task = one branch
- **Worktrees for parallel work** - Keep main clean while experimenting
- **Clear commit messages** - Explain *why*, not just *what*

```bash
# Use git worktrees for isolation
/majestic:build-task GH-42  # Auto-creates worktree if configured
```

### CI Feedback Loop

1. **Wire CI to every branch/PR** - Tests and linters run automatically
2. **Paste failures back to AI** - "Fix to green" with actual error output
3. **Iterate until clean** - Don't merge red

```bash
# Resolve CI failures
/majestic:pr-review  # Fetches CI logs, implements fixes
```

### The Cardinal Rule

> **Never merge code you cannot explain.**

If AI generates something unclear:
1. Ask it to add comments explaining the logic
2. Ask a different model to explain it
3. Ask it to rewrite simpler

If you still can't explain it → don't ship it.

### Test-First Design

- **Tests are part of the spec** - Every task should have associated tests
- **Use AI to design tests** - Edge cases, failure modes, integration points
- **Run tests after each chunk** - Not just at the end

```bash
# Create tests first
agent majestic-engineer:qa:test-create "Test user authentication flow"
```

---

## Context Management

Make AI dramatically better by providing the right context:

### Essential Context Files

| File | What to Include |
|------|-----------------|
| `AGENTS.md` | Project conventions, architecture, banned patterns |
| `.agents.yml` | Machine config: tech stack, workflows, review topics |
| `~/.claude/CLAUDE.md` | Personal rules applied to ALL projects |
| `docs/adr/*.md` | Architecture Decision Records |

### Before Starting Work

1. **Load relevant context**
   - AI should read AGENTS.md (automatic with `/majestic:init`)
   - Reference specific ADRs for relevant decisions
   - Point to example code: "Follow the pattern in `app/services/payment_service.rb`"

2. **State constraints explicitly**
   - What's in scope / out of scope
   - Performance requirements
   - Security considerations

3. **Provide examples**
   - One or two canonical examples to mimic
   - Anti-patterns to avoid

### The Context Rule

In every prompt, include:
- **Goal** - What you're trying to achieve
- **Constraints** - Limits and requirements
- **Scope** - What's in, what's out
- **Examples** - Patterns to follow

See [[Global-CLAUDE-MD]] for personal rules and [[agents-yml-configuration]] for project config.

---

## Related

- [[Multi-Agent-Workflows]] - Orchestration patterns like Architecture Council, Red Team, and Draft-Critique-Refine
- [[majestic-experts]] - Expert panel discussions with 22 thought leaders
- [[majestic-llm]] - Multi-LLM coordination for second opinions
