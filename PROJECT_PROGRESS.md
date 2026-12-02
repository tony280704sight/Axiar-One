# Axiar One — Project Progress

**Ngày cập nhật:** 2026-12-02  
**Quy tắc:** kết quả Week 1–3 dưới đây được trích từ báo cáo hiện có; Week 4 Stage 1 có audit source và unit test riêng được ghi rõ bên dưới. Không truy cập DB. `Planned` không phải `In Progress` hay `Done`.

## Tóm tắt trạng thái

| Giai đoạn | Trạng thái ghi nhận | Kết luận |
|---|---|---|
| Week 1 | Done (theo báo cáo 2026-11-29) | Local startup/health/build đã được báo cáo PASS; không retest. |
| Week 2 | Done (theo báo cáo 2026-11-29) | Read-only module/codebase audit và inventories đã lập; không retest. |
| Week 3 — readiness review | Completed; implementation/test readiness blocked | OD-01–OD-28 approved; recovery/topology/test authorization prerequisites còn block. |
| P0 Phase 1 — Permission Catalog & Role Mapping | Acceptance ready for Owner review | Task persistence/API test 1/1 và một số test khác được báo cáo PASS trong scope giới hạn; **không phải Owner acceptance cuối**. |
| Week 4 | In Progress — Stage 1 Complete; Stage 2A Owner Accepted; Stage 2B execution breakdown ready, implementation not authorized | Configuration audit and Stage 2A design/local-source verification documented; Stage 2B implementation remains NOT STARTED – NOT AUTHORIZED. |

## Week 1 — Tiếp nhận và phân tích dự án

| Trường | Nội dung |
|---|---|
| Objectives | Tiếp nhận codebase, kiểm tra cách khởi chạy, cấu hình và trạng thái môi trường. |
| Planned Tasks | **NEEDS VERIFICATION:** kế hoạch chi tiết chưa có trong report. |
| Implemented Tasks | Theo [`reports/WEEK_1_REPORT.md`](../../reports/WEEK_1_REPORT.md): inventory cấu trúc/config; khởi chạy frontend/backend; kiểm tra health và auth thiếu token; đọc-only Mongo inventory; ghi nhận vấn đề. |
| Test Results | Lịch sử: frontend/backend startup, health, auth thiếu token và Vite build PASS; lint FAIL (687 errors/74 warnings trong report); Jest invocation FAIL vì executable thiếu. Đây không phải lần chạy hiện tại. |
| Completed Items | Báo cáo Week 1 đánh dấu DONE; ghi nhận không chạy seed/migration/destructive cleanup. |
| In-progress Items | N/A trong report; cần đối chiếu lịch sử project nếu cần. |
| Pending Items | Authenticated business flows, integrations, test framework/configuration, lint baseline và data safety. |
| Blockers | Không có credentials/authorized test users trong lần kiểm tra; Redis/n8n/email chưa xác minh theo report. |
| Acceptance Status | DONE theo report; không có bằng chứng Owner sign-off độc lập trong tài liệu được kiểm tra. |
| Handover Notes | Không dùng trạng thái startup/build như bằng chứng nghiệp vụ hoàn chỉnh. |

## Week 2 — Audit modules và codebase

