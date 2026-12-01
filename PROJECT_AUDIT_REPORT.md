# Axiar One — Project Audit Report

**Ngày audit:** 2026-12-01 (UTC+07)  
**Loại audit:** Documentation reconciliation + source-code inspection; read-only  
**Trạng thái:** Hoàn tất trong phạm vi source và tài liệu hiện có; còn các nội dung `NEEDS VERIFICATION` được liệt kê bên dưới.

> **Cập nhật trạng thái sau audit:** Week 4 Stage 1 Configuration Audit đã hoàn tất ngày 2026-12-01, chỉ đọc source và tài liệu; unit security tests chạy 16/16 PASS. Báo cáo kết quả chuyên biệt: [`WEEK_4_STAGE_1_CONFIGURATION_AUDIT.md`](WEEK_4_STAGE_1_CONFIGURATION_AUDIT.md). Stage 2 chưa bắt đầu. Các ghi chú Week 4 bên dưới là snapshot của lượt audit trước và được supersede bởi báo cáo Stage 1.

## 4.1. Audit Overview

### Mục đích

Đối chiếu bộ Project Handover hiện tại với source code, `reports/ISSUE_TRACKER.md` và các báo cáo Week 3; sửa các bất nhất có bằng chứng; tạo báo cáo audit độc lập để AI/nhóm phát triển tiếp nhận mà không nhầm định hướng với trạng thái triển khai.

### Phạm vi và phương pháp

- Đọc tĩnh cấu trúc repository, package/configuration, backend entry, route mounts, permission catalog, authorization middleware, các models/routes/controllers/services liên quan, test source và report kỹ thuật.
- Đối chiếu 54 Issue ID trong handover với Issue Register chính trong [`reports/ISSUE_TRACKER.md`](../../reports/ISSUE_TRACKER.md).
- Tính permission prefix từ router mounts trong [`server/index.js`](../../server/index.js), sau đó đối chiếu path keys ở [`server/security/permissionCatalog.js`](../../server/security/permissionCatalog.js).
- Phân biệt bằng chứng source, kết quả test được ghi trong báo cáo lịch sử, quyết định Owner và nội dung chưa xác minh.
- Không chạy test/build/lint, không gọi API, không đọc `.env`, không truy cập DB, không chạy seed/migration/script có khả năng thay đổi dữ liệu. Không chỉnh sửa source code hoặc cấu hình.

## 4.2. Repository Inspection

### Thư mục và thành phần đã kiểm tra

| Phạm vi | Nội dung đối chiếu | Ví dụ bằng chứng |
|---|---|---|
| `src/` | Frontend React, API client, User/Task/Invoice/Product models và một số page/service liên quan | [`src/App.jsx`](../../src/App.jsx), [`src/services/api.js`](../../src/services/api.js), [`src/models/User.js`](../../src/models/User.js) |
| `server/` | Express entry, 85 router mounts, permission catalog/middleware, routes/controllers/services, models và integrations | [`server/index.js`](../../server/index.js), [`server/middleware/rbac.middleware.js`](../../server/middleware/rbac.middleware.js), [`server/security/permissionCatalog.js`](../../server/security/permissionCatalog.js) |
| `tests/` | Test source và điều kiện chạy; không thực thi test | [`tests/unit/phase1AcceptanceApi.test.js`](../../tests/unit/phase1AcceptanceApi.test.js), [`tests/integration/phase1TaskPersistence.test.js`](../../tests/integration/phase1TaskPersistence.test.js) |
| `reports/` | Issue Tracker, Owner Decisions, P0 acceptance/implementation, readiness, configuration checklist, progress và inventory reports | [`reports/ISSUE_TRACKER.md`](../../reports/ISSUE_TRACKER.md), [`reports/PROJECT_PROGRESS.md`](../../reports/PROJECT_PROGRESS.md), [`reports/P0_PHASE_1_SECURITY_ACCEPTANCE_REPORT.md`](../../reports/P0_PHASE_1_SECURITY_ACCEPTANCE_REPORT.md), [`reports/WEEK_3_P0_READINESS_REPORT.md`](../../reports/WEEK_3_P0_READINESS_REPORT.md) |
| `docs/project-management/` | Năm handover docs hiện hữu; reconcile đồng bộ và thêm report này | [`ARCHITECTURE_DECISIONS.md`](ARCHITECTURE_DECISIONS.md), [`PROJECT_MASTER_CONTEXT.md`](PROJECT_MASTER_CONTEXT.md), [`AI_HANDOVER.md`](AI_HANDOVER.md), [`ISSUE_TRACKER.md`](ISSUE_TRACKER.md), [`PROJECT_PROGRESS.md`](PROJECT_PROGRESS.md) |
| Root/configuration | `package.json`, `.nvmrc`, `.env.example`, CI, Docker Compose và scripts liên quan; không đọc `.env` | [`package.json`](../../package.json), [`.nvmrc`](../../.nvmrc), [`docker/docker-compose.dev.yml`](../../docker/docker-compose.dev.yml) |

