# 09 — Exam Tips & Practice Questions

> Strategy phòng thi + cheat sheet + practice questions theo style GH-600.

---

## 1. Trước ngày thi (T-7 đến T-1)

### Checklist hành chính

- [ ] Đăng ký exam qua Pearson VUE → confirm date/time
- [ ] Apply code `GH600Flanders` nếu đủ điều kiện (100 spots, hết 31/5/2026)
- [ ] Kiểm tra ID hợp lệ (2 forms: passport + driving license)
- [ ] Familiar exam UI: https://ghcertdemo.starttest.com/
- [ ] System check nếu thi online (camera, mic, internet, isolated room)
- [ ] Schedule day off / morning off để fresh

### Mental prep

- T-7: Review tất cả 6 domain files, làm mock test
- T-3: Stop học cái mới, chỉ review notes
- T-1: Light review only, ngủ sớm, không stress

---

## 2. Ngày thi

### Pre-exam

- ☕ Light breakfast (không quá no, không đói)
- 💧 Đi vệ sinh trước khi vào phòng / check-in
- 🆔 Mang 2 IDs
- ⏰ Đến / login sớm 15-30 phút

### Time management

- **120 phút** total
- Giả sử ~60 câu → **2 phút/câu**
- Pass: 700/1000 → cần đúng ~70%

Strategy:
- **Lượt 1 (90 phút):** Trả lời tất cả câu dễ + trung bình, **flag** câu khó
- **Lượt 2 (20 phút):** Quay lại câu flagged, brainstorm
- **Lượt 3 (10 phút):** Review answers cuối, sửa nếu cần (đừng đổi nhiều — first instinct thường đúng)

### During exam

- **Đọc câu hỏi 2 lần** trước khi nhìn options
- **Loại trừ wrong answers** trước, chọn best còn lại
- **Cẩn thận với "EXCEPT", "NOT", "best"** — keyword quyết định đáp án
- **Trust first instinct** — đừng đổi answer trừ khi có lý do rõ ràng
- **Không bỏ trống câu nào** (no penalty cho guessing)

---

## 3. Cheat Sheet 1-Page

### Plan → Act → Evaluate (LOOP)
- Plan = **inspectable artifact** (PR desc, issue)
- Act = **bounded** (repo, branch, PR — KHÔNG direct push main)
- Evaluate = **objective signals** (CI, scans, review — KHÔNG agent confidence)
- Loop until success criteria met OR escalated

### MCP Triangle
- **Server** = expose tools
- **Registry** = discoverability + trust catalog
- **Allow list** = governance (which servers allowed)

### MCP Registry v0.1 endpoints
```
GET /v0.1/servers
GET /v0.1/servers/{serverName}/versions/latest
GET /v0.1/servers/{serverName}/versions/{version}
```
CORS: `Allow-Origin: *`, `Methods: GET, OPTIONS`, `Headers: Authorization, Content-Type`

### MCP allow list policies
- **Allow all** = any MCP server
- **Registry only** = only from registry (local servers MUST be in registry, IDs match exactly)

### Copilot Memory
- **Repo facts** = shared, repo-scoped
- **User prefs** = per-user, cross-repo (Pro/Pro+)
- **Auto-prune** after **28 days** unused
- Both backed by **citations**

### GitHub permissions layers
1. Repo perms (R/W/Admin)
2. Workflow `permissions:` block
3. Environment + reviewers
4. CODEOWNERS
5. MCP allow list
6. Firewall

### Cloud agent cannot:
- Approve own PR
- Merge own PR
- Run arbitrary git commands
- Push direct to main / protected
- Bypass branch protection

### Cloud agent always:
- Pushes only to PR branch OR `copilot/*` branch
- Opens PRs as **draft**
- Commits signed cryptographically
- Co-authored by requesting dev
- Sessions logged

### Anti-patterns (top hits)
1. Agent push direct to main
2. Internal-state plan (not inspectable)
3. Self-approve PR
4. Full permissions "for convenience"
5. No rollback path
6. No session log
7. Persistent self-hosted runner
8. `permissions: write-all`

