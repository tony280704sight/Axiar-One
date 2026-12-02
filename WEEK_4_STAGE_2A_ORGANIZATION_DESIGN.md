# WEEK 4 — STAGE 2A: ORGANIZATION STRUCTURE — TECHNICAL DESIGN

**Initial design date:** 2026-12-01  
**Status:** WEEK 4 – STAGE 2A: OWNER ACCEPTED (per explicit Owner statement, 2026-12-02)  
**Next stage:** WEEK 4 – STAGE 2B: EXECUTION BREAKDOWN READY – IMPLEMENTATION NOT STARTED – NOT AUTHORIZED  
**Authority:** The eight Owner-confirmed decision groups remain confirmed and unchanged. This report does not claim that their requirements are implemented. Model/API details are design proposals unless explicitly confirmed below.  
**Scope:** source and document inspection plus design only. No source, configuration, or database was changed; no API, seed, migration, workflow, or external integration was run.

**Revision note (2026-12-01):** clarified mounted API prefixes versus the path seen by the global authorization gate. The current revision records the Owner-confirmed membership, bootstrap, lifecycle and organization-structure constraints; remaining technical details are listed separately and do not reopen those decisions.

**Status note (2026-12-02):** The Owner explicitly accepted Stage 2A. This updates acceptance status only; it does not change the eight confirmed decision groups, claim that source implementation exists, or authorize Stage 2B. See [`WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md`](WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md).

**Local source verification:** Workspace and Git root are `C:\Users\Admin\Downloads\Axiar-One-main\Axiar-One-main`. Git reports branch `master`, no commits/HEAD, and project files as untracked. **LOCAL SOURCE – COMMIT IDENTITY UNVERIFIED.** This does not establish that the source is incorrect. No database or secrets were accessed.

## Decision and evidence labels

- **OWNER CONFIRMED** — explicitly stated by the Owner in the Stage 2A request; not an implementation claim.
- **SOURCE VERIFIED (static)** — present in current source examined for this design; no runtime behavior inferred.
- **PROPOSED** — technical recommendation, not an approved product rule or implementation.
- **NEEDS VERIFICATION** — requires runtime/data/test evidence not available in this read-only design.
- **OWNER DECISION REQUIRED** — material business rule is not specified; do not infer it during implementation.

## 1. Current Source Audit

The following source was re-read after Stage 1; conclusions below are based on current repository source, not solely on the Stage 1 report.

| Area | Current source evidence | Current finding |
|---|---|---|
| Organization / Position models | Searched `server/models/`, `src/models/`, server routes and source filenames for Organization, Enterprise, Position, `organizationId` and `tenantId`. | **SOURCE VERIFIED (static):** no canonical Organization/Enterprise or Position model/API was found; no `organizationId`/`tenantId` field was found in the core `User`, `Employee`, `Department` schemas. |
| Department model | [`server/models/Department.js`](../../server/models/Department.js) | **SOURCE VERIFIED (schema):** Department declares `code` with `unique: true`, plus name, Employee manager ref, self-referencing parent, budget/headcount/location/cost center, active flag and creator. No org reference or parent-cycle validation is present; deployed indexes were not inspected. |
| Department controller/routes | [`server/controllers/department.controller.js`](../../server/controllers/department.controller.js), [`server/routes/department.routes.js`](../../server/routes/department.routes.js) | **SOURCE VERIFIED:** handlers implement list/detail/create/update/delete/stats; delete refuses when direct employees or child departments exist. Queries do not constrain an organization. Parent changes have no cycle check. |
| Employee model | [`server/models/Employee.js`](../../server/models/Employee.js) | **SOURCE VERIFIED:** `department` references Department; `manager` references Employee; `position` is a free-text string; optional `user` references User. The schema does not enforce one-to-one User linkage or organization ownership. |
| User/authentication | [`src/models/User.js`](../../src/models/User.js), [`server/middleware/auth.middleware.js`](../../server/middleware/auth.middleware.js), [`server/routes/auth.routes.js`](../../server/routes/auth.routes.js) | **SOURCE VERIFIED:** User has one role-name string and no organization/membership field. JWT contains user ID and role; `protect` loads the User from MongoDB. No Organization Context is currently established. |
| Role / global authorization | [`server/models/Role.js`](../../server/models/Role.js), [`server/security/permissionCatalog.js`](../../server/security/permissionCatalog.js), [`server/middleware/rbac.middleware.js`](../../server/middleware/rbac.middleware.js), [`server/index.js`](../../server/index.js) | **SOURCE VERIFIED:** global `apiAuthorization` runs before API routers. Selected prefixes map to Catalog resources; unmapped paths fail closed. Current catalog has `own`, `assigned`, `department`, and `company` scopes but no `organization` scope. |
| Department / Organization UI | [`src/pages/hr/Departments/DepartmentList.jsx`](../../src/pages/hr/Departments/DepartmentList.jsx), [`src/pages/hr/Departments/DepartmentDetail.jsx`](../../src/pages/hr/Departments/DepartmentDetail.jsx), [`src/pages/hr/OrgChart.jsx`](../../src/pages/hr/OrgChart.jsx) | **SOURCE VERIFIED:** Department CRUD UI calls `/departments`; OrgChart builds a client-side Department parent/child tree and shows department manager. It does not display Employee.manager reporting chains. |
| Employee UI | [`src/pages/hr/Employees/EmployeeForm.jsx`](../../src/pages/hr/Employees/EmployeeForm.jsx), [`src/services/employee.service.js`](../../src/services/employee.service.js) | **SOURCE VERIFIED:** form selects Department/manager and sends `position` as text; service calls `/employees` and `/departments`. |
| Tests | [`tests/unit/security.test.js`](../../tests/unit/security.test.js), [`tests/integration/permissionAcceptance.test.js`](../../tests/integration/permissionAcceptance.test.js), [`tests/integration/phase1TaskPersistence.test.js`](../../tests/integration/phase1TaskPersistence.test.js) | **SOURCE VERIFIED:** no Organization/Position/department-cycle/cross-organization test was found. Unit tests cover default-deny, selected permission/scope helpers and field filtering; DB acceptance tests are gated and were not run for this design. |
| Issue records | [`ISSUE_TRACKER.md`](ISSUE_TRACKER.md) | Related tracked issues include SEC-002 permission coverage, USR-001 Employee scope/PII, HR-002 Department headcount synchronization and TEST-001 integration readiness. No new issue status is assigned in this design. |

### Confirmed source gaps and limits

- The public Department mount is `/api/departments` in [`server/index.js`](../../server/index.js). `apiAuthorization` is mounted at `/api` before the routers and calls the Catalog mapper with `req.path`; inside that mounted middleware, the lookup path is `/departments`. There is no matching `/departments` entry in `API_RESOURCE_BY_PREFIX` in [`server/security/permissionCatalog.js`](../../server/security/permissionCatalog.js), so the global gate denies the request before the Department router runs. This is a static source conclusion; no request was sent.
- The Department route's own `protect`/`requirePermission`/`departmentScope` middleware does not replace the global mapping requirement.
- Department schema declares `code: unique: true` and a collection-wide “last code + 1” generation hook; names are indexed but not unique. The code generator does not express an organization-level sequence. Deployed index state was not checked.
- Department parent is a self-reference. No check prevents setting a Department as its own parent or moving it under one of its descendants.
- Employee.manager is an Employee reference, but no manager-chain cycle check or reporting history model was found.
- Existing security tests establish selected helper behavior only. There is no current evidence of an Organization-aware query, membership context, cross-organization denial, or Department UI/API success path.
- No runtime, browser, MongoDB, DB-record, current index, or current persisted-configuration state was checked. **NEEDS VERIFICATION** remains for all runtime/data claims.

## 2. Existing Components

| Component | State | Reuse direction |
|---|---|---|
| Department schema, controller and routes | **SOURCE VERIFIED; partial** | Evolve in place; add org boundary and integrity checks rather than creating a parallel department subsystem. |
| Department list/detail and OrgChart | **SOURCE VERIFIED; partial** | Reuse UI patterns and API client; add Position and manager reporting views after API/security contracts exist. |
| Employee Department/manager references and form | **SOURCE VERIFIED; partial** | Preserve existing relationships; introduce a Position reference compatibly. Full Employee lifecycle is Stage 3, not part of this design's implementation scope. |
| User + `protect` middleware | **SOURCE VERIFIED; partial** | Use persisted authenticated identity as the root of organization membership resolution. Do not trust an org identifier from request data or an unverified token claim. |
| Catalog, RBAC middleware and global gate | **SOURCE VERIFIED; partial** | Extend the existing catalog/gate and tests. Do not add a route-level or frontend bypass for unmapped paths. |
| Role model and role UI/API | **SOURCE VERIFIED; partial** | Keep role configuration in Stage 4. Stage 2B needs only the new resource/action contract reviewed by the Owner; it must not provision grants. |
| ActivityLog | **SOURCE VERIFIED; partial** | Reuse as an audit sink for organization/structure changes, with organization context and redacted old/new values. Audit-reader policy remains separate. |
| Current test helpers | **SOURCE VERIFIED; partial** | Reuse default-deny, scope and field-filter test patterns; add Organization-context and hierarchy-specific tests before enabling routes. |

## 3. Architecture Proposal

### Owner-confirmed product boundary

**OWNER CONFIRMED:** the MVP serves one enterprise; its data boundary is Organization from the start; the design must allow future multi-tenant expansion; full multi-tenancy is not part of the MVP. Data access must never exceed the actor's authorization. System Admin and Enterprise Admin are distinct. Future AI Agents inherit the requesting user's authority.

This decision narrows the earlier Stage 1 “single-company versus tenant-ready” question. The first release is one Organization, but it is not permission to omit Organization ownership from records or to grant unrestricted access.

### Proposed request/data architecture

```text
HTTP request
  → global security middleware
  → authenticate User from persisted identity
  → resolve active Organization membership (server-side)
  → set immutable request context: actor + organizationId
  → resolve Catalog Resource / Action / Scope (default deny)
  → query with organizationId AND record-level data scope
  → validate referenced records are in the same organization
  → field-allowlist response / audit sensitive mutation
```

**PROPOSED:** use a shared Organization identity and `organizationId` ownership field on organization-owned records. The MVP has one active Organization and no tenant switcher or public/self-service provisioning product; the controlled bootstrap direction is Owner-confirmed. This is a tenant-ready logical boundary, not a decision on whether a future deployment uses shared collections or database-per-tenant. That physical topology remains an Owner decision before implementation.

**Not proposed:** automatic cross-organization access; System Admin data access by virtue of technical role; Organization selection from an unchecked header/body/query; silent fallback to unscoped queries when Organization Context is missing.

## 4. Organization Data Model

### Proposed `Organization`