Các khu vực nghiệp vụ được đối chiếu gồm authentication, RBAC, Role, Organization/Department, Employee/HR, Task/ProjectTask, Finance/Payment/Payroll, Approval, Audit Log, Reports/Dashboard, System Configuration và integrations/automation. Đây là source-level audit; không phải kiểm thử đầy đủ mọi endpoint hoặc mọi UI screen.

## 4.3. Actual Architecture

| Lớp | Kiến trúc quan sát được | Trạng thái xác minh |
|---|---|---|
| Frontend | React 18 + Vite 7 SPA; React Router; Axios client gắn JWT Bearer token; pages/components trong `src/` | Source verified; UI không được chạy trong audit này. |
| Backend/API | Node.js + Express 5 REST API ở `server/`; route groups được mount trong `server/index.js`; global auth/permission middleware được mount trước router mounts | Source verified; không có request runtime nào được thực hiện. |
| Database | MongoDB qua Mongoose 8; model files nằm ở cả `src/models/` và `server/models/`; app connection dùng `MONGODB_URI` | Source/config verified; database không được truy cập. Topology/runtime hiện tại chỉ được trích từ report lịch sử. |
| Authentication | JWT Bearer được kiểm tra bởi `protect`; User được nạp từ database; User model chứa role string đơn | Source verified; không retest login/JWT trong audit này. |
| Authorization | Global `apiAuthorization` resolve request path thành resource/action, lấy Role/grant, từ chối nếu thiếu hoặc invalid; permission catalog có scope/field definitions và field projection | Source verified; chưa chứng minh đầy đủ persisted Role grants, toàn bộ allow-path hoặc mọi data scope bằng runtime test. |
| Routes/controllers/services | Route handlers gọi controllers/services; một số nghiệp vụ được implement inline trong route; tracker ghi nhận các cặp route/controller có thể phân kỳ | Source verified; luồng end-to-end chỉ được test theo bằng chứng được trích dẫn. |
| Integrations | Có source cho email/SMS, webhooks, n8n, scheduled jobs, workflow/automation và integration configuration | Source presence verified; credentials, deployment, dry-run, action authorization và external side effects chưa kiểm tra. |

### Permission-prefix inventory

Đơn vị đếm là **router mount base** trong `server/index.js`, không phải mọi `app.use` call. Static source inventory cho kết quả:

**85 total = 19 mapped + 65 unmapped + 1 exempt.**

Ba mounts `/api/auth/login`, `/api/auth/register`, `/api/auth/forgot-password` là auth rate-limit middleware, không phải routers nên bị loại khỏi tổng. Permission catalog có 20 path keys: 19 khớp router mount base và key `/auth/users` map một nested route dưới `/api/auth`.

