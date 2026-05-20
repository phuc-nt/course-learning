# 07 — Resources & Reference Links

> Tổng hợp đầy đủ link tài liệu chính thức + bonus resources để đào sâu.

---

## 1. Tài liệu chính thức (Official)

### 1.1. Trang chứng chỉ

- **GitHub Cert hub:** https://resources.github.com/learn/certifications/
- **Exam GH-600 detail:** Tìm "Agentic AI Developer" trong cert catalog
- **Exam sandbox demo (UI preview):** https://ghcertdemo.starttest.com/
- **Đăng ký thi:** https://www.pearsonvue.com/github

### 1.2. Microsoft Learn training modules (CORE — phải học)

| # | Module | URL |
|---|--------|-----|
| 1 | Foundations of Agentic AI in GitHub | https://learn.microsoft.com/en-us/training/modules/foundations-agentic-ai/ |
| 2 | Designing Agent Architecture and SDLC Integration | https://learn.microsoft.com/en-us/training/modules/design-agent-architecture-integration/ |
| 3 | Tooling, MCP, and Agent Execution Environments | https://learn.microsoft.com/en-us/training/modules/agent-tooling-mcp-execution-environments/ |

Mỗi module có **knowledge check** ở cuối — làm kỹ để familiar style câu hỏi.

### 1.3. GitHub Docs (mapped theo domain)

| Domain | Doc URL |
|--------|---------|
| 1 — Architecture | https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents |
| 2 — Tool use & MCP | https://docs.github.com/en/copilot/how-tos/copilot-sdk/use-copilot-sdk/custom-agents |
| 3 — Memory | https://docs.github.com/en/copilot/concepts/agents/copilot-memory |
| 4 — Evaluation | https://docs.github.com/en/copilot/tutorials/customization-library/custom-agents/implementation-planner |
| 5 — Multi-agent | https://docs.github.com/en/copilot/concepts/agents |
| 6 — Guardrails | https://docs.github.com/en/copilot/tutorials/cloud-agent/build-guardrails |
| 6 — Risks | https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations |

---

## 2. MS Learn — Unit-level deep links

### 2.1. Module 1: Foundations

