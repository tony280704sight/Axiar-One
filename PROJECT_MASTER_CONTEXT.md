# Axiar One — Project Master Context

**Ngày cập nhật:** 2026-12-01  
**Mục đích:** nguồn bối cảnh chuẩn cho Owner, nhóm phát triển và AI Assistant tiếp nhận dự án.  
**Phạm vi kiểm tra:** source hiện có, cấu hình mẫu, test/report trong workspace; không đọc nội dung `.env`, không truy cập DB, không chạy migration/seed/build/test trong lần audit tài liệu này.

## Quy ước xác minh

| Nhãn | Ý nghĩa |
|---|---|
| **VERIFIED** | Được đối chiếu trong source hoặc có kết quả kiểm thử cụ thể được trích dẫn. |
| **CONFIRMED DECISION** | Định hướng/chính sách Owner đã cung cấp hoặc xác nhận. Không đồng nghĩa đã triển khai. |
| **INFERRED** | Suy luận hợp lý từ code hoặc báo cáo, chưa được Owner xác nhận. |
| **NOT IMPLEMENTED** | Chưa tìm thấy triển khai tương ứng trong source đã rà soát. |
| **NEEDS VERIFICATION** | Bằng chứng thiếu, cũ, mâu thuẫn hoặc cần kiểm thử/runtime/config xác nhận. |

`PASS` trong báo cáo lịch sử không phải kết quả chạy lại của audit tài liệu ngày 2026-12-01. Số lượng route/model/file là inventory, không phải tỷ lệ hoàn tất chức năng.

## 1. Project Overview

- **Tên:** Axiar One.
- **CONFIRMED DECISION:** nền tảng điều hành doanh nghiệp thông minh, có định hướng tích hợp AI Agent hỗ trợ quản lý tri thức.
- **VERIFIED:** codebase hiện là ứng dụng một package gồm SPA React/Vite và API Node.js/Express sử dụng MongoDB/Mongoose. Backend khởi tạo các nhóm route theo `/api/*`; frontend khai báo route/page và gọi API qua Axios.
- **INFERRED:** codebase có nguồn gốc/định danh sản phẩm rộng hơn Axiar One; còn dấu vết tên Metazon 360 và CRM+ERP trong compose/runtime message. Cần thống nhất tên hiển thị và deployment naming khi làm sản phẩm, không tự đổi trong audit này.
- **NEEDS VERIFICATION:** trạng thái vận hành hiện tại, môi trường được phép dùng, số Role/fixture đang lưu và việc Owner đã nghiệm thu cuối P0 Phase 1.

## 2. Vision & Mission

- **CONFIRMED DECISION:** xây nền tảng quản lý doanh nghiệp trước; AI Agent và tự động hóa nâng cao sau.
- **CONFIRMED DECISION:** không chạy theo ERP khổng lồ thiếu trọng tâm; nền tảng hướng đến quản lý nhiều doanh nghiệp với cách ly tenant; AI là thành phần của hệ thống điều hành chứ không phải sản phẩm tách rời.
- **OWNER CONFIRMED (2026-12-01):** MVP phục vụ một doanh nghiệp; thiết kế Organization data boundary ngay từ đầu để sẵn sàng mở rộng Multi-tenant; không triển khai Multi-tenant hoàn chỉnh trong MVP.
- **INFERRED:** ưu tiên các luồng cốt lõi có nguồn dữ liệu, quyền truy cập và quy trình vận hành đáng tin cậy trước khi mở rộng automation/AI.
- **NOT IMPLEMENTED:** chưa xác nhận có tenant isolation end-to-end hoặc AI Agent có quyền truy cập nghiệp vụ theo actor.

## 3. Business Problems

- **INFERRED:** vận hành CRM, bán hàng, tài chính, nhân sự, dự án và báo cáo trên nhiều module/API có thể gây phân mảnh thông tin, quyền truy cập và báo cáo.
- **INFERRED:** các workflow có thể hỗ trợ phối hợp/tự động hóa, nhưng các hành động thay đổi dữ liệu và tích hợp ngoài cần kiểm soát authorization, audit và side effects.
- Đây là framing suy ra từ phạm vi source và định hướng Owner, không phải kết quả nghiên cứu người dùng/thị trường. **NEEDS VERIFICATION** qua Owner và stakeholder.

## 4. Target Users

