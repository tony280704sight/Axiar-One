# Axiar One — Week 4 Stage 2B: Execution Breakdown

**Ngày lập:** 2026-12-02  
**Stage 2A:** OWNER ACCEPTED (the Owner has explicitly confirmed acceptance for this task).  
**Stage 2B:** EXECUTION BREAKDOWN READY – IMPLEMENTATION NOT STARTED – NOT AUTHORIZED.  
**Authority:** The eight Owner-confirmed groups in [`ARCHITECTURE_DECISIONS.md`](ARCHITECTURE_DECISIONS.md) AX-DEC-17 remain unchanged and authoritative.  
**Scope:** Read-only audit of local source and project documents; implementation planning only. No source/config/database changes, tests, database access, migrations, seeds, API calls, commits or pushes were performed.

## 1. Executive Summary

Stage 2A is recorded as **OWNER ACCEPTED** solely because the Owner explicitly stated that status in the current request. The eight decision groups remain unchanged. This does not mean the designed Organization, Membership, authorization, isolation or history features exist in source.

This report turns the approved Stage 2B work into 13 bounded, dependency-aware implementation batches. The plan prioritizes the Organization/Membership foundation, server-derived Organization Context, default-deny authorization and shared isolation controls before opening Organization-dependent business APIs. It retains all 10 previously approved work groups:

1. Organization and OrganizationMembership.
2. Organization Context and isolation middleware.
3. Controlled bootstrap and separate Enterprise Admin provisioning.
4. Organization lifecycle.
5. Department structure.
6. Position management and history.
7. Employee reporting structure and history.
8. Authorization integration.
9. Audit Log and safeguards.
10. Migration, recovery and regression testing.

The local source has no verifiable commit identity: **LOCAL SOURCE – COMMIT IDENTITY UNVERIFIED**. Static inspection confirms relevant existing auth/RBAC, Department and Employee components, but no Organization/Membership/Position model, Organization Context or Organization-scoped data layer. The existing model inventory was freshly rechecked: 123 Mongoose model registrations in 99 files, with 122 distinct names (the name `Event` is registered twice). This is a static declaration inventory, not proof of deployed collections or runtime behavior.

The largest pre-implementation blocker is rollout policy: existing API routes currently have mixed authorization coverage, and some routes that do have grants are not Organization-scoped. Enforcing a required Organization Context without first deciding how to stage and protect all affected routes could either expose cross-organization data or block existing business operations. Do not solve this by allowing unscoped legacy access or by granting roles implicitly.

`WEEK_4_STAGE_2B_IMPLEMENTATION_PLAN.md` was not found in the local workspace. This execution breakdown is the requested planning deliverable; its absence is not evidence that the source is incorrect.

## 2. Current Source Baseline

### 2.1 Workspace and evidence boundaries

| Item | Current observation |
|---|---|
| Workspace / Git root | `C:\Users\Admin\Downloads\Axiar-One-main\Axiar-One-main` |
| Git branch | `master` |
| HEAD | No commit exists; `git rev-parse --verify HEAD` cannot resolve a revision. |
| Working tree | `No commits yet on master`; project paths are untracked. |
| Source identity | **LOCAL SOURCE – COMMIT IDENTITY UNVERIFIED**. This does not establish that the source is incorrect. |
| Database / secrets | No database was accessed. No `.env`, token, password or credential was read. |
| Tests / builds | None run for this task. This report contains no new PASS claim. |
| Stage 2B plan document | `WEEK_4_STAGE_2B_IMPLEMENTATION_PLAN.md` is absent from the workspace. |

### 2.2 Architecture and current implementation evidence

| Area | Local source evidence | Current baseline and limitation |
|---|---|---|
| Backend request pipeline | [`server/index.js`](../../server/index.js), [`server/middleware/auth.middleware.js`](../../server/middleware/auth.middleware.js), [`server/middleware/rbac.middleware.js`](../../server/middleware/rbac.middleware.js) | Express mounts global API authorization before route groups. `protect` verifies the JWT, reloads the User and rejects inactive users. No Organization or Membership context is resolved. |
| Permission catalog | [`server/security/permissionCatalog.js`](../../server/security/permissionCatalog.js) | Resource/action/scope/field catalog and explicit grant resolution exist. Current scopes include `own`, `assigned`, `department`, and `company`; `company` is not an Organization boundary. There is no Organization scope. Unknown/unmapped resources fail closed. |
| Route mapping risk | [`server/index.js`](../../server/index.js), [`server/security/permissionCatalog.js`](../../server/security/permissionCatalog.js) | The existing Department route path has no matching resource mapping at the global gate; its route-level middleware cannot bypass that gate. Do not enable a route by weakening the global default-deny behavior. Existing Employee/other mapped routes still require Organization scoping before Organization data access is safe. |
| User and Role | [`src/models/User.js`](../../src/models/User.js), [`server/models/Role.js`](../../server/models/Role.js) | User stores a single legacy role value. Role grants/catalog version exist. No Organization or Membership relation was found. Do not automatically map `User.role`, infer Enterprise Admin from a role label, or change grants in Stage 2B without the Stage 4 contract. |
| Department | [`server/models/Department.js`](../../server/models/Department.js), [`server/routes/department.routes.js`](../../server/routes/department.routes.js), [`server/controllers/department.controller.js`](../../server/controllers/department.controller.js) | Department has a collection-wide unique `code`, parent and Employee-manager references, `isActive`, and existing list/detail/create/update/delete/stats handlers. No Organization field, same-Organization reference checks, parent-cycle validation or Organization query predicates were found. Delete currently checks direct employees/children before hard deletion. The code generator queries the last global code. |
| Employee | [`server/models/Employee.js`](../../server/models/Employee.js), [`server/routes/employee.routes.js`](../../server/routes/employee.routes.js) | Employee has globally unique `email` and `employeeId`, Department and Employee-manager references, optional User reference, a free-text `position`, and employment status. No Organization field, Position reference, reporting history or Organization predicate was found. |
| HR UI | [`src/pages/hr/OrgChart.jsx`](../../src/pages/hr/OrgChart.jsx), [`src/pages/hr/Employees/EmployeeForm.jsx`](../../src/pages/hr/Employees/EmployeeForm.jsx), [`src/services/employee.service.js`](../../src/services/employee.service.js) | Existing Department tree/CRUD and Employee form can be reused. OrgChart is Department-oriented, not an Employee reporting-chain view; EmployeeForm submits Position as text. No Organization provisioning or Position-management UI was found in the inspected paths. |
| Audit / operational models | [`server/models/ActivityLog.js`](../../server/models/ActivityLog.js), [`src/models/SecurityLog.js`](../../src/models/SecurityLog.js), [`server/models/ScheduledJob.js`](../../server/models/ScheduledJob.js), [`server/models/IntegrationConfig.js`](../../server/models/IntegrationConfig.js) | Existing log/configuration components are reusable but lack a verified Organization-aware audit/ownership contract. Scheduled jobs and integrations must not be assumed safely organization-scoped. |
| Model inventory | [`reports/MODEL_INVENTORY.md`](../../reports/MODEL_INVENTORY.md), `src/models/`, `server/models/` | Read-only regex recheck of `mongoose.model(name, schema)` declarations found **123 registrations, 99 files, 122 distinct names, and duplicate `Event` registrations**. This is not a complete query/ownership inventory and does not verify database collections or deployed indexes. |
| Test infrastructure | [`package.json`](../../package.json), [`tests/setup.js`](../../tests/setup.js), [`tests/unit/security.test.js`](../../tests/unit/security.test.js), [`tests/integration/permissionAcceptance.test.js`](../../tests/integration/permissionAcceptance.test.js), [`tests/integration/phase1TaskPersistence.test.js`](../../tests/integration/phase1TaskPersistence.test.js) | NPM scripts use Node’s built-in test runner. Unit security tests cover selected default-deny, scope and field filtering. DB integration tests are opt-in and can connect to local `axiarone` MongoDB and mutate/clean fixtures. `tests/setup.js` only sets `NODE_ENV=test`; no test was run here. `tests/e2e/` had no test files in the prior read-only inventory. |
| Migration hazards | [`scripts/migrate.js`](../../scripts/migrate.js), [`scripts/run-permission-catalog-migration.mjs`](../../scripts/run-permission-catalog-migration.mjs), [`package.json`](../../package.json) | Generic migrate command has a local `axiarone` fallback; `quick-start` invokes migration. The permission migration mutates Role records. None was executed. Do not use these commands for a live or unapproved database. |

