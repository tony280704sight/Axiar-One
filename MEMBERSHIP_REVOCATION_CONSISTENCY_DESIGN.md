# Membership Revocation Consistency Design

**Trạng thái:** Architecture clarification only — proposed contract, awaiting Owner review.  
**Authorization:** Stage 2B implementation is not started and is not authorized.  
**Evidence boundary:** Static source inspection only. No database connection, test, API, migration, seed, workflow or scheduler was run.

## 1. Executive Summary

The current source has no `OrganizationMembership` model, Organization Context middleware or organization-owned record key. `protect` authenticates a JWT, reloads the User and rejects an inactive User at the start of the request. This does not currently resolve or recheck Organization Membership.

The only application request transaction found in the inspected source is the StockMovement creation path. It starts a Mongoose session transaction around Product and StockMovement writes. That is not a Membership-revocation protocol and does not prove the configured MongoDB topology supports transactions.

**Proposed contract for Owner review:**

1. A revocation becomes effective at a durable, atomic state transition of the Membership plus an authorization-fence/version increment.
2. Every new Organization-owned request resolves active Membership and Organization state from authoritative storage; inability to verify denies.
3. Reads admitted before revocation are not retroactively cancellable after bytes have been returned. Long-running sensitive reads may recheck before responding, but already streamed output cannot be recalled.
4. An in-flight write must have a defined serialization point against revocation. A transaction by itself is insufficient: the write and revocation must contend on the same Membership fence, and every retry must recheck the active state/version before committing business changes.
5. If the deployment cannot provide the required atomic fence/serialization, protected writes fail closed or use a separately approved serialization mechanism; do not claim a best-effort recheck is race-free.
6. Background work and external side effects must revalidate Organization/actor authority when executed. External effects already accepted by a provider cannot be rolled back by MongoDB.

This is a technical proposal, not an Owner-approved change to AX-DEC-17.

## 2. Source Evidence

| Evidence | Finding |
|---|---|
| [`server/middleware/auth.middleware.js`](../../server/middleware/auth.middleware.js), `protect` | Verifies JWT, reloads User by decoded ID and checks `User.isActive`. It does not resolve Membership or Organization Context. |
| [`server/index.js`](../../server/index.js) and [`server/middleware/rbac.middleware.js`](../../server/middleware/rbac.middleware.js) | Global API authorization is mounted before routers and resolves Resource/Action/Role grants. No Organization/Membership fence is present. |
| [`src/models/User.js`](../../src/models/User.js), [`server/models/Employee.js`](../../server/models/Employee.js), [`server/models/Department.js`](../../server/models/Department.js) | The inspected core schemas contain no Organization/Membership relation or Organization ownership key. |
| [`server/controllers/stockMovement.controller.js`](../../server/controllers/stockMovement.controller.js), `createStockMovement` | Starts a session/transaction, writes Product and StockMovement, and commits/aborts. This transaction does not include Membership authorization or revocation. |
| [`src/services/database.js`](../../src/services/database.js) | Application uses Mongoose's default connection from `MONGODB_URI`; source does not establish the running deployment topology. |
| [`docker/docker-compose.dev.yml`](../../docker/docker-compose.dev.yml) | Development configuration declares one MongoDB service and does not configure a replica set. This is configuration evidence only, not proof of the active database topology. |
| [`server/services/scheduler.js`](../../server/services/scheduler.js), `initialize` / job callback | Loads active jobs globally and later reloads a job by ID. The inspected job contract does not carry an Organization/Membership fence. Whether this scheduler is initialized in the running process was not verified. |
| [`server/models/ScheduledJob.js`](../../server/models/ScheduledJob.js), [`server/models/IntegrationConfig.js`](../../server/models/IntegrationConfig.js) | No Organization Context contract was found in the inspected model schemas. Scheduler and integration configuration must not be treated as implicitly scoped. |

No live database, transaction capability, lock behavior, scheduler execution or external provider was inspected or tested.

## 3. Request and Revocation Race

```text
T0 request authenticates persisted User and resolves Membership
T1 request reads / computes business update
T2 authorized operator revokes Membership
T3 original request attempts to commit business update
```

If authorization is checked only at T0, the request can still commit after T2. A second check immediately before a write narrows but does not close the gap between check and commit. A transaction that reads Membership and writes a different business document may also allow both concurrent transactions to commit unless they are coordinated through a shared write/fence or another serialization mechanism.

## 4. Options

