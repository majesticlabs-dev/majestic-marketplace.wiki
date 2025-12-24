# .agents.yml Configuration

Machine-readable project configuration for Claude Code commands and agents.

## Overview

`.agents.yml` is the central configuration file that stores project-specific settings. Commands like `/majestic:code-review`, `/majestic:build-task`, and `/git:create-pr` read this file automatically.

### Why YAML?

| Benefit | Description |
|---------|-------------|
| **Machine-readable** | Easy parsing with `grep` and `awk` |
| **Cross-shell compatible** | Works in bash, zsh, and scripts |
| **Single source of truth** | Config in one place, referenced everywhere |
| **Human-editable** | Simple to update manually |

### Architecture

```
Project Root/
├── AGENTS.md          # Human-readable guidance (WHAT/WHY/HOW)
├── .agents.yml        # Machine-readable config (team/project)
├── .agents.local.yml  # Personal overrides (not tracked in git)
└── CLAUDE.md          # Symlink to AGENTS.md
```

**AGENTS.md** should reference the config file:

```markdown
# Project Name

Load config: @.agents.yml
```

## Quick Start

### Generate Automatically

```bash
/majestic:init
```

This interactively gathers your preferences and creates `.agents.yml`.

### Manual Creation

Create `.agents.yml` in your project root:

```yaml
# .agents.yml - Project configuration for Claude Code commands
config_version: 1.1
default_branch: main
tech_stack: rails
app_status: development
task_management: github
workflow_labels:
  - backlog
  - in-progress
  - ready-for-review
  - done
workflow: worktrees
branch_naming: type/issue-desc
review_topics_path: docs/agents/review-topics.md
```

## Configuration Reference

### Core Fields

| Field | Description | Values | Default |
|-------|-------------|--------|---------|
| `config_version` | Schema version for update detection | version number (e.g., 1.1) | (none) |
| `default_branch` | Main branch for git operations | branch name | `main` |
| `tech_stack` | Primary technology stack | `rails` \| `python` \| `node` \| `generic` | `generic` |
| `app_status` | Application lifecycle stage | `development` \| `production` | `development` |
| `task_management` | Task tracking system | `github` \| `linear` \| `beads` \| `file` \| `none` | `none` |
| `workflow_labels` | GitHub issue workflow states | list of labels | `[backlog, in-progress, ready-for-review, done]` |
| `workflow` | Feature development workflow | `worktrees` \| `branches` | `branches` |
| `branch_naming` | Branch naming convention | see below | `feature/desc` |
| `review_topics_path` | Path to custom review topics | file path | (none) |
| `session.ledger` | Enable session state checkpointing | `true` \| `false` | `false` |
| `session.ledger_path` | Path to session ledger file | file path | `.session_ledger.md` |
| `browser.type` | Browser for web-browser skill | `chrome` \| `brave` \| `edge` | `chrome` |
| `browser.debug_port` | CDP port for browser control | port number | `9222` |

#### Branch Naming Conventions

| Value | Pattern | Example |
|-------|---------|---------|
| `feature/desc` | `feature/{description}` | `feature/add-auth` |
| `issue-desc` | `{issue#}-{description}` | `42-add-auth` |
| `type/issue-desc` | `{type}/{issue#}-{description}` | `feat/42-add-auth` |
| `user/desc` | `{username}/{description}` | `david/add-auth` |

### Rails-Specific Fields

| Field | Description | Values | Default |
|-------|-------------|--------|---------|
| `ruby_version` | Ruby version | version string | auto-detected |
| `rails_version` | Rails version | version string | auto-detected |
| `database` | Database type | `sqlite` \| `postgres` \| `mysql` | `sqlite` |
| `frontend` | Frontend approach | `hotwire` \| `inertia` \| `api-only` | `hotwire` |
| `css` | CSS framework | `tailwind` \| `bootstrap` \| `none` | `tailwind` |
| `assets` | Asset pipeline | `propshaft` \| `sprockets` | `propshaft` |
| `js` | JavaScript strategy | `importmap` \| `esbuild` \| `vite` | `importmap` |
| `deployment` | Deployment tool | `kamal` \| `fly` \| `heroku` \| `render` | (none) |
| `extras` | Rails 8 Solid gems | list of gems | (none) |