The implementation baseline is static only. It does not establish database topology, live indexes/data, route runtime behavior, active grants, external scheduler state, backup/restore capability or successful business workflows.

## 3. Architecture Dependencies

The required request path for any Organization-owned business resource is:

```text
authenticate persisted User
  → resolve exactly one valid active OrganizationMembership and active Organization
  → construct server-derived Organization Context
  → resolve explicit Resource / Action / Scope / Field grant (default deny)
  → apply Organization predicate AND the actor's data scope to every read/write
  → validate every referenced record belongs to the same Organization
  → filter fields and emit authorized audit events
```

Dependency rules:

1. Organization/Membership schema and uniqueness behavior precede context resolution.
2. Context resolution precedes Organization-aware authorization and all tenant-owned queries.
3. A central scope helper is not sufficient until every in-scope route, controller, aggregation, populate, bulk write, background job and integration is integrated or explicitly kept unavailable.
4. Audit event schema/writer and audit authorization must precede bootstrap, lifecycle and structure mutations.
5. Bootstrap must not issue an implicit role grant. Enterprise Admin assignment remains dependent on the separately approved Stage 4 role contract.
6. Department, Position and reporting structures depend on the same Organization identity and validated references; Department hierarchy and Employee reporting hierarchy are distinct graphs.
7. Frontend controls are presentation only. The client must not choose an Organization or make a denied API call succeed by altering grants.
8. Migration/cutover follows schema/query changes and a complete model/API ownership inventory; backup restoration and isolated rehearsal are gates, not post-release cleanup.
9. Background jobs and integrations require the same Organization ownership and authorization model as HTTP requests. A system process must not become an implicit global-data bypass.

## 4. Implementation Batch Breakdown

**File notation:** existing paths link to the current source; `[new]` means a proposed file not present in the inspected workspace. File lists are expected change surfaces, not a claim that the proposed files already exist. Exact paths may be adjusted only after implementation authorization and source review.

### Batch 1 — Organization and Membership schema foundation

- **Objective:** Add the minimal Organization identity and Membership persistence contract without enabling business data access.
- **Scope:** Organization lifecycle/status and membership records, validation, references and indexes; preserve existing User identity and `User.role`.
- **Expected source files:** `[new] server/models/Organization.js`; `[new] server/models/OrganizationMembership.js`; likely tests under `[new] tests/unit/organization-models.test.js`; inspect [`src/models/User.js`](../../src/models/User.js), [`server/models/Role.js`](../../server/models/Role.js) without changing their role semantics.
- **Model/Schema:** Organization code/name/status/timestamps; Membership references Organization and User with state/revocation metadata defined by the approved contract. Preserve the approved one-active-membership-per-User/no-switching MVP behavior and future extensibility. Exact membership status representation and index strategy require reconciliation with the Stage 2A schema proposal and selected topology before coding.
- **API/Backend:** No public Organization CRUD API in this batch. Model validation/helpers only.
- **Frontend:** None.
- **Authorization:** No grant or route is added. Membership alone does not authorize business-data access. Unknown or invalid membership must eventually fail closed.
- **Data migration/compatibility:** No User-role mapping, implicit first membership, account creation or DB backfill. Do not add a unique index until legacy data and the future extensibility constraint are reconciled.
- **Tests:** valid/invalid status and references; duplicate identity; one-active-membership rule; Organization status contract; no role mutation or privilege creation.
- **Acceptance criteria:** schemas enforce the approved contract; indexes are explicit and migration-safe; no route becomes accessible; tests prove no implicit grant.
- **Dependencies:** Owner acceptance of Stage 2A and separate authorization for Batch 1; physical topology/index strategy may block index finalization.
- **Risks/rollback:** Unique-index collision or mistaken status semantics. Roll back code before any authorized data migration; no destructive index/data operation without a separately approved recovery plan.

### Batch 2 — Server-derived Organization Context

