# Quest Compiler and Runtime

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [client/src/xaurion/hooks/usePerformanceObserver.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/hooks/usePerformanceObserver.ts)
- [client/src/xaurion/spatial/HighDensityPerformanceGate.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/spatial/HighDensityPerformanceGate.ts)
- [client/src/xaurion/spatial/RenderEcsPilot.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/spatial/RenderEcsPilot.ts)
- [client/src/xaurion/spatial/bvhWorkerHelper.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/spatial/bvhWorkerHelper.ts)
- [docs/balancing/aim265-candidate.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/balancing/aim265-candidate.json)
- [docs/migrations/AIM253_QUEST_REWARD_REPLAY.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/AIM253_QUEST_REWARD_REPLAY.md)
- [scripts/balancing/aim265-v2.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/balancing/aim265-v2.ts)
- [scripts/balancing/aim265-wolfram.wl](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/balancing/aim265-wolfram.wl)
- [scripts/balancing/replay-aim265.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/balancing/replay-aim265.mjs)
- [server/aim253EncounterReadback.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim253EncounterReadback.test.ts)
- [server/aurionStarterVillageContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionStarterVillageContract.ts)
- [server/combatQuestProjectionMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/combatQuestProjectionMariaDb.test.ts)
- [server/encounterIdentity.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/encounterIdentity.ts)
- [server/gameplayProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameplayProtocol.test.ts)
- [server/gameplayProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameplayProtocol.ts)
- [server/lyraQuestTurnin.e2e.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/lyraQuestTurnin.e2e.test.ts)
- [server/openWorldProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/openWorldProtocol.test.ts)
- [server/openWorldProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/openWorldProtocol.ts)
- [server/questAbortRegression.e2e.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questAbortRegression.e2e.test.ts)
- [server/questChainRegression.e2e.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questChainRegression.e2e.test.ts)
- [server/questCompiler/causalAnchor.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/causalAnchor.ts)
- [server/questCompiler/causalClosureMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/causalClosureMariaDb.test.ts)
- [server/questCompiler/narrativeAdapter.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/narrativeAdapter.test.ts)
- [server/questCompiler/persistence.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/persistence.test.ts)
- [server/questCompiler/persistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/persistence.ts)
- [server/questCompiler/pilotCombatCompletionEvidence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/pilotCombatCompletionEvidence.ts)
- [server/questCompiler/pilotQuestAdminService.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/pilotQuestAdminService.test.ts)
- [server/questCompiler/pilotQuestTemplate.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/pilotQuestTemplate.test.ts)
- [server/questCompiler/pilotQuestTemplate.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/pilotQuestTemplate.ts)
- [server/questCompiler/replay.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/replay.test.ts)
- [server/questCompiler/replay.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/replay.ts)
- [server/questCompiler/runtime.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/runtime.test.ts)
- [server/questCompiler/runtime.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/runtime.ts)
- [server/questCompiler/templateRegistry.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/templateRegistry.ts)
- [server/questCompiler/worldFacts.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/worldFacts.ts)
- [server/questNpcAuthority.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questNpcAuthority.test.ts)
- [server/questNpcAuthority.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questNpcAuthority.ts)
- [server/questRegressionFixture.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questRegressionFixture.ts)
- [server/rewardReceiptIdentity.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/rewardReceiptIdentity.test.ts)
- [server/rewardReceiptIdentity.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/rewardReceiptIdentity.ts)
- [server/wasdAurionDialogueQuestIntentProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/wasdAurionDialogueQuestIntentProtocol.test.ts)
- [server/wasdAurionDialogueQuestIntentProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/wasdAurionDialogueQuestIntentProtocol.ts)
- [shared/aurionQuestCanonicalHash.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionQuestCanonicalHash.ts)
- [shared/aurionQuestContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionQuestContract.ts)
- [shared/encounterReadback.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/encounterReadback.ts)

</details>



The Quest Compiler and Runtime subsystem provides server-authoritative quest templates, deterministic compilation, runtime state evaluation, transactional persistence, causal anchoring, and replay verification for Echoes of Aurion. All quest progression, objective completion, and reward issuance are governed by cryptographic seed digests and causal receipts tied to the world's causality ledger.

---

## 1. Quest Templates and Registry

Quest definitions and structural templates are governed by the shared canonical contract and managed by the registry service. The registry maintains active quest template versions, including node graphs, prerequisites, semantic roles, and objective requirements.

