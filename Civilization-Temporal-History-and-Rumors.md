# Civilization, Temporal History and Rumors

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aurion-live-godot-view-parity.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-live-godot-view-parity.yml)
- [.github/workflows/wave3-temporal-history.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/wave3-temporal-history.yml)
- [docs/architecture/AURION_CAUSAL_RUMOR_EVIDENCE_GATE.v1.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/architecture/AURION_CAUSAL_RUMOR_EVIDENCE_GATE.v1.md)
- [docs/godot/LIVE_WORLD_VISUAL_PARITY.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/godot/LIVE_WORLD_VISUAL_PARITY.md)
- [docs/unreal-derived-wave3-temporal-history.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/unreal-derived-wave3-temporal-history.md)
- [drizzle/0056_aurion_temporal_history_v1.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0056_aurion_temporal_history_v1.sql)
- [drizzle/0057_aurion_economic_ledger_v2.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0057_aurion_economic_ledger_v2.sql)
- [drizzle/aurionCausalitySchema.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/aurionCausalitySchema.ts)
- [godot-client/net/api/quest_npc_api.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/api/quest_npc_api.gd)
- [godot-client/tests/test_living_history_projection.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_living_history_projection.gd)
- [godot-client/tests/test_quest_npc_api_runtime.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_quest_npc_api_runtime.gd)
- [godot-client/world/living_history_projection.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/world/living_history_projection.gd)
- [scripts/explain-aurion-history.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/explain-aurion-history.ts)
- [scripts/godot/live_view_parity.py](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/live_view_parity.py)
- [scripts/godot/quest-npc-api-runtime.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/quest-npc-api-runtime.mjs)
- [scripts/godot/test_live_view_parity.py](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/test_live_view_parity.py)
- [scripts/read-aurion-history.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/read-aurion-history.ts)
- [server/aurion/civilizationService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/civilizationService.ts)
- [server/aurionCivilizationHistoryPersistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCivilizationHistoryPersistence.ts)
- [server/causalRumorInvestigationEvidence.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causalRumorInvestigationEvidence.test.ts)
- [server/glbSmartUpload.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbSmartUpload.ts)
- [server/history/aurionTemporalEventPersistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalEventPersistence.ts)
- [server/history/aurionTemporalHistoryMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalHistoryMariaDb.test.ts)
- [server/history/causalHistoryExplainService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/causalHistoryExplainService.ts)
- [server/history/historicalWorldStateService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/historicalWorldStateService.ts)
- [server/livingHistoryGodotMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/livingHistoryGodotMariaDb.test.ts)
- [server/rumorBeliefBridgePlanner.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/rumorBeliefBridgePlanner.test.ts)
- [shared/aurionEconomicEventContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionEconomicEventContract.ts)
- [shared/aurionTemporalEventContract.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionTemporalEventContract.test.ts)
- [shared/aurionTemporalEventContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionTemporalEventContract.ts)
- [shared/rumorBeliefBridgeProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/rumorBeliefBridgeProtocol.test.ts)
- [shared/rumorBeliefBridgeProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/rumorBeliefBridgeProtocol.ts)

</details>



## Purpose and Scope