- **Objective:** Derive and attach a trusted Organization Context from persisted identity and active Membership.
- **Scope:** Context resolver, validation, request lifecycle and fail-closed responses; reject client-selected organization identity.
- **Expected source files:** `[new] server/middleware/organizationContext.middleware.js`; integrate only after review into [`server/index.js`](../../server/index.js) and [`server/middleware/auth.middleware.js`](../../server/middleware/auth.middleware.js); unit tests under `[new] tests/unit/organization-context.test.js`.
- **Model/Schema:** Batch 1 Organization and Membership; persisted User reload remains the identity source.
- **API/Backend:** Define internal `req.organizationContext` (actor, organization identity/status, membership identity/status) and ensure it is not mutable from body/query/header. Decide exactly which public/auth/platform routes are exempt from Organization Context.
- **Frontend:** None; no Organization ID header, selector or body field.
- **Authorization:** Missing, ambiguous, inactive/revoked Membership or non-active Organization denies access to organization-owned APIs. System Admin role does not create context.
- **Data migration/compatibility:** No migration. Existing routes may become unavailable if this middleware is globally mandatory before they are scoped; do not activate that behavior until the rollout decision in Section 11 is resolved.
- **Tests:** no membership; duplicate/ambiguous membership; inactive membership; suspended/archived Organization; missing User; spoofed ID in path/query/body/header; auth/public route classification.
- **Acceptance criteria:** Organization Context is server-derived, immutable by client input, request-scoped and absent/denied on invalid identity; no data query relies on client-supplied organizationId.
- **Dependencies:** Batch 1; Owner decision on global versus staged enforcement and unaffected auth/system routes.
- **Risks/rollback:** Global rollout could block existing business APIs. Feature-gate only if it cannot create an unscoped bypass; rollback must restore availability without restoring insecure access.

### Batch 3 — Resource/action mapping and Organization-aware authorization

- **Objective:** Extend the existing central permission catalog and gate without weakening default deny.
- **Scope:** Organization resources/actions/scopes/fields, explicit route mapping, role-grant contract integration points and denied-route behavior.
- **Expected source files:** [`server/security/permissionCatalog.js`](../../server/security/permissionCatalog.js), [`server/middleware/rbac.middleware.js`](../../server/middleware/rbac.middleware.js), [`server/index.js`](../../server/index.js), relevant [`server/routes/`](../../server/routes/) files, [`tests/unit/security.test.js`](../../tests/unit/security.test.js), and existing API acceptance tests.
- **Model/Schema:** [`server/models/Role.js`](../../server/models/Role.js) remains the current Role store; any Role schema changes wait for the Stage 4 contract.
- **API/Backend:** Map Organization, Department, Position and Employee API actions to Resource/Action. Decide how path parameters and nested routes map. The current `/departments` global mapping gap must be addressed explicitly, not bypassed.
- **Frontend:** No authorization decisions moved to the UI.
- **Authorization:** Explicit grants only; `system.admin`, `admin`, `ceo` or membership labels grant no Organization access by themselves. Define audit-read separately and keep blocked/unknown actions denied.
- **Data migration/compatibility:** Do not auto-map legacy `User.role` or convert legacy Role booleans to new Organization grants. Persisted grant creation belongs to Stage 4/explicit authorization.
- **Tests:** unknown route/resource/action denial; missing grant denial; action mismatch; wrong scope; System Admin without explicit business grant denied; field allowlist enforced.
- **Acceptance criteria:** Every newly enabled route has a reviewed catalog mapping; all unmapped paths remain denied; no implicit grant exists; tests cover both allow and deny paths.
- **Dependencies:** Batch 2 context contract; Owner decision about which existing endpoints are staged or remain unavailable.
- **Risks/rollback:** Incorrect mapping can expose records or strand clients. Roll back the mapping/route exposure, never replace it with allow-by-default.

### Batch 4 — Shared Organization data-isolation layer and route inventory

- **Objective:** Establish reusable scoped-query and reference-validation patterns and use an explicit coverage registry before any business route is enabled.
- **Scope:** Organization ownership classification, scope helpers, query/aggregation/populate/bulk-write patterns and route/model coverage checklist. No claim that every model will be migrated in this batch.
- **Expected source files:** `[new] server/security/organizationScope.js` or repository-standard helper; inspected controllers/routes under [`server/controllers/`](../../server/controllers/) and [`server/routes/`](../../server/routes/); tests under `[new] tests/unit/organization-scope.test.js`. The ownership/coverage matrix is part of this breakdown until a separate artifact is explicitly requested.
- **Model/Schema:** Use the verified 123-registration inventory as a starting point, then classify each model as Organization-owned, global/system, user-owned, or unresolved. Do not infer ownership solely from a `User` ref or collection name.
- **API/Backend:** Shared filter builders must require context for Organization-owned data. Validate referenced Employee/Department/Position/etc. records with both identifier and organizationId. Apply scope inside `$match`, `$lookup`, populate, aggregate and write filters.
- **Frontend:** None.
- **Authorization:** Organization boundary is mandatory and intersects with the explicit actor scope; neither can widen the other. Missing context is not converted into `{}` or an empty filter.
- **Data migration/compatibility:** No backfill. Every legacy route must be marked integrated, blocked, or out of scope before release. Background workers/integrations are included in the coverage registry.
- **Tests:** scoped filter composition; foreign reference rejection; aggregation and populate isolation; bulk update/delete isolation; no context fails closed; direct/unmapped route remains denied.
- **Acceptance criteria:** Reviewed coverage inventory maps every in-scope endpoint/model/query path; helper fails closed; cross-Organization tests prove no read or write leakage; no in-scope endpoint is exposed before its own integration.
- **Dependencies:** Batches 1–3; Owner decision on rollout of existing API routes and in-scope data domains.
- **Risks/rollback:** Partial integration produces a false sense of isolation. Keep unverified routes inaccessible and revert only the affected integration, not the boundary.

### Batch 5 — Organization-aware Audit Log and safeguards

- **Objective:** Record authorized Organization mutations with actor, Organization, action, target and redacted change provenance; separately authorize audit reads.
- **Scope:** Reuse existing log components, establish event schema/writer, failure behavior, retention/redaction hooks and constrained break-glass audit contract.
- **Expected source files:** [`server/models/ActivityLog.js`](../../server/models/ActivityLog.js), [`src/models/SecurityLog.js`](../../src/models/SecurityLog.js), current audit helpers/call sites found during implementation, [`server/security/permissionCatalog.js`](../../server/security/permissionCatalog.js), [`server/middleware/rbac.middleware.js`](../../server/middleware/rbac.middleware.js); tests under `[new] tests/unit/organization-audit.test.js`.
- **Model/Schema:** Organization reference for Organization business events; keep system/security events distinguishable. Do not log secrets, raw credentials or unrestricted PII.
- **API/Backend:** Audit mutation events for bootstrap, status transitions, Membership changes, Department/Position/reporting changes and break-glass actions. Audit-read API remains denied until a distinct explicit permission contract exists.
- **Frontend:** No log UI required to enable writes; any later viewer is separately authorized.
- **Authorization:** Actor and Organization are server-derived. Audit read is separate from audit write. Break-glass requires approved activation, duration, reason, actor, scope and audit; Organization boundary cannot be bypassed.
- **Data migration/compatibility:** No historical log rewrite. Retention and historical Organization association are unresolved; do not fabricate ownership.
- **Tests:** correct actor/Organization attribution; secrets/fields redacted; unauthorized audit read denied; audit failure does not produce a success-shaped response; break-glass expiry and scope denied.
- **Acceptance criteria:** Required mutation classes emit complete, redacted events; access to logs is independently denied unless explicitly granted; failure handling is documented and tested.
- **Dependencies:** Batches 1–3; Owner confirmation of unresolved retention/read/break-glass operational values where needed.
- **Risks/rollback:** Missing audit can leave unauditable changes; logging sensitive values can create a second data leak. Mutations that require audit must fail safely if audit persistence is required by the approved contract.

