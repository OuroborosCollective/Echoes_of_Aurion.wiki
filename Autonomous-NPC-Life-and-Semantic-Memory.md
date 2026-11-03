# Autonomous NPC Life and Semantic Memory

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aim251-profession-migrations.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim251-profession-migrations.yml)
- [.github/workflows/aim293-npc-action-gateway.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim293-npc-action-gateway.yml)
- [.github/workflows/aim294-semantic-memory-graph-v2.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim294-semantic-memory-graph-v2.yml)
- [client/src/xaurion/core/RuntimeFrameLoop.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/RuntimeFrameLoop.test.ts)
- [client/src/xaurion/core/RuntimeFrameLoop.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/RuntimeFrameLoop.ts)
- [docs/migrations/AIM263_NPC_RECEIPT_RECOVERY.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/AIM263_NPC_RECEIPT_RECOVERY.md)
- [scripts/verify-autonomous-npc-life-runtime.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/verify-autonomous-npc-life-runtime.mjs)
- [server/aim245LivingWorld.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim245LivingWorld.test.ts)
- [server/aim263NpcMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim263NpcMariaDb.test.ts)
- [server/aim263NpcPersistence.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim263NpcPersistence.test.ts)
- [server/aim293NpcActionGatewayContract.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim293NpcActionGatewayContract.test.ts)
- [server/aim293NpcActionGatewayMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim293NpcActionGatewayMariaDb.test.ts)
- [server/aurion/economicEventAggregator.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/economicEventAggregator.ts)
- [server/aurion/livingHistoryLoop.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/livingHistoryLoop.ts)
- [server/aurion/npc/ax1LivingWorldProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/npc/ax1LivingWorldProtocol.ts)
- [server/aurion/npc/semanticMemoryGraph.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/npc/semanticMemoryGraph.ts)
- [server/aurion/npc/semanticProvenanceIdentity.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/npc/semanticProvenanceIdentity.test.ts)
- [server/aurion/npcConcurrentLifecycleRuntime.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/npcConcurrentLifecycleRuntime.ts)
- [server/aurion/npcLifeDegradationMonitor.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/npcLifeDegradationMonitor.test.ts)
- [server/aurion/npcLifeDegradationMonitor.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/npcLifeDegradationMonitor.ts)
- [server/autonomousNpcLifeDegradationLog.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/autonomousNpcLifeDegradationLog.test.ts)
- [server/autonomousNpcLifeMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/autonomousNpcLifeMariaDb.test.ts)
- [server/autonomousNpcLifeRuntime.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/autonomousNpcLifeRuntime.ts)
- [server/ax1LivingWorldProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/ax1LivingWorldProtocol.ts)
- [server/ax1LivingWorldRuntime.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/ax1LivingWorldRuntime.ts)
- [server/npcHistoricalDecisionProvenanceMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/npcHistoricalDecisionProvenanceMariaDb.test.ts)
- [server/npcLifeProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/npcLifeProtocol.ts)
- [server/npcPersistenceProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/npcPersistenceProtocol.ts)
- [server/starterVillageNpcResidence.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/starterVillageNpcResidence.test.ts)
- [server/starterVillageNpcResidence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/starterVillageNpcResidence.ts)
- [server/wasdAurionRuntime.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/wasdAurionRuntime.ts)
- [server/wasdSemanticGraphV2Persistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/wasdSemanticGraphV2Persistence.ts)

</details>



## Purpose and Scope
This page details the implementation of autonomous Non-Player Character (NPC) life, needs resolution, semantic memory graphs, information propagation, and the merchant action gateway within the Echoes of Aurion backend architecture. It covers the authoritative runtime pacing tied to zone ticks, the Living History Loop orchestrating regional merchant hubs, the storage and verification of multi-memory capsules, and the vendored `wasd-npc` domain contracts.

---

## 1. Autonomous NPC Life Runtime and Living History Loop

The autonomous NPC life runtime is paced by authoritative zone ticks rather than wall-clock time (`Date.now()`). The runtime coordinates four regional merchant NPCs across designated hub zones through the Living History Loop (`server/aurion/livingHistoryLoop.ts:39-52`).

The primary entry point is `createAutonomousNpcLifeRuntime` defined in `server/autonomousNpcLifeRuntime.ts:93-111`. It evaluates active database connectivity, tracks cycle progression, and delegates execution to `executeLivingHistoryCycle` every 600 zone ticks (`server/autonomousNpcLifeRuntime.ts:18-18`).

