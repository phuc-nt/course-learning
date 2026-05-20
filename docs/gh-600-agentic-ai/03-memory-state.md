# Domain 3 — Manage Memory, State, and Execution

> **Trọng số: 10–15%** · Quản lý memory (short-term, long-term, external), persist state, share context, ngăn context drift.

---

## 1. Tổng quan domain

Agent dài hạn cần **memory** và **state** để:
- Không quên context trong long-running task
- Resume sau khi bị interrupt
- Share understanding giữa multiple agents
- Tránh repeat questions / repeat work

3 chủ đề:
1. **Memory types** — short/long/external, scope, expiration, pruning, reset
2. **State persistence** — durable artifacts, resume work, detect context drift
3. **State sharing** — prevent conflicting/stale context

---

## 2. Memory Types

### 2.1. Phân loại theo lifetime

| Loại | Lifetime | Scope | Ví dụ |
|------|----------|-------|-------|
| **Short-term** | 1 conversation/session | Current task | Recent chat messages, current PR context |
| **Long-term** | Persistent qua sessions | Repo hoặc user | Coding conventions, user preferences |
| **External** | Persistent, external system | Cross-system | Vector DB, RAG store, ticket system |

### 2.2. Copilot Memory architecture (GitHub-specific)

GitHub Copilot phân memory thành **2 categories**:

**A. Repository-level facts**
- "Facts about a repository, such as coding conventions, architectural decisions, build commands, and project-specific rules"
- **Shared across all users** có repo access
- Confined to origin repo — "facts can only be used in operations on the same repository, preserving privacy and security"

**B. User-level preferences**
- "Implied or stated personal preferences about how a user wants to interact with Copilot"
- **Isolated per user** (Pro/Pro+ plans only)
- Apply across **all repos** for that user

### 2.3. Expiration & Pruning

GitHub Copilot Memory tự động cleanup:
> "Any stored fact or preference that goes unused is automatically deleted after **28 days**"

- Timer **reset** khi Copilot successfully validate và apply entry
- Mục đích: tránh stale info gây sai sót

### 2.4. Persistence & Validation

Cả 2 memory types đều dùng **citations** cho accountability:

| Memory type | Citation source |
|-------------|-----------------|
| Repository facts | Code commits trong repo |
| User preferences | Direct user quotes |

**Validation flow:**
- Repository facts có thể origin từ **unmerged PR**
- Validation check: behavior không bị affect **trừ khi current codebase substantiate info**
- Stale fact → bị skip (không crash, không sai)

### 2.5. Cross-feature knowledge sharing

Info discover bởi 1 Copilot feature → accessible bởi feature khác → **cumulative learning across interactions**.

→ Đây là điểm khác biệt: Copilot Memory KHÔNG silo theo feature, mà unified.

---

## 3. State Management

### 3.1. State = durable artifacts

State của agent KHÔNG nên chỉ ở memory ephemeral. Phải có **durable artifacts**:

| State | Durable artifact trong GitHub |
|-------|-------------------------------|
| Current plan | PR description |
| Progress | Checkbox list trong PR/issue |
| Decisions made | Commit messages, PR comments |
| Errors encountered | Session log, workflow run logs |
| Context discovered | Memory entries, doc updates |

### 3.2. Capture progress as durable artifacts

Pattern: every meaningful step → leave a trace.

```markdown
## Implementation Progress

- [x] Phase 1: Update dependency
- [x] Phase 2: Update import statements (12 files changed)
- [x] Phase 3: Run unit tests — 2 failures found
- [ ] Phase 4: Fix failing tests
- [ ] Phase 5: Update integration tests
- [ ] Phase 6: Update docs

### Notes
- Test failure in `auth.test.ts:45` — root cause: API signature changed
- Decision: bump to v5 directly instead of v4 (per discussion in #1234)
```

→ Bất kỳ ai (human hay agent kế nhiệm) đều có thể **resume từ chỗ dở**.

### 3.3. Resume work

Khi agent bị interrupt (timeout, error, human override):
1. Load durable state từ PR/issue
2. Identify last completed step
3. Verify state vẫn valid (nothing changed bên ngoài)
4. Continue từ next step

**Anti-pattern:** restart from scratch → waste work + risk of inconsistency.

### 3.4. Detect context drift

**Context drift** = state agent có khác với state thực tế của system.

Ví dụ:
- Agent nghĩ branch tên `feature/x`, nhưng đã bị rename
- Agent nghĩ dependency là v4, nhưng human đã bump lên v5
- Agent nghĩ test pass, nhưng CI vừa fail trên main

**Detection patterns:**
- Re-fetch ground truth trước mỗi major action (`git fetch`, query API)
- Verify checksums / version stamps
- Compare cached state với live state, alert nếu diverge

