# Building Persistent Autonomous Agents

This guide covers how to build **truly persistent AI agents** that can operate continuously for hours or days without human intervention. These agents maintain memory across sessions, make independent decisions, and execute complex multi-step workflows autonomously.

## Why Persistent Agents?

Traditional Claude Code sessions are ephemeral - context is lost when the session ends. Persistent agents solve this with:

- **Continuous operation** - Run for hours/days without human prompting
- **Memory systems** - Remember past actions, decisions, and learnings
- **Self-directed execution** - Make autonomous decisions based on goals
- **Crash recovery** - Resume seamlessly after interruptions

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     Orchestration Layer                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   Watcher   │  │  Scheduler  │  │   Decision Engine   │  │
│  │  (Monitor)  │──│  (Cron/Loop)│──│  (Goal Evaluation)  │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     Claude Agent SDK                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │    Agent    │  │    Tools    │  │   Context Manager   │  │
│  │  Instance   │──│  (MCP/Bash) │──│   (Auto-Compact)    │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                       Memory Layer                           │
│  ┌─────────────────────┐  ┌─────────────────────────────┐   │
│  │   Short-term Memory │  │      Long-term Memory       │   │
│  │   (SQLite/Redis)    │  │   (Vector DB / Embeddings)  │   │
│  │   - Recent actions  │  │   - Lessons learned         │   │
│  │   - Current state   │  │   - Strategies that worked  │   │
│  │   - Active goals    │  │   - Domain knowledge        │   │
│  └─────────────────────┘  └─────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Memory System

Persistent agents need two types of memory:

| Memory Type | Purpose | Technology | Retention |
|-------------|---------|------------|-----------|
| **Short-term** | Recent actions, current state, active goals | SQLite, Redis | Last 50-100 entries |
| **Long-term** | Lessons learned, successful strategies, domain knowledge | Vector DB (Qdrant, Pinecone, Chroma) | Permanent |

#### Short-term Memory Schema (SQLite)

```sql
CREATE TABLE short_term_memory (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
    entry_type TEXT NOT NULL,  -- 'action', 'observation', 'decision', 'error'
    content TEXT NOT NULL,
    metadata JSON,
    embedding BLOB  -- Optional: for semantic search
);

CREATE INDEX idx_timestamp ON short_term_memory(timestamp DESC);
CREATE INDEX idx_type ON short_term_memory(entry_type);

-- Keep only recent entries
CREATE TRIGGER cleanup_old_entries
AFTER INSERT ON short_term_memory
BEGIN
    DELETE FROM short_term_memory
    WHERE id NOT IN (
        SELECT id FROM short_term_memory
        ORDER BY timestamp DESC LIMIT 50
    );
END;
```

#### Long-term Memory (Vector Database)

```typescript
interface LongTermMemory {
  id: string;
  content: string;
  embedding: number[];  // 1536 dimensions for text-embedding-3-small
  metadata: {
    type: 'lesson' | 'strategy' | 'knowledge' | 'error_pattern';
    domain: string;
    confidence: number;  // 0-1, increases with reinforcement
    created_at: string;
    last_accessed: string;
    access_count: number;
  };
}
```

### 2. Orchestration Layer

The orchestrator manages the agent lifecycle:

```typescript
// orchestrator.ts
import { Agent } from '@anthropic-ai/claude-agent-sdk';
import { MemorySystem } from './memory';
import { DecisionEngine } from './decision';

interface AgentConfig {
  goal: string;
  maxIterations?: number;
  sleepBetweenRuns?: number;  // ms
  checkpointInterval?: number;  // Save state every N iterations
}

class PersistentAgent {
  private agent: Agent;
  private memory: MemorySystem;
  private decision: DecisionEngine;
  private running: boolean = false;
  private iteration: number = 0;

  constructor(config: AgentConfig) {
    this.agent = new Agent({
      model: 'claude-sonnet-4-20250514',
      allowedTools: ['Read', 'Write', 'Edit', 'Bash', 'WebFetch'],
      systemPrompt: this.buildSystemPrompt(config.goal),
    });

    this.memory = new MemorySystem();
    this.decision = new DecisionEngine(config.goal);
  }

  async run(): Promise<void> {
    this.running = true;

    while (this.running) {
      try {
        // 1. Gather context from memory
        const context = await this.buildContext();

        // 2. Decide next action
        const nextAction = await this.decision.evaluate(context);

        // 3. Execute via Claude Agent SDK
        const result = await this.agent.run({
          prompt: this.formatPrompt(nextAction, context),
        });

        // 4. Process result and update memory
        await this.processResult(result, nextAction);

        // 5. Checkpoint if needed
        if (this.iteration % 10 === 0) {
          await this.checkpoint();
        }

        this.iteration++;

        // 6. Sleep between iterations
        await this.sleep(5000);

      } catch (error) {
        await this.handleError(error);
      }
    }
  }

  private async buildContext(): Promise<AgentContext> {
    const recentActions = await this.memory.getRecent(10);
    const relevantKnowledge = await this.memory.searchLongTerm(
      this.decision.getCurrentFocus()
    );

    return {
      recentActions,
      relevantKnowledge,
      currentGoals: this.decision.getActiveGoals(),
      iteration: this.iteration,
    };
  }

  async stop(): Promise<void> {
    this.running = false;
    await this.checkpoint();
  }
}
```