- [Define agentic AI in the SDLC](https://learn.microsoft.com/en-us/training/modules/foundations-agentic-ai/2-define-agentic-ai)
- [Agent lifecycle - plan, act, evaluate](https://learn.microsoft.com/en-us/training/modules/foundations-agentic-ai/3-explain-agent-lifecycle-plan-act-evaluate)
- [GitHub as system of record and control plane](https://learn.microsoft.com/en-us/training/modules/foundations-agentic-ai/4-describe-github-system-record-control-plane)
- [Responsibilities, risks, anti-patterns, traceability](https://learn.microsoft.com/en-us/training/modules/foundations-agentic-ai/5-identify-risks-traceability)
- [Contributor model to agent-generated work](https://learn.microsoft.com/en-us/training/modules/foundations-agentic-ai/6-apply-contributor-model-agent-generated-work)

### 2.2. Module 2: Architecture & SDLC

- [Map agent responsibilities to SDLC](https://learn.microsoft.com/en-us/training/modules/design-agent-architecture-integration/2-agent-responsibilities)
- [Inputs, outputs, success criteria](https://learn.microsoft.com/en-us/training/modules/design-agent-architecture-integration/3-inputs-outputs-success-criteria)
- [Separate planning, reasoning, execution](https://learn.microsoft.com/en-us/training/modules/design-agent-architecture-integration/4-plan-reason-execution)
- [PR governance controls](https://learn.microsoft.com/en-us/training/modules/design-agent-architecture-integration/5-pull-request-governance-controls)
- [Reliable workflows](https://learn.microsoft.com/en-us/training/modules/design-agent-architecture-integration/6-reliable-workflows)
- [Agent operations controls](https://learn.microsoft.com/en-us/training/modules/design-agent-architecture-integration/7-agent-operations-controls)

### 2.3. Module 3: Tooling & MCP

- [Interact GitHub APIs and workflows](https://learn.microsoft.com/en-us/training/modules/agent-tooling-mcp-execution-environments/2-interact-github-apis-workflows)
- [MCP servers, registries, allow lists](https://learn.microsoft.com/en-us/training/modules/agent-tooling-mcp-execution-environments/3-model-context-protocol-servers-registries-allow-lists)
- [Execution context and boundaries](https://learn.microsoft.com/en-us/training/modules/agent-tooling-mcp-execution-environments/4-execution-context-boundaries)
- [Agent execution limits and protections](https://learn.microsoft.com/en-us/training/modules/agent-tooling-mcp-execution-environments/5-agent-execution-limits-protections)

---

## 3. Bonus: GitHub Copilot deep-dive

| Topic | URL |
|-------|-----|
| Copilot cloud agent overview | https://docs.github.com/en/copilot/concepts/agents/cloud-agent |
| Customize agent firewall | https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/customize-the-agent-firewall |
| Copilot SDK reference | https://docs.github.com/en/copilot/copilot-sdk |
| GitHub MCP server | https://api.githubcopilot.com/mcp/ |
| MCP Registry spec | https://github.com/modelcontextprotocol/registry |
| Custom agents catalog | https://docs.github.com/en/copilot/tutorials/customization-library/custom-agents |

---

## 4. GitHub Governance Primitives

| Topic | URL |
|-------|-----|
| Branch protection | https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches |
| Repository rulesets | https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets |
| CODEOWNERS | https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners |
| Environments | https://docs.github.com/en/actions/deployment/targeting-different-environments |
| Required reviewers | https://docs.github.com/en/actions/deployment/targeting-different-environments/managing-environments-for-deployment#required-reviewers |
| Workflow permissions | https://docs.github.com/en/actions/security-guides/automatic-token-authentication#permissions-for-the-github_token |

---

## 5. Security & Scanning

| Topic | URL |
|-------|-----|
| CodeQL code scanning | https://docs.github.com/en/code-security/code-scanning |
| Secret scanning | https://docs.github.com/en/code-security/secret-scanning |
| Push protection | https://docs.github.com/en/code-security/secret-scanning/push-protection-for-repositories-and-organizations |
| Dependency review | https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/about-dependency-review |
| GitHub Advisory Database | https://github.com/advisories |

---

## 6. MCP ecosystem (đào sâu)

| Resource | URL |
|----------|-----|
| MCP spec (official) | https://modelcontextprotocol.io/ |
| MCP TypeScript SDK | https://github.com/modelcontextprotocol/typescript-sdk |
| MCP Python SDK | https://github.com/modelcontextprotocol/python-sdk |
| MCP servers repository | https://github.com/modelcontextprotocol/servers |
| Awesome MCP | https://github.com/punkpeye/awesome-mcp-servers |

---

## 7. Community resources

| Type | URL |
|------|-----|
| GitHub Copilot Community | https://github.com/community/community/discussions/categories/copilot |
| GitHub Blog (announcements) | https://github.blog/ |
| Microsoft Tech Community — GitHub | https://techcommunity.microsoft.com/category/github |
| Cloud Factory blog (cert news) | (search "GH-600 GitHub certification") |

---

## 8. Practice & sandbox

- **Exam UI sandbox:** https://ghcertdemo.starttest.com/ — làm trước khi thi để familiar interface
- **MS Learn knowledge checks:** end of mỗi module — ~5 câu/module, style giống exam
- **Self-built lab:** Tạo 1 repo private để config MCP server + custom agent + run end-to-end
- **GitHub Skills:** https://skills.github.com/ — interactive courses cho governance primitives

---

## 9. Bộ doc nội bộ này

| File | Mục đích |
|------|----------|
| [00-overview.md](00-overview.md) | Tổng quan cert |
| [01-architecture-sdlc.md](01-architecture-sdlc.md) | Domain 1 |
| [02-tool-use-mcp.md](02-tool-use-mcp.md) | Domain 2 ⭐ |
| [03-memory-state.md](03-memory-state.md) | Domain 3 |
| [04-evaluation-tuning.md](04-evaluation-tuning.md) | Domain 4 |
| [05-multi-agent.md](05-multi-agent.md) | Domain 5 |
| [06-guardrails-accountability.md](06-guardrails-accountability.md) | Domain 6 |
| [07-resources.md](07-resources.md) | File này |
| [08-study-plan.md](08-study-plan.md) | Lộ trình 4 tuần |
| [09-exam-tips.md](09-exam-tips.md) | Mẹo thi + practice questions |
