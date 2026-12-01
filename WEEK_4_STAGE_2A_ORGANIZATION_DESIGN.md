# WEEK 4 — STAGE 2A: ORGANIZATION STRUCTURE — TECHNICAL DESIGN

**Date:** 2026-12-01  
**Status:** Stage 2A design revision complete; awaiting final Owner review; Stage 2B implementation NOT STARTED  
**Authority:** Owner-confirmed MVP/tenant direction below is recorded as a decision. Model/API details are proposals until Owner approves Stage 2B.  
**Scope:** source and document inspection plus design only. No source, configuration, or database was changed; no API, seed, migration, workflow, or external integration was run.

**Revision note (2026-12-01):** clarified mounted API prefixes versus the path seen by the global authorization gate; revised the OrganizationMembership proposal and added a controlled Organization bootstrap/lifecycle proposal. These points remain proposals pending Owner confirmation.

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
| `status` | Proposed `active` / `suspended` / `archived`; lifecycle behavior is **OWNER DECISION REQUIRED**. |
| `settings` | Do not put an unbounded `Mixed` object here. Organization-specific settings should have typed/versioned contracts or remain in an organization-scoped configuration model. |
| `createdBy`, timestamps | Attribution and normal timestamps; no credentials or secrets. |

**PROPOSED:** exactly one active Organization is provisioned for the MVP by a controlled, one-time installation/bootstrap operation. Do not create the Organization on a read request, public registration, or an unauthenticated “first user wins” path. An ordinary Enterprise Admin may update permitted organization profile fields only after receiving an explicit grant; this design does not create that grant.

### Proposed Organization Bootstrap and Lifecycle

This is a proposed controlled process, not an existing API or approved operating procedure:

1. An Owner-authorized deployment operator runs a one-time bootstrap after verifying the target environment and the intended initial User. Do not expose public self-registration, accept an arbitrary client-supplied Organization ID, or use a “first request wins” rule.
2. Create the single MVP Organization with its approved code/name and `active` status. Make the bootstrap idempotent or fail explicitly if an Organization or bootstrap record already exists; record the operator and outcome in the approved audit trail.
3. Link the specifically designated, already-provisioned User by creating one active `OrganizationMembership`. Verify the User identity through the separately approved account-provisioning process; do not create or elevate an account implicitly.
4. Establish the first Enterprise Admin only through an explicit, reviewed role/grant operation under Stage 4. Stage 2A does not define a new meaning for `User.role`, assume that `admin` or `ceo` means Enterprise Admin, or grant business-data access by membership alone. Until Stage 4 defines and authorizes this assignment, bootstrap must not silently confer administrator permissions.
5. Verify the Organization, membership and separately assigned administrator grant, then write an audit event. Any failed or partial bootstrap must stop safely and require an authorized recovery procedure; never fall back to unscoped access.
6. If the Organization is suspended, deny normal Organization-scoped requests and fail Organization Context resolution closed. If archived, retain referenced business records and audit history; do not physically cascade-delete them. Reactivation or archival recovery requires a distinct, audited, Owner-approved operation. System Admin status alone does not grant business-data access.

The bootstrap operator/identity, audit event contract, partial-failure recovery, first administrator grant, and suspension/archive/reactivation behavior remain **OWNER DECISION REQUIRED**. No bootstrap, account, grant or data change is performed in Stage 2A.

### Proposed `OrganizationMembership`

| Field | Proposed contract |
|---|---|
| `organizationId` | Required reference to Organization. |
| `userId` | Required reference to User. |
| `status` | Proposed active/suspended membership state. |
| `createdBy`, timestamps | Membership provenance. |
| Index | Unique `{ organizationId, userId }`; lookup index by `{ userId, status }`. Do not add a permanent unique active-membership-per-User database index that would block future multiple memberships. |

**PROPOSED for Owner confirmation:** in the MVP, each User belongs to exactly one active Organization, and tenant switching is not available. Resolve the Organization Context from that User's single active server-side membership; do not accept an Organization selection from the client. Enforce the MVP cardinality as an application invariant (no membership or more than one active membership fails closed), while the unique `{ organizationId, userId }` pair permits additional memberships in a future, separately approved multi-tenant phase. This is not a decision to implement future switching now.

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
- Proposed safe behavior: refuse deactivation if active Employees or active child Departments remain; require reassignment/child handling first. Whether inactive historical references permit archival is an **OWNER DECISION REQUIRED**.

### Codes and duplicate names

