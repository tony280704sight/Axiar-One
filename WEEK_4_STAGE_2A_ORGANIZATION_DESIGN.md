# WEEK 4 — STAGE 2A: ORGANIZATION STRUCTURE — TECHNICAL DESIGN

**Date:** 2026-12-01  
**Status:** STAGE 2A: DESIGN UPDATED WITH OWNER-CONFIRMED REQUIREMENTS – READY FOR OWNER REVIEW
**Next stage:** WEEK 4 – STAGE 2B: NOT STARTED – NOT AUTHORIZED
**Authority:** The eight Stage 2A decision groups recorded in Section 25 are Owner-confirmed. Technical implementation details and mechanisms remain proposals unless explicitly confirmed.
**Scope:** source and document inspection plus design only. No source, configuration, or database was changed; no API, seed, migration, workflow, or external integration was run.

**Revision note (2026-12-01):** this synchronization records the Owner's eight confirmed decision groups for membership/roles, bootstrap, lifecycle, Department, Position, reporting, authorization and migration/test gates. It does not authorize implementation.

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
| Department model | [`server/models/Department.js`](../../server/models/Department.js) | **SOURCE VERIFIED:** Department has name, globally unique code, description, Employee manager ref, self-referencing parent, budget/headcount/location/cost center, active flag and creator. No org reference or parent-cycle validation is present. |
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
- Department codes use `unique: true` and a collection-wide “last code + 1” generation hook; names are indexed but not unique. The code generator does not express an organization-level sequence.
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

**PROPOSED:** use a shared Organization identity and `organizationId` ownership field on organization-owned records. The MVP has one active Organization and no tenant switcher/provisioning product. This is a tenant-ready logical boundary, not a decision on whether a future deployment uses shared collections or database-per-tenant. That physical topology remains an Owner decision before implementation.

**Not proposed:** automatic cross-organization access; System Admin data access by virtue of technical role; Organization selection from an unchecked header/body/query; silent fallback to unscoped queries when Organization Context is missing.

## 4. Organization Data Model

### Proposed `Organization`

| Field | Proposed contract |
|---|---|
| `_id` | MongoDB ObjectId; canonical Organization identifier. |
| `code` | Required normalized stable code; unique. Code format is **OWNER DECISION REQUIRED**. |
| `name` | Required display name. |
| `status` | Owner-confirmed states: `active`, `suspended`, `archived`. Lifecycle policies are summarized in Section 21; storage, actor resolution and operational controls remain implementation design details. |
| `settings` | Do not put an unbounded `Mixed` object here. Organization-specific settings should have typed/versioned contracts or remain in an organization-scoped configuration model. |
| `createdBy`, timestamps | Attribution and normal timestamps; no credentials or secrets. |

**OWNER-CONFIRMED:** the MVP uses one active Organization and a controlled bootstrap performed only by an authorized operator. Do not create the Organization on a read request, public self-service registration, or an unauthenticated “first user wins” path. Bootstrap alone does not grant business permissions.

### Proposed Organization Bootstrap and Lifecycle

The control requirements below are **OWNER-CONFIRMED**; the exact technical procedure and operator identity are not implemented or specified by this design:

1. An authorized operator performs initial bootstrap after verifying the target environment and the specifically designated, already-provisioned first User. The operator's exact identity source and technical authority are still to be designed.
2. Create the single MVP Organization in `active` state and record the bootstrap actor and outcome in the Audit Log. The exact idempotency and partial-failure recovery mechanism remains a technical follow-up.
3. Link the first User by creating an active `OrganizationMembership`; membership establishes organizational affiliation only and does not grant business permissions.
4. Assign the first Enterprise Admin through a separate authorized provisioning mechanism with authority checks and Audit Log. The bootstrap operator does not automatically become Enterprise Admin or gain business-data access. Detailed role/grant configuration belongs to Stage 4.
5. Do not create a public self-service Organization bootstrap flow or infer Enterprise Admin from `admin`, `ceo`, or another legacy role.
6. Only authorized operators may change Organization lifecycle state. Preserve data when suspending or archiving; archived data/history/Audit Logs are not automatically deleted. Reactivation from Archived requires a controlled special process, authority checks and Audit Log.

**Technical follow-up, not a reversal of confirmed decisions:** specify operator identity/authentication, provisioning mechanism, audit event schema, idempotency/rollback and failure recovery, and state validation details. No bootstrap, account, grant or data change is performed in Stage 2A.

### Proposed `OrganizationMembership`

| Field | Proposed contract |
|---|---|
| `organizationId` | Required reference to Organization. |
| `userId` | Required reference to User. |
| `status` | Proposed active/suspended membership state. |
| `createdBy`, timestamps | Membership provenance. |
| Index | Unique `{ organizationId, userId }`; lookup index by `{ userId, status }`. Do not add a permanent unique active-membership-per-User database index that would block future multiple memberships. |

**OWNER-CONFIRMED:** in the MVP, each User has exactly one active OrganizationMembership; tenant switching is not available. Resolve Organization Context from the User's single active server-side membership; do not accept an Organization selection from the client. Missing, inactive, ambiguous or invalid membership fails closed. Keep the membership relation extensible to multiple memberships in a future phase; this does not authorize future switching now.

