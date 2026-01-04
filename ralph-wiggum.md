# ralph-wiggum

Let Claude Code "work overnight" with autonomous iteration loops. Essential for walkaway/overnight task execution.

## Installation

```bash
claude /plugin add anthropics/claude-plugins-official
claude /plugin install ralph-wiggum
```

## Core Concept

**Traditional Usage:** Task → Claude completes → Exit → Manually start next round

**Ralph Usage:** Task → Claude iterates → Auto-retries until done → You wake up to finished code

```
┌────────────────────────────────────────────────────────────────────┐
│  User runs: /ralph-wiggum:ralph-loop "task" --max-iterations 50    │
│                                                                    │
│  Iteration 1:                                                      │
│    → Execute task                                                  │
│    → Task fails (tests, lint, review)                              │
│    → No completion promise → ralph retries                         │
│                                                                    │
│  Iteration 2...N:                                                  │
│    → Fix issues                                                    │
│    → Re-verify                                                     │
│    → Repeat until success                                          │
│                                                                    │
│  Final Iteration:                                                  │
│    → Task passes                                                   │
│    → Output: <promise>COMPLETION_TOKEN</promise>                   │
│    → Ralph stops loop                                              │
└────────────────────────────────────────────────────────────────────┘
```

The prompt stays the same each iteration, but **files and git history change**—Claude achieves self-improvement by reading its own work.

## Commands

| Command | Description |
|---------|-------------|
| `/ralph-wiggum:ralph-loop` | Start autonomous iteration loop |
| `/ralph-wiggum:cancel-ralph` | Cancel active loop |
| `/ralph-wiggum:help` | Explain technique and available commands |
| `/majestic:run-blueprint` | Execute blueprint with ralph-wiggum iteration (majestic-engineer) |

## Basic Usage

```bash
/ralph-wiggum:ralph-loop "<command>" --max-iterations <N> --completion-promise "<TOKEN>"
```

| Parameter | Required | Description |
|-----------|----------|-------------|
| `<command>` | Yes | Command to execute repeatedly |
| `--max-iterations` | Yes | Safety limit on iterations |
| `--completion-promise` | Yes | Output string that stops the loop |

## Integration with majestic-engineer

Ralph-wiggum integrates seamlessly with [[majestic-engineer]] workflows:

### Execute a Blueprint Overnight

```bash
/ralph-wiggum:ralph-loop "/majestic:run-blueprint docs/plans/20250104_add-auth.md" --max-iterations 50 --completion-promise "RUN_BLUEPRINT_COMPLETE"
```

### Build a Single Task Autonomously

```bash
/ralph-wiggum:ralph-loop "/majestic:build-task #42" --max-iterations 20 --completion-promise "TASK_COMPLETE"
```

### From Blueprint Creation

After `/majestic:blueprint` creates a plan, you'll see:

```
Ready to build autonomously?
/ralph-wiggum:ralph-loop "/majestic:run-blueprint docs/plans/<filename>.md" --max-iterations 50 --completion-promise "RUN_BLUEPRINT_COMPLETE"
```

## Best Use Cases

### Ideal For

| Use Case | Why It Works |
|----------|--------------|
| **TDD Development** | Write tests → Run and fail → Fix code → Repeat until green |
| **Greenfield Projects** | Clear requirements + overnight = shipped features |
| **Blueprint Execution** | Multiple tasks with built-in retry on failures |
| **CI Fix Loops** | `github-resolver` fixes → verify → repeat until passing |

### Avoid For

| Use Case | Why |
|----------|-----|
| Design decisions | Requires human judgment |
| Ambiguous requirements | No clear success criteria to loop on |
| Production deployments | Needs human oversight |

## Writing Effective Prompts

**Key Requirements:**
- Clear completion conditions
- Explicit completion signal word

### Good Example

```markdown
Build a Todo REST API

Completion Criteria:
- Full CRUD endpoints (GET, POST, PUT, DELETE)
- Input validation on all endpoints
- Test coverage > 80%
- All tests passing

Output upon completion: <promise>API_COMPLETE</promise>
```

### Bad Example

```markdown
Make the app better
```

No completion criteria = infinite loop until max-iterations.

## How Loop Detection Works

Commands detect if they're inside ralph-loop:

```bash
[ -f .claude/ralph-loop.local.md ] && echo "IN_RALPH_LOOP" || echo "NOT_IN_LOOP"
```

| Status | Behavior |
|--------|----------|
| **NOT in loop** | Initialize ralph-loop with the command |
| **IN loop** | Execute task, output completion promise when done |

## Safety Mechanisms

### Always Set max-iterations

```bash
# Good - has safety limit
/ralph-wiggum:ralph-loop "task" --max-iterations 30 --completion-promise "DONE"

# Dangerous - could loop forever
/ralph-wiggum:ralph-loop "task" --completion-promise "DONE"
```

### Cancel a Running Loop

```bash
/ralph-wiggum:cancel-ralph
```

### Loop Termination Conditions

| Condition | Result |
|-----------|--------|
| Output contains completion promise | Success - loop stops |
| Max iterations reached | Safety stop - review output |
| User cancels | Manual stop |

## Typical Iteration Flow

```
Iteration 1:
  → build-task creates implementation
  → Tests fail
  → No completion promise → retry

Iteration 2:
  → Read test failures from previous run
  → Fix implementation
  → Tests pass, quality-gate fails
  → No completion promise → retry

Iteration 3:
  → Read quality-gate feedback
  → Fix code style issues
  → All checks pass
  → Output: <promise>TASK_COMPLETE</promise>
  → Loop stops
```

## Real-World Results

- **Y Combinator Hackathon:** Generated 6 repositories overnight
- **API Project:** $50k contract completed, API costs only $297

## Integration Agents

Ralph-wiggum loops work with these [[majestic-engineer]] agents:

| Agent | Role in Loop |
|-------|--------------|
| `build-task` | Implementation (retried until success) |
| `quality-gate` | Review (failures trigger retry) |
| `github-resolver` | CI fixes (iterated until green) |
| `always-works-verifier` | Verification before review |
| `ship` | Final step after all iterations |

## Quick Reference

| I want to... | Command |
|--------------|---------|
| Run a blueprint overnight | `/ralph-wiggum:ralph-loop "/majestic:run-blueprint <plan.md>" --max-iterations 50 --completion-promise "RUN_BLUEPRINT_COMPLETE"` |
| Build a task autonomously | `/ralph-wiggum:ralph-loop "/majestic:build-task #<id>" --max-iterations 20 --completion-promise "TASK_COMPLETE"` |
| Stop an active loop | `/ralph-wiggum:cancel-ralph` |
| Get help | `/ralph-wiggum:help` |

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Loop never stops | Check completion promise matches exactly |
| Loop stops too early | Increase `--max-iterations` |
| Wrong command executed | Verify command syntax in quotes |
| Can't cancel | Check if `.claude/ralph-loop.local.md` exists |

---

[[Home]] | [[majestic-engineer]] | [[Workflow-Guide]]
