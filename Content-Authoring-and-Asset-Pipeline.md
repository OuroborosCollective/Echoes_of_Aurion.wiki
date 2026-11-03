# Content Authoring and Asset Pipeline

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aurion-world-authoring-mariadb.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-world-authoring-mariadb.yml)
- [client/src/pages/GlbUpload.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/GlbUpload.test.tsx)
- [client/src/pages/GlbUpload.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/GlbUpload.tsx)
- [godot-client/authoring/quest_authoring_journal.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/authoring/quest_authoring_journal.gd)
- [godot-client/authoring/quest_authoring_state.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/authoring/quest_authoring_state.gd)
- [godot-client/net/api/world_authoring_api.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/api/world_authoring_api.gd)
- [godot-client/tests/capture_world_authoring.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/capture_world_authoring.gd)
- [godot-client/tests/test_world_authoring_api_runtime.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_world_authoring_api_runtime.gd)
- [godot-client/tests/test_world_authoring_scene.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_world_authoring_scene.gd)
- [godot-client/tests/test_world_authoring_state.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_world_authoring_state.gd)
- [godot-client/ui/screens/quest_authoring_editor.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/ui/screens/quest_authoring_editor.gd)
- [godot-client/ui/screens/world_authoring_studio.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/ui/screens/world_authoring_studio.gd)
- [scripts/glb-import.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/glb-import.mjs)
- [scripts/godot/world-authoring-api-runtime.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/world-authoring-api-runtime.mjs)
- [server/aurionWorldAuthoringMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionWorldAuthoringMariaDb.test.ts)
- [server/glbAssetClassifier.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbAssetClassifier.test.ts)
- [server/glbAssetClassifier.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbAssetClassifier.ts)
- [server/glbCatalogFamilies.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbCatalogFamilies.test.ts)
- [server/glbImportPlan.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbImportPlan.ts)
- [server/glbImportStore.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbImportStore.ts)
- [server/glbSharedSkeletonImportPlan.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbSharedSkeletonImportPlan.test.ts)
- [server/glbSmartUpload.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbSmartUpload.test.ts)
- [server/glbSmartUploadIntegrationContract.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbSmartUploadIntegrationContract.test.ts)
- [server/questCompiler/adminService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/adminService.ts)
- [server/questCompiler/aurionQuestRouter.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/aurionQuestRouter.test.ts)
- [server/routes/aurionAuthoringRouter.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routes/aurionAuthoringRouter.ts)
- [server/routes/aurionQuestRouter.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routes/aurionQuestRouter.ts)
- [shared/glbImportContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/glbImportContract.ts)

</details>



## Purpose and Scope
This page serves as a high-level overview of the world and quest authoring subsystems, administrative tooling, and the GLB asset ingestion pipeline in *Echoes of Aurion*. It bridges human-facing authoring interfaces—such as the Godot Weltstudio and React-based administration portals—with server-authoritative persistence engines and cryptographic receipt ledgers. 

For granular technical specifications, refer to the child pages:
- [World and Quest Authoring Studio](World-and-Quest-Authoring-Studio)
- [GLB Import, Classification and Catalog](GLB-Import-Classification-and-Catalog)
- [Visual Compilers, Avatars and Equipment Visuals](Visual-Compilers-Avatars-and-Equipment-Visuals)
- [Game Development Studio, Audio and Static Assets](Game-Development-Studio-Audio-and-Static-Assets)

---