**OWNER-CONFIRMED:** preserve the legacy `User.role` field and do not automatically map `admin`, `ceo` or another legacy name to a new role. System Admin is platform-scoped with no implicit enterprise business-data access; Enterprise Admin is scoped to its own Organization. Membership does not grant business permissions. Detailed role/permission configuration belongs to Stage 4.

## 5. Department Data Model

**PROPOSED:** evolve the existing Department model with:

- Required immutable `organizationId` reference.
- Required `code`, unique within the Organization; different Organizations may reuse the same code.
- Required `name`; duplicate names within one Organization are allowed when codes differ.
- Optional `parentId` reference to Department in the same Organization.
- At most one primary Department manager: an active Employee in the same Organization.
- Existing description, location, budget/headcount and timestamps, subject to HR/Finance field policy.
- Deactivation sets the Department to Inactive; preserve Department data and Employee relationships.

### Hierarchy and integrity

- Root Department: no parent; child Department: parent belongs to the same Organization.
- Reject self-parenting and reject a proposed parent if walking that parent's ancestor chain reaches the Department being updated. Also detect malformed pre-existing cycles when reading/building a tree; do not recurse indefinitely.
- An inactive Department cannot be selected as a new parent. Parent and child must belong to the same Organization.
- A Department has at most one primary manager; the manager must be an active Employee in the same Organization. Deactivation does not automatically cascade to children.
- Department hierarchy is not Employee reporting hierarchy.
- Apply `organizationId` to every parent/manager/employee existence query; reject cross-Organization references even if the submitted ObjectId exists.
- Deactivation changes the Department to Inactive and preserves existing data and Employee links. Do not cascade deactivation to child Departments; handle each separately. Physical deletion and any historical-data purge are not authorized by this decision.
- Handling active Employees or existing children after deactivation (for example, whether to block new assignments while retaining current links) is an implementation rule to specify without deleting or moving existing data.

### Codes and duplicate names

- **OWNER-CONFIRMED:** Department code is mandatory and unique within each Organization; different Organizations may reuse the code. A compound unique index `{ organizationId, code }` is the proposed implementation.
- Normalization (trim/case folding) and code format are technical details to specify; no exact format was confirmed.
- Do not use a count-based generator or “find last and increment” without a concurrency-safe sequence.
- **OWNER-CONFIRMED:** Department names may be duplicated within one Organization when codes differ.
- Existing `code: unique` index must be inventoried and changed only through an approved, collision-checked migration.

## 6. Position Data Model

**PROPOSED:** add a Position master with:

| Field | Proposed contract |
|---|---|
| `organizationId` | Required Organization reference. |
| `name` | Required display name. |
| `code` | Required stable code; unique within Organization. |
| `description` | Optional description. |
| `status` | Active/inactive; do not hard-delete a referenced Position. |
| Audit fields / timestamps | Creator/updater and timestamps; no implicit permission values. |

**OWNER-CONFIRMED:** Position code is mandatory and unique within each Organization. Each Employee has one primary Position at a time in the MVP. Preserve the legacy `Employee.position` value; add `positionId` compatibility without automatically deleting or replacing the legacy field.

**PROPOSED compatibility sequence:** expose `positionId` while retaining the legacy string. Read the selected Position display name when present, otherwise preserve/show legacy text. New assignments use `positionId`; do not auto-delete or replace unresolved legacy values.

**OWNER-CONFIRMED history requirement:** preserve each appointment change with previous Position, new Position, effective start/end dates, actor and reason. A compatible history record is a proposed implementation shape; the Owner has not approved a specific schema or whether history is embedded or separately modeled. Position name uniqueness and non-primary/acting-position semantics remain unresolved.

## 7. Reporting Structure

Department hierarchy (`Department.parent`) groups departments. Reporting hierarchy (`Employee.manager`) links an employee to a direct manager. They are separate relationships and must not be inferred from each other.

**OWNER-CONFIRMED:** each Employee has one primary direct manager at a time. The manager may belong to a different Department but must be an active Employee in the same Organization. A direct manager is not necessarily the Department manager.

**OWNER-CONFIRMED validation:** prohibit self-management and reporting cycles; require the manager to be an active Employee in the same Organization. Require an effective start date and prevent overlapping primary-manager relationships. Backdated changes are allowed only through controlled authorization and Audit Log.

**OWNER-CONFIRMED history requirement:** preserve previous manager, new manager, effective dates, actor and reason. The history schema, date precision/time zone, controlled backdating permission/grant and audit event contract are technical implementation details. No history model was found in current source.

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

`company` in the current Catalog is not proven to mean an Organization boundary. **OWNER-CONFIRMED DESIGN REQUIREMENT:** use explicit data scopes `organization`, `department`, `self`, and `assigned`; scope grants are always composed with the mandatory server-derived Organization filter. Do not silently widen or reinterpret existing `company` or legacy `own` grants; map/rename them only through an approved catalog review and tests.

## 9. Permission Mapping

Current permission gate uses prefix mapping, derives actions from HTTP method/path, and denies unmapped resources/actions. The current Catalog has no Organization, Department, Position, or reporting resource and does not map `/departments`.

**PROPOSED Catalog resources** (names/actions are design candidates; review before adding):