| Option | Security guarantee | Remaining race / limitation | Cost and topology | Assessment |
|---|---|---|---|---|
| **A. Validate once at request admission** | New request is denied if the Membership is already inactive when read. | An admitted request may continue reading or commit a write after revocation. Cache staleness can extend the window. | Lowest cost; requires authoritative Membership lookup or a cache invalidation contract. | Insufficient as the sole rule for sensitive writes. Could define the admission point for short reads if Owner accepts that semantics. |
| **B. Recheck immediately before a write** | Catches revocation that is visible before the second check. | Revocation can happen after the check but before the write/commit; not atomic across the Membership and a business collection. | Moderate code/query cost; still no topology requirement, but not a strict guarantee. | Defense-in-depth only, not a race-free write contract. |
| **C. Transaction plus shared Membership fence** | Can provide a clear serialization order if each protected write and revocation contend on the same Membership/fence document, condition on active state/version, and retries revalidate before business writes commit. | A transaction alone does not guarantee this. Snapshot reads of Membership plus writes to a different document are not enough. External calls cannot be part of the MongoDB transaction. | Requires transaction-capable MongoDB topology (replica set or supported sharded cluster), retry-safe transaction code, and additional writes/contention on the fence. Actual deployment topology is unverified. | Strongest database-backed proposal when the Owner authorizes topology and performance trade-offs. |
| **D. Serialized command/lock or queue** | A centralized serialization point can order revocation and writes if all writers, retries and background work honor the same fence. | Any bypass writer, expired/distributed lock, or external effect after authorization can violate the contract. | Requires reliable shared lock/queue and recovery rules; no such Organization mechanism was verified in source. | Alternative only after design and operational ownership are approved. |

## 5. Proposed Contract by Work Type

### Subsequent requests

- Resolve the persisted User, Membership and Organization state for every Organization-owned request, or use a cache with an explicit, bounded invalidation/version contract.
- Missing, ambiguous, inactive/revoked Membership, non-active Organization or storage error fails closed.
- A request cannot choose `organizationId` from a header, path, body or query string.
- Revocation invalidates later requests once the durable change is observable. No stale authorization result may be used as a fallback.

### In-flight reads

- Proposed default: authorization is evaluated at request admission. A read that was admitted before revocation may complete.
- For long-running or sensitive reads, the API may recheck before the response is sent and discard a not-yet-sent response if Membership has been revoked.
- This cannot undo data already streamed or returned. The Owner must choose whether admission-time authorization is acceptable for ordinary reads and which operations require a response-time recheck.
- All read queries still require Organization predicates; revocation semantics do not replace data isolation.

### In-flight writes

- Proposed strict contract: the operation either commits before the revocation linearization point or is denied/aborted after it; it must not commit after revocation has taken effect.
- One implementation candidate is a transaction that:
  1. Loads/validates the Membership and expected authorization version.
  2. Performs a conditional write/touch against the same Membership fence that revocation updates, requiring it still be active and at the expected version.
  3. Performs Organization-scoped business writes and validates same-Organization references.
  4. Commits only if all operations succeed; on retry, re-read and revalidate Membership before any business write.
- Revocation updates the active state and increments the fence/version. A conflict/retry must not reuse a stale authorization decision.
- This contract must not be described as implemented until the exact transaction/fence strategy is tested on the authorized deployment topology.
- If cross-document atomic coordination is unavailable, fail closed for writes that require the strict guarantee or obtain Owner approval for a different serialized command mechanism. A pre-write check alone is not equivalent.

### Background jobs and delayed work

- Record actor/service principal, Organization, requested action and authorization version with each job where applicable.
- Revalidate current Organization status and the recorded authority immediately before a job reads/writes; revalidate before any retry or delayed continuation.
- A scheduled/system job must have an explicit service authorization contract; it must not inherit global access by running outside HTTP middleware.
- Pausing a job does not undo prior writes. Idempotency and partial completion need separate rules.

### External integrations

- Revalidate authorization immediately before sending a provider request.
- Prefer an auditable outbox with Organization, actor, action, idempotency key and revocation/status check before dispatch.
- Once an external provider accepts an action, a MongoDB abort cannot reverse it. Define cancellation/compensation behavior and report partial external completion explicitly.
- No external integration or workflow was invoked during this design.

### Operation and uncertain-outcome semantics

The following is a proposed consistency contract, not implemented behavior:

| Situation | Required behavior for review | Limitation / evidence needed |
|---|---|---|
| Request has not passed authorization when revocation commits | Reject before reading or writing Organization-owned data. | Each request must resolve authoritative active Membership and Organization state; cache fallback is not permitted without a bounded version/invalidation contract. |
| Ordinary read was admitted before revocation | It may complete only if the Owner accepts admission-time authorization. | A response not yet sent may be discarded after a configured recheck; bytes already sent/streamed cannot be recalled. |
| Sensitive/long-running read crosses the revocation point | Recheck before response or before each bounded page/chunk if the accepted policy requires it; stop further reads on failure. | A recheck cannot undo bytes already delivered. Identify which endpoints need this stronger policy. |
| Single- or multi-document write races revocation | Order both through the same authoritative Membership fence/serialization point. Commit only if the write wins before revocation; otherwise abort/deny. | Every business write, including bulk, aggregate-to-write and retry paths, must participate. A transaction that only reads the Membership and writes unrelated documents is not sufficient. |
| Transaction conflicts or retries after revocation | Re-read Membership state and fence version on every retry; return an explicit authorization/conflict failure if inactive or version-changed. | Never reuse an earlier authorization result or return success after an aborted/partial operation. Verify retry behavior on the approved topology. |
| Queued, delayed or scheduled work has not started | Revalidate Organization state and actor/service authority at execution, and again before each retry/side effect. | Admission when the job was enqueued is not durable authorization for later execution. Record actor, Organization, action and relevant policy/version. |
| Provider request times out after dispatch | Treat outcome as **unknown**, not as failed or safely retryable. Reconcile with provider status or use an idempotency key before retry; record the uncertainty and actor/context. | The provider may have accepted the action even though the application did not receive confirmation. MongoDB rollback cannot reverse it. |
| Provider confirms acceptance before revocation | Record completion and apply only an explicitly approved cancellation/compensation procedure. | Revocation is not retroactive and cannot guarantee reversal at an external provider. |
| Membership storage/topology is unavailable or cannot serialize a protected write | Fail closed before the protected write or dispatch. | Do not downgrade to an admission-only check while claiming the strict write guarantee. |

**Linearization point to define:** the durable conditional update of the Membership/fence that serializes against the protected write. The Owner must accept the race ordering (a write serialized before revocation may complete; one serialized after revocation must fail) and the additional write contention/availability trade-off. This is a proposed contract requiring tests on the authorized database topology.

## 6. Required Tests Before Implementation Acceptance

These are planned cases; none was run for this report.

1. Revoke Membership before request admission: request denies.
2. Revoke after admission but before an ordinary read returns: behavior matches the Owner-approved read rule.
3. Revoke while a write is paused before its Membership-fence operation: write denies.
4. Revoke while a write holds/updates the fence: exactly one serialized order occurs; no business write commits after revocation's linearization point.
5. Force transaction retry after revocation: callback re-reads Membership and denies rather than reusing stale state.
6. Concurrent revoke and single-document write, multi-document write, and write with cross-Organization reference.
7. Unsupported topology or transaction error: fail closed; no success-shaped response and no partial business write.
8. Delayed job retries after revocation and Organization suspension: no further business write or external dispatch.
9. External dispatch accepted immediately before revocation: record the irreversible outcome and follow the approved compensation contract.
10. Cached context/fence version invalidation and storage-unavailable behavior.
11. Provider request times out after dispatch: persist an unknown outcome, avoid unsafe duplicate dispatch and reconcile idempotently.
12. Streaming read is revoked after some chunks: stop subsequent reads while asserting already-delivered data is not represented as retractable.
13. Bulk/multi-document writes and all retry callbacks participate in the same fence; no partial success is reported after abort.

All integration tests require a separately authorized isolated database. Do not use the current default/local database or execute the DB-gated tests without explicit authorization.

## 7. Owner Decisions Required

1. Accept or replace the strict in-flight write contract and select its serialization point.
2. Decide whether admission-time authorization is sufficient for ordinary reads, and name sensitive read paths requiring recheck.
3. Confirm the deployment topology and transaction support before selecting a transaction/fence implementation.
4. Decide how background jobs act: original-user authority, an explicit service principal, or both with least privilege.
5. Define queued external work cancellation/compensation and the point after which revocation cannot reverse a provider action.
6. Approve the extra Membership/fence write contention and operational recovery requirements if that approach is selected.

These are technical follow-ups and do not alter the eight Owner-confirmed groups in AX-DEC-17. This report does not authorize implementation.