| Field | Proposed contract |
|---|---|
| `_id` | MongoDB ObjectId; canonical Organization identifier. |
| `code` | Required normalized stable code; uniqueness/format is a technical detail to specify consistently with the approved Organization identity policy. |
| `name` | Required display name. |
| `status` | `active` / `suspended` / `archived`; the high-level states, deny/preserve-data behavior and audit requirement are Owner-confirmed. Exact actor assignment, transition preconditions and recovery runbook remain implementation details. |
| `settings` | Do not put an unbounded `Mixed` object here. Organization-specific settings should have typed/versioned contracts or remain in an organization-scoped configuration model. |
| `createdBy`, timestamps | Attribution and normal timestamps; no credentials or secrets. |

**OWNER CONFIRMED:** use a controlled Organization bootstrap, link the designated first User, and provision the first Enterprise Admin separately. Do not create the Organization on a read request, public registration, or an unauthenticated “first user wins” path. An ordinary Enterprise Admin may update permitted organization profile fields only after receiving an explicit grant; this design does not create that grant.

### Proposed Organization Bootstrap and Lifecycle

This is the design for the Owner-confirmed controlled bootstrap direction, not an existing API or complete operating procedure:

1. An Owner-authorized deployment operator runs a one-time bootstrap after verifying the target environment and the intended initial User. Do not expose public self-registration, accept an arbitrary client-supplied Organization ID, or use a “first request wins” rule.
2. Create the single MVP Organization with its approved code/name and `active` status. Make the bootstrap idempotent or fail explicitly if an Organization or bootstrap record already exists; record the operator and outcome in the approved audit trail.
3. Link the specifically designated, already-provisioned User by creating one active `OrganizationMembership`. Verify the User identity through the separately approved account-provisioning process; do not create or elevate an account implicitly.
4. Establish the first Enterprise Admin only through an explicit, reviewed role/grant operation under Stage 4. Stage 2A does not define a new meaning for `User.role`, assume that `admin` or `ceo` means Enterprise Admin, or grant business-data access by membership alone. Until Stage 4 defines and authorizes this assignment, bootstrap must not silently confer administrator permissions.
5. Verify the Organization, membership and separately assigned administrator grant, then write an audit event. Any failed or partial bootstrap must stop safely and require an authorized recovery procedure; never fall back to unscoped access.
6. If the Organization is suspended, deny normal Organization-scoped requests and fail Organization Context resolution closed. If archived, retain referenced business records and audit history; do not physically cascade-delete them. Reactivation or archival recovery requires a distinct, audited, Owner-approved operation. System Admin status alone does not grant business-data access.

The controlled bootstrap, first-User link and separate Enterprise Admin provisioning are Owner-confirmed. The named operator/identity verification, audit event contract, idempotency and partial-failure recovery remain implementation/runbook details to specify before execution. Role assignment remains in Stage 4. No bootstrap, account, grant or data change is performed in Stage 2A.

### Proposed `OrganizationMembership`

| Field | Proposed contract |
|---|---|
| `organizationId` | Required reference to Organization. |
| `userId` | Required reference to User. |
| `status` | Proposed active/suspended membership state. |
| `createdBy`, timestamps | Membership provenance. |
| Index | Unique `{ organizationId, userId }`; lookup index by `{ userId, status }`. Do not add a permanent unique active-membership-per-User database index that would block future multiple memberships. |

**OWNER CONFIRMED:** in the MVP, each User has one active Organization membership and tenant switching is not available; preserve future extensibility. Resolve Organization Context from that User's single active server-side membership; do not accept an Organization selection from the client. Missing or ambiguous membership fails closed. The unique `{ organizationId, userId }` pair is a schema proposal; future multiple memberships/switching are not part of this MVP.

Preserve the current meaning and storage of `User.role`; do not reinterpret or migrate it as a membership role. Detailed role assignment, including the first Enterprise Admin and whether future grants are attached to a membership, belongs to Stage 4 and requires its own Owner-approved policy.

## 5. Department Data Model

**PROPOSED:** evolve the existing Department model with:

- Required immutable `organizationId` reference.
- Required normalized `name`; required `code` if Owner selects a code policy.
- Optional `parentId` reference to Department in the same Organization.
- Optional `managerEmployeeId` reference to Employee in the same Organization.
- Existing description, location, budget/headcount and timestamps, subject to HR/Finance field policy.
- Explicit lifecycle status; existing `isActive` can be retained during compatibility or migrated to a canonical status in a separate reviewed change.

### Hierarchy and integrity

- Root Department: no parent; child Department: parent belongs to the same Organization.
- Reject self-parenting and reject a proposed parent if walking that parent's ancestor chain reaches the Department being updated. Also detect malformed pre-existing cycles when reading/building a tree; do not recurse indefinitely.
- Department hierarchy is not Employee reporting hierarchy.
- Apply `organizationId` to every parent/manager/employee existence query; reject cross-Organization references even if the submitted ObjectId exists.
- Deletion should be soft/inactivation, not hard deletion, while historical or active records reference the Department.
- **OWNER CONFIRMED:** Department deactivation is non-cascading. Preserve Employee and child-Department data; do not silently reassign or cascade status. Exact handling when active or historical references remain is an implementation rule to specify and test.

### Codes and duplicate names

- **OWNER CONFIRMED:** Department code is unique within an Organization; duplicate Department names are allowed. A compound unique index `{ organizationId, code }` is the proposed enforcement. Normalization and collision-safe migration are implementation details.
- Do not use a count-based generator or “find last and increment” without a concurrency-safe sequence.
- Do not add a uniqueness constraint on Department name; the Owner-confirmed policy allows duplicate names.
- The schema's existing `code: unique` declaration and any deployed index must be inventoried; change them only through an approved, collision-checked migration.

## 6. Position Data Model

**PROPOSED:** add a Position master with:

| Field | Proposed contract |
|---|---|
| `organizationId` | Required Organization reference. |
| `name` | Required display name. |
| `code` | Required normalized stable code; unique within Organization. |
| `description` | Optional description. |
| `status` | Active/inactive; do not hard-delete a referenced Position. |
| Audit fields / timestamps | Creator/updater and timestamps; no implicit permission values. |

Employee assignment: add an optional `positionId` reference to Position, constrained to the same Organization. Keep current Employee `position` free text as a legacy value through the transition; do not overwrite or drop it during schema rollout.

**PROPOSED compatibility sequence:** expose the Position reference as a distinct field (`positionId`) while retaining the legacy string. Read the selected Position display name first when present, otherwise show the old text. New assignments use `positionId`; legacy text remains available for unresolved records until a reviewed cleanup. Any eventual rename/removal of the string field requires usage inventory and a separate migration/acceptance decision.

**PROPOSED history shape:** retain effective-dated Position appointment history with Employee, Position, effective start/end, actor and change provenance; preserve the current free-text value as legacy evidence and do not replace history during migration. The exact history collection/schema, reason requirements and backdating controls are implementation details.

**OWNER CONFIRMED:** Position code is unique within an Organization, each Employee has one primary Position appointment, and legacy position text/history must be preserved. Position name uniqueness and the exact effective-date/history schema remain technical details; do not create multiple primary appointments or discard legacy values.

## 7. Reporting Structure

Department hierarchy (`Department.parent`) groups departments. Reporting hierarchy (`Employee.manager`) links an employee to a direct manager. They are separate relationships and must not be inferred from each other.

**OWNER CONFIRMED:** retain one primary direct manager per Employee; a direct manager is not necessarily the Department manager. Do not introduce multiple reporting lines or dotted-line managers.

**OWNER CONFIRMED:** the manager must be an active Employee in the same Organization; cross-department reporting is allowed; self-management and reporting cycles are prohibited.

**OWNER CONFIRMED:** preserve effective-dated reporting history and control backdated changes. The history schema, required reason/actor fields, and exact backdating controls are design details. No history model was found in current source.

The existing OrgChart should continue to render Department parent-child structure. A separate reporting view can show Employee.manager relationships once the API and field access contract are approved.

## 8. Organization Data Scope

### Data ownership proposal

`organizationId` is mandatory on every Organization-owned record, including:

- Department, Position, Employee and any Organization Membership.
- HR records such as leave, payroll, attendance, recruitment and performance.
- CRM customers/leads/opportunities, sales orders, invoices/payments and Finance records.
- Products, stock, warehouses, suppliers, transfers and purchase records.
- Projects, tasks, documents/files, reports whose source records are organization-owned.
- Organization-level module/configuration, integrations, workflows and scheduled jobs.
- Audit events for organization business activity (record the Organization context even when actor/target becomes inactive).

Organization itself is the root and does not own itself through a redundant `organizationId`. User-owned UI preferences remain keyed to User; system/deployment settings remain platform-scoped. If a preference/configuration is shared by an Organization, it must be explicitly Organization-scoped rather than copied implicitly.

The list is a proposed ownership inventory, not proof all these models have been audited or updated. Before rollout, build a complete model/collection and API inventory; do not treat this Stage 2A design as a complete domain migration plan.

### Context resolution and anti-spoofing

**PROPOSED flow:**

1. `protect` authenticates and loads the User from persisted storage.
2. Resolve exactly one active OrganizationMembership for that User in the MVP. No membership, multiple active memberships, or inactive Organization/membership fails closed for organization data.
3. Set `req.organizationId` from the resolved membership; it is server-owned and immutable for the request.
4. If a client submits `organizationId` in body/query/path for an organization-scoped mutation, reject a mismatch; do not use it to choose the query boundary. Prefer not to expose it as a writable field at all.
5. Every list, detail, update, delete/archive, aggregate, count, populate/lookup, export, background job and file access must combine `{ organizationId: req.organizationId }` with the authorized record scope.
6. Validate all references (Department parent/manager, Employee Department/Position/manager) against the same `req.organizationId`.
7. Missing Organization Context is not `organizationId: null`, “first Organization”, or unfiltered access; return a deny/error response and audit according to policy.

Current JWT payload contains user ID/role, while `protect` reloads the User. Deriving Organization Context from persisted membership avoids trusting a client-controlled org identifier; membership revocation must take effect on subsequent requests. MVP has no tenant switching. Any future multi-membership context selection requires a separate Owner-approved design and server-side validation against active membership.

`company` in the current Catalog is not proven to mean an Organization boundary. **PROPOSED:** add a distinct `organization` scope meaning all allowed records within the resolved Organization, while `own` and `department` further constrain records inside that mandatory boundary. Keep `organizationId` filtering mandatory regardless of grant scope. Do not silently widen or reinterpret existing `company` grants; migrate/version them only after a catalog review and tests.

## 9. Permission Mapping

Current permission gate uses prefix mapping, derives actions from HTTP method/path, and denies unmapped resources/actions. The current Catalog has no Organization, Department, Position, or reporting resource and does not map `/departments`.

**PROPOSED Catalog resources** (names/actions are design candidates; review before adding):