### Python-Specific Fields

| Field | Description | Values | Default |
|-------|-------------|--------|---------|
| `python_version` | Python version | version string | auto-detected |
| `framework` | Web framework | `fastapi` \| `django` \| `flask` \| `none` | auto-detected |
| `package_manager` | Package manager | `uv` \| `poetry` \| `pip` | `pip` |
| `database` | Database type | `postgres` \| `sqlite` \| `none` | `postgres` |

### Node-Specific Fields

| Field | Description | Values | Default |
|-------|-------------|--------|---------|
| `node_version` | Node.js version | version string | auto-detected |
| `framework` | Framework | `nextjs` \| `react` \| `vue` \| `nuxt` \| `svelte` \| `express` \| `fastify` \| `none` | auto-detected |
| `package_manager` | Package manager | `pnpm` \| `npm` \| `yarn` \| `bun` | `npm` |
| `typescript` | TypeScript enabled | `true` \| `false` | auto-detected |
| `styling` | CSS approach | `tailwind` \| `css-modules` \| `styled-components` \| `sass` \| `none` | `tailwind` |
| `testing` | Testing framework | `vitest` \| `jest` \| `playwright` \| `cypress` \| `none` | (none) |
| `deployment` | Deployment platform | `vercel` \| `cloudflare` \| `netlify` \| `railway` \| `none` | (none) |

### Toolbox Configuration

The toolbox system enables **stack-specific tool selection** for workflows like `/majestic:build-task` and `/majestic:quality-gate`. These settings override plugin defaults.

#### Build Task Options

| Field | Description | Default |
|-------|-------------|---------|
| `toolbox.build_task.coding_styles` | Skills to apply during coding | (plugin defaults) |
| `toolbox.build_task.executor.build_agent` | Agent for implementation | `general-purpose` |
| `toolbox.build_task.executor.fix_agent` | Agent for fixes | `general-purpose` |

**Coding styles** are skills (not agents) invoked before building to influence code style.

| Skill | Plugin | Description |
|-------|--------|-------------|
| `dhh-coder` | majestic-rails | DHH's 37signals Ruby/Rails philosophy |
| `tdd-workflow` | majestic-engineer | Test-driven development patterns |
| `frontend-design` | majestic-engineer | Frontend component design |

#### Quality Gate Options

| Field | Description | Default |
|-------|-------------|---------|
| `toolbox.quality_gate.reviewers` | List of reviewer agents | (tech-stack defaults) |

**Behavior:** When configured, the list **completely overrides** the default reviewers. Omit to use tech-stack defaults.

| Reviewer | Plugin | Description |
|----------|--------|-------------|
| `security-review` | majestic-engineer | OWASP Top 10, secrets, vulnerabilities |
| `test-reviewer` | majestic-engineer | Test coverage, quality, edge cases |
| `project-topics-reviewer` | majestic-engineer | Custom rules from review_topics_path |
| `simplicity-reviewer` | majestic-engineer | Complexity and overengineering |
| `pragmatic-rails-reviewer` | majestic-rails | Rails conventions, thin controllers |
| `performance-reviewer` | majestic-rails | N+1 queries, slow operations |
| `data-integrity-reviewer` | majestic-rails | Migration safety, constraints |
| `dhh-code-reviewer` | majestic-rails | DHH's strict Rails philosophy |
| `python-reviewer` | majestic-python | Python conventions and idioms |
| `react-reviewer` | majestic-react | React best practices, hooks, a11y |
| `codex-reviewer` | majestic-tools | External LLM (OpenAI Codex) |
| `gemini-reviewer` | majestic-tools | External LLM (Google Gemini) |

#### Complete Toolbox Example