| Resource | Candidate actions | Candidate scopes | Field protection |
|---|---|---|---|
| `organization.organization` | `read`, `update` | `organization` | Allowlist public organization profile fields; never allow writing `_id`, `organizationId`, membership, system security or secret fields. |
| `organization.department` | `read`, `create`, `update`, `delete`, `assign` | `organization`, `department` | Allowlist name/code/description/status and approved organizational fields; protect parent/manager references and budget as policy requires. |
| `organization.position` | `read`, `create`, `update`, `delete` | `organization` | Allowlist name/code/description/status; position IDs are not permission grants. |
| `organization.reporting` | `read`, `assign` | `organization`, `department`, `self`, `assigned` as approved | Only expose approved Employee identity/manager fields; protect HR/PII fields. |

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

System Admin is for platform operations and has no implicit Organization data scope. Enterprise Admin is organization-scoped and must not receive cross-Organization access. The Owner has confirmed the separation and constrained/audited break-glass principles; exact role names, assignment mechanism, organization-administration grants, audit-reader grants and whether/how a break-glass workflow is enabled remain **OWNER FOLLOW-UP**. Any break-glass workflow must never bypass the Organization boundary. Do not infer that existing `admin` or `ceo` grants already implement this model.

AI Agent authorization is not implemented here. Any future Agent must use the authenticated user's resolved Organization Context and the same resource/action/scope/field checks, with no system-level or cross-Organization bypass.

## 10. API Design

The public paths below are candidates for the design, not proof of mounted endpoints. Source verification found only the Department mount; exact current Department routes are marked **SOURCE VERIFIED**. All new Organization, Position and reporting routes remain **PROPOSED**. Candidate paths use the full public `/api/...` URL; their Catalog lookup prefixes are the corresponding `/api`-stripped paths listed in Section 9.

| Method / path | Status / purpose | Authorization / data rule |
|---|---|---|
| `GET /api/organizations/current` | **PROPOSED** — read current Organization profile | `organization.organization:read`; resolve current Organization from membership only. No client Organization selector. |
| `PATCH /api/organizations/current` | **PROPOSED** — update approved profile fields | `organization.organization:update`; reject Organization ID or security/membership fields from payload. No source route currently exists. |
| `POST /api/organizations` | **Not proposed as an ordinary API** — bootstrap is a controlled operation | No public registration or unrestricted Enterprise Admin create. Bootstrap mechanism and permission require Owner approval. |
| `GET /api/departments/stats` | **SOURCE VERIFIED** — Department statistics route | Current gate lookup `/departments`; no Catalog map, so fail-closed before route. Proposed target requires `organization.department:read` plus scoped aggregation. |
| `GET /api/departments` | **SOURCE VERIFIED** — list Departments | Current gate lookup `/departments`; no Catalog map, so fail-closed. Proposed target hard-filters by Organization before query/aggregation. |
| `GET /api/departments/:id` | **SOURCE VERIFIED** — read one Department | Current gate lookup `/departments`; no Catalog map, so fail-closed. Proposed target queries by `_id` and `organizationId`; allowlist populated references. |
| `POST /api/departments` | **SOURCE VERIFIED** — create Department | Current gate lookup `/departments`; no Catalog map, so fail-closed. Proposed target derives Organization Context server-side and validates same-Organization references. |
| `PUT /api/departments/:id` | **SOURCE VERIFIED** — update Department (the current router uses `PUT`, not `PATCH`) | Current gate lookup `/departments`; no Catalog map, so fail-closed. Proposed target prohibits scope changes and validates parent cycles. |
| `DELETE /api/departments/:id` | **SOURCE VERIFIED** — current delete route | Current controller behavior is not an archive contract. Proposed target must decide safe archive/inactivation and refuse unsafe deletion; lifecycle remains Owner decision. |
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
| Organization Context | **OWNER-CONFIRMED:** exactly one active membership per User in MVP; no tenant switching; fail closed if missing, ambiguous or inactive. Future multiple-membership extensibility does not authorize switching. |
| Organization ownership | Server-derived, immutable per request; client-supplied mismatch rejected. |
| Department name/code | Required code, unique within Organization; names may duplicate if codes differ. Exact code format and normalization are implementation details. |
| Department parent | Optional; same Organization; reject self/cycles; inactive Department cannot be selected as a new parent. Deactivation does not cascade. |
| Department manager / deactivation | At most one primary manager, active Employee in same Organization. Deactivate without deleting data or child Departments; define handling of current assignments without destructive reassignment. |
| Position | Required code, unique within Organization; same-Organization references; preserve legacy free-text; one primary Position per Employee at a time; retain appointment history. |
| Reporting manager | One primary direct manager at a time; active Employee in same Organization; cross-department permitted; reject self/cycles/overlap; retain effective-dated history with actor/reason. |
| Field / input shape | Validate allowed keys and nested values server-side; reject writable `_id`, `organizationId`, creator/audit fields, and unauthorized sensitive fields. |
| Pagination / hierarchy reads | Bound depth/size; handle malformed cycles and inaccessible refs without unbounded recursion or unscoped fallback. |

## 13. Security Considerations

