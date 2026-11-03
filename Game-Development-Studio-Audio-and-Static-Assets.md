# Game Development Studio, Audio and Static Assets

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/game-development-studio-smoke.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/game-development-studio-smoke.yml)
- [.github/workflows/os3a-fallback-live-probe.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/os3a-fallback-live-probe.yml)
- [AURION_AUDIO_ASSET_LEDGER.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AURION_AUDIO_ASSET_LEDGER.md)
- [AURION_AUDIO_SYSTEM.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AURION_AUDIO_SYSTEM.md)
- [ITCHIO_RELEASE_PREP.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/ITCHIO_RELEASE_PREP.md)
- [client/src/audioAssets.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/audioAssets.test.ts)
- [client/src/audioProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/audioProtocol.test.ts)
- [client/src/components/CausalStudioDashboard.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CausalStudioDashboard.test.tsx)
- [client/src/components/CausalStudioDashboard.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CausalStudioDashboard.tsx)
- [client/src/components/GameDevelopmentStudioWorkbench.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/GameDevelopmentStudioWorkbench.tsx)
- [client/src/lib/aurionAssets.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/lib/aurionAssets.ts)
- [client/src/pages/OperationsAdminMarkup.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/OperationsAdminMarkup.test.ts)
- [client/src/xaurion/core/SharedHumanoidRig.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/SharedHumanoidRig.test.ts)
- [client/src/xaurion/core/SharedHumanoidRig.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/SharedHumanoidRig.ts)
- [docs/assets/QUATERNIUS_SHARED_SKELETON_V1.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/assets/QUATERNIUS_SHARED_SKELETON_V1.md)
- [docs/game-development-studio-visual-production-and-worldbuilding/README.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/game-development-studio-visual-production-and-worldbuilding/README.md)
- [docs/game-development-studio-visual-production-and-worldbuilding/lokale-blender-arbeit-glb-gds-referenz.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/game-development-studio-visual-production-and-worldbuilding/lokale-blender-arbeit-glb-gds-referenz.md)
- [public/audio/ambient-boss-dungeon-world.wav](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/public/audio/ambient-boss-dungeon-world.wav)
- [public/audio/ambient-cave-world.wav](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/public/audio/ambient-cave-world.wav)
- [public/audio/ambient-city-world.wav](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/public/audio/ambient-city-world.wav)
- [public/audio/ambient-forest-world.wav](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/public/audio/ambient-forest-world.wav)
- [scripts/autonomous-npc-life-readback-contract.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/autonomous-npc-life-readback-contract.mjs)
- [scripts/autonomous-npc-life-readback-contract.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/autonomous-npc-life-readback-contract.test.mjs)
- [scripts/install-game-development-studio.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/install-game-development-studio.mjs)
- [scripts/os3a-fallback-live-probe.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/os3a-fallback-live-probe.ts)
- [scripts/package-itch-assets.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/package-itch-assets.mjs)
- [server/aurionAuthorityDocumentation.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionAuthorityDocumentation.test.ts)
- [server/gameDevelopmentStudioProduction.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameDevelopmentStudioProduction.ts)
- [server/gameDevelopmentStudioRuntime.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameDevelopmentStudioRuntime.test.ts)
- [server/glbSharedSkeletonClassifier.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbSharedSkeletonClassifier.test.ts)
- [server/openSource3dFallback.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/openSource3dFallback.test.ts)
- [server/openSource3dFallback.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/openSource3dFallback.ts)
- [shared/audioProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/audioProtocol.ts)
- [vite.itch.config.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/vite.itch.config.ts)

</details>



This page covers the technical architecture of the Game Development Studio (GDS) runtime and workbench, the open-source 3D fallback catalog (OS3A), the presentation-only audio protocol, and static content packaging for web and itch.io distribution.

---

## 1. Game Development Studio Runtime and Workbench

The Game Development Studio (`game-dev`) provides the visual production, inspection, validation, and packaging lane for asset ingestion. It is integrated with an Aurion-owned Human+AI control plane where gameplay truth remains strictly server-authoritative.

