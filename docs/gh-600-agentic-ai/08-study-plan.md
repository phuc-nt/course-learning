# 08 — Study Plan (4 tuần)

> Lộ trình học 4 tuần để pass GH-600 với điểm cao. Tổng thời gian ước tính: **40-60 giờ**.

---

## Tổng quan

| Tuần | Focus | Hours | Output |
|------|-------|-------|--------|
| **Week 1** | Foundations + Architecture (Domain 1) | 10-12h | Hiểu plan-act-evaluate, anti-patterns |
| **Week 2** | MCP Deep Dive (Domain 2) ⭐ | 12-15h | Setup MCP server end-to-end |
| **Week 3** | Memory, State, Evaluation, Multi-agent (Domains 3-5) | 10-12h | Lab: multi-agent workflow |
| **Week 4** | Guardrails + Review + Mock exams (Domain 6 + ôn) | 8-10h | Ready to take exam |

---

## Week 1: Foundations + Architecture

**Goal:** Internalize agent lifecycle, anti-patterns, GitHub-as-control-plane mindset.

### Day 1-2: Foundations
- ✅ Đọc [00-overview.md](00-overview.md) (file này repo)
- ✅ Hoàn thành MS Learn Module 1: [Foundations of Agentic AI](https://learn.microsoft.com/en-us/training/modules/foundations-agentic-ai/) — tất cả 8 units
- ✅ Làm knowledge check Module 1
- 📝 Note key concepts: agent vs assistant, plan-act-evaluate loop

### Day 3-4: Architecture
- ✅ Đọc [01-architecture-sdlc.md](01-architecture-sdlc.md)
- ✅ MS Learn Module 2: [Designing Agent Architecture](https://learn.microsoft.com/en-us/training/modules/design-agent-architecture-integration/) — units 1-5
- ✅ Đọc GitHub Docs: [Prepare for custom agents](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents)
- 📝 Note: anti-patterns, governance primitives

### Day 5-6: Hands-on Architecture
- ✅ MS Learn Module 2: units 6-9
- 🛠️ **Lab:** Tạo 1 sample repo private:
  - Setup branch protection trên `main`
  - Tạo CODEOWNERS
  - Tạo PR template với plan section
  - Tạo 1 workflow status check
- ✅ Knowledge check Module 2

### Day 7: Recap & self-test
- 📝 Review notes Week 1
- ✅ Tự trả lời câu hỏi cuối [01-architecture-sdlc.md](01-architecture-sdlc.md)
- ❓ List unclear concepts → mark cho week sau

**Self-check criteria:** Có thể explain plan-act-evaluate loop bằng 1 paragraph + vẽ diagram, list 5 anti-patterns + cách fix.

---

## Week 2: MCP Deep Dive ⭐

**Goal:** Master MCP — server, registry, allow list, end-to-end setup. **Đây là domain quan trọng nhất.**

### Day 8-9: MCP Concepts
- ✅ Đọc [02-tool-use-mcp.md](02-tool-use-mcp.md) — đọc chậm, kỹ
- ✅ MS Learn Module 3: [Tooling, MCP, Execution Environments](https://learn.microsoft.com/en-us/training/modules/agent-tooling-mcp-execution-environments/) — units 1-3
- ✅ Đọc MCP spec gốc: https://modelcontextprotocol.io/
- 📝 Note: server/registry/allow list breakdown

### Day 10-11: MCP Hands-on
- 🛠️ **Lab 1:** Setup remote GitHub MCP server trong VS Code
  - Follow exact steps trong [02-tool-use-mcp.md](02-tool-use-mcp.md) section 2.4
  - Test 1-2 commands
- 🛠️ **Lab 2:** Run local MCP server (vd: filesystem MCP)
  - Setup `http://localhost:3000`
  - Connect agent
  - Test
- 🛠️ **Lab 3 (nâng cao):** Self-host MCP registry qua Docker
  - Follow steps section 3.2
  - Verify 3 required endpoints respond

### Day 12-13: MCP Governance
- ✅ MS Learn Module 3: units 4-5
- ✅ Config allow list trên test org của bạn (free tier OK)
  - Try "Allow all" vs "Registry only"
  - Note behavior khác biệt
- ✅ Đọc execution context & boundaries chi tiết
- 📝 Note: permissions model, default GITHUB_TOKEN scopes

### Day 14: Review + knowledge check
- ✅ Knowledge check Module 3
- ✅ Trả lời câu hỏi cuối [02-tool-use-mcp.md](02-tool-use-mcp.md)
- 📝 Quiz bản thân: 3 endpoints registry v0.1 là gì? CORS headers gì? Local server có cần auth không?

**Self-check criteria:** Setup MCP từ 0 → working trong < 15 phút. Vẽ được diagram server/registry/allow list interaction.

---

## Week 3: Memory + Evaluation + Multi-Agent

**Goal:** Cover 3 domains còn lại (3, 4, 5) — không nặng như MCP nhưng cần solid.

### Day 15-16: Memory & State (Domain 3)
- ✅ Đọc [03-memory-state.md](03-memory-state.md)
- ✅ Đọc GitHub Docs: [Copilot Memory](https://docs.github.com/en/copilot/concepts/agents/copilot-memory)
- 🛠️ **Lab:** Trong VS Code, dùng Copilot lưu repo fact qua chat
  - Verify nó được apply ở session sau
  - Test pruning (28 ngày — không cần đợi, đọc cơ chế đủ)

### Day 17-18: Evaluation & Tuning (Domain 4)
- ✅ Đọc [04-evaluation-tuning.md](04-evaluation-tuning.md)
- ✅ Đọc Implementation Planner agent tutorial: https://docs.github.com/en/copilot/tutorials/customization-library/custom-agents/implementation-planner
- 🛠️ **Lab:** Tạo 1 custom agent (vd: implementation-planner) trong repo của bạn
  - Test với 1-2 issues
  - Tune prompt 1 lần, observe change

### Day 19-20: Multi-Agent (Domain 5)
- ✅ Đọc [05-multi-agent.md](05-multi-agent.md)
- ✅ Đọc về Copilot SDK custom agents (subagents)
- 🛠️ **Lab:** Tạo 2 custom agents: researcher + implementer
  - Define file ownership rõ ràng
  - Test handoff flow

### Day 21: Recap weekend
- 📝 Review notes Week 3
- ✅ Self-test questions Domains 3, 4, 5
- 🎯 Identify weakest area → review thêm

**Self-check criteria:** Explain co-author commit model, 3 levers để tune agent, 4 orchestration patterns.

---

## Week 4: Guardrails + Mock Exam

**Goal:** Cover Domain 6 + comprehensive review + practice.

### Day 22-23: Guardrails (Domain 6)
- ✅ Đọc [06-guardrails-accountability.md](06-guardrails-accountability.md)
- ✅ Đọc [Build guardrails](https://docs.github.com/en/copilot/tutorials/cloud-agent/build-guardrails)
- ✅ Đọc [Risks and mitigations](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations)
- 🛠️ **Lab:** Setup ruleset cho `main` của test repo
  - Required reviewers, status checks, no force push
- 📝 Memorize risk matrix table trong section 2.2

### Day 24-25: Cross-cutting review
- ✅ Đọc lại 6 domain files lượt 2 (skim, focus vào notes/highlights)
- ✅ Re-test tất cả knowledge checks MS Learn
- 📝 Compile cheat sheet 1-page: critical commands, configs, gotchas

### Day 26: Mock exam day
- ✅ Làm exam sandbox demo: https://ghcertdemo.starttest.com/
- ✅ Self-quiz từ [09-exam-tips.md](09-exam-tips.md)
- 🎯 Identify shaky areas → 1-2 hour targeted review

### Day 27: Light review
- ✅ Đọc lại notes
- ✅ Review chỉ những phần shaky
- ❌ KHÔNG học cái mới — confidence building
- 💤 Ngủ sớm

### Day 28: Exam day 🎯
- ☕ Cà phê / breakfast nhẹ
- 📋 Bring 2 forms of ID (cho Pearson VUE)
- ⏰ Login sớm 15 phút
- 🎯 Time management: 120 phút / N questions = ? phút/câu

---

## Daily routine suggestion

| Time | Activity |
|------|----------|
| Sáng (30-45 min) | Đọc 1 unit MS Learn / 1 doc |
| Trưa (15 min) | Review notes hôm trước |
| Tối (60-90 min) | Hands-on lab hoặc knowledge check |
| Weekend | Longer hands-on session, recap week |

---

## Khi nào skip / accelerate

**Có thể accelerate (giảm xuống 2-3 tuần) nếu:**
- Đã có production experience với MCP (skip phần basic MCP)
- Đã build custom agents (Claude Code skills, Copilot agents)
- Familiar với GitHub governance (branch protection, CODEOWNERS, rulesets)

**Cần thêm thời gian (extend 5-6 tuần) nếu:**
- Mới dùng GitHub trong production
- Chưa từng setup CI/CD workflows
- Chưa familiar với AI agent paradigm

---

## Sau khi pass

- ✅ Update LinkedIn với badge
- ✅ Write blog post / journal: lessons learned
- ✅ Apply kiến thức vào real project: setup MCP + agent governance cho team
- ✅ Mentor đồng nghiệp muốn cert
- 📚 Next cert recommend: GitHub Advanced Security (GHAS)