1. **Default Deny:** add explicit mappings/resources/actions and reviewed grants. No `admin` shortcut or “temporarily allow all.”
2. **Organization Context:** derive from authenticated persisted membership; never trust body/query/header as the source of authority.
3. **Query isolation:** include `organizationId` in all database operations, including stats, `$lookup`, populate-backed reads, exports, files and background jobs. An `_id` alone is not an authorization filter.
4. **References:** reject cross-Organization Department/Employee/Position references on create, update and reassignment.
5. **Scope composition:** mandatory Organization filter AND one of the separately granted `organization`, `department`, `self`, or `assigned` data scopes. A broad role grant does not remove the Organization boundary.
6. **Field-level policy:** protect Employee PII, salary, Department budgets, settings and populated references; apply redaction to all response shapes, aggregates and exports.
7. **Admin separation:** System Admin has no implicit business-data grant; Enterprise Admin is constrained to its Organization and explicit grants. Any break-glass path must be separately authorized, constrained and audited, and must never bypass the Organization boundary; whether/how to enable one remains open, and none is enabled by this design. Audit Log reads require a separate permission.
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
7. Resolve duplicate values and then replace global uniqueness/index assumptions with approved compound indexes (for example Department `{ organizationId, code }`; Employee email/employee ID uniqueness also needs policy review). Existing globally unique indexes may constrain or conflict with future per-Organization uniqueness.
8. Validate record counts, same-Organization references, cycles, indexes, default-deny and cross-Organization negative cases before making Organization fields mandatory.
9. Rollback must restore both application version and data/index state. Current transaction topology/recovery readiness is not cleared by this design; don't rely on multi-document transactions without an approved capable topology or reviewed alternative.

## 15. Test Plan

No tests were run for Stage 2A; this is a proposed implementation acceptance plan.

### Unit tests

- Organization Context resolution: exactly one active membership succeeds; no, multiple, suspended membership and inactive Organization fail closed.
- A body/query/header `organizationId` cannot change context; mismatched input is rejected.
- Permission path/action mapping for every Organization/Department/Position/reporting endpoint; unmapped paths deny.
- Department mandatory per-Organization code uniqueness; duplicate names with differing codes; self-parent, descendant cycle, cross-Organization parent and inactive-parent rejection; non-cascading deactivation preserves data and Employee relationships.
- Position code uniqueness per Organization; compatible `positionId` assignment preserves legacy free-text; appointment history records prior/new Position, effective dates, actor and reason.
- Employee manager self-reference, manager-chain cycle, cross-Organization manager denial, cross-department valid assignment, one-primary constraint, overlap prevention and effective-dated history.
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

### Confirmed by Owner

- **OWNER CONFIRMED:** MVP serves one enterprise.
- **OWNER CONFIRMED:** future expansion to multiple tenants is required, but full multi-tenancy is not in this MVP.
- **OWNER CONFIRMED:** Organization is the data boundary from the start; unauthorized out-of-scope access is prohibited.
- **OWNER CONFIRMED:** System Admin and Enterprise Admin are distinct; neither receives system-wide business data access by assumption.
- **OWNER CONFIRMED:** a future AI Agent inherits the end user's permissions.
- Week 3 default-deny, Resource/Action/Scope, backend enforcement, field-level permission, Audit Log, Finance option B and HR option B remain in force. No decision here reverses or reopens those policies.

### Owner-confirmed requirements to carry into implementation

The eight groups in Section 25 are Owner-confirmed requirements, not implementation evidence: MVP membership/role boundary; controlled Organization bootstrap; Organization lifecycle; Department rules; Position rules/history; reporting rules/history; authorization/data-scope/audit; and backup/rollback/isolated-test gates. Their acceptance tests must be included in the Stage 2B plan.

### Open Owner decisions and technical design follow-ups

1. **Physical tenant-ready storage:** shared collections with `organizationId`, database-per-Organization, or staged topology. The logical boundary is confirmed; physical deployment topology is not.
2. **Role assignment details (Stage 4):** exact role classes, legacy alias conversions, grant values, where future assignments attach, and privileged-account provisioning. Preserve `User.role`; never infer permissions from labels.
3. **Bootstrap mechanics:** exact authorized operator identity/authentication, provisioning mechanism, audit schema, idempotency, partial-failure recovery and secure handling of the first Enterprise Admin assignment.
4. **Organization lifecycle mechanics:** lifecycle permission/operator identities, any dual control, audit schema, in-flight work/notification/integration handling, retention/legal holds, and recovery verification details. The confirmed lifecycle states and access/data safeguards are not open.
5. **Department implementation details:** code format/normalization, active-employee/child handling after non-cascading deactivation, behavior of existing assignments, and whether permitted record scopes include descendant departments. Uniqueness and core hierarchy/manager rules are confirmed.
6. **Position implementation details:** name uniqueness, acting/non-primary positions, history schema/precision, and behavior of deactivation while employees hold the position. Code uniqueness, one primary appointment, legacy preservation and history attributes are confirmed.
7. **Reporting implementation details:** history schema/date precision/time zone; controlled backdating permission, reason validation and audit contract. One primary direct manager, same-Organization active manager, cross-department allowance, cycle prevention and history attributes are confirmed.
8. **Authorization contract:** exact Resource/Action/Scope/Field catalog identifiers, grants and route mapping; audit-reader permissions; provisioning and any break-glass design. Default Deny, backend enforcement, Organization scoping and explicit admin boundaries remain mandatory.
9. **Migration and test gate:** source rollback, verified backup/isolated restore, test database/topology, fixtures, cleanup authority and test window. No migration/test writes are authorized by this design.