- **CONFIRMED DECISION:** vai trò nghiệp vụ/quản trị được đề cập gồm System Admin, Enterprise Admin, Accounting, HR, Manager và User/Employee; các chính sách Finance/HR khác nhau theo role.
- **INFERRED:** nhân viên vận hành, quản lý phòng ban, bộ phận tài chính/nhân sự và người quản trị doanh nghiệp là nhóm người dùng mục tiêu.
- **NEEDS VERIFICATION:** taxonomy vai trò cuối cùng, tenant owner, người dùng ngoài doanh nghiệp và nhóm self-service; `User.role` trong source hiện là một giá trị đơn, không phải danh sách role.

## 5. Product Positioning

- **CONFIRMED DECISION:** nền tảng điều hành doanh nghiệp có thể mở rộng nhiều doanh nghiệp/tenant; triển khai nền quản lý trước rồi AI/automation sau.
- **VERIFIED:** UI/API hiện có phạm vi module rộng (CRM, Sales/ERP, Inventory, Finance, HR, Projects, Reports/BI, Marketing, E-commerce, Supply Chain, Integrations và các module khác).
- **NEEDS VERIFICATION:** module MVP thực sự được chọn và sản phẩm nào sẽ được đưa vào acceptance. Sự hiện diện của page, model hoặc route không chứng minh tính năng hoạt động đầy đủ.

## 6. Core Modules

| Module/nhóm | Bằng chứng source | Mức xác minh |
|---|---|---|
| Authentication & user | `src/models/User.js`, `server/routes/auth.routes.js`, `server/middleware/auth.middleware.js` | JWT/auth flow tồn tại; các luồng đăng nhập đầy đủ không được chạy lại trong audit này. |
| Role & permission | `server/security/permissionCatalog.js`, `server/middleware/rbac.middleware.js`, `server/routes/role.routes.js` | Catalog v1, resource/action/scope/field và API Role có trong source; grants persisted và allow-path đầy đủ cần xác minh. |
| CRM | Customer, Lead, Opportunity, Tasks; routes/controllers/models tương ứng dưới `server/` và `src/` | Nhiều endpoints/UI có; một số scope, workflow và cross-record behavior chưa được nghiệm thu. |
| Sales, ERP & Inventory | Product, Invoice, SalesOrder, StockMovement, warehouse/count/transfer | Mô hình và route có; transaction/ledger và UI/API consistency còn issue mở. |
| Finance | `server/routes/finance.routes.js`, `server/routes/payment.routes.js`, Finance/Payment models/controllers | Payment read có policy source riêng; Finance writes, approval và self-approval chưa được chứng minh/triển khai đầy đủ. |
| HR | Employee, Department, Leave, Payroll, Attendance, recruitment/training/performance | Một số scope/projection có; field policy, workflow approver và role allow-path còn thiếu. |
| Projects & tasks | Projects, `tasks.task`, `project-tasks`, project advanced | Task thông thường có bounded test report; ProjectTask có source-level object-scope concern. |
| Reports & BI | Dashboard, reports, analytics | Aggregations/routes tồn tại; scope, nguồn KPI thống nhất và dữ liệu thực cần xác minh. |
| Integrations & automation | Email/SMS, webhooks, scheduled jobs, n8n, CRM workflow | Connectors/engines tồn tại; cấu hình, dry-run, action authorization và external effects chưa nghiệm thu. |
| AI | Lead scoring service có tính điểm/insight theo quy tắc; một số tên route/module chứa “AI” | Chưa thấy LLM-backed business Agent/tool executor trong source đã rà soát; không gọi heuristic scoring là AI Agent. |

Danh sách route mounts thực tế nằm tại [`server/index.js`](../../server/index.js); UI route catalog nằm tại [`src/App.jsx`](../../src/App.jsx).

## 7. Technology Stack

