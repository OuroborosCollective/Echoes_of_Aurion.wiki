# World Causal Root and Global Reconciliation

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aim290-renderer-recovery.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim290-renderer-recovery.yml)
- [.gitkeep](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.gitkeep)
- [.prettierrc](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.prettierrc)
- [ITCHIO_RELEASE.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/ITCHIO_RELEASE.md)
- [README.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/README.md)
- [SUMMARY.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/SUMMARY.md)
- [bun.lock](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/bun.lock)
- [client/src/components/GlobalStateReconciliationDashboard.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/GlobalStateReconciliationDashboard.tsx)
- [client/src/xaurion/core/WebGpuRenderer.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/WebGpuRenderer.ts)
- [client/src/xaurion/integration/ConfirmedChunkProjection.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/ConfirmedChunkProjection.ts)
- [docs/aurion-world-causal-root.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/aurion-world-causal-root.md)
- [docs/aurion-world-chunk-projection-v2.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/aurion-world-chunk-projection-v2.md)
- [docs/migrations/AIM290_RENDERER_RECOVERY.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/AIM290_RENDERER_RECOVERY.md)
- [e2e/aim290.rendererRecovery.spec.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/aim290.rendererRecovery.spec.ts)
- [fixtures/causality/aurion-world-root-step22.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/fixtures/causality/aurion-world-root-step22.json)
- [patchnotes/README.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/patchnotes/README.md)
- [patchnotes/github-patchnotes-automation.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/patchnotes/github-patchnotes-automation.md)
- [scripts/read-aurion-world-root.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/read-aurion-world-root.ts)
- [server/causality/globalStateReconciliationService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/globalStateReconciliationService.ts)
- [server/causality/worldCausalRootService.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/worldCausalRootService.test.ts)
- [server/causality/worldCausalRootService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/worldCausalRootService.ts)
- [server/routes/causalityRouter.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routes/causalityRouter.ts)
- [server/threeVersionShippingContract.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/threeVersionShippingContract.test.ts)
- [server/worldChunkProjectionRuntime.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldChunkProjectionRuntime.test.ts)

</details>



## Purpose and Scope
This page details the implementation of zone epoch roots, world causal root computation, global state proofs, the global reconciliation daemon, and its administrative dashboard within Echoes of Aurion. These subsystems ensure that all zone simulation ticks are deterministically aggregated into immutable world epochs, backed by cryptographic proofs stored in MariaDB, and continuously verified against historical receipts.