### Dependencies

- Week 3 readiness report: recovery, topology and test authorization prerequisites remain independently blocked/pending.
- Stage 3 Employee Management depends on Organization context, scoped Department/Position refs and approved lifecycle/field policy.
- Stage 4 Role Configuration must assign explicit grants for new resources; do not use role names to infer access.
- Stage 5 Approval Configuration depends on stable Organization, Employee, manager, role and audit identities.
- AI Agent work remains future work after actor-scoped authorization and audit are proven.

## 17. Implementation Plan for Stage 2B

This is a proposed sequence only. **Stage 2B has not been authorized or started.**

1. Owner authorizes Stage 2B implementation and test window separately; retain unresolved technical details as explicit design tasks.
2. Establish source rollback and isolated recovery/test environment. Reconfirm current DB topology, account/fixture cleanup and exact test window without using production.
3. Approve an organization ownership inventory across models/routes/services/background jobs and approve catalog Resource/Action/Scope/field definitions.
4. Implement Organization and Membership schemas plus controlled bootstrap and context middleware; require context for Organization-owned routes before wiring UI. Preserve `User.role`; first Enterprise Admin provisioning must be separate, authorized and audited.
5. Extend Department in place with Organization ownership, scoped query/reference validation, mandatory per-Organization code uniqueness, duplicate-name allowance, cycle-safe hierarchy, non-cascading deactivation and Catalog mapping.
6. Add Position schema/API and compatible Employee `positionId`; retain legacy free-text and preserve appointment history. Define the concrete history schema without destructive migration.
7. Implement one-primary-manager constraints and effective-dated manager history with controlled/audited backdating; do not implement full Employee Management lifecycle (Stage 3).
8. Add scoped API/UI behavior by reusing Department pages/OrgChart; keep System Admin/Enterprise Admin separation and no implicit data grants.
9. Run unit tests first, then authorized isolated API tests for allow/deny, cross-Organization IDOR, spoofed IDs, references, cycles, fields, lifecycle and audit; verify no side effects on denied requests.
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
| `ceo` | Enterprise Admin candidate is **not confirmed**; retain legacy business class until mapped | No default Organization scope; only explicitly granted existing scope | Deny new Organization resources | Existing valid, explicit grants only | System/platform administration and cross-Organization data by role name alone | Do not equate `ceo` to Enterprise Admin. Owner must approve identity, assignment and grant mapping in Stage 4. |
| `manager` | Department Manager candidate | Department/record scope only if an explicit grant and verified Employee/Department relationship permit it | No new grants; otherwise deny | Explicitly granted manager actions within approved scope | Cross-Organization access, unassigned departments, self-approval and sensitive fields unless separately approved | Functional alias maps to `department_manager`; this is not proof of an existing Role or Employee assignment. |
| `hr` | HR business class candidate | Only scope explicitly granted; do not convert legacy `company` into Organization scope | No new grants; otherwise deny | Explicitly granted HR actions/fields consistent with the confirmed HR policy | Payroll/salary/PII actions outside explicit field/action grants; cross-Organization access | HR Option B remains policy, not source evidence. Stage 4 must define grant and field mapping. |
| `accounting` | Accounting / Finance business class candidate | Only explicit approved Finance scope | No new grants; otherwise deny | Only explicit Finance actions; read does not imply create, pay, approve, export or execute | Payment writes, approval, self-approval, payroll and cross-Organization access unless separately granted | Do not provision persisted Accounting grants based on the name; preserve Finance Option B and Maker–Checker. |
| `sales` | Sales Employee candidate | `self`/`assigned` only if explicitly granted and record relationships are verified | No new grants; otherwise deny | Explicit Sales/CRM actions only | Company-wide or Organization-wide data, Finance/HR and cross-Organization access by role name | Functional alias maps to `sales_employee`; exact Role and assignments are NOT VERIFIED. |
| `payroll_operator` | Payroll-specific class candidate | No scope until Owner-approved Stage 4 policy | Deny new access | Only future explicit, validated actions | Approve/pay/export or sensitive payroll fields without separate grant; cross-Organization access | Present in the functional alias constant but not an enum in `User.role`; actual stored use NOT VERIFIED. |
| `user`, `employee` | Basic Employee/User candidate | No scope by default; any `self` scope must be explicitly granted and linked | Deny new Organization resources | Explicit self-service actions only if approved and granted | Department/company-wide data, HR sensitive fields, approvals and cross-Organization access | Both aliases map to `employee`; do not assume an Employee record or User–Employee link exists. |
| No confirmed legacy alias for Enterprise Admin | Enterprise Admin as a separate Organization-scoped class | One active Organization only, after explicit membership and grant | Default Deny until Stage 4 mapping and grants are approved | Only explicit Organization-scoped actions/fields | System administration and cross-Organization data; no implicit full access | Do not map `ceo` or another legacy value automatically; Owner defines assignment and grants in Stage 4. |
| Any other / unmapped value | Unmapped legacy role | None for new Organization resources | **Default Deny** | None until Owner-approved mapping and valid grant | All new Organization resources/actions and any scope inferred from role name | Do not rewrite unknown values during migration; inventory with a protected, authorized read-only process before Stage 4. |

