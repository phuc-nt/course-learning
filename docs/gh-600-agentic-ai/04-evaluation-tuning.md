# Domain 4 — Perform Evaluation, Error Analysis, and Tuning

> **Trọng số: 15–20%** · Định nghĩa success, phân tích failures, tune behavior.

---

## 1. Tổng quan domain

Agent KHÔNG hoàn hảo. Cần hệ thống để:
- **Đánh giá** output có đúng goal không
- **Phân tích lỗi** khi fail
- **Tune behavior** dựa trên data, không phải intuition

3 chủ đề:
1. **Define success criteria** — qualitative + quantitative signals
2. **Failure analysis** — từ logs/traces, classify root causes
3. **Tune behavior** — revise instructions, refine memory, refine tool usage

---

## 2. Success Criteria

### 2.1. Qualitative vs Quantitative signals

| Loại | Ví dụ | Khi nào dùng |
|------|-------|--------------|
| **Quantitative** | Test pass rate 100%, build time < 5min, 0 critical CVEs | Có metric đo được |
| **Qualitative** | "Code readable", "Doc clear", "UX intuitive" | Cần human judgment |

**Quy tắc:** Quantitative > Qualitative khi có thể. Nhưng đừng over-quantify — một số thứ chỉ human đánh giá được.

### 2.2. GitHub signals dùng cho evaluation

| Signal | Loại |
|--------|------|
| **Build status check** | Pass/fail |
| **Test status check** | Pass/fail + coverage % |
| **Lint status check** | Pass/fail + warning count |
| **CodeQL scanning** | New vulnerabilities count |
| **Secret scanning** | Secrets detected count |
| **Dependency review** | New high/critical CVEs |
| **Code review** | Approved / requested changes / commented |
| **Push protection** | Block events |
| **Performance benchmarks** | Custom metrics |

### 2.3. Automated scanning tools

Built-in trong GitHub:
- **CodeQL** — semantic code analysis, find vulnerabilities
- **Secret scanning** — detect hardcoded credentials
- **Dependency review** — block PR có new vulnerable deps
- **Push protection** — block commits với supported secret patterns

3rd party qua status check:
- SAST/DAST tools (Snyk, Veracode...)
- Performance/load testing (k6, JMeter)
- Accessibility audit (axe, Lighthouse)

### 2.4. Success criteria phải explicit

```yaml
# BAD — vague
success: "Code looks good"

# GOOD — explicit, measurable
success_criteria:
  required:
    - "CI status checks pass (build, test, lint)"
    - "CodeQL: 0 new High/Critical findings"
    - "Test coverage delta >= 0%"
    - "At least 1 human reviewer approved"
  recommended:
    - "PR description follows template"
    - "Linked to original issue"
```

---

## 3. Failure Analysis

### 3.1. Sources of failure data

| Source | Info |
|--------|------|
| **Workflow run logs** | Execution detail step-by-step |
| **Session log** (Copilot) | Agent reasoning chain |
| **Audit log** | Org-level events, permission changes |
| **Status check results** | Test/build/scan outputs |
| **PR review feedback** | Human-identified issues |
| **Production logs** | Post-deploy issues |

### 3.2. Classify root causes

Phân loại failure để fix đúng chỗ:

| Root cause | Định nghĩa | Cách fix |
|------------|------------|----------|
| **Reasoning errors** | Agent hiểu sai goal, sai logic | Refine prompt, add examples |
| **Tool misuse** | Dùng sai tool, sai param | Restrict tools, add usage examples |
| **Context issues** | Missing/stale context | Refresh memory, expand context |
| **Permission errors** | Thiếu quyền | Adjust permissions (đừng over-grant) |
| **Environment errors** | Network, secrets, runtime | Fix env config |
| **External system errors** | API down, rate limit | Add retry/circuit breaker |

### 3.3. Failure analysis workflow

```
1. COLLECT
   ├── Session log
   ├── Workflow run log
   ├── PR diff
   └── Review feedback

2. CLASSIFY
   ├── Reasoning? Tool? Context? Env?
   └── Frequency: one-off vs recurring?

3. PRIORITIZE
   ├── Severity (critical bug vs minor)
   └── Frequency (recurring more important)

4. ACTION
   ├── Reasoning → refine prompt
   ├── Tool → restrict/expand tool list
   ├── Context → memory entries
   └── Env → config fix
```

### 3.4. Pattern: failure classification example

```
Failure: Agent đề xuất delete file `legacy/auth.ts`, breaking prod login

Investigation:
- Session log: agent reasoning "file unused, no references found"
- Reality: file dynamically required qua string literal, grep missed
- Tool used: `grep` only, không có call graph analysis

Classification:
- Reasoning error: false confidence on "no references"
- Tool misuse: chỉ dùng text search cho dynamic require check

Fix:
- Prompt: "Khi xóa file, MUST run runtime tests + check dynamic requires"
- Tool: add semantic search / call graph tool (vd: gkg)
- Guardrail: require human approval cho file deletion trong /legacy/*
```

