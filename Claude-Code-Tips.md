# Claude Code Tips

Useful tips and tricks for working with Claude Code.

## Session Management

### Recovering Sessions

Accidentally closed your terminal? Laptop died? No problem.

```bash
# Pick up your last conversation instantly
claude --continue

# Choose from any past session
claude --resume
```

Context preserved. Momentum restored.

### Naming Sessions

Name your current session for easy identification and resumption:

```bash
/rename api-migration
```

This sets a memorable name instead of the auto-generated session ID.

### Resuming Sessions

Resume a named session in two ways:

**From within Claude Code:**
```bash
/resume api-migration
```

**From the terminal:**
```bash
claude --resume api-migration
```

Both commands restore the full conversation context from the named session.

### Why Name Sessions?

- **Organization** - Keep related work grouped under meaningful names
- **Context preservation** - Return to complex tasks without losing progress
- **Multi-tasking** - Switch between different work streams easily

## Usage Statistics

View your Claude Code usage stats:

```bash
/stats
```

Shows:
- **Activity heatmap** - GitHub-style contribution graph by day/month
- **Token usage** - Total tokens consumed
- **Session metrics** - Count, longest session, streaks
- **Peak hours** - When you're most active
- **Favorite model** - Most used model (Sonnet, Opus, Haiku)

## Claude Code Remote

Run tasks in the background on the web, then pull them locally.

### Send to Background

```bash
& your prompt here
```

Sends the task to Claude Code on the web to run in the background. You can close your terminal and the task continues.

### Pull Session Locally

```bash
claude --teleport session_abc123
```

Pulls and resumes the remote session in your local terminal to continue working.

### Use Cases

- **Long-running tasks** - Start a big refactor, close laptop, teleport back later
- **Mobile start, desktop finish** - Kick off work from phone, continue on workstation
- **Parallel work** - Run multiple background tasks while working locally

## Context Window Inspection

See what's consuming your token window:

```bash
/context
```

Shows breakdown of:
- **System prompt** - Base instructions
- **MCP servers** - Connected server overhead
- **Memory files** - CLAUDE.md, AGENTS.md, etc.
- **Conversation history** - Messages and tool results
- **And more**

X-ray vision for your tokens - useful for debugging why context is filling up fast.

## Disabling Auto-Compact

Reclaim 20,000-45,000 tokens by disabling automatic context compaction:

```bash
/config
```

Navigate to `auto-compact` and set it to `false`.

### Why Disable It?

Auto-compact triggers at 95% capacity (or 25% remaining), reserving a significant buffer. When disabled, you get access to your full context window.

### When to Keep Auto-Compact On

- Exploratory coding with no clear endpoint
- Long conversational debugging sessions
- You need the session to continue indefinitely without management

### When to Disable It

- Workflow-based development with clear task boundaries
- You prefer manual context management
- You want maximum tokens available per task

Most power users recommend disabling it and managing context manually with `/compact` when needed.

## Smart Compaction

When managing context manually, use smart compaction to preserve valuable context while discarding stale information.

```bash
/session:smart-compact
```

> **Note:** Requires `majestic-engineer` plugin. Reinstall plugin after updates to pick up new commands.

This analyzes your conversation and generates an optimized `/compact` command with specific instructions on what to keep, summarize, and discard.

### When to Run Smart Compact

| Timing | Context Level | Why |
|--------|---------------|-----|
| After major task completion | 50-70% | Natural checkpoint, clear what to keep |
| Before starting new feature | 40-60% | Clean slate for new work |
| When responses slow down | 70-80% | Model struggling with context load |
| After debugging session | Any | Lots of exploratory cruft to discard |

### When NOT to Run It

- **Context below 30%** - Nothing meaningful to compact
- **Mid-task with active errors** - Might lose important debugging context
- **Just started a session** - Nothing accumulated yet

### The Workflow

```
[Work on feature] → [Complete/commit] → /session:smart-compact → [paste output] → [Start next task]
```

### Example Output

```
/compact
KEEP: PR #45 auth refactor, User model changes in app/models/user.rb,
test failure at spec/models/user_spec.rb:45.
SUMMARIZE: Session token research, existing auth patterns.
DISCARD: Initial file exploration, old grep searches, abandoned JWT approach.
```

### Pro Tip

Check context level before deciding to compact:

```bash
/context
```

**Rule of thumb:** Run `/session:smart-compact` when `/context` shows **50%+ usage** and you've completed a logical unit of work.

## Status Line Customization

Add context window information to your status line:

```bash
/statusline
```

Customize your status line with any information you want. Try prompting Claude to add a progress bar showing the percentage of context currently used.

**Example prompts:**
- "Add a progress bar showing context usage percentage"
- "Show tokens used out of total available"
- "Display current model and context percentage"

Your status line becomes a real-time dashboard for your Claude Code session.

### Claude HUD (Recommended)