### Batch 6 — Controlled Organization bootstrap and first-admin dependency

- **Objective:** Create the MVP Organization and link the designated existing User through a controlled, auditable, recoverable operation.
- **Scope:** Restricted bootstrap entry point, authority/target validation, idempotency, partial-failure detection and operator runbook. No public registration flow.
- **Expected source files:** `[new] server/scripts/bootstrapOrganization.js` or another Owner-approved deployment-only entry point; Organization/Membership models; audit writer from Batch 5; tests under `[new] tests/unit/organization-bootstrap.test.js` and isolated integration tests.
- **Model/Schema:** Batch 1 models; no new role semantics.
- **API/Backend:** No unauthenticated first-user endpoint. Bootstrap operator identity and target environment must be verified out-of-band under the Owner-approved operational procedure.
- **Frontend:** None.
- **Authorization:** Bootstrap is a restricted operator action, not an end-user grant. First Enterprise Admin assignment remains a separate Stage 4 role/grant operation and must not be inferred from `User.role`.
- **Data migration/compatibility:** Never create an account or membership implicitly from ordinary login/public registration. Re-run must detect already-created state and either safely no-op or report a clear conflict.
- **Tests:** wrong environment/target; duplicate Organization; wrong User; partial create/link/audit failure; retry/idempotency; no grant created; audit attribution.
- **Acceptance criteria:** Bootstrap cannot run against an unintended target; operation is idempotent or conflict-safe; Organization and designated membership are verified; no Enterprise Admin grant is created by this batch.
- **Dependencies:** Batches 1, 2 and 5; Owner must resolve bootstrap operator identity/verification and recovery procedures. Stage 4 is required before separate Enterprise Admin grant provisioning.
- **Risks/rollback:** Partial creation can strand the first User or duplicate Organization. Rollback/recovery must be explicit and audited; never delete business data as an automatic compensating action.

### Batch 7 — Organization lifecycle

- **Objective:** Enforce Active/Suspended/Archived behavior and preserve data through audited transitions.
- **Scope:** Lifecycle service and authorized transition operations; block ordinary business access for non-Active Organization; coordinate jobs, notifications and integrations.
- **Expected source files:** Organization model/service/API from prior batches; likely `[new] server/services/organizationLifecycle.service.js`; [`server/models/ScheduledJob.js`](../../server/models/ScheduledJob.js), [`server/models/IntegrationConfig.js`](../../server/models/IntegrationConfig.js), scheduler/notification callers identified in implementation audit.
- **Model/Schema:** Approved Organization lifecycle states; no cascade-delete. Transition metadata must include actor/time/reason where approved.
- **API/Backend:** Expose only reviewed lifecycle actions, not generic status patching. Pause/skip Organization-owned jobs and outbound integrations while suspended/archived; define recovery behavior.
- **Frontend:** Organization settings/actions only after secured API and permission contract exist.
- **Authorization:** Explicit lifecycle action grant, separate from ordinary profile update; System Admin status alone does not grant business data or lifecycle access.
- **Data migration/compatibility:** Existing business records and audit history are retained. Historical Organization state cannot be invented.
- **Tests:** active allow; suspended/archived denial; ordinary actor cannot reactivate/archive; jobs/integrations do not execute for non-active Organization; recovery audited; no cascade deletion.
- **Acceptance criteria:** Normal business API and scheduled execution both enforce lifecycle state; recovery is explicitly authorized and audited; data remains intact.
- **Dependencies:** Batches 1–5; Owner decision for recovery authority, archived recovery and any job/integration grace/stop semantics.
- **Risks/rollback:** Partial lifecycle enforcement may leave scheduled side effects running. Pause/rollback must not silently reactivate Organization or resume external workflows.

### Batch 8 — Department structure and isolation

- **Objective:** Evolve the existing Department feature with Organization ownership, safe hierarchy, normalized per-Organization codes and non-cascading deactivation.
- **Scope:** Department CRUD/list/detail/stats/tree, reference checks, code generation, permission mapping and current Department UI compatibility.
- **Expected source files:** [`server/models/Department.js`](../../server/models/Department.js), [`server/controllers/department.controller.js`](../../server/controllers/department.controller.js), [`server/routes/department.routes.js`](../../server/routes/department.routes.js), [`src/pages/hr/Departments/DepartmentList.jsx`](../../src/pages/hr/Departments/DepartmentList.jsx), [`src/pages/hr/Departments/DepartmentDetail.jsx`](../../src/pages/hr/Departments/DepartmentDetail.jsx), [`src/pages/hr/OrgChart.jsx`](../../src/pages/hr/OrgChart.jsx), relevant services and tests.
- **Model/Schema:** Add Organization ownership; compound unique Organization+code; retain duplicate names; validate same-Organization parent and active primary manager; prevent self/descendant cycles. Preserve existing fields unless a compatibility change is separately approved.
- **API/Backend:** Apply Organization and actor scope to CRUD, stats, employee counts, populated manager/parent and all tree aggregation paths. Replace unsafe global “last code + 1” generation with a concurrency-safe approved strategy.
- **Frontend:** Reuse Department screens/tree. Do not send Organization ID as authority; show server-authorized options only.
- **Authorization:** Catalog mapping and Department/Employee data scopes must both pass. Current route is blocked by global mapping; implementation must add explicit mapping without bypassing the gate.
- **Data migration/compatibility:** Resolve duplicate existing codes before compound index; keep names non-unique. No automatic Department reassignment or cascade when deactivated. Preserve API response shape needed by current clients.
- **Tests:** foreign Department ID; foreign parent/manager; self-parent and descendant cycle; duplicate code in same Organization vs allowed same code in another; duplicate names allowed; stats isolation; deactivation preserves children/employees; API deny without grant/context.
- **Acceptance criteria:** Every Department query and reference is Organization-scoped; code uniqueness and acyclic hierarchy hold; old records remain available to authorized users; UI uses scoped APIs only.
- **Dependencies:** Batches 1–5; lifecycle policy; Owner resolution of normalization and legacy code collision treatment.
- **Risks/rollback:** Current unique index and code generator are global; index transition may fail on collisions. Keep endpoint unavailable until migration and security tests pass; no hard-delete rollback.

