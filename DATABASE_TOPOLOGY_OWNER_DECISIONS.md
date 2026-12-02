# Axiar One — Database Topology and Membership Invariant: Owner Input

**Status:** Technical decision input; no new Owner decision is recorded here.
**Stage 2A:** OWNER ACCEPTED.
**Stage 2B:** NOT STARTED – NOT AUTHORIZED.
**Authority:** The eight Owner-confirmed groups in [`ARCHITECTURE_DECISIONS.md`](ARCHITECTURE_DECISIONS.md), AX-DEC-17, remain unchanged and authoritative. This document does not create a competing Decision Register.

## 1. Purpose and Boundary

This document records unresolved implementation choices and the evidence required to make them. It does not select a database topology, alter the eight confirmed decision groups, approve a Membership schema/index, or authorize a migration or Stage 2B batch.

Static inspection found a single default Mongoose connection in [`src/services/database.js`](../../src/services/database.js) that reads `MONGODB_URI`; this reveals neither the configured URI nor the deployed database topology. No database was accessed. The development Compose configuration declares a MongoDB service without replica-set setup; this is not deployment evidence. Source contains a transaction path in `createStockMovement`, but that does not prove that the configured server supports transactions.

## 2. Evidence Available and Not Available

| Topic | Local-source evidence | Still not verified |
|---|---|---|
| Application connection | Mongoose default connection through `mongoose.connect()` in `src/services/database.js`. | Actual URI, cluster, database, topology, read/write concerns or production configuration. Secret values were not read. |
| Development deployment | `docker/docker-compose.dev.yml` defines one MongoDB service and no replica-set setup. | Production topology, whether Docker Compose is used, or whether services are clustered elsewhere. |
| Transactions | `server/controllers/stockMovement.controller.js` calls `startSession()` / `startTransaction()` around Product and StockMovement writes. | Whether transactions succeed in a deployed environment, whether every write participates, or whether this path is routinely used. |
| Backups | `scripts/backup.ps1` and `docker/backup-script.sh` contain `mongodump` invocations. | Successful backup, retention, encryption, restore, integrity checks, RPO/RTO, or current backup contents. The PowerShell script may package environment files; no such file or archive content was opened. |
| Restore tooling | No `mongorestore` or restore-verification workflow was found in the inspected scripts. | Whether an external/operational restore process exists. |
| Membership schema/index | No OrganizationMembership model or Membership index found in inspected source. | Any live collection, data, index, partial index or shard-key state. |
| Git/source identity | Local source has no resolvable commit identity: `LOCAL SOURCE – COMMIT IDENTITY UNVERIFIED`. | Provenance of this source snapshot relative to a deployed build. This is an identity limitation, not a finding that source is invalid. |

No live database, backup archive, environment file, credential, API or external service was accessed.

## 3. Topology Alternatives to Evaluate

| Alternative | Potential fit | Main engineering / operational consequences | Evidence needed before selection |
|---|---|---|---|
| **Shared database and collections with mandatory `organizationId`** | Most directly fits the current single default Mongoose connection and allows centrally managed indexes/migrations. | Every query, aggregate, populate, export, file path, scheduled job and integration must enforce the same Organization boundary. Business uniqueness constraints may need to change from global to per-Organization. A missed predicate can expose cross-Organization data. | Confirm deployment capacity, data volume, backup/restore scope, index limits, shard key if sharded, and approved ownership registry. |
| **Database-per-Organization** | Can provide stronger physical separation for some operational and access-control concerns. | Requires Organization-to-connection resolution, connection lifecycle/pooling, per-database provisioning and migrations, backup/restore routing, job dispatch, and cross-database identity/reporting behavior. Current source does not implement these capabilities. | Confirm tenant count/growth, operational staffing, provisioning, per-tenant restore needs, migration orchestration, credential management and acceptable connection model. |
| **Hybrid / sharded / other topology** | May address scale, regionality or isolation needs if supported by deployment requirements. | Adds routing, shard-key, uniqueness, transactions, recovery and operational complexity. No local-source evidence establishes an existing design. | Provide infrastructure architecture and operational objectives; verify uniqueness/transaction behavior against the actual shard key and supported server version. |

**No topology is selected by this document.** The current evidence is insufficient to say shared-database, database-per-Organization, replica-set or sharded deployment is in use or approved.

## 4. Owner / Infrastructure Inputs Required

These are open inputs, not new AX decisions. The Owner may answer directly or provide the responsible infrastructure contact/evidence.

