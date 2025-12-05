# Getting Started

This guide will help you install and configure the Majestic Marketplace plugins for Claude Code.

## Prerequisites

- [Claude Code](https://claude.ai/code) installed and configured
- A terminal with access to the `claude` command

## Step 1: Add the Marketplace

```bash
claude /plugin marketplace add https://github.com/majesticlabs-dev/majestic-marketplace
```

## Step 2: Install Plugins

Install the plugins you need based on your work:

### For All Developers
```bash
# Core engineering workflows (works with any tech stack)
claude /plugin install majestic-engineer
```

### For Ruby on Rails Developers
```bash
claude /plugin install majestic-rails
```

### For Python Developers
```bash
claude /plugin install majestic-python
```

### For React/TypeScript Developers
```bash
claude /plugin install majestic-react
```

### For Marketers & Content Creators
```bash
claude /plugin install majestic-marketing
```

### For Sales Teams
```bash
claude /plugin install majestic-sales
```

### For Founders & Executives
```bash
claude /plugin install majestic-company
```

### For Claude Code Power Users
```bash
claude /plugin install majestic-tools
```

## Step 3: Initialize Your Project

After installing `majestic-engineer`, run this command in your project:

```bash
/majestic:init-agents-md
```

This creates:
- **AGENTS.md** - Hierarchical guidance for Claude Code
- **.agents.yml** - Configuration for workflows
- **CLAUDE.md** - Symlink to AGENTS.md

The command auto-detects your tech stack (Rails, Python, Node, etc.) and configures workflows accordingly.

## Step 4: Start Working

### Plan a Feature
```bash
/majestic:plan "Add user authentication with OAuth"
```

### Build from a Plan
```bash
/majestic:build-task docs/plans/add-user-authentication.md
```

### Review Code
```bash
# For any project
/majestic:code-review

# For Rails projects
/rails:code-review
```

## Understanding Components

| Component | What It Does | How to Use |
|-----------|-------------|------------|
| **Agents** | Specialized AI assistants | `agent <name> "prompt"` |
| **Commands** | Workflow automations | `/<command>` |
| **Skills** | Domain knowledge | `skill <name>` |
| **Hooks** | Automatic behaviors | Runs automatically |

## Quick Reference by Role

### Software Engineer
- `/majestic:plan` - Plan features
- `/majestic:build-task` - Build autonomously
- `agent security-review` - Security check
- `agent test-create` - Write tests

### Tech Lead
- `agent architect` - Design systems
- `agent plan-review` - Review plans
- `/majestic:code-review` - Review code

### Founder / CEO
- `agent idea-validator` - Validate ideas
- `skill majestic-company:ceo:strategic-planning` - Strategy
- `agent first-principles` - Problem solving

### Marketer
- `agent llm-optimizer` - AI visibility
- `skill majestic-marketing:seo-audit` - SEO check
- `skill majestic-marketing:content-calendar` - Content planning

## Next Steps

- [[Home]] - Back to main page
- [[majestic-engineer]] - Engineering workflows
- [[majestic-rails]] - Rails development
- [[majestic-marketing]] - Marketing tools