```mermaid
graph TD
    sub5["Zone Tick Pacing"] -->|tick trigger| sub1["createAutonomousNpcLifeRuntime\nserver/autonomousNpcLifeRuntime.ts"]
    sub1 -->|invokes| sub2["executeLivingHistoryCycle\nserver/aurion/livingHistoryLoop.ts"]
    sub2 --> sub3["observe() -> decide() -> act()"]
    sub3 --> sub4["resolveAndRecordAx1LivingWorld\nserver/ax1LivingWorldRuntime.ts"]
    sub4 --> sub6["aurionWorldResolutions Table"]
    
    style sub1 fill:none,stroke:#000,stroke-width:1px
    style sub2 fill:none,stroke:#000,stroke-width:1px
    style sub4 fill:none,stroke:#000,stroke-width:1px
```
*Diagram 1: Living History Cycle Flow and Code Entity Mapping*

Sources: `server/autonomousNpcLifeRuntime.ts:18-111]`, `server/aurion/livingHistoryLoop.ts:39-92]()`

---

## 2. Needs Resolution and Environmental Feedback

NPC needs (safety, resources, belonging, status, wealth, power) dynamically shift in response to environmental changes and world reactions (`server/aurion/livingHistoryLoop.ts:120-189`). When a world reaction occurs (e.g., a storm, ashfall, or threat delta), `deriveNeedEventsFromWorldReaction` generates corresponding need adjustment events (`server/aurion/livingHistoryLoop.ts:120-130`).

The deterministic computation of needs and goal selection is executed by `resolveNpcNeeds` and `decideNpcGoal` (`server/wasdAurionRuntime.ts:20-29`). These functions ingest previous memory states and current telemetry to calculate deterministic behavior vectors.

Sources: `server/aurion/livingHistoryLoop.ts:120-189]`, `server/wasdAurionRuntime.ts:14-30]()`

---

## 3. Semantic Memory Graphs and Provenance V2

NPCs maintain structured memory through `NpcSemanticMemoryGraph` objects (`server/aurion/npc/semanticMemoryGraph.ts:105-116`). The graph consists of nodes (`NpcSemanticGraphNode`) and edges (`NpcSemanticGraphEdge`) constrained by limits defined in `NPC_SEMANTIC_GRAPH_LIMITS` (`server/aurion/npc/semanticMemoryGraph.ts:23-34`).

Persistence and verification of semantic memory graphs are managed by `server/wasdSemanticGraphV2Persistence.ts`, which interacts with Drizzle schema tables such as `aurionSemanticGraphReceiptsV2`, `aurionSemanticGraphNodesV2`, `aurionSemanticGraphEdgesV2`, and `aurionSemanticGraphProvenanceV2` (`server/wasdSemanticGraphV2Persistence.ts:3-15`).

```mermaid
graph TD
    sub1["NpcSemanticMemoryGraph\nserver/aurion/npc/semanticMemoryGraph.ts"] -->|compiled via| sub2["compileNpcSemanticMemoryGraph\nserver/wasdNpcCapsule"]
    sub2 --> sub3["aurionSemanticGraphReceiptsV2\ndrizzle/schema.ts"]
    sub3 --> sub4["aurionSemanticGraphNodesV2\ndrizzle/schema.ts"]
    sub3 --> sub5["aurionSemanticGraphEdgesV2\ndrizzle/schema.ts"]
    sub3 --> sub6["aurionSemanticGraphProvenanceV2\ndrizzle/schema.ts"]
    
    style sub1 fill:none,stroke:#000,stroke-width:1px
    style sub3 fill:none,stroke:#000,stroke-width:1px
```
*Diagram 2: Semantic Memory Graph Persistence and Provenance Architecture*

Sources: `server/aurion/npc/semanticMemoryGraph.ts:21-116]`, `server/wasdSemanticGraphV2Persistence.ts:1-16]()`

---

## 4. Merchant Action Gateway and Transaction Persistence

The merchant action gateway arbitrates autonomous economic decisions, trades, and caravan deployments (`server/aim293NpcActionGatewayContract.test.ts:96-117`). Confirmed merchant actions are executed via `executeConfirmedMerchantAction` and verified through `readConfirmedMerchantActionSource` (`server/npcActionGatewayPersistence.ts`).

Transactions are strictly validated against epoch states (`aurionNpcActionEpochStates`) ensuring fail-closed behavior on inventory shortages or evidence drift (`server/aim293NpcActionGatewayContract.test.ts:118-123`). Effect readbacks and memory links are recorded atomically within database transactions (`server/aim293NpcActionGatewayMariaDb.test.ts:110-130`).

Sources: `server/aim293NpcActionGatewayContract.test.ts:96-146]`, `server/aim293NpcActionGatewayMariaDb.test.ts:110-130]()`

---