### Risk → approval matrix
| Risk | Approval |
|------|----------|
| Low | Auto |
| Med | Async (PR review) |
| High | Sync (multi-reviewer) |
| Critical | Sync + audit + post-action review |

---

## 4. Practice Questions

> Style mô phỏng GH-600 exam. Đáp án ở cuối.

### Q1
Một developer cấu hình MCP allow list cho org với policy "Registry only". Họ muốn dev dùng 1 local MCP server custom. Bước nào BẮT BUỘC?

A. Disable allow list temporarily
B. Add the local server to the MCP registry with matching server ID
C. Switch policy to "Allow all"
D. Restart Copilot service

---

### Q2
Anti-pattern nào sau đây vi phạm "plan must be inspectable"?

A. Đặt plan trong PR description
B. Track plan progress qua checkboxes trong linked issue
C. Lưu plan trong agent's internal memory only
D. Document plan trong commit message của initial commit

---

### Q3
Copilot cloud agent push được vào những branch nào? (Chọn TẤT CẢ đúng)

A. `main`
B. The PR's branch
C. A new branch with `copilot/` prefix
D. Any protected branch nếu user là admin

---

### Q4
GitHub Copilot Memory tự động delete entry không dùng sau bao nhiêu ngày?

A. 7 ngày
B. 14 ngày
C. 28 ngày
D. 90 ngày

---

### Q5
3 endpoints HTTPS bắt buộc của MCP Registry v0.1 là gì? (Chọn 3)

A. `GET /v0.1/servers`
B. `POST /v0.1/servers`
C. `GET /v0.1/servers/{serverName}/versions/latest`
D. `GET /v0.1/servers/{serverName}/versions/{version}`
E. `DELETE /v0.1/servers/{serverName}`

---

### Q6
Khi tune custom agent behavior, 3 levers chính là gì?

A. Revise instructions, refine memory, refine tool usage
B. Increase model size, add more tools, expand context window
C. Add more reviewers, increase timeout, retry more
D. Change LLM provider, fine-tune model, train embeddings

---

### Q7
Tester agent trong multi-agent system nên có ownership như thế nào?

A. Owns `tests/**` và edit cả implementation files để fix bugs
B. Owns `tests/**`, reads implementation but never edits
C. Owns nothing, just reports findings
D. Owns toàn bộ repo để comprehensive testing

---

### Q8
Persistent self-hosted runner cho Copilot cloud agent có vấn đề gì?

A. Đắt hơn GitHub-hosted runner
B. Chậm hơn ephemeral runner
C. Agent có thể leave artifacts/processes giữa các runs, không isolated
D. Không support GitHub Actions

---

### Q9
Default behavior của Copilot cloud agent khi gặp hidden characters trong issue comment?

A. Pass through to agent for processing
B. GitHub filter hidden characters before passing to agent
C. Reject the entire comment
D. Tag security team for review

---

### Q10
Trong vòng đời Plan → Act → Evaluate, evaluation phase đánh giá dựa trên gì?

A. Agent's self-reported confidence score
B. Number of tools agent used
C. Objective system signals (CI, scans, review feedback)
D. Time elapsed since plan creation

---

### Q11
Khi setup remote GitHub MCP server trong VS Code, URL chính xác là gì?

A. `http://localhost:3000`
B. `https://api.github.com/mcp/`
C. `https://api.githubcopilot.com/mcp/`
D. `wss://mcp.github.com`

---

### Q12
Một dev đề xuất grant `permissions: write-all` cho workflow vì "đỡ rắc rối". Response đúng là gì?

A. OK, đỡ debug permission errors
B. Reject — vi phạm least privilege, blast radius cao; grant chỉ permissions cần thiết
C. OK nếu chỉ chạy trong dev branch
D. OK nhưng add comment giải thích

---

### Q13
Co-author commit model của Copilot cloud agent giải quyết problem gì?

A. Performance optimization
B. Accountability — biết Copilot acted nhưng dev requested, both responsible
C. Backup automation
D. Cost reduction

---

### Q14
Để policy "Registry only" hoạt động đúng cho local MCP servers, điều kiện nào BẮT BUỘC?