| Phân loại | Router mount prefixes |
|---|---|
| **Mapped (19)** | `/api/activity-logs`, `/api/backups`, `/api/config`, `/api/customers`, `/api/dashboard`, `/api/documents`, `/api/employees`, `/api/inventory`, `/api/leads`, `/api/leaves`, `/api/opportunities`, `/api/payments`, `/api/payrolls`, `/api/reports`, `/api/roles`, `/api/sales-orders`, `/api/stock-movements`, `/api/system`, `/api/tasks` |
| **Exempt (1)** | `/api/auth` — auth router có public/protected route handlers riêng. Global middleware chuyển tiếp các auth path chưa resolve thành catalog resource; đây không phải bằng chứng mọi auth endpoint public. |
| **Unmapped (65)** | `/api/activities`, `/api/advanced-analytics`, `/api/assets`, `/api/attendances`, `/api/automations`, `/api/bi`, `/api/categories`, `/api/commissions`, `/api/communications`, `/api/contacts`, `/api/contracts`, `/api/crm-analytics`, `/api/crm-workflows`, `/api/data`, `/api/departments`, `/api/ecommerce`, `/api/email`, `/api/email-automations`, `/api/email-sequences`, `/api/email-templates`, `/api/erp-reports`, `/api/events`, `/api/finance`, `/api/goals`, `/api/integrations`, `/api/invoices`, `/api/kb`, `/api/logistics`, `/api/marketing`, `/api/meetings`, `/api/n8n`, `/api/notifications`, `/api/oauth`, `/api/performances`, `/api/price-lists`, `/api/products`, `/api/project-advanced`, `/api/projects`, `/api/project-tasks`, `/api/project-wiki`, `/api/promotions`, `/api/proposals`, `/api/purchase-orders`, `/api/quotations`, `/api/recruitment`, `/api/reminders`, `/api/return-orders`, `/api/sales-enhanced`, `/api/sales-targets`, `/api/scheduled-jobs`, `/api/segmentation`, `/api/shifts`, `/api/shipments`, `/api/sms`, `/api/stock-alerts`, `/api/stock-counts`, `/api/stock-transfers`, `/api/suppliers`, `/api/supplychain`, `/api/surveys`, `/api/tickets`, `/api/trainings`, `/api/user-preferences`, `/api/warehouses`, `/api/webhooks` |

`/api/auth/users` có mapping nested riêng qua catalog key `/auth/users`; đây không phải mount thứ hai và không được tính là exempt.

`/api/departments` là một ví dụ cụ thể trong nhóm unmapped: route file có `protect`, HR permission và `departmentScope`, nhưng global authorization chạy trước router và không tìm thấy catalog resource cho prefix này; do đó không được xem là API đã hoạt động end-to-end. Tương tự, unmapped không đồng nghĩa đã kiểm tra từng route runtime; source cho thấy middleware có đường từ chối khi không resolve resource/action.

## 4.4. Verified Features

“Verified” dưới đây chỉ rõ loại evidence. Kết quả test được báo cáo là **historical**; audit hiện tại không chạy lại test.