| Lớp | VERIFIED từ manifest/source | Ghi chú |
|---|---|---|
| Frontend | React 18, Vite 7, React Router 6, TanStack Query, Axios | `package.json`, `vite.config.js`, `src/`. |
| Backend | Node.js, Express 5 | API REST trong `server/`; `.nvmrc` ghim Node `18.18.0`. |
| Database/ODM | MongoDB, Mongoose 8 | Kết nối ứng dụng đọc `MONGODB_URI` tại `src/services/database.js`; schema/model nằm ở cả `src/models/` và `server/models/`. |
| Auth/security packages | `jsonwebtoken`, `bcryptjs`, `speakeasy`, `helmet`, CORS, rate-limit, sanitization packages | Package có mặt không tự xác nhận mọi control được cấu hình/kiểm thử. |
| UI/data | Recharts, Lucide, React Hook Form, Yup, date-fns | Được khai báo trong manifest; mức sử dụng từng dependency chưa được đánh giá lại. |
| Infra/integrations | Docker Compose, nginx, optional Redis, n8n, PostgreSQL cho dịch vụ n8n trong một số compose | Cấu hình trong `docker/`; không có deployment nào được chạy/xác minh trong lần audit này. |
| Tests/tooling | Node built-in test runner trong npm scripts, ESLint, Vite | `jest.config.js` còn tồn tại nhưng npm test scripts hiện dùng `node --test`; CI workflow không có job chạy test. |

**CONFIRMED DECISION:** Owner định hướng Node.js và MongoDB. React/Vite/Express là stack frontend/backend thực tế quan sát được, không phải giả định Owner.

## 8. System Architecture

```text
React SPA (Vite)
  └─ Axios client + JWT Bearer
       └─ Express 5 REST API (/api/*)
            ├─ security / auth / global permission middleware
            ├─ route handlers → controllers/services
            ├─ Mongoose models (server/models + src/models)
            └─ MongoDB
```

- **VERIFIED:** entry backend `server/index.js` cấu hình middleware, global API authorization trước router mounts, nhiều route groups và health endpoints.
- **VERIFIED:** frontend `src/services/api.js` thêm JWT từ `localStorage`; backend `protect` xác thực JWT và nạp User.
- **VERIFIED:** models không ở một thư mục canonical duy nhất; có model trùng/khác nguồn như hai đăng ký `Event` được Issue Tracker nêu.
- **NEEDS VERIFICATION:** mọi UI page có API tương ứng, mọi route file đều mounted, mọi controller được router sử dụng và mọi module đi qua permission policy đã review.
- **INFERRED:** đây là modular monolith, chưa phải microservice architecture.

## 9. Database Architecture

- **VERIFIED:** MongoDB qua Mongoose; kết nối chính dùng `MONGODB_URI`. Runtime `server/config/runtime.js` yêu cầu `MONGODB_URI` và `JWT_SECRET`.
- **VERIFIED:** domain models gồm CRM, User/Role, Employee/Department, finance/payroll, task/project, inventory, workflow/integrations. Model source tồn tại ở `src/models/` lẫn `server/models/`.
- **NEEDS VERIFICATION:** canonical owner cho từng schema, toàn bộ Mongoose refs, index consistency, production topology và dữ liệu đang tồn tại. Không truy vấn DB trong audit này.
- **HISTORICAL EVIDENCE, chưa retest:** báo cáo Week 3 ghi 121 collections, 7 documents và MongoDB standalone. Không suy diễn số liệu này là snapshot mới hoặc là trạng thái production.
- **RỦI RO CẤU HÌNH:** `docker/docker-compose.dev.yml` định nghĩa MongoDB container không thể hiện replica set; báo cáo hiện hành cũng ghi topology standalone, nên transaction-dependent test đang block. Không chạy Compose.

## 10. Authentication & Authorization Overview

- **VERIFIED:** JWT Bearer auth ở backend, User có role đơn (`User.role`); React lưu token trong local storage.
- **VERIFIED by static source inventory:** Permission Catalog v1 định nghĩa resource/action/scope/field; middleware `apiAuthorization` từ chối prefix/resource/action không được map. Có **85 router mounts = 19 mapped + 65 unmapped + 1 exempt** (`/api/auth`). Ba auth rate-limit mounts không phải router mounts và không tính vào tổng. `/api/auth/users` có mapping nested riêng; nhánh auth exception chỉ chuyển các route auth chưa có resource mapping tới route handlers, không biến mọi auth endpoint thành public.
- **NEEDS VERIFICATION:** chưa probe từng mount bằng runtime; danh sách 65 unmapped prefixes và cách đếm được ghi trong [`PROJECT_AUDIT_REPORT.md`](PROJECT_AUDIT_REPORT.md).
- **VERIFIED:** finance Payment catalog chỉ định read, company scope và fields giới hạn; role grant phải explicit, không được suy ra từ tên role.
- **NEEDS VERIFICATION:** persisted grants hiện tại. Tài liệu Workspace nêu snapshot 3 Roles ở một số chỗ và 9 Roles ở báo cáo P0 khác; không có DB read mới để giải quyết mâu thuẫn.
- **NOT IMPLEMENTED / NEEDS VERIFICATION:** quyền theo toàn bộ resource/API, direct department scope nhất quán, export permission, approval/self-approval, audit toàn miền nghiệp vụ và kiểm chứng allow-path theo Role thực.