| Resource | Candidate actions | Candidate scopes | Field protection |
|---|---|---|---|
| `organization.organization` | `read`, `update` | `organization` | Allowlist public organization profile fields; never allow writing `_id`, `organizationId`, membership, system security or secret fields. |
| `organization.department` | `read`, `create`, `update`, `delete`, `assign` | `organization`, `department` | Allowlist name/code/description/status and approved organizational fields; protect parent/manager references and budget as policy requires. |
| `organization.position` | `read`, `create`, `update`, `delete` | `organization` | Allowlist name/code/description/status; position IDs are not permission grants. |
| `organization.reporting` | `read`, `assign` | `organization`, `department`, `own` as approved | Only expose approved Employee identity/manager fields; protect HR/PII fields. |

**Prefix alignment against current mounts and gate:**

`server/index.js` mounts the global gate with `app.use('/api', apiAuthorization)` before the routers. The gate passes its mounted `req.path` to `permissionResourceForPath`; therefore the `/api` mount prefix is not part of the Catalog lookup key. Public API paths below include `/api`; the adjacent gate paths are the exact path prefixes the Catalog must map.

| Domain | Public API prefix (candidate) | Path prefix looked up by the global gate | Current source mount / Catalog status |
|---|---|---|---|
| Organization | `/api/organizations` | `/organizations` | No Organization route mount or Catalog entry found. Candidate only. |
| Department | `/api/departments` | `/departments` | Route mount exists in `server/index.js`; `/departments` is not in the Catalog, so current requests fail closed before reaching it. |
| Position | `/api/positions` | `/positions` | No Position route mount or Catalog entry found. Candidate only. |
| Reporting | `/api/organization/reporting` | `/organization/reporting` | No reporting route mount or Catalog entry found. Candidate only. |

These are not equivalent strings: Section 10 documents public URLs; the Catalog maps the mounted path visible to the gate. Do not add a leading `/api` to Catalog keys for routes behind `app.use('/api', apiAuthorization)`. Every new mount and every method/action must be explicitly mapped before its router can be reached.

Map every mounted method/action before wiring UI. Explicit assignment path segments such as `/assign/manager` should resolve to `assign`; test actual path-to-action results. Do not add an `organization.create` grant to ordinary business roles for MVP provisioning. If an Organization bootstrap API is later required, define a narrowly controlled platform provisioning permission as a separate Owner-reviewed policy.

System Admin is for platform operations and has no implicit Organization data scope. Enterprise Admin is organization-scoped and must not receive cross-Organization access. The Owner has confirmed this boundary, Default Deny, Resource/Action/Scope/Field enforcement, separate audit-read authorization, and constrained break-glass. Exact role assignment remains in Stage 4; route/catalog entries, grant validation, break-glass activation details and tests are implementation/design details. Do not infer that existing `admin` or `ceo` grants already implement this model.

AI Agent authorization is not implemented here. Any future Agent must use the authenticated user's resolved Organization Context and the same resource/action/scope/field checks, with no system-level or cross-Organization bypass.

## 10. API Design

The public paths below are candidates for the design, not proof of mounted endpoints. Source verification found only the Department mount; exact current Department routes are marked **SOURCE VERIFIED**. All new Organization, Position and reporting routes remain **PROPOSED**. Candidate paths use the full public `/api/...` URL; their Catalog lookup prefixes are the corresponding `/api`-stripped paths listed in Section 9.

| Method / path | Status / purpose | Authorization / data rule |
|---|---|---|
| `GET /api/organizations/current` | **PROPOSED** — read current Organization profile | `organization.organization:read`; resolve current Organization from membership only. No client Organization selector. |
| `PATCH /api/organizations/current` | **PROPOSED** — update approved profile fields | `organization.organization:update`; reject Organization ID or security/membership fields from payload. No source route currently exists. |
| `POST /api/organizations` | **Not proposed as an ordinary API** — bootstrap is a controlled operation | No public registration or unrestricted Enterprise Admin create. Implement only through the separately authorized controlled bootstrap process; no bootstrap implementation exists in source. |
| `GET /api/departments/stats` | **SOURCE VERIFIED** — Department statistics route | Current gate lookup `/departments`; no Catalog map, so fail-closed before route. Proposed target requires `organization.department:read` plus scoped aggregation. |
| `GET /api/departments` | **SOURCE VERIFIED** — list Departments | Current gate lookup `/departments`; no Catalog map, so fail-closed. Proposed target hard-filters by Organization before query/aggregation. |
| `GET /api/departments/:id` | **SOURCE VERIFIED** — read one Department | Current gate lookup `/departments`; no Catalog map, so fail-closed. Proposed target queries by `_id` and `organizationId`; allowlist populated references. |
| `POST /api/departments` | **SOURCE VERIFIED** — create Department | Current gate lookup `/departments`; no Catalog map, so fail-closed. Proposed target derives Organization Context server-side and validates same-Organization references. |
| `PUT /api/departments/:id` | **SOURCE VERIFIED** — update Department (the current router uses `PUT`, not `PATCH`) | Current gate lookup `/departments`; no Catalog map, so fail-closed. Proposed target prohibits scope changes and validates parent cycles. |
| `DELETE /api/departments/:id` | **SOURCE VERIFIED** — current delete route | Current controller hard-deletes after checking direct Employees and children. Target must implement the Owner-confirmed non-cascading deactivation/preservation policy; exact behavior for referenced records needs explicit validation and tests. |
| `POST /api/departments/:id/assign/parent` | **PROPOSED** — change Department parent; not present in current router | Catalog action candidate `assign`; same-Organization validation and cycle check. |
| `POST /api/departments/:id/assign/manager` | **PROPOSED** — assign Department manager; not present in current router | Catalog action candidate `assign`; manager Employee must belong to same Organization. |
| `GET /api/positions` / `GET /api/positions/:id` | **PROPOSED** — list/read Positions; no current route mount | `organization.position:read`; Organization filter. |
| `POST /api/positions` / `PUT /api/positions/:id` | **PROPOSED** — create/update Position master; no current route mount | Candidate `create`/`update`; same-Organization uniqueness and field allowlist. |
| `DELETE /api/positions/:id` | **PROPOSED** — archive Position; no current route mount | Candidate `delete`; preserve referenced Employee history. |
| `GET /api/organization/reporting` | **PROPOSED** — read reporting view; no current route mount | `organization.reporting:read`; Organization filter plus approved actor record scope. |
| `POST /api/organization/reporting/employees/:id/assign/manager` | **PROPOSED** — change direct manager; no current route mount | Candidate `assign`; same-Organization reference and cycle validation; audit required. |

For every endpoint: map the prefix in the global catalog, verify derived action, authenticate, resolve Organization Context, enforce resource grant, apply `organizationId` and narrower data scope, validate references, filter fields, then emit required audit events. Avoid an endpoint that accepts an arbitrary `organizationId` to select another tenant.

## 11. Frontend Design

- **Reuse** Department List/Detail and OrgChart as the initial organization navigation surface; retain their React/Axios/component patterns.
- Add an Organization profile page only for explicitly granted organization profile fields; do not expose platform controls to Enterprise Admin by visual grouping alone.
- Add Position list/detail/create/edit/archive views and replace free-text input with a Position selector only after the compatible API contract is available. Preserve and display legacy text when no Position mapping exists.
- Keep Department tree separate from Employee reporting view. The current OrgChart currently renders Department parent/child nodes and department managers; it does not represent every manager relationship.
- Display loading/empty/error/denied states. Remove optimistic or success-shaped fallback for failed authorization/API calls.
- UI may hide controls based on grants for UX, but API authorization remains the security boundary. Do not send Organization IDs from local state as authority.
- Do not build, run, or visually test these screens in Stage 2A; no frontend implementation is authorized here.

## 12. Validation Rules

| Rule | Proposed validation |
|---|---|
| Organization Context | **OWNER CONFIRMED:** one active membership per User in the MVP; no tenant switching; fail closed if missing, ambiguous, inactive or Organization is not active. |
| Organization ownership | Server-derived, immutable per request; client-supplied mismatch rejected. |
| Department name/code | Required name; duplicate names allowed; code unique per Organization. Normalization, compound index and migration collision handling are implementation details. |
| Department parent | Same-Organization parent; reject self-parent and cycles; Department deactivation is non-cascading. Preserve references and validate behavior when records remain active. |
| Department manager | Active primary manager in the same Organization; do not infer Employee reporting from Department hierarchy. |
| Department deactivation | Non-cascading, preserve records/history; no hard-delete or silent reassignment. |
| Position | Position code unique per Organization; one primary appointment; preserve legacy text/history. Name uniqueness and exact history schema remain technical details. |
| Employee Position assignment | `positionId` references a Position in the same Organization; retain legacy free text and history through any transition. |
| Reporting manager | One primary direct manager; active and same Organization; cross-department allowed; prohibit self-management/cycles; preserve effective-dated history and control backdating. |
| Field / input shape | Validate allowed keys and nested values server-side; reject writable `_id`, `organizationId`, creator/audit fields, and unauthorized sensitive fields. |
| Pagination / hierarchy reads | Bound depth/size; handle malformed cycles and inaccessible refs without unbounded recursion or unscoped fallback. |

## 13. Security Considerations

1. **Default Deny:** add explicit mappings/resources/actions and reviewed grants. No `admin` shortcut or “temporarily allow all.”
2. **Organization Context:** derive from authenticated persisted membership; never trust body/query/header as the source of authority.
3. **Query isolation:** include `organizationId` in all database operations, including stats, `$lookup`, populate-backed reads, exports, files and background jobs. An `_id` alone is not an authorization filter.
4. **References:** reject cross-Organization Department/Employee/Position references on create, update and reassignment.
5. **Scope composition:** mandatory Organization filter AND (own/department/other approved record scope). A broad role grant does not remove the Organization boundary.
6. **Field-level policy:** protect Employee PII, salary, Department budgets, settings and populated references; apply redaction to all response shapes, aggregates and exports.
7. **Admin separation:** System Admin has no implicit business-data grant; Enterprise Admin is constrained to its Organization. The Owner-confirmed break-glass boundary is constrained and separately audited; activation, duration, reason capture, authorization and expiry checks must be fully specified and tested before implementation. None is enabled by this design.
8. **Audit:** record actor, Organization, action/resource, target, result and approved changed fields for Organization/Department/Position/reporting mutations. Avoid secrets and excessive PII in old/new values. Audit reader access remains governed by its own approved permission.
9. **AI:** future calls use the initiating user's context and cannot escalate to System Admin or another Organization.
10. **Failure behavior:** missing membership, catalog map, grant, owner, or same-Organization reference must deny; do not fall back to unfiltered data or pretend success.

## 14. Migration Considerations (Proposal Only)

No database records or indexes were inspected or changed. This is not a migration script or authorization to run one.

