# 00 — Tổng quan GH-600: GitHub Certified Agentic AI Developer

> Tổng quan chứng chỉ, thông tin thi, lộ trình học và bản đồ tài liệu.

---

## 1. Chứng chỉ là gì?

**GitHub Certified: Agentic AI Developer (GH-600)** là chứng chỉ **role-based** mới của GitHub (Microsoft cung cấp exam, GitHub maintain nội dung), tập trung vào cách **developer + team vận hành, giám sát, và tích hợp AI agents xuyên suốt SDLC** (Software Development Life Cycle).

**Định vị chính:** chứng chỉ thừa nhận rằng vai trò của developer đang chuyển từ "viết code" sang **"thiết kế, giám sát, và cải thiện các hệ thống tự viết và vận hành code"**. Đây là sự dịch chuyển paradigm — developer trở thành người *điều phối* agent thay vì *thực thi* trực tiếp.

### Phân biệt nhanh

| Khái niệm | Mô tả |
|-----------|-------|
| **AI Assistant** (vd: Copilot completion) | Phản hồi 1 lần, không tự chủ, cần con người trigger từng bước |
| **AI Agent** (vd: Copilot cloud agent) | Tự lập kế hoạch, hành động, đánh giá theo vòng lặp `plan → act → evaluate` |

---

## 2. Thông tin thi

| Mục | Chi tiết |
|-----|----------|
| Mã exam | **GH-600** |
| Tên | Agentic AI Developer |
| Level | Intermediate |
| Thời gian | 120 phút |
| Điểm pass | **700 / 1000** |
| Ngôn ngữ | English |
| Hình thức | Proctored qua **Pearson VUE** |
| Status hiện tại | Beta (kết quả release ~8 tuần sau khi beta kết thúc) |
| GA dự kiến | Tháng 7 / 2026 |
| Discount | Mã `GH600Flanders` — giảm 80% cho 100 người đầu, hạn 31/5/2026 (không khả dụng tại TR, PK, IN, CN — Việt Nam vẫn được) |

**Exam sandbox demo:** https://ghcertdemo.starttest.com/ — trải nghiệm UI exam trước khi thi.

### Đối tượng (Target roles)
AI Engineer · Developer · DevOps Engineer · Solution Architect · App Maker · Data Engineer

---

## 3. 6 Domains và trọng số

| # | Domain | Trọng số | File |
|---|--------|----------|------|
| 1 | Prepare agent architecture and SDLC processes | 15–20% | [01-architecture-sdlc.md](01-architecture-sdlc.md) |
| 2 | **Implement tool use and environment interaction** | **20–25%** ⭐ | [02-tool-use-mcp.md](02-tool-use-mcp.md) |
| 3 | Manage memory, state, and execution | 10–15% | [03-memory-state.md](03-memory-state.md) |
| 4 | Perform evaluation, error analysis, and tuning | 15–20% | [04-evaluation-tuning.md](04-evaluation-tuning.md) |
| 5 | Orchestrate multi-agent coordination | 15–20% | [05-multi-agent.md](05-multi-agent.md) |
| 6 | Implement guardrails and accountability | 10–15% | [06-guardrails-accountability.md](06-guardrails-accountability.md) |

> **Domain 2 nặng nhất (20–25%)** vì xoay quanh MCP (Model Context Protocol) — core competency cho production agentic AI. Đây là vùng kiến thức cần đầu tư sâu nhất.

---

## 4. Các khái niệm nền tảng cần nắm vững

### 4.1. Vòng đời agent: Plan → Act → Evaluate (LOOP, không phải linear)

```
        ┌──────────────┐
        │     PLAN     │ ── Diễn giải goal, tạo structured plan
        │ (artifact:   │     có scope, success criteria, rollback path
        │  PR desc)    │
        └──────┬───────┘
               │
               ▼
        ┌──────────────┐
        │     ACT      │ ── Tạo branch, commit, mở PR
        │ (bounded:    │     (KHÔNG push direct vào default branch)
        │  branch+PR)  │
        └──────┬───────┘
               │
               ▼
        ┌──────────────┐
        │   EVALUATE   │ ── Workflow runs, code review, security scans
        │ (signals:    │     Nếu fail → loop lại plan/act
        │  CI, review) │
        └──────┬───────┘
               │
               └─────► Nếu pass → DONE / handoff
                       Nếu fail → quay lại PLAN
```

**Bài học chính:** *Evaluation phải dựa trên signals từ hệ thống, KHÔNG dựa vào confidence của agent.*