### 3. Decision Engine

The decision engine determines what the agent should do next:

```typescript
// decision.ts
interface Goal {
  id: string;
  description: string;
  priority: number;
  status: 'active' | 'completed' | 'blocked';
  subgoals: Goal[];
  completionCriteria: string;
}

interface Decision {
  action: string;
  reasoning: string;
  expectedOutcome: string;
  fallbackAction?: string;
}

class DecisionEngine {
  private goals: Goal[] = [];
  private currentFocus: string = '';

  constructor(mainGoal: string) {
    this.goals = [{
      id: 'main',
      description: mainGoal,
      priority: 1,
      status: 'active',
      subgoals: [],
      completionCriteria: 'User confirms goal achieved',
    }];
  }

  async evaluate(context: AgentContext): Promise<Decision> {
    // Query memory for similar past situations
    const pastExperiences = context.relevantKnowledge.filter(
      k => k.metadata.type === 'strategy'
    );

    // Check if any goals are complete
    const activeGoals = this.goals.filter(g => g.status === 'active');

    // Determine highest priority action
    const topGoal = activeGoals[0];

    // Build decision based on context + past success
    return {
      action: `Work on: ${topGoal.description}`,
      reasoning: this.buildReasoning(context, pastExperiences),
      expectedOutcome: topGoal.completionCriteria,
    };
  }

  updateGoalStatus(goalId: string, status: Goal['status']): void {
    const goal = this.goals.find(g => g.id === goalId);
    if (goal) goal.status = status;
  }

  addSubgoal(parentId: string, subgoal: Omit<Goal, 'subgoals'>): void {
    const parent = this.goals.find(g => g.id === parentId);
    if (parent) {
      parent.subgoals.push({ ...subgoal, subgoals: [] });
    }
  }
}
```

### 4. Memory Operations

```typescript
// memory.ts
import Database from 'better-sqlite3';
import { QdrantClient } from '@qdrant/js-client-rest';
import OpenAI from 'openai';

class MemorySystem {
  private db: Database.Database;
  private vectorDb: QdrantClient;
  private openai: OpenAI;  // For embeddings

  constructor() {
    this.db = new Database('agent_memory.db');
    this.vectorDb = new QdrantClient({ url: 'http://localhost:6333' });
    this.openai = new OpenAI();

    this.initializeDatabase();
  }

  // Short-term operations
  async recordAction(action: string, result: string): Promise<void> {
    this.db.prepare(`
      INSERT INTO short_term_memory (entry_type, content, metadata)
      VALUES (?, ?, ?)
    `).run('action', action, JSON.stringify({ result }));
  }

  async getRecent(limit: number): Promise<MemoryEntry[]> {
    return this.db.prepare(`
      SELECT * FROM short_term_memory
      ORDER BY timestamp DESC
      LIMIT ?
    `).all(limit);
  }

  // Long-term operations
  async storeLesson(lesson: string, domain: string): Promise<void> {
    const embedding = await this.embed(lesson);

    await this.vectorDb.upsert('long_term_memory', {
      points: [{
        id: crypto.randomUUID(),
        vector: embedding,
        payload: {
          content: lesson,
          type: 'lesson',
          domain,
          confidence: 0.5,
          created_at: new Date().toISOString(),
        },
      }],
    });
  }

  async searchLongTerm(query: string, limit = 5): Promise<LongTermMemory[]> {
    const embedding = await this.embed(query);

    const results = await this.vectorDb.search('long_term_memory', {
      vector: embedding,
      limit,
    });

    return results.map(r => ({
      id: r.id as string,
      content: r.payload.content as string,
      embedding: [],  // Not needed for results
      metadata: r.payload as LongTermMemory['metadata'],
    }));
  }

  private async embed(text: string): Promise<number[]> {
    const response = await this.openai.embeddings.create({
      model: 'text-embedding-3-small',
      input: text,
    });
    return response.data[0].embedding;
  }
}
```

## Complete Example: Continuous Code Auditor

Here's a complete example of a persistent agent that continuously audits a codebase:

```typescript
// code-auditor.ts
import { Agent } from '@anthropic-ai/claude-agent-sdk';
import Database from 'better-sqlite3';
import { watch } from 'chokidar';

interface AuditFinding {
  file: string;
  line: number;
  severity: 'critical' | 'warning' | 'info';
  message: string;
  suggestion: string;
}

class ContinuousCodeAuditor {
  private agent: Agent;
  private db: Database.Database;
  private watcher: ReturnType<typeof watch>;
  private auditQueue: string[] = [];

  constructor(private projectPath: string) {
    this.agent = new Agent({
      model: 'claude-sonnet-4-20250514',
      allowedTools: ['Read', 'Grep', 'Glob'],
      systemPrompt: `You are a code auditor. Analyze files for:
        - Security vulnerabilities (OWASP Top 10)
        - Performance issues (N+1, memory leaks)
        - Code smells (complexity, duplication)
        - Best practice violations

        Return findings as JSON array.`,
    });

    this.db = new Database('audit_results.db');
    this.initializeDatabase();
  }

  private initializeDatabase(): void {
    this.db.exec(`
      CREATE TABLE IF NOT EXISTS findings (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        file TEXT NOT NULL,
        line INTEGER,
        severity TEXT NOT NULL,
        message TEXT NOT NULL,
        suggestion TEXT,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        resolved_at DATETIME,
        UNIQUE(file, line, message)
      );

      CREATE TABLE IF NOT EXISTS audit_log (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        file TEXT NOT NULL,
        timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
        findings_count INTEGER,
        duration_ms INTEGER
      );
    `);
  }

  async start(): Promise<void> {
    console.log(`Starting continuous audit of ${this.projectPath}`);

    // Watch for file changes
    this.watcher = watch(this.projectPath, {
      ignored: /node_modules|\.git|dist/,
      persistent: true,
    });

    this.watcher.on('change', (path: string) => {
      if (!this.auditQueue.includes(path)) {
        this.auditQueue.push(path);
      }
    });

    // Process queue continuously
    while (true) {
      if (this.auditQueue.length > 0) {
        const file = this.auditQueue.shift()!;
        await this.auditFile(file);
      }

      // Also do periodic full scans
      if (Date.now() % 3600000 < 60000) {  // Once per hour
        await this.fullScan();
      }

      await this.sleep(1000);
    }
  }

  private async auditFile(filePath: string): Promise<void> {
    const startTime = Date.now();

    try {
      const result = await this.agent.run({
        prompt: `Audit this file for issues: ${filePath}

          Return JSON: { "findings": [...] }
          Each finding: { file, line, severity, message, suggestion }`,
      });

      const findings = this.parseFindings(result.output);
      await this.storeFindings(findings);

      this.db.prepare(`
        INSERT INTO audit_log (file, findings_count, duration_ms)
        VALUES (?, ?, ?)
      `).run(filePath, findings.length, Date.now() - startTime);

      if (findings.some(f => f.severity === 'critical')) {
        await this.alert(findings.filter(f => f.severity === 'critical'));
      }

    } catch (error) {
      console.error(`Audit failed for ${filePath}:`, error);
    }
  }

  private async fullScan(): Promise<void> {
    const result = await this.agent.run({
      prompt: `List all source files in ${this.projectPath} that should be audited.
        Exclude: node_modules, .git, dist, build, coverage
        Return as JSON array of file paths.`,
    });

    const files = JSON.parse(result.output);
    this.auditQueue.push(...files);
  }

  private parseFindings(output: string): AuditFinding[] {
    try {
      const parsed = JSON.parse(output);
      return parsed.findings || [];
    } catch {
      return [];
    }
  }

  private async storeFindings(findings: AuditFinding[]): Promise<void> {
    const stmt = this.db.prepare(`
      INSERT OR REPLACE INTO findings (file, line, severity, message, suggestion)
      VALUES (?, ?, ?, ?, ?)
    `);

    for (const finding of findings) {
      stmt.run(
        finding.file,
        finding.line,
        finding.severity,
        finding.message,
        finding.suggestion
      );
    }
  }

  private async alert(criticalFindings: AuditFinding[]): Promise<void> {
    // Send to Slack, email, etc.
    console.log('CRITICAL FINDINGS:', criticalFindings);
  }

  private sleep(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}

// Run the auditor
const auditor = new ContinuousCodeAuditor('./src');
auditor.start();
```

## Deployment Patterns

### Pattern 1: Daemon Process (Node.js)

```bash
# Use PM2 for process management
npm install -g pm2

# Start the agent as a daemon
pm2 start agent.js --name "persistent-agent"

# Monitor
pm2 logs persistent-agent
pm2 monit
```

### Pattern 2: Docker Container