---

## 4. Sharing State Between Agents

### 4.1. Why share state?

Multi-agent system → cần shared understanding để tránh:
- Conflicting changes (2 agents sửa cùng file khác cách)
- Duplicated effort (cùng làm 1 việc)
- Contradictory outputs (researcher nói X, implementer giả định Y)

### 4.2. Shared state primitives

| Primitive | Vai trò |
|-----------|---------|
| **PR description** | Single source of truth cho task |
| **Linked issue** | Long-running context, persistent qua nhiều PR |
| **CODEOWNERS** | Định nghĩa ai/agent nào own file nào |
| **Commit history** | Append-only log of decisions |
| **Repository Memory entries** | Shared facts |
| **Session log** | Multi-agent execution trace |

### 4.3. Prevent conflicting / stale context

**Patterns:**

| Pattern | Cách dùng |
|---------|-----------|
| **File ownership** | Mỗi agent own distinct files (glob pattern) |
| **Lock mechanism** | "in_progress" label trên issue/PR |
| **Sequential handoff** | Agent A done → trigger Agent B (workflow chain) |
| **Read-then-act** | Re-fetch state ngay trước khi act |
| **Optimistic concurrency** | Check etag/sha trước khi update |

### 4.4. Anti-patterns

- **Cached state forever** — không invalidate khi underlying thay đổi
- **In-memory only** — mất khi process restart
- **No version stamp** — không detect được divergence
- **Broadcast state without ownership** — ai cũng modify được → race condition

---

## 5. Memory Scoping Best Practices

### 5.1. Choose the right scope

| Info type | Scope đúng |
|-----------|------------|
| "We use 2-space indent" | Repo-level fact |
| "User prefers verbose explanations" | User-level preference |
| "Current PR is #1234" | Short-term (session only) |
| "API key for staging" | NOT memory — use secrets |
| "Customer PII" | NOT memory — privacy risk |

### 5.2. Memory reset

Khi nào reset memory:
- Project pivot / breaking architecture change
- Convention update (vd: chuyển từ 2-space sang 4-space)
- Security incident (lo ngại leak)
- User request explicit

GitHub Copilot Memory: 28 ngày unused auto-prune. Manual reset cũng available.

---

## 6. Execution State trong GitHub Actions

### 6.1. Workflow state

GitHub Actions không có persistent state by default. Pass state qua:

| Mechanism | Use case |
|-----------|----------|
| **Outputs** | Job → job trong same workflow run |
| **Artifacts** | File output, persist qua workflow runs |
| **Cache** | Reusable computation (vd: deps) |
| **Repository variables** | Cross-workflow config |
| **Issue/PR labels** | State machine signal |

### 6.2. Cross-job handoff

```yaml
jobs:
  plan:
    outputs:
      plan_json: ${{ steps.gen-plan.outputs.plan }}
    steps:
      - id: gen-plan
        run: |
          PLAN=$(generate_plan)
          echo "plan=$PLAN" >> $GITHUB_OUTPUT

  execute:
    needs: plan
    steps:
      - run: |
          echo "Plan: ${{ needs.plan.outputs.plan_json }}"
          execute_plan "${{ needs.plan.outputs.plan_json }}"
```

→ Plan trong job 1 trở thành input cho job 2 → **state-as-data pattern**.

---

## 7. Mapping với Claude Code

| Claude Code | GitHub Copilot |
|-------------|----------------|
| `MEMORY.md` + `memory/` folder | Copilot Memory (repo facts + user prefs) |
| `plans/{slug}/plan.md` | PR description với progress checklist |
| Auto memory load on session start | Cross-feature knowledge sharing |
| Manual `/remember` command | Implicit/explicit citation-based capture |
| 28 ngày... | KHÔNG có (Claude Code persist forever cho đến khi xóa) |

---

## 8. Câu hỏi tự kiểm tra

1. ✅ Phân biệt repository-level facts vs user-level preferences trong Copilot Memory.
2. ✅ Thời gian auto-prune memory không dùng là bao nhiêu? (28 ngày)
3. ✅ Citation đóng vai trò gì trong memory validation?
4. ✅ Liệt kê 3 primitives để share state giữa agents.
5. ✅ Context drift là gì? 2 cách detect?
6. ✅ Khi nào info KHÔNG nên lưu vào memory?
7. ✅ Cross-job handoff trong GitHub Actions dùng cơ chế gì?

## 9. Resources đào sâu

- GitHub Docs: [Copilot Memory](https://docs.github.com/en/copilot/concepts/agents/copilot-memory)
- GitHub Docs: [Designing reliable workflows](https://docs.github.com/en/actions)