1. Obtain a verified source rollback point, database backup/restore procedure and isolated test database before implementation; existing Week 3 readiness blockers remain until revalidated.
2. Inventory collections, references, unique indexes, imports, report queries, file keys and background jobs. Map every Organization-owned entity, not just Department/Employee.
3. Provision the one MVP Organization using the separately approved bootstrap path. Build a read-only reconciliation report for existing Users/Departments/Employees and references before assigning ownership.
4. Expand schemas with optional `organizationId` and Position reference; deploy code that fails closed for organization-owned requests without valid context. Do not retain an unscoped compatibility query.
5. Backfill existing rows to the one approved Organization only after an authorized dry run, reconciliation and exact-record review. Resolve missing/orphaned/cross-reference records explicitly; do not guess.
6. Add Position references by matching normalized legacy position text only within the Organization. Preserve source text; report unmatched and ambiguous values for human review rather than auto-creating Position records.
7. Resolve duplicate values and then replace schema-level global uniqueness/index assumptions with approved compound indexes (for example Department `{ organizationId, code }`; Employee email/employee ID uniqueness also needs policy review). Deployed indexes must be inventoried because database index state was not checked.
8. Validate record counts, same-Organization references, cycles, indexes, default-deny and cross-Organization negative cases before making Organization fields mandatory.
9. Rollback must restore both application version and data/index state. Current transaction topology/recovery readiness is not cleared by this design; don't rely on multi-document transactions without an approved capable topology or reviewed alternative.

## 15. Test Plan

No tests were run for Stage 2A; this is a proposed implementation acceptance plan.

### Unit tests

- Organization Context resolution: one active membership succeeds; no, multiple, suspended membership and inactive Organization fail closed.
- A body/query/header `organizationId` cannot change context; mismatched input is rejected.
- Permission path/action mapping for every Organization/Department/Position/reporting endpoint; unmapped paths deny.
- Department self-parent, descendant cycle, cross-Organization parent, missing parent and valid root/child behavior.
- Position code/name normalization and Employee assignment reference checks.
- Employee manager self-reference, manager-chain cycle and cross-Organization manager denial.
- Response allowlists redact non-granted fields and populated references.

### API/integration tests (only with separately authorized isolated fixtures)

- Enterprise Admin within one Organization can only perform explicitly granted actions; System Admin gets no implicit business-data access.
- List/detail/update/delete/archive/stats/lookups/exports never return or mutate another Organization's data, including IDOR attempts.
- Create/update/reparent/reassign requests with foreign references fail without partial changes.
- Missing grants, missing Organization Context and unmapped prefixes return denial and leave data unchanged.
- Audit events contain actor and Organization context for approved sensitive mutations; unauthorized audit read stays denied.
- Department archive behavior with active Employees/children and historical records matches Owner-approved policy.
- Position migration dry-run preserves old free-text and reports ambiguity/unmatched rows.

### Nonfunctional / UI checks

- Bounded tree depth and cycle-safe rendering; response pagination and query plans use scoped indexes.
- UI denied/error states are visible; hidden controls do not substitute for API checks.
- Future Agent test invokes the same actor/context and cannot cross the Organization boundary.

## 16. Dependencies and Owner Decisions

### Owner-confirmed design constraints

The following is a traceability summary, not a competing Decision Register. [`ARCHITECTURE_DECISIONS.md`](ARCHITECTURE_DECISIONS.md) AX-DEC-17 is the authoritative eight-group register. These decisions remain confirmed and are not reopened by the source audit:

1. **MVP membership:** one active Organization membership per User; no tenant switching in MVP; retain future extensibility. Preserve existing `User.role`; role assignment is Stage 4.
2. **Bootstrap:** controlled Organization bootstrap, link the designated first User, and provision the first Enterprise Admin separately.
3. **Lifecycle:** Active, Suspended and Archived states; preserve data; block ordinary business access for non-Active Organizations; audit every transition.
4. **Department:** code unique per Organization; duplicate names allowed; same-Organization acyclic hierarchy; active primary manager; non-cascading deactivation.
5. **Position:** code unique per Organization; one primary appointment; preserve legacy free-text position and history.
6. **Reporting:** one primary direct manager; active same-Organization Employee; cross-department reporting allowed; prohibit self-management/cycles; preserve effective-dated history and control backdating.
7. **Authorization/isolation:** server-derived Organization context and shared backend scoping; Default Deny; Resource/Action/Scope/Field enforcement; separate audit-read authorization; constrained break-glass; System Admin and Enterprise Admin remain distinct; future AI inherits the requesting user's authority.
8. **Migration gate:** backup, restore, rollback and isolated-test prerequisites must be satisfied before migration; Stage 2B requires separate authorization.

Week 3 Finance option B and HR option B remain in force. Nothing in this audit changes those policies or claims they are fully implemented.

### Remaining technical follow-ups (not a request to reconfirm the eight groups)

These are details still needed for a safe implementation. Items explicitly marked Owner decision require a new decision only on that unresolved detail; they do not reopen the confirmed constraints above.

1. **Physical database topology — Owner decision:** choose shared collections with Organization keys, database-per-Organization, or a staged decision/evidence gate. The logical Organization boundary is confirmed; physical deployment topology is not.
2. **Canonical ownership and model registry — technical detail:** choose the persisted field convention, resolve duplicate `Event` model registration, and approve a per-model ownership classification before any migration.
3. **Bootstrap runbook — technical detail:** identify the authorized operator and identity verification, define idempotency, audit payload and partial-failure recovery. Enterprise Admin assignment remains a separate Stage 4 grant.
4. **Lifecycle execution — technical detail / limited Owner decision:** map lifecycle authority to explicit grants; define allowed transition sequence, preconditions, job/integration pause and recovery procedures. Keep confirmed deny/preserve/audit behavior unchanged; Owner approval is still needed for Archived recovery policy.
5. **Department and Position implementation — technical detail:** choose normalized code rules and compound indexes, safe duplicate resolution, active-reference behavior, Position-name policy and history representation. Do not change confirmed uniqueness/cardinality rules.
6. **Reporting history — technical detail:** specify effective-date schema, backdated-change authorization and audit fields while preserving the confirmed manager rules.
7. **Authorization/audit details — technical detail:** map every mounted route/action to the approved Resource/Action/Scope/Field contract; specify audit-reader grants and constrained break-glass activation, expiry and reason capture. Do not infer grants from role names.
8. **Shared/reference data — Owner decision per unresolved model:** classify shared catalogs versus Organization-owned data before migration; do not treat every collection as tenant-owned.
9. **Membership revocation races — technical detail:** define request/commit-time revalidation and the supported transaction/consistency strategy for in-flight writes.
10. **Migration/recovery evidence — prerequisite:** obtain authorized isolated test fixtures, backup/restore verification, dry-run reconciliation, rollback evidence and regression/isolation tests before Stage 2B implementation or migration.

### Dependencies

- Week 3 readiness report: recovery, topology and test authorization prerequisites remain independently blocked/pending.
- Stage 3 Employee Management depends on Organization context, scoped Department/Position refs and approved lifecycle/field policy.
- Stage 4 Role Configuration must assign explicit grants for new resources; do not use role names to infer access.
- Stage 5 Approval Configuration depends on stable Organization, Employee, manager, role and audit identities.
- AI Agent work remains future work after actor-scoped authorization and audit are proven.

## 17. Implementation Plan for Stage 2B

This is a proposed sequence only. **Stage 2B has not been authorized or started.**

1. Preserve all eight confirmed decision groups; resolve only the remaining follow-ups above and obtain separate Stage 2B implementation/test authorization.
2. Establish source rollback and isolated recovery/test environment. Reconfirm current DB topology, account/fixture cleanup and exact test window without using production.
3. Approve an organization ownership inventory across models/routes/services/background jobs and approve catalog Resource/Action/Scope/field definitions.
4. Implement Organization and Membership schemas plus secure bootstrap and context middleware; require context for Organization-owned routes before wiring UI.
5. Extend Department in place with Organization ownership, scoped query/reference validation, duplicate policy, cycle-safe parent updates, archive behavior and Catalog mapping.
6. Add Position schema/API and compatible Employee `positionId`; retain legacy free-text position and produce migration/reconciliation tooling only after its separate authorization.
7. Add reporting assignment validation/history only to the extent Owner decisions approve; do not implement full Employee Management lifecycle (Stage 3).
8. Add scoped API/UI behavior by reusing Department pages/OrgChart; keep System Admin/Enterprise Admin separation and no implicit data grants.
9. Run unit tests first, then authorized isolated API tests for allow/deny, cross-Organization IDOR, references, cycles, fields and audit; verify no side effects on denied requests.
10. Update acceptance evidence and handover. Stage 2 is complete only after Stage 2B has its own approved acceptance; this design report alone does not close it.

## 18. Server-derived Organization Context and Global Data Scoping

### Security invariant

- The effective Organization identifier is derived only from the authenticated User, that User's current active `OrganizationMembership`, and an active Organization record. The effective value is server-owned (`req.organizationId` in the proposed Express request context). A database field may use the Mongoose convention `organizationId`; this is the same logical key, not a second authority.
- Do not use any client-provided `organization_id` or `organizationId` from body, query, route parameter, header, JWT custom claim, local storage, or cached frontend state to select the data boundary. Reject writable scope fields (or return a validation error); never silently use them.
- If User, membership, or Organization is missing, inactive, ambiguous, or cannot be verified, deny Organization-owned data operations. Do not fall back to `null`, a default Organization, unscoped queries, or System Admin status.
- Resolve membership and Organization status from persisted state for each request. The current JWT is an identity credential; it is not an authoritative Organization or permission snapshot.

### Proposed shared enforcement path

Current `apiAuthorization` authenticates and authorizes through one middleware before routers. **PROPOSED:** extend the common request pipeline, after identity authentication and before any Organization-owned handler, to resolve Organization Context and then authorize the mapped resource/action. Resource metadata must distinguish organization-owned routes from platform-only routes; unclassified or unmapped resources remain denied. Do not let a platform-only route silently acquire an Organization context or let a business route skip it.

The context must then be enforced at a common data-access boundary rather than left to each controller:

1. Define an explicit registry of Organization-owned models and a typed `OrganizationContext` required for data operations. Missing context is an error, not an optional filter.
2. Route all organization-owned reads and writes through a shared scoped repository/query service. Its API requires the context and composes `organizationId = context.organizationId` with the role's narrower record scope. Controllers/services must not call an unscoped model method for those models.
3. Use a Mongoose plugin/query middleware only as defense in depth and to detect missing scope. It must not be the sole boundary. Keep platform-only access in explicit, narrow services with separate authorization and audit.
4. Prohibit writable scope changes. Create injects `organizationId` from context; update filters the target by both `_id` and `organizationId` and cannot change the organization; delete/archive uses the same scoped target. Cross-Organization references are rejected before writes.
5. Scope aggregations with a leading Organization `$match`; scope every `$lookup`, `$unionWith`, nested pipeline and joined reference as well. Validate `populate` targets and constrain the populated query to the same Organization. A root query filter alone is not sufficient for joined data.
6. For `updateMany`, `deleteMany`, `distinct`, `count`, `bulkWrite` and model static methods, apply the organization predicate to every operation and validate every inserted/updated document. Operations without a safe per-operation filter fail closed.
7. Restrict raw driver access (`Model.collection`, `mongoose.connection.db.collection`, native cursors) and direct model access in controllers/services through import boundaries, review rules and static checks. Administrative data utilities require a separately authorized, non-production process and must not be reachable as an application bypass.
8. Background jobs, scheduled jobs and integrations carry an explicit Organization identifier plus initiating actor/purpose when applicable. Re-resolve current Organization state and required grants when executing; pause/deny work for suspended or archived organizations. Never inherit a stale request context.
9. Add compound indexes beginning with `organizationId` for actual scoped query patterns and business uniqueness. Index definitions and physical index changes require a separate migration/backup review.