## 11. Multi-tenant Strategy

- **OWNER CONFIRMED (2026-12-01):** MVP serves one enterprise; organization data boundary is required from the start; future Multi-tenant expansion is required; full Multi-tenant is outside MVP.
- **VERIFIED SOURCE SCAN:** current `User`, `Employee` and `Department` contracts do not establish an Organization Context or consistent organization key; global middleware does not enforce organization-scoped queries. See [`WEEK_4_STAGE_2A_ORGANIZATION_DESIGN.md`](WEEK_4_STAGE_2A_ORGANIZATION_DESIGN.md).
- **NOT IMPLEMENTED (current source evidence):** no verified Organization/Membership model, tenant resolver, tenant-aware authorization, consistent tenant keys, tenant-scoped queries or cross-organization test coverage.
- **OWNER CONFIRMED for Stage 2A design:** exactly one active OrganizationMembership/User in MVP, no tenant switching, future multiple-membership extensibility; preserve `User.role`, membership does not grant business permission, and detailed role configuration is Stage 4. Bootstrap is controlled by an authorized operator, with the first Enterprise Admin separately provisioned and audited.
- **OWNER CONFIRMED for Stage 2A design:** Organization lifecycle is Active/Suspended/Archived with ordinary business access blocked for Suspended/Archived, data/history retained, explicit authority and Audit Log; archived recovery is a controlled special process. Department, Position and reporting constraints/history are documented in Section 25 of the design.
- **OWNER CONFIRMED security/test gate:** Organization Context is server-derived and enforced through a shared backend boundary; client organization IDs are untrusted; Default Deny, Resource/Action/Scope/Field permissions and separately authorized Audit Log reads remain required. Backup/isolated restore, rollback and comprehensive isolated testing precede migrations; Stage 2B requires separate explicit authorization.
- **PROPOSED, not implemented:** Organization identity plus organization-owned record keys and server-derived membership context. The design intentionally does not choose shared database versus database-per-tenant.
- **OWNER FOLLOW-UP before implementation:** physical topology, exact role/grant contract, bootstrap/lifecycle mechanics, remaining Department/Position/reporting implementation details, shared-reference ownership and migration/test prerequisites. Confirmed business requirements must not be reopened or treated as implemented.

## 12. AI Agent Direction

- **CONFIRMED DECISION:** AI Agent tương lai phải kế thừa quyền của user, có data scope và không được là đường bypass authorization.
- **VERIFIED:** `server/services/aiLeadScoring.service.js` là heuristic/deterministic scoring service; n8n client là automation integration.
- **NOT IMPLEMENTED:** chưa tìm thấy business Agent executor/LLM tool orchestration trong source scan này.
- **NEEDS VERIFICATION:** Owner xác nhận use cases, model/provider, data retrieval, human confirmation, audit and retention before implementation.

## 13. Automation Direction

- **CONFIRMED DECISION:** automation nâng cao sau khi nền quản lý, permission và audit đủ vững.
- **VERIFIED:** source có workflow engine, scheduled jobs, webhooks, email/SMS và n8n service.
- **NOT VERIFIED:** external credentials/services, safe dry-run, idempotency, actor context, authorization per action, side-effect handling. Không chạy workflow hoặc kết nối dịch vụ trong audit.

## 14. Development Principles

1. Default deny; backend là enforcement point.
2. Phân biệt System Admin với quyền quản trị nghiệp vụ; không mặc định quyền dữ liệu từ tên role hoặc OrganizationMembership.
3. Permission theo Resource / Action / Scope; field-level protection khi có dữ liệu nhạy cảm.
4. Maker–Checker, cấm self-approval và Audit Log cho hành động nhạy cảm.
5. AI Agent tương lai chỉ hành động trong quyền của user và cần audit/confirmation phù hợp.
6. Không coi UI, route, model hoặc mock/fallback là chức năng đã nghiệm thu.
7. Không seed/migrate/ghi/xóa DB, không chạy workflow có side effect nếu chưa được Owner cấp quyền và kiểm soát an toàn.
8. Giữ nguyên scope đã được Owner quyết định; không xóa module/collection để “dọn” codebase.

