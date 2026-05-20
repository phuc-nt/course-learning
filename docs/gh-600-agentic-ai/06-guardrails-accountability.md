# Domain 6 — Implement Guardrails and Accountability

> **Trọng số: 10–15%** · Risk classification, least-privilege, explicit authorization, preserve velocity.

---

## 1. Tổng quan domain

Domain này về **safety + governance** của agent. Trả lời:
- Phân loại action theo risk level → quyết định mức độ control
- Setup least-privilege access
- Khi nào cần explicit authorization?
- Giữ velocity (không bị slow down quá nhiều) bằng cách right-size approvals

3 chủ đề:
1. **Classify actions** theo operational/security/compliance risk, right-size human intervention
2. **Block policy violations**, least-privilege, explicit authorization cho irreversible changes
3. **Preserve velocity** — minimize approvals không materially giảm risk

---

## 2. Risk Classification

### 2.1. 3 risk dimensions

| Dimension | Hỏi gì |
|-----------|--------|
| **Operational risk** | Action có break system/service không? |
| **Security risk** | Action có expose data/credential không? |
| **Compliance risk** | Action có vi phạm policy/regulation không? |

### 2.2. Risk matrix

| Action | Operational | Security | Compliance | Overall | Gate cần |
|--------|-------------|----------|------------|---------|----------|
| Read file | Low | Low | Low | Low | None |
| Search code | Low | Low | Low | Low | None |
| Commit to dev branch | Low | Low | Low | Low | None |
| Open draft PR | Low | Low | Low | Low | None |
| Merge to main | Med | Low | Low | Med | Required review |
| Add new dependency | Med | High | Med | High | Dep review |
| Modify CI workflow | High | Med | Med | High | CODEOWNERS |
| Modify auth code | High | Critical | High | Critical | Required review + security scan |
| Modify CODEOWNERS | High | High | High | Critical | Manual approval, audit |
| Deploy to staging | Med | Low | Low | Med | Env protection (optional) |
| Deploy to production | Critical | High | High | Critical | Required env reviewer |
| Delete branch | Med | Low | Low | Med | Force prefix `copilot/` only |
| Drop DB table | Critical | High | Critical | Critical | NEVER auto (always human) |
| Force push to main | Critical | High | High | Critical | NEVER (block at branch protection) |

### 2.3. Right-size human intervention

**Quy tắc vàng:** mức độ approval proportional với risk.

| Risk level | Approval level |
|------------|----------------|
| Low | Auto (no approval) |
| Medium | Async approval (PR review) |
| High | Sync approval (real-time review) + multiple reviewers |
| Critical | Sync approval + audit log + post-action review |

**Anti-pattern:** require human cho mọi action → reviewer fatigue → "rubber stamp" approval (worse than no approval).

---

## 3. Least Privilege

### 3.1. Principle

Agent chỉ nên có **minimum permissions** cần để complete task — không hơn.

### 3.2. GitHub permissions layers

| Layer | Scope |
|-------|-------|
| **Repository permissions** | Read/Write/Admin |
| **Workflow `permissions:`** | Token scope cho workflow run |
| **Environment** | Secret scope + reviewer requirements |
| **CODEOWNERS** | Path-based review enforcement |
| **MCP allow list** | Tool access |
| **Firewall** | Network access |

### 3.3. Default GITHUB_TOKEN permissions

```yaml
# RECOMMEND: explicit, restrictive
permissions:
  contents: read           # default cho most jobs
  pull-requests: write     # chỉ khi cần comment/update PR
  issues: write            # chỉ khi cần update issue
  # KHÔNG grant: id-token, packages, deployments... trừ khi cần

# ANTI-PATTERN: full access
permissions: write-all     # BAD — blast radius cao
```

### 3.4. Secrets management

Built-in best practices từ "Build guardrails" doc:

- Store sensitive tokens là **GitHub Actions secrets**, không hardcode
- Dùng **dedicated Agents secrets** (org/repo level) cho data agent cần access
- **Reuse minimum**: secret cho prod KHÔNG dùng được trong dev workflow
- **Rotation**: rotate periodically
- **Push protection**: prevent commits chứa supported secret patterns
- **Secret scanning**: detect leaked secrets retroactively