### Operation matrix

| Operation | Required common-layer behavior |
|---|---|
| Read / list / detail / count | Require current Organization Context; constrain query by `organizationId` plus authorized record scope. An `_id` lookup alone is insufficient. |
| Create | Reject client-supplied scope; inject the server-derived Organization ID; validate all referenced records in the same Organization. |
| Update / assign | Select target by ID and Organization ID; prohibit changing scope; validate old and new references; include scope in conditional update filters. |
| Delete / archive | Select target by ID and Organization ID; enforce approved lifecycle/reference policy; never issue unscoped delete. |
| Aggregate / report / export | Scope root pipeline and all joined/nested collections; authorize export separately; apply field allowlists to result rows. |
| Populate / lookup | Ensure referenced document belongs to the same Organization; project only allowed fields; fail closed for cross-Organization refs. |
| Bulk operations | Validate and scope each individual operation; reject mixed-Organization batches and missing filters. |
| Background / integration | Revalidate Organization state and permissions at execution time; stop or quarantine work when the Organization is not active. |

### Known bypass surfaces and residual risk

Static inspection found aggregates in controllers such as [`finance.controller.js`](../../server/controllers/finance.controller.js), [`dashboard.controller.js`](../../server/controllers/dashboard.controller.js), [`employee.controller.js`](../../server/controllers/employee.controller.js) and [`department.controller.js`](../../server/controllers/department.controller.js); bulk writes in [`category.controller.js`](../../server/controllers/category.controller.js), [`crmAnalytics.routes.js`](../../server/routes/crmAnalytics.routes.js) and [`segmentation.routes.js`](../../server/routes/segmentation.routes.js); and direct native database access in [`data.routes.js`](../../server/routes/data.routes.js), [`system.routes.js`](../../server/routes/system.routes.js) and the maintenance script [`fixProducts.js`](../../server/scripts/fixProducts.js). This is evidence that a query-middleware-only design would be incomplete. These files were inspected statically; no data utility or API was executed.

Mongoose query middleware can help with common query operations, but does not by itself guarantee safety for aggregation sub-pipelines, populate queries, bulk operations, native driver calls, static helpers, background jobs, or application code that bypasses the model API. The common repository boundary, explicit scope requirements, source-level guardrails and negative tests are all required. Current code has no Organization Context/Data Scope implementation; this proposal is not evidence that any existing route is isolated.

## 19. Legacy `User.role` Mapping — Input to Stage 4

### Source-verified limits

- [`src/models/User.js`](../../src/models/User.js) declares `role` as a required string with default `user`; it has no enum constraining the set of persisted values. The database was not read, so actual stored values and counts are **NOT VERIFIED**.
- [`server/security/permissionCatalog.js`](../../server/security/permissionCatalog.js) declares legacy aliases in `FUNCTIONAL_ROLE_MAPPING`: `admin`, `ceo`, `manager`, `hr`, `accounting`, `sales`, `payroll_operator`, `user`, `employee`. [`role.routes.js`](../../server/routes/role.routes.js) exposes the mapped `functionalRole` as role metadata, but the current global gate looks up `Role` using the exact `req.user.role` value; the alias mapping is not used to grant authorization in that path.
- `Role` stores both legacy module Boolean permissions and versioned Resource/Action/Scope/Field `grants`. The current Catalog resolver requires a valid catalog version and explicit valid grant. Do not infer access from the Boolean permission shape or a role label.
- Current Role validation rejects business resources in `admin` grants and technical `system.*` resources in `ceo` grants. This does not establish that either role has any persisted grant or that `ceo` means Enterprise Admin.
- The table below is a **proposed mapping worksheet**, not a runtime mapping, permission grant or Owner-approved role conversion. Until Stage 4 mapping and grants are approved, no new Organization resource/action is granted. Preserve the existing `User.role` and authorization mechanism.

| Legacy `User.role` | New Role Class (candidate only) | Scope | Default Behavior | Allowed Actions | Restricted Actions | Migration Notes |
|---|---|---|---|---|---|---|
| `admin` | System Admin / platform class candidate; not an automatic assignment | Platform resources only when a validated system grant exists; no implicit Organization/business-data scope | No new grants; unknown or invalid grant denies | Only explicit actions on approved `system.*` resources that pass current Role/catalog validation | All business resources and cross-Organization data by role name alone | Alias constant currently maps to `system_admin`, but do not grant full access or convert existing accounts without an approved Stage 4 mapping and evidence of persisted grants. |
| `ceo` | No automatic mapping to the confirmed Enterprise Admin class | No default Organization scope; only explicitly granted existing scope | Deny new Organization resources | Existing valid, explicit grants only | System/platform administration and cross-Organization data by role name alone | System Admin and Enterprise Admin are distinct; do not equate `ceo` to Enterprise Admin. Preserve `User.role`; any assignment/grant mapping belongs to Stage 4. |
| `manager` | Department Manager candidate | Department/record scope only if an explicit grant and verified Employee/Department relationship permit it | No new grants; otherwise deny | Explicitly granted manager actions within approved scope | Cross-Organization access, unassigned departments, self-approval and sensitive fields unless separately approved | Functional alias maps to `department_manager`; this is not proof of an existing Role or Employee assignment. |
| `hr` | HR business class candidate | Only scope explicitly granted; do not convert legacy `company` into Organization scope | No new grants; otherwise deny | Explicitly granted HR actions/fields consistent with the confirmed HR policy | Payroll/salary/PII actions outside explicit field/action grants; cross-Organization access | HR Option B remains policy, not source evidence. Stage 4 must define grant and field mapping. |
| `accounting` | Accounting / Finance business class candidate | Only explicit approved Finance scope | No new grants; otherwise deny | Only explicit Finance actions; read does not imply create, pay, approve, export or execute | Payment writes, approval, self-approval, payroll and cross-Organization access unless separately granted | Do not provision persisted Accounting grants based on the name; preserve Finance Option B and Maker–Checker. |
| `sales` | Sales Employee candidate | `own`/`assigned` only if explicitly granted and record relationships are verified | No new grants; otherwise deny | Explicit Sales/CRM actions only | Company-wide or Organization-wide data, Finance/HR and cross-Organization access by role name | Functional alias maps to `sales_employee`; exact Role and assignments are NOT VERIFIED. |
| `payroll_operator` | Payroll-specific class candidate | No scope until Owner-approved Stage 4 policy | Deny new access | Only future explicit, validated actions | Approve/pay/export or sensitive payroll fields without separate grant; cross-Organization access | Present in the functional alias constant but not an enum in `User.role`; actual stored use NOT VERIFIED. |
| `user`, `employee` | Basic Employee/User candidate | No scope by default; any `own` scope must be explicitly granted and linked | Deny new Organization resources | Explicit self-service actions only if approved and granted | Department/company-wide data, HR sensitive fields, approvals and cross-Organization access | Both aliases map to `employee`; do not assume an Employee record or User–Employee link exists. |
| No source-confirmed legacy alias for Enterprise Admin | Enterprise Admin as a separate Organization-scoped class | One active Organization only, after explicit membership and grant | Default Deny until Stage 4 assignment and grants | Only explicit Organization-scoped actions/fields | System administration and cross-Organization data; no implicit full access | Do not map `ceo` or another legacy value automatically; implement role assignment in Stage 4 under the confirmed boundary. |
| Any other / unmapped value | Unmapped legacy role | None for new Organization resources | **Default Deny** | None until Owner-approved mapping and valid grant | All new Organization resources/actions and any scope inferred from role name | Do not rewrite unknown values during migration; inventory with a protected, authorized read-only process before Stage 4. |

Future relationship proposal: `User` remains the global identity; `OrganizationMembership` links that identity to an Organization; a future Role assignment links a principal to a Role and explicit grants. Whether assignment is global or membership-scoped is a Stage 4 Owner decision. System Admin and Enterprise Admin remain distinct; neither gets implicit business-data access. No User/Role data is changed in Stage 2A.

## 20. User and Membership Lifecycle

| Event | Organization Context | Authorization / Session behavior | Data and recovery |
|---|---|---|---|
| User is locked (`isActive=false`) while Organization is active | Do not resolve context for business requests after authentication rejects the User. | Current `protect` reloads the User and rejects inactive Users on each protected request; an existing JWT/local-storage token does not override this. | Membership remains unchanged. Reactivation does not create a grant or membership. |
| Membership is revoked or becomes inactive | Next request finds no eligible membership and fails closed before organization-owned data access. | Re-evaluate persisted membership; do not trust a previously cached permission/context. | Preserve business records and audit the membership change; restoration requires an explicit authorized action. |
| User has no or multiple active memberships in MVP | No valid context; deny organization-owned operations. | Owner-confirmed MVP invariant is exactly one active membership per User; no tenant switching. Ambiguity is an error, not a selection prompt or fallback. | Resolve through controlled membership administration; do not alter data scope automatically. |
| User changes Organization in a future release | Not supported in MVP. | Future transfer must be an authorized server-side revoke/assign workflow, with no arbitrary client selector; re-evaluate session/token after transfer. | Cross-Organization data ownership transfer, historical records and audit are separate Owner decisions. |
| Session or permission cache outlives a role/membership/org change | Resolve current persisted membership and Organization on every request; do not reuse cached context. | Current identity is reloaded and Role lookup is per request. Do not cache Organization Context or grants initially; future caching needs fresh version/revocation validation and fail-closed behavior. | Define TTL, revocation latency and invalidation acceptance before caching. |
| User is reactivated | Resolve current active membership and Organization afresh. | Reactivation of `isActive` alone restores no prior or new permissions; require valid membership and current explicit grants. | Retain history; no automatic role or membership recreation. |
| Organization becomes suspended/archived mid-session | A subsequent request denies ordinary business access; existing JWT is not an override. | Check Organization status for every request; long-running writes/jobs must revalidate at execution/commit boundaries. | In-flight operation race semantics and transaction strategy remain Owner follow-up. |

Current evidence: `protect` reloads User and checks `isActive`; the RBAC middleware loads Role by `req.user.role` for authorization. No OrganizationMembership or membership cache exists in the source checked. A request already in progress cannot be retroactively undone by a later revocation; high-risk multi-step operations need transaction/commit-time status checks and a documented concurrency policy before implementation.

## 21. Organization Lifecycle and State Transitions