```dockerfile
FROM node:20-slim

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .

# Health check
HEALTHCHECK --interval=30s --timeout=10s \
  CMD curl -f http://localhost:3000/health || exit 1

CMD ["node", "agent.js"]
```

```yaml
# docker-compose.yml
version: '3.8'
services:
  agent:
    build: .
    restart: unless-stopped
    environment:
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
    volumes:
      - ./data:/app/data  # Persist SQLite
    depends_on:
      - qdrant

  qdrant:
    image: qdrant/qdrant
    ports:
      - "6333:6333"
    volumes:
      - qdrant_data:/qdrant/storage

volumes:
  qdrant_data:
```

### Pattern 3: Kubernetes CronJob (Periodic)

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: code-auditor
spec:
  schedule: "0 * * * *"  # Every hour
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: auditor
            image: your-registry/code-auditor:latest
            env:
            - name: ANTHROPIC_API_KEY
              valueFrom:
                secretKeyRef:
                  name: anthropic-secrets
                  key: api-key
          restartPolicy: OnFailure
```

## Self-Improvement Loop

Persistent agents can improve over time by learning from their experiences:

```typescript
class SelfImprovingAgent {
  private memory: MemorySystem;
  private performanceMetrics: Map<string, number[]> = new Map();

  async reflect(): Promise<void> {
    // Analyze recent performance
    const recentActions = await this.memory.getRecent(50);

    const successRate = this.calculateSuccessRate(recentActions);
    const commonFailures = this.findPatterns(
      recentActions.filter(a => a.metadata.success === false)
    );

    // Store insights as long-term memory
    if (commonFailures.length > 0) {
      await this.memory.storeLesson(
        `Avoid: ${commonFailures.join(', ')}`,
        'failure_patterns'
      );
    }

    // Adjust strategies based on success rates
    const strategies = await this.memory.searchLongTerm('strategy');
    for (const strategy of strategies) {
      const newConfidence = this.calculateConfidence(
        strategy,
        recentActions
      );
      await this.memory.updateConfidence(strategy.id, newConfidence);
    }
  }

  private calculateSuccessRate(actions: MemoryEntry[]): number {
    const successful = actions.filter(a => a.metadata.success).length;
    return successful / actions.length;
  }

  private findPatterns(failures: MemoryEntry[]): string[] {
    // Use Claude to analyze failure patterns
    // Returns common themes in failures
    return [];
  }
}
```

## Monitoring & Observability

### Metrics to Track

```typescript
interface AgentMetrics {
  // Operational
  uptime_seconds: number;
  iterations_total: number;
  errors_total: number;

  // Performance
  avg_iteration_duration_ms: number;
  memory_usage_mb: number;
  token_usage_total: number;

  // Effectiveness
  goals_completed: number;
  success_rate: number;
  lessons_learned: number;
}
```

### Prometheus Metrics

```typescript
import { Counter, Gauge, Histogram } from 'prom-client';

const iterationCounter = new Counter({
  name: 'agent_iterations_total',
  help: 'Total number of agent iterations',
});

const errorCounter = new Counter({
  name: 'agent_errors_total',
  help: 'Total number of errors',
  labelNames: ['error_type'],
});

const iterationDuration = new Histogram({
  name: 'agent_iteration_duration_seconds',
  help: 'Duration of each iteration',
  buckets: [0.1, 0.5, 1, 5, 10, 30, 60],
});

const memorySize = new Gauge({
  name: 'agent_memory_entries',
  help: 'Number of entries in memory',
  labelNames: ['memory_type'],
});
```

## Cost Considerations

| Component | Approximate Cost | Notes |
|-----------|-----------------|-------|
| Claude API (Sonnet) | ~$0.003/1K input, $0.015/1K output | Primary cost driver |
| Vector DB (Qdrant Cloud) | $0.025/GB/month | Or self-host for free |
| Embeddings (OpenAI) | $0.00002/1K tokens | Minimal cost |
| Compute (EC2 t3.medium) | ~$30/month | For orchestration |

**Optimization tips:**
- Use prompt caching for repeated context
- Batch similar operations
- Use Haiku for simple classification tasks
- Compress memory before storing

## Security Considerations

1. **API Key Rotation** - Rotate keys regularly, use secrets management
2. **Tool Permissions** - Minimal necessary permissions for each agent
3. **Output Validation** - Validate agent outputs before executing
4. **Rate Limiting** - Prevent runaway costs
5. **Audit Logging** - Track all agent actions

## See Also

- [[majestic-tools]] - Agent SDK guide and scaffolding
- [[Multi-Agent-Workflows]] - Coordinating multiple agents
- [[majestic-engineer]] - Session management (handoff/pickup)
- [Claude Agent SDK Documentation](https://platform.claude.com/docs/en/agent-sdk/overview)

[[Home]]
