# Database Layer: Drizzle Schema and Persistence

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [client/src/index.css](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/index.css)
- [client/src/xaurion/components/Ax1InventoryModal.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/Ax1InventoryModal.tsx)
- [client/src/xaurion/components/InventoryModal.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/InventoryModal.tsx)
- [drizzle/0056_aurion_temporal_history_v1.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0056_aurion_temporal_history_v1.sql)
- [drizzle/0057_aurion_economic_ledger_v2.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0057_aurion_economic_ledger_v2.sql)
- [drizzle/aurionCausalitySchema.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/aurionCausalitySchema.ts)
- [drizzle/meta/_journal.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/meta/_journal.json)
- [drizzle/schema.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/schema.ts)
- [scripts/explain-aurion-history.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/explain-aurion-history.ts)
- [scripts/read-aurion-history.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/read-aurion-history.ts)
- [server/aurionAcegEquipmentAuthority.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionAcegEquipmentAuthority.test.ts)
- [server/aurionAcegEquipmentAuthority.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionAcegEquipmentAuthority.ts)
- [server/db.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/db.ts)
- [server/history/aurionTemporalEventPersistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalEventPersistence.ts)
- [server/history/causalHistoryExplainService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/causalHistoryExplainService.ts)
- [server/history/historicalWorldStateService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/historicalWorldStateService.ts)
- [server/playerUiMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/playerUiMariaDb.test.ts)
- [server/playerUiPersistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/playerUiPersistence.ts)
- [server/playerUiProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/playerUiProtocol.test.ts)
- [server/routers.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routers.ts)
- [server/worldEpochReaction.e2e.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldEpochReaction.e2e.test.ts)
- [server/zoneCombatEquipmentMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneCombatEquipmentMariaDb.test.ts)
- [server/zoneCombatPersistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneCombatPersistence.ts)
- [shared/aurionEconomicEventContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionEconomicEventContract.ts)
- [shared/aurionTemporalEventContract.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionTemporalEventContract.test.ts)
- [shared/aurionTemporalEventContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionTemporalEventContract.ts)
- [shared/playerUiProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/playerUiProtocol.ts)

</details>



## Purpose and Scope
This document details the database layer for *Echoes of Aurion*, focusing on the Drizzle ORM schema modules, migration journals, server-side persistence helpers, and transaction isolation patterns. Persistence is anchored to a MariaDB database backend via `drizzle-orm/mysql2`, enforcing strict append-only constraints, cryptographic hash verification, and repeatable-read transactional boundaries for player profiles, inventory states, and causal ledgers.

Sources: `[server/db.ts:1-59]`, `[drizzle/schema.ts:1-131]`, `[drizzle/aurionCausalitySchema.ts:1-123](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/aurionCausalitySchema.ts#L1-L123)`

---

## 1. Schema Modules and Database Organization
The database schema is partitioned into core user and gameplay tables, causality schemas, and economic ledger modules. 

- **Core User & Profile Tables**: `users`, `localCredentials`, `playerProfiles`, and `gatewaySessions` define identity, local passwords, level/experience metrics, and authorized MCP gateway sessions `[drizzle/schema.ts:9-100](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/schema.ts#L9-L100)`.
- **Causality & Temporal Schemas**: `aurionCausalTickReceipts`, `aurionCausalCheckpoints`, `aurionReplayRuns`, and `aurionCrossZoneTransfers` record authoritative zone ticks, pre/post state hashes, and cross-zone entity handovers `[drizzle/aurionCausalitySchema.ts:5-106](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/aurionCausalitySchema.ts#L5-L106)`. Temporal history tables (`aurionTemporalEvents`, `aurionTemporalEventSubjects`, `aurionTemporalEventPredecessors`) record historical world transitions `[server/history/aurionTemporalEventPersistence.ts:1-41](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalEventPersistence.ts#L1-L41)`.
- **Economic Ledger V2**: Implemented via migration `0057`, tables like `aurionEconomicEvents`, `aurionEconomicResourceDeltas`, and `aurionEconomicAssetTransitions` enforce immutable accounting over trade, loot, market transactions, and guild banking `[drizzle/0057_aurion_economic_ledger_v2.sql:1-47](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0057_aurion_economic_ledger_v2.sql#L1-L47)`. MySQL triggers ensure that update and delete operations on economic ledger tables fail closed with `AURION_ECONOMIC_LEDGER_APPEND_ONLY` `[drizzle/0057_aurion_economic_ledger_v2.sql:48-59](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0057_aurion_economic_ledger_v2.sql#L48-L59)`.