The three lifecycle states, deny/preserve-data behavior and audit requirement are **Owner-confirmed design constraints**, not active controls. Exact lifecycle actor assignment and transition preconditions remain open implementation details. No System Admin, Enterprise Admin or other role receives lifecycle authority merely by its name.

| Current State | Action / Event | Next State | Authorized Actor | Access Behavior | Data Behavior | Audit Event | Recovery |
|---|---|---|---|---|---|---|---|
| Active | Normal operation | Active | Authenticated User with valid active membership and explicit grants | Apply normal Resource/Action/Scope/Field checks and mandatory Organization scope | Read/write only within authorized scope | Existing approved business audit policy; Organization context attached where relevant | No recovery needed |
| Active | Suspend request approved | Suspended | Explicit lifecycle permission and authorized actor; exact assignment/runbook remains to be specified | Deny ordinary business requests for Enterprise Admin and all Users. System Admin may perform separately granted platform/lifecycle metadata operations only; no business-data access | Preserve data. Define pause/retry behavior for jobs, notifications and integrations before implementation | Required and audited: `organization.suspended` with actor, reason, timestamp, prior/next state and correlation ID; audit access separately controlled | Reactivation only by explicitly authorized actor and policy |
| Active | Archive request | Archived, or Suspended first | Explicit lifecycle permission and authorized actor; direct-vs-suspend-first precondition remains to be specified | No normal business access; Enterprise Admin cannot bypass. System Admin has no implicit business-data access | Retain records/history; no cascade delete. Retention and legal-hold implementation details remain to be specified | Required and audited: `organization.archived`, reason and state transition | Archived recovery policy remains an Owner follow-up |
| Suspended | Reactivate request | Active | Explicit lifecycle permission and authorized actor; exact assignment/runbook remains to be specified | Resume only after status and grants are revalidated; no stale session/cache | Preserve records; safely resume only approved jobs/integrations after state check | Required and audited: `organization.reactivated` and reason | Revalidate Organization, memberships, grants and queued work before enabling |
| Suspended | Archive request approved | Archived | Explicit lifecycle permission and authorized actor; preconditions remain to be specified | Ordinary business access remains denied | Preserve data; define handling of queued records before implementation | Required and audited: `organization.archived` | Archived recovery policy remains an Owner follow-up |
| Archived | Ordinary request / attempted bypass | Archived | No business actor may override; lifecycle operator may only act under a distinct approved recovery policy | Deny all ordinary business operations. Enterprise Admin cannot bypass. System Admin cannot access business data by status or role alone | Read-only retention for audit/retention processes only if separately authorized; no deletion inferred from Archived | Record denied attempts when logging policy permits; all lifecycle actions audited | Restore/reactivate only if Owner approves a defined, audited recovery route; otherwise terminal for business operations |
| Archived | Restore/reactivation request | Active or Suspended only if Owner-approved transition exists | Authorized lifecycle actor only if Archived recovery is approved | Keep denied until the transition completes and state is rechecked | Retain original data; no reset, recreation or data loss implied | Required and audited: `organization.restored` / `organization.reactivated`, actor, reason and before/after state | Whether Archived is recoverable and the recovery procedure require Owner decision and verified backup/restore readiness |

For suspended/archived Organizations, fail-closed behavior applies to ordinary synchronous business access; scheduled jobs, background workers, notifications and outbound integrations must also respect Organization state. Existing code has no verified Organization state awareness or per-Organization job/integration dispatch controls. Pause/cancel/retry semantics, treatment of already-sent notifications, retention, legal holds and allowed administrative metadata access are technical follow-ups. Whether Archived can be restored remains an **OWNER FOLLOW-UP**; do not implement from this table alone.

## 22. Organization-owned Data Inventory

### Method and limits

Static scan covered Mongoose model registrations under `src/models/` and `server/models/`, plus representative controller/route/model data-access paths. The source has multiple model directories and a duplicate `Event` registration (`src/models/Event.js` and `server/models/Event.js`). The scan found no standard `organizationId`, `organization_id`, `tenantId`, `tenant_id` or `companyId` field in those model directories. Physical MongoDB collection names, deployed model registry, actual collection contents and actual User.role values are **NOT VERIFIED** because no database was queried. Classification below is an **Agent proposal** based on the model names and source domain, not an Owner-approved data ownership policy.

| Model / source registrations | Organization-owned? | Current Organization field | Required change (proposal) | Data Scope Strategy | Risk |
|---|---|---|---|---|---|
| CRM/customer records: `Customer`, `Lead`, `Contact`, `Opportunity`, `Activity`, `Reminder`, `CRMWorkflow`; `src/models/Customer.js`, `Lead.js`, `Event.js`; `server/models/Contact.js`, `Opportunity.js`, `Activity.js`, `Reminder.js`, `CRMWorkflow.js`, `Event.js` | Yes, business records; `Event` canonical model/source must be resolved | None found | Add one server-owned Organization key to canonical org-owned models; reconcile duplicate `Event` registration before migration | Scope all CRUD, stats, conversion and populated references; preserve own/assigned narrowing | Duplicate Event schemas/import paths; multiple CRUD/controller access paths |
| Customer communication/support/document records: `Communication`, `CallQueue`, `BookingLink`, `MeetingBooking`, `Ticket`, `Document`, `Notification`, `KBArticle`, `KBCategory`, `Survey`, `SurveyResponse`; files `Communication.js`, `MeetingScheduler.js`, `Ticket.js`, `Document.js`, `Notification.js`, `KnowledgeBase.js`, `Survey.js` | Mixed: business records likely org-owned; Knowledge Base/category sharing and notifications need explicit ownership rules | None found | Add Organization ownership to tenant-specific records; explicitly classify shared articles/categories and notification delivery records | Scope by Organization plus recipient/ACL; audit reads/exports and cross-reference target | Broadcast/aggregate paths and shared knowledge content can leak across Organizations |
| Sales/contracts/commerce: `Contract`, `Coupon`, `Discount`, `Quotation`, `SalesOrder`, `ReturnOrder`, `Proposal`, `Invoice`, `Payment`, `Subscription`, `PriceList`, `ProductBundle`, `SalesBadge`, `UserBadge`, `SalesCompetition`; files `Contract.js`, `Coupon.js`, `Discount.js`, `Quotation.js`, `SalesOrder.js`, `ReturnOrder.js`, `Proposal.js`, `src/models/Invoice.js`, `Payment.js`, `PriceList.js`, `ProductBundle.js`, `Subscription.js`, `SalesGamification.js` | Yes, commercial records; catalogs may need an explicit shared-vs-owned rule | None found | Add Organization key to records and tenant-owned catalogs; include Organization in uniqueness/index rules | Scope every read/write/export and every invoice/order/payment reference; validate linked customer/product | Cross-module writes and aggregate/stock effects; legacy uniqueness/indexes are not tenant-aware |
| Finance and compensation: `Transaction`, `BankAccount`, `Expense`, `Budget`, `RecurringTransaction`, `PaymentReminder`, `FinancialGoal`, `TaxRecord`, `Payroll`, `Commission`, `CommissionPayment`, `SalesTarget`; files `Finance.js`, `Payroll.js`, `Commission.js`, `CommissionPayment.js`, `SalesTarget.js` | Yes, sensitive Organization business data | None found | Add Organization key; design ledger/reference consistency, sensitive field scopes and uniqueness separately | Strict Organization filter plus Finance/HR field-level grant and Maker–Checker; scope reports and scheduled payments | Highest impact cross-tenant exposure; existing transactions/aggregates may bypass a controller-only filter |
| HR and workforce: `Employee`, `Department`, `Attendance`, `Leave`, `Performance`, `Goal`, `Application`, `Interview`, `JobPosting`, `Shift`, `ShiftSchedule`, `Training`, `TrainingEnrollment`; files `Employee.js`, `Department.js`, `Attendance.js`, `Leave.js`, `Performance.js`, `Goal.js`, `Application.js`, `Interview.js`, `JobPosting.js`, `Shift.js`, `ShiftSchedule.js`, `Training.js`, `TrainingEnrollment.js` | Yes, Organization-owned; User identity itself remains separate | None found | Add Organization key and same-Organization refs; position model is still absent; field policy must remain explicit | Organization boundary AND HR/Manager/Employee data scope, with redaction on populate, aggregate and export | PII/salary; Employee/User relationship not one-to-one; hierarchy cycles and department scope |
| Inventory, procurement, assets and supply chain: `Product`, `Category`, `Supplier`, `Warehouse`, `StockMovement`, `StockCount`, `StockTransfer`, `StockAlert`, `PurchaseOrder`, `PurchaseRequest`, `SupplierEvaluation`, `AssetCategory`, `Asset`, `MaintenanceRecord`, `Carrier`, `Shipment`, `Territory`; files `src/models/Product.js`, `Category.js`, `Supplier.js`, `Warehouse.js`, `StockMovement.js`, `StockCount.js`, `StockTransfer.js`, `StockAlert.js`, `PurchaseOrder.js`, `SupplyChain.js`, `Asset.js`, `Logistics.js`, `Shipment.js`, `Territory.js` | Yes for operational records; shared catalog/reference treatment (e.g. Carrier/Territory/category) needs Owner decision | None found | Add Organization key to operational records; decide if any catalog/reference records are intentionally shared and make that explicit | Scope inventories, movements, cost/value reports, references and bulk import/export; validate every stock/source link | `$lookup`/aggregate/bulkWrite paths; stock side effects; shared-vs-owned ambiguity |
| E-commerce and marketing: `Channel`, `OnlineOrder`, `ProductSync`, `Campaign`, `EmailCampaign`, `SmsCampaign`, `LandingPage`, `MarketingAnalytics`, `DynamicSegment`; files `Ecommerce.js`, `Campaign.js`, `Marketing.js`, `DynamicSegment.js` | Mixed; customer/order/campaign records likely org-owned; provider definitions may be shared or system-level | None found | Separate organization-owned integration instances/data from shared provider definitions; add Organization key where record belongs to one business | Scope every order/customer/report and integration credential reference; do not share secrets across Organizations | External side effects and integration credential leakage; analytics aggregates |
| Projects and work management: `Task`, `Project`, `ProjectTask`, `ProjectComment`, `ProjectDocument`, `ProjectExpense`, `ProjectNote`, `ProjectRisk`, `ProjectTemplate`, `ResourceAllocation`, `Sprint`, `TimeEntry`; files `src/models/Task.js`, `Project.js`, `ProjectTask.js`, `ProjectComment.js`, `ProjectDocument.js`, `ProjectExpense.js`, `ProjectNote.js`, `ProjectRisk.js`, `ProjectTemplate.js`, `ResourceAllocation.js`, `Sprint.js`, `TimeEntry.js` | Yes for operational work; reusable template scope is undecided | None found | Add Organization key; confirm whether templates are system-shared or Organization-owned | Organization filter plus project membership/record-level ACL; scope aggregates and every project/task reference | Existing ProjectTask record-level access gap; stats and project references may bypass root filters |
| Analytics/BI: `KPIDefinition`, `KPIValue`, `DashboardWidget`; `BI.js` | Mixed configuration/data: definitions and widgets may be Organization config; values are Organization-derived | None found | Split system-wide definitions from organization-owned definitions/values if both exist; avoid mixed unscoped documents | Scope source datasets before aggregation; scope saved widget/KPI ownership; no global totals by default | Aggregations can combine multiple business collections and defeat root-only filtering |
| Identity/security/system: `User`, `Role`, `SecurityLog`, `ActivityLog`; `src/models/User.js`, `src/models/SecurityLog.js`, `server/models/Role.js`, `ActivityLog.js` | User = global identity; Role = current shared role definition; logs are mixed system/org events | No Organization membership key found on User/Role/log schemas in this scan | Keep User identity global and link through Membership; preserve current Role storage until Stage 4; attach Organization context to org audit events without assuming every security event is tenant-owned | User addressed by global ID; Role definitions via explicit auth; audit records filter by event ownership and audit-reader grant | Role-name semantics and persisted grants NOT VERIFIED; audit log cross-scope access is sensitive |
| System/organization configuration and operations: `SystemConfig`, `UserPreferences`, `IntegrationConfig`, `AutomationRule`, `AutomationLog`, `ScheduledJob`, `Webhook`, `WebhookLog`, `N8nSettings`, `N8nWorkflow`, `N8nExecution`, `EmailAutomation`, `EmailSequence`, `SequenceEnrollment`, `EmailTemplate`, `EmailLog`, `SmsTemplate`, `SmsLog`; source filenames correspond to model names, some grouped in `EmailSequence.js` | Mixed: system runtime/security config stays system-level; Organization-owned settings, automation and integration instances require separate ownership; user preferences are user-level unless intentionally org-scoped | None found | Split system config from Organization settings; explicitly mark organization-owned automation/integration records and execution logs; never expose or copy secrets | Require Organization context for org-specific executions and jobs; resolve scope again on run; secret fields never in client response | Existing workflows, cron jobs, logs and external calls can execute without a verified Organization actor/context; raw/system routes require separate policy |

