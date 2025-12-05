# Getting Started

## Prerequisites

- [Claude Code](https://claude.ai/code) installed
- Terminal access to `claude` command

## Step 0: Recommended Settings

Add to `~/.claude/settings.json`:

```json
{
  "includeCoAuthoredBy": false
}
```

This removes "Co-authored-by: Claude" from commit messages.

## Step 1: Add the Marketplace

```bash
claude /plugin marketplace add https://github.com/majesticlabs-dev/majestic-marketplace
```

## Step 2: Install Plugins

```bash
claude /plugin install majestic-engineer    # Core engineering (any stack)
claude /plugin install majestic-rails       # Ruby on Rails
claude /plugin install majestic-python      # Python
claude /plugin install majestic-react       # React/TypeScript
claude /plugin install majestic-marketing   # Marketing & SEO
claude /plugin install majestic-sales       # Sales
claude /plugin install majestic-company     # Business operations
claude /plugin install majestic-tools       # Claude Code customization
```

## ⭐ Step 3: Initialize Your Project

**This is the most important step.** Run this in your project directory:

```bash
/majestic:init-agents-md
```

This command:
- **Auto-detects** your tech stack (Rails, Python, Node, etc.)
- **Creates AGENTS.md** - Hierarchical guidance for Claude Code
- **Creates .agents.yml** - Configuration for all workflows
- **Creates CLAUDE.md** - Symlink to AGENTS.md

All workflows (`/majestic:plan`, `/majestic:build-task`, `/majestic:code-review`) read from this configuration.

## Step 4: Start Working

```bash
/majestic:plan "Add user authentication"     # Plan a feature
/majestic:build-task docs/plans/feature.md   # Build autonomously
/majestic:code-review                        # Review code
```

## Components

| Type | Usage |
|------|-------|
| Agents | `agent <name> "prompt"` |
| Commands | `/<command>` |
| Skills | `skill <name>` |

## Next Steps

- [[Home]] - Plugin overview
- [[majestic-engineer]] - Engineering workflows
- [[majestic-rails]] - Rails development
