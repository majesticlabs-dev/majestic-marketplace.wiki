# Majestic Marketplace

**The Ultimate Company Management Toolkit** - AI-powered Claude Code plugins covering every business function: Engineering, Marketing, Sales, and Company Operations.

## Quick Links

- [[Getting Started]] - Installation and first steps
- [[Workflow-Guide]] - **Plan → Work → Assess → Reflect** - the 4-step engineering loop
- [[ralph-wiggum]] - **Autonomous overnight loops** - let Claude iterate while you sleep
- [[Multi-Agent-Workflows]] - Orchestrating multiple agents for complex problems
- [[Agent-Teams]] - Coordinate multiple Claude Code instances as a team (experimental)
- [[Persistent-Autonomous-Agents]] - Build agents that run continuously for hours/days
- [[AI-Capabilities-and-Tools]] - Commands vs Agents vs Skills vs MCP - when to use what
- [[Claude-Code-Tips]] - Session naming, resuming, and productivity tips
- [[Writing-Effective-Skills]] - Best practices for creating skills and agents
- [[Browser-Automation]] - Browser control: majestic-browser vs dev-browser
- [[Output-Styles]] - Configure response formatting
- [[MCP-Servers]] - Optional MCP server integrations
- [[Global-CLAUDE-MD]] - ~/.claude/CLAUDE.md recommendations
- [[Environment-Variables]] - ENV settings

## Available Plugins

| Plugin | Focus | Agents | Commands | Skills |
|--------|-------|--------|----------|--------|
| [[majestic-engineer]] | Language-agnostic engineering workflows | 27 | 22 | 13 |
| [[majestic-rails]] | Ruby on Rails development | 23 | 4 | 9 |
| [[majestic-python]] | Python development | 3 | - | - |
| [[majestic-react]] | React/TypeScript development | 3 | - | 3 |
| [[majestic-devops]] | Infrastructure-as-Code and DevOps | 1 | - | 8 |
| [[majestic-browser]] | Real browser automation via CDP | - | - | 1 |
| [[majestic-marketing]] | SEO, content, and AI visibility | 14 | 3 | 26 |
| [[majestic-sales]] | Sales acceleration and revenue | - | 1 | 6 |
| [[majestic-company]] | Business operations and strategy | 4 | - | 19 |
| [[majestic-founder]] | Personal effectiveness for founders | - | - | 3 |
| [[majestic-experts]] | Expert panel discussions | 2 | 1 | - |
| [[majestic-llm]] | External LLM integration (Codex, Gemini) | 5 | 2 | - |
| [[majestic-tools]] | Claude Code customization | 1 | 13 | 5 |

## Installation

```bash
# Add the marketplace
claude /plugin marketplace add https://github.com/majesticlabs-dev/majestic-marketplace

# Install any plugin
claude /plugin install majestic-engineer
claude /plugin install majestic-rails
claude /plugin install majestic-marketing
# ... etc
```

## By Business Function

### Engineering
- **[[majestic-engineer]]** - Planning, reviewing, debugging, shipping (works with any tech stack)
- **[[majestic-rails]]** - Ruby on Rails specific workflows and conventions
- **[[majestic-python]]** - Python 3.12+ with uv, ruff, FastAPI
- **[[majestic-react]]** - Modern React with TypeScript, hooks, testing
- **[[majestic-devops]]** - Infrastructure-as-Code with OpenTofu, cloud providers, Cloudflare Workers
- **[[majestic-browser]]** - Real browser automation via CDP (see [[Browser-Automation]])

### Marketing
- **[[majestic-marketing]]** - SEO optimization, content creation, GEO (AI visibility), branding
- **[[AEO-Strategy-Guide]]** - Complete Answer Engine Optimization workflow

### Sales
- **[[majestic-sales]]** - Sales funnels, playbooks, prospecting, proposals

### Operations
- **[[majestic-company]]** - Strategy, hiring, legal, fundraising, startup planning
- **[[majestic-founder]]** - Personal effectiveness: calendar, focus, energy, founder mindset

### Meta
- **[[majestic-experts]]** - Expert panel discussions with 22 thought leaders
- **[[majestic-llm]]** - Get second opinions from Codex and Gemini on architecture/code review
- **[[majestic-tools]]** - Create custom agents, commands, hooks for Claude Code

## Recommended Workflow

**Plan → Work → Assess → Reflect** - See [[Workflow-Guide]] for full documentation.

| Step | Command | Purpose |
|------|---------|---------|
| Setup | `/majestic:init` | Initialize project configuration |
| **Plan** | `/majestic:blueprint` | Research + create implementation blueprints |
| **Work** | `/majestic:build-task` | Autonomous implementation |
| **Overnight** | `/ralph-wiggum:ralph-loop` | Execute entire blueprints while you sleep ([[ralph-wiggum]]) |
| **Assess** | `/majestic:code-review` | Multi-angle quality review |
| **Reflect** | `/majestic-tools:insight:reflect` | Capture lessons for future sessions |

## Third-Party Plugins

Community-built Claude Code plugins that complement the Majestic ecosystem. Independently maintained, installed separately.

| Plugin | Author | Focus | Install |
|--------|--------|-------|---------|
| [minimalist-entrepreneur](https://github.com/slavingia/skills) | Sahil Lavingia | Business frameworks from *The Minimalist Entrepreneur* — community discovery, idea validation, MVP, pricing, sustainable growth | `git clone https://github.com/slavingia/skills.git ~/.claude/plugins/skills` |

## Support

- [GitHub Issues](https://github.com/majesticlabs-dev/majestic-marketplace/issues)
- [Plugin Documentation](https://docs.anthropic.com/en/docs/claude-code/plugins)