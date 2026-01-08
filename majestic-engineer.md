# majestic-engineer

Language-agnostic engineering workflows. Includes 30 specialized agents, 23 commands, and 18 skills.

## Installation

```bash
claude /plugin install majestic-engineer
```

## Quick Start

After installing, initialize your project:

```bash
/majestic:init
```

This creates:
- **AGENTS.md** - Human-readable guidance for Claude
- **[[agents-yml-configuration]]** - Machine-readable config for commands
- **CLAUDE.md** - Symlink to AGENTS.md

## Recommended Workflows

### PRD vs Blueprint

| Aspect | `/majestic:prd` | `/majestic:blueprint` |
|--------|-----------------|----------------------|
| **Purpose** | Define WHAT to build & WHY | Define HOW to build it |
| **Output** | `docs/prd/prd-[name].md` | `docs/plans/[timestamp]_[name].md` |
| **Audience** | Stakeholders, PMs, leadership | Developers implementing the feature |
| **Focus** | Problem, users, features, metrics | Architecture, files, tasks, dependencies |

**When to use each:**

| Situation | Use |
|-----------|-----|
| New product/major feature, need stakeholder alignment | PRD first → Blueprint → build-task |
| Clear feature, just need implementation plan | Blueprint → build-task |
| Bug fix or small improvement | Blueprint → build-task |
| Fuzzy idea, need discovery | PRD with `--guided` flag |

---

### PRD-First (New Products/Features)

| When | Use | Purpose |
|------|-----|---------|
| **Clear idea** | `/majestic:prd` | Batch questions → generate PRD → architect designs |
| **Fuzzy idea** | `/majestic:prd --guided` | Interactive one-at-a-time discovery → then generates PRD |

### Blueprint-First (Features/Bugs/Improvements)

| Command | Purpose |
|---------|---------|
| `/majestic:blueprint` | Create blueprint → plan-review validates |
| `/majestic:build-task` | Build → test → review → ship (autonomous) |

### Build Task Usage

```bash
/majestic:build-task #42          # GitHub Issue
/majestic:build-task PROJ-123     # Beads task
/majestic:build-task LIN-456      # Linear issue
```

### Build Task Workflow

The autonomous workflow follows this order:

```
Fetch → Claim → Workspace → Research? → Plan → Build → Slop Remover
                                                            ↓
Ship ← Quality Gate ← Verify ←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←┘
  ↓         ↓           ↓
Done    Fix Loop ←←←←←←←┘
```

**Key insight:** Verification runs BEFORE quality review. No point reviewing code that doesn't work.

| Step | Agent | Purpose |
|------|-------|---------|
| Verify | `always-works-verifier` | Build passes? Tests pass? |
| Quality Gate | `quality-gate` | Code conventions, security, performance |
| Fix Loop | `general-purpose` | Address failures, re-verify |

## Quick Reference

| I want to... | Use this |
|--------------|----------|
| Plan a feature or bug fix | `/majestic:blueprint` |
| Analyze a spec for gaps | `agent spec-reviewer` |
| Define what to build (requirements) | `/majestic:prd` |
| Design how to build it (architecture) | `agent architect` |
| Plan a refactoring effort | `agent refactor-plan` |
| Review a plan before implementing | `agent plan-review` |

## Agents

### design
| Agent | Description |
|-------|-------------|
| `ui-ux-designer` | Iterative UI/UX refinement through screenshots |

### plan
| Agent | Description |
|-------|-------------|
| `architect` | Design non-trivial features, system architecture |
| `plan-review` | Thorough review of development plans |
| `refactor-plan` | Analyze code and create refactoring plans |
| `spec-reviewer` | Analyze specs for gaps and missing requirements |

### qa
| Agent | Description |
|-------|-------------|
| `security-review` | OWASP Top 10 scanning, secrets detection |
| `slop-remover` | Remove AI-generated code slop |
| `test-create` | Automated test creation (RSpec, Minitest, Jest) |
| `test-reviewer` | Review test quality and coverage |
| `visual-validator` | Verify UI changes through visual analysis |

