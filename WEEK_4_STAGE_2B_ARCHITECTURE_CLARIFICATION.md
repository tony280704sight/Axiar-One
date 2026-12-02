# Axiar One — Week 4 Stage 2B Architecture Clarification

**Status:** Task 0.1–0.4 static clarification completed — awaiting Owner review.  
**Stage 2A:** OWNER ACCEPTED.  
**Stage 2B:** NOT STARTED – NOT AUTHORIZED.  
**Authority:** The eight Owner-confirmed groups in [`ARCHITECTURE_DECISIONS.md`](ARCHITECTURE_DECISIONS.md), AX-DEC-17, remain unchanged and authoritative.

## 1. Executive Summary

This report supplements, and does not replace, [`WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md`](WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md). It clarifies database topology and Membership indexes, current Resource/Action/Scope behavior, API rollout readiness, and Membership-revocation consistency using the source currently open in the local workspace.

**Key conclusions:**

- Local source is available, but this checkout has no resolvable `HEAD` commit. Its identity is **LOCAL SOURCE – COMMIT IDENTITY UNVERIFIED**. Do not interpret that as evidence that the source is incorrect.
- The application uses one default Mongoose connection from `MONGODB_URI`. This does not identify the active deployment topology. The development Compose file describes one MongoDB service without replica-set configuration; this is not evidence about the deployed database.
- No Organization/OrganizationMembership schema, Organization Context middleware or shared Organization query boundary was found in the inspected source. One integration UI form has a field named `tenantId`; it is not a server-side membership or data-isolation mechanism.
- The existing `company` permission scope is not an Organization boundary. Current `own`, `assigned` and `department` helpers have resource-specific semantics and do not provide universal Stage 2A `self` or `organization` scopes.
- Static inventory found 85 mounted router groups and 939 method-handler declarations across 86 route files. The disjoint router-mount partition is 19 direct Catalog base mappings + 65 unmapped non-exempt mounts denied by the global gate + 1 `/api/auth` exception mount passed to route-level handling. The 20th Catalog key, `/auth/users`, is nested under that auth mount and is not another mount. Of the 19 directly mapped groups, 9 are non-grantable or have blocked actions in the current Catalog. Mapped does not mean safe or actually granted.
- No Membership revocation mechanism exists. A pre-write check alone has a race. A transaction alone does not serialize a business write against a Membership revocation unless both contend on a shared fence or another approved serialization mechanism.
- No database was accessed; no API, migration, seed, test, scheduler or external workflow was run. No source, configuration or database file was changed.

The technical recommendations below are proposals and implementation prerequisites. They do not amend AX-DEC-17 or authorize Stage 2B.

## 2. Current Local Source Baseline

### Workspace and Git identity

| Item | Observed value |
|---|---|
| Current working directory | `C:\Users\Admin\Downloads\Axiar-One-main` |
| Project/source root | `C:\Users\Admin\Downloads\Axiar-One-main\Axiar-One-main` |
| Git worktree root | `C:\Users\Admin\Downloads\Axiar-One-main\Axiar-One-main` |
| Branch | `master` |
| HEAD | No resolvable commit (`git rev-parse HEAD` failed because the branch has no commit). |
| Working tree | `git status --short` reports project paths as untracked. There is no committed baseline against which to compute a source diff. |
| Source identity | **LOCAL SOURCE – COMMIT IDENTITY UNVERIFIED** |

This is a local-source identity limitation, not a finding that the source is invalid. The working tree state also means the exact pre-task provenance of files cannot be established from Git history.

### Evidence and limits

Reviewed local source areas include `server/index.js`, `server/routes/`, `server/controllers/`, `server/middleware/`, `server/security/`, `server/services/`, `server/models/`, `src/models/`, selected `src/pages/` and `tests/`. Existing Stage 2A design and Stage 2B execution-breakdown documentation were cross-checked. No environment files, secret values or live database contents are included in this report.

This was a static code/document review. It does not prove which files are imported in a deployed build, what database collections/indexes exist, whether runtime grants are present, whether a particular route is reachable through other infrastructure, or whether the local configuration is used in production.

## 3. MongoDB Topology and Membership Indexes