Section 4.3 details the backend architecture powering the living world in *Echoes of Aurion*, encompassing the Civilization Service, the Living History loop, immutable temporal event persistence, historical world state reconstruction, and the rumor/belief bridge. All systems operate under server-authoritative rulesets, binding historical world states directly to cryptographic causal tick receipts and world causal roots [server/aurion/civilizationService.ts:1-25](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/civilizationService.ts#L1-L25), [server/history/aurionTemporalEventPersistence.ts:43-63](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalEventPersistence.ts#L43-L63).

---

## Civilization Service and Living History Loop

The Civilization Service manages civilization lifecycle events, macroeconomic impact integration, epoch advancement, civilization collapse, and ruin transformations. The core loop is orchestrated by `orchestrateCivilizationLoop`, which evaluates active civilizations against threshold criteria and records state transitions idempotently [server/aurion/civilizationService.ts:114-157](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/civilizationService.ts#L114-L157).

### Economic Integration and Metric Deltas

Civilization health metrics (population, stability, hazard index, and scarcity severity) update dynamically based on aggregated economic activity processed by `deriveEconomicDeltas` [server/aurion/civilizationService.ts:38-85](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/civilizationService.ts#L38-L85). 

- **Population**: Grows with trade volume (`impact.totalTradeVolume`), constrained by hazard and scarcity pressures [server/aurion/civilizationService.ts:59-63](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/civilizationService.ts#L59-L63).
- **Stability**: Enhanced by economy pressure and eroded by political volatility and scarcity [server/aurion/civilizationService.ts:65-69](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/civilizationService.ts#L65-L69).
- **Hazard Index**: Escalates with hazard pressure, decaying naturally over ticks [server/aurion/civilizationService.ts:71-72](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/civilizationService.ts#L71-L72).
- **Scarcity Severity**: Rises with scarcity pressure, mitigated by caravan supply routes (`impact.totalCaravanActivity`) [server/aurion/civilizationService.ts:74-76](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/civilizationService.ts#L74-L76).

```mermaid
graph TD
    A["EconomicCycleImpact"] --> B["deriveEconomicDeltas"]
    B --> C["PopulationDelta"]
    B --> D["StabilityDelta"]
    B --> E["HazardDelta"]
    B --> F["ScarcityDelta"]
    C & D & E & F --> G["orchestrateCivilizationLoop"]
    G --> H["recordCivilizationHistoryEvent"]
    G --> I["recordRuinOrigin"]
```
*Sources: [server/aurion/civilizationService.ts:38-120](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/civilizationService.ts#L38-L120), [server/aurionCivilizationHistoryPersistence.ts:70-192](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCivilizationHistoryPersistence.ts#L70-L192)*

### History and Ruin Persistence

Database persistence helpers are implemented in `server/aurionCivilizationHistoryPersistence.ts`. Every state transition is recorded as an immutable event via `recordCivilizationHistoryEvent`, and collapses generate materializable ruins via `recordRuinOrigin` [server/aurionCivilizationHistoryPersistence.ts:70-192](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCivilizationHistoryPersistence.ts#L70-L192). Idempotency keys prevent duplicate transitions under concurrent writes [server/aurionCivilizationHistoryPersistence.ts:94-95](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCivilizationHistoryPersistence.ts#L94-L95).

```mermaid
graph TD
    NL_Loop["Living History Loop"] --> Code_Orchestrate["orchestrateCivilizationLoop"]
    Code_Orchestrate --> Code_RecordCiv["recordCivilizationHistoryEvent"]
    Code_RecordCiv --> DB_Events["aurionCivilizationHistoryEvents"]
    Code_Orchestrate --> Code_RecordRuin["recordRuinOrigin"]
    Code_RecordRuin --> DB_Ruins["aurionRuinOrigins"]
    Code_Orchestrate --> Code_ActiveCiv["getActiveCivilization"]
    Code_ActiveCiv --> DB_Active["aurionActiveCivilizations"]
```
*Sources: [server/aurion/civilizationService.ts:114-157](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/civilizationService.ts#L114-L157), [server/aurionCivilizationHistoryPersistence.ts:70-192](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCivilizationHistoryPersistence.ts#L70-L192)*, [server/livingHistoryGodotMariaDb.test.ts:33-50](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/livingHistoryGodotMariaDb.test.ts#L33-L50)*

---

## Temporal Event Persistence and Historical World State

Temporal history binds discrete world events to verified causal roots, supporting point-in-time state reconstruction and causal chain explanation [server/history/aurionTemporalEventPersistence.ts:43-63](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalEventPersistence.ts#L43-L63), [server/history/aurionTemporalHistoryMariaDb.test.ts:87-99](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalHistoryMariaDb.test.ts#L87-L99).

### Immutable Temporal Events

Temporal events conform to `AurionTemporalEvent` [shared/aurionTemporalEventContract.ts] and are persisted via `appendTemporalEvent` [server/history/aurionTemporalEventPersistence.ts:94-100](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalEventPersistence.ts#L94-L100). Before insertion, `verifyTemporalEventSource` validates that:
1. The world causal root matches the event's `sourceWorldRoot` and `sourceRevision` [server/history/aurionTemporalEventPersistence.ts:43-48](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalEventPersistence.ts#L43-L48).
2. The source receipt hash exists in `aurionCausalTickReceipts` and falls within the authorized zone tick range [server/history/aurionTemporalEventPersistence.ts:50-60](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalEventPersistence.ts#L50-L60).
3. Predecessor events exist and maintain chronological validity [server/history/aurionTemporalEventPersistence.ts:71-76](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalEventPersistence.ts#L71-L76).

```mermaid
graph TD
    A["AurionTemporalEvent"] --> B["verifyTemporalEventIntegrity"]
    B --> C["verifyTemporalEventSource"]
    C --> D["worldCausalRootService.read"]
    C --> E["aurionCausalTickReceipts"]
    C --> F["appendTemporalEventInTransaction"]
    F --> G["aurionTemporalEvents"]
    F --> H["aurionTemporalEventSubjects"]
    F --> I["aurionTemporalEventPredecessors"]
```
*Sources: [server/history/aurionTemporalEventPersistence.ts:43-92](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalEventPersistence.ts#L43-L92), [drizzle/aurionCausalitySchema.ts:1-42](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/aurionCausalitySchema.ts#L1-L42)*

### Historical State Reconstruction

The `historicalWorldStateService` reconstructs entity states at any past epoch by folding the ordered sequence of verified temporal events [server/history/aurionTemporalHistoryMariaDb.test.ts:87-97](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalHistoryMariaDb.test.ts#L87-L97). The `causalHistoryExplainService` traces lineage and root evidence for individual facts [server/history/aurionTemporalHistoryMariaDb.test.ts:98-99](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalHistoryMariaDb.test.ts#L98-L99).

Sources: [server/history/aurionTemporalEventPersistence.ts:43-100](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalEventPersistence.ts#L43-L100), [server/history/aurionTemporalHistoryMariaDb.test.ts:87-99](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalHistoryMariaDb.test.ts#L87-L99)

---

## Rumor/Belief Bridge and Investigation Evidence

The rumor/belief bridge translates objective historical and temporal world state transitions into subjective NPC beliefs, agent knowledge graphs, and actionable investigation evidence items [shared/rumorBeliefBridgeProtocol.ts], [server/causalRumorInvestigationEvidence.test.ts].

### Rumor Propagation and Evidence Generation

When temporal events occur (e.g., faction control changes or ruin discoveries), the rumor bridge constructs belief propositions evaluated by autonomous NPCs [server/aurion/civilizationService.ts:1-25](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/civilizationService.ts#L1-L25), [server/history/aurionTemporalHistoryMariaDb.test.ts:32-36](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalHistoryMariaDb.test.ts#L32-L36). Players uncover these through investigation journals by gathering cryptographic evidence fragments linked to causal receipts [server/causalRumorInvestigationEvidence.test.ts].

```mermaid
graph TD
    NL_Rumor["Rumor & Belief Engine"] --> Code_Bridge["rumorBeliefBridgeProtocol.ts"]
    Code_Bridge --> Code_Event["AurionTemporalEvent"]
    Code_Event --> Code_Eval["resolveRumorBeliefPropagation"]
    Code_Eval --> DB_Evidence["aurionInvestigationEvidence"]
    DB_Evidence --> Godot_UI["Investigation Journal Modal"]
```
*Sources: [shared/rumorBeliefBridgeProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/rumorBeliefBridgeProtocol.ts), [server/causalRumorInvestigationEvidence.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causalRumorInvestigationEvidence.test.ts)*, [server/aurion/civilizationService.ts:1-25](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurion/civilizationService.ts#L1-L25)*

---

## Persistence Schema and Invariants

The data tier relies on append-only MariaDB tables governed by strict database triggers and Drizzle ORM definitions [drizzle/aurionCausalitySchema.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/aurionCausalitySchema.ts), [drizzle/0057_aurion_economic_ledger_v2.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0057_aurion_economic_ledger_v2.sql).

| Table Name | Primary Role | Invariant Protections |
| :--- | :--- | :--- |
| `aurionCivilizationHistoryEvents` | Records epoch advances, collapses, and transitions | Unique sequence and event hash constraints [server/aurionCivilizationHistoryPersistence.ts:50-120](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCivilizationHistoryPersistence.ts#L50-L120) |
| `aurionRuinOrigins` | Tracks materialized and discovered ruins from collapses | Forward-only state transitions [server/aurionCivilizationHistoryPersistence.ts:149-192](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCivilizationHistoryPersistence.ts#L149-L192) |
| `aurionTemporalEvents` | Immutable ledger of world-historical changes | Bound to verified causal tick receipts and world roots [server/history/aurionTemporalEventPersistence.ts:43-88](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/history/aurionTemporalEventPersistence.ts#L43-L88) |
| `aurionEconomicEvents` | Append-only macroeconomic ledger | Fail-closed SQL triggers preventing UPDATE/DELETE [drizzle/0057_aurion_economic_ledger_v2.sql:49-59](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0057_aurion_economic_ledger_v2.sql#L49-L59) |

Sources: [drizzle/aurionCausalitySchema.ts:1-123](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/aurionCausalitySchema.ts#L1-L123), [drizzle/0057_aurion_economic_ledger_v2.sql:1-59](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0057_aurion_economic_ledger_v2.sql#L1-L59)

---
