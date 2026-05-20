# Domain 5 — Orchestrate Multi-Agent Coordination

> **Trọng số: 15–20%** · Orchestration patterns, agent isolation, conflict resolution, handoff, lifecycle management.

---

## 1. Tổng quan domain

Khi 1 agent không đủ, ta cần **multiple agents** làm việc cùng nhau. Domain này dạy:
- Patterns để orchestrate
- Isolate agents để tránh xung đột
- Resolve conflict khi xảy ra
- Observability cho multi-agent system
- Lifecycle: add / update / replace / retire

4 chủ đề:
1. **Orchestration patterns + agent isolation + conflict resolution**
2. **Observability + document handoffs**
3. **Detect failed/stalled executions + recovery patterns**
4. **Agent lifecycle management**

---

## 2. Orchestration Patterns

### 2.1. Sequential (Pipeline)

```
Agent A ──► Agent B ──► Agent C
(Plan)     (Code)      (Review)
```

- Use case: Mỗi step depend on previous output
- GitHub example: Issue triage agent → Implementation agent → Review agent
- Pros: Đơn giản, dễ debug
- Cons: Chậm (không parallel), bottleneck nếu agent nào fail

### 2.2. Parallel (Fan-out / Fan-in)

```
            ┌──► Agent A (backend) ──┐
Coordinator ┼──► Agent B (frontend) ─┼──► Merge
            └──► Agent C (docs) ─────┘
```

- Use case: Independent subtasks, không depend lẫn nhau
- GitHub example: Multi-package monorepo update — 1 agent/package
- Pros: Fast (parallel execution)
- Cons: Cần coordination để merge results, file ownership phải distinct

### 2.3. Hierarchical (Lead + Subagents)

```
       Lead Agent
       (planner)
      /    |    \
    Sub1  Sub2  Sub3
   (impl) (test) (doc)
```

- Use case: Complex task, lead breakdown thành subtasks
- GitHub example: Copilot SDK với custom subagents (researcher, editor, reviewer)
- Pros: Modular, scope rõ ràng
- Cons: Lead trở thành single point of failure / bottleneck

### 2.4. Event-driven (Reactive)

```
Event (issue created, PR opened, label added)
   │
   ▼
Webhook / Workflow trigger
   │
   ▼
Agent reacts (no central coordinator)
```

- Use case: Loosely coupled, async response
- GitHub example: GitHub Actions trigger different agents based on labels/events
- Pros: Decoupled, scalable
- Cons: Hard to trace flow, debugging khó

### 2.5. Hybrid

Real systems thường mix patterns. Vd:
- Top-level: Event-driven (issue label triggers)
- Mid-level: Hierarchical (lead breaks down)
- Bottom-level: Parallel (subagents work concurrently)

---

## 3. Agent Isolation

### 3.1. Why isolate?

Without isolation:
- 2 agents sửa cùng file → conflict
- Agent A's bug taint Agent B's context
- Failure cascade nếu agent share resource

### 3.2. Isolation primitives

| Primitive | Cách isolate |
|-----------|--------------|
| **Git worktree** | Mỗi agent own copy of repo |
| **Branch** | Mỗi agent own branch (vd: `copilot/agent-a/*`) |
| **File ownership** | Glob pattern define ai sửa file nào |
| **Job in workflow** | Mỗi job = fresh runner VM |
| **Sandbox env** | Vercel Sandbox, ephemeral VM cho execution |
| **Permissions scope** | Agent A có scope X, agent B scope Y |

### 3.3. File ownership pattern

```yaml
# Trong task spec
agents:
  - name: backend-agent
    owns: ["src/api/**", "src/models/**"]

  - name: frontend-agent
    owns: ["src/components/**", "src/pages/**"]

  - name: docs-agent
    owns: ["docs/**", "README.md"]

  - name: tester-agent
    owns: ["tests/**"]  # đọc src/ nhưng không edit
```

**Quy tắc:** *No overlapping ownership*. Nếu cần thì lead handle file đó.

### 3.4. Tester agent special case