### Batch 9 — Position Management and history

- **Objective:** Add Position master and preserve current free-text `Employee.position` through a compatible transition to one primary appointment/history.
- **Scope:** Position CRUD/status, Organization code uniqueness, appointment history/effective dates and Employee form compatibility.
- **Expected source files:** `[new] server/models/Position.js`; `[new] server/models/PositionAssignmentHistory.js`; `[new] server/routes/position.routes.js`; `[new] server/controllers/position.controller.js`; [`server/models/Employee.js`](../../server/models/Employee.js); [`src/pages/hr/Employees/EmployeeForm.jsx`](../../src/pages/hr/Employees/EmployeeForm.jsx); [`src/services/employee.service.js`](../../src/services/employee.service.js); tests.
- **Model/Schema:** Organization-owned Position with unique normalized code per Organization and display name. One primary current appointment; effective-dated history preserves prior assignments. Exact history fields and backdating policy follow approved Stage 2A design and unresolved details.
- **API/Backend:** Validate Position and Employee share Organization; reject inactive Position assignment if contract requires; retain legacy free-text reads and an explicit compatibility fallback.
- **Frontend:** Replace new-entry free text with a scoped Position choice only once API access is approved; continue rendering unmatched legacy text rather than silently dropping it.
- **Authorization:** Separate Position read/manage/assign actions; field filters apply to history and Employee responses.
- **Data migration/compatibility:** Do not auto-create Position records from arbitrary strings or overwrite old values. Reconcile ambiguous legacy values before backfill; preserve the text field until a separately accepted deprecation.
- **Tests:** cross-Organization assignment; inactive Position; code collision; effective-date order/overlap; legacy unresolved text preserved; unauthorized history read/write.
- **Acceptance criteria:** One primary appointment is enforced; history is retained; legacy records remain readable; code/index migration is collision-safe.
- **Dependencies:** Batches 1–5 and Department’s Organization context pattern; Owner decision on normalization, effective-date/backdating and legacy matching.
- **Risks/rollback:** Ambiguous legacy text can map employees incorrectly. Keep legacy field and rollback reads to text without deleting history.

### Batch 10 — Employee reporting structure and history

- **Objective:** Preserve current direct manager compatibility while adding validated, effective-dated primary reporting history.
- **Scope:** Same-Organization active manager validation, temporal integrity, cycle prevention, backdated changes and a separately scoped reporting view.
- **Expected source files:** [`server/models/Employee.js`](../../server/models/Employee.js), `[new] server/models/EmployeeReportingHistory.js`, relevant Employee routes/controllers/services, [`src/pages/hr/OrgChart.jsx`](../../src/pages/hr/OrgChart.jsx) or a new reporting view; tests.
- **Model/Schema:** One primary direct manager; manager is an active Employee in the same Organization; cross-department reporting remains allowed. Record effective start/end and actor/change provenance. Department parent tree remains a separate hierarchy.
- **API/Backend:** Every manager read/write uses Organization predicates; reject self-management, direct and indirect cycles, invalid dates and unauthorized backdating. Preserve current `Employee.manager` compatibility during transition.
- **Frontend:** Do not relabel the Department OrgChart as reporting hierarchy; add a distinct reporting presentation or clearly separate views.
- **Authorization:** Reporting changes require explicit assign/update permission and relevant field-level access; management role names do not grant it.
- **Data migration/compatibility:** Do not infer effective start date from Employee creation/hire date without an approved rule. Capture current manager values only when provenance/date rules are clear; report unresolved rows.
- **Tests:** self-manager; direct/indirect cycles; cross-Organization manager; inactive manager; valid cross-department manager; overlapping intervals; unauthorized backdating; legacy manager preserved.
- **Acceptance criteria:** No self/cyclic reporting graph; temporal rules hold; current reads remain compatible; every change is auditable.
- **Dependencies:** Batches 1–5 and Organization-isolated Employee APIs; Owner resolution of effective dates/backdating.
- **Risks/rollback:** Bad dates or legacy backfill can falsify organizational history. Retain prior values and defer ambiguous records rather than inventing history.

### Batch 11 — Frontend integration

- **Objective:** Connect Organization, Department, Position, lifecycle and reporting user experiences to secured backend contracts.
- **Scope:** Only screens/actions required by approved Stage 2B scope; no independent front-end permission system or tenant switcher.
- **Expected source files:** Existing Department and Employee screens/services listed in Batches 8–10; new Organization/Position pages only if approved; [`src/services/api.js`](../../src/services/api.js); component tests if a test framework exists.
- **Model/Schema:** None directly; UI follows API DTOs and legacy compatibility rules.
- **API/Backend:** Do not add `organizationId` as client authority; handle explicit deny/inactive Organization and field-redacted responses. Avoid hidden automatic retries for writes.
- **Frontend:** Reuse Department screens; add Position picker/history and reporting presentation; bootstrap remains operator-only and is not exposed as a regular UI workflow unless separately authorized.
- **Authorization:** Hide/disable controls for usability only; the API remains authoritative. Never grant permissions to remove UI errors.
- **Data migration/compatibility:** Retain existing Position text and Department/Employee response expectations until client/server rollout is coordinated.
- **Tests:** rendered controls for explicit grants; denied action error state; no client-supplied Organization selection; legacy Position display; no stale data after membership revocation.
- **Acceptance criteria:** UI calls only approved endpoints; no hidden scope bypass; negative API responses remain visible; existing screens do not silently present empty success on denial.
- **Dependencies:** Batches 3–10 API contracts and authorization tests; no UI work before those contracts stabilize.
- **Risks/rollback:** Frontend/backend mismatch may hide data or mislead users. Roll back UI exposure independently while keeping backend default deny.

### Batch 12 — Migration preflight, backup and recovery tooling

