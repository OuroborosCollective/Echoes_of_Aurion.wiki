# Client Projections of Server State

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aim259-group-instances.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim259-group-instances.yml)
- [.github/workflows/aim292-npc-multi-memory.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim292-npc-multi-memory.yml)
- [.github/workflows/aim535-item-manipulation-runtime.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim535-item-manipulation-runtime.yml)
- [assets/environment/street-lamp/Aurion_Street_Lamp_LOD0.glb](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/assets/environment/street-lamp/Aurion_Street_Lamp_LOD0.glb)
- [assets/environment/street-lamp/Aurion_Street_Lamp_LOD1.glb](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/assets/environment/street-lamp/Aurion_Street_Lamp_LOD1.glb)
- [assets/environment/street-lamp/Aurion_Street_Lamp_LOD2.glb](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/assets/environment/street-lamp/Aurion_Street_Lamp_LOD2.glb)
- [assets/environment/street-lamp/Aurion_Street_Lamp_LOD3.glb](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/assets/environment/street-lamp/Aurion_Street_Lamp_LOD3.glb)
- [assets/environment/street-lamp/README.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/assets/environment/street-lamp/README.md)
- [client/src/components/WorldLoadingScreen.mobile.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/WorldLoadingScreen.mobile.test.tsx)
- [client/src/components/WorldLoadingScreen.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/WorldLoadingScreen.test.tsx)
- [client/src/components/WorldLoadingScreen.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/WorldLoadingScreen.tsx)
- [client/src/xaurion/core/EnemyGlbFallback.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/EnemyGlbFallback.test.ts)
- [client/src/xaurion/core/EnemyGlbFallback.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/EnemyGlbFallback.ts)
- [client/src/xaurion/core/GLBModelManager.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/GLBModelManager.ts)
- [client/src/xaurion/core/GlbResourceBudget.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/GlbResourceBudget.test.ts)
- [client/src/xaurion/core/GlbResourceBudget.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/GlbResourceBudget.ts)
- [client/src/xaurion/core/GlbTextureEvidence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/GlbTextureEvidence.ts)
- [client/src/xaurion/core/NpcGlbFallback.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/NpcGlbFallback.test.ts)
- [client/src/xaurion/core/NpcGlbFallback.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/NpcGlbFallback.ts)
- [client/src/xaurion/core/UploadedAssetRuntime.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/UploadedAssetRuntime.test.ts)
- [client/src/xaurion/core/UploadedAssetRuntime.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/UploadedAssetRuntime.ts)
- [client/src/xaurion/integration/AurionGroupFinder.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionGroupFinder.test.tsx)
- [client/src/xaurion/integration/AurionGroupFinder.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionGroupFinder.tsx)
- [client/src/xaurion/integration/MobCatalogProjection.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/MobCatalogProjection.test.ts)
- [client/src/xaurion/integration/MobCatalogProjection.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/MobCatalogProjection.ts)
- [client/src/xaurion/integration/NpcFallbackProjection.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/NpcFallbackProjection.ts)
- [client/src/xaurion/integration/UploadedWorldCatalogProjection.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/UploadedWorldCatalogProjection.ts)
- [client/src/xaurion/integration/WorldAssetProjection.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/WorldAssetProjection.test.ts)
- [client/src/xaurion/integration/WorldAssetProjection.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/WorldAssetProjection.ts)
- [client/src/xaurion/world/TerrainSplatting.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/world/TerrainSplatting.ts)
- [docs/assets/monster-geometry-evidence-2026-10-15.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/assets/monster-geometry-evidence-2026-10-15.md)
- [docs/migrations/AIM291_ASSET_SHIPPING.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/AIM291_ASSET_SHIPPING.md)
- [e2e/aim253.glbActors.spec.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/aim253.glbActors.spec.ts)
- [e2e/aim259.groups.spec.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/aim259.groups.spec.ts)
- [e2e/aim291.assetShipping.spec.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/aim291.assetShipping.spec.ts)
- [playwright.aurion-groups.config.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/playwright.aurion-groups.config.ts)
- [scripts/ci/workflow-impact.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/ci/workflow-impact.test.mjs)
- [scripts/game-dev-aurion-adapter.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/game-dev-aurion-adapter.mjs)
- [scripts/seed-starter-village-street-lamp.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/seed-starter-village-street-lamp.ts)
- [tests/hud-preview/hud-layout-audit.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/tests/hud-preview/hud-layout-audit.mjs)
- [tests/hud-preview/main.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/tests/hud-preview/main.tsx)

