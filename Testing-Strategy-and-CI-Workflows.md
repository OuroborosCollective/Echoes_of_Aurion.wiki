# Testing Strategy and CI Workflows

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aim259-group-instances.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim259-group-instances.yml)
- [.github/workflows/aim262-visual-regression.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim262-visual-regression.yml)
- [.github/workflows/aim292-npc-multi-memory.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim292-npc-multi-memory.yml)
- [.github/workflows/aim535-item-manipulation-runtime.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim535-item-manipulation-runtime.yml)
- [.github/workflows/arelogic-companion-offline-runner.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/arelogic-companion-offline-runner.yml)
- [.github/workflows/aurion-pr-runtime-container-proof.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-pr-runtime-container-proof.yml)
- [client/src/xaurion/core/ParticleSystem.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/ParticleSystem.ts)
- [client/src/xaurion/integration/AurionGroupFinder.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionGroupFinder.test.tsx)
- [client/src/xaurion/integration/AurionGroupFinder.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionGroupFinder.tsx)
- [client/src/xaurion/integration/aurionWorldCore.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/aurionWorldCore.ts)
- [client/src/xaurion/integration/confirmedVisualEffects.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/confirmedVisualEffects.ts)
- [client/src/xaurion/world/TerrainSplatting.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/world/TerrainSplatting.ts)
- [docs/migrations/AIM253_NATIVE_ENCOUNTER_RECOVERY.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/AIM253_NATIVE_ENCOUNTER_RECOVERY.md)
- [docs/migrations/AIM262_DETERMINISTIC_PARTICLES.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/AIM262_DETERMINISTIC_PARTICLES.md)
- [docs/migrations/aim262-particle-source.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/aim262-particle-source.json)
- [drizzle/0076_aurion_investigation_deduction_receipts.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0076_aurion_investigation_deduction_receipts.sql)
- [e2e/aim259.groups.spec.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/aim259.groups.spec.ts)
- [playwright.aurion-groups.config.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/playwright.aurion-groups.config.ts)
- [playwright.aurion-migration.config.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/playwright.aurion-migration.config.ts)
- [scripts/ci/workflow-impact.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/ci/workflow-impact.test.mjs)
- [server/aim243WorldCore.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim243WorldCore.test.ts)
- [server/aim253EncounterMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim253EncounterMariaDb.test.ts)
- [server/aim262VisualEffects.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim262VisualEffects.test.ts)
- [server/npcInformationPropagation.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/npcInformationPropagation.ts)
- [server/npcInformationPropagationMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/npcInformationPropagationMariaDb.test.ts)
- [tests/hud-preview/hud-layout-audit.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/tests/hud-preview/hud-layout-audit.mjs)
- [tests/hud-preview/main.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/tests/hud-preview/main.tsx)

</details>



## Purpose and Scope
This document specifies the testing architecture, database integration suites, Playwright browser regression scripts, HUD layout verification tools, and selective GitHub Actions workflow impact tooling for *Echoes of Aurion*. The platform implements a multi-tier testing framework ensuring server authority across Node/Express+tRPC domains, MariaDB storage layers, and React/Three.js (`xaurion`) web clients.

Sources:
- `[.github/workflows/aurion-pr-runtime-container-proof.yml:1-132](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-pr-runtime-container-proof.yml#L1-L132)`
- `[scripts/ci/workflow-impact.test.mjs:1-151](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/ci/workflow-impact.test.mjs#L1-L151)`

---

## 1. Vitest Unit & MariaDB Suite Architecture
The test suite utilizes Vitest for both isolated pure-function unit testing and stateful database integration against pinned MariaDB containers (`mariadb:11.4.13`). Integration tests require an isolated test database (`_test` suffix) to verify transactional boundaries, schema migrations, and concurrent execution semantics.

