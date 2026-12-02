# Axiar One — Week 4 Stage 2B Task 0.5 Review

**Status:** Static review and documentation updates completed — awaiting Owner review.
**Stage 2A:** OWNER ACCEPTED.
**Stage 2B:** DESIGN AND IMPLEMENTATION PLAN READY – NOT STARTED – NOT AUTHORIZED.
**Authority:** The eight Owner-confirmed groups in [`ARCHITECTURE_DECISIONS.md`](ARCHITECTURE_DECISIONS.md), AX-DEC-17, remain unchanged and authoritative.

## 1. Executive Summary

Task 0.5 clarifies three implementation-readiness questions without changing the eight AX-DEC-17 groups:

1. Reconciles the static API mount counts as a disjoint partition of **19 mapped + 65 unmapped/non-exempt default-deny + 1 `/api/auth` exception = 85 router mounts**.
2. Defines the unresolved MVP “one active Membership per User” invariant as a technical design choice, compares enforcement mechanisms, and keeps it distinct from the revocation/write-serialization fence.
3. Expands the proposed Membership-revocation contract for reads, in-flight single/multi-document writes, retries, delayed jobs and external calls with unknown outcomes.

Current local source has no verifiable commit identity: **LOCAL SOURCE – COMMIT IDENTITY UNVERIFIED**. Static inspection is evidence about the files currently open in the workspace only, not about deployed code, grants, database contents, topology or indexes.

The review is documentation-only. No source, configuration, model, database or permission was changed. No database was accessed, no API or external workflow was called, no migration/seed/test was run, and no commit or push was performed. **Stage 2B remains NOT STARTED – NOT AUTHORIZED.**

## 2. Scope and Evidence Boundary

### Source and documentation reviewed

- Server/router setup and global access-control order: [`server/index.js`](../../server/index.js), [`server/middleware/rbac.middleware.js`](../../server/middleware/rbac.middleware.js), [`server/security/permissionCatalog.js`](../../server/security/permissionCatalog.js).
- Auth route shape: [`server/routes/auth.routes.js`](../../server/routes/auth.routes.js).
- Connection/topology and transaction examples: [`src/services/database.js`](../../src/services/database.js), [`docker/docker-compose.dev.yml`](../../docker/docker-compose.dev.yml), [`server/controllers/stockMovement.controller.js`](../../server/controllers/stockMovement.controller.js).
- Backup scripts: [`scripts/backup.ps1`](../../scripts/backup.ps1), [`docker/backup-script.sh`](../../docker/backup-script.sh); the PowerShell script was not used to open environment files or archives.
- API rollout inventory and Stage 2B architecture/revocation design documents.
- AX-DEC-17 and the Stage 2A/Stage 2B authority boundaries.

### Limitations

- Git/source commit identity is unverified; this is not evidence that local source is invalid.
- No production deployment, runtime route reachability, active Role grants, database contents, collection/index state, backup validity, transaction capability, or restore process was verified.
- The route/method counts are static declaration counts. Dynamic route construction, runtime mounting, external gateways and provider behavior are outside the count.
- Existing test files were reviewed as documentation/source evidence only; tests were not run.

## 3. API Mount Reconciliation

### Evidence and corrected arithmetic

