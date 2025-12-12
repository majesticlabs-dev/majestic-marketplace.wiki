# Claude Code Tips

Useful tips and tricks for working with Claude Code.

## Session Management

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
