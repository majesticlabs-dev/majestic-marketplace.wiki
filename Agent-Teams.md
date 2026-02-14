# Agent Teams

Coordinate multiple Claude Code instances as a team with shared task lists, inter-agent messaging, and independent context windows. This is fundamentally different from subagents — teammates communicate directly with each other, not just back to the caller.

> **Plugin:** [[majestic-tools]] (skill: `agent-teams`)
> **Status:** Experimental (requires opt-in)

## Quick Start

### 1. Enable the feature

Add to `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

### 2. Ask Claude to create a team

```
Create an agent team to review PR #142. Spawn three reviewers:
- One focused on security implications
- One checking performance impact
- One validating test coverage
Have them each review and report findings.
```

Claude handles team creation, teammate spawning, task assignment, and result synthesis.

## When to Use Agent Teams vs Subagents

| Criteria | Subagents (Task tool) | Agent Teams |
|----------|----------------------|-------------|
| Communication | Report back to caller only | Teammates message each other directly |
| Coordination | Main agent manages all work | Shared task list with self-claiming |
| Context | Results summarized to main context | Each teammate has independent context |
| Best for | Focused tasks where only the result matters | Complex work requiring discussion |
| Token cost | Lower | Higher (~3-7x single session) |

**Use Agent Teams when:**
- Teammates need to share findings mid-task
- You want adversarial debate / competing hypotheses
- 3+ workers need self-organizing coordination
- Cross-layer work (frontend, backend, tests)

**Stick with subagents when:**
- Sequential tasks with many dependencies
- Same-file edits needed
- Simple focused work
- Cost efficiency matters

## Tool Architecture

Agent Teams use four separate tools:

| Tool | Purpose |
|------|---------|
| **TeamCreate** | Creates team config + task directory. Caller becomes lead |
| **SendMessage** | All inter-agent communication (5 message types) |
| **TeamDelete** | Removes team resources after shutdown |
| **Task** (extended) | Spawns teammates when `name` + `team_name` params present |

### SendMessage Types

| Type | Description |
|------|-------------|
| `message` | Direct message to one teammate |
| `broadcast` | Message to all teammates (expensive — N deliveries) |
| `shutdown_request` | Request teammate termination (lead only) |
| `shutdown_response` | Accept/reject shutdown (teammate only) |
| `plan_approval_response` | Approve/reject plan (lead only) |

> **Important:** Plain text output is NOT visible to teammates. Agents MUST use SendMessage for all inter-agent communication.

## Display Modes

| Mode | Setting | Requirements | Navigation |
|------|---------|-------------|------------|
| Auto (default) | `"auto"` | None | Split if in tmux, else in-process |
| In-process | `"in-process"` | None | Shift+Up/Down to select teammates |
| Split panes | `"tmux"` | tmux or iTerm2 | Click into panes directly |

```json
// settings.json
{ "teammateMode": "in-process" }
```

```bash
# CLI override
claude --teammate-mode in-process
```

**In-process controls:**
- **Shift+Up/Down** — Select teammate
- **Enter** — View teammate's session
- **Escape** — Interrupt teammate's current turn
- **Ctrl+T** — Toggle task list

> **Note:** tmux is NOT required. In-process mode works in any terminal with no extra setup.

## Key Features

### Task Coordination

The shared task list coordinates work across the team:

- **Task lifecycle:** `pending` → `in_progress` → `completed`
- **Assignment:** Lead assigns explicitly, or teammates self-claim
- **Dependencies:** `blockedBy` field auto-unblocks when prerequisites complete
- **File locking:** Prevents race conditions on simultaneous claims
- **Sizing:** Aim for 5-6 tasks per teammate for steady throughput

### Delegate Mode

Press **Shift+Tab** after starting a team to restrict the lead to coordination-only tools (spawning, messaging, tasks). Prevents the lead from implementing tasks itself.

> **Known bug:** Teammates spawned AFTER entering delegate mode lose file access tools. **Workaround:** Spawn all teammates before pressing Shift+Tab.

### Plan Approval

Require teammates to plan before implementing:

```
Spawn an architect teammate to refactor the auth module.
Require plan approval before they make any changes.
```

**Workflow:** Teammate plans → sends approval request → lead reviews → approves/rejects with feedback → teammate implements or revises.

Influence criteria: "Only approve plans that include test coverage" or "Reject plans that modify the database schema."

### File Conflict Avoidance

Two teammates editing the same file causes overwrites. Break work by file ownership:

```
- teammate-1: owns src/api/ files
- teammate-2: owns src/ui/ files
- teammate-3: owns tests/ files
```

Use task dependencies to serialize edits to shared files.

### Quality Gates with Hooks

Two hook events enforce standards:

**TeammateIdle** — fires when teammate is about to go idle:
```bash
#!/bin/bash
if ! npm run lint --silent 2>&1; then
  echo "Lint errors found. Fix before going idle." >&2
  exit 2  # keeps teammate working
