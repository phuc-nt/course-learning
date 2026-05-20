# GitHub Certified: Agentic AI Developer (GH-600) — Bộ tài liệu học tiếng Việt

> Bộ doc có cấu trúc để chuẩn bị thi **GH-600**, biên soạn từ Microsoft Learn modules + GitHub Docs chính thức, dịch + mở rộng tiếng Việt, có mapping với kinh nghiệm MCP/Claude Code.

---

## 🎯 Mục tiêu

Pass exam **GH-600 (Agentic AI Developer)** với điểm cao trong **4 tuần** học có cấu trúc.

| Info | Detail |
|------|--------|
| Exam code | GH-600 |
| Level | Intermediate |
| Time | 120 phút |
| Pass score | 700/1000 |
| Format | Pearson VUE (proctored) |
| Status | Beta (GA ~7/2026) |
| Discount | `GH600Flanders` (80% off, 100 spots, hạn 31/5/2026) |

---

## 📚 Cấu trúc bộ doc

| File | Nội dung | Đọc khi |
|------|----------|---------|
| [00-overview.md](00-overview.md) | Tổng quan cert, 6 domains, naming convention | **Đọc đầu tiên** |
| [01-architecture-sdlc.md](01-architecture-sdlc.md) | Domain 1 — Architecture & SDLC (15–20%) | Week 1 |
| [02-tool-use-mcp.md](02-tool-use-mcp.md) ⭐ | Domain 2 — Tool Use & MCP (20–25%) | Week 2 |
| [03-memory-state.md](03-memory-state.md) | Domain 3 — Memory & State (10–15%) | Week 3 |
| [04-evaluation-tuning.md](04-evaluation-tuning.md) | Domain 4 — Evaluation & Tuning (15–20%) | Week 3 |
| [05-multi-agent.md](05-multi-agent.md) | Domain 5 — Multi-Agent (15–20%) | Week 3 |
| [06-guardrails-accountability.md](06-guardrails-accountability.md) | Domain 6 — Guardrails (10–15%) | Week 4 |
| [07-resources.md](07-resources.md) | Tất cả link tài liệu chính thức | Tham khảo |
| [08-study-plan.md](08-study-plan.md) | Lộ trình 4 tuần + daily schedule | **Đọc thứ 2** |
| [09-exam-tips.md](09-exam-tips.md) | Cheat sheet + 15 practice questions + strategy | Week 4 |

---

## 🚀 Cách dùng bộ doc

### Path 1 — Học bài bản (recommended)

```
1. README.md (file này, 5 min)
2. 00-overview.md (15 min)
3. 08-study-plan.md (10 min) — chọn pace phù hợp
4. Follow study plan: 01 → 02 → 03 → 04 → 05 → 06
5. 07-resources.md (khi cần đào sâu doc gốc)
6. 09-exam-tips.md (Week 4 ôn cuối)
```

### Path 2 — Skim nhanh (đã có kinh nghiệm MCP/agents)

```
1. 00-overview.md (scan)
2. 02-tool-use-mcp.md (đọc kỹ — domain nặng nhất)
3. 06-guardrails-accountability.md (GitHub-specific)
4. 09-exam-tips.md (practice questions)
5. Skim 01, 03, 04, 05 lấy GitHub vocabulary
```

### Path 3 — Last-minute review (1 tuần trước exam)

```
1. 09-exam-tips.md → Cheat Sheet section
2. Làm 15 practice questions
3. Review weak domains từ 01-06
4. Last 10 min review trước exam
```

---

## ⭐ Key concepts cần master

### 1. Plan → Act → Evaluate (LOOP)
Vòng đời agent core — loop, không linear.

### 2. MCP Triangle
Server (expose) + Registry (discover) + Allow list (govern).

### 3. GitHub = Control Plane
Repo, branch protection, CODEOWNERS, rulesets, environments — toolkit governance cho agent.

### 4. Contributor Model
Agent = contributor, áp dụng cùng rules như human (PR review, branch protection).

### 5. Least Privilege + Right-sized Approvals
Permission tối thiểu cần có, approval tỷ lệ với risk.

---

## 🔧 Hands-on labs

Mỗi domain có lab cụ thể trong [08-study-plan.md](08-study-plan.md). Highlights:

| Lab | Domain | Time |
|-----|--------|------|
| Setup remote GitHub MCP server VS Code | 2 | 30 min |
| Self-host MCP registry qua Docker | 2 | 1-2h |
| Config branch protection + CODEOWNERS | 1, 6 | 30 min |
| Tạo custom agent (implementation-planner) | 4 | 1h |
| 2 subagents với file ownership | 5 | 1-2h |
| Setup ruleset cho `main` | 6 | 30 min |

---

## 📊 Domain weights cheat

```
Domain 2 (MCP)        ████████████ 20-25% ⭐ NẶNG NHẤT
Domain 1 (Arch)       ██████████   15-20%
Domain 4 (Eval)       ██████████   15-20%
Domain 5 (Multi)      ██████████   15-20%
Domain 3 (Memory)     ████████     10-15%
Domain 6 (Guardrails) ████████     10-15%
```

**Strategy:** Đầu tư thời gian theo trọng số. Domain 2 = 30%+ thời gian học.

---

## 🇻🇳 Ghi chú về bản dịch

- **Thuật ngữ kỹ thuật giữ tiếng Anh** (MCP, allow list, CODEOWNERS, registry, ruleset...) vì exam là English, dịch sẽ gây nhầm lẫn
- **Diễn giải, ví dụ, anti-pattern dịch tiếng Việt** để dễ hiểu
- **Code snippets giữ nguyên** — không dịch
- **Tên menu/UI giữ tiếng Anh** vì GitHub interface không có Vietnamese

---

## 🤝 Mapping với kinh nghiệm hiện có

Bộ doc có mapping cụ thể với:
- **mcp-atlassian-server** (production MCP server) → Domain 2
- **kioku-agent-kit-lite** (agent framework) → Domains 3, 5
- **Claude Code skills architecture** → Domains 1, 4
- **BrSE background** → Domains 1, 6

Đọc các section "Mapping với..." trong mỗi domain file.

---

## ✅ Checklist trước khi thi

- [ ] Hoàn thành 3 MS Learn modules (knowledge checks pass)
- [ ] Đọc + note 6 domain files của bộ doc này
- [ ] Hoàn thành ít nhất 4/6 hands-on labs
- [ ] Làm 15 practice questions trong 09-exam-tips.md (đúng ≥ 12/15)
- [ ] Familiar exam UI: https://ghcertdemo.starttest.com/
- [ ] Đăng ký Pearson VUE + confirm date
- [ ] Apply discount code (nếu đủ điều kiện)
- [ ] Memorize cheat sheet 1-page
- [ ] System check (nếu thi online)

---

## 📝 Update log

| Date | Change |
|------|--------|
| 2026-05-20 | Initial doc set created — 9 files + README, dựa trên MS Learn + GitHub Docs |

---

## 🙋 Câu hỏi mở (chưa giải đáp)

- Beta exam có cho retake nếu fail? Chưa tìm thấy policy chính thức.
- Giá thi chính thức sau GA (7/2026)?
- Có official practice exam (paid) không?
- Window đăng ký lại sau 31/5/2026 discount code?

→ Update khi có thông tin mới.

---

**Bắt đầu từ:** [00-overview.md](00-overview.md) → [08-study-plan.md](08-study-plan.md)

**Chúc thi tốt! 🎯**