---

## 4. Tuning Agent Behavior

### 4.1. 3 levers chính

| Lever | Khi nào dùng |
|-------|--------------|
| **Revise instructions** (prompt, system prompt, custom agent definition) | Reasoning errors, scope drift |
| **Refine memory** (add/remove repo facts, user prefs) | Context issues, repeated questions |
| **Refine tool usage** (restrict/expand tools, add tool docs) | Tool misuse, missing capability |

### 4.2. Revise instructions

Patterns:
- **Add explicit DO/DON'T** với examples
- **Add success criteria checklist** vào prompt
- **Add anti-pattern warnings** ("DO NOT do X because Y")
- **Add escalation triggers** ("IF X THEN escalate")

```markdown
# Before
You are a code reviewer. Review the PR.

# After (revised)
You are a code reviewer. Review the PR.

DO:
- Check security implications (auth, input validation, secrets)
- Verify tests cover happy + edge cases
- Run linter mentally

DON'T:
- Approve PR with new dependencies without explicit dep review
- Bikeshed style preferences if linter passed
- Comment on changes outside the PR diff

ESCALATE to human:
- IF PR touches /security/* or /auth/* → request CODEOWNERS review
- IF you're uncertain → comment "need human review" rather than approve
```

### 4.3. Refine memory

| Action | Khi nào |
|--------|---------|
| **Add** repo fact | Pattern xuất hiện nhiều lần, agent miss |
| **Update** repo fact | Convention thay đổi |
| **Remove** repo fact | Outdated, gây sai |
| **Add** user preference | User repeat correction nhiều lần |

### 4.4. Refine tool usage

- **Restrict tools** khi agent dùng wrong tool causing damage
- **Add tool descriptions** với examples để agent select đúng
- **Add new tools** khi missing capability (vd: thêm MCP server)
- **Remove deprecated tools** để tránh confusion

### 4.5. A/B test changes

Khi tune behavior, đo trước/sau:

| Metric | Mục tiêu |
|--------|----------|
| PR approval rate (no requested changes) | ↑ |
| CI failure rate | ↓ |
| Mean time to merge | ↓ |
| Rollback rate | ↓ |
| Human intervention count per task | ↓ |

---

## 5. Custom Agent Tuning (Implementation Planner Example)

GitHub có **customization library** với example custom agents. Implementation Planner là 1 ví dụ điển hình cho structured evaluation.

### 5.1. Structure of well-tuned planner

```markdown
# implementation-planner.agent.md

## Overview Section
- Problem statement
- Success criteria
- Intended users

## Technical Approach
- Architecture decisions
- Key APIs
- Data structures
- Important trade-offs

## Implementation Plan
- Phase 1: Foundation (complexity: M, deps: none)
- Phase 2: Core Functionality (complexity: L, deps: Phase 1)
- Phase 3: Polish & Deploy (complexity: S, deps: Phase 2)

## Considerations
- Assumptions
- Constraints
- Potential risks

## Not Included
- Explicitly deferred features
- Non-essential items
```

### 5.2. Tuning loop

1. Run agent với current definition
2. Collect PRs/plans generated
3. Reviewer feedback → identify issues
4. Refine `implementation-planner.agent.md`
5. Re-run, measure improvement

---

## 6. Evaluation Anti-patterns

| Anti-pattern | Vì sao xấu |
|--------------|-----------|
| Evaluate dựa vào agent confidence | Confidence ≠ correctness |
| Single-metric evaluation | Optimize 1 metric, hurt others |
| No baseline | Không biết improvement có thật không |
| Skip failure analysis, chỉ retry | Recurring failure không bao giờ fix |
| Tune based on intuition | Bias, không data-driven |
| Change multiple variables 1 lúc | Không attribute được cause |

---

## 7. Câu hỏi tự kiểm tra

1. ✅ Phân biệt qualitative vs quantitative success signals.
2. ✅ Liệt kê 4 GitHub-native scanning tools.
3. ✅ 6 root causes của agent failure?
4. ✅ 3 levers để tune agent behavior?
5. ✅ Khi nào nên thêm vs xóa entry trong memory?
6. ✅ A/B test agent change cần đo metrics gì?
7. ✅ Implementation Planner agent structure có những section nào?

## 8. Resources đào sâu

- GitHub Docs: [Custom agents — Implementation Planner](https://docs.github.com/en/copilot/tutorials/customization-library/custom-agents/implementation-planner)
- GitHub Docs: [Code scanning with CodeQL](https://docs.github.com/en/code-security/code-scanning)
- GitHub Docs: [Secret scanning](https://docs.github.com/en/code-security/secret-scanning)