### 3.1 Topology evidence

| Evidence | Finding | What it does not prove |
|---|---|---|
| [`src/services/database.js`](../../src/services/database.js) | `connectDB()` requires `MONGODB_URI` and calls `mongoose.connect()` on the default Mongoose connection. | The URI, database name, cluster members, replica set, shard topology, read/write concerns or production configuration were not inspected or connected to. |
| [`server/index.js`](../../server/index.js) | Server startup calls `connectDB()` before serving the application. | No runtime startup or deployment was performed. |
| [`docker/docker-compose.dev.yml`](../../docker/docker-compose.dev.yml) | Development Compose defines one MongoDB service and no replica-set setup. | This is local development configuration only; it is not proof of deployed topology or database contents. |
| [`server/controllers/stockMovement.controller.js`](../../server/controllers/stockMovement.controller.js) | `createStockMovement` starts a session transaction and commits/aborts around Product and StockMovement writes. | This unrelated legacy path does not prove transaction support in the current environment and is not a Membership/revocation design. |
| [`scripts/backup.ps1`](../../scripts/backup.ps1), [`docker/backup-script.sh`](../../docker/backup-script.sh) | Static inspection found `mongodump` backup invocations. | No `mongorestore` or restore-verification workflow was found in the inspected scripts. The PowerShell script can package environment files; archive contents may therefore contain secrets and were not opened. Backup existence is not restore evidence. |

### 3.2 Shared database versus database-per-Organization

**Current status: NEEDS OWNER DECISION / RUNTIME EVIDENCE.** The source does not establish either topology, and no database was queried.

| Option | Benefits | Costs and risks for this codebase |
|---|---|---|
| Shared database and collections with mandatory `organizationId` | Fits the current single default Mongoose connection; a logical boundary can be enforced in every query and same-Organization reference. Easier common reporting and migration orchestration. | Any query omission, aggregate, export, populate, file or job can cross the boundary. All indexes and natural uniqueness rules must include the Organization key where applicable. Existing global unique constraints may conflict with per-Organization business values. |
| Database-per-Organization | Physical separation can limit some cross-Organization query errors. | Current source uses a single default connection and does not show Organization-to-connection/model resolution, connection lifecycle, per-Organization migrations, backups, job dispatch, or cross-database identity handling. It is not a drop-in database configuration change. |
| Hybrid / sharded / other topology | Potential scaling or operational benefits. | No source or runtime evidence supports choosing or safely operating one here; adds routing and recovery complexity. |

**Recommendation:** retain the Owner-confirmed logical Organization boundary and defer the physical topology choice until the Owner and infrastructure evidence establish deployment, backup/restore and migration constraints. Do not claim that a shared database or database-per-Organization has already been selected.

### 3.3 Membership and index status

No OrganizationMembership model or Membership index exists in the inspected application source. No deployed index state was inspected.

The existing Stage 2A design proposes:

- Required `organizationId` and `userId` references plus Membership status.
- Unique compound `{ organizationId, userId }`.
- Lookup index `{ userId, status }`.
- MVP rule: one active Organization Membership per User, with no tenant switching; preserve future extensibility. Stage 2A explicitly cautions against silently imposing a permanent unique active-membership-per-User constraint that would foreclose future multiple memberships.

These are design proposals/constraints, not implemented schema or physical indexes. No deployed index state was inspected. The MVP active-membership invariant is a technical design blocker before Batch 1; it is distinct from the separate revocation/write-serialization fence.

#### Candidate invariant mechanisms (not selected)