| Chức năng | Trạng thái thực tế | File/API/model/service liên quan | Evidence và giới hạn |
|---|---|---|---|
| JWT authentication và đăng ký User | Implemented; bounded security behavior có historical test evidence | [`server/routes/auth.routes.js`](../../server/routes/auth.routes.js), [`server/middleware/auth.middleware.js`](../../server/middleware/auth.middleware.js), [`src/models/User.js`](../../src/models/User.js) | Tracker source ghi SEC-001 `FIXED — source/unit/API PASS`; audit này không retest. |
| Permission catalog và backend default-deny path | Implemented; chưa verify toàn bộ route/grant matrix | [`server/security/permissionCatalog.js`](../../server/security/permissionCatalog.js), [`server/middleware/rbac.middleware.js`](../../server/middleware/rbac.middleware.js), `apiAuthorization` ở [`server/index.js`](../../server/index.js) | Source thể hiện resource/action/grant resolution, deny khi thiếu mapping/grant và field filtering. Static inventory xác nhận 19 mapped mount bases, 65 unmapped, 1 auth exception; chưa runtime-probe tất cả. |
| Role API/configuration | Implemented; persisted grants và browser flow needs verification | [`server/routes/role.routes.js`](../../server/routes/role.routes.js), [`server/models/Role.js`](../../server/models/Role.js), [`server/security/permissionCatalog.js`](../../server/security/permissionCatalog.js) | Route CRUD/schema và catalog có trong source. Role count/persisted grants mâu thuẫn giữa các report; không có DB read mới. |
| Task persistence/history | Bounded path implemented and historically tested; transition policy/comments incomplete | `/api/tasks`; [`server/routes/task.routes.js`](../../server/routes/task.routes.js), [`server/controllers/task.controller.js`](../../server/controllers/task.controller.js), [`src/models/Task.js`](../../src/models/Task.js) | Report ghi Task persistence/API `1/1 PASS`; test source là gated tại [`tests/integration/phase1TaskPersistence.test.js`](../../tests/integration/phase1TaskPersistence.test.js). Không chứng minh persisted Role allow-path hoặc Owner-approved transition matrix; comments chưa đủ. |
| Finance Payment read | Read-only permission path implemented; bounded test evidence historical | `/api/payments`; [`server/routes/payment.routes.js`](../../server/routes/payment.routes.js), [`server/controllers/payment.controller.js`](../../server/controllers/payment.controller.js), `finance.payment` trong catalog | [`reports/P0_PHASE_1_SECURITY_ACCEPTANCE_REPORT.md`](../../reports/P0_PHASE_1_SECURITY_ACCEPTANCE_REPORT.md) ghi synthetic request-pipeline allow/deny, company scope, field allowlist và audit PASS. Không chứng minh persisted Accounting grant, Payment writes, Finance approval hoặc `/api/finance`. |
| Employee/Department records | Models/routes exist; partially implemented and not end-to-end verified | [`server/models/Employee.js`](../../server/models/Employee.js), [`server/models/Department.js`](../../server/models/Department.js), [`server/routes/employee.routes.js`](../../server/routes/employee.routes.js), [`server/routes/department.routes.js`](../../server/routes/department.routes.js) | Employee prefix có mapping `hr.employee`; department prefix unmapped. HR allow paths, field redaction, lifecycle/headcount và department scope cần test/config evidence. |
| System settings and feature flags | Implemented in source; runtime/database behavior unverified | `/api/config/modules`, `/api/config/features`, `/api/config/settings`; [`server/routes/config.routes.js`](../../server/routes/config.routes.js), [`server/models/SystemConfig.js`](../../server/models/SystemConfig.js) | Routes có handlers `protect`/`admin` và đọc/cập nhật `SystemConfig`; một số GET tạo default config nếu chưa có record. Không gọi các API này trong audit. |
| Liveness/readiness | Implemented in source; historical connected readiness evidence, disconnected case pending | [`server/index.js`](../../server/index.js), [`server/utils/healthStatus.js`](../../server/utils/healthStatus.js) | Progress/tracker reports `/health/ready` connected PASS; disconnected 503 chưa test. Không gọi endpoint. |
| Activity/Audit Log | Partial | [`server/models/ActivityLog.js`](../../server/models/ActivityLog.js), [`server/routes/activityLog.routes.js`](../../server/routes/activityLog.routes.js), [`server/controllers/activityLog.controller.js`](../../server/controllers/activityLog.controller.js) | Tracker ghi test API cho một số Role/User audit writes và default-denied reads; các business mutation hooks, write failure behavior, retention/redaction cần xác minh. |
| Workflow/AI | Workflow/integration source exists; business AI Agent not found in reviewed source | [`server/services/workflowEngine.service.js`](../../server/services/workflowEngine.service.js), [`server/services/aiLeadScoring.service.js`](../../server/services/aiLeadScoring.service.js) | Lead scoring là deterministic service; không thấy LLM-backed business Agent/tool executor. Workflow dry-run và external side-effect protections chưa được test ở audit này. |

## 4.5. Configuration Audit Baseline

Đây là baseline chuẩn bị Week 4 Stage 1, **không phải** kết quả triển khai Week 4.

| Hạng mục | Phân loại | Bằng chứng/source-level trạng thái | Khoảng trống |
|---|---|---|---|
| Organization Structure | **Existing but needs modification** | Department/Employee models và CRUD routes có; `/api/departments` không có mapping trong global catalog. [`Department.js`](../../server/models/Department.js), [`department.routes.js`](../../server/routes/department.routes.js) | Cần xác minh tree/manager semantics, route allow-path, tenant boundary, department transfer và headcount; không suy ra cấu hình hiện hành. |
| Employee Management | **Partially implemented** | Employee model/CRUD routes và `hr.employee` mapping có. [`Employee.js`](../../server/models/Employee.js), [`employee.routes.js`](../../server/routes/employee.routes.js) | Persisted HR grants, User–Employee–Department mapping, Manager scope, sensitive-field allowlist và lifecycle tests chưa xác nhận. |
| Role & Permission Configuration | **Existing but needs modification** | Role API/model, permission schema/catalog và UI source có. [`role.routes.js`](../../server/routes/role.routes.js), [`Role.js`](../../server/models/Role.js) | 65 mounted prefixes chưa map; persisted role count/grants không được truy cập; real/persisted Role allow-path chưa đủ bằng chứng. |
| Approval Configuration | **Partially implemented / NEEDS VERIFICATION** | `approve`/`reject` actions và các controller có nghiệp vụ liên quan; Maker–Checker policy được Owner chốt. [`finance.controller.js`](../../server/controllers/finance.controller.js), [`payroll.controller.js`](../../server/controllers/payroll.controller.js), [`leave.controller.js`](../../server/controllers/leave.controller.js) | Threshold, approver roster, delegation, self-approval prevention, execute separation và audit chưa có evidence bao phủ. Không tìm thấy central Approval configuration model trong lần rà soát; cần xác minh lại khi Stage 1. |
| System Settings | **Existing; runtime needs verification** | `/api/config` có module/features/settings routes và `SystemConfig`; mount `/api/config` mapped. [`config.routes.js`](../../server/routes/config.routes.js), [`SystemConfig.js`](../../server/models/SystemConfig.js) | Chưa xác minh persisted settings, quyền role thực tế, default values hoặc side effect tạo config record khi GET; không gọi API trong audit này. |
| Operational Settings | **Partially implemented / NEEDS VERIFICATION** | Health endpoints, integration/n8n/scheduler models/routes/services có trong source. Ví dụ [`IntegrationConfig.js`](../../server/models/IntegrationConfig.js), [`N8nSettings.js`](../../server/models/N8nSettings.js), [`ScheduledJob.js`](../../server/models/ScheduledJob.js) | Nhiều integration mounts unmapped; credentials, runtime status, dry-run, audit, retention và external-call safety chưa được xác minh. |