The schema for quest contracts, objectives, and template versions is defined in `shared/aurionQuestContract.ts:1-171` [shared/aurionQuestContract.ts:1-171](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionQuestContract.ts#L1-L171). Template registry management and active template lookup are handled through the registry layer [server/questCompiler/templateRegistry.ts:1-50](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/templateRegistry.ts#L1-L50).

```mermaid
graph TD
    subgraph NaturalLanguageSpace["Natural Language Space"]
      A["Active Quest Templates"]
      B["Template Registry"]
    end
    subgraph CodeEntitySpace["Code Entity Space"]
      C["QuestTemplateRegistry" --> D["shared/aurionQuestContract.ts:QuestTemplateVersionSchema"]]
      E["shared/aurionQuestContract.ts:QuestNodeSchema"] --> F["shared/aurionQuestContract.ts:QuestObjectiveRequirementSchema"]
    end
    A --> C
    B --> E
    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Figure 1: Bridging Template Concepts to Code Entities*

Sources: `shared/aurionQuestContract.ts:1-171` [shared/aurionQuestContract.ts:1-171](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionQuestContract.ts#L1-L171), `server/questCompiler/templateRegistry.ts:1-50` [server/questCompiler/templateRegistry.ts:1-50](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/templateRegistry.ts#L1-L50)

---

## 2. Authoritative Runtime Engine (`QuestRuntimeEngine`)

The `QuestRuntimeEngine` (`server/questCompiler/runtime.ts:22-171` [server/questCompiler/runtime.ts:22-171]) is responsible for compiling quest offers, evaluating objective progress, handling choices, and executing domain commands. 

When a player triggers an eligible event, `compileAndOfferQuest` performs:
1. Candidate resolution via `CandidateResolver` (`server/questCompiler/runtime.ts:51-56` [server/questCompiler/runtime.ts:51-56]).
2. Seed digest generation (`server/questCompiler/runtime.ts:59-66` [server/questCompiler/runtime.ts:59-66]).
3. Winning template selection (`server/questCompiler/runtime.ts:68-72` [server/questCompiler/runtime.ts:68-72]).
4. Semantic role binding against world entities (`server/questCompiler/runtime.ts:75-76` [server/questCompiler/runtime.ts:75-76]).
5. Plan composition and fail-closed validation (`server/questCompiler/runtime.ts:79-92` [server/questCompiler/runtime.ts:79-92]).

Domain commands (such as `accept`, `progress`, `choice`, and `complete`) are validated and processed in `executeDomainCommand` (`server/questCompiler/runtime.ts:130-171` [server/questCompiler/runtime.ts:130-171]).

```mermaid
graph TD
    subgraph NaturalLanguageSpace["Natural Language Space"]
      G["Trigger Event"]
      H["Candidate Resolution"]
      I["Seed Digest Calculation"]
      J["Plan Composition"]
    end
    subgraph CodeEntitySpace["Code Entity Space"]
      K["WorldFactEngine" --> L["server/questCompiler/runtime.ts:compileAndOfferQuest"]]
      M["CandidateResolver.resolveCandidates"] --> N["CandidateResolver.selectWinningTemplate"]
      O["computeSeedDigest"] --> P["QuestComposer.composePlan"]
    end
    G --> K
    H --> M
    I --> O
    J --> P
    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Figure 2: Quest Compilation Pipeline to Code Entities*

Sources: `server/questCompiler/runtime.ts:22-171` [server/questCompiler/runtime.ts:22-171](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/runtime.ts#L22-L171)

---

## 3. Causal Anchors and Causal Closure

To ensure quests cannot be mutated without cryptographic backing, quest completion and objective milestones require **Causal Closure**. A causal anchor (`shared/aurionQuestCausalAnchorContract.ts`) binds a quest receipt to a specific zone tick receipt (`aurionCausalTickReceipts`) and global world state proof.

- Causal anchor resolution and validation logic reside in `server/questCompiler/causalAnchor.ts:1-140` [server/questCompiler/causalAnchor.ts:1-140].
- Transactional persistence of causal closures, including state assertions and effect journaling, is handled by `persistCausalClosure` in `server/questCompiler/persistence.ts:32-129` [server/questCompiler/persistence.ts:32-129].
- End-to-end integration and MariaDB verification tests are implemented in `server/questCompiler/causalClosureMariaDb.test.ts:1-153` [server/questCompiler/causalClosureMariaDb.test.ts:1-153].

Sources: `server/questCompiler/causalAnchor.ts:1-140` [server/questCompiler/causalAnchor.ts:1-140](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/causalAnchor.ts#L1-L140), `server/questCompiler/persistence.ts:32-129` [server/questCompiler/persistence.ts:32-129](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/persistence.ts#L32-L129), `server/questCompiler/causalClosureMariaDb.test.ts:1-153` [server/questCompiler/causalClosureMariaDb.test.ts:1-153](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/causalClosureMariaDb.test.ts#L1-L153)

---

## 4. Persistence, Replay, and Routers

The `QuestPersistenceEngine` (`server/questCompiler/persistence.ts:131-658` [server/questCompiler/persistence.ts:131-658]) manages in-memory caches and MariaDB transaction blocks for quest instances, plans, templates, and admin proposals (`aurionQuestInstances`, `aurionQuestPlans`, `aurionQuestReceipts`).

State hashing relies on `computeQuestStateHash` (`shared/aurionQuestCanonicalHash.ts`), ensuring optimistic concurrency control and idempotency on every state transition. Replay verification and receipt iteration utilities (`server/questCompiler/receiptIteration.ts`) allow the server to reconstruct and audit quest sequences from historical ticks.

Sources: `server/questCompiler/persistence.ts:131-658` [server/questCompiler/persistence.ts:131-657](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/persistence.ts#L131-L657)

---
