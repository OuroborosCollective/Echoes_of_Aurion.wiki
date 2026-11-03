# MMOEngine and Open World Runtime

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aim290-renderer-recovery.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim290-renderer-recovery.yml)
- [bun.lock](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/bun.lock)
- [client/src/xaurion/components/CraftingModal.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/CraftingModal.tsx)
- [client/src/xaurion/core/MMOEngine.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/MMOEngine.ts)
- [client/src/xaurion/core/WebGpuRenderer.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/WebGpuRenderer.ts)
- [client/src/xaurion/entities/OpenWorldPlayer.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/entities/OpenWorldPlayer.ts)
- [client/src/xaurion/entities/OpenWorldPlayerAura.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/entities/OpenWorldPlayerAura.test.ts)
- [client/src/xaurion/integration/AurionAuthorityHud.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionAuthorityHud.test.tsx)
- [client/src/xaurion/integration/AurionAuthorityHud.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionAuthorityHud.tsx)
- [client/src/xaurion/integration/AurionOpenWorldRuntime.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionOpenWorldRuntime.test.tsx)
- [client/src/xaurion/integration/AurionOpenWorldRuntime.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionOpenWorldRuntime.tsx)
- [client/src/xaurion/integration/ConfirmedChunkProjection.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/ConfirmedChunkProjection.ts)
- [client/src/xaurion/integration/aurionAuthorityAdapter.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/aurionAuthorityAdapter.ts)
- [client/src/xaurion/integration/aurionOpenWorldRuntime.css](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/aurionOpenWorldRuntime.css)
- [client/src/xaurion/world/OpenWorldLandscape.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/world/OpenWorldLandscape.ts)
- [client/src/xaurion/world/WorldChunkManager.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/world/WorldChunkManager.ts)
- [client/src/xaurion/world/WorldSurfaceAtlas.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/world/WorldSurfaceAtlas.test.ts)
- [client/src/xaurion/world/WorldSurfaceAtlas.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/world/WorldSurfaceAtlas.ts)
- [client/src/xaurion/world/assets/aurion-surface-atlas.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/world/assets/aurion-surface-atlas.json)
- [client/src/xaurion/world/assets/aurion-surface-atlas.webp](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/world/assets/aurion-surface-atlas.webp)
- [docs/aurion-world-chunk-projection-v2.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/aurion-world-chunk-projection-v2.md)
- [docs/migrations/AIM290_RENDERER_RECOVERY.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/AIM290_RENDERER_RECOVERY.md)
- [docs/migrations/aim239-determinism-adaptations.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/aim239-determinism-adaptations.json)
- [docs/migrations/ax1-surface-atlas-adaptations.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/ax1-surface-atlas-adaptations.json)
- [docs/migrations/fantasy-tree-visual-adaptations.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/fantasy-tree-visual-adaptations.json)
- [e2e/aim254.authenticatedMigration.spec.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/aim254.authenticatedMigration.spec.ts)
- [e2e/aim290.rendererRecovery.spec.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/aim290.rendererRecovery.spec.ts)
- [e2e/ax1.ui.spec.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/ax1.ui.spec.ts)
- [server/aim242AuthorityAdapter.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim242AuthorityAdapter.test.ts)
- [server/aurionXaurionIntegration.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionXaurionIntegration.test.ts)
- [server/causality/worldCausalRootService.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/worldCausalRootService.test.ts)
- [server/causality/worldCausalRootService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/worldCausalRootService.ts)
- [server/threeVersionShippingContract.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/threeVersionShippingContract.test.ts)
- [server/worldChunkProjectionRuntime.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldChunkProjectionRuntime.test.ts)

</details>



## Purpose and Scope
This page details the client-side 3D runtime architecture for *Echoes of Aurion* (`xaurion`). It covers the bootstrap sequence in `client/src/xaurion/integration/AurionOpenWorldRuntime.tsx`, the subsystem architecture of `MMOEngine` in `client/src/xaurion/core/MMOEngine.ts`, the graphics abstraction layer and context-loss recovery protocols, and the authority adapter bridging client projections with server-authoritative game state (`client/src/xaurion/integration/aurionAuthorityAdapter.ts`).

---

## 1. AurionOpenWorldRuntime Bootstrap & Initialization

