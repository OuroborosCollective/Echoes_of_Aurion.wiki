# Causal Receipts and Tick Recording

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aurion-godot-live-bridge.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-godot-live-bridge.yml)
- [.github/workflows/aurion-production-probe-approval-proof.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-production-probe-approval-proof.yml)
- [client/src/components/CausalRecoveryDashboard.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CausalRecoveryDashboard.tsx)
- [drizzle/0069_aurion_combat_victory_events.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0069_aurion_combat_victory_events.sql)
- [godot-client/addons/aurion_bridge/aurion_bridge.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_bridge/aurion_bridge.gd.uid)
- [godot-client/addons/aurion_bridge/aurion_client.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_bridge/aurion_client.gd.uid)
- [godot-client/addons/aurion_bridge/authoring_entry.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_bridge/authoring_entry.gd.uid)
- [godot-client/addons/aurion_bridge/authoring_entry.tscn](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_bridge/authoring_entry.tscn)
- [godot-client/addons/aurion_bridge/edit_dock.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_bridge/edit_dock.gd)
- [godot-client/addons/aurion_bridge/edit_dock.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_bridge/edit_dock.gd.uid)
- [godot-client/addons/aurion_bridge/entity_2d.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_bridge/entity_2d.gd.uid)
- [godot-client/addons/aurion_bridge/entity_3d.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_bridge/entity_3d.gd.uid)
- [godot-client/addons/aurion_bridge/plugin.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_bridge/plugin.gd.uid)
- [scripts/godot/live-bridge-editor-lifecycle.py](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/live-bridge-editor-lifecycle.py)
- [scripts/verify-aurion-production-gameplay.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/verify-aurion-production-gameplay.ts)
- [server/aurionCombatVictoryPersistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCombatVictoryPersistence.ts)
- [server/aurionFinalProductionGate.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionFinalProductionGate.test.ts)
- [server/aurionProductionGameplaySession.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionGameplaySession.ts)
- [server/causality/archiveMemoryBounds.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/archiveMemoryBounds.test.ts)
- [server/causality/archivePacketsMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/archivePacketsMariaDb.test.ts)
- [server/causality/archivePacking.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/archivePacking.test.ts)
- [server/causality/archivePacking.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/archivePacking.ts)
- [server/causality/archivingService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/archivingService.ts)
- [server/causality/causalReceiptV2Persistence.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/causalReceiptV2Persistence.test.ts)
- [server/causality/combatOutboxAtomicMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/combatOutboxAtomicMariaDb.test.ts)
- [server/causality/persistedZoneRecovery.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistedZoneRecovery.ts)
- [server/causality/persistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistence.ts)
- [server/causality/persistenceIdentity.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistenceIdentity.test.ts)
- [server/causality/replayZoneTick.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/replayZoneTick.ts)
- [server/causality/snapshotReconciliationService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/snapshotReconciliationService.ts)
- [server/causality/tickRecorder.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/tickRecorder.ts)
- [server/godotBridge/PROVENANCE.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/godotBridge/PROVENANCE.md)
- [server/godotBridge/aurionAdapter.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/godotBridge/aurionAdapter.test.ts)
- [server/godotBridge/bridge/downstream.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/godotBridge/bridge/downstream.ts)
- [server/zoneTickGcParityBenchmark.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneTickGcParityBenchmark.test.ts)

</details>



### Purpose and Scope
This document details the causal receipt infrastructure and tick recording subsystems within the Echoes of Aurion backend (`server/causality/`). The scope covers synchronous 10Hz tick capture (`AurionTickRecorder`), schema v2 receipt serialization, durable transaction-safe persistence via MariaDB (`MariaDBCausalPersistenceAdapter`), bounded archive packing (`BoundedCausalArchivePacker`), and offline zone reconstruction and snapshot reconciliation (`restorePersistedZoneHead`).

Sources: `server/causality/tickRecorder.ts`, `server/causality/persistence.ts`, `server/causality/persistedZoneRecovery.ts`

---

## 1. Synchronous Tick Capture and Persistence Queue (`AurionTickRecorder`)

The `AurionTickRecorder` class manages the lifecycle of tick evidence within an authoritative zone runtime. When a zone advances via `tick()`, immutable cryptographic receipts, input intents, pre-states, and post-states are captured synchronously.

