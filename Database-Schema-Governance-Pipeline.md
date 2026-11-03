# Database Schema Governance Pipeline

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.env.example](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.env.example)
- [.github/workflows/aurion-0075-live-readback.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-0075-live-readback.yml)
- [.github/workflows/aurion-g09-readback-contract.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-g09-readback-contract.yml)
- [.github/workflows/aurion-journal-watermark-regression.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-journal-watermark-regression.yml)
- [.github/workflows/aurion-production-schema-apply.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-production-schema-apply.yml)
- [.github/workflows/aurion-production-schema-readback.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-production-schema-readback.yml)
- [.github/workflows/aurion-root-reconciliation-artifact-proof.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-root-reconciliation-artifact-proof.yml)
- [.github/workflows/aurion-root-schema-apply-artifact-proof.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-root-schema-apply-artifact-proof.yml)
- [.github/workflows/aurion-schema-reconciliation-proof.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-schema-reconciliation-proof.yml)
- [.github/workflows/aurion-zone-schema-bootstrap-proof.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-zone-schema-bootstrap-proof.yml)
- [config/aurion-migration-wave-manifest.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/config/aurion-migration-wave-manifest.json)
- [config/schema-repair-provenance/0066-dc6dfe393fb52c47d517f2ce56f8c302737274b7.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/config/schema-repair-provenance/0066-dc6dfe393fb52c47d517f2ce56f8c302737274b7.sql)
- [deploy/aurion-production-schema-apply](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/aurion-production-schema-apply)
- [deploy/aurion-production-schema-apply-core](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/aurion-production-schema-apply-core)
- [deploy/aurion-production-schema-reconcile](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/aurion-production-schema-reconcile)
- [deploy/aurion-reconcile-runtime-network.conf](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/aurion-reconcile-runtime-network.conf)
- [deploy/aurion-schema-apply-job-client.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/aurion-schema-apply-job-client.mjs)
- [deploy/aurion-schema-apply-lifecycle.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/aurion-schema-apply-lifecycle.mjs)
- [deploy/aurion-schema-repair-failure-receipt.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/aurion-schema-repair-failure-receipt.mjs)
- [deploy/aurion-schema-restore](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/aurion-schema-restore)
- [deploy/install-aurion-production-schema-apply](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/install-aurion-production-schema-apply)
- [deploy/install-aurion-production-schema-reconcile](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/install-aurion-production-schema-reconcile)
- [deploy/verify-aurion-production-schema-apply-artifact.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/verify-aurion-production-schema-apply-artifact.mjs)
- [deploy/verify-aurion-production-schema-reconcile-artifact.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/verify-aurion-production-schema-reconcile-artifact.mjs)
- [docs/migrations/aurion-wasd-automation-runbook.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/aurion-wasd-automation-runbook.md)
- [docs/migrations/wasd-aurion-ledger-runner.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/wasd-aurion-ledger-runner.md)
- [metadata.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/metadata.json)
- [scripts/apply-aurion-production-schema.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/apply-aurion-production-schema.ts)
- [scripts/aurion-live-schema-observation.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/aurion-live-schema-observation.mjs)
- [scripts/aurion-live-schema-observation.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/aurion-live-schema-observation.test.mjs)
- [scripts/aurion-production-schema-apply-core.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/aurion-production-schema-apply-core.test.mjs)
- [scripts/aurion-schema-apply-lifecycle.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/aurion-schema-apply-lifecycle.test.mjs)
- [scripts/aurion-schema-apply-proof-client.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/aurion-schema-apply-proof-client.mjs)
- [scripts/aurion-schema-restore.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/aurion-schema-restore.test.mjs)
- [scripts/aurionProductionSchemaReconciliation.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/aurionProductionSchemaReconciliation.ts)
- [scripts/aurionSchemaRepairDatabase.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/aurionSchemaRepairDatabase.ts)
- [scripts/aurionSchemaRepairPlan.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/aurionSchemaRepairPlan.ts)
- [scripts/aurionSchemaReviewedJournal.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/aurionSchemaReviewedJournal.ts)
- [scripts/aurionSchemaReviewedTransitions.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/aurionSchemaReviewedTransitions.ts)
- [scripts/bootstrap-aurion-local-test-pack.sh](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/bootstrap-aurion-local-test-pack.sh)
- [scripts/build-aurion-production-apply-artifact.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/build-aurion-production-apply-artifact.mjs)
- [scripts/build-aurion-production-reconcile-artifact.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/build-aurion-production-reconcile-artifact.mjs)
- [scripts/dispatch-aurion-schema-plan.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/dispatch-aurion-schema-plan.mjs)
- [scripts/dispatch-aurion-schema-plan.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/dispatch-aurion-schema-plan.test.mjs)
- [scripts/reconcile-aurion-production-schema.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/reconcile-aurion-production-schema.ts)
- [scripts/repair-aurion-production-schema.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/repair-aurion-production-schema.ts)
- [scripts/schema-repair-proof-fixture.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/schema-repair-proof-fixture.mjs)
- [server/aurionProductionReadbackChain.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionReadbackChain.test.ts)
- [server/aurionProductionSchemaApplyDockerRunner.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionSchemaApplyDockerRunner.test.ts)
- [server/aurionProductionSchemaReconcileDockerRunner.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionSchemaReconcileDockerRunner.test.ts)
- [server/aurionProductionSchemaReconciliation.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionSchemaReconciliation.test.ts)
- [server/aurionSchemaRepairFailureReceipt.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionSchemaRepairFailureReceipt.test.ts)
- [server/aurionSchemaRepairPlan.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionSchemaRepairPlan.test.ts)

