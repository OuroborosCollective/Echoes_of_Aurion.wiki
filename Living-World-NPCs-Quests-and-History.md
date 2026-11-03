# Living World: NPCs, Quests and History

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aim294-semantic-memory-graph-v2.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim294-semantic-memory-graph-v2.yml)
- [.github/workflows/aurion-live-godot-view-parity.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-live-godot-view-parity.yml)
- [docs/godot/LIVE_WORLD_VISUAL_PARITY.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/godot/LIVE_WORLD_VISUAL_PARITY.md)
- [godot-client/net/api/quest_npc_api.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/api/quest_npc_api.gd)
- [godot-client/tests/test_living_history_projection.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_living_history_projection.gd)
- [godot-client/tests/test_quest_npc_api_runtime.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_quest_npc_api_runtime.gd)
- [godot-client/world/living_history_projection.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/world/living_history_projection.gd)
- [scripts/godot/live_view_parity.py](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/live_view_parity.py)
- [scripts/godot/quest-npc-api-runtime.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/quest-npc-api-runtime.mjs)
- [scripts/godot/test_live_view_parity.py](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/test_live_view_parity.py)
- [server/aurion/civilizationService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/civilizationService.ts)
- [server/aurion/economicEventAggregator.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/economicEventAggregator.ts)
- [server/aurion/livingHistoryLoop.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/livingHistoryLoop.ts)
- [server/aurion/npc/semanticMemoryGraph.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/npc/semanticMemoryGraph.ts)
- [server/aurion/npc/semanticProvenanceIdentity.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/npc/semanticProvenanceIdentity.test.ts)
- [server/aurion/npcConcurrentLifecycleRuntime.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/npcConcurrentLifecycleRuntime.ts)
- [server/aurion/npcLifeDegradationMonitor.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/npcLifeDegradationMonitor.test.ts)
- [server/aurion/npcLifeDegradationMonitor.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/npcLifeDegradationMonitor.ts)
- [server/aurionCivilizationHistoryPersistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCivilizationHistoryPersistence.ts)
- [server/autonomousNpcLifeDegradationLog.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/autonomousNpcLifeDegradationLog.test.ts)
- [server/autonomousNpcLifeRuntime.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/autonomousNpcLifeRuntime.ts)
- [server/glbSmartUpload.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbSmartUpload.ts)
- [server/livingHistoryGodotMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/livingHistoryGodotMariaDb.test.ts)
- [server/npcHistoricalDecisionProvenanceMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/npcHistoricalDecisionProvenanceMariaDb.test.ts)
- [server/wasdSemanticGraphV2Persistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/wasdSemanticGraphV2Persistence.ts)

</details>



## Purpose and Scope

This page provides a high-level overview of the simulation systems that make the world of *Echoes of Aurion* persistent, reactive, and historically grounded. These systems coordinate autonomous non-player characters (NPCs), procedural quest generation and runtime execution, civilization progression and historical collapse loops, investigation deduction frameworks, and starter village context retrieval.

As a parent page, this document summarizes the architectural responsibilities of each subsystem and points to dedicated child pages for detailed specifications, persistence contracts, and router implementations.

Sources: [`server/autonomousNpcLifeRuntime.ts:1-60`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/autonomousNpcLifeRuntime.ts:1-60`) [`server/aurion/civilizationService.ts:1-37`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/aurion/civilizationService.ts:1-37`)

---

## Architecture of Living Simulation Systems

The living world architecture couples authoritative backend simulation loops with reactive client projections. Autonomous NPCs evaluate needs and execute actions via the server gateway; civilizations progress, collapse, and trigger ruin transformations; and quest structures enforce causal closures.

