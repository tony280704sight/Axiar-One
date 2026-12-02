# Axiar One — AI Handover

**Cập nhật:** 2026-12-02  
**Trạng thái tài liệu:** tạo từ source/report hiện có; test/build/database không chạy lại.

## 1. Axiar One là gì?

**CONFIRMED DECISION:** Axiar One là nền tảng điều hành doanh nghiệp thông minh, quản lý doanh nghiệp trước rồi mở rộng AI Agent và tự động hóa; định hướng nhiều doanh nghiệp với cách ly tenant.  
**VERIFIED:** code hiện là React/Vite SPA + Node.js/Express REST API + MongoDB/Mongoose, với CRM, Sales/ERP, Inventory, Finance, HR, Tasks/Projects, Reports/BI, Integrations và nhiều module khác. Đừng coi module/page/route tồn tại là đã hoàn thiện.

## 2. Mục tiêu dự án

- Tập trung vào nền quản lý doanh nghiệp có dữ liệu và authorization đáng tin cậy.
- Giữ phạm vi MVP có trọng tâm; không mở rộng ERP/AI quá sớm.
- Enforce default-deny, Resource / Action / Scope và field protection ở backend.
- Phân biệt quyền System Admin/Enterprise Admin và role nghiệp vụ.
- Finance/HR áp dụng đúng policy đã được Owner chốt; Maker–Checker và Audit Log cho thao tác nhạy cảm.
- AI Agent tương lai phải kế thừa quyền của actor/user, không bypass authorization.

Chi tiết policy: [`ARCHITECTURE_DECISIONS.md`](ARCHITECTURE_DECISIONS.md).

## 3. Công nghệ hiện tại

- Frontend: React 18, Vite 7, React Router, Axios, TanStack Query.
- Backend: Node.js, Express 5, Mongoose 8.
- Data: MongoDB; application connection lấy `MONGODB_URI`.
- Auth/security: JWT/Bearer, Role model, permission catalog, Express middleware.
- Infra: Docker Compose/nginx; integrations có n8n, email/SMS, webhook và optional services.
- Node pin: `.nvmrc` yêu cầu `18.18.0`.
- Test script thực dùng Node built-in test runner (`node --test`); `jest.config.js` còn trong repo. Không chạy `npm run lint` trong audit mà chưa kiểm tra vì script cấu hình `--fix`.

Tham chiếu: [`package.json`](../../package.json), [`server/index.js`](../../server/index.js), [`server/security/permissionCatalog.js`](../../server/security/permissionCatalog.js), [`src/services/api.js`](../../src/services/api.js), [`src/services/database.js`](../../src/services/database.js).

## 4. Kiến trúc tổng thể

```text
React/Vite → Axios Bearer token → Express API
  → global auth/permission middleware → routes/controllers/services
  → Mongoose models (src/models + server/models) → MongoDB
```

`server/index.js` mount global authorization trước các routers. Static inventory xác nhận **85 router mounts = 19 mapped + 65 unmapped + 1 exempt (`/api/auth`)**. Ba auth rate-limit mounts không phải router mounts và không tính vào tổng. `/api/auth/users` có mapping nested riêng; auth exception không đồng nghĩa mọi auth endpoint public. Các mount chưa map bị fail-closed, nhưng chưa probe runtime từng mount.

**Multi-tenant:** đây là mục tiêu đã xác nhận, chưa tìm thấy data isolation end-to-end.  
**AI Agent:** chưa tìm thấy LLM-backed business tool executor. Lead scoring là heuristic service; n8n là integration/automation.

## 5. Các quyết định quan trọng

1. Owner đã approved OD-01–OD-28 (28/28); approval không đồng nghĩa source/config/test đã hoàn tất.
2. Finance — Phương án B; Manager không mặc định approve/pay, User không có Finance nội bộ.
3. HR — Phương án B; HR toàn công ty, Manager phòng ban trực tiếp với giới hạn field, User chỉ truy cập thông tin được cấp.
4. Default deny, backend enforcement, Resource/Action/Scope, field protection.
5. Tách System Admin với Enterprise Admin/business role; Maker–Checker/no self-approval; Audit Log.
6. AI Agent tương lai chỉ kế thừa quyền user.
7. **Owner confirmed (2026-12-01):** MVP phục vụ một doanh nghiệp; thiết kế Organization data boundary ngay từ đầu để sẵn sàng mở rộng Multi-tenant; không triển khai Multi-tenant hoàn chỉnh trong MVP.
8. Multi-tenant isolation chưa được triển khai trong source; không giả định Organization scope đã tồn tại hoặc cấp quyền dữ liệu toàn hệ thống cho System Admin/Enterprise Admin.
9. **Eight Week 4 Stage 2A decision groups are Owner-confirmed.** [`ARCHITECTURE_DECISIONS.md`](ARCHITECTURE_DECISIONS.md) AX-DEC-17 is the authoritative register; the Stage 2A design preserves their implementation implications. Do not ask the next agent to reconfirm them. Open work is limited to the technical follow-ups and explicitly unresolved decisions in that report.

