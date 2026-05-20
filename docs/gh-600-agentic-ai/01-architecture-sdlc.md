# Domain 1 — Prepare Agent Architecture and SDLC Processes

> **Trọng số: 15–20%** · Thiết kế kiến trúc agent + tích hợp vào SDLC một cách an toàn, có thể giám sát.

---

## 1. Tổng quan domain

Domain này dạy cách **đặt nền móng kiến trúc** trước khi agent chạy thật. Trả lời các câu hỏi:

- Agent đứng ở đâu trong SDLC? (planning, coding, review, deploy, ops)
- Boundary giữa planning / reasoning / execution là gì?
- Làm sao đảm bảo agent có thể **inspect, control, intervene** mà không làm chậm delivery?

3 chủ đề chính:

1. **Tích hợp agent vào SDLC** — identify steps, mitigate anti-patterns, define inputs/outputs/success criteria
2. **Định ranh giới planning / reasoning / action** — tách planning khỏi execution, output structured plan, validate trước khi action
3. **Cấu hình observability & control** — autonomy level, inspectable artifacts, human intervention không làm chậm delivery

---

## 2. Agentic AI trong SDLC

### 2.1. Map agent responsibilities vào SDLC stages

| SDLC Stage | Agent có thể làm gì | Cần human gate? |
|------------|---------------------|-----------------|
| **Planning** | Phân tích issue, đề xuất implementation plan, breakdown task | ✅ Review plan |
| **Implementation** | Tạo branch, sửa code, commit, mở PR | ✅ Review PR |
| **Code review** | Comment đề xuất, gợi ý fix, security check | ⚠️ Không tự approve |
| **Testing** | Tạo unit test, chạy CI, phân tích failure | ⚠️ Test logic do human verify |
| **Deployment** | Tạo deploy PR, trigger workflow | ✅ Required reviewer cho prod env |
| **Monitoring/Ops** | Phân tích log, đề xuất fix, tạo incident issue | ✅ Action prod do human approve |

**Nguyên tắc vàng:** *Agent không phải replacement, mà là contributor.* Mọi rule cho human contributor (PR review, branch protection, CODEOWNERS) áp dụng cho agent.

### 2.2. Anti-patterns trong SDLC integration (sẽ ra trong exam)

| Anti-pattern | Hậu quả | Cách fix |
|--------------|---------|----------|
| Agent push thẳng vào `main` | Bypass evaluation, không có rollback dễ dàng | Force PR workflow + branch protection |
| Plan ẩn trong "agent brain" | Không inspectable, không review được | Output plan dưới dạng PR description / linked issue |
| Agent tự approve PR của chính nó | Không có human gate, closed loop | CODEOWNERS + required reviewers ≥ 1 human |
| Full repo access cho mọi agent | Blast radius lớn, vi phạm least-privilege | Scope theo repo / branch / workflow |
| Không có session log | Không trace được sai phạm | Bắt buộc audit trail (built-in với Copilot cloud agent) |
| Action ngay khi có plan | Bỏ qua bước validate plan | Tách `plan validated` → `action gated` |

---

## 3. Structured Tasks: Inputs / Outputs / Success Criteria

### 3.1. Anatomy của một agent task tốt

Một task gửi cho agent cần được **structured** rõ ràng, KHÔNG dạng "do whatever you think is right":

```yaml
# Ví dụ: task spec gửi cho agent
task:
  goal: "Update dependency lodash from 4.17.20 to latest"

  inputs:
    repository: "myorg/myapp"
    branch: "main"
    file_scope: ["package.json", "package-lock.json"]
    constraints:
      - "Không break existing API usage"
      - "Tất cả tests phải pass"

  outputs:
    - branch: "copilot/update-lodash"
    - pr_description: structured plan với scope + rollback path
    - changed_files: [package.json, package-lock.json, /tests/*]

  success_criteria:
    - "CI checks pass (build, test, lint)"
    - "Security scan: no new High/Critical vulns"
    - "PR description có rollback instructions"
    - "Human reviewer approved"

  failure_paths:
    - "Nếu vuln xuất hiện → escalate, không merge"
    - "Nếu test fail → revise hoặc handoff human"
```

### 3.2. Tại sao "success criteria" quan trọng?

Không có success criteria rõ → agent không biết **khi nào dừng**, dễ rơi vào 2 case:
- **Under-deliver:** dừng quá sớm, để task dở dang
- **Over-deliver:** scope creep, sửa thêm những thứ không ai yêu cầu

Success criteria + bounded scope = agent dừng đúng lúc + reviewer biết chính xác cần kiểm cái gì.

---

## 4. Tách Planning / Reasoning / Execution

### 4.1. Tại sao phải tách?

Khi agent vừa plan vừa execute trong cùng 1 step → mất khả năng:
- **Inspect plan** trước khi action xảy ra
- **Validate plan** với human/policy
- **Audit** quyết định nào dẫn đến action nào

### 4.2. Pattern "Plan → Validate → Act"

```
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│   PLAN      │ ───► │  VALIDATE   │ ───► │    ACT      │
│ (reasoning) │      │ (human or   │      │ (execution) │
│             │      │  policy)    │      │             │
└─────────────┘      └─────────────┘      └─────────────┘
       │                    │                    │
       ▼                    ▼                    ▼
   Structured            Approval            Bounded actions
   artifact              gate                in repo/branch
   (PR desc,             (CODEOWNERS,         scope
    issue)               required check)
```