## 4.6. Target Architecture vs Actual Implementation

| Target / Owner-confirmed direction | Actual source/report state | Khoảng cách |
|---|---|---|
| Node.js + MongoDB foundation | Backend Node.js/Express 5 + MongoDB/Mongoose; frontend thực tế React/Vite | Hướng backend/DB phù hợp; React/Vite là frontend thực tế. Runtime/production topology chưa kiểm chứng mới. |
| Nền tảng quản lý doanh nghiệp trước, AI/automation sau | Có nhiều module CRUD, workflow/integration và deterministic lead scoring | Chưa xác nhận toàn bộ luồng nghiệp vụ hoạt động; không tìm thấy business AI Agent. |
| Focused MVP, không sao chép ERP lớn | Source chứa nhiều module mở rộng (Marketing, E-commerce, Logistics, BI, v.v.) | Ranh giới MVP cuối cần Owner xác nhận; source tồn tại không đồng nghĩa nằm trong acceptance. |
| Multi-tenant với data isolation | Không xác nhận được tenant resolver/data isolation xuyên middleware, model queries và API | Multi-tenancy vẫn là định hướng; physical design và cross-tenant tests `NEEDS VERIFICATION`. |
| Default Deny, System Admin tách Enterprise Admin, Resource/Action/Scope + field protection | Catalog và middleware có; tổng prefix breakdown được kiểm kê; Department mount unmapped; role allow paths chưa đủ test | Cần map/API matrix, real Role configuration, scope/field enforcement evidence và ranh giới admin hoàn chỉnh. |
| Finance/HR policy B; Maker–Checker; Audit Log | Owner policy được ghi nhận; một số read/CRUD/audit paths có trong code | Policy approval không đồng nghĩa configuration, implementation, test pass hoặc Owner acceptance. |
| AI Agent kế thừa quyền người dùng | Không tìm thấy business Agent executor/tool authorization path | Chưa triển khai; không được truy cập dữ liệu doanh nghiệp ngoài actor scope khi xây dựng sau này. |

## 4.7. Security & Authorization Risks

Các mục dưới đây là **rủi ro/verification gaps**, không phải kết luận khai thác được hoặc tuyên bố hệ thống an toàn.