| Trường | Nội dung |
|---|---|
| Objectives | Đối chiếu frontend routes/pages, backend routes/controllers/services, models và luồng liên module. |
| Planned Tasks | **NEEDS VERIFICATION:** plan chi tiết không được ghi riêng. |
| Implemented Tasks | Theo [`reports/WEEK_2_AUDIT_REPORT.md`](../../reports/WEEK_2_AUDIT_REPORT.md): module inventory, model/dependency/cleanup candidates, UI/API mismatch và static risk review. Không thay đổi source theo report. |
| Test Results | Không chạy CRUD/workflow authenticated; Mongo topology được report ghi standalone; các findings chủ yếu source-level. |
| Completed Items | Report Week 2 đánh dấu DONE; có [`reports/MODULE_INVENTORY.md`](../../reports/MODULE_INVENTORY.md), [`reports/MODEL_INVENTORY.md`](../../reports/MODEL_INVENTORY.md), cleanup plan. |
| In-progress Items | Không ghi nhận. |
| Pending Items | Chọn MVP, xử lý source findings theo Owner authorization, test các luồng nghiệp vụ thực. |
| Blockers | Thiếu authorized role accounts/fixtures và transaction-capable topology theo report. |
| Acceptance Status | DONE theo report, không đồng nghĩa các issue đã sửa. |
| Handover Notes | Cleanup/removal chỉ là candidate; không xóa source/module/package/collection khi chưa được duyệt. |

## Week 3 — Bảo mật, ổn định và P0 Phase 1

| Trường | Nội dung |
|---|---|
| Objectives | Permission model/backend enforcement, Role/API configuration baseline, bounded acceptance cho Task/Finance và readiness gate. |
| Planned Tasks | Owner decisions OD-01–OD-28, permission catalog/role mapping, test/evidence review, configuration/readiness. |
| Implemented Tasks | Permission Catalog v1, API resource mapping, default-deny path, Role UI/API work được mô tả trong report; Task embedded history/schema and bounded API test; Finance Payment read-only policy pipeline; reports/configuration checklist. **Implementation status chỉ theo report và source scan, không audit git diff.** |
| Test Results | **Reported:** `npm test` 24 passed, 2 skipped, 0 failed; gated Task persistence/API 1/1 PASS; Vite build PASS; ESLint changed files PASS; `Product.js:516` baseline lint error. Finance read/deny/scope/field/audit được test với synthetic in-memory grant. Không rerun trong lần handover này. |
| Completed Items | OD-01–OD-28: policy approved 28/28. Task history/schema mismatch bounded path đã được báo cáo sửa và test. Catalog v1 fail-closed implementation có source. |
| In-progress Items | Acceptance review P0 Phase 1; đối chiếu role grants và mappings; issue resolution. |
| Pending Items | Persisted Task/Accounting grant allow-path; Finance approval/self-approval; Task transition matrix/comments; 65 unmapped prefixes/full API matrix; audit-wide coverage; tenant isolation; backup/restore. |
| Blockers | Báo cáo readiness ghi Mongo standalone, chưa xác minh backup/restore/source rollback, role accounts/fixtures/test authorization; test transaction-dependent workflows bị block. |
| Acceptance Status | **ACCEPTANCE READY FOR OWNER REVIEW** theo report. Không khẳng định Owner đã nghiệm thu cuối. Tách trạng thái này khỏi readiness review bị block; hai report nói về gate/phạm vi khác nhau. |
| Handover Notes | Không mở Phase 2/Week 4 implementation tự động. Approval policy không đồng nghĩa authorization/configuration/test. Không provision Role/User grants. |

### Week 3 test evidence — phạm vi chính xác

| Evidence | Trạng thái report | Giới hạn |
|---|---|---|
| Unit/API test suite | 24 PASS, 2 SKIP, 0 fail | Reported historical result, không chạy lại ở lần này. |
| Task persistence API | 1/1 PASS trên local TEST DB | Dùng User hiện có + synthetic in-memory grant; kiểm create/update/assignment/status/history/scope/payload/redaction. Không chứng minh persisted Role allow-path hay multi-user department scope. |
| Finance Payment | Synthetic request-pipeline allow/deny + company scope + field allowlist + audit PASS | Không có persisted Accounting grant/TEST DB allow-path. Payment writes, Finance approval/self-approval và `/api/finance` chưa được chứng minh. |
| Build | PASS theo report | Không build lại để tránh ghi `dist/`; status không thay đổi source. |
| ESLint | Changed files PASS theo report | `src/models/Product.js:516` baseline finding còn lại. Không chạy `npm run lint`, vì script có `--fix`. |
| Prefix coverage | 85 router mounts = 19 mapped + 65 unmapped + 1 exempt (`/api/auth`) | Ba auth rate-limit mounts không thuộc tổng. `/api/auth/users` có mapping nested riêng. Static inventory; không claim đã probe runtime từng mount. |