## 6. Nguyên tắc không được phá vỡ

- Không cấp permission dựa trên tên role; không mở default access để làm UI “hoạt động”.
- Không coi UI guard là security boundary; backend phải quyết định.
- Không đánh dấu PASS/DONE nếu chưa có evidence cụ thể; nêu rõ historical vs current test.
- Không chạy seed/migration, không tự provision User/Role/fixtures, không ghi/xóa DB nếu chưa có authorization phù hợp.
- Không chạy workflow/n8n/webhook có external side effects trong giai đoạn read-only.
- Không sửa/xóa source, package, module hoặc collection ngoài task đã được Owner cho phép.
- Không đọc/in `.env`, token/password/credential; provision secrets qua secure local process.
- Không biến proposal hay suy luận thành confirmed Owner decision.

## 7. Tiến độ hiện tại

- **Week 1:** DONE theo report; local startup/health/build được ghi PASS. Không retest.
- **Week 2:** DONE theo report; read-only audit/inventory. Không đồng nghĩa issue được sửa.
- **Week 3:** OD-01–OD-28 approved. P0 Phase 1 **ACCEPTANCE READY FOR OWNER REVIEW**, không phải final owner acceptance.
- Reported evidence: unit/API 24 PASS, 2 SKIP, 0 fail; Task persistence/API 1/1 PASS; build PASS; ESLint changed files PASS. Bounded Task test dùng User hiện có và synthetic in-memory grant; Finance allow-path dùng synthetic in-memory grant, không có persisted Accounting grant.
- P0 readiness report vẫn ghi transaction/recovery/test access prerequisites blocked. Không mở Phase 2/Week 4 tự động.
- **Week 4:** Stage 1 Configuration Audit complete; Stage 2A is **OWNER ACCEPTED** per the Owner's explicit statement for this task. Stage 2B has an execution breakdown; implementation remains **NOT STARTED – NOT AUTHORIZED**. The current local source was statically inspected; source identity remains unverified. See [`WEEK_4_STAGE_2A_ORGANIZATION_DESIGN.md`](WEEK_4_STAGE_2A_ORGANIZATION_DESIGN.md) and [`WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md`](WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md).

Chi tiết: [`PROJECT_PROGRESS.md`](PROJECT_PROGRESS.md).

## 8. Issues quan trọng

- Task transition matrix, Task comments, Task/Accounting persisted role allow-path chưa xong/verify.
- Finance approval/self-approval chưa implement/verify; Payment write và broad `/api/finance` vẫn denied/unverified.
- 65/85 router mounts unmapped; 19 mapped, 1 exempt (`/api/auth`); chưa probe riêng từng mount.
- ProjectTask record-level access, dashboard/report scope, Document ACL, CRM analytics scope/GET side effects.
- HR leave sensitive field redaction, Payroll role separation/maker-checker, department scope.
- Audit coverage chưa đầy đủ; workflow “test” có side-effect risk.
- Mongo standalone/transaction limitation; backup/restore và source rollback chưa được xác minh theo readiness report.
- Tenant isolation và business AI Agent chưa được tìm thấy.

Chi tiết/status/evidence theo ID: [`ISSUE_TRACKER.md`](ISSUE_TRACKER.md).

## 9. Công việc đang thực hiện

**CURRENT WORKING STATE**

