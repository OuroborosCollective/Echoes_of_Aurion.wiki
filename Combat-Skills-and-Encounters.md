# Combat, Skills and Encounters

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/WASD_AURION_LOOT_MASTERY_FINALIZATION_2026-08-28.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/WASD_AURION_LOOT_MASTERY_FINALIZATION_2026-08-28.md)
- [docs/WASD_AURION_LOOT_PROGRESSION_AUDIT.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/WASD_AURION_LOOT_PROGRESSION_AUDIT.md)
- [docs/balancing/aim265-candidate.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/balancing/aim265-candidate.json)
- [docs/migrations/AIM253_QUEST_REWARD_REPLAY.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/AIM253_QUEST_REWARD_REPLAY.md)
- [drizzle/0025_aurion_loot_mastery_ethos.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0025_aurion_loot_mastery_ethos.sql)
- [scripts/balancing/aim265-v2.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/balancing/aim265-v2.ts)
- [scripts/balancing/aim265-wolfram.wl](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/balancing/aim265-wolfram.wl)
- [scripts/balancing/replay-aim265.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/balancing/replay-aim265.mjs)
- [server/aim244CombatNetworking.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim244CombatNetworking.test.ts)
- [server/aim253EncounterReadback.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim253EncounterReadback.test.ts)
- [server/aurionLootCatalog.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionLootCatalog.test.ts)
- [server/aurionLootCatalog.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionLootCatalog.ts)
- [server/aurionLootProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionLootProtocol.test.ts)
- [server/aurionLootProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionLootProtocol.ts)
- [server/aurionLootV2.e2e.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionLootV2.e2e.test.ts)
- [server/aurionMasteryEthos.e2e.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionMasteryEthos.e2e.test.ts)
- [server/aurionMasteryEthosProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionMasteryEthosProtocol.test.ts)
- [server/aurionMonsterRewardProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionMonsterRewardProtocol.test.ts)
- [server/aurionMonsterRewardProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionMonsterRewardProtocol.ts)
- [server/aurionMonsterSpeciesCatalog.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionMonsterSpeciesCatalog.test.ts)
- [server/aurionMonsterSpeciesCatalog.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionMonsterSpeciesCatalog.ts)
- [server/ax1CombatAuthority.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/ax1CombatAuthority.ts)
- [server/ax1CombatProjection.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/ax1CombatProjection.ts)
- [server/causality/worldGenerationParityHarness.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/worldGenerationParityHarness.test.ts)
- [server/causality/worldGenerationParityMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/worldGenerationParityMariaDb.test.ts)
- [server/causality/zoneCanonicalState.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/zoneCanonicalState.ts)
- [server/craftingProfessionPersistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/craftingProfessionPersistence.ts)
- [server/encounterIdentity.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/encounterIdentity.ts)
- [server/endgameProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/endgameProtocol.test.ts)
- [server/endgameProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/endgameProtocol.ts)
- [server/gameplayProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameplayProtocol.test.ts)
- [server/gameplayProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameplayProtocol.ts)
- [server/lyraQuestTurnin.e2e.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/lyraQuestTurnin.e2e.test.ts)
- [server/openWorldProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/openWorldProtocol.test.ts)
- [server/openWorldProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/openWorldProtocol.ts)
- [server/questAbortRegression.e2e.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questAbortRegression.e2e.test.ts)
- [server/questChainRegression.e2e.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questChainRegression.e2e.test.ts)
- [server/questRegressionFixture.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questRegressionFixture.ts)
- [server/rewardReceiptIdentity.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/rewardReceiptIdentity.test.ts)
- [server/rewardReceiptIdentity.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/rewardReceiptIdentity.ts)
- [server/wasdCombatDeltaProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/wasdCombatDeltaProtocol.ts)
- [server/wasdCombatProfileProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/wasdCombatProfileProtocol.ts)
- [server/zoneCombatContinuity.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneCombatContinuity.test.ts)
- [server/zoneCombatContinuityMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneCombatContinuityMariaDb.test.ts)
- [shared/aurionMonsterAssetRegistry.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionMonsterAssetRegistry.ts)
- [shared/encounterReadback.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/encounterReadback.ts)

</details>



## Purpose and Scope
This page details the server-authoritative combat, skill progression, mob runtime, encounter mechanics, and loot resolution systems in *Echoes of Aurion*. All gameplay state—including hit validation, damage calculations, encounter session management, and loot distribution—is strictly resolved on the server using deterministic addressable entropy and immutable rulesets. Clients are purely projective, rendering simulation snapshots and translating player inputs (WASD/AX1 profiles) into server commands without local authority.

Sources:
- `server/wasdCombatDeltaProtocol.ts:57-86` [server/wasdCombatDeltaProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/wasdCombatDeltaProtocol.ts)
- `server/endgameProtocol.ts:1-5` [server/endgameProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/endgameProtocol.ts)
- `server/gameplayProtocol.ts:119-122` [server/gameplayProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameplayProtocol.ts)

---

## WASD and AX1 Combat Profiles & Authority Architecture
Combat interactions in open-world zones and structured encounters are governed by the WASD movement/action contracts and the AX1 combat subsystem. The server manages player combat profiles containing combat level, maximum health, weapon bonuses, and weapon tracks (`blade`, `staff`, `spear`, `focus`). 

When a client initiates an attack or skill usage, the authoritative zone runtime intercepts the input and invokes deterministic resolution helpers. Weapons restrict available actions through `isWeaponActionAllowed()`, ensuring that untracked or unequipped skills cannot be executed.