### research
| Agent | Description |
|-------|-------------|
| `best-practices-researcher` | Research best practices with citations |
| `docs-architect` | Create technical documentation |
| `docs-researcher` | Fetch and summarize library documentation |
| `git-researcher` | Analyze git history and contributor expertise |
| `repo-analyst` | Repository onboarding and analysis |
| `web-research` | Internet research for debugging |

### workflow
| Agent | Description |
|-------|-------------|
| `always-works-verifier` | Verify implementations work |
| `github-resolver` | Resolve CI failures and PR comments |
| `quality-gate` | Orchestrate parallel code review |
| `session-checkpoint` | Save session state to ledger file (config-gated) |
| `ship` | Complete shipping workflow |
| `task-fetcher` | Fetch tasks from any backend |
| `task-status-updater` | Update task status |
| `workspace-setup` | Create branch or worktree |

## Commands

### git
| Command | Description |
|---------|-------------|
| `git:changelog` | Create changelogs from recent merges. Use `weekly-summary` for business-friendly stakeholder updates |
| `git:code-story` | Generate narrative of repo history |
| `git:commit` | Create commit with proper formatting |
| `git:create-pr` | Create a pull request |
| `git:pr-review` | Address PR review comments |

### session
| Command | Description |
|---------|-------------|
| `session:handoff` | Create handoff plan for new session |
| `session:ledger-clear` | Clear the session ledger file |
| `session:pickup` | Resume from previous handoff |
| `session:smart-compact` | Generate optimized `/compact` command |

### tasks
| Command | Description |
|---------|-------------|
| `tasks:new` | Manage backlog items across systems |

### workflows
| Command | Description |
|---------|-------------|
| `workflows:build-task` | Autonomous task implementation |
| `workflows:code-review` | Auto-detect tech stack and run appropriate code review |
| `workflows:debug` | Debug errors and failures |
| `workflows:init` | Initialize AGENTS.md and [[agents-yml-configuration|.agents.yml]] |
| `workflows:blueprint` | Transform descriptions into blueprints |
| `workflows:prd` | Create PRD. Use `--guided` for interactive discovery |
| `workflows:quality-gate` | Run quality gate checks with tech stack-aware reviewers |
| `workflows:question` | Answer questions without coding |
| `workflows:ship-it` | Complete checkout workflow |

## Skills

| Skill | Description |
|-------|-------------|
| `ast-grep-searching` | Structural code search and AST matching |
| `backlog-manager` | Manage project backlogs |
| `check-ci` | Monitor PR CI checks |
| `create-adr` | Create Architecture Decision Records |
| `fix-reporter` | Capture solved problems as documentation |
| `frontend-design` | Distinctive frontend interfaces with motion patterns and landing page design |
| `git-worktree` | Manage git worktrees |
| `hierarchical-agents` | Generate AGENTS.md structure |
| `mermaid-builder` | Create Mermaid diagrams |
| `pr-screenshot-docs` | Document UI changes with screenshots |
| `ripgrep-search` | Fast code searching with ripgrep |
| `tdd-workflow` | Test-driven development cycle |

## Usage Examples

```bash
# Create a PRD for a new feature
/majestic-engineer:workflows:prd "Mobile app for tracking fitness goals"

# Design implementation based on PRD
agent majestic-engineer:plan:architect "Design user authentication system"

# Create commit and PR
/majestic-engineer:git:commit
/majestic-engineer:git:create-pr
```

## Configuration

Commands read project settings from [[agents-yml-configuration|.agents.yml]]. Key fields:

| Field | Used By |
|-------|---------|
| `tech_stack` | `quality-gate`, `code-review`, `debug` |
| `task_management` | `build-task`, `task-fetcher`, `tasks:new` |
| `workflow` | `workspace-setup`, `build-task` |
| `branch_naming` | `workspace-setup`, `create-pr` |
| `review_topics_path` | `quality-gate`, `code-review` |

See [[agents-yml-configuration]] for full reference.

---

[[Home]] | [[Getting-Started]] | [[agents-yml-configuration]]