## 15. Project Scope

- **CONFIRMED:** nền tảng doanh nghiệp tập trung, quản lý trước, AI/automation sau; target multi-tenant là định hướng tương lai.
- **INFERRED MVP candidates:** Authentication/Role, Organization/Department/Employee, CRM và task cơ bản, Finance/HR permissions, audit và reports có scope.
- **NEEDS VERIFICATION:** danh sách module MVP, acceptance criteria theo module and physical tenant topology. Organization/membership lifecycle requirements are Owner-confirmed in the Stage 2A design; implementation is not verified.
- Module Marketing, E-commerce, Logistics, BI mở rộng, payroll/tax nâng cao, n8n và nhiều tính năng khác có source; không mặc định nằm trong MVP. Xem [`reports/ISSUE_TRACKER.md`](../../reports/ISSUE_TRACKER.md) và [`reports/MODULE_INVENTORY.md`](../../reports/MODULE_INVENTORY.md).

## 16. Current Project Status

- **Week 1:** báo cáo ghi DONE (29/11/2026); đã khởi chạy local frontend/backend, health/auth thiếu token và build được kiểm tra. Đây là kết quả lịch sử, không retest.
- **Week 2:** báo cáo ghi DONE (29/11/2026); inventory và read-only audit module/codebase đã lập.
- **Week 3:** OD-01–OD-28 được Owner xác nhận approved (28/28). P0 Permission Catalog/Task/Finance read có kết quả giới hạn; trạng thái là **ACCEPTANCE READY FOR OWNER REVIEW**, không phải Owner nghiệm thu cuối.
- **Week 3 readiness:** báo cáo readiness ghi implementation/test gate bị block bởi recovery, topology transaction, test identities/fixtures và authorization prerequisites. Phải phân biệt gate này với test PASS bounded của P0 Phase 1.
- **Outstanding:** 65 prefixes unmapped (trong 85 router mounts; `/api/auth` là exempt mount và `/api/auth/users` có mapping nested), persisted Role allow-path, Task transition/comments, Finance approval/self-approval, full API matrix, ProjectTask scope, sensitive HR/payroll/finance, audit coverage, and Organization/tenant implementation.
- **Week 4:** Stage 1 Configuration Audit complete; Stage 2A design updated with Owner-confirmed requirements and ready for Owner review; Stage 2B implementation has not started and is not authorized. See Section 25 of [`WEEK_4_STAGE_2A_ORGANIZATION_DESIGN.md`](WEEK_4_STAGE_2A_ORGANIZATION_DESIGN.md) and [`PROJECT_PROGRESS.md`](PROJECT_PROGRESS.md).
- Nguồn điều phối: [`PROJECT_PROGRESS.md`](PROJECT_PROGRESS.md), [`ISSUE_TRACKER.md`](ISSUE_TRACKER.md), quyết định gốc [`reports/OWNER_DECISIONS_WEEK_3.md`](../../reports/OWNER_DECISIONS_WEEK_3.md).

## Audit Coverage & Limitations

Đã lập bản đồ `src/`, `server/`, `tests/`, `config/`, `docker/`, `docs/`, `reports/` (loại `node_modules/` và `dist/` khỏi source review); đọc trực tiếp backend entry/middleware/catalog, User/Role/Employee/Department/Task models, Task/ProjectTask/Role/Finance/Payroll/Leave/Employee routes/controllers, frontend API/auth/task client, automation services, package/CI/Compose cấu hình và các báo cáo Week 1–3. Static enumeration: 583 file dưới `src/`, 290 dưới `server/`, 12 dưới `tests/`; số lượng gồm CSS/config/fixture, không phải source JS thuần. Week 4 Stage 2A subsequently rechecked Organization, Department, Position, authentication, permission catalog, Department UI and relevant tests; see [`WEEK_4_STAGE_2A_ORGANIZATION_DESIGN.md`](WEEK_4_STAGE_2A_ORGANIZATION_DESIGN.md). Stage 2A was documentation-only and its proposed design is not implementation evidence.

Không đọc từng dòng của tất cả hàng trăm page/component; dùng inventory và issue audit hiện có để bổ sung đối chiếu module. Không chạy test/build/lint/DB commands trong lượt này. Không đọc `.env` hay kiểm tra secret. Tài liệu này phải cập nhật khi có thay đổi code, configuration, policy hoặc kết quả test mới.