| Question | Why it blocks design | Minimum evidence / response |
|---|---|---|
| Which physical topology is intended for MVP: shared database, database-per-Organization, or another approved topology? | Organization connection resolution, isolation enforcement and operational plan depend on it. | Select an option and provide the deployment architecture at a non-secret level. Do not provide a URI or credential. |
| What topology is actually deployed for the target environment (standalone, replica set, or sharded cluster)? | Determines transaction support, atomicity options and unique-index constraints. | Infrastructure description or sanitized deployment evidence; include shard key if sharded. Do not share secrets. |
| Are multi-document transactions supported and enabled in the target environment? | Revocation/write serialization and some migration plans may require transaction-capable topology. | Operational confirmation plus a separately authorized isolated test plan; no transaction test was run in this audit. |
| What are the required RPO/RTO and restore scope? | Backup cadence, retention, restore drills and migration rollback depend on recovery objectives. | Owner/operations-approved numeric objectives and restore boundary. |
| Who owns backups, encryption, retention and restore verification? | Existing scripts show dump activity only; no restore evidence was found. | Named operational owner/process and proof that a restore drill exists or is scheduled. Never include secret material. |
| Which database uniqueness rules are global versus Organization-local? | Current Department code, Employee email/employee ID and User values have global schema-level uniqueness declarations. | Approved domain rules per model; duplicate-data assessment must precede any index change. |
| What is the approved one-active-Membership-per-User invariant for MVP, while preserving future extensibility? | Must prevent concurrent active memberships without silently imposing a permanent product constraint. | Select or request comparison of the enforcement mechanism in Section 5; specify reactivation/history behavior. |
| Are sharding or multiple Organizations per User expected within the supported evolution horizon? | Impacts active-membership indexes, shard keys, schema constraints and migration strategy. | Product/architecture horizon or explicit statement that the question remains open. |

If these inputs are unavailable, record the affected implementation work as blocked; do not infer a production topology from development Compose or from the existence of a transaction call in source.

## 5. One-Active-Membership Invariant — Candidate Mechanisms

Stage 2A design material describes an MVP with one active Organization Membership per User and cautions against an unapproved permanent constraint that forecloses future multiple memberships. This is a technical invariant to implement, not an already existing source feature. It is separate from the authorization fence required to serialize Membership revocation against in-flight writes.

| Candidate | Enforcement shape | Strengths | Limitations and conditions |
|---|---|---|---|
| **A. Partial unique index** | On a shared Membership collection, unique `{ userId: 1 }` only for documents whose Membership `status` is `active`; potentially also unique `{ organizationId: 1, userId: 1 }` if a single canonical row per Organization/User is intended. | Database rejects concurrent activations; duplicate-key conflicts can be handled explicitly and fail closed. | Durable schema constraint requires explicit approval. Unique indexes on sharded collections have shard-key restrictions; verify the actual shard key. Define rejoin/history semantics, index rollout and duplicate-data cleanup. |
| **B. User active-membership pointer** | Atomically conditionally set/clear an active Membership or Organization pointer on the User document. | Competing activations contend on a single User record; may avoid a partial unique index on Membership. | Couples identity and Membership, can constrain future multi-membership, and creates pointer consistency/reconciliation duties. All activation/revocation code paths must participate; cross-document changes still need atomicity/recovery design. |
| **C. Dedicated per-User guard/registry document** | Store the authoritative active Membership identity and version in a guard document; activation/revocation conditionally update the same record. | Explicit serialization point; may carry a version relevant to cache invalidation and revocation. | Adds contention and another authority record; every writer must use it. If coupled to other collections, transactions or a carefully specified recovery state machine may be needed. |
| **D. Transaction without shared conflict** | Transaction reads Membership state, then writes a distinct Membership/business document without modifying a common key. | Superficially simple and may use existing transaction abstractions. | **Insufficient by itself**: concurrent activations can write different documents after compatible reads (write skew). It does not establish one-active Membership or serialize revocation unless the operations contend on the same unique key/document or another approved fence. |

**Technical recommendation for review:** if the approved MVP truly uses one shared, non-sharded-compatible Membership collection and a permanent one-active-per-User constraint is accepted, Candidate A is the simplest database-enforced invariant. If that constraint conflicts with the approved extensibility direction or topology, compare B and C with explicit pointer/guard reconciliation and failure semantics. Candidate D alone is not sufficient. No candidate is selected or Owner-approved here.

For any chosen candidate, specify:

- The canonical Membership row and whether revocation retains it.
- Whether reactivation reuses the row or creates a new historical row/event.
- How a concurrent activation conflict is surfaced (must fail closed; never auto-grant).
- How revocation and Membership activation update or invalidate context versions.
- How partial failures are recovered if the chosen topology cannot atomically update all relevant records.
- Whether the sharding key permits the selected unique index and transaction pattern.

## 6. Decision/Verification Classification

| Item | Current classification | Next safe action |
|---|---|---|
| Physical database topology | **Needs Owner decision and infrastructure evidence** | Obtain non-secret deployment evidence; do not connect to a database as part of this document. |
| Transaction capability | **Needs infrastructure verification** | Verify in an explicitly authorized isolated environment before relying on transactions. |
| Membership model/index | **Designed in part; not implemented** | Select invariant semantics and test concurrent activation/revocation after separate implementation authorization. |
| Active-Membership candidate | **Needs technical choice and Owner approval where it creates durable product constraints** | Compare Candidates A–C against topology and future membership requirements. |
| Backup/restore | **Backup commands found; recoverability unverified** | Establish an approved backup/restore owner, RPO/RTO and isolated restore-verification procedure. |
| Database contents/index state | **Not audited** | Requires explicit permission for any database access; no data was read. |
| Stage 2B implementation | **Not started – not authorized** | Wait for Owner review and separate authorization for a specific batch. |

AX-DEC-17 remains the sole authoritative register for the eight confirmed decision groups. Any new Owner decision must be recorded through the project’s established decision process only after explicit confirmation.