- **Objective:** Build and rehearse a controlled migration process without touching production or unauthorized databases.
- **Scope:** Full ownership/route inventory, dry-run reporting, collision/orphan detection, backup/restore evidence, migration sequencing and rollback runbook.
- **Expected source files:** [`scripts/migrate.js`](../../scripts/migrate.js), [`server/migrations/`](../../server/migrations/), approved new versioned migration scripts, migration tests/fixtures, project-management evidence documents.
- **Model/Schema:** All in-scope Organization-owned models—not only the HR core. Shared/global/user-owned classification and unresolved ownership must be explicit.
- **API/Backend:** No API calls or external workflows. Migration reads/writes only in an explicitly isolated, authorized test environment during a later authorized task.
- **Frontend:** None.
- **Authorization:** Operational access and migration execution require separate authorization; a System Admin grant or local developer credential is not sufficient.
- **Data migration/compatibility:** Expand/validate/backfill/verify/contract plan. Detect duplicate global Employee email/ID and Department code before compound indexes. Do not map `User.role`, invent Organization ownership, delete data or infer ambiguous Position/reporting history.
- **Tests:** dry-run counts; unresolved refs; collision/orphan fixtures; idempotency; rollback rehearsal; restore verification; schema/index validation on isolated disposable DB.
- **Acceptance criteria:** Backup is restorable and verified; dry run is deterministic; migration is idempotent or safely resumable; rollback and stop conditions are proven; no unclassified in-scope collection remains.
- **Dependencies:** All model/API ownership decisions and schema contracts; Owner approval of topology, isolated environment, backup/restore procedure and execution window.
- **Risks/rollback:** Existing generic scripts have fallback/write behavior. Do not invoke them as-is against an unknown target. Stop on any count/index mismatch; restore only using the approved, verified recovery path.

### Batch 13 — Isolation cutover and regression acceptance

- **Objective:** Prove Organization isolation and existing behavior before any staged route is enabled for users.
- **Scope:** Run the complete test matrix, resolve all coverage gaps, perform approved isolated migration rehearsal, decide cutover per module and retain rollback controls.
- **Expected source files:** Relevant source/tests from Batches 1–12; [`tests/unit/security.test.js`](../../tests/unit/security.test.js), gated integration tests, new Organization API/isolation tests and regression suite.
- **Model/Schema:** All records and references in the approved implementation scope.
- **API/Backend:** Enable routes only after every in-scope query, aggregate, reference, background job and integration is covered; all incomplete routes stay denied.
- **Frontend:** Release only for corresponding enabled APIs; verify denied/inactive states.
- **Authorization:** No staged exception may permit unscoped access. Explicit grant, Organization Context, data scope, field scope and organizationId predicate must all pass.
- **Data migration/compatibility:** Cutover only after approved backup, restore proof, isolated rehearsal and reconciliation of all collisions/orphans. No full-Multi-tenant build beyond approved MVP.
- **Tests:** Full matrix in Section 8, including negative API, revocation race, field-level, migration and module regression tests.
- **Acceptance criteria:** Zero cross-Organization reads/writes in tests; no privilege escalation; all tests have recorded environment/scope; restore and rollback are verified; Owner reviews evidence before route exposure.
- **Dependencies:** Batches 1–12 plus separate Owner authorization for each implementation/cutover stage.
- **Risks/rollback:** Incomplete route coverage or failed restore blocks release. Disable the affected route/module and restore from the verified backup only under the approved recovery plan.

## 5. Recommended Execution Order

| Order | Batch | Reason / gate |
|---:|---|---|
| 0 | Owner decisions and authorization gate (not an implementation batch) | Resolve topology, rollout availability, bootstrap authority, membership-revocation semantics and isolated recovery evidence. A separate Owner instruction must authorize Batch 1. |
| 1 | Batch 1 — Organization/Membership schema | Establish canonical identity before adding context or data ownership. No business API exposure. |
| 2 | Batch 2 — Organization Context | Resolve identity on the server before any query scoping. Do not make it globally mandatory until existing route rollout is approved. |
| 3 | Batch 3 — Authorization integration | Add explicit Resource/Action/Scope/Field mappings and keep default deny. No legacy role mapping or grants. |
| 4 | Batch 4 — Shared isolation and inventory | Establish scoped query/reference patterns and prove route/model coverage before exposing domain data. |
| 5 | Batch 5 — Audit and safeguards | Audit is a prerequisite for bootstrap, lifecycle and structure mutations; audit reads remain separately denied absent a grant. |
| 6 | Batch 6 — Bootstrap | Create the approved Organization and designated Membership only after identity, context and audit contracts exist. Enterprise Admin grant waits for Stage 4. |
| 7 | Batch 7 — Lifecycle | Add status enforcement before expanding normal organization operations and scheduled effects. |
| 8 | Batch 8 — Department | Existing Department is the foundation for HR structure; integrate its routes and tree under verified isolation. |
| 9 | Batch 9 — Position/history | Depends on Organization and Employee context; preserve free-text legacy compatibility. |
| 10 | Batch 10 — Reporting/history | Depends on Employee isolation; preserve manager compatibility and independently validate the reporting graph. |
| 11 | Batch 11 — Frontend | Build UI only against stable, protected API contracts; keep client IDs non-authoritative. |
| 12 | Batch 12 — Migration/recovery rehearsal | Perform only after ownership/schema/query inventory is complete and in an authorized isolated environment. |
| 13 | Batch 13 — Cutover/regression | Last: enable only fully covered modules after restore and negative-test evidence and Owner review. |

The 10 approved work groups are all mapped in Section 4. This order deliberately puts Organization Context and shared isolation before Department, Position or reporting expansion. Migration design/preflight is planned from the beginning, but data backfill and cutover occur only after the target ownership and query paths are known.

## 6. Database and Migration Strategy

1. **Topology is unresolved.** Do not assume shared database, database-per-tenant, replica set or transaction availability. No database was accessed for this task.
2. **Inventory before schema rollout.** Reconcile the 123 Mongoose registrations with model imports, route/controller queries, aggregation/populate paths, jobs, integrations and actual collections only in an authorized audit. Classify data as Organization-owned, shared/system-owned, user-owned or unresolved.
3. **Prove ownership, do not infer it.** A User reference, company scope, collection name or UI label is not sufficient evidence of Organization ownership.
4. **Preflight index changes.** Existing Department `code`, Employee `email` and `employeeId` are globally unique in schema declarations. Check actual index definitions and data collisions in an isolated authorized copy before replacing them with Organization-aware constraints.
5. **Use expand–validate–backfill–verify–contract.** Keep legacy fields/reads during transition; never remove or overwrite legacy data in the same step that introduces a replacement.
6. **No automatic role or ambiguous-history conversion.** Do not map `User.role` to a new Role, infer Organization ownership, create Position masters from arbitrary strings or invent reporting effective dates.
7. **Backup and restore are gates.** Capture an authorized backup, restore it in isolation, verify counts/references/indexes, and record evidence before a data migration. A backup file without a successful restore test is not sufficient.
8. **Migration tooling needs explicit targets.** Existing `scripts/migrate.js` fallback and `quick-start` side effect make them unsuitable as an unreviewed safety boundary. Future tools should require an explicit target and environment confirmation, support deterministic dry-run, stop on unresolved collisions, and be safely resumable.
9. **Rollback must cover both code and data.** Define forward-fix versus restore conditions, migration checkpointing, idempotency, partial failure handling and who authorizes recovery before execution.
10. **No migration, seed, API or database operation was run in this task.** Any future execution requires an explicit authorization for the exact isolated target and operation.