### 3.5. Runner selection

- **GitHub-hosted runners**: fresh VM mỗi execution → isolated by default
- **Ephemeral self-hosted runners**: cleaned up after each job → safer than persistent
- **Persistent self-hosted runners**: ❌ AVOID — agent có thể leave artifacts/processes between runs

---

## 4. Block Policy Violations

### 4.1. Policy enforcement layers

```
┌──────────────────────────────────────┐
│ Pre-action layer                     │
│ - Branch protection rules            │
│ - Required status checks             │
│ - CODEOWNERS                          │
│ - MCP allow list                      │
│ - Firewall                            │
└──────────────────────────────────────┘
              │
              ▼ Block nếu vi phạm
┌──────────────────────────────────────┐
│ Action layer (agent executes)        │
└──────────────────────────────────────┘
              │
              ▼
┌──────────────────────────────────────┐
│ Post-action layer                    │
│ - Audit log                          │
│ - Secret scanning                    │
│ - Code scanning                      │
│ - Push protection                    │
└──────────────────────────────────────┘
```

### 4.2. Configuration file protection

**Critical files agent KHÔNG nên modify tự động:**

| File | Protection |
|------|------------|
| `.github/CODEOWNERS` | CODEOWNERS = `@security-team` (recursive ownership) |
| `.github/workflows/**` | CODEOWNERS = `@devops-team` |
| `.github/agents/**` | CODEOWNERS = `@ai-platform-team` |
| `mcp.json` / `mcp config` | CODEOWNERS = `@security-team` |
| `package.json` (deps) | Required dep review check |
| `Dockerfile` | CODEOWNERS = `@platform-team` |
| `.env.example` | CODEOWNERS, block real `.env` via push protection |

### 4.3. Repository rulesets

Modern GitHub: **Rulesets** > old branch protection.

Benefits:
- Apply cross-repo (org level)
- Multiple rules per branch/tag pattern
- Bypass list (specific actors)
- Layered enforcement

Example ruleset cho `main` branch:
- Require PR
- Require ≥ 1 approval
- Require CODEOWNER review nếu touched path matches
- Require status checks (build, test, scan)
- Block force push
- Block deletion
- Required signature

---

## 5. Explicit Authorization for Irreversible Changes

### 5.1. Identify irreversible actions

**Reversible** (revertible):
- Commit code (can revert)
- Merge PR (can revert merge commit)
- Deploy (can rollback)
- Create branch/issue/PR (can delete)

**Irreversible** (semi-permanent or destructive):
- Delete branch (history loss if not pushed elsewhere)
- Force push (rewrite history)
- Delete repo
- Drop DB table
- Send email/notification (cannot unsend)
- External API destructive call (delete user, charge payment)
- Rotate secret (clients need re-config)

### 5.2. Authorization patterns

| Pattern | When |
|---------|------|
| **Explicit confirmation** | User type "yes" or click confirm |
| **Required environment reviewer** | Prod deploy |
| **Multi-party approval** | Compliance-sensitive (vd: SOC 2 prod change) |
| **Time-delayed action** | Cool-down period for reconsider |
| **Read-only mode by default** | Agent must explicitly request write |

### 5.3. Copilot cloud agent built-in protections

From "Risks and mitigations" doc:

| Risk | Mitigation |
|------|-----------|
| Unvalidated code → vulnerabilities | CodeQL auto-scan, GitHub Advisory DB check |
| Unauthorized changes | Only users with write permission can trigger; agent push only to PR branch/`copilot/*` |
| Sensitive info exposure | Firewall restricts internet access |
| Prompt injection (hidden chars in issues) | GitHub filters hidden chars + HTML comments |
| Audit gap | Commits authored by Copilot, co-authored by requesting dev, cryptographically signed |

### 5.4. Agent CANNOT do these (by design)

- Approve own PR
- Merge own PR
- Run arbitrary `git push` or `git` commands (only simple push to allowed branches)
- Bypass branch protection rules
- Modify audit log

---

## 6. Preserve Velocity

### 6.1. Velocity vs Safety trade-off