| Chủ đề | Bằng chứng hiện có | Rủi ro / điều chưa được chứng minh |
|---|---|---|
| Permission mapping | 85 = 19 mapped + 65 unmapped + 1 auth mount exception; `permissionResourceForPath` và global deny path trong catalog/middleware | 65 router groups chưa có catalog resource; có thể không dùng được qua global gate. Chưa probe toàn bộ endpoint. |
| Default Deny | Middleware từ chối khi không resolve resource/action hoặc grant; global mount đứng trước route mounts | Source có cơ chế, nhưng cần test deny/allow thực tế và xác nhận không có mount/entry path bỏ qua middleware. |
| Data Scope | Catalog khai báo own/assigned/department/company; middleware có Department scope helpers | Enforcement khác nhau theo route/controller; không có bằng chứng end-to-end cho mọi list/detail/aggregate/export. |
| Field-level Permission | Catalog có field allowlists và middleware response filtering | Leave/Payroll/Finance/document response/populate/export cần role-specific API tests; issue HR-003 và PAY-001 còn mở trong tracker. |
| Tenant isolation | Owner direction và source scan được ghi nhận trong master context | Không chứng minh tenant resolver, query scoping, tenant keys/indexes hoặc cross-tenant test; không tuyên bố isolation hoàn thiện. |
| Admin boundaries | Catalog validation tách system resources cho `admin` và business resources cho `ceo`; Role mapping hiện hữu | Persisted Role grants và danh tính System Admin/Enterprise Admin thực tế chưa được xác minh. |
| Finance permissions | Payment catalog chỉ cho read; Finance/Payment routes và controllers tồn tại | Phương án B chưa được chứng minh end-to-end; Manager không mặc định approve/pay; User không có Finance nội bộ. Approval/self-approval và write actions còn gap. |
| HR permissions | Employee mapping khai báo own/department/company; route middleware có department/HR checks | Manager field boundary, HR company-wide access, User own-data access, `/api/departments` mapping và HR allow paths chưa đủ kiểm thử. |
| Approval/Maker–Checker | Owner policy approved; controller/action references có trong source | Không có evidence đầy đủ về distinct actor IDs, threshold, assigned chain, missing-chain fail-closed, execute separation và audit. |
| Audit logging | ActivityLog model/routes và limited Role/User test evidence được ghi nhận | Business coverage, immutable behavior, fail behavior, retention, redaction và access scope chưa xác minh. |
| AI Agent authorization | Owner yêu cầu Agent kế thừa quyền user; không thấy business Agent executor | Chưa có implementation để chứng minh actor-scoped retrieval/action/audit. Không coi lead scoring hoặc n8n là business Agent. |

## 4.8. Missing Information & Verification Gaps

1. **Permission coverage:** count đã reconcile bằng source inventory; runtime behavior từng route, đặc biệt 65 unmapped và auth handlers, chưa được kiểm thử.
2. **Issue metadata:** handover giữ đủ 54 Issue ID và đã đồng bộ Priority/Status nguyên văn theo tracker gốc. Tracker gốc không có Title column; handover dùng nhãn ngắn. Discovery Week/Target Phase chưa được ghi nhất quán nên để `NEEDS VERIFICATION`. Chi tiết Owner Decision/dependency/acceptance crosswalk tiếp tục truy vết tại tracker gốc.
3. **Week 3 acceptance:** trạng thái vẫn `ACCEPTANCE READY FOR OWNER REVIEW`; không tìm thấy bằng chứng Owner nghiệm thu cuối. OD-01–OD-28 policy được Owner phê duyệt theo [`reports/PROJECT_PROGRESS.md`](../../reports/PROJECT_PROGRESS.md); implementation/test/acceptance là các trạng thái riêng.
4. **Persisted configuration:** báo cáo có số Role khác nhau (snapshot 3 và report khác 9); không kết nối DB để giải quyết. Role grants/allow paths cần xác minh theo quy trình được Owner cho phép.
5. **Organization/HR:** department tree, department transfer, employee lifecycle, direct-manager scope, field allowlist và headcount cần configuration/test evidence.
6. **Finance/Approval:** approver roster, thresholds, maker/checker identities, self-approval denial, payment/ledger writes và execute controls chưa đủ evidence.
7. **Tenant strategy:** shared DB vs database-per-tenant, tenant key/resolution, lifecycle và test isolation chưa được quyết định/kiểm chứng trong nguồn hiện có.
8. **AI/automation:** Agent provider/use case, actor context, tool allowlist, confirmation, audit, dry-run/idempotency và external credentials cần Owner/configuration review.
9. **Test/runtime:** các PASS trong handover là lịch sử từ report; audit này không chạy tests/build/lint. Disconnected readiness, broad DB suite và transaction-dependent cases có gap theo report.
10. **Week 4 (snapshot of this audit):** Stage 1–7 were then Planned / Not Started; that status is superseded by the completed Stage 1 audit linked above. Stage 2–7 remain planned.

## 4.9. Documentation Changes

