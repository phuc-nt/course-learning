# Domain 2 — Implement Tool Use and Environment Interaction ⭐

> **Trọng số: 20–25% — DOMAIN NẶNG NHẤT.** Đào sâu MCP servers, registries, allow lists, dev environment integration, safe execution paths.

---

## 1. Tổng quan domain

Đây là domain **trọng số cao nhất** vì xoay quanh khả năng cốt lõi của agentic AI: **kết nối tools để hành động ngoài codebase**. Trả lời 3 câu hỏi:

1. Agent sử dụng tool/API như thế nào? Permissions config ra sao?
2. **MCP (Model Context Protocol)** — server, registry, allow list — vận hành ra sao?
3. Agent chạy trong dev environment như thế nào? Safe execution paths?

3 chủ đề:
- **Select & configure agent tools** (permissions)
- **Configure MCP servers** ← core focus
- **Integrate agents trong dev environments** + safe execution paths

---

## 2. MCP (Model Context Protocol) — Deep Dive

### 2.1. MCP là gì?

**Model Context Protocol (MCP)** là một **standard** để AI client kết nối tới tools/services thông qua **MCP server**.

Trước MCP: mỗi tool integration là một adapter riêng → N tools × M agents = N×M adapters.
Sau MCP: tool expose qua chuẩn MCP → agent chỉ cần speak MCP → **N + M**.

```
       Trước MCP                          Sau MCP
   ┌──────┬──────┬──────┐           ┌──────┬──────┬──────┐
   │Agent1│Agent2│Agent3│           │Agent1│Agent2│Agent3│
   └─┬─┬─┬┴─┬─┬─┬┴─┬─┬─┬┘           └──┬───┴──┬───┴──┬───┘
     │ │ │  │ │ │  │ │ │                  │       │       │
     ▼ ▼ ▼  ▼ ▼ ▼  ▼ ▼ ▼                  └───┬───┴───┬───┘
   N×M adapter ngu ngốc                       ▼       ▼
                                           MCP Standard
                                              │       │
                                              ▼       ▼
                                         ┌──────┬─────────┐
                                         │ Tool │ Tool... │
                                         └──────┴─────────┘
```

MCP cung cấp consistent model cho:
- **Discovering** available tools
- **Sending** structured requests
- **Receiving** structured results
- **Reusing** interaction pattern across systems

### 2.2. MCP Server là gì?

**MCP Server** là component đứng giữa AI client và underlying system. Nó:
- Expose tools dưới định dạng client hiểu được
- Accept requests từ client
- Perform real action against the connected service

**Ví dụ thực tế:**
- **GitHub MCP server** — expose repo, issue, PR capabilities
- **Postgres MCP server** — expose SQL query trên database
- **Filesystem MCP server** — expose file read/write
- **Atlassian MCP server** (như project mcp-atlassian-server) — expose Jira/Confluence

### 2.3. Local vs Remote MCP server

| Loại | Đặc điểm | Use case |
|------|----------|----------|
| **Local** | Chạy trên máy dev | Custom config, access local resource, không cần auth external |
| **Remote** | Hosted service, access qua network | Setup nhanh, dùng chung cross-env, recommended cho GitHub MCP |

**Quy tắc enterprise:**
- **GitHub Enterprise Server**: hỗ trợ **local** MCP only
- **GitHub Enterprise Cloud với data residency**: cả **local** + **remote**

### 2.4. Add Remote MCP Server vào VS Code (chính xác từng bước)

Đây là steps có thể được hỏi trực tiếp trong exam:

1. Click **GitHub Copilot icon** ở top editor
2. Mở **Copilot Chat** → chuyển sang **Agent mode**
3. Click **Tools icon** trong chat panel
4. Click **Configure tools** ở top-right
5. Click **Add MCP server**
6. Setup dialog:
   - Server type: **HTTP**
   - URL ví dụ GitHub MCP server: `https://api.githubcopilot.com/mcp/`
   - Press Enter → server name auto-generated
   - Scope: current workspace **hoặc** all workspaces
   - Click **Authenticate** → sign in GitHub
   - Save config

### 2.5. Add Local MCP Server

Cùng UI nhưng URL là local endpoint:

```
http://localhost:3000
```

Đặc điểm local MCP:
- Run on dev machine
- Access local resource / custom workflow
- **Thường không cần external auth**

---

## 3. MCP Registry

### 3.1. Khái niệm

**MCP Registry** = **catalog** của các MCP servers đã được approve.

Thay vì mỗi dev tự config tay từng server, registry cung cấp:
- Trung tâm để **discover** server có sẵn
- Cách **standardize** mô tả + distribution của server

GitHub mặc định có **GitHub MCP Registry**. Tổ chức có thể chuyển sang **custom registry**.