## 8.1 World and Quest Authoring Studio
The authoring studio manages the Proposal → Plan → Publish lifecycle for world design versions and quest templates. Edits made by administrators are submitted as untrusted proposals via tRPC endpoints [server/routes/aurionQuestRouter.ts:37-68](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routes/aurionQuestRouter.ts#L37-L68), evaluated and verified for topological and structural safety by backend services [server/questCompiler/adminService.ts:62-130](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/adminService.ts#L62-L130), and committed to MariaDB alongside cryptographic authoring receipts.

Clients interact with this layer through native mobile UI components in Godot (`world_authoring_studio.gd`) or web administrative dashboards, ensuring that human-confirmed changes maintain strict state invariants before hitting active zone runtimes [godot-client/ui/screens/world_authoring_studio.gd:1-43](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/ui/screens/world_authoring_studio.gd#L1-L43).

```mermaid
graph TD
    subgraph "Natural Language Space"
        UserProposal[""AdminQuestDraftProposal""]
        QuestEditorUI[""GodotWeltstudioUI""]
    end
    subgraph "Code Entity Space"
        Router[""aurionQuestRouter.ts""]
        Service[""AdminQuestStudioService""]
        Persistence[""aurionAuthoringPersistence.ts""]
    end
    UserProposal --> QuestEditorUI
    QuestEditorUI -->|tRPC Mutation| Router
    Router --> Service
    Service --> Persistence
```
*Sources: `server/questCompiler/adminService.ts:62-130` [server/questCompiler/adminService.ts:62-130](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/questCompiler/adminService.ts#L62-L130), `godot-client/ui/screens/world_authoring_studio.gd:1-43` [godot-client/ui/screens/world_authoring_studio.gd:1-43](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/ui/screens/world_authoring_studio.gd#L1-L43), `server/routes/aurionQuestRouter.ts:37-68` [server/routes/aurionQuestRouter.ts:37-68](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routes/aurionQuestRouter.ts#L37-L68) *

For details, see [World and Quest Authoring Studio](World-and-Quest-Authoring-Studio).

---

## 8.2 GLB Import, Classification and Catalog
The GLB asset pipeline handles incoming binary 3D models (`.glb`), validating their magic bytes, chunk layouts, and structural integrity before ingestion. The `glbImportStore` coordinates persistence and schema revisions, while the automated classifier inspects nodes, meshes, skins, and animations to categorize assets into characters, enemies, armor, weapons, or environmental props [server/glbImportStore.ts:1-88](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbImportStore.ts#L1-L88), [server/glbAssetClassifier.ts:1-25](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbAssetClassifier.ts#L1-L25).

Administrators utilize batch upload interfaces (`GlbUpload.tsx`) equipped with LOD mapping controls and smart classification previews to populate the runtime asset catalog [client/src/pages/GlbUpload.tsx:1-44](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/GlbUpload.tsx#L1-L44).

```mermaid
graph TD
    subgraph "Natural Language Space"
        UploadUI[""SmartUploadComponent""]
        AssetFile[""BinaryGLBFile""]
    end
    subgraph "Code Entity Space"
        Classifier[""classifyGlbBase64""]
        Store[""glbImportStore.ingest""]
        Schema[""glbImportReceiptSchema""]
    end
    AssetFile --> UploadUI
    UploadUI -->|Base64 Payload| Classifier
    Classifier --> Store
    Store --> Schema
```
*Sources: `server/glbImportStore.ts:1-88` [server/glbImportStore.ts:1-88](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbImportStore.ts#L1-L88), `server/glbAssetClassifier.ts:1-25` [server/glbAssetClassifier.ts:1-25](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbAssetClassifier.ts#L1-L25), `client/src/pages/GlbUpload.tsx:1-44` [client/src/pages/GlbUpload.tsx:1-44](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/GlbUpload.tsx#L1-L44) *

For details, see [GLB Import, Classification and Catalog](GLB-Import-Classification-and-Catalog).

---

## 8.3 Visual Compilers, Avatars and Equipment Visuals
Once ingested, raw asset geometry and skeletal rigs undergo deterministic morphological compilation. This subsystem ensures canonical avatar profiles and equipment attachments (such as weapons, helms, and shoulder guards) map cleanly to shared humanoid rig contracts without distorting server-authoritative collision boxes or stats [server/glbAssetClassifier.ts:12-24](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbAssetClassifier.ts#L12-L24).

For details, see [Visual Compilers, Avatars and Equipment Visuals](Visual-Compilers-Avatars-and-Equipment-Visuals).

---

## 8.4 Game Development Studio, Audio and Static Assets
The Game Development Studio (GDS) workbench integrates authoring tools with runtime fallback models, audio protocol definitions, and packaging scripts for distribution (such as Itch.io builds). Static content inside `public/`, `assets/`, and `public-site/` is bundled alongside compiled game data to support both browser-based clients (`xaurion`) and native mobile runtimes.

For details, see [Game Development Studio, Audio and Static Assets](Game-Development-Studio-Audio-and-Static-Assets).

---