| Candidate | How it enforces one active Membership per User | Advantages | Constraints / unresolved points |
|---|---|---|---|
| **A. Partial unique index** | On a shared Membership collection, unique `{ userId: 1 }` with a partial filter for `status: 'active'`; retain `{ organizationId: 1, userId: 1 }` uniqueness if one canonical row per Organization/User is intended. | Database-enforced under concurrent inserts/updates; duplicate-key conflict can fail closed without granting access. | Requires checking actual deployment topology and shard key: unique indexes on a sharded collection have shard-key restrictions. Rejoin/history semantics must be defined; status transition and duplicate-key recovery must be tested. The active-only index is a persistent data-model constraint and needs explicit Owner approval against the extensibility caveat. |
| **B. Active Membership pointer on User** | Atomic conditional update of a User-level active Membership/Organization reference; Membership activation succeeds only if the pointer is unset or matches the approved state. | Contention on one User document can serialize competing activation attempts without relying on a partial unique index over Membership. | Couples identity and organization membership, requires pointer consistency/reconciliation, and may not fit multiple-membership evolution. Every mutation path must update pointer and Membership safely; cross-document atomicity/recovery still needs design. |
| **C. Dedicated invariant registry / guard document** | One authoritative per-User guard/registry document stores the active Membership identity/version; activation and revocation conditionally update that shared document. | Explicit coordination point; can also carry a revocation generation/fence. | Adds a second source of truth or authority record, contention and recovery/reconciliation complexity; all writers must use it. If changes span documents, atomicity depends on supported transaction topology or a carefully specified state machine. |
| **D. Transaction alone** | Read active Membership and create/update a different Membership record in a transaction. | No separate guard mechanism. | **Does not by itself enforce the invariant under write skew** if concurrent activations do not conflict on the same unique key/document. Not sufficient as a concurrency guarantee. |

**Technical recommendation for Owner consideration:** prefer a partial unique index only if a shared, unsharded-compatible Membership collection is confirmed and the Owner accepts the durable one-active-per-User constraint; otherwise compare the User-pointer and guard-document approaches. Do not select solely on local Compose configuration. For all candidates, define whether reactivation reuses the same Membership row or creates a new one, preserve historical lifecycle evidence, and specify a deterministic fail-closed response to conflicts. The revocation fence is a related but distinct requirement and must not be inferred to exist merely because an invariant guard exists.

Index creation requires an authorized migration/backup plan, a dry-run duplicate scan and recovery procedure. No migration or database operation was run.

Existing schema-level global uniqueness is also relevant to migration: [`server/models/Department.js`](../../server/models/Department.js) declares Department code unique, and [`server/models/Employee.js`](../../server/models/Employee.js) declares Employee email and employee ID unique. [`src/models/User.js`](../../src/models/User.js) declares User-level unique values. These are schema declarations, not proof of deployed index state. Before assigning those business records to Organizations, confirm which uniqueness rules remain global and which, if any, become Organization-scoped; do not drop or rewrite indexes without an approved migration and duplicate-data reconciliation.

## 4. Permission Scope Compatibility

Evidence: [`server/security/permissionCatalog.js`](../../server/security/permissionCatalog.js), [`server/middleware/rbac.middleware.js`](../../server/middleware/rbac.middleware.js), [`server/middleware/auth.middleware.js`](../../server/middleware/auth.middleware.js).

| Stage 2A concept | Existing source behavior | Compatibility conclusion |
|---|---|---|
| `organization` | No Organization scope or server-derived Organization Context was found in the Catalog/middleware. | **Missing.** Must be introduced as an explicit boundary; never derive it from request input. |
| `company` | CRM helper maps it to `{}`; HR helper maps it to `{}`; Department helper sets the scope to `null`. Some authorization paths retain the scope label but do not turn it into a record predicate. | **Not equivalent to Organization.** In reviewed handlers it can mean unbounded collection access. Keep it unchanged until a separately reviewed Catalog migration. |
| `department` | Resolves the actor’s direct Department; HR helper queries Employees with that exact Department. | **Partial.** No Organization predicate or Department-tree expansion was found. |
| `own` | CRM helper uses `createdBy`; HR self-scope resolves Employee linked to User. | **Resource-specific.** Not universally equivalent to Stage 2A `self`. |
| `assigned` | CRM helper uses `assignedTo`; not every route/model was shown to consume this helper. | **Partial.** Must be defined and tested per resource/action. |
| Default deny | Global `/api` authorization maps prefixes/actions and denies unmapped paths or unavailable actions, with `/auth` and `/health` pass-through exceptions to route-level checks. | **Existing control, not complete Organization isolation.** Preserve it; do not broaden as a rollout workaround. |
| Field permissions | `requirePermission` uses Catalog scopes/allowed fields and selected response filtering. | **Partial.** Selected unit tests exist; complete response, aggregate, export, populate and nested-field coverage across all routes is unverified. |