</details>



## Purpose and Scope

The Database Schema Governance Pipeline provides rigorous, automated lifecycle control for MariaDB database schemas across the Echoes of Aurion MMORPG server architecture. It enforces strict migration waves (`0021` through `0076`), produces immutable build artifacts (`dist-production-apply` and `dist-production-reconcile`), executes actions through GitHub OIDC-gated root runners (`deploy/aurion-production-schema-apply`), and guarantees fail-safe database recovery, backups, and live readback reconciliation.

Sources: [.github/workflows/aurion-root-schema-apply-artifact-proof.yml:1-147](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-root-schema-apply-artifact-proof.yml#L1-L147), [deploy/aurion-production-schema-apply-core:1-50](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/aurion-production-schema-apply-core#L1-L50)

---

## 1. Migration Waves and Manifest Architecture

Database updates are packaged into strict migration waves managed by Drizzle ORM and declared via immutable manifests. The schema journal (`drizzle/meta/_journal.json`) and wave manifests (`config/aurion-migration-wave-manifest.json`) define the legal ordering and checksum invariants of Drizzle SQL migrations (`drizzle/*.sql`).

```mermaid
graph TD
    subgraph "Manifest Space"
      Manifest["config/aurion-migration-wave-manifest.json"]
      Journal["drizzle/meta/_journal.json"]
    end
    subgraph "Code Entity Space"
      Builder["scripts/build-aurion-production-apply-artifact.mjs"]
      Reconcile["scripts/aurionProductionSchemaReconciliation.ts"]
    end
    Manifest -->|Defines Wave ID & Policy| Builder
    Journal -->|Validates Index Ordering| Builder
    Builder -->|Embeds Migration Subset| Reconcile
```
*Diagram 1: Migration Wave Manifest to Build Artifact Mapping*

Sources: [.github/workflows/aurion-journal-watermark-regression.yml:111-125](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-journal-watermark-regression.yml#L111-L125), [scripts/build-aurion-production-apply-artifact.mjs:83-89](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/build-aurion-production-apply-artifact.mjs#L83-L89)

---

## 2. Immutable Apply, Reconcile and Repair Artifacts

Before interacting with production databases, CI pipelines compile verified deployment artifacts. `scripts/build-aurion-production-apply-artifact.mjs` bundles esbuild-compiled CommonJS wrappers (`bin/apply.cjs`, `bin/repair.cjs`, `bin/reconcile.cjs`) along with explicit Drizzle migration files and metadata checksums (`checksums.sha256`).

```mermaid
graph TD
    subgraph "Source Space"
      Scripts["scripts/reconcile-aurion-production-schema.ts"]
      ApplyScript["scripts/apply-aurion-production-schema.ts"]
      RepairScript["scripts/repair-aurion-production-schema.ts"]
    end
    subgraph "Code Entity Space"
      Bundler["scripts/build-aurion-production-apply-artifact.mjs"]
      Verifier["deploy/verify-aurion-production-schema-apply-artifact.mjs"]
      Artifact["dist-production-apply/manifest.json"]
    end
    Scripts -->|Bundles to CommonJS| Bundler
    ApplyScript -->|Bundles to CommonJS| Bundler
    RepairScript -->|Bundles to CommonJS| Bundler
    Bundler -->|Outputs Manifest & Checksums| Artifact
    Artifact -->|Verified By| Verifier
```
*Diagram 2: Immutable Artifact Compilation and Verification*

Sources: [scripts/build-aurion-production-apply-artifact.mjs:75-103](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/build-aurion-production-apply-artifact.mjs#L75-L103), [deploy/verify-aurion-production-schema-apply-artifact.mjs:100-147](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/verify-aurion-production-schema-apply-artifact.mjs#L100-L147)

---

## 3. OIDC-Gated Root Runners and Lifecycle Control

Production database writes are prohibited from general runners. Execution relies on root-owned binaries (`deploy/aurion-production-schema-apply` and `deploy/aurion-production-schema-apply-core`) gated by GitHub Actions OpenID Connect (OIDC) authentication and precise sudoers permissions.

The core shell runner (`deploy/aurion-production-schema-apply-core`) enforces execution phases (`INITIALIZE`, `CONNECT_DATABASE`, `ACQUIRE_LOCK`, `MIGRATE`, `POSTFLIGHT_SCHEMA`), creates pre-execution backups, and writes cryptographically verified execution failure receipts (`deploy/aurion-schema-repair-failure-receipt.mjs`).

Sources: [deploy/aurion-production-schema-apply-core:1-51](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/aurion-production-schema-apply-core#L1-L51), [.github/workflows/aurion-root-schema-apply-artifact-proof.yml:120-147](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-root-schema-apply-artifact-proof.yml#L120-L147)

---

## 4. Automated Backups, Recovery and Fail-Safe Repair

Prior to applying any Drizzle migration set, the pipeline executes a logical database snapshot. If preflight validation or migration execution detects structural drift, journal corruption, or foreign key violations, `deploy/aurion-schema-restore` executes an atomic rollback using the managed backup directory (`/var/backups/echoes-of-aurion/schema-apply`).

Repair mechanics are governed by `scripts/repair-aurion-production-schema.ts` and validated against deterministic schemas defined in `scripts/schema-repair-proof-fixture.mjs`.

Sources: [.github/workflows/aurion-root-schema-apply-artifact-proof.yml:16-28](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-root-schema-apply-artifact-proof.yml#L16-L28), [deploy/aurion-production-schema-apply-core:52-78](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/aurion-production-schema-apply-core#L52-L78)

---

## 5. Live Readback and Reconciliation Workflows

The live readback workflow (`.github/workflows/aurion-production-schema-readback.yml`) and reconciliation script (`scripts/aurionProductionSchemaReconciliation.ts`) perform bounded, read-only analysis of active production tables.

```mermaid
graph LR
    subgraph "Database Space"
      MariaDB["Production MariaDB Instance"]
    end
    subgraph "Code Entity Space"
      ReconcileEngine["scripts/aurionProductionSchemaReconciliation.ts"]
      Runner["/usr/local/sbin/aurion-production-schema-reconcile"]
      StateEval["ReconciliationState Evaluation"]
    end
    MariaDB -->|Observed Schema & Triggers| ReconcileEngine
    ReconcileEngine -->|Compares Against Expected Drizzle Models| StateEval
    Runner -->|Invokes Read-Only Check| ReconcileEngine
    StateEval -->|Outputs ABSENT / MATCH / DRIFT / FAIL_CLOSED| Workflow[production-schema-readback.json]
```
*Diagram 3: Live Readback and Schema Reconciliation Architecture*

The reconciliation module defines four explicit `ReconciliationState` outcomes (`scripts/aurionProductionSchemaReconciliation.ts`):
* `ABSENT_APPLY_REQUIRED`: Target migration tables do not exist in the database.
* `PRESENT_SCHEMA_MATCH`: Observed columns, indexes, and triggers match Drizzle expectations exactly.
* `PRESENT_SCHEMA_DRIFT`: Structural deviations or missing indexes detected.
* `UNREADABLE_FAIL_CLOSED`: Database connection or introspection failure; execution aborts safely.

Sources: [.github/workflows/aurion-production-schema-readback.yml:103-131](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-production-schema-readback.yml#L103-L131), [scripts/aurionProductionSchemaReconciliation.ts:41-46](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/aurionProductionSchemaReconciliation.ts#L41-L46)

---
