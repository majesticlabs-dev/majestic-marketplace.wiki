# majestic-rails

Ruby on Rails development tools. Includes 11 specialized agents, 3 commands, and 26 skills.

> **v3.12.1** (2026-01-02): Removed project attributions from `dhh-coder` skill for LLM content rule compliance.

## Installation

```bash
claude /plugin install majestic-rails
```

## Recommended Workflow

| Step | Tool | Purpose |
|------|------|---------|
| 1 | `/majestic:blueprint` | Research and create blueprint (from majestic-engineer) |
| 2 | `/rails:build` | Implement the plan |
| 3 | `/majestic:code-review` | Smart multi-agent code review (auto-detects Rails) |

## Quick Reference

| I want to... | Use this |
|--------------|----------|
| Plan a new feature | `/majestic:blueprint "feature"` |
| Build from a plan | `/rails:build docs/plans/feature.md` |
| Review code changes | `/majestic:code-review` |
| Debug Rails issues | `agent rails-debugger` |
| Fix Rubocop violations | `agent rubocop-fixer` |
| Optimize database queries | `agent database-optimizer` |
| Build Hotwire components | `agent hotwire-coder` |
| Research a gem | `agent gem-research` |
| DHH-style code review | `agent dhh-code-reviewer` |

## Agents

### admin
| Agent | Description |
|-------|-------------|
| `avo-coder` | Build Avo admin interfaces |

### core
| Agent | Description |
|-------|-------------|
| `action-mailer-coder` | Create emails with parameterized mailers |
| `action-policy-coder` | Authorization with ActionPolicy |
| `active-job-coder` | Create background jobs with Rails 8 conventions |
| `database-admin` | Database operations, backups, monitoring |
| `database-optimizer` | Advanced query optimization, EXPLAIN analysis |
| `graphql-architect` | Design GraphQL schemas using graphql-ruby |
| `lint` | Run rubocop, erblint, and brakeman |
| `rails-debugger` | Debug Rails issues |
| `rails-refactorer` | Refactor following Sandi Metz rules |
| `rubocop-fixer` | Fix Rubocop violations |
| `solid-cache-coder` | Configure Solid Cache (Rails 8) |
| `solid-queue-coder` | Configure Solid Queue (Rails 8) |

### frontend
| Agent | Description |
|-------|-------------|
| `hotwire-coder` | Build Turbo Drive, Frames, Streams |
| `stimulus-coder` | Create Stimulus controllers |
| `tailwind-coder` | Apply Tailwind CSS styling |

### research
| Agent | Description |
|-------|-------------|
| `gem-research` | Ruby gem evaluation and guidance |

### review
| Agent | Description |
|-------|-------------|
| `data-integrity-reviewer` | Review migrations, constraints, transactions |
| `dhh-code-reviewer` | Review following DHH's conventions |
| `performance-reviewer` | Analyze for performance issues |
| `pragmatic-rails-reviewer` | Review for quality and regressions |
| `simplicity-reviewer` | Simplify code, detect anti-patterns |

## Commands

### gemfile
| Command | Description |
|---------|-------------|
| `gemfile:organize` | Organize Gemfile with categories |
| `gemfile:upgrade` | Upgrade gems safely with changelog review |

### workflows
| Command | Description |
|---------|-------------|
| `/rails:build` | Execute work plans efficiently |

> **Note:** For code review, use `/majestic:code-review` from majestic-engineer (auto-detects Rails).

## Skills

| Skill | Description |
|-------|-------------|
| `business-logic-coder` | ActiveInteraction and AASM state machines |
| `dhh-coder` | Code following DHH's standards |
| `gem-builder` | Build production-quality Ruby gems |
| `inertia-coder` | Build SPAs with Inertia.js + Rails |
| `minitest-coder` | Write Minitest tests |
| `rspec-coder` | Write comprehensive RSpec tests |
| `ruby-coder` | Write Ruby 3.x following Sandi Metz rules |
| `store-model-coder` | Wrap JSON columns with store_model |
| `viewcomponent-coder` | Build UIs with ViewComponent |

## Usage Examples

```bash
# Build from a plan
/rails:build docs/plans/add-user-authentication.md

# Code review (auto-detects Rails)
/majestic:code-review              # Review current branch vs main
/majestic:code-review #123         # Review PR #123
/majestic:code-review --staged     # Review staged changes

# Gemfile management
/majestic-rails:gemfile:organize
/majestic-rails:gemfile:upgrade rails

# Debug an issue
agent majestic-rails:rails-debugger "Investigate why user registration is failing"

# Research a gem
agent majestic-rails:research:gem-research "Evaluate devise vs rodauth"
```

[[Home]] | [[Getting-Started]] | [[majestic-engineer]]
