# AI Capabilities & Tools Explained

AI tooling options are exploding—but which one should you actually use? This guide compares the 4 major AI capability types in Claude Code to help you choose the right tool for your workflow.

![AI Capabilities & Tools Comparison](images/ai-tools.jpg)

## Quick Summary

| Tool Type | Best For | Key Limitation |
|-----------|----------|----------------|
| **Commands (/)** | Engineer-driven workflows with context | No parallelism |
| **Delegated Agents** | Parallel, autonomous tasks | No context retention |
| **Skills** | Modular knowledge injection | Agent-triggered only |
| **External Connections (MCP)** | External service integration | Lower efficiency |

## The Four Tool Types

### 1. Commands (/)

**Slash commands** are engineer-triggered workflows that expand into prompts with full conversation context.

**Characteristics:**
- **Who triggers it:** Engineer (you type `/command`)
- **Efficiency:** High
- **Context retention:** Yes ✓ - commands see the full conversation
- **Parallelism:** No ✗ - runs sequentially in main thread
- **Modularity:** Mid - can be composed but not nested
- **Tool access:** Yes ✓ - full access to all tools

**Best for:**
- Multi-step workflows you run repeatedly
- Tasks requiring conversation context
- Engineer-initiated automation

**Examples:**
```bash
/majestic:blueprint     # Create implementation blueprints
/majestic:code-review   # Run quality review
/git:commit             # Create conventional commits
```

---

### 2. Delegated Agents

**Agents** are autonomous subprocesses that handle complex tasks independently.

**Characteristics:**
- **Who triggers it:** Both (engineer or Claude)
- **Efficiency:** High
- **Context retention:** No ✗ - starts fresh each invocation
- **Parallelism:** Yes ✓ - multiple agents can run simultaneously
- **Modularity:** Mid - specialized but self-contained
- **Tool access:** Yes ✓ - configured per agent
- **Sub-agents:** No ✗ - agents cannot spawn other agents

**Best for:**
- Parallelizable research tasks
- Autonomous work that doesn't need conversation history
- Specialized expertise (security review, gem research, etc.)

**Examples:**
- `security-review` - Analyze code for vulnerabilities
- `gem-research` - Research Ruby gems before adding
- `web-research` - Find solutions from forums and docs

---

### 3. Skills

**Skills** inject specialized knowledge and patterns into Claude's context.

**Characteristics:**
- **Who triggers it:** Agent (Claude decides when relevant)
- **Efficiency:** High
- **Context retention:** Yes ✓ - enhances ongoing conversation
- **Parallelism:** No ✗ - applies to current thread
- **Modularity:** High - composable knowledge modules
- **Tool access:** Yes ✓ - can define allowed tools
- **Sub-agents:** Yes ✓ - can invoke agents

**Best for:**
- Domain expertise (Ruby patterns, Rails conventions)
- Project-specific knowledge
- Reusable templates and workflows

**Examples:**
- `ruby-coder` - Ruby/Rails best practices
- `frontend-design` - UI/UX design patterns
- `tdd-workflow` - Test-driven development process

---

### 4. External Connections (MCP)

**MCP servers** connect Claude to external services and APIs.

**Characteristics:**
- **Who triggers it:** Both (engineer or Claude)
- **Efficiency:** Low - network overhead
- **Context retention:** Yes ✓ - persists in conversation
- **Parallelism:** No ✗ - sequential calls
- **Modularity:** High - plug-and-play services
- **Tool access:** No ✗ - provides tools, doesn't use them
- **Uses Skills:** Kind of - can expose skill-like resources

**Best for:**
- External API integration
- Database connections
- Third-party service access

**Examples:**
- Perplexity for web search
- GitHub for issue management
- Linear for task tracking

---

## Decision Framework

### Need context retention?
→ Use **Commands** or **Skills** (avoid Delegated Agents)

### Need parallelism?
→ Use **Delegated Agents** (Commands won't cut it)

### Building modular systems?
→ **Skills** and **MCP** shine here

### Automating engineer workflows?
→ **Commands** are your friend

### Connecting external services?
→ **MCP** is the only option

---

## Comparison Matrix

| Dimension | Commands | Agents | Skills | MCP |
|-----------|----------|--------|--------|-----|
| Who Triggers | Engineer | Both | Agent | Both |
| Efficiency | High | High | High | Low |
| Remembers Context | ✓ | ✗ | ✓ | ✓ |
| Parallelism | ✗ | ✓ | ✗ | ✗ |
| Specialization | ✓ | ✓ | ✓ | ✓ |
| Shareable | ✓ | ✓ | ✓ | ✓ |
| Modularity | Mid | Mid | High | High |
| Tool Access | ✓ | ✓ | ✓ | ✗ |
| Uses Prompts | ✓ | ✓ | ✓ | ✓ |
| Uses Skills | ✓ | ✓ | ✓ | Kind of |
| External Servers | ✓ | ✓ | ✓ | ✓ |
| Sub-Agents | ✓ | ✗ | ✓ | ✓ |

---

## Common Patterns

### Pattern: Research + Implementation

```
1. Agent (parallel) → Research multiple topics
2. Command → Plan implementation with research context
3. Skill → Apply domain expertise during coding
```

### Pattern: Code Review Pipeline

```
1. Command → Trigger review workflow
2. Agents (parallel) → Security, performance, test reviewers
3. Command → Synthesize findings
```

### Pattern: External Data Integration

```
1. MCP → Fetch external data
2. Skill → Apply domain knowledge to interpret
3. Command → Generate output artifact
```

---

## Key Takeaways

- **No single tool wins across all dimensions** - know the tradeoffs
- **Commands** are your Swiss Army knife for engineer workflows
- **Agents** excel at parallelizable, autonomous tasks
- **Skills** provide reusable expertise without losing context
- **MCP** bridges the gap to external services

Choose based on your specific needs: context, parallelism, modularity, and integration requirements.

---

## Related Pages

- [[Getting-Started]] - Installation and setup
- [[Workflow-Guide]] - Plan → Work → Assess → Reflect
- [[Writing-Effective-Skills]] - Creating skills and agents
- [[MCP-Servers]] - Setting up MCP connections