### Suite Organization and Execution
- **Pure Unit Suites**: Validate protocol serialization, deterministic state math, and grammar compilers without external dependencies.
- **MariaDB Integration Suites**: Verify repository adapters, Drizzle transaction isolation, unique constraints, and rollback triggers (e.g., `server/aim253EncounterMariaDb.test.ts`).
- **Container Proofs**: CI pipelines execute candidate verification against exact HEAD commits using pinned container volumes and migration journals `[.github/workflows/aurion-pr-runtime-container-proof.yml:88-132](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-pr-runtime-container-proof.yml#L88-L132)`.

```mermaid
graph TD
  subgraph "Unit Space"
    A["FixedTimestepLoop"] --> B["Client/Server Shared Logic"]
    C["DeterministicPRNG"] --> B
  end
  subgraph "MariaDB Integration Space"
    D["drizzle-kit migrate"] --> E["aurion_runtime / _test"]
    E --> F["server/aim253EncounterMariaDb.test.ts"]
    E --> G["server/aim292NpcMultiMemoryMariaDb.test.ts"]
  end
  subgraph "CI Gate"
    H[".github/workflows/aurion-pr-runtime-container-proof.yml"] -->|Executes| D
    H -->|Executes| F
  end
```
*Figure 1: Natural Language Space to Code Entity Space: Test Execution and Database Integration Pipeline.*

Sources:
- `[.github/workflows/aurion-pr-runtime-container-proof.yml:88-132](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-pr-runtime-container-proof.yml#L88-L132)`
- `[server/aim253EncounterMariaDb.test.ts:1-87](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim253EncounterMariaDb.test.ts#L1-L87)`
- `[client/src/xaurion/integration/aurionWorldCore.ts:27-62](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/aurionWorldCore.ts#L27-L62)`

---

## 2. Playwright End-to-End & Browser Regression Suites
Playwright drives chromium-based headless browser tests for authenticated xaurion clients, spatial movement validation, multi-account group synchronization, and visual regression.

### Multi-Session and Isolated Workflows
- **Group Instance Testing**: `e2e/aim259.groups.spec.ts` coordinates multiple browser contexts to simulate concurrent player sessions interacting within a shared authority revision `[e2e/aim259.groups.spec.ts:80-94](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/aim259.groups.spec.ts#L80-L94)`.
- **Environment Isolation**: Workflows configure explicit environment variables (`AURION_E2E_ISOLATED`, `AURION_GROUP_E2E`) to isolate test runs against ephemeral MariaDB service containers `[.github/workflows/aim259-group-instances.yml:107-126](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim259-group-instances.yml#L107-L126)`.
- **Asset and Companion Validation**: Visual regression suites execute scenario matrices (`world`, `companion`, `assets`) to verify client rendering fidelity and state preservation across restarts `[.github/workflows/aim262-visual-regression.yml:80-141](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim262-visual-regression.yml#L80-L141)`.

```mermaid
graph TD
  subgraph "Playwright Suites"
    A["e2e/aim259.groups.spec.ts"] --> B["Multi-Context Browser Sessions"]
    C[".github/workflows/aim262-visual-regression.yml"] --> D["Scenario Matrix: world/companion/assets"]
  end
  subgraph "Application Runtime"
    B --> E["dist/index.js Express Server"]
    D --> E
    E --> F["MariaDB Test Database"]
  end
```
*Figure 2: Natural Language Space to Code Entity Space: Playwright E2E Test Topology.*

Sources:
- `[e2e/aim259.groups.spec.ts:1-127](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/aim259.groups.spec.ts#L1-L127)`
- `[.github/workflows/aim259-group-instances.yml:104-154](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim259-group-instances.yml#L104-L154)`
- `[.github/workflows/aim262-visual-regression.yml:80-157](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim262-visual-regression.yml#L80-L157)`

---

## 3. HUD and Forum Preview Harnesses
Layout and interface robustness are audited via specialized automated harnesses that measure DOM nodes in real Chromium instances under multiple responsive viewports.