Evidence: [`reports/P0_PHASE_1_PERMISSION_IMPLEMENTATION_REPORT.md`](../../reports/P0_PHASE_1_PERMISSION_IMPLEMENTATION_REPORT.md), [`reports/P0_PHASE_1_SECURITY_ACCEPTANCE_REPORT.md`](../../reports/P0_PHASE_1_SECURITY_ACCEPTANCE_REPORT.md), [`reports/WEEK_3_P0_READINESS_REPORT.md`](../../reports/WEEK_3_P0_READINESS_REPORT.md).

## Week 4 — In Progress

| # | Planned Stage | Objectives / expected output | Current status | Acceptance evidence |
|---:|---|---|---|---|
| 1 | Audit Configuration hiện tại | Inventory cấu hình hiện hữu, đối chiếu missing values và nguồn truth. | **Complete — read-only source audit** | [`WEEK_4_STAGE_1_CONFIGURATION_AUDIT.md`](WEEK_4_STAGE_1_CONFIGURATION_AUDIT.md); security unit test 16/16 PASS. |
| 2 | Organization Structure | Stage 2A: technical design and local-source verification; Stage 2B: execution breakdown prepared; implementation only after separate authorization. | **STAGE 2A: OWNER ACCEPTED; STAGE 2B: EXECUTION BREAKDOWN READY – IMPLEMENTATION NOT STARTED – NOT AUTHORIZED** | [`WEEK_4_STAGE_2A_ORGANIZATION_DESIGN.md`](WEEK_4_STAGE_2A_ORGANIZATION_DESIGN.md); [`WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md`](WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md). |
| 3 | Employee Management | Đối chiếu Employee/User lifecycle, scope và field exposure. | Planned; chưa có kết quả | Chưa có. |
| 4 | Role & Permission Configuration | Rà soát UI/API/catalog, grant lifecycle và allow/deny configuration. | Planned; chưa có kết quả | Chưa có. |
| 5 | Approval Configuration | Chuẩn hóa approver, threshold, delegation, maker-checker values. | Planned; chưa có kết quả | Chưa có. |
| 6 | System & Operational Settings | Review system settings, integrations, audit/retention/export settings. | Planned; chưa có kết quả | Chưa có. |
| 7 | Integration Testing & Handover | Chạy integration tests có authorization/fixtures/recovery; cập nhật docs. | Planned; test readiness currently blocked | Chưa có. |

Stage 2B and Stages 3–7 remain **planned work**, not implemented functionality. The Owner accepted Stage 2A; its design and static local-source audit did not change source/config/database. Stage 2B has an execution breakdown, but implementation is not authorized. The source workspace reports `LOCAL SOURCE – COMMIT IDENTITY UNVERIFIED`; no database was accessed and no tests were run for the current Task 0. Before any DB writes/integration tests, confirm separate authorization, backup/restore/recovery, isolated DB/topology, test accounts, fixture cleanup and test window per [`reports/WEEK_3_CONFIGURATION_CHECKLIST.md`](../../reports/WEEK_3_CONFIGURATION_CHECKLIST.md).

## Immediate Next Step

1. Owner reviews [`WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md`](WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md) and separately authorizes a named implementation batch before any Stage 2B code or data work.
2. Preserve the eight Owner-confirmed Stage 2A decision groups; do not ask to reconfirm them. Resolve only the remaining technical follow-ups and genuinely open Owner decisions recorded in the design and breakdown.
3. Continue P0 Phase 1 acceptance review separately; Week 4 design does not replace Owner acceptance.
4. Open implementation or integration tests only after their authorization and recovery/test prerequisites are confirmed.