Future relationship proposal: `User` remains the global identity; `OrganizationMembership` links that identity to an Organization; a future Role assignment links a principal to a Role and explicit grants. Whether assignment is global or membership-scoped is a Stage 4 Owner decision. System Admin and Enterprise Admin remain distinct; neither gets implicit business-data access. No User/Role data is changed in Stage 2A.

## 20. User and Membership Lifecycle

| Event | Organization Context | Authorization / Session behavior | Data and recovery |
|---|---|---|---|
| User is locked (`isActive=false`) while Organization is active | Do not resolve context for business requests after authentication rejects the User. | Current `protect` reloads the User and rejects inactive Users on each protected request; an existing JWT/local-storage token does not override this. | Membership remains unchanged. Reactivation does not create a grant or membership. |
| Membership is revoked or becomes inactive | Next request finds no eligible membership and fails closed before organization-owned data access. | Re-evaluate persisted membership; do not trust a previously cached permission/context. | Preserve business records and audit the membership change; restoration requires an explicit authorized action. |
| User has no or multiple active memberships in MVP | No valid context; deny organization-owned operations. | **OWNER-CONFIRMED MVP invariant:** exactly one active membership per User; no tenant switching. Ambiguity is an error, not a selection prompt or fallback. | Resolve through controlled membership administration; do not alter data scope automatically. |
| User changes Organization in a future release | Not supported in MVP. | Future transfer must be an authorized server-side revoke/assign workflow, with no arbitrary client selector; re-evaluate session/token after transfer. | Cross-Organization data ownership transfer, historical records and audit are separate Owner decisions. |
| Session or permission cache outlives a role/membership/org change | Resolve current persisted membership and Organization on every request; do not reuse cached context. | Current identity is reloaded and Role lookup is per request. Do not cache Organization Context or grants initially; future caching needs fresh version/revocation validation and fail-closed behavior. | Define TTL, revocation latency and invalidation acceptance before caching. |
| User is reactivated | Resolve current active membership and Organization afresh. | Reactivation of `isActive` alone restores no prior or new permissions; require valid membership and current explicit grants. | Retain history; no automatic role or membership recreation. |
| Organization becomes suspended/archived mid-session | A subsequent request denies ordinary business access; existing JWT is not an override. | Check Organization status for every request; long-running writes/jobs must revalidate at execution/commit boundaries. | In-flight operation race semantics and transaction strategy remain Owner follow-up. |

Current evidence: `protect` reloads User and checks `isActive`; the RBAC middleware loads Role by `req.user.role` for authorization. No OrganizationMembership or membership cache exists in the source checked. A request already in progress cannot be retroactively undone by a later revocation; high-risk multi-step operations need transaction/commit-time status checks and a documented concurrency policy before implementation.

## 21. Organization Lifecycle and State Transitions

The three lifecycle states and the access/data safeguards below are **OWNER-CONFIRMED**. They are design requirements only; current source does not implement Organization lifecycle enforcement. No System Admin, Enterprise Admin or other role receives lifecycle authority merely by its name. State-changing actors need a distinct authorized operator/permission and every transition must be audited.

| Current State | Action / Event | Next State | Authorized Actor | Access Behavior | Data Behavior | Audit Event | Recovery |
|---|---|---|---|---|---|---|---|
| Active | Normal operation | Active | User with current active membership and explicit grants | Enforce Resource/Action/Scope/Field grants and mandatory Organization scope | Read/write only within granted scope | Existing approved business audit policy with Organization context | Not applicable |
| Active | Suspend Organization | Suspended | Explicitly authorized lifecycle operator; no implicit System Admin/Enterprise Admin authority | Block ordinary business operations for all Users, including Enterprise Admin. System Admin may access only separately authorized platform/lifecycle metadata, never business data by role alone | Preserve all data. Stop or prevent ordinary business processing; revalidate Organization state for jobs, notifications and external integrations | Required state-change Audit Log with actor, reason and before/after state | Reactivate only through an authorized, audited transition |
| Active | Archive Organization (direct vs. suspend-first sequence requires implementation detail) | Archived only when the approved transition path is satisfied | Explicitly authorized lifecycle operator | Deny ordinary business operations; Enterprise Admin cannot bypass. System Admin has no implicit business-data access | Retain data and history for applicable audit/retention policy; no deletion or cascade is implied | Required state-change Audit Log with actor, reason and before/after state | Reactivation only through controlled special recovery, authority checks and Audit Log |
| Suspended | Reactivate Organization | Active | Explicitly authorized lifecycle operator | Restore ordinary access only after current status, membership and explicit grants are revalidated | Preserve data; resume work only after state checks | Required state-change Audit Log with actor, reason and before/after state | Revalidate memberships, grants, jobs and integrations before resuming |
| Suspended | Archive Organization | Archived | Explicitly authorized lifecycle operator | Ordinary business access remains denied | Preserve data and history; no physical delete | Required state-change Audit Log with actor, reason and before/after state | Controlled special recovery only |
| Archived | Ordinary request or attempted bypass | Archived | No business actor can override; recovery operator has no implied business access | Deny ordinary business operations. Enterprise Admin cannot bypass Archived. System Admin cannot access business data by status or role alone | Retain data/history according to approved policy; Archived is not deletion | Record denied attempts where logging policy permits; audit every lifecycle action | No ordinary recovery path |
| Archived | Controlled reactivation request | Active, only through special process | Explicitly authorized recovery/lifecycle operator with authority checks | Keep ordinary access denied until reactivation completes and current membership/grants are revalidated | Retain existing data/history; do not recreate or reset it | Required state-change Audit Log with actor, reason and before/after state | Special controlled and audited process; no automatic recovery |