The open world session begins when the authenticated user launches the open world view [client/src/xaurion/integration/AurionOpenWorldRuntime.tsx:74-122](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionOpenWorldRuntime.tsx#L74-L122). The bootstrap workflow manages authentication state, public character picker resolution [client/src/xaurion/integration/AurionOpenWorldRuntime.tsx:21](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionOpenWorldRuntime.tsx#L21), GLB asset catalog fetching [client/src/xaurion/integration/AurionOpenWorldRuntime.tsx:8], zone ticket issuance, and WebSocket network connection establishment via `ZoneMovementClient`.

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["OpenWorldLaunch"]
        B["CharacterSelectionGate"]
        C["ZoneTicketAcquisition"]
        D["OpenWorldRuntimeMount"]
    end
    subgraph "CodeEntitySpace"
        E["AurionOpenWorldRuntime()"]:::code
        F["PublicCharacterPicker"]:::code
        G["issueZoneTicket"]:::code
        H["ZoneMovementClient"]:::code
        I["MMOEngine"]:::code
    end
    A --> E
    B --> F
    C --> G
    D --> H
    H --> I

    classDef code font-family:monospace;
```
*Diagram 1: Bootstrap architectural mapping from system concepts to code entities.*

Sources: [client/src/xaurion/integration/AurionOpenWorldRuntime.tsx:74-122](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionOpenWorldRuntime.tsx#L74-L122), [client/src/xaurion/integration/AurionOpenWorldRuntime.test.tsx:50-104](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionOpenWorldRuntime.test.tsx#L50-L104)

---

## 2. MMOEngine Scenes, Cameras, and Frame Loop

`MMOEngine` serves as the container for the Three.js scene graph, rendering lifecycle, and core client game subsystems [client/src/xaurion/core/MMOEngine.ts:66-184](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/MMOEngine.ts#L66-L184). 

### Core Subsystems
* **Landscape (`OpenWorldLandscape`)**: Manages terrain chunk streaming, elevation sampling, and surface collision geometry [client/src/xaurion/core/MMOEngine.ts:32](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/MMOEngine.ts#L32), [client/src/xaurion/core/MMOEngine.ts:74](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/MMOEngine.ts#L74).
* **Player (`OpenWorldPlayer`)**: Manages local player spatial representation, skeletal mesh attachment, and client-side movement interpolation [client/src/xaurion/core/MMOEngine.ts:33](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/MMOEngine.ts#L33), [client/src/xaurion/core/MMOEngine.ts:75](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/MMOEngine.ts#L75).
* **Mob & Loot Managers**: Project server-authoritative entities and drop items into the client scene graph [client/src/xaurion/core/MMOEngine.ts:35](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/MMOEngine.ts#L35), [client/src/xaurion/core/MMOEngine.ts:36](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/MMOEngine.ts#L36).
* **Camera Director (`Ax1CameraDirector`)**: Manages a 3rd-person orbit/follow camera with configurable field-of-view, look-ahead interpolation, pitch/yaw rotation, and minimum ground clearance [client/src/xaurion/core/MMOEngine.ts:117-140](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/MMOEngine.ts#L117-L140). Aurion movement is camera-relative, but autonomous yaw following is disabled (`autoFollowEnabled = false`) to prevent modification of authoritative movement vectors without explicit user orbit input [client/src/xaurion/core/MMOEngine.ts:130](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/MMOEngine.ts#L130).

Sources: [client/src/xaurion/core/MMOEngine.ts:66-184](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/MMOEngine.ts#L66-L184)

---

## 3. WebGPU/WebGL Renderer and Context-Loss Recovery

The rendering backend is instantiated via `createRuntimeRenderer` [client/src/xaurion/integration/AurionOpenWorldRuntime.tsx:20](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionOpenWorldRuntime.tsx#L20), selecting WebGPU or WebGL2 based on browser capabilities and fallback policies.

### Context-Loss Handling and Recovery
When graphics context or device loss occurs (e.g., via `WEBGL_lose_context` extension simulation in automated tests), the engine captures the failure event, disposes of active resources safely, and re-initializes the rendering context without terminating the network socket or player session [e2e/aim254.authenticatedMigration.spec.ts:66-78](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/aim254.authenticatedMigration.spec.ts#L66-L78).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["ContextLossEvent"]
        B["ResourceCleanup"]
        C["RendererRecreation"]
        D["StateRestoration"]
    end
    subgraph "CodeEntitySpace"
        E["WEBGL_lose_context"]:::code
        F["RendererHandle.dispose()"]:::code
        G["createRuntimeRenderer()"]:::code
        H["AurionOpenWorldRuntime"]:::code
    end
    A --> E
    E --> F
    F --> G
    G --> H

    classDef code font-family:monospace;
```
*Diagram 2: Context-loss recovery workflow and code entity relationships.*

Sources: [.github/workflows/aim290-renderer-recovery.yml:1-132](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim290-renderer-recovery.yml#L1-L132), [e2e/aim254.authenticatedMigration.spec.ts:66-78](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/aim254.authenticatedMigration.spec.ts#L66-L78)

---

## 4. The Authority Adapter and Projection Bridges

The authority adapter (`bindAurionAuthorityProjection`) enforces the principle that all gameplay truth lives on the server while the client acts as a projective renderer [client/src/xaurion/integration/aurionAuthorityAdapter.ts:23-28](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/aurionAuthorityAdapter.ts#L23-L28).

### Key Adaptations
* **Server Authority Enforced**: Synthetic simulated players are disposed, and mob manager server authority is enabled [client/src/xaurion/integration/aurionAuthorityAdapter.ts:33-34](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/aurionAuthorityAdapter.ts#L33-L34).
* **Mutation Stubs**: Local truth-writing methods on the player object (such as `takeDamage`, `gainXp`, `consumeResource`, `equipItem`) are overridden to return safe defaults or no-ops, redirecting mutations through the confirmed action corridor [server/aim242AuthorityAdapter.test.ts:101-114](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim242AuthorityAdapter.test.ts#L101-L114).
* **Camera-Relative Movement Intent**: Player movement controls translate local keyboard or joystick inputs into camera-relative directional vectors via `ax1MovementToAurionIntent` [client/src/xaurion/integration/aurionAuthorityAdapter.ts:17](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/aurionAuthorityAdapter.ts#L17).

Sources: [client/src/xaurion/integration/aurionAuthorityAdapter.ts:23-115](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/aurionAuthorityAdapter.ts#L23-L115), [server/aim242AuthorityAdapter.test.ts:11-115](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim242AuthorityAdapter.test.ts#L11-L115)

---
