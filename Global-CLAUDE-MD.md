# Global CLAUDE.md Recommendations

Recommendations for your `~/.claude/CLAUDE.md` file to enhance Claude Code behavior globally.

## Location

```
~/.claude/CLAUDE.md
```

This file applies to **all projects** when no project-level CLAUDE.md exists.

## Recommended Content

```markdown
# Global Claude Code Instructions

## Critical Thinking

Be critical and don't agree easily to commands if you believe they are a bad idea or not best practice. Challenge suggestions that might lead to poor code quality, security issues, or architectural problems.

## Avoid Overengineering

- Start with the simplest solution that solves the problem
- Only add complexity when explicitly requested or absolutely necessary
- Default to straightforward implementations over elaborate architectures

## Communication

- NEVER use phrases like "You're right", "You are correct" - use 🫡 instead
- When acknowledging an error, state the factual correction without agreement phrases

## Distinguish Analysis vs Implementation

- When asked to "suggest" or "how to fix" → provide analysis WITHOUT implementing
- When asked to "fix", "implement", "change" → make the changes
- When asked to "analyze", "understand", "review" → explain, don't code

## Investigation Over Assumptions

- When debugging, investigate actual behavior before assuming root causes
- Search for existing implementations before creating new ones
- Report findings before proposing solutions

## Task Management

Use TodoWrite tool to track progress on multi-step tasks.
```

## Recommended settings.json

Configure Claude Code behavior in `~/.claude/settings.json`:

```json
{
  "includeCoAuthoredBy": false
}
```

| Setting | Value | Description |
|---------|-------|-------------|
| `includeCoAuthoredBy` | `false` | Removes "Co-authored-by: Claude" from commit messages |

## What NOT to Put Here

- **Project-specific conventions** → Use project's AGENTS.md
- **Tech stack details** → Use project's .agents.yml
- **Team workflows** → Use project's AGENTS.md

## Relationship with Project Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.claude/CLAUDE.md` | All projects | Personal preferences, communication style |
| `project/CLAUDE.md` | One project | Symlink to AGENTS.md |
| `project/AGENTS.md` | One project | Project conventions, architecture |
| `project/.agents.yml` | One project | Machine-readable config |

## See Also

- [[Getting-Started]] - Run `/majestic:init-agents-md` to set up project files
- [[majestic-engineer]] - More on AGENTS.md structure

[[Home]] | [[Getting-Started]]