**Required invariant:** every Organization-owned request must have a valid server-resolved Organization Context, explicit Resource/Action/Scope/Field authorization, and an Organization predicate in all reads/writes. The Organization predicate must be combined with—not replaced by—`own`, `assigned`, `department` or a future narrower scope.

## 5. API Rollout Readiness

The full route-by-route inventory is in [`ORGANIZATION_API_ROLLOUT_INVENTORY.md`](ORGANIZATION_API_ROLLOUT_INVENTORY.md). Summary:

| Static measure | Count | Interpretation |
|---|---:|---|
| `server/routes/*.js` files | 86 | Includes one unmounted route file. |
| Mounted router groups | 85 | Verified from `server/index.js`. |
| Static method-handler declarations | 939 total | 936 in mounted routers; 3 in unmounted `n8n-call-logging.routes.js`. |
| Catalog path keys | 20 | `/auth/users` is nested under `/api/auth`, not a separate mount. |
| Mounted prefixes with Catalog mappings | 19 | A mapping does not prove a grant, safe action, correct data scope or runtime reachability. |
| Directly mapped router bases | 19 | Catalog resource resolution precedes route mounts; mapped does not mean grantable or safe. |
| Unmapped, non-exempt router bases | 65 | Denied by the global authorization gate before router handlers. |
| `/api/auth` exception router base | 1 | Unmapped auth paths are passed to route-level handling; `/auth/users` is a nested Catalog key. |
| Router mount partition | **85** | **19 + 65 + 1 = 85**, without overlap. |
| Mapped groups non-grantable or action-blocked | 9 | Remain denied under current Catalog definition/action rules. |

