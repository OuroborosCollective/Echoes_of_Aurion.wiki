# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitkeep](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.gitkeep)
- [.prettierrc](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.prettierrc)
- [AGENTS.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md)
- [ARCHITECTURE_OWNERSHIP.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/ARCHITECTURE_OWNERSHIP.md)
- [CONTRIBUTING.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/CONTRIBUTING.md)
- [COPYRIGHT.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/COPYRIGHT.md)
- [ITCHIO_RELEASE.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/ITCHIO_RELEASE.md)
- [LICENSE.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/LICENSE.md)
- [NOTICE.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/NOTICE.md)
- [README.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/README.md)
- [SUMMARY.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/SUMMARY.md)
- [TRADEMARKS.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/TRADEMARKS.md)
- [client/src/components/GlobalStateReconciliationDashboard.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/GlobalStateReconciliationDashboard.tsx)
- [container_runtime_deployment/android-apk-build.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/container_runtime_deployment/android-apk-build.md)
- [deterministic-socioeconomic-impact-wave-graph.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deterministic-socioeconomic-impact-wave-graph.md)
- [docs/agent-knowledgebase/skill-archive/aurion-evidence-flywheel/SKILL.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/agent-knowledgebase/skill-archive/aurion-evidence-flywheel/SKILL.md)
- [docs/architecture/AURION_EVIDENCE_FLYWHEEL.v1.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/architecture/AURION_EVIDENCE_FLYWHEEL.v1.md)
- [docs/aurion-world-causal-root.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/aurion-world-causal-root.md)
- [docs/migrations/CURRENT_SOURCE_PROVENANCE.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/CURRENT_SOURCE_PROVENANCE.md)
- [drizzle/0026_aurion_faction_questline_state.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0026_aurion_faction_questline_state.sql)
- [fixtures/causality/aurion-world-root-step22.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/fixtures/causality/aurion-world-root-step22.json)
- [patchnotes/README.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/patchnotes/README.md)
- [patchnotes/github-patchnotes-automation.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/patchnotes/github-patchnotes-automation.md)
- [scripts/evidence_flywheel_skill_contract_test.py](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/evidence_flywheel_skill_contract_test.py)
- [scripts/read-aurion-world-root.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/read-aurion-world-root.ts)
- [server/aurionFactionQuestlineProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionFactionQuestlineProtocol.test.ts)
- [server/aurionFactionQuestlineProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionFactionQuestlineProtocol.ts)
- [server/aurionQuestlineProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionQuestlineProtocol.test.ts)
- [server/aurionQuestlineProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionQuestlineProtocol.ts)
- [server/aurionRegionCatalog.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionRegionCatalog.ts)
- [server/aurionRegionProgressionProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionRegionProgressionProtocol.ts)
- [server/aurionWebsiteOwnershipBoundary.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionWebsiteOwnershipBoundary.test.ts)
- [server/causality/globalStateReconciliationService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/globalStateReconciliationService.ts)
- [server/routes/causalityRouter.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routes/causalityRouter.ts)

</details>



Echoes of Aurion is a server-authoritative, persistent 3D MMORPG built around a deterministic "Living World" simulation where world state, NPC decisions, combat, crafting, and economic consequences evolve continuously. The backend is powered by a Node/Express and tRPC server backed by MariaDB (`README.md:1-28`). Clients include a React and Three.js web client (`client/src/App.tsx`) and a Godot mobile client (`docs/godot-migration/architecture.md`), both operating strictly as projective renderers. All causal mutations, state transitions, and historic receipts are governed by the core causality ledger (`server/routes/causalityRouter.ts:1-25`).

For a comprehensive breakdown of top-level directories, environment setup, and local test packs, see [Repository Layout and Getting Started](Repository-Layout-and-Getting-Started). For details on the architectural contract ensuring that all gameplay truth lives exclusively on the server, see [Single Authority Architecture and Ownership Boundaries](Single-Authority-Architecture-and-Ownership-Boundaries).

```mermaid
graph TD
  ClientApp["React Web Client (client/src/App.tsx)"] -->|tRPC / WebSocket| TrpcCore["Express tRPC Server (server/_core/trpc.ts)"]
  TrpcCore -->|Drizzle ORM| MariaDB["MariaDB Persistence (drizzle/schema.ts)"]
  TrpcCore -->|Causal Receipts & Ticks| CausalityRouter["Causality Router (server/routes/causalityRouter.ts)"]
  CausalityRouter -->|Reconciliation Service| ReconciliationSvc["Global State Reconciliation (server/causality/globalStateReconciliationService.ts)"]
```
Sources: `README.md:1-28`, `server/routes/causalityRouter.ts:1-25`, `server/causality/globalStateReconciliationService.ts:20-45`

## The Aurion Single Authority Principle

The core architectural tenet of the system is the **Aurion Single Authority** contract (`ARCHITECTURE_OWNERSHIP.md:5-10`). Aurion is the sole and exclusive owner of all gameplay, world simulation, NPC logic, quests, combat, progression, economy, database persistence, and causal receipts (`AGENTS.md:15-24`). 

Clients and rendering engines are strictly projective: they capture user inputs, display confirmed state, and render presentation layers without ever generating alternative gameplay truths (`README.md:51-56`). Historical projects such as `AX1` and `WASD` serve exclusively as donor provenance or migrated code lineages; they hold zero active runtime authority or second game-state truth (`ARCHITECTURE_OWNERSHIP.md:11-25`). Compliance with this boundary is continuously verified through automated tests (`server/aurionWebsiteOwnershipBoundary.test.ts:11-43`).

```mermaid
graph TD
  UserIntent["User Intent / Input"] -->|Validation & Rules| AurionAuth["Aurion Runtime Authority (ARCHITECTURE_OWNERSHIP.md)"]
  AurionAuth -->|State Transition| CausalReceipt["Causal Receipt Generation"]
  CausalReceipt -->|Persistence Commit| DatabaseCommit["MariaDB Database Commit"]
  DatabaseCommit -->|Independent Readback| ClientProjection["Projective Clients (xaurion / Godot)"]
```
Sources: `README.md:51-56`, `ARCHITECTURE_OWNERSHIP.md:26-44`, `server/aurionWebsiteOwnershipBoundary.test.ts:11-43`

For detailed exploration of the ownership rules, domain separation, and compliance verification suites, refer to [Single Authority Architecture and Ownership Boundaries](Single-Authority-Architecture-and-Ownership-Boundaries).

Sources: `SUMMARY.md:1-10`, `AGENTS.md:1-28`, `README.md:1-56`, `ARCHITECTURE_OWNERSHIP.md:1-45`, `server/aurionWebsiteOwnershipBoundary.test.ts:1-43`

---
