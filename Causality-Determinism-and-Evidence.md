# Causality, Determinism and Evidence

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitkeep](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.gitkeep)
- [.prettierrc](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.prettierrc)
- [ITCHIO_RELEASE.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/ITCHIO_RELEASE.md)
- [README.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/README.md)
- [SUMMARY.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/SUMMARY.md)
- [client/src/components/CausalRecoveryDashboard.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CausalRecoveryDashboard.tsx)
- [client/src/components/GlobalStateReconciliationDashboard.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/GlobalStateReconciliationDashboard.tsx)
- [docs/aurion-world-causal-root.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/aurion-world-causal-root.md)
- [drizzle/0069_aurion_combat_victory_events.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0069_aurion_combat_victory_events.sql)
- [fixtures/causality/aurion-world-root-step22.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/fixtures/causality/aurion-world-root-step22.json)
- [patchnotes/README.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/patchnotes/README.md)
- [patchnotes/github-patchnotes-automation.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/patchnotes/github-patchnotes-automation.md)
- [scripts/read-aurion-world-root.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/read-aurion-world-root.ts)
- [server/aurionCombatVictoryPersistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCombatVictoryPersistence.ts)
- [server/causality/archiveMemoryBounds.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/archiveMemoryBounds.test.ts)
- [server/causality/archivePacketsMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/archivePacketsMariaDb.test.ts)
- [server/causality/archivePacking.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/archivePacking.test.ts)
- [server/causality/archivePacking.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/archivePacking.ts)
- [server/causality/archivingService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/archivingService.ts)
- [server/causality/combatOutboxAtomicMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/combatOutboxAtomicMariaDb.test.ts)
- [server/causality/globalStateReconciliationService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/globalStateReconciliationService.ts)
- [server/causality/persistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistence.ts)
- [server/causality/persistenceIdentity.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistenceIdentity.test.ts)
- [server/causality/replayZoneTick.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/replayZoneTick.ts)
- [server/causality/snapshotReconciliationService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/snapshotReconciliationService.ts)
- [server/causality/tickRecorder.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/tickRecorder.ts)
- [server/routes/causalityRouter.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routes/causalityRouter.ts)

</details>



Echoes of Aurion operates on an evidence-only causal ledger where every state transition in the 10Hz zone simulation is captured as an immutable receipt, checked against deterministic rules, and chained via cryptographic hashes. This section outlines how tick recording, causal receipts, global world roots, replay oracles, and reconciliation safeguard simulation integrity without compromising performance. As a parent page, this document provides a high-level architectural overview. For granular implementation specifics, refer to the child pages linked below.

---

## 5.1. Causal Receipts and Tick Recording

The tick recording pipeline captures immutable causal data at 10Hz without letting database latency block simulation execution. `AurionTickRecorder` (`[server/causality/tickRecorder.ts:57-81](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/tickRecorder.ts#L57-L81)`) intercepts each simulated tick, building v2 causal receipts containing phase-by-phase stage hashes, input intent orders, and state transition checksums. Durable persistence is offloaded to `MariaDBCausalPersistenceAdapter` (`[server/causality/persistence.ts:67-110](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistence.ts#L67-L110)`), which serializes receipts and associated outbox entries (such as combat victory evidence) in ACID transactions. Older receipts are periodically packed into compressed bounded packets by `AurionCausalArchivingService` (`[server/causality/archivingService.ts:23-74](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/archivingService.ts#L23-L74)`) to maintain database performance and bounded heap footprints.

```mermaid
graph TD
    Zone["AuthoritativeMovementZone"] -->|enqueueTick| Recorder["AurionTickRecorder<br/>server/causality/tickRecorder.ts:57"]
    Recorder -->|saveReceipt| Adapter["MariaDBCausalPersistenceAdapter<br/>server/causality/persistence.ts:67"]
    Adapter -->|persist| Table[("aurionCausalTickReceipts<br/>drizzle/aurionCausalitySchema.ts")]
    Adapter -->|archive| Archiver["AurionCausalArchivingService<br/>server/causality/archivingService.ts:23"]
```
Sources: `server/causality/tickRecorder.ts:57-118`, `server/causality/persistence.ts:67-110`, `server/causality/archivingService.ts:23-74`

For details, see [Causal Receipts and Tick Recording](Causal-Receipts-and-Tick-Recording).

---

## 5.2. World Causal Root and Global Reconciliation

Global state synchronization binds multiple independent zone simulation epochs into a cohesive world history. `AurionGlobalStateReconciliationService` (`[server/causality/globalStateReconciliationService.ts:20-108](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/globalStateReconciliationService.ts#L20-L108)`) runs a periodic verification daemon that validates stored zone epoch roots against recomputed global state proofs (`[drizzle/aurionCausalitySchema.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/aurionCausalitySchema.ts)`). It reports verification health metrics, which are surfaced through the tRPC `causalityRouter` (`[server/routes/causalityRouter.ts:21-35](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routes/causalityRouter.ts#L21-L35)`) and visualized in administrative dashboards like `CausalRecoveryDashboard` (`[client/src/components/CausalRecoveryDashboard.tsx:6-66](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CausalRecoveryDashboard.tsx#L6-L66)`).

```mermaid
graph TD
    RootSvc["worldCausalRootService<br/>server/causality/worldCausalRootService.ts"] -->|replayEpoch| Proofs[("aurionGlobalStateProofs<br/>drizzle/aurionCausalitySchema.ts")]
    Proofs -->|verify| Recon["AurionGlobalStateReconciliationService<br/>server/causality/globalStateReconciliationService.ts:20"]
    Recon -->|expose status| Router["causalityRouter<br/>server/routes/causalityRouter.ts:21"]
    Router -->|query| Dashboard["CausalRecoveryDashboard<br/>client/src/components/CausalRecoveryDashboard.tsx"]
```
Sources: `server/causality/globalStateReconciliationService.ts:20-108`, `server/routes/causalityRouter.ts:21-35`, `client/src/components/CausalRecoveryDashboard.tsx:6-66`

For details, see [World Causal Root and Global Reconciliation](World-Causal-Root-and-Global-Reconciliation).

---

## 5.3. Replay Oracles and Chaos Testing

Deterministic reproducibility is verified via isolated replay engines. `replayZoneTick` (`[server/causality/replayZoneTick.ts:98-172](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/replayZoneTick.ts#L98-L172)`) re-executes individual ticks using recorded pre-states and ordered intents without mutating live world state or broadcasting network messages. The headless causal oracle extends this across tick ranges to perform fault injection, spot stage divergences, and execute chaos attestation harnesses.

Sources: `server/causality/replayZoneTick.ts:98-172`, `server/routes/causalityRouter.ts:40-82`

For details, see [Replay Oracles and Chaos Testing](Replay-Oracles-and-Chaos-Testing).

---

## 5.4. Balancing, Neural Capability Gates and Analysis Tools

Long-term simulation stability and content balance rely on structured offline tooling and neural capability verification gates. Replay workflows feed data into the CAG design protocol and neural capability verifiers to enforce promotion gates (`[SUMMARY.md:22-28](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/SUMMARY.md#L22-L28)`). Additionally, analytical utilities under `tools/wolfram-analysis`, `tools/timeloop`, and deterministic workflows evaluate socioeconomic impact and historical state evolution (`[SUMMARY.md:68-69](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/SUMMARY.md#L68-L69)`).

Sources: `SUMMARY.md:22-28`, `SUMMARY.md:68-69`

For details, see [Balancing, Neural Capability Gates and Analysis Tools](Balancing-Neural-Capability-Gates-and-Analysis-Tools).

---