```
   High Safety, Low Velocity              High Velocity, Low Safety
   ┌──────────────────────────┐           ┌──────────────────────────┐
   │ Every action needs       │           │ Auto-merge everything    │
   │ human approval           │           │                          │
   │ → reviewer fatigue       │           │ → bugs in prod           │
   │ → bottleneck             │           │ → security incidents     │
   └──────────────────────────┘           └──────────────────────────┘

                  ┌──────────────────────────┐
                  │  RIGHT-SIZED APPROVALS   │
                  │                          │
                  │  Auto: low-risk actions  │
                  │  Async: medium-risk      │
                  │  Sync: high-risk only    │
                  └──────────────────────────┘
```

### 6.2. Minimize approvals không giảm risk

**Eliminate approvals where:**
- Action fully reversible
- Action fully bounded (test env, draft PR)
- Action protected by other layer (CI catches, branch protection blocks)
- Action low blast radius (1 file, 1 test)

**Keep approvals where:**
- Action irreversible
- Action affects shared state (prod, main branch)
- Action security-sensitive (auth, secrets, deps)
- Action compliance-required (per policy/regulation)

### 6.3. Approval optimization techniques

| Technique | Effect |
|-----------|--------|
| **Batch reviews** | Review N PRs together instead of N separate reviews |
| **Auto-merge after checks** | Trust CI, không cần human nếu all green + low-risk path |
| **Conditional CODEOWNERS** | Owner needed only when path matches |
| **Risk-based routing** | High-risk → senior reviewer, low-risk → any |
| **AI-assisted review** | Agent reviewer does first-pass, human focuses on flagged |

---

## 7. Accountability

### 7.1. Audit trail components

| Component | What's tracked |
|-----------|----------------|
| **Git commit** | Author (Copilot), co-author (dev), signed, timestamp, diff |
| **PR description** | Plan, decisions, approvers, merge timestamp |
| **Session log** | Agent reasoning chain |
| **Workflow run log** | Execution detail |
| **Audit event** | Org-level: who configured what, when |
| **Webhook delivery** | External system notifications |

### 7.2. Co-author model

GitHub Copilot pattern:
- **Commit author**: `github-copilot[bot]`
- **Co-author**: requesting developer
- Both shown in commit log → clear accountability

→ Trả lời câu hỏi: "Who did this?" — Copilot acted, dev requested. Both responsible.

### 7.3. Cryptographic signing

Commits từ Copilot **cryptographically signed** → display "Verified" on GitHub.

Lợi ích:
- Tamper-proof attribution
- Compliance evidence
- Trust chain rõ ràng

### 7.4. Session log link in commits

> "Commit messages include links to session logs for code review purposes"

→ Reviewer có thể click từ commit → xem **reasoning chain** dẫn đến commit đó. Massive win cho code review quality.

---

## 8. Prompt Injection Protection

Prompt injection = hidden instructions trong issues/comments để manipulate agent.

GitHub built-in defenses:
- **Filter hidden characters** trước khi pass user input to agent
- **Exclude HTML comments** và obfuscated text
- **Sanitize markdown** rendered for agent consumption

Best practices bổ sung:
- Treat issue/PR content as untrusted input
- Validate agent action against original task spec (not pulled content)
- Human-in-the-loop cho actions triggered từ external content (vd: webhook from email)

---

## 9. Câu hỏi tự kiểm tra

1. ✅ 3 dimensions của risk?
2. ✅ Khi nào nên grant `permissions: write-all`?  (Trick: NEVER without strong justification)
3. ✅ Persistent self-hosted runner có vấn đề gì?
4. ✅ Liệt kê 5 file types nên có CODEOWNERS protection.
5. ✅ Copilot cloud agent có thể approve own PR không? (No)
6. ✅ Co-author model giải quyết accountability problem gì?
7. ✅ 3 techniques để optimize approvals mà không giảm safety?
8. ✅ GitHub filter gì để chống prompt injection?

## 10. Resources đào sâu

- GitHub Docs: [Risks and mitigations](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations)
- GitHub Docs: [Build guardrails](https://docs.github.com/en/copilot/tutorials/cloud-agent/build-guardrails)
- GitHub Docs: [Branch protection rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches)
- GitHub Docs: [Repository rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets)
