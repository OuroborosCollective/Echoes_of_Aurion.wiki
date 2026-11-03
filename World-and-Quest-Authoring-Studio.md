# World and Quest Authoring Studio

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aurion-world-authoring-mariadb.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-world-authoring-mariadb.yml)
- [docs/godot-migration/world-authoring.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/godot-migration/world-authoring.md)
- [godot-client/authoring/quest_authoring_journal.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/authoring/quest_authoring_journal.gd)
- [godot-client/authoring/quest_authoring_state.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/authoring/quest_authoring_state.gd)
- [godot-client/authoring/world_authoring_state.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/authoring/world_authoring_state.gd)
- [godot-client/net/api/world_authoring_api.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/api/world_authoring_api.gd)
- [godot-client/tests/capture_world_authoring.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/capture_world_authoring.gd)
- [godot-client/tests/test_world_authoring_api_runtime.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_world_authoring_api_runtime.gd)
- [godot-client/tests/test_world_authoring_scene.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_world_authoring_scene.gd)
- [godot-client/tests/test_world_authoring_state.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_world_authoring_state.gd)
- [godot-client/tests/test_world_authoring_wire.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_world_authoring_wire.gd)
- [godot-client/ui/screens/quest_authoring_editor.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/ui/screens/quest_authoring_editor.gd)
- [godot-client/ui/screens/world_authoring_studio.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/ui/screens/world_authoring_studio.gd)
- [scripts/godot/world-authoring-api-runtime.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/world-authoring-api-runtime.mjs)
- [scripts/godot/world-authoring-wire.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/world-authoring-wire.mjs)
- [server/aurionAuthoringPersistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionAuthoringPersistence.ts)
- [server/aurionWorldAuthoringMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionWorldAuthoringMariaDb.test.ts)
- [server/questCompiler/adminService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/adminService.ts)
- [server/questCompiler/aurionQuestRouter.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/aurionQuestRouter.test.ts)
- [server/routes/aurionAuthoringRouter.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routes/aurionAuthoringRouter.ts)
- [server/routes/aurionQuestRouter.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routes/aurionQuestRouter.ts)

</details>



Purpose and Scope: This leaf page details the end-to-end world and quest authoring subsystem in Echoes of Aurion. It covers the strict proposal-plan-publish lifecycle contract, backend tRPC routers (`aurionQuestRouter` and `aurionAuthoringRouter`), database persistence and cryptographic receipts (`persistAuthoringReceipt`, `AdminQuestStudioService`), and the native Godot mobile/desktop authoring interface (`world_authoring_studio.gd`).

---

## 1. The Proposal → Plan → Publish Lifecycle

Echoes of Aurion enforces a strict separation between authoring drafts and production state. Owners and admins cannot directly mutate live world geometry or active quest graphs. Instead, all changes flow through a three-phase state machine:

1. **Proposal (`propose` / `proposeDraft`):** The author submits an unvalidated JSON structure representing a world design or quest template version via `AdminQuestStudioService.createDraftProposal()` [server/questCompiler/adminService.ts:113-113](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/adminService.ts#L113-L113) or client staging [godot-client/authoring/quest_authoring_state.gd:80-89](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/authoring/quest_authoring_state.gd#L80-L89).
2. **Plan (`plan` / `planPublishProposal`):** The backend compiles the draft against asset catalogs, zone bounds, and structural topology rules. It returns a signed `planHash`, expected predecessor hashes, and a flag `requiresHumanConfirmation: true` [server/routes/aurionQuestRouter.ts:53-58](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routes/aurionQuestRouter.ts#L53-L58).
3. **Publish (`publish` / `accept_apply`):** Upon explicit human review and confirmation, the client submits the `expectedPlanHash`. The server executes the atomic transaction, records an immutable authoring receipt, and updates active pointers.

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["DraftCreation"] --> B["DryRunPlanning"]
        B --> C["HumanReview"]
        C --> D["AtomicPublish"]
    end
    subgraph "CodeEntitySpace"
        E["AdminQuestStudioService.createDraftProposal"] --> F["AdminQuestStudioService.planPublishProposal"]
        F --> G["ConfirmationDialog"]
        G --> H["AdminQuestStudioService.publishProposal"]
        H --> I["persistAuthoringReceipt"]
    end
    A ==> E
    B ==> F
    C ==> G
    D ==> H
    H -.-> I
```
Sources: [server/questCompiler/adminService.ts:113-116](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/adminService.ts#L113-L116), [server/routes/aurionQuestRouter.ts:53-68](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routes/aurionQuestRouter.ts#L53-L68), [godot-client/ui/screens/world_authoring_studio.gd:92-110](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/ui/screens/world_authoring_studio.gd#L92-L110)

---

## 2. Authoring Routers and Backend Services

Server-side authoring is driven primarily by `AdminQuestStudioService` [server/questCompiler/adminService.ts:62-84](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/adminService.ts#L62-L84) and exposed over tRPC via `aurionQuestRouter` [server/routes/aurionQuestRouter.ts:9-114](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routes/aurionQuestRouter.ts#L9-L114) and `aurionAuthoringRouter`.

### Key Service Classes and Functions

* `AdminQuestStudioService`: Manages world facts, template registries, runtime evaluation, and persistence engines for quest authoring [server/questCompiler/adminService.ts:62-84](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/adminService.ts#L62-L84).
* `aurionQuestRouter`: Provides tRPC procedures for listing templates, pagination (`authoringTemplates`), proposing drafts (`proposeDraft`), planning (`publishPlan`), and committing publication (`publish`) [server/routes/aurionQuestRouter.ts:9-114](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routes/aurionQuestRouter.ts#L9-L114).
* `planWorldDesign`: Validates draft placements against the GLB asset store catalog (`glbImportStore`) and ensures approved asset purposes (`world-environment`, `world-nature`) [server/aurionAuthoringPersistence.ts:150-162](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionAuthoringPersistence.ts#L150-L162).

```typescript
// Example tRPC router definition for quest publishing operations
export const aurionQuestRouter = router({
  proposeDraft: adminProcedure.input(...).mutation(...),
  publishPlan: adminProcedure.input(...).mutation(...),
  publish: adminProcedure.input(...).mutation(...),
  publishReceipt: adminProcedure.input(...).mutation(...),
});
```
Sources: [server/questCompiler/adminService.ts:62-84](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/adminService.ts#L62-L84), [server/routes/aurionQuestRouter.ts:9-76](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routes/aurionQuestRouter.ts#L9-L76), [server/aurionAuthoringPersistence.ts:150-162](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionAuthoringPersistence.ts#L150-L162)

---

## 3. Authoring Persistence and Cryptographic Receipts

All published artifacts generate an immutable authoring receipt that anchors the operation to a cryptographic chain of custody.

### Receipt Structure and Hashing
Authoring receipts are constructed using `authoringHash()` [server/aurionAuthoringPersistence.ts:45-47](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionAuthoringPersistence.ts#L45-L47), which computes a SHA-256 digest over canonicalized JSON strings:

```typescript
export function authoringHash(value: unknown): string {
  return createHash("sha256").update(stableCatalogStringify(value), "utf8").digest("hex");
}
```

Receipts and versions are stored in MariaDB tables such as `aurionAuthoringReceipts`, `aurionWorldDesignVersions`, and `aurionQuestTemplateVersions`. Each receipt includes:
* `receiptId`: Prefixed identifier (e.g., `authoring:world:...` or `authoring:quest:...`) [server/aurionAuthoringPersistence.ts:102-102](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionAuthoringPersistence.ts#L102-L102).
* `planHash`: The verified plan checksum [server/aurionAuthoringPersistence.ts:118-118](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionAuthoringPersistence.ts#L118-L118).
* `previousHash`: The predecessor state hash for strict causality [server/aurionAuthoringPersistence.ts:119-119](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionAuthoringPersistence.ts#L119-L119).
* `resultHash`: The resulting applied state hash [server/aurionAuthoringPersistence.ts:120-120](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionAuthoringPersistence.ts#L120-L120).

Sources: [server/aurionAuthoringPersistence.ts:45-130](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionAuthoringPersistence.ts#L45-L130), [server/aurionWorldAuthoringMariaDb.test.ts:50-60](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionWorldAuthoringMariaDb.test.ts#L50-L60)

---

## 4. The Godot Weltstudio UI and Client Transport

The Godot client embeds the **Weltstudio** (`world_authoring_studio.gd`) and **Quest Authoring Editor** (`quest_authoring_editor.gd`) as mobile/desktop inspector controls. These components operate in strict projection-only mode, communicating via `AuthoringApi` tRPC wrappers (`godot-client/net/api/world_authoring_api.gd`) and tracking local transaction phases via `AuthoringState` (`godot-client/authoring/world_authoring_state.gd`).

```mermaid
graph TD
    subgraph "GodotClientSpace"
        WS["world_authoring_studio.gd"] --> QE["quest_authoring_editor.gd"]
        WS --> AS["AuthoringState"]
        QE --> AS
        WS --> API["AuthoringApi"]
        QE --> API
    end
    subgraph "BackendServerSpace"
        API --> TRPC["aurionQuestRouter / aurionAuthoringRouter"]
        TRPC --> SVC["AdminQuestStudioService"]
        TRPC --> PER[persistenceEngine]
    end
    API -- "HTTP POST /api/trpc/..." --> TRPC
```
Sources: [godot-client/ui/screens/world_authoring_studio.gd:1-43](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/ui/screens/world_authoring_studio.gd#L1-L43), [godot-client/ui/screens/quest_authoring_editor.gd:1-20](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/ui/screens/quest_authoring_editor.gd#L1-L20), [godot-client/net/api/world_authoring_api.gd:1-45](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/api/world_authoring_api.gd#L1-L45), [server/routes/aurionQuestRouter.ts:9-25](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routes/aurionQuestRouter.ts#L9-L25)

### Key Client UI Classes

* `world_authoring_studio.gd`: Root Godot control providing diagnostic inspection of confirmed zone entities, catalog placement pickers, and workflow triggers for AI drafts and plans [godot-client/ui/screens/world_authoring_studio.gd:1-113](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/ui/screens/world_authoring_studio.gd#L1-L113).
* `quest_authoring_editor.gd`: Sub-component for navigating quest template pages, copying versions, inspecting graph hierarchies in a `Tree` control, and initiating publish sequences [godot-client/ui/screens/quest_authoring_editor.gd:21-80](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/ui/screens/quest_authoring_editor.gd#L21-L80).
* `world_authoring_api.gd`: Manages tRPC HTTP requests, JSON payload marshalling, session generation validation, and error surfacing (`completed` and `failed` signals) [godot-client/net/api/world_authoring_api.gd:1-116](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/api/world_authoring_api.gd#L1-L116).

Sources: [godot-client/ui/screens/world_authoring_studio.gd:1-113](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/ui/screens/world_authoring_studio.gd#L1-L113), [godot-client/ui/screens/quest_authoring_editor.gd:21-80](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/ui/screens/quest_authoring_editor.gd#L21-L80), [godot-client/net/api/world_authoring_api.gd:1-116](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/api/world_authoring_api.gd#L1-L116)

---