```mermaid
graph TD
    subgraph NaturalLanguageSpace ["Natural Language Space"]
        A["Autonomous NPC Life"]
        B["Living History & Civilization"]
        C["Quest Compiler"]
        D["Investigation Journal"]
    end

    subgraph CodeEntitySpace ["Code Entity Space"]
        E["server/autonomousNpcLifeRuntime.ts"]
        F["server/aurion/civilizationService.ts"]
        G["server/aurionCivilizationHistoryPersistence.ts"]
        H["server/glbSmartUpload.ts"]
    end

    A --> E
    B --> F
    B --> G
    C --> H
```
Sources: [`server/autonomousNpcLifeRuntime.ts:1-72`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/autonomousNpcLifeRuntime.ts:1-72`) [`server/aurion/civilizationService.ts:1-37`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/aurion/civilizationService.ts:1-37`) [`server/aurionCivilizationHistoryPersistence.ts:1-48`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/aurionCivilizationHistoryPersistence.ts:1-48`)

---

## 4.1 Autonomous NPC Life and Semantic Memory

Autonomous NPC life runs synchronously with authoritative zone ticks rather than wall-clock time [server/autonomousNpcLifeRuntime.ts:85-92](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/autonomousNpcLifeRuntime.ts#L85-L92). NPCs evaluate survival needs, manage semantic memory graphs, propagate information, and interact through a secure action gateway. The runtime integrates the vendored `wasd-npc` capsule contracts and lifecycle degradation monitors.

For complete details on NPC life loops, memory structures, and persistence models, see [Autonomous NPC Life and Semantic Memory](Autonomous-NPC-Life-and-Semantic-Memory).

Sources: [`server/autonomousNpcLifeRuntime.ts:84-142`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/autonomousNpcLifeRuntime.ts:84-142`)

---

## 4.2 Quest Compiler and Runtime

The quest subsystem manages declarative templates, registries, runtime evaluation, causal closures, and replay tracking. Quests are compiled into deterministic state machines that persist player progress while enforcing causal anchors and validation rules across zone boundaries.

For complete details on quest compilation, evaluation rules, and quest routers, see [Quest Compiler and Runtime](Quest-Compiler-and-Runtime).

Sources: [`server/autonomousNpcLifeRuntime.ts:1-60`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/autonomousNpcLifeRuntime.ts:1-60`)

---

## 4.3 Civilization, Temporal History and Rumors

The civilization service drives the Living History Loop, managing epoch advancement, economic impact aggregation, population dynamics, stability erosion, and ruin transformations upon collapse [server/aurion/civilizationService.ts:1-157](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/civilizationService.ts#L1-L157). Historical events are recorded in persistent ledgers with strict transactional guarantees and world isolation [server/aurionCivilizationHistoryPersistence.ts:70-120](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCivilizationHistoryPersistence.ts#L70-L120).

```mermaid
graph TD
    subgraph NaturalLanguageSpace ["Natural Language Space"]
        J["Living History Loop"]
        K["Ruin Origin Tracking"]
        L["Economic Aggregation"]
    end

    subgraph CodeEntitySpace ["Code Entity Space"]
        M["server/aurion/civilizationService.ts::orchestrateCivilizationLoop"]
        N["server/aurionCivilizationHistoryPersistence.ts::recordCivilizationHistoryEvent"]
        O["server/aurionCivilizationHistoryPersistence.ts::recordRuinOrigin"]
    end

    J --> M
    K --> O
    L --> M
    M --> N
```
For complete details on civilization state machines, temporal event persistence, and rumor bridging, see [Civilization, Temporal History and Rumors](Civilization-Temporal-History-and-Rumors).

Sources: [`server/aurion/civilizationService.ts:114-157`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/aurion/civilizationService.ts:114-157`) [`server/aurionCivilizationHistoryPersistence.ts:70-120`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/aurionCivilizationHistoryPersistence.ts:70-120`) [`server/livingHistoryGodotMariaDb.test.ts:33-50`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/livingHistoryGodotMariaDb.test.ts:33-50`)

---

## 4.4 Investigation Journal and Deduction

The investigation system provides graph-based evidence collection, journal protocols, persistence helpers, and client deduction modals. Players link clues discovered through exploration and NPC dialogue to form validated deductions, which modify world knowledge state and unlock narrative branches.

For complete details on investigation protocols, graph persistence, and router endpoints, see [Investigation Journal and Deduction](Investigation-Journal-and-Deduction).

Sources: [`server/glbSmartUpload.ts:1-25`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/glbSmartUpload.ts:1-25`)

---

## 4.5 Starter Village Pilot and World Context Retrieval

The starter village pilot content slice defines initial player residence, public character pickers, and deterministic world context retrieval [server/glbSmartUpload.ts:93-120](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbSmartUpload.ts#L93-L120). The server queries world design data, compacts context slices, and evaluates spatial presence leases to ensure secure, bounded world disclosures.

For complete details on the starter village content slice, presence validation, and context compaction, see [Starter Village Pilot and World Context Retrieval](Starter-Village-Pilot-and-World-Context-Retrieval).

Sources: [`server/glbSmartUpload.ts:93-143`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/glbSmartUpload.ts:93-143`)

---