</details>



## Purpose and Scope
This section details how the React and Three.js web client (`xaurion`) projects authoritative server state into performant 3D assets, entity fallback meshes, player equipment appearances, and UI subsystems. Following the Aurion Single Authority principle, all client projections are strictly view-only: they never write gameplay truth, alter physics, or determine combat outcomes. Instead, they render validated state updates received via authoritative web socket snapshots (`[client/src/xaurion/integration/NpcFallbackProjection.ts:48-51](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/NpcFallbackProjection.ts#L48-L51)`, `[client/src/xaurion/integration/WorldAssetProjection.ts:28-31](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/WorldAssetProjection.ts#L28-L31)`).

---

## 1. Mob and NPC Catalog and Fallback Projections
The client maintains presentation adapters that map raw server entities (mobs and NPCs) to approved GLB asset catalog entries. 

### Mob Presentation Pipeline (`MobCatalogProjection`)
The `MobCatalogProjection` class listens to confirmed zone combat events and entity snapshots, reconciling mob positions with localized animations (`[client/src/xaurion/integration/MobCatalogProjection.ts:21-36](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/MobCatalogProjection.ts#L21-L36)`). It selects presentation models using `selectEnemyGlb` based on the camera distance, presenting LOD levels (0, 1, or 2) while substituting legacy procedural capsules with verified animated actors (`[client/src/xaurion/integration/MobCatalogProjection.ts:42-74](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/MobCatalogProjection.ts#L42-L74)`).

```mermaid
graph TD
    subgraph "Natural Language Space: Mob Projection Workflow"
      A["Zone Combat / Snapshot Event"] --> B["Evaluate Camera Distance & LOD"]
      B --> C["Select Approved Enemy GLB"]
      C --> D["Animate via AnimatedGlbActor"]
    end
    subgraph "Code Entity Space"
      E["subscribeConfirmedMobCombat()"] --> F["MobCatalogProjection.preferredLod()"]
      F --> G["selectEnemyGlb()"]
      G --> H["AnimatedGlbActor"]
    end
    A -.-> E
    B -.-> F
    C -.-> G
    D -.-> H
```
*Diagram 1: Bridging Mob Projection workflow to concrete classes and functions.*

Sources: `[client/src/xaurion/integration/MobCatalogProjection.ts:21-74]`, `[client/src/xaurion/core/EnemyGlbFallback.ts:1-20](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/EnemyGlbFallback.ts#L1-L20)`

### NPC Fallback and LOD Management (`NpcFallbackProjection`)
`NpcFallbackProjection` manages catalog-backed NPC bodies (`[client/src/xaurion/integration/NpcFallbackProjection.ts:52-88](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/NpcFallbackProjection.ts#L52-L88)`). It fetches the runtime GLB catalog from `/api/game/glb-catalog`, applies failure caching, and manages an instanced fallback mesh (``THREE.InstancedMesh``) for distant NPCs (`[client/src/xaurion/integration/NpcFallbackProjection.ts:62-118](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/NpcFallbackProjection.ts#L62-L118)`).

Sources: `[client/src/xaurion/integration/NpcFallbackProjection.ts:52-118]`, `[client/src/xaurion/core/NpcGlbFallback.ts:1-30](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/NpcGlbFallback.ts#L1-L30)`

---

## 2. World Asset and Uploaded-Catalog Projections
World geometry and environment props are projected using spatial chunk coordinates and admin-approved GLB manifests.

### World Asset Streaming (`WorldAssetProjection`)
`WorldAssetProjection` renders view-only asset placements in the starter village and open world (`[client/src/xaurion/integration/WorldAssetProjection.ts:32-63](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/WorldAssetProjection.ts#L32-L63)`). It listens to confirmed zone position updates (`aurion:zone-snapshot`), queries chunk regions, and loads KTX2 compressed assets with raster fallback support (`[client/src/xaurion/integration/WorldAssetProjection.ts:48-63](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/WorldAssetProjection.ts#L48-L63)`).