For a complete status line solution, install [**claude-hud**](https://github.com/jarrodwatts/claude-hud) by Jarrod Watts:

```bash
/plugin marketplace add jarrodwatts/claude-hud
/plugin install claude-hud
/claude-hud:setup
```

**What it shows:**
- Context health - Visual meter with color coding (green → yellow → red)
- Project info - Directory path and git branch
- Tool activity - Real-time file reads, edits, and searches
- Agent tracking - Running subagents and their duration
- Todo progress - Task completion status
- Usage limits - 5-hour and 7-day rate limit consumption (Pro/Max/Team)
- Session duration - Elapsed time

**Key features:**
- Native token data (not estimates)
- Updates every ~300ms
- Three presets: Full, Essential, Minimal
- Fully configurable via `~/.claude/plugins/claude-hud/config.json`

Requires Claude Code v1.0.80+ and Node.js 18+ or Bun.

## Headless Mode

Use Claude Code in scripts, CI/CD, or automation with `-p`:

```bash
# Direct prompt
claude -p "Fix the lint errors"

# Pipe output to other tools
claude -p "List all the functions" | grep "async"

# Pipe input from other commands
git diff | claude -p "Explain these changes"
```

### Use Cases

- **CI/CD pipelines** - Automated code review, changelog generation
- **Shell scripts** - AI-powered file processing
- **Git hooks** - Pre-commit analysis, commit message generation
- **Chained commands** - Combine with grep, jq, awk for filtered AI output

## Vim Mode

Enable vim-style editing for your prompts:

```bash
/vim
```

Now you get full vim keybindings:

| Key | Action |
|-----|--------|
| `h j k l` | Navigate |
| `w b` | Jump by word |
| `ciw` | Change word |
| `dd` | Delete line |
| `yy` | Yank line |
| `p` | Paste |
| `i a` | Insert mode |
| `Esc` | Normal mode |

Edit prompts at the speed of thought.

## The # Prefix

Save notes to Claude's memory without opening a file:

```
# Always use bun instead of npm
```

Claude asks where to save it (project CLAUDE.md, global ~/.claude/CLAUDE.md, etc.). Memory updated. Keep coding.

### Examples

```
# Prefer Tailwind over inline styles
# Run tests with: bundle exec rspec
# API keys are in .env.local
# Use snake_case for Ruby, camelCase for JS
```

Quick way to build up project context over time.

## Updating Claude Code

Keep your CLI up to date:

```bash
claude update
```

New features and fixes ship frequently - stay current.

## Double Esc to Rewind

Want to try a "what if we..." approach?

```
Esc Esc
```

Go wild with an experiment → if it gets weird → double-tap Escape to jump back to a clean checkpoint and revise.

You can rewind:
- **Conversation only** - Undo Claude's last response
- **Code only** - Revert file changes
- **Both** - Full reset to checkpoint

Safe experimentation without fear of breaking things.

## The ! Prefix

Don't waste tokens asking "can you run git status?"

```bash
! git status
! npm test
! ls -la src/
```

The `!` prefix executes bash instantly and injects the output into context.

- **No model processing** - Runs directly in your shell
- **No delay** - Instant execution
- **No wasted tokens** - Output just appears in context

Use it for quick checks before asking Claude to act on the results.

## Keyboard Shortcuts

Essential keyboard shortcuts for Claude Code:

| Shortcut | Action |
|----------|--------|
| `Option + P` | Select model |
| `Tab` | Toggle thinking on/off |
| `Shift + Tab` | Bypass Permissions/Plan Mode/Edit Mode |
| `Ctrl + O` | Show thinking in verbose mode |

Use these shortcuts to quickly switch models, toggle thinking, or bypass permission checks and modes without typing commands.

## Thinking Budget (Ultrathink)

Control how hard Claude thinks before responding with magic words in your prompt:

| Magic Word | Thinking Tokens | Use Case |
|------------|-----------------|----------|
| `think` | 4,000 | Standard reasoning |
| `think hard` | 10,000 | Complex problems |
| `ultrathink` | 31,999 | Maximum depth |

### Usage

Just include the magic word anywhere in your prompt:

```
ultrathink - how should we architect this payment system?
```

```
think hard about the edge cases in this validation logic
```

### When to Use Each Level

| Level | Best For |
|-------|----------|
| `think` | Multi-step problems, debugging |
| `think hard` | Architecture decisions, complex refactoring |
| `ultrathink` | Critical decisions, deep analysis, novel problems |

### Combining with Tab Toggle

- **Tab key** toggles thinking on/off entirely
- Magic words control the *budget* when thinking is on
- Use `ultrathink` + Tab (if thinking was off) for maximum reasoning

---

## Maximizing Opus 4.5 Performance

Get Opus 4.5 at full power with these settings:

**Update `~/.claude/settings.json`:**

```json
{
  "env": {
    "CLAUDE_CODE_MAX_OUTPUT_TOKENS": "64000",
    "MAX_THINKING_TOKENS": "31999"
  }
}
```

### What This Does

- **Double output tokens** - 64K output instead of default 32K
- **Ultrathink always on** - Maximum thinking budget for every response
- **Deeper reasoning** - More thorough analysis on complex tasks

### Viewing Extended Thinking

Press `Ctrl + O` during a response to see the model's thinking process in verbose mode.

### When to Use

- Complex architectural decisions
- Multi-file refactoring
- Debugging difficult issues
- Planning and design work

### Considerations

- Higher token usage = higher cost
- May be overkill for simple tasks
- Use `Option + P` to switch to Haiku for quick operations