[`server/index.js`](../../server/index.js#L130) mounts `apiLimiter` and `apiAuthorization` at `/api` before route mounts. Router registrations occur at lines 145–296. The three `/api/auth` rate-limiter mounts at lines 134–136 are middleware, not routers, and are not included in the router count.

| Disjoint category | Count | Result |
|---|---:|---|
| Router bases with a direct Catalog base mapping | 19 | Global authorization resolves a resource/action before router handling; grantability and data scope still vary. |
| Unmapped, non-exempt router bases | 65 | Global authorization denies before route-level router middleware or handlers run. |
| `/api/auth` exception router base | 1 | Unmapped auth paths are passed to route-level handling. The nested `/auth/users` Catalog key is not another base mount. |
| **Total mounted routers** | **85** | **19 + 65 + 1 = 85.** |

The Catalog has 20 path keys: 19 map to mounted router bases and `/auth/users` is nested under `/api/auth`. `server/routes/` contains 86 route files; the remaining file, `n8n-call-logging.routes.js`, declares three handlers but was not found mounted. Static handler declarations total 939: 936 in mounted routers and 3 in the unmounted file.

The former description counted 65 unmapped paths including `/api/auth`, then also listed the auth exception separately. That caused overlap and implied only 64 default-denied unmapped mounts. The corrected category is **65 unmapped non-exempt** mounts plus the separate auth exception.

### Authorization interpretation

- The global gate uses default deny for unknown/unmapped resource/action paths. Catalog mapping alone does not establish a grant or an Organization predicate.
- Nine of the 19 mapped groups are non-grantable or have blocked actions under the inspected Catalog.
- `/api/auth` is not blanket public or blanket protected: its 23 static handlers are classified as 7 public auth, 11 protected self-service and 5 protected user-management handlers. `/auth/users` follows the nested Catalog mapping.
- Route-level `protect` declarations found in a router do not override the earlier global deny for the 65 unmapped non-exempt mounts.
- Static source inspection found a `protect` declaration in each of the 85 mounted route files, but placement varies and that marker does not prove complete coverage for mixed routers or handlers. The auth and per-route exceptions must be assessed handler-by-handler.
- No Organization Context or common Organization predicate was found. Existing `company`, `own`, `assigned` and `department` scope helpers do not establish Organization isolation.

### Paths outside the `/api` authorization gate

| Path | Static evidence | Finding / limitation |
|---|---|---|
| `/uploads` | `express.static` mount at [`server/index.js`](../../server/index.js#L127), before `/api` middleware. | No authentication middleware is present on that mount in the inspected source. Whether files are present or sensitive is **NOT VERIFIED**; review the exposure separately. |
| `/health`, `/health/live`, `/health/ready` | Direct `app.get` handlers at [`server/index.js`](../../server/index.js#L300), outside `/api`. | Not protected by the `/api` gate. This is separate from Organization business authorization. |
| Docker health-check URL | [`docker/Dockerfile`](../../docker/Dockerfile#L57) points at `/api/health`. | Static path differs from the Express `/health*` handlers; runtime health-check behavior was not tested. |

No mounted business API was found after the global `/api` middleware in the inspected server entry point.

## 4. Membership Invariant and Topology Findings

No OrganizationMembership model or Membership index exists in the inspected local source. No database was queried.

The Stage 2A design’s MVP “one active Membership per User” constraint needs an explicit implementation mechanism that preserves its extensibility caveat. The following candidates are documented for review, not selected:

| Candidate | Assessment |
|---|---|
| Partial unique `{ userId: 1 }` index filtered to `status: 'active'` on a shared Membership collection | Strong database enforcement for concurrent activation, but creates a durable product constraint and requires explicit approval. Must verify sharding-key compatibility and rejoin/history behavior. |
| Atomic active-Membership pointer on the User | Competing activation updates can contend on one User record; adds pointer consistency/reconciliation and may constrain future multiple Memberships. |
| Dedicated per-User guard/registry document | Explicit serialization point and possible version/fence holder; adds another authority record, contention and recovery rules. |
| Transaction without a shared conflict | Insufficient alone if concurrent transactions read compatible state and write different documents; does not prevent write skew. |

The invariant mechanism is distinct from a revocation fence. A Membership uniqueness guard does not automatically serialize in-flight business writes against revocation.

Topology evidence remains incomplete:

- [`src/services/database.js`](../../src/services/database.js) uses Mongoose’s default connection; the URI and deployment configuration were not read.
- [`docker/docker-compose.dev.yml`](../../docker/docker-compose.dev.yml) describes development configuration only and does not establish production topology.
- The StockMovement transaction path does not prove the configured database supports transactions.
- Backup scripts contain `mongodump` usage; a `mongorestore` or restore-verification workflow was not found in inspected scripts. This does not prove that no external operations process exists.
- A partial unique index on a sharded collection has shard-key constraints; actual sharding and shard key are unknown.

**Classification:** Physical topology and transaction capability need Owner/infrastructure evidence. Membership model/index is designed in part but not implemented. Candidate enforcement and lifecycle semantics require technical selection and Owner approval where they create durable product constraints.

## 5. Revocation Contract Clarification

[`MEMBERSHIP_REVOCATION_CONSISTENCY_DESIGN.md`](MEMBERSHIP_REVOCATION_CONSISTENCY_DESIGN.md) now distinguishes these proposed behaviors:

- New requests fail closed if Membership/Organization state is absent, inactive, ambiguous or cannot be verified.
- Ordinary reads admitted before revocation may complete only if the Owner accepts admission-time semantics. Sensitive or long-running reads may recheck before response; bytes already delivered cannot be recalled.
- A protected single- or multi-document write requires a defined serialization point shared with revocation. A transaction that only reads Membership and writes a different business document is not a sufficient guarantee.
- Transaction retries must reload the authorization state and fence/version; stale decisions cannot be reused.
- Queued jobs and delayed work revalidate Organization and actor/service authority at execution, before retries and before side effects.
- Provider timeout after dispatch is an **unknown outcome**, not proof of failure; use idempotency/reconciliation before retry. Provider acceptance cannot be undone by MongoDB rollback.
- If storage/topology cannot satisfy the approved serialization contract, fail closed for affected writes; do not silently downgrade to a pre-write check.

These are proposals, not Owner-approved semantics or implemented behavior. No tests were run. The associated acceptance tests include admission/read behavior, fence race ordering, transaction retry, multi-document writes, job retries, streaming reads, unknown provider outcomes and storage/topology failure.

## 6. Owner Inputs Still Required

These are unresolved technical follow-ups, not reopened AX-DEC-17 decisions:

1. Confirm intended physical topology and provide non-secret evidence of the deployed topology, shard key if applicable, and transaction capability.
2. Set backup/restore ownership and recovery objectives; provide restore-verification evidence or authorize an isolated restore drill.
3. Select or request a comparison of the active-Membership invariant mechanism, including rejoin and history semantics and future multiple-membership expectations.
4. Decide ordinary-read behavior at revocation, which reads require a pre-response recheck, and the strict write linearization semantics.
5. Define background job authority (original actor, service principal, or both) and external cancellation/compensation/unknown-outcome handling.
6. Confirm which existing model uniqueness constraints remain global versus Organization-local before any data migration or index change.

No input above is assumed approved. Any answer that creates a new architecture decision must be recorded through the project’s existing decision process after explicit Owner confirmation; AX-DEC-17 remains the register for the eight confirmed groups.

## 7. Files Updated or Added

| Document | Change |
|---|---|
| [`ORGANIZATION_API_ROLLOUT_INVENTORY.md`](ORGANIZATION_API_ROLLOUT_INVENTORY.md) | Corrected the disjoint 85-mount count and clarified global gate order, auth exception and paths outside `/api`. |
| [`WEEK_4_STAGE_2B_ARCHITECTURE_CLARIFICATION.md`](WEEK_4_STAGE_2B_ARCHITECTURE_CLARIFICATION.md) | Synchronized route counts; added Membership invariant alternatives, topology caveats, backup/restore evidence limits and mount-path findings. |
| [`MEMBERSHIP_REVOCATION_CONSISTENCY_DESIGN.md`](MEMBERSHIP_REVOCATION_CONSISTENCY_DESIGN.md) | Added request/read/write/job/external operation semantics, unknown-provider-outcome handling and focused tests. |
| [`DATABASE_TOPOLOGY_OWNER_DECISIONS.md`](DATABASE_TOPOLOGY_OWNER_DECISIONS.md) | Added topology evidence, alternatives, required Owner/infrastructure inputs and active-Membership invariant options. |
| [`WEEK_4_STAGE_2B_TASK_0.5_REVIEW.md`](WEEK_4_STAGE_2B_TASK_0.5_REVIEW.md) | Added this review report and evidence/decision summary. |

`ARCHITECTURE_DECISIONS.md` and AX-DEC-17 were not edited.

## 8. Checks, Non-Actions and Completion State

### Completed

- Reconciled static route counts into disjoint categories and aligned the inventory and architecture clarification.
- Recorded source evidence separately from documentation-only proposals.
- Added explicit uncertainty limits for deployment topology, database state, indexes, backups and runtime behavior.
- Preserved the eight Owner-confirmed AX-DEC-17 groups and Stage 2A acceptance.

### Not performed

- No source/config/model/permission/database changes.
- No database connection or data/index inspection.
- No migration, seed, API call, test, scheduler activation or external workflow.
- No commit or push.
- No Stage 2B implementation batch.

### Final status

`STAGE 2A: OWNER ACCEPTED.`

`STAGE 2B TASK 0.5: STATIC CLARIFICATION AND DOCUMENTATION COMPLETED – AWAITING OWNER REVIEW.`

`STAGE 2B: NOT STARTED – NOT AUTHORIZED.`

Wait for Owner review and any required technical inputs. A separate explicit authorization is required before starting an implementation batch.