- **PROPOSED:** Department code is unique within an Organization, not globally across all future Organizations. Use normalized uppercase/trimmed values and a compound unique index `{ organizationId, code }`.
- Do not use a count-based generator or “find last and increment” without a concurrency-safe sequence.
- Whether Department names must be unique organization-wide or only among siblings is **OWNER DECISION REQUIRED**. Recommendation for review: case-insensitive uniqueness among siblings, with a separate stable unique code per Organization.
- Existing `code: unique` index must be inventoried and changed only through an approved, collision-checked migration.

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

Position name uniqueness (organization-wide versus another grouping), whether an Employee can hold multiple concurrent positions, and whether position changes need effective dates are **OWNER DECISION REQUIRED**.

## 7. Reporting Structure

Department hierarchy (`Department.parent`) groups departments. Reporting hierarchy (`Employee.manager`) links an employee to a direct manager. They are separate relationships and must not be inferred from each other.

**PROPOSED default data shape:** retain one primary direct manager per Employee using the existing manager reference; do not introduce multiple reporting lines or dotted-line managers without Owner approval. A direct manager is not necessarily the Department manager.

**PROPOSED validation:** no employee may manage themself; manager must be an active Employee in the same Organization; reject any assignment whose manager chain reaches the employee. Do not assume manager must belong to the same Department—cross-department and matrix-reporting rules are **OWNER DECISION REQUIRED**.

**PROPOSED history:** retain effective-dated reporting assignment history (old manager, new manager, effective time, actor, reason) if audit/HR needs historical reporting relationships. Whether this is required for MVP, what reason is mandatory, and whether backdated changes are allowed are **OWNER DECISION REQUIRED**. No history model was found in current source.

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

System Admin is for platform operations and has no implicit Organization data scope. Enterprise Admin is organization-scoped and must not receive cross-Organization access. The Owner has confirmed the separation principle; exact role names, assignment mechanism, organization administration grants, and any break-glass path remain **OWNER DECISION REQUIRED**. Do not infer that existing `admin` or `ceo` grants already implement this model.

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
| Organization Context | **MVP proposal for Owner confirmation:** exactly one active membership per User; no tenant switching; fail closed if missing, ambiguous or inactive. |
| Organization ownership | Server-derived, immutable per request; client-supplied mismatch rejected. |
| Department name/code | Trim/normalize; required name; code policy and uniqueness scope require Owner confirmation. Compound uniqueness should include `organizationId`. |
| Department parent | Optional; exists, active if policy requires, same Organization; not self; no descendant cycle. |
| Department manager | Employee exists and same Organization; active/eligibility and cross-department policy require Owner confirmation. |
| Department archive | Preserve history; do not physically delete referenced Department; report active Employee/subdepartment references. |
| Position | Required name and stable normalized code; status enum; same Organization; preserve referenced/inactive positions. Uniqueness grouping requires Owner confirmation. |
| Employee Position assignment | `positionId` references active Position in same Organization; retain legacy free text through migration. |
| Reporting manager | No self-reference; same Organization; active manager if confirmed; reject cycle; one primary manager is a proposal, not Owner policy. |
| Field / input shape | Validate allowed keys and nested values server-side; reject writable `_id`, `organizationId`, creator/audit fields, and unauthorized sensitive fields. |
| Pagination / hierarchy reads | Bound depth/size; handle malformed cycles and inaccessible refs without unbounded recursion or unscoped fallback. |

## 13. Security Considerations

1. **Default Deny:** add explicit mappings/resources/actions and reviewed grants. No `admin` shortcut or “temporarily allow all.”
2. **Organization Context:** derive from authenticated persisted membership; never trust body/query/header as the source of authority.
3. **Query isolation:** include `organizationId` in all database operations, including stats, `$lookup`, populate-backed reads, exports, files and background jobs. An `_id` alone is not an authorization filter.
4. **References:** reject cross-Organization Department/Employee/Position references on create, update and reassignment.
5. **Scope composition:** mandatory Organization filter AND (own/department/other approved record scope). A broad role grant does not remove the Organization boundary.
6. **Field-level policy:** protect Employee PII, salary, Department budgets, settings and populated references; apply redaction to all response shapes, aggregates and exports.
7. **Admin separation:** System Admin has no implicit business-data grant; Enterprise Admin is constrained to its Organization. Break-glass needs a distinct approved policy, reason, time limit and audit event; none is enabled by this design.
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

### Confirmed by Owner