This table covers all **123 model-registration declarations across 99 model files**, representing 122 distinct registered names because `Event` appears in both source directories. It is not a claim that every model is imported at runtime or that every physical collection exists. It intentionally does not assign `organizationId` to global User identity, Role definitions or system-wide configuration without an approved ownership rule. The data model inventory must be refined against the canonical import graph and an authorized collection snapshot before migration.

## 23. Owner Follow-up Register

Each item remains open unless explicitly identified above as an existing Owner-confirmed direction. Options are alternatives for review, not recommendations silently approved.

| Undecided issue | Feasible options | Technical/security impact | Stage affected | Owner approval required |
|---|---|---|---|---|
| Physical database topology | Shared collections with Organization key; database-per-Organization; staged choice | Query/index blast radius, backup/restore, migrations, operations and isolation guarantees | 2B and later platform operations | Select target or define the evidence gate for deferring the choice |
| `organizationId` storage naming and canonical model registry | Mongoose camelCase path; persisted snake_case; explicit mapping; canonical schema per duplicate model | Inconsistent filters/aliases create bypasses; duplicate `Event` import can disagree on schema | 2B and migration | Approve the persisted naming convention and canonical model resolution before implementation |
| Membership enforcement and future extensibility | Enforce confirmed one-active/no-switch MVP rule in application and indexes; preserve extensibility for later multiple memberships | Ambiguity can cause tenant selection or cross-scope access; permanent uniqueness may constrain later expansion | 2B, Stage 4 | Specify enforcement and index strategy; the MVP cardinality decision is already confirmed |
| Role placement and legacy mapping | Preserve current `User.role`; define explicit Stage 4 role assignment and grants without name-based conversion | Role escalation, stale grants, unclear Enterprise Admin boundary | Stage 4, with prerequisite design in 2B | Specify the Stage 4 assignment model and mapping/grants; do not re-confirm role-name assumptions or infer permissions |
| Bootstrap runbook and first admin provisioning | Owner-authorized operator; separately permissioned platform process; reviewed recovery process | First-user takeover, stranded Organization, unauthorized privilege elevation | 2B and Stage 4 | Specify operator identity verification, idempotency, audit and recovery; first Enterprise Admin grant remains separate in Stage 4 |
| Organization transition execution | Explicit lifecycle permission; transition preconditions; suspend-first vs direct archive; Archived recovery | Availability, residual jobs, recovery, legal retention and admin bypass risk | 2B and operations | Specify actor mapping and operational semantics; preserve the confirmed states, deny/preserve/audit behavior |
| Department and Position implementation details | Normalized codes/indexes; reference-safe non-cascading deactivation; Position name and history rules | Collision/index migration, tree consistency and historical Employee references | 2B / Stage 3 | Specify technical validation and reference handling without changing confirmed uniqueness/cardinality |
| Reporting history implementation | Effective-dated history schema; backdate authorization and audit fields | Cycle prevention, approval chain correctness, HR data exposure and auditability | 2B / Stage 3 / Stage 5 | Specify implementation details while preserving the confirmed manager, cross-department and history rules |
| Authorization contract, audit readers and break-glass details | Map routes to approved Resource/Action/Scope/Field; separately authorize audit reads; constrained break-glass | Default-deny behavior, field leakage, catalog compatibility and emergency access | 2B / Stage 4 / audit work | Specify/test exact mappings, audit-reader grants and break-glass activation/expiry/reason controls |
| Organization-owned inventory and shared references | Organization-own every business master; allow selected immutable shared reference data; split system/org configs | Unscoped references, integration secrets, data duplication and reporting leakage | 2B + phased modules | Approve canonical ownership per inventory row before making routes available |
| Membership revocation and in-flight work | Request-bound check; recheck at commit; transaction/lease/revocation version | Race between revocation and write; Mongo topology affects atomicity | 2B and test/recovery prerequisites | Define revocation latency, in-flight behavior and accepted consistency guarantee |
| Migration, backup, rollback and test authorization | Isolated staged backfill with dry-run/restore; defer until topology/recovery gates pass | Misassigned legacy records, partial ownership migration and irreversible data exposure | 2B and Stage 7 testing | Produce evidence for the confirmed backup/restore/rollback/isolated-test gates and obtain separate Stage 2B authorization |

## 24. Acceptance Criteria for This Design and Future Tests

This is a test plan only; none of these tests were run in this documentation revision.

- Design acceptance: every organization-owned request obtains context from persisted active User/Membership/Organization state; no client-supplied organization key can choose scope.
- Authorization tests: missing/unknown role mapping, missing grant, wrong catalog version, missing/ambiguous/inactive membership and inactive Organization all deny by default; System Admin and Enterprise Admin have no implicit business-data bypass.
- CRUD matrix: read/list/detail/count, create, update/assign and delete/archive are scoped; create rejects spoofed `organizationId`/`organization_id`; update cannot transfer ownership; IDOR against another Organization returns no data and performs no mutation.
- Query-path tests: aggregation root and nested lookup/union pipelines, populate, bulk writes, counts, exports and raw access guardrails cannot cross Organization boundaries. Include every registered Organization-owned model and high-risk aggregate identified in the inventory.
- Lifecycle tests: Active/Suspended/Archived transitions enforce approved actor, access and audit; jobs, notifications and integrations do not execute for inactive Organizations; recovery is explicitly authorized.
- Session/revocation tests: lock User, revoke Membership, deactivate Organization and revoke grants between requests; the next request must use fresh persisted state and deny. Test concurrent in-flight writes against the separately approved consistency policy.
- Legacy role tests: table mappings require approved explicit grants; names alone never grant; unknown role and `ceo`/`admin` ambiguity remain deny for new Organization resources.
- Audit tests: every approved lifecycle/membership mutation records actor, Organization, action, reason and before/after state with field redaction; audit read is separately authorized.

No DB, persisted User/Role data, API or external service was queried or changed for this design completion. Existing tests only cover selected default-deny/RBAC/field-helper behavior; Organization context, membership lifecycle, global data scoping, Organization state transitions and cross-Organization isolation have no verified test coverage in the inspected source.

## 25. Direct Local Source Verification

This section records static evidence from the source open in this workspace, not evidence from GitHub, a running server, or a database. The source has no commit identity: `LOCAL SOURCE – COMMIT IDENTITY UNVERIFIED`. Paths and excerpts below are sufficient to locate the relevant implementation; no secrets were read.