```mermaid
graph TD
    subgraph "Natural Language Space: World Asset Pipeline"
      AA["Zone Snapshot Event"] --> BB["Determine Chunk Coordinate"]
      BB --> CC["Fetch Chunk Region Placements"]
      CC --> DD["Load & Render GLB / KTX2 Asset"]
    end
    subgraph "Code Entity Space"
      EE["WorldAssetProjection.onConfirmedZoneSnapshot()"] --> FF["splitWorldChunkPositionMm()"]
      FF --> GG["fetchRegion()"]
      GG --> HH["glbManager.loadStaticLodFamily()"]
    end
    AA -.-> EE
    BB -.-> FF
    CC -.-> GG
    DD -.-> HH
```
*Diagram 2: World asset projection flow mapped to code entities.*

Sources: `[client/src/xaurion/integration/WorldAssetProjection.ts:32-76]`, `[client/src/xaurion/core/UploadedAssetRuntime.ts:1-20](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/UploadedAssetRuntime.ts#L1-L20)`

### Uploaded Catalog Projections (`UploadedWorldCatalogProjection`)
`UploadedWorldCatalogProjection` overlays admin-approved environment and nature models onto the active scene (`[client/src/xaurion/integration/UploadedWorldCatalogProjection.ts:34-54](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/UploadedWorldCatalogProjection.ts#L34-L54)`). It deterministic places special assets such as the return stone, village fountains, and street lamps using helper bindings (`[client/src/xaurion/core/UploadedAssetRuntime.ts:73-166](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/UploadedAssetRuntime.ts#L73-L166)`).

Sources: `[client/src/xaurion/integration/UploadedWorldCatalogProjection.ts:34-68]`, `[client/src/xaurion/core/UploadedAssetRuntime.ts:73-166](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/UploadedAssetRuntime.ts#L73-L166)`

---

## 3. Equipment and Appearance Projections
Player character and equipment visuals are projected dynamically based on verified inventory selections and public avatar catalogs.

* **Public Player Catalogs**: Helpers like `publicPlayerCharacterCatalog` filter the catalog for valid player-public character models (`[client/src/xaurion/core/UploadedAssetRuntime.ts:31-36](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/UploadedAssetRuntime.ts#L31-L36)`).
* **Equipment Mapping**: `selectEquipmentCatalogAsset` determines the appropriate weapon or armor model for an equipment slot based on a deterministic hash of the item identity (`[client/src/xaurion/core/UploadedAssetRuntime.ts:38-50](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/UploadedAssetRuntime.ts#L38-L50)`).
* **Remote Appearance**: `RemotePublicAppearanceProjection` projects remote player characters into the Three.js scene with synchronized equipment sockets.

Sources: `[client/src/xaurion/core/UploadedAssetRuntime.ts:31-50]`, `[client/src/xaurion/integration/RemotePublicAppearanceProjection.ts:1-30](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/RemotePublicAppearanceProjection.ts#L1-L30)`

---

## 4. Loading Screens and Group Finder
The client features specialized UI overlays to bridge connection states and facilitate cooperative play.

### Loading Screens (`WorldLoadingScreen`)
The `WorldLoadingScreen` component provides visual feedback during asset streaming, chunk compilation, and initial zone handshakes (`[client/src/components/WorldLoadingScreen.tsx:1-40](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/WorldLoadingScreen.tsx#L1-L40)`). It adapts layout presentation for mobile and desktop viewports (`[client/src/components/WorldLoadingScreen.mobile.test.tsx:1-23](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/WorldLoadingScreen.mobile.test.tsx#L1-L23)`).

Sources: `[client/src/components/WorldLoadingScreen.tsx:1-50]`, `[client/src/components/WorldLoadingScreen.mobile.test.tsx:1-23](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/WorldLoadingScreen.mobile.test.tsx#L1-L23)`

### Group Finder (`AurionGroupFinder`)
`AurionGroupFinder` and its associated protocol schemas (`groupReadmodelSchema`, `GroupCommand`) drive the party and adventuring squad UI (`[e2e/aim259.groups.spec.ts:1-32](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/aim259.groups.spec.ts#L1-L32)`). It allows authenticated sessions to form revision-bound groups, coordinate multi-player dungeons, and manage party member invitations.

Sources: `[client/src/xaurion/integration/AurionGroupFinder.tsx:1-50]`, `[e2e/aim259.groups.spec.ts:1-40](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/aim259.groups.spec.ts#L1-L40)`

---