### 3.2. Config Custom MCP Registry (steps chính xác)

Để dùng custom registry, org/enterprise phải tạo hoặc host registry mà Copilot access được.

**Steps:**

1. **Tạo / host registry**, 1 trong 3 cách:
   - Fork và self-host open-source MCP Registry
   - Run open-source registry locally qua Docker
   - Build và publish custom registry implementation

2. **Đáp ứng GitHub requirements**:
   - Follow **MCP registry v0.1 spec**
   - Expose required HTTPS endpoints:
     ```
     GET /v0.1/servers
     GET /v0.1/servers/{serverName}/versions/latest
     GET /v0.1/servers/{serverName}/versions/{version}
     ```
   - Required CORS headers:
     ```
     Access-Control-Allow-Origin: *
     Access-Control-Allow-Methods: GET, OPTIONS
     Access-Control-Allow-Headers: Authorization, Content-Type
     ```

3. **(Optional) Include local MCP servers**:
   - Nếu muốn dev dùng local server dưới restricted policy → local server **phải** được list trong registry
   - Server IDs **phải match chính xác**

4. **(Alternative) Azure API Center**:
   - Azure API Center có thể act as managed MCP registry
   - **Enable anonymous access** để Copilot fetch được
   - Copy API Center endpoint URL cho bước sau

5. **Provide registry URL** cho org/enterprise → dùng trong Copilot policy settings

---

## 4. MCP Allow List — Governance Layer

### 4.1. Khái niệm

**Allow list** = policy quyết định **MCP server nào được permitted**.

Vì sao cần? MCP mở rộng những gì agent access được. Không có guardrail → agent có thể connect tools expose sensitive systems hoặc cho phép unsafe actions.

Allow list cho phép org/enterprise quyết định dev được:
- Dùng MCP servers **at all** không?
- Dùng **any** MCP server không?
- Chỉ dùng **specific servers** trong registry?

**GitHub support allow list enforcement** ở org level + enterprise level, tied to Copilot seat.

### 4.2. Config Allow List — Enterprise level

1. Navigate to enterprise on GitHub
2. Top of page → **AI controls**
3. Sidebar → **MCP**
4. Ensure **MCP servers in Copilot** set to **Enabled everywhere**
5. **MCP Registry URL** section:
   - Enter registry URL → Save
   - Nếu dùng Azure API Center: nhập **base URL only** (không include `/v0.1/servers`)
6. **Restrict MCP access to registry servers**:
   - **Allow all** → không restriction, bất kỳ server nào cũng được
   - **Registry only** → chỉ servers trong registry

### 4.3. Config Allow List — Organization level

1. Profile picture → **Organizations** → select your org
2. **Settings** → sidebar → **Copilot** → **Policies**
3. **Features** section → ensure **MCP servers in Copilot** is **Enabled**
4. (Optional) **MCP Registry URL** → enter URL → Save
5. **Restrict MCP access to registry servers**:
   - **Allow all** hoặc **Registry only**

**Critical note:**
> Nếu chọn **Registry only**, ngay cả **local MCP servers cũng phải có trong registry** và **server IDs phải match exactly**.

### 4.4. 3 thành phần phối hợp

| Thành phần | Giải quyết vấn đề | Owner |
|------------|-------------------|-------|
| **MCP Server** | Expose tools cho agent dùng | Tool maintainer |
| **Registry** | Discoverability + trust | Org/Enterprise IT |
| **Allow list** | Governance (server nào được dùng) | Org/Enterprise admin |

```
Practical GitHub-centered MCP flow:
1. Org config MCP registry
2. Org define allow list policy
3. Dev mở MCP-capable IDE/client
4. Client discover approved server từ registry
5. Dev enable server (vd GitHub MCP)
6. Agent dùng tools từ server đó trong tasks
```

---

## 5. Tool Selection & Permissions

### 5.1. Principle: Least Privilege

Tool selection KHÔNG phải "give all and hope for the best". Pattern đúng:

```typescript
// BAD — full access
tools: null  // All tools available

// BETTER — explicit allowlist
tools: ["grep", "glob", "view"]              // read-only researcher
tools: ["view", "edit", "bash"]              // write-capable implementer
tools: ["view", "edit", "bash", "deploy"]    // deploy-capable (cần thêm gate)
```

### 5.2. Permission model trong Copilot SDK

Copilot SDK **không có built-in permission system**. Developer phải implement controls qua `onPermissionRequest` callback khi tạo session.

→ Đây là điểm khác với Claude Code (có built-in permissions). Hỏi exam có thể test sự khác biệt này.

### 5.3. Tools cho different agent roles