### Layout Audit Implementation
`tests/hud-preview/hud-layout-audit.mjs` executes layout constraints across tablet and mobile viewports (e.g., Tab A9 landscape/portrait, small phone configurations):
- **Touch Targets**: Asserts that interactive controls satisfy minimum touch dimensions or extend hit areas via `::after` pseudoelements `[tests/hud-preview/hud-layout-audit.mjs:1-9]`.
- **Bounding Overlaps**: Computes bounding rect intersections for elements matching selectors like `.ax-orb`, `.ax-nav`, and `.ax-party` to prevent control collisions or off-screen positioning `[tests/hud-preview/hud-layout-audit.mjs:30-76]`.
- **Viewport States**: Evaluates variants including default state and expanded tracker/party panes `[tests/hud-preview/hud-layout-audit.mjs:32-40]`.

Sources:
- `[tests/hud-preview/hud-layout-audit.mjs:1-127](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/tests/hud-preview/hud-layout-audit.mjs#L1-L127)`

---

## 4. Workflow Impact Tooling & GitHub Workflows
The repository manages over 113 GitHub Actions workflows. To prevent redundant execution overhead, selective path triggers are enforced and audited programmatically.

### Selectivity Rules and Impact Testing
- **Impact Guard**: `scripts/ci/workflow-impact.test.mjs` asserts that domain-specific workflows (such as `.github/workflows/aim292-npc-multi-memory.yml` and `.github/workflows/aim535-item-manipulation-runtime.yml`) only execute when relevant server files, migration SQL scripts, or shared protocol files are modified `[scripts/ci/workflow-impact.test.mjs:5-103](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/ci/workflow-impact.test.mjs#L5-L103)`.
- **Path Matching**: Implements custom glob pattern matchers (`pathsForEvent`, `matches`) to inspect `pull_request` and `push` trigger block definitions against expected changed and unchanged path sets `[scripts/ci/workflow-impact.test.mjs:105-136](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/ci/workflow-impact.test.mjs#L105-L136)`.
- **Artifact Promotion**: Container build validation ensures that revision-bound artifacts carry correct build input manifests and checksum verifications before downstream deployment `[.github/workflows/aurion-pr-runtime-container-proof.yml:48-87](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-pr-runtime-container-proof.yml#L48-L87)`.
- **Companion Offline Runners**: `arelogic-companion-offline-runner.yml` exports sanitized operational demonstrations to offline neural verification harnesses while enforcing strict privacy boundary filters `[.github/workflows/arelogic-companion-offline-runner.yml:49-127](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/arelogic-companion-offline-runner.yml#L49-L127)`.

```mermaid
graph TD
  subgraph "CI Workflow Space"
    A[".github/workflows/aim292-npc-multi-memory.yml"] --> B["Trigger Path Filters"]
    C[".github/workflows/aim535-item-manipulation-runtime.yml"] --> B
    D["scripts/ci/workflow-impact.test.mjs"] -->|Asserts Selectivity| B
  end
  subgraph "Verification Engine"
    B --> E["Node Test Runner"]
    E --> F["drizzle-kit migrate"]
    E --> G["Vitest MariaDB Suites"]
  end
```
*Figure 3: Natural Language Space to Code Entity Space: Workflow Impact and Execution Gate.*

Sources:
- `[scripts/ci/workflow-impact.test.mjs:1-151](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/ci/workflow-impact.test.mjs#L1-L151)`
- `[.github/workflows/aurion-pr-runtime-container-proof.yml:48-87](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-pr-runtime-container-proof.yml#L48-L87)`
- `[.github/workflows/arelogic-companion-offline-runner.yml:1-127](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/arelogic-companion-offline-runner.yml#L1-L127)`
- `[.github/workflows/aim292-npc-multi-memory.yml:1-179](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim292-npc-multi-memory.yml#L1-L179)`

---