The GDS runtime is installed via pinned script execution [.github/workflows/game-development-studio-smoke.yml:48-49](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/game-development-studio-smoke.yml#L48-L49) and executed through isolated server adapters (`server/gameDevelopmentStudioRuntime.ts` and `server/gameDevelopmentStudioProduction.ts`) [server/gameDevelopmentStudioProduction.ts:1-16](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameDevelopmentStudioProduction.ts#L1-L16). 

### GDS Security and Execution Boundaries
The server runtime enforces strict security constraints before spawning the pinned binary:
- **Absolute Paths**: Commands require absolute server-owned paths to prevent traversal [server/gameDevelopmentStudioRuntime.test.ts:44-52](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameDevelopmentStudioRuntime.test.ts#L44-L52).
- **Command Whitelisting**: Disallowed subcommands or modifier flags (such as `--allow-invalid` or out-of-workspace targets) throw `GAME_DEV_COMMAND_NOT_ALLOWED` or `GAME_DEV_PATH_OUTSIDE_WORKSPACE` [server/gameDevelopmentStudioRuntime.test.ts:54-73](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameDevelopmentStudioRuntime.test.ts#L54-L73).
- **Credential Isolation**: Provider API keys (e.g., Tripo, Leonardo) are scrubbed from child process environments so that the pinned binary can report ready without inheriting external provider credentials [server/gameDevelopmentStudioRuntime.test.ts:99-132](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameDevelopmentStudioRuntime.test.ts#L99-L132).

```mermaid
graph TD
    ClientReq["Client / Admin Request"] --> GDSWorkbench["GameDevelopmentStudioWorkbench.tsx"]
    GDSWorkbench --> TrpcRoute["trpc.admin.developer.* routes"]
    TrpcRoute --> GDSProd["server/gameDevelopmentStudioProduction.ts"]
    GDSProd --> GDSRuntime["server/gameDevelopmentStudioRuntime.ts"]
    GDSRuntime --> Bin["game-dev CLI (pinned binary)"]
    Bin --> Workspace[".game-dev/workspace"]

```

Sources: ".github/workflows/game-development-studio-smoke.yml:48-49, server/gameDevelopmentStudioRuntime.ts:1-15, server/gameDevelopmentStudioProduction.ts:1-16, client/src/components/GameDevelopmentStudioWorkbench.tsx:1-50"

Sources: `.github/workflows/game-development-studio-smoke.yml:48-49`, `server/gameDevelopmentStudioRuntime.ts`, `server/gameDevelopmentStudioProduction.ts`, `client/src/components/GameDevelopmentStudioWorkbench.tsx`

---

## 2. Open-Source 3D Fallback (OS3A)

When custom authored GLB assets are missing or target low-spec hardware tiers (phone, tablet, desktop), Aurion falls back to the Open-Source 3D Fallback catalog defined in `shared/os3aFallbackCatalog.json` and managed via `server/openSource3dFallback.ts`.

### Gap Analysis and Reconciliation
The OS3A subsystem performs automated gap scans to match required visual categories against available catalog entries:
- **`os3aSource`**: Queries the registry of available fallback assets [client/src/components/GameDevelopmentStudioWorkbench.tsx:50](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/GameDevelopmentStudioWorkbench.tsx#L50).
- **`os3aGapScan`**: Computes missing asset requirements across tiers [client/src/components/GameDevelopmentStudioWorkbench.tsx:51](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/GameDevelopmentStudioWorkbench.tsx#L51).
- **`os3aGapReconcile`**: Ingests and registers missing mappings atomically [client/src/components/GameDevelopmentStudioWorkbench.tsx:52-59](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/GameDevelopmentStudioWorkbench.tsx#L52-L59).

```mermaid
graph TD
    Scan["os3aGapScan"] --> Catalog["shared/os3aFallbackCatalog.json"]
    Catalog --> Match["os3aSearch"]
    Match --> Reconcile["os3aGapReconcile"]
    Reconcile --> DB[(MariaDB Asset Registry)]

```

Sources: "client/src/components/GameDevelopmentStudioWorkbench.tsx:50-59, server/openSource3dFallback.ts:1-20"

Sources: `client/src/components/GameDevelopmentStudioWorkbench.tsx:50-59`, `server/openSource3dFallback.ts`, `shared/os3aFallbackCatalog.json`

---

## 3. Audio Protocol and Presentation Architecture

Aurion implements a presentation-only audio protocol (`shared/audioProtocol.ts`) [shared/audioProtocol.ts:1-6]. Audio events originate from confirmed server-side or local gameplay state, but **no audio event is permitted to authorize gameplay, rewards, movement, or state mutations**.

### Audio Categories and Cues
The protocol defines explicit schemas across seven presentation categories: `ambient`, `interaction`, `combat`, `movement`, `progression`, `resource`, and `crafting` [shared/audioProtocol.ts:9]. Key helper functions include:
- `audioCueForFootstep(surface, gait, stride)`: Maps surface interactions (`earth`, `sand`, `grass`, `stone`, `wood`, `water`) to movement cues [shared/audioProtocol.ts:83-85](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/audioProtocol.ts#L83-L85).
- `audioCueForWeapon(weapon)`: Maps weapon families (`sharp`, `pointed`, `blunt`) to combat attack cues [shared/audioProtocol.ts:93-95](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/audioProtocol.ts#L93-L95).
- `audioCueForCreature(creature, action)`: Maps creatures (`wolf`, `human`, `monster`) and actions (`attack`, `death`) to audio events [shared/audioProtocol.ts:97-99](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/audioProtocol.ts#L97-L99).

Asset resolution is handled via `client/src/lib/aurionAssets.ts`, mapping logical cue IDs to static soundtrack masters and sound effects stored in public directories [client/src/lib/aurionAssets.ts:20-53](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/lib/aurionAssets.ts#L20-L53).

```mermaid
graph TD
    GameplayState["Confirmed Gameplay State"] --> Protocol["shared/audioProtocol.ts"]
    Protocol --> CueGen["audioCueForFootstep / audioCueForWeapon"]
    CueGen --> AssetRes["client/src/lib/aurionAssets.ts"]
    AssetRes --> AudioOutput["HTML5 Audio / Web Audio API"]

```

Sources: "shared/audioProtocol.ts:1-105, client/src/lib/aurionAssets.ts:20-66"

Sources: `shared/audioProtocol.ts`, `client/src/lib/aurionAssets.ts`

---

## 4. Static Content, Itch.io Packaging and Distribution

Static assets, including textures, audio tracks, terrain maps, and UI elements, are organized within `public/`, `assets/`, and `public-site/`. For itch.io publishing, standalone HTML5 distributions are bundled via `vite.itch.config.ts` and `scripts/package-itch-assets.mjs`.

### Itch Packaging Pipeline
- **Relative Path Resolution**: `vite.itch.config.ts` enforces `base: "./"` so that assets correctly resolve when hosted under platform CDN subdirectories [vite.itch.config.ts:22-23](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/vite.itch.config.ts#L22-L23).
- **Integrity Verification**: `scripts/package-itch-assets.mjs` validates fetched release assets against `shared/releaseAssetIntegrity.json` and `shared/audioAssetIntegrity.json`, verifying exact byte sizes and SHA-256 checksums before generating the final distribution package [scripts/package-itch-assets.mjs:21-32](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/package-itch-assets.mjs#L21-L32).

```mermaid
graph TD
    SourceAssets["Static Assets & Manifests"] --> ItchConfig["vite.itch.config.ts"]
    ItchConfig --> PackScript["scripts/package-itch-assets.mjs"]
    PackScript --> IntegrityCheck["SHA-256 & Byte Verification"]
    IntegrityCheck --> ItchOutput["dist/itch/aurion-assets/"]

```

Sources: "vite.itch.config.ts:1-38, scripts/package-itch-assets.mjs:20-67"

Sources: `vite.itch.config.ts`, `scripts/package-itch-assets.mjs`, `shared/releaseAssetIntegrity.json`, `shared/audioAssetIntegrity.json`

---