| Area | Direct source evidence | Verified conclusion |
|---|---|---|
| Workspace / Git | Workspace root is `C:\Users\Admin\Downloads\Axiar-One-main\Axiar-One-main`; Git reports `master`, no commits/HEAD, and project files untracked. | Source provenance is local and commit identity is unverified. This is not a conclusion that the local source is incorrect. |
| User / authentication | [`User.js`](../../src/models/User.js#L40) declares `role` as a required string with default `user`; [`getSignedJwtToken`](../../src/models/User.js#L194) puts `id` and `role` in JWT. [`auth.middleware.js`](../../server/middleware/auth.middleware.js#L59) verifies token, reloads User by decoded ID and rejects inactive Users at lines 62–72. | Identity reload and `isActive` check exist. No Organization/Membership relation or Organization Context is established. The schema does not enumerate all possible stored role values. |
| Legacy role source | [`permissionCatalog.js`](../../server/security/permissionCatalog.js#L152) declares functional aliases `admin`, `ceo`, `manager`, `hr`, `accounting`, `sales`, `payroll_operator`, `user`, `employee`. The authorization path loads Role by exact `req.user.role` in [`rbac.middleware.js`](../../server/middleware/rbac.middleware.js#L132). | These are source-declared aliases, not an inventory of persisted database values or proof of permissions. Actual stored `User.role` values/grants are **NOT VERIFIED**; no automatic role conversion is supported. |
| Department | [`Department.js`](../../server/models/Department.js#L10) declares `unique: true` on `code`, parent and manager refs at lines 20–25, and a pre-save code generator that reads the collection-wide last code at lines 67–72. | Department schema declares collection-wide uniqueness, not Organization-scoped uniqueness; deployed index state was not inspected. The generator is not Organization-aware. No Organization field or parent-cycle validation is present. |
| Employee / Position / reporting | [`Employee.js`](../../server/models/Employee.js#L22) declares `unique: true` on `employeeId`, Department ref, free-text `position`, and Employee `manager` ref; optional User ref is at line 63. | Employee schema has a global uniqueness declaration on employeeId; deployed index state was not inspected. No Position model/reference, Organization ownership, one-to-one User constraint, manager cycle check, or reporting-history model was found. |
| Route authorization | [`server/index.js`](../../server/index.js#L131) mounts the global gate before the API routers; Employee and Department mounts are lines 164–165. [`permissionCatalog.js`](../../server/security/permissionCatalog.js#L167) maps `/employees` and `/activity-logs`, but not `/departments`. [`rbac.middleware.js`](../../server/middleware/rbac.middleware.js#L257) denies an unmapped resource at lines 262–267. | Current `/api/departments` requests are denied at the global gate before the route middleware. This is static code-path analysis; no request was sent. The gate has no Organization context or Organization scope. |
| Existing data scopes | [`permissionCatalog.js`](../../server/security/permissionCatalog.js#L94) gives `hr.employee` scopes `own`, `department`, `company`; [`rbac.middleware.js`](../../server/middleware/rbac.middleware.js#L153) makes `company` clear the Department/Employee narrowing. | Current scopes are not an Organization boundary. The `company` scope does not prove Organization isolation. |
| Department / Employee handlers | [`department.controller.js`](../../server/controllers/department.controller.js#L10) uses Department queries and Employee aggregation; create/update operate without Organization predicates; delete calls `department.deleteOne()` at line 164 after checking employees/children. [`employee.routes.js`](../../server/routes/employee.routes.js#L37) composes list filters from existing record scopes and at lines 106–130 updates or terminates Employees. | Some current filtering and termination behavior exists, but no Organization filter is present. Department still hard-deletes; Employee routes do not implement Organization ownership. Aggregation/populate/direct queries require shared enforcement, not a Mongoose-hook-only assumption. |
| Audit | [`ActivityLog.js`](../../server/models/ActivityLog.js#L3) has actor/entity/change fields but no Organization field; `logActivity` catches and logs write failures in [`activityLog.controller.js`](../../server/controllers/activityLog.controller.js#L46). [`permissionCatalog.js`](../../server/security/permissionCatalog.js#L31) blocks `system.audit:read`; `/activity-logs` is mapped at line 173. [`SecurityLog.js`](../../src/models/SecurityLog.js#L7) also has no Organization field and defines TTL retention at lines 85–100. | Audit models/logging exist, but Organization context and authorized Organization-scoped audit reading are absent. Existing global audit read is blocked; no break-glass implementation was found. |
| System and user settings | [`SystemConfig.js`](../../server/models/SystemConfig.js#L3) declares a unique key and `Mixed` value. [`config.routes.js`](../../server/routes/config.routes.js#L74) handles system settings; GET handlers at lines 30–35 and 74–80 create defaults when missing. [`UserPreferences.js`](../../server/models/UserPreferences.js#L3) declares a unique User key. [`Settings.jsx`](../../src/pages/settings/Settings.jsx#L82) simulates save with a 500ms delay and then reports success at lines 85–86. | System-level and User-level settings components exist; no Organization settings model was found. Deployed indexes were not inspected. The UI save shown is not persistence evidence. `/user-preferences` is mounted but lacks a global Catalog prefix mapping, so the global gate denies it by default. |
| Operational settings | [`ScheduledJob.js`](../../server/models/ScheduledJob.js#L14) and [`IntegrationConfig.js`](../../server/models/IntegrationConfig.js#L1) have no Organization ownership. [`scheduler.js`](../../server/services/scheduler.js#L39) loads all active jobs and invokes handlers from stored config at lines 79–95. [`integration.controller.js`](../../server/controllers/integration.controller.js#L7) reads configurations without Organization filtering. | Operational components exist, but Organization state/context is not enforced in the inspected job/integration access paths. No integration or job was executed. |
| Frontend | [`App.jsx`](../../src/App.jsx#L299) registers Employee/Department routes and `/organization`/`/org-chart` at lines 304–305. [`OrgChart.jsx`](../../src/pages/hr/OrgChart.jsx) renders Department hierarchy; Employee form uses text Position. | Existing Organization-labeled UI is an OrgChart/Department surface, not Organization or Membership management. |
| Tests | Existing security and permission tests are cited in Section 1. Static search found no Organization-context, membership, Position, department-cycle or cross-Organization isolation tests. | No tests were run in this task. Test existence/coverage claims are source inspection only; runtime behavior remains unverified. |

### Representative code excerpts

| Source | Excerpt | What it proves / does not prove |
|---|---|---|
| [`User.js`](../../src/models/User.js#L40) | `role: { type: String, required: true, trim: true, default: 'user' }` | Role is an open string with a default; it does not prove which values are persisted. |
| [`Department.js`](../../server/models/Department.js#L10) | `unique: true` on `code`; pre-save lookup: `findOne({}, { code: 1 }).sort({ code: -1 })` | Uniqueness and code generation are collection-wide, not Organization-scoped. |
| [`Employee.js`](../../server/models/Employee.js#L24) | `department: { type: mongoose.Schema.Types.ObjectId, ref: 'Department' }`; `position: { type: String, default: '' }`; `manager: { type: mongoose.Schema.Types.ObjectId, ref: 'Employee' }` | Department/manager refs and free-text Position exist; no Organization ownership or Position reference is shown. |
| [`permissionCatalog.js`](../../server/security/permissionCatalog.js#L167) and [`rbac.middleware.js`](../../server/middleware/rbac.middleware.js#L262) | Catalog contains `/employees` and `/activity-logs`, not `/departments`; an unmapped resource reaches `return deny(res)`. | The global middleware denies the Department route before its own route-level middleware. |
| [`permissionCatalog.js`](../../server/security/permissionCatalog.js#L31) | `'system.audit'` has `blockedActions: ['read']`. | Audit read is blocked in the current Catalog; a route-level role check does not establish a successful global allow path. |
| [`SystemConfig.js`](../../server/models/SystemConfig.js#L3) | `key` is `unique`; `value` is `mongoose.Schema.Types.Mixed`. | Settings are keyed as system-wide configuration, not Organization-owned typed configuration. |
| [`Settings.jsx`](../../src/pages/settings/Settings.jsx#L82) | `await new Promise(resolve => setTimeout(resolve, 500));` followed by a success toast. | This handler simulates a save; it is not evidence that the displayed settings persist. |
| [`scheduler.js`](../../server/services/scheduler.js#L39) | `ScheduledJob.find({ isActive: true })`; execution calls `handler(job.config)`. | Scheduled jobs execute from globally loaded configuration without a verified Organization recheck in this path. |

### Model inventory method and verification limits

The static scan searched `mongoose.model('Name', schema)` registrations under `src/models/` and `server/models/`. It counted **123 registration declarations across 99 files, with 122 distinct registered names**; `Event` is declared in both directories. A broader `mongoose.model(` search yields 137 matches because it also finds lookups, so that broader count is not the registration count. This is a source-registration inventory, not proof every model is loaded or every physical MongoDB collection exists. No database was accessed; collection contents, deployed indexes and persisted `User.role` values remain **NOT VERIFIED**.

No Organization, OrganizationMembership or Position model/API, standard Organization ownership field, shared Organization-context middleware/repository, or Organization-isolation test was found in the inspected source. This is a static absence finding within the searched workspace, not a runtime/database assertion.

## 26. Stage 2A Acceptance Checklist

`PASS` below means the design requirement or source audit has documented evidence; it never means the related feature is implemented or runtime-tested. Source implementation state is shown separately.

| Item | Result | Evidence | Status |
|---|---|---|---|
| Eight Owner-confirmed groups | Preserved without reopening or changing the approved constraints. | Section 16 and the corresponding design sections. | **PASS — decision traceability** |
| Organization Context | Server-derived membership context, client-ID rejection, fail-closed behavior and fresh validation are specified. | Sections 8, 18, 20; direct source verification confirms no implementation. | **PASS — design; NOT IMPLEMENTED — source** |
| Database / Model ownership | 123 registrations / 99 files / 122 names inventoried statically; per-domain ownership classifications remain proposed. | Section 22 and Section 25 method/limits. Database/physical collection state was not accessed. | **PARTIAL — static source inventory only; DB NOT VERIFIED** |
| Organization Isolation | Shared data boundary and read/create/update/delete/aggregate/populate/bulk/background-job requirements are specified. | Sections 8, 13, 18; source has no shared Organization scope. | **PASS — design; NOT IMPLEMENTED — source** |
| Bootstrap | Controlled bootstrap, first-User link and separate Enterprise Admin provisioning are recorded as confirmed. | Sections 4, 16, 25; no source API/model/process found. | **PASS — design; NOT IMPLEMENTED — source** |
| Lifecycle | Active/Suspended/Archived deny/preserve/audit constraints and transition follow-ups are distinguished. | Sections 16 and 21; no lifecycle implementation found. | **PASS — design; NOT IMPLEMENTED — source** |
| Department | Confirmed code/name/hierarchy/manager/deactivation rules are documented; current global route denial and unscoped controller behavior are evidenced. | Sections 1, 5, 10, 12, 25. | **PASS — design; PARTIAL/NOT ISOLATED — source** |
| Position | Confirmed code uniqueness, one primary appointment and legacy/history preservation are documented. | Sections 6, 12, 16; no Position model/API found. | **PASS — design; MISSING — source** |
| Reporting Structure | Confirmed manager constraints and effective-dated history/backdating control are documented. | Sections 7, 12, 16; current Employee.manager has no history/cycle enforcement. | **PASS — design; PARTIAL — source** |
| Authorization | Default Deny, backend enforcement, scope composition and System Admin/Enterprise Admin boundary are preserved. | Sections 9, 13, 16, 18, 19, 25; current RBAC exists but has no Organization context/scope. | **PASS — design; PARTIAL — source** |
| Audit / Break-glass | Separate audit-read and constrained break-glass requirements are documented; existing audit model gaps are identified. | Sections 9, 13, 16, 25; no Organization audit context or break-glass implementation found. | **PASS — design; PARTIAL — source** |
| Migration / Recovery design | Backup, restore, rollback and isolated-test gates are preserved as prerequisites. | Sections 14, 16, 23; no database/backup/restore was accessed or verified. | **PASS — design gates; NOT VERIFIED — environment evidence** |
| Documentation consistency | Stage 2A status and confirmed-decision references were synchronized across the design report, progress, handover, master context and architecture decision register. | [PROJECT_PROGRESS.md](PROJECT_PROGRESS.md), [AI_HANDOVER.md](AI_HANDOVER.md), [PROJECT_MASTER_CONTEXT.md](PROJECT_MASTER_CONTEXT.md), [ARCHITECTURE_DECISIONS.md](ARCHITECTURE_DECISIONS.md) AX-DEC-17, plus Sections 16, 23 and 25 here. | **PASS — documentation status synchronized; source implementation remains unverified** |

The source gaps are implementation findings for Stage 2B and later, not evidence that the design requirements are already implemented. The Owner explicitly accepted Stage 2A on 2026-12-02. That acceptance does not verify implementation, runtime/database state, or authorize Stage 2B. The execution breakdown and unresolved technical follow-ups are recorded in [`WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md`](WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md).

**WEEK 4 – STAGE 2A: OWNER ACCEPTED**  
**WEEK 4 – STAGE 2B: EXECUTION BREAKDOWN READY – IMPLEMENTATION NOT STARTED – NOT AUTHORIZED**