```mermaid
graph TD
  sub5["Player & Core State"]
  sub5 --> users["users (drizzle/schema.ts)"]
  users --> playerProfiles["playerProfiles (drizzle/schema.ts)"]
  playerProfiles --> itemInstances["itemInstances / aurionItemInstancesV2"]

  sub6["Causality & Temporal Ledger"]
  sub6 --> aurionCausalTickReceipts["aurionCausalTickReceipts (drizzle/aurionCausalitySchema.ts)"]
  sub6 --> aurionTemporalEvents["aurionTemporalEvents (drizzle/aurionCausalitySchema.ts)"]

  sub7["Economic Ledger V2"]
  sub7 --> aurionEconomicEvents["aurionEconomicEvents (drizzle/0057_aurion_economic_ledger_v2.sql)"]
  aurionEconomicEvents --> aurionEconomicResourceDeltas["aurionEconomicResourceDeltas"]
  aurionEconomicEvents --> aurionEconomicAssetTransitions["aurionEconomicAssetTransitions"]
```
*Figure 1: Conceptual mapping from game domain entities to Drizzle ORM schema modules and SQL table definitions.*

Sources: `[drizzle/schema.ts:9-100]`, `[drizzle/aurionCausalitySchema.ts:5-106]`, `[drizzle/0057_aurion_economic_ledger_v2.sql:1-59](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0057_aurion_economic_ledger_v2.sql#L1-L59)`

---

## 2. Migration Journal and Governance
Schema evolution is strictly governed via Drizzle migration waves tracked in `[drizzle/meta/_journal.json]`. The journal contains sequential entries defining index changes, table additions (e.g. `0000_oval_fenris` through `0038_aurion_world_chunk_delta_conflicts` and economic ledger waves), and breakpoint flags `[drizzle/meta/_journal.json:1-279](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/meta/_journal.json#L1-L279)`.

- **Migration Entries**: Each migration file records an incremental `idx`, a Drizzle `version`, timestamp `when`, and a unique string `tag`.
- **Execution Pipeline**: Migrations are applied via automated governance scripts that inspect the database engine state, verifying that InnoDB tables and foreign key constraints remain intact during schema promotion waves `[server/worldEpochReaction.e2e.test.ts:76-80](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldEpochReaction.e2e.test.ts#L76-L80)`.

Sources: `[drizzle/meta/_journal.json:1-279]`, `[server/worldEpochReaction.e2e.test.ts:76-80](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldEpochReaction.e2e.test.ts#L76-L80)`

---

## 3. Server-Side Persistence Helpers and Transaction Patterns
Data modifications that span multiple relational tables (such as inventory transactions, player UI state synchronization, and temporal event appends) execute inside strict database transaction blocks (`db.transaction()`).

- **Player UI and Equipment Persistence**: `readControlSettings` and `readUi` execute within a repeatable-read transaction boundary to ensure atomic consistency across player settings, bag contents, and paperdoll equipment slots `[server/playerUiPersistence.ts:46-98](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/playerUiPersistence.ts#L46-L98)`.
- **Temporal Event Appends**: `appendTemporalEventInTransaction` validates predecessor references, checks cryptographic payload integrity via `verifyTemporalEventIntegrity`, and writes to `aurionTemporalEvents`, `aurionTemporalEventSubjects`, and `aurionTemporalEventPredecessors` atomically `[server/history/aurionTemporalEventPersistence.ts:65-92](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalEventPersistence.ts#L65-L92)`.

```mermaid
sequenceDiagram
  participant Client as "Client / tRPC Procedure"
  participant Router as "server/routers.ts"
  participant DbModule as "server/db.ts / Persistence Module"
  participant Drizzle as "drizzle-orm Connection"
  participant MariaDB as "MariaDB InnoDB Storage"

  Client->>Router: "Invoke Procedure (e.g. inventory / temporal write)"
  Router->>DbModule: "Execute Transaction Wrapper"
  DbModule->>Drizzle: "db.transaction(async tx => { ... })"
  Drizzle->>MariaDB: "BEGIN TRANSACTION"
  MariaDB-->>Drizzle: "Acknowledge Transaction Start"
  Drizzle->>MariaDB: "Execute Select with FOR UPDATE / Insert Statements"
  MariaDB-->>Drizzle: "Return Row Data / Confirm Write"
  Drizzle->>DbModule: "Verify Readback & Integrity Hashes"
  DbModule->>MariaDB: "COMMIT"
  MariaDB-->>DbModule: "Transaction Committed"
  DbModule-->>Router: "Return Immutable Result / Receipt"
  Router-->>Client: "Response Success"
```
*Figure 2: Sequence flow illustrating transactional persistence and integrity verification across server routers and database adapters.*

Sources: `[server/routers.ts:1-98]`, `[server/playerUiPersistence.ts:46-98]`, `[server/history/aurionTemporalEventPersistence.ts:65-100](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalEventPersistence.ts#L65-L100)`

---