- **OWNER CONFIRMED:** MVP serves one enterprise.
- **OWNER CONFIRMED:** future expansion to multiple tenants is required, but full multi-tenancy is not in this MVP.
- **OWNER CONFIRMED:** Organization is the data boundary from the start; unauthorized out-of-scope access is prohibited.
- **OWNER CONFIRMED:** System Admin and Enterprise Admin are distinct; neither receives system-wide business data access by assumption.
- **OWNER CONFIRMED:** a future AI Agent inherits the end user's permissions.
- Week 3 default-deny, Resource/Action/Scope, backend enforcement, field-level permission, Audit Log, Finance option B and HR option B remain in force. No decision here reverses or reopens those policies.

### Owner decision required before implementation

1. **Physical tenant-ready storage:** approve the MVP logical Organization key and whether the intended expansion path is shared collections with `organizationId`, database-per-tenant, or a staged choice. The proposal above favors `organizationId` fields but does not choose final deployment topology.
2. **Membership and role semantics (proposal awaiting confirmation):** confirm one active Organization per User in MVP and no tenant switching; confirm future multi-membership compatibility; preserve current `User.role` meaning; detailed role assignment belongs to Stage 4. Decide how Enterprise Admin is defined and how it relates to existing `ceo` without assuming they are equivalent.
3. **Organization bootstrap/lifecycle (proposal awaiting confirmation):** approve bootstrap operator and identity verification; initial Organization creation; first User membership; how the first Enterprise Admin is explicitly granted under Stage 4; idempotency/recovery and audit; suspend/archive/reactivation behavior and retained data.
4. **Department policy:** Department code format; name uniqueness organization-wide vs sibling-only; whether a parent must be active; whether an admin scope includes child departments; manager eligibility; archive behavior when historical Employees reference it.
5. **Position policy:** name/code uniqueness, multiple/acting positions, assignment effective dates, and behavior when a Position is deactivated while Employees are assigned.
6. **Reporting policy:** one primary manager vs multiple lines; cross-department manager eligibility; whether Employee reporting history is required; effective dating/backdating and mandatory reason.
7. **Authorization contract:** approve the candidate `organization.*` resource names/actions/scopes/fields, audit events/readers and any provisioning/break-glass path. Do not provision grants in Stage 2A.
8. **Migration/test gate:** separately authorize Stage 2B implementation, isolated DB/fixtures and test window after source rollback and backup/restore prerequisites are resolved.

### Dependencies

- Week 3 readiness report: recovery, topology and test authorization prerequisites remain independently blocked/pending.
- Stage 3 Employee Management depends on Organization context, scoped Department/Position refs and approved lifecycle/field policy.
- Stage 4 Role Configuration must assign explicit grants for new resources; do not use role names to infer access.
- Stage 5 Approval Configuration depends on stable Organization, Employee, manager, role and audit identities.
- AI Agent work remains future work after actor-scoped authorization and audit are proven.

## 17. Implementation Plan for Stage 2B

This is a proposed sequence only. **Stage 2B has not been authorized or started.**

1. Owner reviews and resolves the decisions above; verify Stage 2B implementation and test authorization separately.
2. Establish source rollback and isolated recovery/test environment. Reconfirm current DB topology, account/fixture cleanup and exact test window without using production.
3. Approve an organization ownership inventory across models/routes/services/background jobs and approve catalog Resource/Action/Scope/field definitions.
4. Implement Organization and Membership schemas plus secure bootstrap and context middleware; require context for Organization-owned routes before wiring UI.
5. Extend Department in place with Organization ownership, scoped query/reference validation, duplicate policy, cycle-safe parent updates, archive behavior and Catalog mapping.
6. Add Position schema/API and compatible Employee `positionId`; retain legacy free-text position and produce migration/reconciliation tooling only after its separate authorization.
7. Add reporting assignment validation/history only to the extent Owner decisions approve; do not implement full Employee Management lifecycle (Stage 3).
8. Add scoped API/UI behavior by reusing Department pages/OrgChart; keep System Admin/Enterprise Admin separation and no implicit data grants.
9. Run unit tests first, then authorized isolated API tests for allow/deny, cross-Organization IDOR, references, cycles, fields and audit; verify no side effects on denied requests.
10. Update acceptance evidence and handover. Stage 2 is complete only after Stage 2B has its own approved acceptance; this design report alone does not close it.

**This Stage 2A design revision is complete and awaits final Owner review. Stage 2B remains NOT STARTED.**