**Practical pattern trong GitHub:**
1. Agent tạo **draft PR** với plan trong description
2. CODEOWNERS được auto-assign để review plan
3. Sau khi human approve plan → agent push commits (execute)
4. CI chạy → evaluation
5. Human review final → merge

### 4.3. Inspectable artifacts

Mỗi phase phải để lại **artifact có thể inspect**:

| Phase | Artifact |
|-------|----------|
| Plan | PR description, linked issue, checklist trong issue body |
| Reasoning | Session log (Copilot cloud agent built-in), commit message detailed |
| Execution | Commits (signed, có Copilot là author), file diffs |
| Evaluation | CI run logs, code scanning SARIF, review comments |

**Nguyên tắc:** *Nếu một phase không có artifact → phase đó không tồn tại với observability.*

---

## 5. Observability & Control Configuration

### 5.1. Autonomy levels

Agent autonomy không phải binary (yes/no) mà có **spectrum**:

```
Suggestion-only ──► Approval-gated ──► Auto-with-rollback ──► Full autonomy
   (Copilot           (PR with         (auto-merge nếu       (chỉ cho
    completion)        required         pass all checks)      sandbox/dev)
                       review)
```

Chọn autonomy level theo:
- **Risk của action** (read-only vs write-prod)
- **Reversibility** (revertible vs irreversible)
- **Blast radius** (1 file vs nhiều service)

### 5.2. Human intervention không làm chậm delivery

Anti-pattern: bắt human approve mọi micro-action → chậm + reviewer fatigue.
Pattern tốt: **right-size approval points**.

| Action | Approval cần |
|--------|--------------|
| Đọc file, search code | Không cần |
| Tạo branch, commit dev code | Không cần (đã bị bound trong branch) |
| Merge vào `main` | Required reviewer (CODEOWNERS) |
| Deploy staging | Maybe (auto nếu test pass) |
| Deploy production | ✅ Required environment reviewer |
| Run destructive command (drop table, rm -rf) | ✅ Explicit confirmation |

### 5.3. Configurable inspection points

Đặt **gates** tại các điểm có thể inspect và intervene:

```yaml
# .github/workflows/agent-pr-check.yml
on:
  pull_request:
    types: [opened, synchronize]
jobs:
  validate-agent-plan:
    if: github.actor == 'github-copilot[bot]'
    runs-on: ubuntu-latest
    steps:
      - name: Verify PR description has plan
        run: |
          if ! grep -q "## Plan" <<< "${{ github.event.pull_request.body }}"; then
            echo "::error::Agent PR thiếu plan section"
            exit 1
          fi
      - name: Verify rollback path documented
        run: |
          if ! grep -q "## Rollback" <<< "${{ github.event.pull_request.body }}"; then
            echo "::error::Agent PR thiếu rollback section"
            exit 1
          fi
```

---

## 6. GitHub-specific concepts cho Domain 1

### 6.1. Repository governance primitives

| Primitive | Vai trò trong agent governance |
|-----------|-------------------------------|
| **Branch protection** | Ngăn force push, require PR, require checks pass |
| **Repository rules / Rulesets** | Modern replacement cho branch protection, áp dụng cross-repo |
| **CODEOWNERS** | Auto-assign reviewer khi agent đụng vào path nhạy cảm |
| **Required status checks** | CI/test/scan phải pass mới merge được |
| **Environments + required reviewers** | Deploy gate cho prod |
| **Draft PRs** | Default cho agent PR — chưa ready review |
| **Push protection** | Ngăn agent commit secrets accidentally |

### 6.2. Copilot cloud agent firewall

Agent không chỉ bị giới hạn ở repo-level. **Network-level** cũng cần config:

- Copilot cloud agent chạy với **configurable firewall**
- Default: hạn chế external network access
- Admin có thể customize allowlist (vd: cho phép gọi internal API)
- Disable hoàn toàn chỉ khi cần thiết và có justification

**Đây là điểm hay ra trong exam:** phân biệt **repo-level governance** (PR, CODEOWNERS) với **environment-level governance** (firewall, secrets).

---

## 7. Mapping với kinh nghiệm Claude Code Skills

| Claude Code concept | GitHub Copilot equivalent |
|---------------------|---------------------------|
| Skill (`.claude/skills/*/SKILL.md`) | Custom agent (`.github/agents/*.agent.md`) |
| Plan (`plans/.../plan.md`) | PR description với structured plan |
| Plan validation (user approves plan mode) | CODEOWNERS review + required check |
| Subagent (`Task` tool) | Copilot SDK sub-agent với intent inference |
| Tool permissions (`.claude/settings.json`) | Workflow `permissions:` + MCP allow list |
| Hooks (PreToolUse, etc.) | Branch protection rules + status checks |

Kinh nghiệm Skill architecture rất gần với Copilot custom agents — chỉ khác **terminology** và **enforcement layer** (filesystem-based vs git-based).

---

## 8. Câu hỏi tự kiểm tra

1. ✅ Liệt kê 3 anti-patterns khi tích hợp agent vào SDLC.
2. ✅ Tại sao plan phải là "inspectable artifact" thay vì internal state?
3. ✅ Phân biệt repo-level governance vs environment-level governance.
4. ✅ Một task spec tốt cần có 4 thành phần gì?
5. ✅ Khi nào nên dùng draft PR vs ready PR cho agent?

## 9. Resources đào sâu

- MS Learn: [Designing Agent Architecture and SDLC Integration](https://learn.microsoft.com/en-us/training/modules/design-agent-architecture-integration/)
- GitHub Docs: [Prepare for custom agents](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents)
- GitHub Docs: [Customize agent firewall](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/customize-the-agent-firewall)