| Field | Current value |
|---|---|
| Current phase | Week 4 — Stage 2A Owner Accepted; Stage 2B execution breakdown ready, implementation not started/not authorized |
| Current task | Owner review of the execution breakdown and unresolved technical follow-ups; await separate authorization for a named batch; do not reconfirm the eight Owner-confirmed groups |
| Last reported test | Stage 1: `node --import ./tests/setup.js --test tests/unit/security.test.js` — 16 PASS, 0 FAIL, 0 SKIP (2026-12-01). No tests were run for Stage 2A or the current Task 0; Week 3 suite/build results remain historical. |
| Current acceptance | Stage 2A Owner Accepted per explicit Owner statement; no Stage 2B implementation acceptance |
| Blockers | Separate Stage 2B batch authorization; physical database topology, rollout policy for existing routes, bootstrap authority, membership-revocation semantics, migration/recovery evidence and other follow-ups recorded in the execution breakdown |
| Source/database changes in this task | No source/config/database changes; documentation only |
| Local source identity | `LOCAL SOURCE – COMMIT IDENTITY UNVERIFIED`; branch `master`, no commits/HEAD, working tree files untracked |
| Secrets/database | `.env` not read; no API/DB connection or write attempted |

## 10. Bước tiếp theo

1. Stage 2A is Owner Accepted per the explicit Owner instruction; do not ask for acceptance or reconfirmation again. Preserve all eight groups unchanged.
2. Owner reviews [`WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md`](WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md) and grants separate authorization for a named Implementation Batch before any implementation begins.
3. Resolve only the remaining technical follow-ups and genuinely open decisions documented in the Stage 2A report and execution breakdown.
4. Continue P0 Phase 1 Owner review separately; Stage 2A is not P0 acceptance.
5. Before integration tests or writes, confirm authorization, isolated DB, transaction/recovery strategy, backup/restore, secure role accounts, fixture cleanup IDs and test window.
6. Record evidence and update this `CURRENT WORKING STATE` after each explicitly opened stage.

## 11. Hướng dẫn AI mới tiếp nhận

1. Đọc theo thứ tự: tài liệu này → [`PROJECT_MASTER_CONTEXT.md`](PROJECT_MASTER_CONTEXT.md) → [`ARCHITECTURE_DECISIONS.md`](ARCHITECTURE_DECISIONS.md) → [`PROJECT_PROGRESS.md`](PROJECT_PROGRESS.md) → [`ISSUE_TRACKER.md`](ISSUE_TRACKER.md).
2. Kiểm tra source hiện hành trước khi lặp lại report cũ, nhất là auth, Role grants, API mapping, models và DB topology.
3. Source-of-truth Owner: decisions được đánh dấu **CONFIRMED DECISION**; nếu report cũ mâu thuẫn thì không tự chọn kết quả, đánh dấu `NEEDS VERIFICATION`.
4. Trước mọi code/DB action, đọc task-specific authorization và bảo toàn working tree/data. Không chạy scripts có thể mutate, không chạy `npm run lint` (có `--fix`) trong read-only audit.
5. Ghi lại test scope chính xác: test date, command, environment (không ghi secret), fixture, cleanup, PASS/SKIP/FAIL; không kế thừa PASS lịch sử thành PASS mới.
6. Cập nhật `CURRENT WORKING STATE`, status issue và evidence link sau khi Owner xác nhận hoặc có kiểm thử mới. Giữ nguyên Issue ID và lịch sử cần thiết.

## Handover Sources

- Source: [`server/index.js`](../../server/index.js), [`server/middleware/rbac.middleware.js`](../../server/middleware/rbac.middleware.js), [`server/security/permissionCatalog.js`](../../server/security/permissionCatalog.js), [`server/models/Role.js`](../../server/models/Role.js), [`src/models/User.js`](../../src/models/User.js).
- Stage 2A design and local-source verification: [`WEEK_4_STAGE_2A_ORGANIZATION_DESIGN.md`](WEEK_4_STAGE_2A_ORGANIZATION_DESIGN.md); Owner Accepted, but not implementation evidence or Stage 2B authorization.
- Stage 2B execution breakdown: [`WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md`](WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md); planning only, implementation not started/not authorized.
- Existing reports: [`reports/PROJECT_PROGRESS.md`](../../reports/PROJECT_PROGRESS.md), [`reports/ISSUE_TRACKER.md`](../../reports/ISSUE_TRACKER.md), [`reports/WEEK_3_P0_READINESS_REPORT.md`](../../reports/WEEK_3_P0_READINESS_REPORT.md), [`reports/P0_PHASE_1_PERMISSION_IMPLEMENTATION_REPORT.md`](../../reports/P0_PHASE_1_PERMISSION_IMPLEMENTATION_REPORT.md).
