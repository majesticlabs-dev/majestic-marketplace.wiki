# Workflow Guide: Plan → Work → Assess → Reflect

Engineers don't type code anymore. They orchestrate agents.

## The Shift

- **Coding is no longer the bottleneck** - AI writes code faster than humans
- **Planning and review matter more** - Quality comes from process, not typing speed
- **Each feature compounds** - Lessons learned make future work easier

## The 4-Step Loop

```
┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐
│  PLAN   │ ──▶ │  WORK   │ ──▶ │ ASSESS  │ ──▶ │ REFLECT │
└─────────┘     └─────────┘     └─────────┘     └─────────┘
     ▲                                               │
     └───────────────────────────────────────────────┘
                    (lessons feed back)
```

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
| `/majestic:plan` | Transform feature descriptions into structured implementation plans |
| `architect` agent | Design implementation approaches with trade-off analysis |
| `best-practices-researcher` agent | Research external documentation and patterns |
| `docs-researcher` agent | Fetch up-to-date library documentation |

### Workflow

1. **Start with `/majestic:plan [description]`**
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
/majestic:plan Add user authentication with OAuth2 support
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
| `/majestic:plan [desc]` | Plan | Create implementation plan |
| `/majestic:build-task [ref]` | Work | Implement from task |
| `/majestic:code-review` | Assess | Multi-angle review (auto-detects tech stack) |
| `/majestic:quality-gate` | Assess | Run parallel reviewers with tech-stack awareness |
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