The 85 router registrations are in [`server/index.js`](../../server/index.js#L145) through line 296. The three `/api/auth` rate-limiter mounts at lines 134–136 are middleware, not router registrations, and are excluded. The `/api` `apiLimiter` and `apiAuthorization` mounts precede the routers at lines 130–131. The extraction counts literal `router.<method>()` declarations and chained `router.route(...).<method>()` declarations. Dynamic route construction, runtime mounting and external gateways are outside this static count. `/uploads` is an `express.static` mount before the `/api` gate at [`server/index.js`](../../server/index.js#L127); `/health`, `/health/live` and `/health/ready` are direct handlers outside `/api` at lines 300–312. The Docker health check targets `/api/health` in [`docker/Dockerfile`](../../docker/Dockerfile#L57), which does not match the statically found Express handler paths; runtime behavior was not tested. See the inventory for the full route-family table and risk notes.

### Ownership labels and rollout disposition

Route families are conservatively classified in the inventory as **inferred candidates**, not approved ownership:

| Provisional classification | Mounted groups | Static handler declarations |
|---|---:|---:|
| Organization-owned candidate | 60 | 681 |
| System-global candidate | 4 | 26 |
| User-owned candidate (`/user-preferences`) | 1 | 7 |
| Unresolved/mixed | 19 | 199 |
| Auth router split across public, self-service and protected user management | 1 | 23 |

No group is declared Organization-rollout-ready by these counts. Current business schemas and controllers lack a consistent Organization ownership/context contract. The 10 mapped groups whose Catalog resources can authorize some actions are only **potentially** grantable; persisted grants were not queried. Keep all 65 unmapped non-exempt mounts and the 9 mapped-but-blocked groups denied; preserve the `/api/auth` route-level contract without blanket Organization scoping of login, reset and token flows. For any future route mapping, require a separate endpoint-by-endpoint review for server-derived context, object filters, same-Organization references, field filtering, background work and negative tests.

### Notable legacy surfaces and dependencies

- [`server/routes/employee.routes.js`](../../server/routes/employee.routes.js) has Department/Employee scope checks for selected CRUD routes, but no Organization predicate. The legacy [`server/controllers/employee.controller.js`](../../server/controllers/employee.controller.js) has separate handlers that must not be assumed to share the route protections.
- [`server/routes/department.routes.js`](../../server/routes/department.routes.js) is currently unmapped and denied by the global gate. Existing controller scope helpers do not establish an Organization boundary.
- CRM and HR helpers use `company` as an empty/unrestricted filter in reviewed paths. That is not Organization isolation.
- [`server/services/scheduler.js`](../../server/services/scheduler.js) loads active scheduled jobs globally and runs registered handlers. An initialization call was not found in the inspected server source; actual runtime activation remains unverified. Job actor, Organization context and revocation semantics are not established.
- Email/SMS, webhooks, integrations, OAuth, automations and workflow routes include potential external side effects. Their Organization ownership, actor propagation and retry/cancellation contracts need a per-route review before rollout.
- [`src/pages/integrations/IntegrationsHub/IntegrationsHub.jsx`](../../src/pages/integrations/IntegrationsHub/IntegrationsHub.jsx) contains an integration configuration field named `tenantId`. It is UI data for a provider integration, not the authenticated User’s Organization Context or a backend isolation mechanism.

## 6. Membership Revocation Consistency

Full proposed contract and race/options table: [`MEMBERSHIP_REVOCATION_CONSISTENCY_DESIGN.md`](MEMBERSHIP_REVOCATION_CONSISTENCY_DESIGN.md).

### Verified current behavior

- [`server/middleware/auth.middleware.js`](../../server/middleware/auth.middleware.js) verifies JWT, reloads the User and rejects an inactive User at request admission. It does not resolve Membership or Organization state.
- No Membership revocation/fence mechanism or Membership cache was found in the inspected source.
- The StockMovement transaction is unrelated. `startTransaction()` does not by itself serialize an Employee/other business write against a later Membership revocation.
- Scheduler and external-work paths are not shown to revalidate an initiating User’s Membership at execution/dispatch time.

### Proposed semantics for Owner review

1. A durable Membership state change plus authorization fence/version defines revocation’s linearization point.
2. New Organization-owned requests must re-read or validly version-check active Membership and Organization state; storage failure or ambiguous/inactive context denies.
3. Ordinary reads may complete if admitted before revocation only if the Owner accepts admission-time semantics. Sensitive/long-running reads may recheck before response; already streamed bytes cannot be recalled.
4. Protected writes require a serialization contract. Recommended candidate: a transaction in which both the protected write and revocation contend on the same Membership fence, with active/version validation on every retry. A transaction without shared conflict/fencing, or a standalone pre-write recheck, does not close the race.
5. If the deployed topology cannot support the chosen atomic serialization, fail closed for writes needing the strict guarantee or obtain approval for another reliable serialization mechanism.
6. Jobs and external side effects revalidate at execution/dispatch. A provider action already accepted cannot be rolled back by a MongoDB transaction.

No one of these semantics is Owner-approved by this report. Outstanding choices are ordinary-read behavior, strict write serialization, supported topology, background service-principal rules, and queued external-action cancellation/compensation.

## 7. Technical Follow-ups and Required Evidence

| Follow-up | Current classification | Evidence needed / proposed disposition |
|---|---|---|
| Physical database topology | **Owner decision + infrastructure evidence required** | Decide shared database/collections vs database-per-Organization; verify actual deployment topology, backup/restore and transaction capability. |
| Membership schema/indexes | **Designed in part, not implemented** | Refine the MVP one-active-Membership invariant without an unapproved permanent uniqueness constraint; verify schema and deployed index migration in an authorized isolated environment. |
| Organization Context and data isolation | **Designed, not implemented** | Define required middleware/query interface and route/model ownership registry; prove no client-supplied Organization selection and fail-closed behavior. |
| Catalog compatibility | **Source verified, migration unresolved** | Preserve existing `company` semantics; obtain approval for any distinct `organization` scope and versioned Resource/Action/Scope mapping. Do not auto-map `User.role`. |
| API rollout | **Static inventory completed, runtime grants unverified** | Validate the complete inventory against canonical import/mount graph and approved ownership registry; preserve current default deny. |
| Membership revocation race | **Proposed design only** | Owner selects read/write linearization semantics and serialization approach; test against the authorized transaction topology. |
| Background jobs/integrations | **Source surfaces found, authority unverified** | Define actor/service identity, Organization context, revalidation, retries, audit, idempotency and external compensation. |
| Database data/index state | **Not verified** | Requires explicit access permission and a separately authorized read-only/isolated audit; no live data was accessed in this task. |
| Regression/security evidence | **Not executed** | Run targeted tests only after source changes are authorized; run isolation/API tests against a separately authorized isolated database. |

These are technical details and evidence requirements; they do not reopen the eight Owner-confirmed groups.

## 8. Recommended Order After Owner Review

This is a dependency recommendation, **not an authorization to start a batch**:

1. Resolve physical topology and transaction/recovery capability.
2. Confirm Organization/Membership schema and MVP index/invariant strategy without changing the existing `User.role` mapping.
3. Implement and test server-derived Membership/Organization Context and default-deny behavior before exposing Organization-owned APIs.
4. Establish shared Organization query/reference/field-scope enforcement and negative isolation tests.
5. Add controlled bootstrap and Organization lifecycle under explicit authority and audit rules.
6. Roll out Department, Position and reporting structures only after Organization isolation exists.
7. Integrate explicit permission/catalog and audit/break-glass behavior without implicit System Admin business-data access.
8. Migrate only after backups, restore verification, isolated rehearsals, dry-run reconciliation, rollback and regression evidence pass.
9. Expose each business API family only after its row in the API inventory has ownership, authorization, isolation and acceptance evidence.

The detailed batch sequence remains in [`WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md`](WEEK_4_STAGE_2B_EXECUTION_BREAKDOWN.md). No batch was started.

## 9. Checks and Non-Actions

### Read-only checks performed

- Confirmed project root, Git root, branch, `HEAD` availability and current `git status --short`.
- Inspected source route mounts, route declarations, global authorization, Catalog mappings, scope helpers, authentication, representative controllers/models, database connection configuration and scheduler source.
- Static route extraction counted 939 method-handler declarations in 86 route files; 3 declarations are in one unmounted file.
- Searched inspected application source for Organization/Membership ownership/context identifiers. A UI integration-provider `tenantId` field is not an Organization authorization mechanism.
- Cross-checked AX-DEC-17, Stage 2A design and Stage 2B execution-breakdown constraints.

### Not performed

- No database connection, collection/index query, API request, migration, seed, database write, source/config change, test run, scheduler activation, external workflow, commit or push.
- No runtime authorization/grant behavior or production deployment was verified.
- No Stage 2A decision substance was changed, and no Owner decision was inferred from source.

## 10. Documents Created and Status

Created as supplementary documentation:

1. [`WEEK_4_STAGE_2B_ARCHITECTURE_CLARIFICATION.md`](WEEK_4_STAGE_2B_ARCHITECTURE_CLARIFICATION.md) — this summary report.
2. [`ORGANIZATION_API_ROLLOUT_INVENTORY.md`](ORGANIZATION_API_ROLLOUT_INVENTORY.md) — route-by-route static inventory and rollout guardrails.
3. [`MEMBERSHIP_REVOCATION_CONSISTENCY_DESIGN.md`](MEMBERSHIP_REVOCATION_CONSISTENCY_DESIGN.md) — proposed revocation contract, consistency options and test cases.

`ARCHITECTURE_DECISIONS.md` and AX-DEC-17 were not edited. The documents above supplement rather than replace the previously approved Stage 2A design and Stage 2B execution breakdown. The separate `WEEK_4_STAGE_2B_IMPLEMENTATION_PLAN.md` named in earlier planning material was not found; the existing execution breakdown remains the available implementation-batch plan.

## 11. Owner Review / Recommended Next Action

Please review the unresolved topology, Membership index/invariant, scope compatibility and revocation semantics in this report. Preserve the existing eight AX-DEC-17 groups; record any new decision only after explicit Owner confirmation. Once clarifications are accepted, issue separate authorization for a specific Stage 2B implementation batch.

**Final status:**

`STAGE 2A: OWNER ACCEPTED.`

`STAGE 2B TASK 0.1–0.4: ARCHITECTURE CLARIFICATION COMPLETED – AWAITING OWNER REVIEW.`

`BATCH 1: NOT STARTED – NOT AUTHORIZED.`