**Owner Follow-up / technical design:** specify the lifecycle permission/resource and operator identity, any dual-control requirement, audit event schema/read policy, and whether state transitions require reason codes or additional preconditions. For Suspended/Archived organizations, define pause/cancel/retry semantics for in-flight and queued jobs, notifications already sent, and external integrations; current source has no verified Organization-aware dispatch controls. Define retention/legal-hold and recovery verification details. These open mechanics do not reopen the confirmed access, data-preservation, role-boundary, or audit requirements.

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

The following are **open Owner decisions or technical design follow-ups**. The eight requirements confirmed by Owner are recorded in Section 25 and are not listed as pending approval.

| Open issue | Feasible options / unresolved detail | Technical/security impact | Stage affected | Owner follow-up |
|---|---|---|---|---|
| Long-term database topology | Shared collections with Organization key; database-per-Organization; staged logical key then topology decision | Query/index blast radius, backup/restore, migrations and isolation guarantees | 2B and platform operations | Select target or define evidence gate for deferring topology |
| Canonical field/model registry | Persisted `organizationId` vs mapped naming; resolve duplicate model registrations (including `Event`) | Inconsistent filters or schemas may bypass shared scoping | 2B and migration | Approve physical naming and canonical model registry |
| Role placement and detailed grants | Keep `User.role` legacy; decide future role assignment principal/location and exact grants in Stage 4 | Role escalation, stale grants and privilege boundary | Stage 4, prerequisite contract in 2B | Define assignment and explicit grant policy; do not infer from names |
| Bootstrap implementation | Operator identity/authentication; provisioning mechanism; audit schema; idempotency and recovery | First-user takeover, stranded Organization, privilege elevation | 2B / Stage 4 | Specify authorized operator and safe, audited failure/recovery flow |
| Lifecycle implementation | Lifecycle permission/operator identity, optional dual control, audit schema, queued/in-flight work, retention and recovery checks | Residual side effects, unsafe recovery, audit/retention gaps | 2B / operations | Detail mechanisms while preserving confirmed state/access/data rules |
| Department operational edge cases | Code format/normalization; existing employee assignments and new assignment behavior after deactivation; descendant scope semantics | Index collisions, orphaned links, unexpected access expansion | 2B / Stage 3 | Specify implementation constraints without deleting/moving retained data |
| Position operational details | Name uniqueness, acting/non-primary positions, history schema and deactivation behavior | Ambiguous legacy mapping, incorrect current/history records | 2B / Stage 3 | Specify details without weakening confirmed code/primary/history requirements |
| Reporting history implementation | Effective-date precision/time zone; reason validation; controlled backdating permission and audit event | Overlapping manager records, incorrect approval chains or audit gaps | 2B / Stage 3 / Stage 5 | Specify implementation contract consistent with confirmed rules |
| Authorization and audit identifiers | Exact Resource/Action/Scope/Field catalog identifiers, route mappings, audit readers and any constrained break-glass workflow | Default-deny gaps, field leakage or emergency-access bypass | 2B / Stage 4 | Define explicit grants and separately authorized audit access |
| Shared/reference data ownership | Canonical Organization/system/shared ownership for each inventory row | Cross-Organization references, secrets leakage and report contamination | 2B plus phased modules | Approve ownership per model before exposing its routes |
| Revocation and in-flight consistency | Per-request recheck; commit-time recheck; version/lease strategy | Race between membership revocation and writes; Mongo topology dependency | 2B / test readiness | Define consistency guarantee and testable revocation latency |
| Migration and test prerequisites | Backup/isolated restore evidence, rollback, isolated topology, fixtures, cleanup authority and test window | Misassigned legacy records, partial migration or irreversible exposure | 2B / Stage 7 | Resolve readiness gates and authorize migration/test actions separately |

## 24. Acceptance Criteria for This Design and Future Tests

This is a test plan only; none of these tests were run in this documentation revision.