| File | Nội dung reconcile | Lý do |
|---|---|---|
| [`ARCHITECTURE_DECISIONS.md`](ARCHITECTURE_DECISIONS.md) | Cập nhật inventory authorization: 85 = 19 + 65 + 1; phân biệt auth exception với nested `/auth/users`. | Làm rõ mẫu số và không gọi auth mount là public toàn phần. |
| [`PROJECT_MASTER_CONTEXT.md`](PROJECT_MASTER_CONTEXT.md) | Đồng bộ count, semantics auth exception và link đến audit report. | Tránh mâu thuẫn kiến trúc/authorization với các tài liệu khác. |
| [`AI_HANDOVER.md`](AI_HANDOVER.md) | Đồng bộ count; cập nhật trạng thái công việc tại thời điểm reconcile; xác nhận chỉ tài liệu thay đổi. | Bảo đảm AI mới nắm trạng thái hiện hành ở thời điểm báo cáo; trạng thái mới được cập nhật ở phần đầu tài liệu. |
| [`PROJECT_PROGRESS.md`](PROJECT_PROGRESS.md) | Cập nhật prefix coverage row, giữ Week 3 acceptance và Week 4 plan. | Tách historical test evidence khỏi acceptance và implementation. |
| [`ISSUE_TRACKER.md`](ISSUE_TRACKER.md) | Đối chiếu đủ 54 IDs; thay các nhãn Status/format Priority đã chuẩn hóa trong bản handover trước bằng giá trị nguyên văn từ Issue Register; đặt Discovery Week/Target Phase thành `NEEDS VERIFICATION`; ghi rõ title ngắn và truy vết tracker gốc. | Khôi phục khả năng đối chiếu trực tiếp; không tự đổi trạng thái gốc hoặc làm đầy metadata chưa có nguồn. |
| [`PROJECT_AUDIT_REPORT.md`](PROJECT_AUDIT_REPORT.md) | Tạo báo cáo độc lập gồm source architecture, evidence, configuration baseline, risks, gaps, change log và next steps. | Tạo tài liệu audit có thể truy vết cho handover. |

**Bảo toàn phạm vi:** chỉ sáu file Markdown trong `docs/project-management/` được chỉnh sửa/tạo trong lượt reconcile này. Không sửa source/configuration, không thao tác database, không chạy seed/migration/test/build.

## 4.10. Recommended Next Steps

Chuẩn bị **Week 4 – Stage 1: Audit Configuration** theo hướng read-only, chưa triển khai:

1. Owner xác nhận tài liệu nguồn nào là chuẩn cho các giá trị cấu hình, Issue metadata còn thiếu, test authorization và môi trường được phép kiểm tra.
2. Lập inventory cấu hình từ source và reports trước; ghi rõ setting nào là default trong code, setting nào cần runtime/DB evidence. Không gọi endpoint GET nếu handler có thể tạo record hoặc ghi dữ liệu.
3. Đối chiếu 85 router mounts với permission catalog; phân công quyết định Owner cho 65 unmapped prefixes và kiểm thử có scope. Không mở default access để làm chức năng hoạt động.
4. Khi được cấp quyền riêng, xác minh Role count/grants và User–Employee–Department mappings bằng quy trình read-only đã duyệt; không tự seed/provision/migrate.
5. Giữ Finance/HR/approval policy B và OD-01–OD-28; chuyển từng cấu hình còn thiếu thành câu hỏi cần Owner quyết định, không tự đặt threshold/approver/field access.
6. Trước test/implementation, xác nhận isolated DB, backup/restore, topology, test identities, fixture cleanup, test window và acceptance criteria. Tại thời điểm báo cáo này, Week 4 vẫn **Not Started**; trạng thái hiện tại được ghi ở phần cập nhật đầu tài liệu.

## Kết luận handover

Bộ tài liệu đã **đủ dùng làm handover có điều kiện tại thời điểm lập báo cáo**: mục tiêu/Owner policy, kiến trúc source-level, tình trạng Week 3, các Issue ID và next-step boundary được liên kết; phép tính permission prefix hiện khớp; Priority/Status đã giữ đúng nguồn. Week 4 Stage 1 hiện đã hoàn tất; Stage 2 chưa bắt đầu.

Chưa nên coi đây là source-of-truth hoàn toàn tự đủ cho mọi quyết định/configuration: persisted Role state, exact discovery/target phase, runtime behavior, tenant isolation, field-level/data-scope coverage và approval configuration còn `NEEDS VERIFICATION`. Hãy duy trì [`reports/ISSUE_TRACKER.md`](../../reports/ISSUE_TRACKER.md) làm nguồn chi tiết cho Issue crosswalk và cập nhật cả sáu tài liệu khi có evidence hoặc xác nhận Owner mới.