fi
exit 0  # allows idle
```

**TaskCompleted** — fires when a task is being marked complete:
```bash
#!/bin/bash
INPUT=$(cat)
TASK_SUBJECT=$(echo "$INPUT" | jq -r '.task_subject')
if ! npm test 2>&1; then
  echo "Tests failing. Fix before completing: $TASK_SUBJECT" >&2
  exit 2  # prevents completion
fi
exit 0
```

Both use **exit code 2** to block the action and feed stderr back as feedback.

## Orchestration Patterns

### 1. Parallel Review

Multiple specialists review simultaneously with distinct lenses (security, performance, test coverage). Each works independently; lead synthesizes findings.

### 2. Competing Hypotheses

3-5 investigators each assigned a different theory. They actively challenge each other's findings. Prevents anchoring bias from sequential investigation.

```
Users report the app exits after one message. Spawn 5 teammates to
investigate different hypotheses. Have them talk to each other to
disprove each other's theories.
```

### 3. Multi-Module Feature

Each teammate owns a different set of files. Dependencies via `blockedBy` coordinate integration:

```
Task 1: Backend API (teammate-1)
Task 2: Frontend UI (teammate-2)
Task 3: Integration tests (teammate-3, blockedBy: [1, 2])
```

### 4. Research Pipeline

Phase 1: Researchers explore in parallel → Phase 2: Lead synthesizes → Phase 3: Implementers build with plan approval gates.

## Graceful Shutdown

```
1. Lead sends shutdown_request to each teammate
2. Teammate approves → finishes current request, terminates
   Teammate rejects → continues working
3. After all teammates shut down → lead calls TeamDelete (cleanup)
```

- Shutdown can be slow (teammates finish current tool call first)
- Always use the lead for cleanup
- Orphaned tmux sessions: `tmux ls && tmux kill-session -t <name>`

## Known Limitations

| Limitation | Workaround |
|-----------|------------|
| No session resumption (in-process) | Tell lead to spawn new teammates after `/resume` |
| Task status can lag | Manually update or tell lead to nudge |
| One team per session | Clean up current team first |
| No nested teams | Only leads manage team structure |
| Lead is fixed | Plan team structure before starting |
| Permissions set at spawn | Change individual modes after spawning |
| Split panes need tmux/iTerm2 | Use in-process mode |
| Delegate mode spawn bug | Spawn teammates before Shift+Tab |
| Broadcast scales linearly | Prefer targeted `message` type |

## Cost Considerations

| Team Size | Token Cost | Best For |
|-----------|-----------|----------|
| 2-3 teammates | ~3-4x single session | Focused parallel work |
| 4-5 teammates | ~5-6x single session | Multi-module features |
| 5+ teammates | ~7x+ single session | Large research efforts |

Start with smaller teams. Add teammates only when parallel exploration adds real value.

## File Structure

```
~/.claude/
├── teams/{team-name}/
│   ├── config.json          # team config (members, lead)
│   └── inboxes/
│       └── {agent}.json     # per-agent message inbox
└── tasks/{team-name}/
    ├── 1.json               # task files
    ├── 2.json
    └── N.json
```

## See Also

- [[Multi-Agent-Workflows]] — Subagent-based orchestration patterns (expert panels, code review, brainstorm)
- [[majestic-tools]] — Plugin home page
- [[Persistent-Autonomous-Agents]] — Long-running autonomous agents
- [[ralph-wiggum]] — Autonomous overnight loops (single-agent)

[[Home]]