Key mechanics include:
* **Synchronous Capture**: `enqueueTick(...)` snapshots the computed tick evidence immediately, ensuring simulation execution is never blocked by downstream database latency [server/causality/tickRecorder.ts:81-86](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/tickRecorder.ts#L81-L86).
* **Asynchronous Persistence Chain**: Recorded entries are queued onto an internal `persistenceChain` promise queue that serializes writes to the configured `CausalPersistenceAdapter` [server/causality/tickRecorder.ts:88-90](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/tickRecorder.ts#L88-L90).
* **Observer Notifications**: `observeCommittedTicks(...)` registers subscribers that are notified after durable readback confirms the persistence write, protecting observers from uncommitted state [server/causality/tickRecorder.ts:71-74](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/tickRecorder.ts#L71-L74).

```mermaid
graph TD
    subgraph "Simulation Runtime"
        Zone["AuthoritativeMovementZone"] -->|enqueueTick| Recorder["AurionTickRecorder"]
    end
    subgraph "Capture & Queue"
        Recorder -->|snapshotRecordedEntry| Memory["In-Memory Ring Buffer"]
        Recorder -->|persistenceChain| AsyncQueue["Async Queue"]
    end
    subgraph "Durable Storage"
        AsyncQueue -->|saveReceipt| Adapter["MariaDBCausalPersistenceAdapter"]
    end
    
    classDef default stroke:#000,fill:none;
```
*Figure 1: Tick recording and asynchronous write pipeline.*

Sources: `server/causality/tickRecorder.ts:57-120`

---

## 2. Causal Receipt v2 Persistence and MariaDB Adapter

The backend uses MariaDB to persist causal receipts, combat evidence, and zone checkpoints [server/causality/persistence.ts:67-110](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistence.ts#L67-L110). The database schema accommodates both v1 and v2 receipts, storing complex v2 stage-by-stage breakdowns as serialized JSON columns (`stageReceiptsJson`).

### Persistence Implementation Details
* **Idempotent Upserts**: `saveReceipt(...)` wraps receipt insertion and combat outbox writes in a database transaction [server/causality/persistence.ts:75-109](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistence.ts#L75-L109). If a natural key constraint collision occurs, it validates existing rows against incoming hashes to guarantee idempotency without altering historical primary keys [server/causality/persistence.ts:88-105](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistence.ts#L88-L105).
* **Compact Hashed IDs**: Persistence identifiers for receipts and checkpoints are derived using SHA-256 digests (`causalReceiptPersistenceId` and `causalCheckpointPersistenceId`), ensuring bounded key lengths independent of raw zone string lengths [server/causality/persistence.ts:38-65](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistence.ts#L38-L65).

```mermaid
graph TD
    Adapter["MariaDBCausalPersistenceAdapter"] -->|db.transaction| Tx["MariaDB Transaction"]
    Tx -->|insert| Receipts["aurionCausalTickReceipts"]
    Tx -->|persist| Combat["persistAurionCombatVictoryEvidenceInTransaction"]
    Receipts -->|on collision| Check["Validate Natural Key Hash"]
    Check -->|match| Pass["Idempotent Success"]
    Check -->|mismatch| Err["CAUSAL_RECEIPT_CONFLICT"]

    classDef default stroke:#000,fill:none;
```
*Figure 2: MariaDB persistence transaction workflow for causal receipts.*

Sources: `server/causality/persistence.ts:34-136`, `server/causality/causalReceiptV2Persistence.test.ts:25-102`

---

## 3. Archiving and Payload Packing

To prevent unbounded storage growth in long-running zones, receipts are packed and archived [server/causality/persistence.ts:28](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistence.ts#L28). 

* **Bounded Packaging**: The `BoundedCausalArchivePacker` groups historical tick receipts into fixed-size byte packets (`CAUSAL_ARCHIVE_PACKET_MAX_BYTES`) [server/causality/persistence.ts:28](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistence.ts#L28) to maintain predictable query performance.
* **Archive Hash Integrity**: Each packed bundle generates a verifiable archive cryptographic root (`causalArchiveHash`) stored alongside compressed payload segments in `aurionCausalArchive` [server/causality/persistence.ts:28](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistence.ts#L28).

Sources: `server/causality/persistence.ts:28`, `server/causality/tickRecorder.ts:38-39`

---

## 4. Snapshot Reconciliation and Zone Recovery

When an inactive zone is brought online or evaluated after a crash, `restorePersistedZoneHead` reconstructs its state entirely from verified MariaDB checkpoints and receipt chains [server/causality/persistedZoneRecovery.ts:25-30](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistedZoneRecovery.ts#L25-L30).

### Recovery Verification Sequence
1. **Head Validation**: Fetches the latest receipt for `zoneId`, confirming cryptographic integrity (`computeReceiptHash`) and scope identity (`GLOBAL_WORLD_ID`) [server/causality/persistedZoneRecovery.ts:32-38](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistedZoneRecovery.ts#L32-L38).
2. **Checkpoint Selection**: Locates the nearest checkpoint at or before the latest tick, ensuring snapshot hashes match canonical state hashes [server/causality/persistedZoneRecovery.ts:40-47](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistedZoneRecovery.ts#L40-L47).
3. **Tail Replay**: Queries all intervening recorded ticks (`getTicksInRange`) and re-executes each tick using `replayZoneTick` [server/causality/persistedZoneRecovery.ts:62-75](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistedZoneRecovery.ts#L62-L75).
4. **Presence Gate**: Verifies that replayed state has zero active players during cold recovery, requiring explicit session re-attachment [server/causality/persistedZoneRecovery.ts:83](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistedZoneRecovery.ts#L83).

```mermaid
graph TD
    Start["restorePersistedZoneHead"] -->|getLatestReceipt| Head["Validate Receipt Head"]
    Head -->|getCheckpointAtOrBefore| Checkpoint["Validate Checkpoint Anchor"]
    Checkpoint -->|getTicksInRange| Tail["Fetch Receipt Tail"]
    Tail -->|replayZoneTick loop| Replay["Re-execute Tick Transitions"]
    Replay -->|state match| Restore["zone.restorePersistedHead"]
    Replay -->|divergence| Err["Throw REPLAY_FAILED"]

    classDef default stroke:#000,fill:none;
```
*Figure 3: Zone recovery and deterministic replay pipeline.*

Sources: `server/causality/persistedZoneRecovery.ts:25-86`, `server/causality/replayZoneTick.ts:98-172`

---