```yaml
toolbox:
  build_task:
    coding_styles:
      - majestic-rails:dhh-coder
      - majestic-engineer:tdd-workflow
  quality_gate:
    reviewers:
      - majestic-engineer:qa:security-review
      - majestic-rails:review:pragmatic-rails-reviewer
      - majestic-rails:review:performance-reviewer
      - majestic-engineer:review:project-topics-reviewer
```

## Complete Examples

### Rails Project

```yaml
# .agents.yml
config_version: 1.1
default_branch: main
app_status: development

# Tech Stack
tech_stack: rails
ruby_version: "3.4.1"
rails_version: "8.0"
database: postgres
frontend: hotwire
css: tailwind
assets: propshaft
js: importmap
deployment: kamal
extras:
  - solid_cache
  - solid_queue
  - solid_cable

# Workflow
task_management: github
workflow_labels:
  - backlog
  - in-progress
  - ready-for-review
  - done
workflow: worktrees
branch_naming: type/issue-desc
review_topics_path: docs/agents/review-topics.md

# Browser (optional - for web-browser skill)
# browser:
#   type: brave
#   debug_port: 9222

# Toolbox (optional - uses plugin defaults if omitted)
toolbox:
  build_task:
    coding_styles:
      - majestic-rails:dhh-coder
  quality_gate:
    reviewers:
      - majestic-engineer:qa:security-review
      - majestic-rails:review:pragmatic-rails-reviewer
      - majestic-rails:review:performance-reviewer
      - majestic-engineer:review:project-topics-reviewer
```

### Python Project

```yaml
# .agents.yml
config_version: 1.1
default_branch: main
app_status: development

# Tech Stack
tech_stack: python
python_version: "3.12"
framework: fastapi
package_manager: uv
database: postgres

# Workflow
task_management: linear
workflow_labels:
  - backlog
  - in-progress
  - ready-for-review
  - done
workflow: branches
branch_naming: issue-desc

# Toolbox (optional - uses plugin defaults if omitted)
toolbox:
  quality_gate:
    reviewers:
      - majestic-engineer:qa:security-review
      - majestic-python:python-reviewer
      - majestic-engineer:qa:test-reviewer
      - majestic-engineer:review:project-topics-reviewer
```

### Node/Next.js Project

```yaml
# .agents.yml
config_version: 1.1
default_branch: main
app_status: production

# Tech Stack
tech_stack: node
node_version: "22"
framework: nextjs
package_manager: pnpm
typescript: true
styling: tailwind
testing: vitest
deployment: vercel

# Workflow
task_management: github
workflow_labels:
  - backlog
  - in-progress
  - ready-for-review
  - done
workflow: worktrees
branch_naming: type/issue-desc

# Toolbox (optional - uses plugin defaults if omitted)
toolbox:
  quality_gate:
    reviewers:
      - majestic-engineer:qa:security-review
      - majestic-react:react-reviewer
      - majestic-engineer:qa:test-reviewer
      - majestic-engineer:review:project-topics-reviewer
```

## Local Overrides (.agents.local.yml)

For personal preferences that shouldn't be tracked in git, create `.agents.local.yml`:

```yaml
# .agents.local.yml - Personal overrides (not tracked in git)
workflow: worktrees          # Override team's default branch workflow
branch_naming: user/desc     # Personal branch naming preference

# Browser preference (for web-browser skill)
browser:
  type: brave                # Your preferred browser

# Override toolbox settings (replaces team list entirely):
# toolbox:
#   quality_gate:
#     reviewers:
#       - majestic-engineer:qa:security-review
#       - majestic-engineer:qa:simplicity-reviewer
```

### Merge Behavior

| Priority | Source | Description |
|----------|--------|-------------|
| 1 (highest) | `.agents.local.yml` | Personal overrides |
| 2 | `.agents.yml` | Team/project config |
| 3 (lowest) | Hardcoded defaults | Fallback values |

**Key behaviors:**
- Local values override team values key-by-key (deep merge)
- If both files have same key, local wins
- For nested sections (`toolbox`, `toolbox.build_task`, `toolbox.quality_gate`), local replaces entire section
- If `AGENTS_CONFIG` env var is set, local file is ignored