### 4.2. GitHub = System of Record + Control Plane

GitHub không chỉ là nơi lưu code — với agentic AI, GitHub đóng 2 vai trò:

- **System of Record (sổ cái):** mọi action của agent đều có dấu vết — commit signed, PR description, session log, audit event.
- **Control Plane (mặt phẳng điều khiển):** branch protection, CODEOWNERS, repository rules, required checks, environment gates — quyết định **agent được làm gì, không được làm gì**.

### 4.3. Tam giác MCP

```
        ┌────────────────┐
        │   MCP Server   │  Expose tools (vd: GitHub MCP server)
        └────────┬───────┘
                 │
        ┌────────▼───────┐
        │  MCP Registry  │  Catalog server có sẵn (discovery)
        └────────┬───────┘
                 │
        ┌────────▼───────┐
        │   Allow List   │  Policy: server nào được phép dùng
        └────────────────┘
```

3 thành phần này giải quyết 3 vấn đề khác nhau: **expose tool**, **discoverability**, **governance**.

### 4.4. Contributor Model áp dụng cho Agent

Agent được xem như một **contributor** trong team. Mọi quy tắc áp dụng cho human contributor (PR review, branch protection, CODEOWNERS) đều áp dụng cho agent. Đây là cách GitHub giữ agentic AI **safe và auditable mà không cần tạo cơ chế riêng**.

---

## 5. Anti-patterns cần tránh (sẽ hỏi trong exam)

| Anti-pattern | Vì sao xấu |
|--------------|------------|
| Agent push trực tiếp vào `main` | Bypass review, không có evaluation gate |
| Plan là internal state, không inspectable | Mất khả năng audit + review |
| Đánh giá dựa vào "confidence" của agent | Không objective, dễ false-positive |
| Cấp full permission "for convenience" | Vi phạm least-privilege, blast radius lớn |
| Không có rollback path | Action không reversible = risk cao |
| Một mình agent approve PR của chính nó | Loop closed, không có human gate |
| Secrets accessible bởi agent without need | Lộ thông tin nhạy cảm |
| Không log session / không có audit trail | Không thể trace sai phạm |

---

## 6. Cấu trúc bộ tài liệu này

```
docs/gh-600-agentic-ai/
├── README.md                       # Index + cách dùng
├── 00-overview.md                  # File này — tổng quan
├── 01-architecture-sdlc.md         # Domain 1
├── 02-tool-use-mcp.md              # Domain 2 ⭐ (nặng nhất)
├── 03-memory-state.md              # Domain 3
├── 04-evaluation-tuning.md         # Domain 4
├── 05-multi-agent.md               # Domain 5
├── 06-guardrails-accountability.md # Domain 6
├── 07-resources.md                 # Link tài liệu + Microsoft Learn
├── 08-study-plan.md                # Lộ trình 4 tuần
└── 09-exam-tips.md                 # Mẹo thi + đề mẫu
```

**Khuyên thứ tự đọc:**
1. `00-overview.md` (file này)
2. `08-study-plan.md` — xem lộ trình
3. Lần lượt `01` → `06` theo thứ tự domains
4. `07-resources.md` — đọc thêm doc gốc khi cần đào sâu
5. `09-exam-tips.md` — review trước khi thi

---

## 7. Mapping với kinh nghiệm sẵn có

Bộ kỹ năng đã có rất khớp với chứng chỉ này:

| Kinh nghiệm hiện tại | Domain liên quan |
|----------------------|------------------|
| mcp-atlassian-server (production MCP) | **Domain 2** (MCP servers, registries, allow lists) |
| kioku-agent-kit-lite (agent framework) | Domain 3, 5 (memory, multi-agent) |
| Claude Code skills architecture | Domain 1, 4 (architecture, evaluation) |
| BrSE background | Domain 1, 6 (SDLC, governance) |
| AI Evangelist presentations | Toàn bộ — vận dụng tổng hợp |

**Gap cần đào sâu:**
- GitHub Copilot custom agents (vocabulary riêng so với Claude Code skills)
- GitHub remote MCP server config
- GitHub repository rules + ruleset enforcement
- Copilot cloud agent firewall configuration

---

## 8. Câu hỏi chưa giải đáp

- [ ] Beta exam có cho phép retake nếu fail không? (Chưa rõ chính sách)
- [ ] Sau khi GA (7/2026), giá thi chính thức là bao nhiêu USD?
- [ ] Có dump/practice test chính thức không? (Hiện chỉ có sandbox UI demo)
- [ ] Window mở đăng ký lại sau 31/5/2026?