| Agent role | Tool scope |
|------------|------------|
| **Researcher** | `grep`, `glob`, `view` (read-only) |
| **Implementer** | `view`, `edit`, `bash`, `git` |
| **Reviewer** | `view`, comment APIs (no edit) |
| **Deployer** | `view`, `edit`, deploy workflows (cần required env reviewer) |

---

## 6. Integrate Agents in Dev Environments

### 6.1. Scope to repository

Default: agent chỉ thấy repo nó được invoke trong. KHÔNG cross-repo by default.

Cross-repo agent cần **explicit configuration** + **auth grant**.

### 6.2. Invoke in CI workflow

Agent có thể được trigger qua GitHub Actions:

```yaml
# .github/workflows/agent-on-issue.yml
on:
  issues:
    types: [labeled]
jobs:
  invoke-agent:
    if: github.event.label.name == 'copilot'
    runs-on: ubuntu-latest
    permissions:
      contents: write        # tạo branch
      pull-requests: write   # mở PR
      issues: write          # comment lên issue
    steps:
      - uses: actions/checkout@v4
      - name: Invoke Copilot agent
        # ... agent action
```

**Permissions principle:** chỉ grant permissions agent thực sự cần.

### 6.3. Branch-based scope

Agent thường được scope tới:
- **Source branch:** branch nó được invoke từ
- **Target branch:** branch nó tạo (vd `copilot/*` prefix)

**Copilot cloud agent specific:**
- Chỉ push được vào **PR's branch** hoặc **new `copilot/` branch**
- KHÔNG được run trực tiếp `git push` hay Git commands khác
- Chỉ "simple push operations"

### 6.4. Autonomous actions

Agent có thể tự động:
- Tạo branch
- Mở PR (always **draft** cho Copilot cloud agent)
- Push commits lên branch của nó
- Comment trên issue/PR
- Trigger workflow rerun

**Bị block:**
- Approve PR của chính nó
- Merge PR
- Push thẳng vào `main` / protected branches
- Bypass required checks

---

## 7. Safe Execution Paths

### 7.1. Error handling

Agent action có thể fail. Pattern:

```yaml
# Pseudocode
try:
  agent.perform_action()
catch transient_error:
  retry với exponential backoff (max 3 lần)
catch permanent_error:
  rollback partial changes
  escalate to human via PR comment / issue
  log session với full context
```

### 7.2. Retries

- **Transient errors** (network, rate limit): retry với backoff
- **Permanent errors** (auth, syntax, policy violation): KHÔNG retry, escalate

### 7.3. Rollbacks

Mọi action phải có rollback path:

| Action | Rollback |
|--------|----------|
| Created branch | Delete branch |
| Committed changes | Revert commit (atomic) |
| Opened PR | Close PR |
| Merged PR | Revert merge commit (cẩn thận với squashed history) |
| Deployed | Trigger rollback deploy |

**Quy tắc:** *Nếu không có rollback → không cho agent làm tự động.*

### 7.4. Escalation paths

Khi agent không tự handle được → escalate. Cấu trúc escalation:

1. **Log** full context vào session log
2. **Comment** lên PR/issue với clear summary
3. **Tag** appropriate human (qua CODEOWNERS)
4. **Set status** "needs human" rõ ràng (label, draft state)
5. **Không** tự retry sau escalation

### 7.5. Traceability

Mọi action phải trace được. GitHub built-in primitives:

| Artifact | Trace gì |
|----------|----------|
| Commit (signed, Copilot author) | Ai làm, làm gì, khi nào |
| PR description | Plan + rationale |
| Session log | Reasoning chain |
| Audit event | Org/enterprise level events |
| Workflow run | Execution detail + logs |

---

## 8. Câu hỏi tự kiểm tra

1. ✅ Phân biệt MCP server, MCP registry, MCP allow list.
2. ✅ Khi nào dùng local vs remote MCP server?
3. ✅ Để switch sang "Registry only" mode, local MCP server cần điều gì?
4. ✅ Liệt kê 3 required HTTPS endpoints của MCP registry v0.1.
5. ✅ Cấu hình allow list ở enterprise level qua menu nào?
6. ✅ Copilot cloud agent push được vào những branch nào?
7. ✅ Khác biệt giữa Copilot SDK permissions và Claude Code permissions?

## 9. Resources đào sâu

- MS Learn: [Tooling, MCP, and Agent Execution Environments](https://learn.microsoft.com/en-us/training/modules/agent-tooling-mcp-execution-environments/)
- GitHub Docs: [Tool use & environment](https://docs.github.com/en/copilot/how-tos/copilot-sdk/use-copilot-sdk/custom-agents)
- Spec MCP Registry v0.1: https://github.com/modelcontextprotocol/registry
- GitHub MCP server: `https://api.githubcopilot.com/mcp/`