Sources: [server/causality/worldCausalRootService.ts:1-203](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/worldCausalRootService.ts#L1-L203), [server/causality/globalStateReconciliationService.ts:1-110](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/globalStateReconciliationService.ts#L1-L110)

---

## 1. Zone Epoch Roots and Causal Receipt Chains

Zone epoch roots compress linear sequences of causal zone tick receipts into a single verifiable cryptographic commitment. Individual zone ticks are recorded in `aurionCausalTickReceipts`, maintaining chaining through `previousReceiptHash` and `receiptHash`.

When an epoch concludes, `computeZoneEpochRoot` aggregates these tick references over a defined block range `[fromTick, toTick]` for a specific zone ID. The receipt chain is validated for strict monotonic tick ordering, complete coverage, and rule-set consistency.

```mermaid
graph TD
    sub5[""AurionZoneReceiptReference[]""] -->|Passed to| sub6[""computeZoneEpochRoot""]
    sub6 -->|Produces| sub7[""ZoneEpochRoot Commitment""]
    sub7 -->|Stored in| sub8[""aurionCausalTickReceipts""]

    classDef default stroke:#000,fill:#fff;
```
*Figure 1: Zone Epoch Root Aggregation Pipeline*

Sources: [server/causality/worldCausalRootService.ts:52-62](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/worldCausalRootService.ts#L52-L62), [shared/aurionWorldCausalRootContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionWorldCausalRootContract.ts)

---

## 2. World Causal Root Computation and Replay Service

The world causal root combines epoch roots across all active world zones into a unified global cryptographic proof. This calculation is governed by `computeWorldCausalRoot` and executed via `AurionWorldCausalRootService`.

To prevent expensive repeated recomputation of immutable historical epochs, `VerifiedEpochReplayCache` caches successful replay verifications with bounded LRU capacity and time-to-live expiration.

```mermaid
graph TD
    sub9[""AurionWorldCausalRootService.replay""] -->|Queries| sub10[""VerifiedEpochReplayCache""]
    sub10 -->|Cache Miss| sub11[""aurionGlobalStateProofs""]
    sub11 -->|Fetches Zone Receipts| sub12[""aurionCausalTickReceipts""]
    sub12 -->|Computes Roots| sub13[""computeWorldCausalRoot""]
    sub13 -->|Returns Verdict| sub14[""WorldCausalRootReplayVerdict""]

    classDef default stroke:#000,fill:#fff;
```
*Figure 2: Epoch Replay and Caching Architecture*

| Service / Class | Responsibility | File Path |
| --- | --- | --- |
| `AurionWorldCausalRootService` | Reconstructs and verifies world causal roots for past epochs. | `server/causality/worldCausalRootService.ts` |
| `VerifiedEpochReplayCache` | Coalesces concurrent replays and caches verified epoch verdicts. | `server/causality/worldCausalRootService.ts` |

Sources: [server/causality/worldCausalRootService.ts:25-133](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/worldCausalRootService.ts#L25-L133)

---

## 3. Global State Proofs and Persistence Schema

Global state proofs and epoch receipts persist historical cryptographic evidence to MariaDB. The schema is defined across causality tables and global world epoch tables.

- `aurionGlobalStateProofs`: Stores the serialized JSON proof (`globalProofJson`), computed hash (`globalProofHash`), and epoch number.
- `aurionGlobalWorldEpochReceipts`: Binds world epoch boundaries to underlying transaction sets.

Sources: [drizzle/aurionCausalitySchema.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/aurionCausalitySchema.ts), [drizzle/schema.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/schema.ts)

---

## 4. The Global State Reconciliation Daemon

The background reconciliation daemon is managed by `AurionGlobalStateReconciliationService`. It runs periodically (every 30 seconds) to inspect the latest world epochs and verify their causal continuity.

```typescript
// Core verification loop excerpt from AurionGlobalStateReconciliationService
const verdict = await worldCausalRootService.read(worldId, epoch);
const verified = verdict.status === "MATCH" && verdict.worldRootHash === proof.globalProofHash;
```

If a divergence is detected between stored proofs and recomputed receipt trees, the daemon updates its truth status to `UNPROVABLE` with a corresponding divergence reason, while maintaining fail-closed behavior without modifying game state.

Sources: [server/causality/globalStateReconciliationService.ts:20-108](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/globalStateReconciliationService.ts#L20-L108)

---

## 5. Reconciliation Dashboard and UI Integration

The reconciliation dashboard provides administrative visibility into the health of global causal proofs and zone epoch validation states. It interfaces with tRPC endpoints exposed via `causalityRouter`.

| tRPC Procedure | Input Schema | Return Type | Role |
| --- | --- | --- | --- |
| `causalityRouter.getReadbackStatus` | None | `ReadbackStatus` | Returns global readback and validation status. |
| `causalityRouter.planRecovery` | `{ zoneId: string }` | `RecoveryPlan` | Plan-only repair projection for divergent receipts. |
| `causalityRouter.oracleRange` | `{ zoneId, fromTick, toTick }` | `OracleRangeVerdict` | Sparse-checkpoint range replay verification. |

Sources: [client/src/components/GlobalStateReconciliationDashboard.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/GlobalStateReconciliationDashboard.tsx), [server/routes/causalityRouter.ts:21-133](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routes/causalityRouter.ts#L21-L133)

---