## 7. Authorization and Data Isolation Strategy

- Continue to enforce the existing backend default-deny policy. No UI guard, role name, Membership existence or `company` scope substitutes for an Organization boundary.
- Authenticate from the persisted User; resolve one valid active Membership and active Organization server-side for Organization-owned routes. Reject any client-supplied organization identity as authority.
- Treat System Admin and Enterprise Admin as separate. Neither role receives business data by name; the first Enterprise Admin grant remains a Stage 4 dependency.
- Intersect explicit Resource/Action/Scope/Field grants with Organization isolation. Each of these checks can deny; none may widen another.
- Apply `organizationId` to every query and write, including `_id` lookups, list filters, counts, aggregations, `$lookup`, populate, nested references, bulk operations, exports, background jobs and integration handlers.
- Validate all references against the current Organization. An existing ObjectId from another Organization is still invalid.
- Fail closed when context, Membership, Organization status, authorization mapping or referenced ownership is missing/invalid. Never convert “no context” into an empty filter or unrestricted company scope.
- Protect sensitive fields on request and response paths; hidden frontend controls do not replace backend field allowlists.
- Membership revocation must deny subsequent requests. Whether an already-running write must be cancelled, rechecked before commit or serialized with revocation is an unresolved consistency contract and must be decided before relying on transactions/locks.
- Audit reads require their own explicit permission. Break-glass cannot bypass Organization isolation and must have approved actor, activation, duration, reason, narrow scope and audit evidence.
- Until a route is fully integrated and tested, keep it inaccessible; do not temporarily allow unscoped “legacy compatibility.”

## 8. Test Matrix

All rows below are **planned tests, not executed results**. Integration/API/migration tests must use an explicitly authorized isolated database. Do not run current DB-gated tests against local/default `axiarone`.

| Layer | Positive coverage | Required negative cases | Intended harness/evidence |
|---|---|---|---|
| Unit — models and validators | Valid Organization/Membership; valid same-Organization references; valid Department tree; valid effective-dated assignments | Missing/ambiguous membership; invalid statuses; duplicate active membership; duplicate code; invalid/cross-Organization references; self-parent, descendant parent and self-manager; cycles/overlapping intervals | Node built-in `node:test`; pure/model validation tests with no real DB writes where feasible |
| Authentication | Persisted active User yields actor identity; deleted/inactive User rejected | Anonymous, malformed/expired token, unknown User, inactive User, stale role claim | Unit/API auth tests; keep existing User reload behavior |
| Organization Context | One valid active Membership resolves server context | User with no Membership; inactive/revoked Membership; ambiguous memberships; Organization suspended/archived; client spoofs organizationId in body/query/header/path | Middleware/API tests with controlled fixtures |
| Authorization | Explicit grant for exact Resource/Action/Scope/Fields allows permitted operation | Missing grant; unknown resource/action; wrong action; missing scope; System Admin without explicit business grant; unauthorized audit read; no implicit Enterprise Admin grant | Extend `tests/unit/security.test.js`; API authorization tests |
| Organization isolation — API/IDOR | User accesses own Organization records within explicit scope | Read/update/delete another Organization’s record by ID; foreign Department/Employee/Position reference; spoofed organizationId; cross-tenant stats/list/aggregate/populate/export; bulk operation with mixed records | Isolated integration/API tests with at least two Organizations and disjoint records |
| Department hierarchy | Same-Organization parent/manager; duplicate names; distinct per-Organization codes | Cross-Organization parent/manager; duplicate code in same Organization; self/descendant cycle; inactive manager; deactivation with child/Employee does not cascade; stats leak | Department controller/API integration tests |
| Position and history | One primary assignment; valid code and effective dates; legacy text still displayed | Foreign Position; inactive Position; overlapping dates; unauthorized history; ambiguous legacy values are not auto-mapped; unauthorized backdate | Model/service/API tests plus Employee form regression |
| Reporting history | Active same-Organization manager including cross-department manager; valid history period | Self-management; direct/indirect cycle; foreign/inactive manager; overlapping intervals; unapproved backdated change; legacy manager lost | Unit and isolated API tests |
| Field-level permissions | Allowed fields returned and permitted updates accepted; nested populate redacted | Salary/PII or ungranted nested fields returned/updated via object, array, populate, aggregation or export | Reuse existing allowlist test helpers; assert both request and response filtering |
| Organization lifecycle / jobs | Active Organization permits explicitly granted operation; suspended state pauses scoped jobs | Suspended/archived API access; System Admin bypass; scheduled job or integration continues after suspension; unauthorized recovery; data cascade/delete | Service tests plus isolated scheduler test with external calls stubbed |
| Membership revocation race | Revocation prevents a subsequent request | Revoke Membership while a request is paused before write/commit; verify agreed behavior (abort/recheck/serialize), including concurrent requests | Deterministic concurrency integration test; requires resolved transaction/topology contract |
| Audit / break-glass | Mutation event has actor, Organization, action, target, reason and safe redaction | Missing/forged actor or Organization; secret/PII leakage; unauthorized log read; expired/out-of-scope break-glass; failed audit write produces no false success | Unit/service tests and API audit authorization tests |
| Migration | Dry-run reports expected counts; authorized isolated migration preserves references; restore returns expected state | Duplicate indexes/codes, orphan/foreign refs, partial migration, retry, rollback failure, wrong target, ambiguous Position/manager data | Disposable isolated DB; recorded pre/post counts, index checks and restore evidence |
| Regression | Existing supported auth, HR screens and APIs behave according to explicitly approved scope | Existing denied/unmapped routes accidentally become allowed; Department endpoint remains falsely shown as successful empty data; Employee legacy Position/manager lost; permissions regress | Targeted existing Node tests and browser/component tests if available; current project has no inspected E2E test files |

Specific required adversarial cases are represented above: no Membership, inactive Membership, inactive Organization, spoofed client organizationId, cross-Organization access, System Admin without grant, foreign Department/Employee, and Membership revocation during an in-flight request.