Tester agent đặc biệt:
- **Owns**: `tests/**` (chỉ test files)
- **Reads**: implementation files (để hiểu cần test gì)
- **Never edits**: implementation files (đó là việc của implementer)

→ Tránh tester "fix" implementation thay vì viết test cho bug.

---

## 4. Conflict Resolution

### 4.1. Common conflicts

| Conflict | Triệu chứng | Fix |
|----------|-------------|-----|
| **Overlapping code changes** | 2 agents edit same lines | File ownership clear hơn, hoặc lead handle |
| **Duplicated effort** | Cùng task được 2 agents pick | Task locking (label, assignee) |
| **Contradictory outputs** | Researcher A nói X, B nói Y | Lead synthesize, document disagreement |
| **Shared resource contention** | Multiple agents acquire same lock | Queue, backoff, scheduling |
| **Inconsistent state** | Agent đọc cache stale | Re-fetch ground truth |

### 4.2. Resolution strategies

**1. Prevent (best)**
- Clear ownership rules
- Lock mechanism trước khi work start
- Distinct branches/worktrees

**2. Detect**
- CI catches conflicts (merge conflict, test fail)
- Cross-agent communication channel
- Periodic state sync

**3. Resolve**
- Lead arbitrates
- Escalate to human if lead can't decide
- Document decision trong issue/PR

### 4.3. Conflict escalation flow

```
Conflict detected
   │
   ▼
Try auto-resolve (vd: git rerere)
   │
   ▼ Fail
   │
Lead agent arbitrates
   │
   ▼ Cannot decide
   │
Escalate to human (label "needs-human", tag CODEOWNER)
   │
   ▼
Pause both agents until resolved
```

---

## 5. Observability for Multi-Agent

### 5.1. Per-agent observability

Mỗi agent cần:
- **Session log** (reasoning chain)
- **Workflow run logs** (execution detail)
- **Commit/PR trail** (artifacts produced)
- **Status updates** (in_progress / done / blocked)

### 5.2. System-level observability

```
┌─────────────────────────────────────────┐
│       Multi-Agent System Dashboard      │
├─────────────────────────────────────────┤
│ Agent A  │ Running   │ task-1 │ 2 min  │
│ Agent B  │ Done      │ task-2 │ -      │
│ Agent C  │ Blocked   │ task-3 │ 5 min  │
│ Agent D  │ Failed    │ task-4 │ -      │
├─────────────────────────────────────────┤
│ Active tasks: 4    Conflicts: 0         │
│ Avg duration: 8min Failures (24h): 2   │
└─────────────────────────────────────────┘
```

GitHub primitives:
- **Workflow runs view** — see all agent workflows
- **Pull requests view** với filter by author = `copilot[bot]`
- **Audit log** cho org-level events
- **Insights** (org-level analytics)

### 5.3. Document handoffs

Khi Agent A done → Agent B pick up, cần document:

```markdown
## Handoff: Agent A → Agent B

### From: backend-agent
**Status:** DONE
**Output artifacts:**
- Branch: `copilot/feature-x-backend`
- PR: #1234 (draft)
- New API endpoints: `/api/v2/users/*` (documented in OpenAPI)
- Migration: `db/migrations/20260520_add_users.sql`

**Decisions made:**
- Chose UUID over auto-increment for user IDs (reason: cross-shard)
- Soft-delete via `deleted_at` column

**Known limitations:**
- Auth middleware chưa wire (intentional, frontend agent will)
- Tests cover happy path only

### To: frontend-agent
**Picking up from:** PR #1234
**Expected to:**
- Build UI components consuming `/api/v2/users/*`
- Wire auth flow
- Add E2E tests cho user journey
```

---

## 6. Detect Failed / Stalled Executions

### 6.1. Failure signals

| Signal | Meaning |
|--------|---------|
| Workflow run fails | Execution error |
| Status check timeout | Hang/stuck |
| No commit on branch X for N hours | Agent stalled |
| PR open without activity | Stuck waiting |
| Repeated retry on same step | Loop, không progress |

### 6.2. Recovery patterns

| Pattern | Use case |
|---------|----------|
| **Rollback** | Revert changes, restore last known good state |
| **Retry with backoff** | Transient error, try again later |
| **Restart from checkpoint** | Resume từ last durable state |
| **Reassign** | Move task sang agent khác |
| **Human-in-the-loop** | Escalate, pause until human acts |
| **Circuit breaker** | Stop trying nếu failure rate quá cao |

### 6.3. Rollback patterns

```yaml
# Plan with rollback baked in
plan:
  steps:
    - id: migrate-db
      action: run_migration
      rollback: rollback_migration
    - id: deploy-api
      action: deploy_new_version
      rollback: redeploy_previous_version
    - id: smoke-test
      action: run_smoke_tests
      on_fail: trigger_rollback_chain
```

→ Mỗi step **declarative rollback** → recovery automated.

---

## 7. Agent Lifecycle Management

### 7.1. Phases

```
ADD ──► UPDATE ──► REPLACE ──► RETIRE
 │        │         │           │
 └─ Đăng  └─ Tune  └─ Swap     └─ Remove
    ký      definition  new       reference
    agent   theo data   version   safely
```

### 7.2. Add new agent

1. Define agent spec (custom agent markdown)
2. Test in isolated env (sandbox repo)
3. Pilot với limited scope (1 team, 1 repo)
4. Gradual rollout (more teams, more repos)
5. Document trong agent catalog

### 7.3. Update agent

- Version definition (semantic versioning)
- Test changes vs baseline
- Communicate breaking changes
- Provide migration path nếu config change

### 7.4. Replace agent

- New agent runs alongside old (canary)
- Compare metrics
- Switch traffic gradually
- Keep old as fallback period
- Deprecate old after stable

### 7.5. Retire agent

- Announce deprecation timeline
- Stop accepting new tasks
- Drain in-flight tasks
- Archive session logs
- Remove from registry / allow list
- Update docs

---

## 8. Multi-Agent trên GitHub: Practical Patterns

### 8.1. Issue triage → implementation → review chain

```yaml
# Workflow chain
1. Issue created with template
2. Triage agent labels + assigns priority
3. If "good-first-issue" → invoke implementation agent
4. Implementation agent opens draft PR
5. Review agent does first-pass review
6. CODEOWNERS notified for human review
7. Merge after human approval
```

### 8.2. Worktree-based parallel implementation

```bash
# Lead creates worktrees
git worktree add ../feature-backend copilot/backend
git worktree add ../feature-frontend copilot/frontend
git worktree add ../feature-docs copilot/docs

# Each agent works in own worktree → no conflicts
```

### 8.3. Copilot SDK sub-agents pattern

```typescript
customAgents: [
  {
    name: "researcher",
    tools: ["grep", "glob", "view"],
    prompt: "Explore codebase, answer questions"
  },
  {
    name: "implementer",
    tools: ["view", "edit", "bash"],
    prompt: "Implement features per spec"
  },
  {
    name: "reviewer",
    tools: ["view"],
    prompt: "Review changes for quality and security"
  }
]
```

Runtime tự **infer** agent nào phù hợp dựa trên task description.

---

## 9. Câu hỏi tự kiểm tra

1. ✅ 4 orchestration patterns chính?
2. ✅ Tại sao tester agent KHÔNG edit implementation files?
3. ✅ 3 conflict resolution strategies (prevent / detect / resolve)?
4. ✅ Handoff document phải có những thông tin gì?
5. ✅ 6 recovery patterns khi agent fail?
6. ✅ Khác biệt giữa "update" vs "replace" agent?
7. ✅ File ownership pattern dùng để làm gì?

## 10. Resources đào sâu

- MS Learn: [Designing Agent Architecture and SDLC Integration](https://learn.microsoft.com/en-us/training/modules/design-agent-architecture-integration/)
- GitHub Docs: [Custom agents SDK](https://docs.github.com/en/copilot/how-tos/copilot-sdk/use-copilot-sdk/custom-agents)
- Concept: Agent worktree isolation (Claude Code analog)