```mermaid
graph TD
    subgraph "Natural Language Space"
      A["Player WASD Input / Skill Trigger"] --> B["Client Zone Gateway Projection"]
      B --> C["Authoritative Zone Simulation Tick"]
    end

    subgraph "Code Entity Space"
      C --> D["AuthoritativeMovementZone.submitMovement()"]
      D --> E["resolveCombatDelta() server/wasdCombatDeltaProtocol.ts"]
      E --> F["ax1DamageForAction() server/ax1CombatAuthority.ts"]
      F --> G["reduceCombatDelta() server/wasdCombatDeltaProtocol.ts"]
    end

    style A fill:#fff,stroke:#000,stroke-width:1px
    style G fill:#fff,stroke:#000,stroke-width:1px
```
*Figure 1: Natural Language Space to Code Entity Space mapping for Combat Action Routing.*

Sources:
- `server/wasdCombatDeltaProtocol.ts:8-32` [server/wasdCombatDeltaProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/wasdCombatDeltaProtocol.ts)
- `server/endgameProtocol.ts:6-11` [server/endgameProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/endgameProtocol.ts)
- `server/endgameProtocol.ts:106-116` [server/endgameProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/endgameProtocol.ts)
- `server/gameplayProtocol.ts:119-122` [server/gameplayProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameplayProtocol.ts)

---

## Deterministic Damage Resolution & Entropy Pipeline
Aurion eliminates sequential or client-side RNG in combat. All randomness is delivered as explicitly addressed `U32` entropy (`hitU32`, `critU32`, `damageU32`) within `CombatDeltaContext`. 

The `resolveCombatDelta()` function evaluates melee and spell actions against attacker and defender combat levels. Hit chance is calculated via `calculateCombatHitChance()`, bounded between 0.3 and 0.95. Unarmed attacks or weapon scaling modifiers determine base damage before subtracting defensive mitigation based on the defender's combat level. Critical strikes apply a 1.75x multiplier when `critU32` falls within the critical probability threshold.

```mermaid
graph TD
    subgraph "Natural Language Space"
      H["Combat Attack Request"] --> I["Entropy Injection"]
      I --> J["Hit/Miss Check"]
      J --> K["Critical Strike & Damage Roll"]
      K --> L["State Patch Generation"]
    end

    subgraph "Code Entity Space"
      I --> M["assertEntropy() server/wasdCombatDeltaProtocol.ts"]
      J --> N["calculateCombatHitChance() server/wasdCombatDeltaProtocol.ts"]
      K --> O["resolveCombatDelta() server/wasdCombatDeltaProtocol.ts"]
      L --> P["reduceCombatDelta() server/wasdCombatDeltaProtocol.ts"]
    end

    style H fill:#fff,stroke:#000,stroke-width:1px
    style P fill:#fff,stroke:#000,stroke-width:1px
```
*Figure 2: Deterministic Damage Resolution & Entropy Pipeline.*

Sources:
- `server/wasdCombatDeltaProtocol.ts:19-45` [server/wasdCombatDeltaProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/wasdCombatDeltaProtocol.ts)
- `server/wasdCombatDeltaProtocol.ts:47-55` [server/wasdCombatDeltaProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/wasdCombatDeltaProtocol.ts)
- `server/wasdCombatDeltaProtocol.ts:61-86` [server/wasdCombatDeltaProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/wasdCombatDeltaProtocol.ts)
- `server/wasdCombatDeltaProtocol.ts:88-92` [server/wasdCombatDeltaProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/wasdCombatDeltaProtocol.ts)

---

## Mob Runtime Finite State Machine (FSM) and Encounter Mechanics
Mobs and bosses operate under an authoritative zone runtime FSM, tracking states such as idle, patrol, aggro, and combat. Canonical mob state structures (`CanonicalMobState`) track positions, health pools, stamina, target entity IDs, idle ticks, patrol indices, and attack cooldown timestamps.

Structured encounters (such as `asterion`, `archive`, `solarium`, `cinder_vault`, etc.) are bound to specific quests and progression gates. Encounter session identities are cryptographically derived under player row locks using `encounterSessionIdentity()` to prevent timing attacks or sequence manipulation. Action sequences within encounters must adhere to strict canonical action budgets before completion is registered.

Sources:
- `server/causality/zoneCanonicalState.ts:24-38` [server/causality/zoneCanonicalState.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/zoneCanonicalState.ts)
- `server/gameplayProtocol.ts:6-16` [server/gameplayProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameplayProtocol.ts)
- `server/gameplayProtocol.ts:90-105` [server/gameplayProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameplayProtocol.ts)
- `server/encounterIdentity.ts:4-7` [server/encounterIdentity.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/encounterIdentity.ts)

---

## Loot, Rewards, and Progression Ledger
Encounter completion and quest turn-ins grant experience points, Aurion points, seasonal points, and specialized loot drops. Character progression features unbounded exact XP tracking via quadratic formulas (`xpRequiredForNextLevelExact()` and `levelFromTotalXpExact()`).

Loot quality resolution is governed by server-side rolls from 0 through 9,999 via `rollLootQuality()`, modulated by magic find stats. Affixes (prefixes and suffixes) and set piece keys are resolved deterministically without trusting client-side payloads. Receipt identities (`rewardReceiptIdentity`) guarantee idempotency across persistence layers.

Sources:
- `server/endgameProtocol.ts:26-51` [server/endgameProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/endgameProtocol.ts)
- `server/endgameProtocol.ts:88-100` [server/endgameProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/endgameProtocol.ts)
- `server/endgameProtocol.ts:141-155` [server/endgameProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/endgameProtocol.ts)
- `server/gameplayProtocol.ts:83-88` [server/gameplayProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameplayProtocol.ts)

---