A. Local server phải chạy trên port 3000
B. Local server IDs phải match chính xác với entry trong registry
C. Local server phải có HTTPS cert
D. Local server phải support OAuth

---

### Q15
Risk classification có 3 dimensions chính nào?

A. Cost, time, quality
B. Operational, security, compliance
C. Frontend, backend, infrastructure
D. Read, write, admin

---

## 5. Đáp án

| Q | Answer | Note |
|---|--------|------|
| 1 | **B** | Local server phải listed trong registry, IDs match exactly |
| 2 | **C** | Internal memory only = not inspectable |
| 3 | **B, C** | Chỉ PR branch hoặc `copilot/*` — KHÔNG main, KHÔNG protected |
| 4 | **C** | 28 ngày |
| 5 | **A, C, D** | GET only — không có POST/DELETE trong spec v0.1 |
| 6 | **A** | Revise instructions, refine memory, refine tool usage |
| 7 | **B** | Tester reads impl, never edits — tránh "fix" instead of test |
| 8 | **C** | State leak giữa runs — dùng ephemeral / GitHub-hosted |
| 9 | **B** | Filter hidden chars + HTML comments để chống prompt injection |
| 10 | **C** | Objective system signals — KHÔNG agent confidence |
| 11 | **C** | `https://api.githubcopilot.com/mcp/` |
| 12 | **B** | Always least privilege |
| 13 | **B** | Accountability via co-author |
| 14 | **B** | Server IDs phải match exact |
| 15 | **B** | Operational, security, compliance |

---

## 6. Common pitfalls trong exam

### 6.1. Confusion: GitHub-hosted runner vs Copilot cloud agent
- **GitHub-hosted runner** = VM chạy GitHub Actions workflow
- **Copilot cloud agent** = AI agent chạy trên GitHub infrastructure
- Khác nhau, đừng nhầm

### 6.2. Confusion: MCP allow list vs MCP registry
- **Registry** = catalog (discovery)
- **Allow list** = policy (governance)
- Có thể có registry mà no allow list (=Allow all), không có ngược lại

### 6.3. Confusion: Repository facts vs User preferences
- Repository fact = shared, repo-scoped
- User pref = per-user, cross-repo
- Hỏi exam style: "Which memory type is shared across all users with repo access?" → Repository facts

### 6.4. Confusion: Branch protection vs Repository rulesets
- Branch protection = legacy, per-repo
- Rulesets = modern, can apply org-level, multiple rules per pattern
- Exam có thể hỏi modern equivalent → Rulesets

### 6.5. Trick questions

- "Agent can approve its own PR if it has write permission" → **FALSE** (built-in restriction)
- "Local MCP server không cần listed trong registry under 'Registry only'" → **FALSE** (phải listed)
- "Copilot cloud agent có thể run arbitrary git commands" → **FALSE** (only simple push)
- "Plan-act-evaluate là linear sequence" → **FALSE** (là LOOP)

---

## 7. Last-minute review trước exam

10 phút cuối trước khi exam, review:

1. **6 domain weights** — biết domain nào nặng để time spend đúng
2. **3 MCP endpoints** — GET /v0.1/servers, .../versions/latest, .../versions/{version}
3. **28 ngày memory prune**
4. **Co-author + signed commits**
5. **Cloud agent restrictions** (no main push, no self-approve, draft PR)
6. **GitHub-hosted vs ephemeral self-hosted** runners — avoid persistent
7. **Allow all vs Registry only** — semantics
8. **CORS headers cho registry**
9. **3 risk dimensions** — operational, security, compliance
10. **Plan-Act-Evaluate = LOOP, không phải linear**

---

## 8. Sau khi thi

### Beta period (now)
- Kết quả không trả ngay
- Wait ~8 tuần sau khi beta period kết thúc → score release
- Nếu pass → badge trong profile
- Nếu fail → retake (kiểm tra policy beta)

### Post-pass actions
- LinkedIn certification update
- Blog post / journal share (giá trị cho community)
- Apply ngay vào project thật để retain kiến thức
- Mentor người khác cert → củng cố thêm

**Good luck! 🎯**