## 9. Acceptance Criteria

### Per-batch acceptance

Each batch is accepted only when its Batch-specific criteria in Section 4 pass with recorded source diff, test output and security evidence. A model or page existing is not acceptance evidence. An API test with synthetic grants is not evidence of persisted Role configuration.

### Stage 2B completion gates

1. Every in-scope resource has explicit owner classification, Resource/Action/Scope/Field mapping and tested Organization predicate.
2. Every incomplete or unclassified endpoint remains denied; no unscoped compatibility exception exists.
3. Organization Context is server-derived, membership-validated and rejected when Organization is not Active.
4. Cross-Organization read/write/reference/aggregate/populate/export/background-job tests pass.
5. System Admin and Enterprise Admin remain distinct; no legacy User.role mapping or implicit data grant exists.
6. Department, Position and reporting invariants and historical compatibility pass their specific tests.
7. Audit coverage, separate audit-read authorization and constrained break-glass contract are tested.
8. Migration dry-run, backup/restore and rollback are verified in the explicitly authorized isolated environment.
9. Regression tests cover currently supported user flows and document routes intentionally unavailable under default deny.
10. Owner reviews and authorizes each implementation batch and any data/cutover operations separately.

**No Stage 2B acceptance criteria were executed in this Task 0 report.**

## 10. Risks and Rollback

| Risk | Mitigation / stop condition | Rollback direction |
|---|---|---|
| Unknown physical topology or transaction support | Owner decision and isolated topology proof before data-dependent contracts | Do not start migration or assume multi-document atomicity |
| Existing endpoints are not uniformly Organization-scoped | Complete coverage registry; disable unintegrated routes; resolve outage/rollout policy before enforcing context globally | Revert route exposure, never restore unscoped authorization |
| Legacy unique indexes conflict with Organization uniqueness | Inventory actual indexes/data in authorized clone; collision report before migration | Stop before index swap; preserve data and legacy indexes |
| Incomplete model/query inventory | Reconcile all 123 declarations, API paths, jobs, native queries and refs before cutover | Keep unresolved domain routes denied |
| Role semantics are changed accidentally | Preserve `User.role`; Stage 4 owns role assignment; no grants in bootstrap | Revert role/catalog changes without changing user data |
| Bootstrap partially creates Organization/Membership | Idempotency, explicit recovery, audit, target verification | Stop and execute authorized recovery; do not auto-delete records |
| Background work bypasses HTTP context | Enumerate and propagate actor/Organization context; pause jobs for non-active Organization | Disable affected job/integration until scoped |
| Audit failure or log data leak | Required event contract, field redaction, separate read permission | Block sensitive mutation if required audit cannot persist; redact/remove access under approved incident procedure |
| Position/report history invents facts | Preserve legacy values; quarantine ambiguous records; no inferred effective dates | Read legacy fields and retain any created history for reviewed correction |
| Migration or restore fails | Rehearse on isolated disposable copy; verify backup restore and stop thresholds | Use only verified restore/forward-fix procedure approved for that environment |
| Test scripts mutate default local DB | Require explicit isolated target; do not invoke currently gated tests without authorization | Stop before connection; cleanup only named authorized fixtures |

No code rollback, data restore or migration is performed or authorized by this report.

## 11. Owner Decisions Required

These are **unresolved details, not changes to the eight confirmed groups**. The eight groups remain in AX-DEC-17 and are not being reopened.

| Unresolved item | Why it blocks or constrains implementation | Needed before |
|---|---|---|
| Physical database topology and transaction guarantees | Determines unique-index strategy, atomic bootstrap/lifecycle/membership revocation and migration design. | Final schema/index design and any data migration |
| Existing-route rollout policy | Decide whether to scope all in-scope routes before requiring context globally, or keep incomplete modules denied and accept the resulting availability impact. Allowing unscoped legacy routes is not an acceptable default. | Batch 2–4 activation |
| Bootstrap operator identity and verification process | Owner-confirmed controlled bootstrap requires a trustworthy operator and target-environment verification; current source has no such flow. | Batch 6 |
| First Enterprise Admin provisioning dependency | Stage 2A says provisioning is separate; Role assignment remains Stage 4. Define the authorized Stage 4 handoff before claiming the first admin can use business APIs. | Batch 6 / Stage 4 |
| In-flight Membership revocation semantics | Clarify whether a write already in progress is aborted, rechecked before commit or serialized with revocation, especially without transaction support. | Batch 2 and mutation APIs |
| Archived Organization recovery authority/process | Preserve data and block normal access are confirmed; exact recovery actor, approvals and runbook remain open. | Batch 7 |
| Shared/global data ownership | Determine which existing collections are Organization-owned versus shared/system/user-owned; do not infer. | Batch 4 and migration |
| Code normalization and collision remediation | Department/Position codes are unique per Organization; normalization details and legacy collision handling need a deterministic migration rule. | Batches 8–9 |
| Position history and legacy-text matching | Define effective-date/backdating details and how ambiguous free-text values are reported/handled. | Batch 9 |
| Reporting history effective dates/backdating | Existing manager refs do not prove historical effective dates; define policy before backfill or backdated writes. | Batch 10 |
| Backup/restore environment and execution window | No recent source-verified recovery evidence or authorized isolated DB is available in this task. | Batch 12–13 |
| API rollout and regression acceptance window | Route denial may affect existing UI workflows; Owner must identify allowed outage/deferred modules and acceptance reviewers. | Batch 13 |

## 12. Recommended First Implementation Batch

**Recommend Batch 1 — Organization and OrganizationMembership schema foundation**, only after the Owner grants separate implementation authorization for that batch. Keep it limited to schemas, validations and isolated unit tests; do not enable business API routes, create live data, add grants, map legacy roles or run migrations.

Before that authorization is acted on, resolve the Batch 1 topology/index dependency enough to avoid baking in a conflicting unique-membership strategy. Batch 2 (server-derived Organization Context) should follow immediately, then Batches 3–5 must establish explicit authorization, isolation and audit before bootstrap or Organization-dependent business routes are enabled. If the Owner instead authorizes a combined first batch, that scope must be explicit and bounded; this report does not authorize it.

## Final Status

**STAGE 2A: OWNER ACCEPTED.** The status is based on the Owner’s explicit statement for this task; no implementation status is implied.  
**STAGE 2B: EXECUTION BREAKDOWN READY – IMPLEMENTATION NOT STARTED – NOT AUTHORIZED.**

Stop here. Wait for the Owner to review this breakdown and provide separate authorization for a named Implementation Batch.