- Design acceptance: every organization-owned request obtains context from persisted active User/Membership/Organization state; no client-supplied organization key can choose scope.
- Authorization tests: missing/unknown role mapping, missing grant, wrong catalog version, missing/ambiguous/inactive membership and inactive Organization all deny by default; System Admin and Enterprise Admin have no implicit business-data bypass.
- CRUD matrix: read/list/detail/count, create, update/assign and delete/archive are scoped; create rejects spoofed `organizationId`/`organization_id`; update cannot transfer ownership; IDOR against another Organization returns no data and performs no mutation.
- Query-path tests: aggregation root and nested lookup/union pipelines, populate, bulk writes, counts, exports and raw access guardrails cannot cross Organization boundaries. Include every registered Organization-owned model and high-risk aggregate identified in the inventory.
- Lifecycle tests: Active/Suspended/Archived transitions enforce authorized actors, business-access blocking, data retention and Audit Log; jobs, notifications and integrations are revalidated; Archived reactivation follows controlled recovery.
- Session/revocation tests: lock User, revoke Membership, deactivate Organization and revoke grants between requests; the next request must use fresh persisted state and deny. Test concurrent in-flight writes against the separately approved consistency policy.
- Legacy role tests: preserve `User.role`; table mappings require approved explicit grants; names alone never grant; unknown role and `ceo`/`admin` ambiguity remain deny for new Organization resources.
- Audit tests: every approved lifecycle/membership/Department/Position/reporting mutation records actor, Organization, action, reason and before/after state with field redaction; audit read is separately authorized and any break-glass path is constrained, audited and cannot bypass Organization boundaries.

No DB, persisted User/Role data, API or external service was queried or changed for this design completion. Existing tests only cover selected default-deny/RBAC/field-helper behavior; Organization context, membership lifecycle, global data scoping, Organization state transitions and cross-Organization isolation have no verified test coverage in the inspected source.

## 25. Owner-Confirmed Decision Register (Documentation Sync)

The following requirements were confirmed by Owner for this design revision. They are policy/design acceptance criteria, **not evidence of implementation or permission grants**.

| # | Owner-confirmed group | Confirmed requirement | Implementation boundary / evidence needed |
|---:|---|---|---|
| 1 | Membership and legacy role boundary | MVP has exactly one active OrganizationMembership per User and no tenant switching; keep future multiple-membership extensibility. Preserve current `User.role` meaning. Membership alone grants no business permissions. System Admin and Enterprise Admin remain distinct and scoped; detailed role assignment belongs to Stage 4. | Resolve Organization from persisted membership; fail closed for absent/ambiguous/inactive context. Do not equate `admin`, `ceo` or other legacy labels with full access. |
| 2 | Controlled Organization bootstrap | Authorized operator only; no public self-service bootstrap. Link the first pre-provisioned User, and set up the first Enterprise Admin separately through authorized provisioning with authority checks and Audit Log. Bootstrap operator receives no implicit administrator or business-data access. | Specify operator identity, provisioning and partial-failure recovery; verify every grant explicitly. No bootstrap/data changes in Stage 2A. |
| 3 | Organization lifecycle | Active permits only current explicit grants. Suspended blocks ordinary business operations but preserves data. Archived blocks ordinary operations, preserves records/history for audit policy and is not deletion. No implicit Enterprise Admin or System Admin business-data bypass. Reactivation from Archived requires controlled special recovery, authority checks and Audit Log. | Check synchronous APIs and revalidate jobs/notifications/integrations; define execution/queue details. Audit every state change. |
| 4 | Department rules | Code mandatory and unique per Organization; names may duplicate if codes differ. Parent/child same Organization; reject self-parent/cycles; inactive Department cannot be selected as a new parent. One primary Department manager, active Employee in same Organization. Deactivate without data deletion or cascading to children. | Build scoped validation and safe non-cascading lifecycle handling; preserve existing Employee links/data. Exact code normalization and post-deactivation assignment behavior remain technical details. |
| 5 | Position and appointment history | Code mandatory and unique per Organization. One primary Position per Employee at a time. Keep legacy `Employee.position` compatible; do not automatically delete or replace it. Preserve appointment history: previous/new Position, effective dates, actor and reason. | Add compatible reference/history design; do not run migration or discard unmatched free text. Exact history schema and Position name/acting-position policy remain open. |
| 6 | Reporting relationship and history | One primary direct manager at a time; active Employee in same Organization; cross-department manager allowed. Prevent self-management/cycles. Preserve history with effective dates, actor and reason. Backdating only with controlled authorization and Audit Log. | Enforce non-overlap and validate each chain; specify history precision, backdating permission, reason validation and audit contract. |
| 7 | Authorization and data isolation | Server-derived Organization Context; never trust client `organization_id`/`organizationId`. Shared global enforcement, not controller-by-controller convention. Default Deny, backend enforcement, Resource/Action/Scope, Data Scope, Field-level Permission and Audit Log. Audit Log reads separately authorized; break-glass constrained/audited with no cross-Organization bypass. | Test CRUD, aggregations, populate, bulk/raw paths and background work. Grant exact scopes (`organization`, `department`, `self`, `assigned`) explicitly; no admin-name bypass. |
| 8 | Migration, rollback and test gate | Before migrations: verified backup and isolated restore, rollback plan, and comprehensive testing in an isolated environment. Stage 2B requires separate explicit authorization. | Do not seed, migrate, write data or run side-effect tests until prerequisites and exact scope are approved. Preserve test/restore evidence. |

**WEEK 4 – STAGE 2A: DESIGN UPDATED WITH OWNER-CONFIRMED DECISIONS – READY FOR OWNER REVIEW**
**WEEK 4 – STAGE 2B: NOT STARTED – NOT AUTHORIZED**