### Creating Local Config

**Option 1:** Via init command (when `.agents.yml` is tracked):

```bash
/majestic:init
# Answer "Yes" to "Do you want personal config overrides?"
```

**Option 2:** Manual creation:

```bash
# Create the file
cat > .agents.local.yml << 'EOF'
# .agents.local.yml - Personal overrides (not tracked in git)
workflow: worktrees
branch_naming: user/desc
EOF

# Add to .gitignore
echo ".agents.local.yml" >> .gitignore
```

## Config Versioning

The `config_version` field tracks schema updates. When the marketplace adds new configuration options, the version is bumped.

### Auto-Migration

The `config-reader` agent **automatically migrates** outdated configs when invoked:

1. Detects missing or outdated `config_version`
2. Adds missing fields with sensible defaults
3. Updates `config_version` to latest
4. Reports what was changed

**When migration happens:**
- Any command using `config-reader` (most majestic-engineer workflows)
- Examples: `/majestic:build-task`, `/majestic:quality-gate`, `/majestic:code-review`

**Migration output:**
```
✅ Config migrated to version 1.1
   - Added: config_version
   - Added: workflow_labels
```

### Version Changelog

| Version | New Fields | Notes |
|---------|------------|-------|
| 1.1 | `workflow_labels` | GitHub issue workflow states |
| 1.0 | (initial) | Base schema |

### Version Status

| Status | Meaning |
|--------|---------|
| **up to date** | Your config matches the current schema |
| **migrated** | Config was auto-updated to latest version |

### Checking Your Version

The `config-reader` agent reports version status when reading full config:

```
## Version Status
- Config version: 1.1
- Latest version: 1.1
- Status: up to date
```

## Reading Config in Scripts

```bash
# Config reader with local override support
config_get() {
  local key="$1" val=""
  if [ -z "${AGENTS_CONFIG:-}" ]; then
    val=$(grep "^${key}:" .agents.local.yml 2>/dev/null | head -1 | awk '{print $2}')
    [ -z "$val" ] && val=$(grep "^${key}:" .agents.yml 2>/dev/null | head -1 | awk '{print $2}')
  else
    val=$(grep "^${key}:" "$AGENTS_CONFIG" 2>/dev/null | head -1 | awk '{print $2}')
  fi
  echo "$val"
}

TECH=$(config_get tech_stack)
TECH=${TECH:-generic}

# Check boolean-like values
if grep -q "app_status: production" "${AGENTS_CONFIG:-.agents.yml}" 2>/dev/null; then
  echo "Production mode - backward compatibility required"
fi
```

## Custom Config Path

Override the config filename with `AGENTS_CONFIG`:

```bash
export AGENTS_CONFIG=".my-config.yml"
```

## Commands Using This Config

| Command | Config Fields Used |
|---------|--------------------|
| `/majestic:code-review` | `tech_stack`, `app_status`, `review_topics_path` |
| `/majestic:quality-gate` | `tech_stack`, `app_status`, `review_topics_path`, `toolbox.quality_gate.reviewers` |
| `/majestic:build-task` | `task_management`, `workflow`, `branch_naming`, `toolbox.build_task.coding_styles` |
| `/git:create-pr` | `default_branch` |
| `/git:commit` | `branch_naming` |
| `/majestic:debug` | `tech_stack` |

## Agents Using This Config

| Agent | Config Fields Used |
|-------|--------------------|
| `config-reader` | `config_version` (version check), all fields (merge) |
| `quality-gate` | `tech_stack`, `app_status`, `review_topics_path`, `toolbox.quality_gate.reviewers` |
| `session-checkpoint` | `session.ledger`, `session.ledger_path` |
| `toolbox-resolver` | `tech_stack`, `toolbox.build_task`, `toolbox.quality_gate` |
| `workspace-setup` | `workflow`, `branch_naming` |
| `task-fetcher` | `task_management` |
| `task-status-updater` | `task_management`, `workflow_labels` |

---

[[Home]] | [[majestic-engineer]] | [[Getting-Started]]
