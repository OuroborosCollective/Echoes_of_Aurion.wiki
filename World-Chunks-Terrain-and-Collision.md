# World Chunks, Terrain and Collision

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/issue323-exploration-memory.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/issue323-exploration-memory.yml)
- [WASD_AURION_GLOBAL_WORLD_LEDGER.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/WASD_AURION_GLOBAL_WORLD_LEDGER.md)
- [aim-599-deterministische-terrain-pipeline.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/aim-599-deterministische-terrain-pipeline.md)
- [aim296-bvh-performance-receipt.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/aim296-bvh-performance-receipt.json)
- [client/src/components/AchievementsGallery.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/AchievementsGallery.test.tsx)
- [client/src/components/AchievementsGallery.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/AchievementsGallery.tsx)
- [docs/aurion-deterministic-terrain-pipeline-aim599.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/aurion-deterministic-terrain-pipeline-aim599.md)
- [docs/world-nature-collision.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/world-nature-collision.md)
- [drizzle/0022_aurion_world_chunk_deltas.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0022_aurion_world_chunk_deltas.sql)
- [drizzle/0023_aurion_world_presence_epochs.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0023_aurion_world_presence_epochs.sql)
- [e2e/world.nature-collision.spec.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/world.nature-collision.spec.ts)
- [scripts/balancing/aurion-cag-design-canary.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/balancing/aurion-cag-design-canary.ts)
- [scripts/compile-world-assets.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/compile-world-assets.mjs)
- [scripts/compile-world-colliders.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/compile-world-colliders.mjs)
- [scripts/world-glb-geometry.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/world-glb-geometry.mjs)
- [scripts/world-slice/cold-read.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/world-slice/cold-read.ts)
- [server/_core/corsOrigin.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/corsOrigin.ts)
- [server/aurionCagDesignOracle.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCagDesignOracle.test.ts)
- [server/aurionCagDesignOracle.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCagDesignOracle.ts)
- [server/aurionCagProbeReceiptParity.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCagProbeReceiptParity.test.ts)
- [server/causality/worldChunkProjectionService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/worldChunkProjectionService.ts)
- [server/deterministicTerrainPipeline.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/deterministicTerrainPipeline.test.ts)
- [server/explorationActorObservation.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/explorationActorObservation.test.ts)
- [server/explorationActorObservation.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/explorationActorObservation.ts)
- [server/explorationMemoryPersistence.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/explorationMemoryPersistence.test.ts)
- [server/explorationMemoryPersistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/explorationMemoryPersistence.ts)
- [server/globalWorldProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/globalWorldProtocol.test.ts)
- [server/globalWorldProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/globalWorldProtocol.ts)
- [server/natureCollisionApproach.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/natureCollisionApproach.test.ts)
- [server/worldChunkAction.e2e.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldChunkAction.e2e.test.ts)
- [server/worldChunkActionProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldChunkActionProtocol.test.ts)
- [server/worldChunkActionProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldChunkActionProtocol.ts)
- [server/worldChunkProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldChunkProtocol.test.ts)
- [server/worldChunkStreamingProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldChunkStreamingProtocol.test.ts)
- [server/worldEpochReactionProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldEpochReactionProtocol.test.ts)
- [server/worldEpochReactionProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldEpochReactionProtocol.ts)
- [server/worldNatureCollision.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldNatureCollision.test.ts)
- [server/worldNatureCollision.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldNatureCollision.ts)
- [server/worldPresenceProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldPresenceProtocol.test.ts)
- [server/worldPresenceProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldPresenceProtocol.ts)
- [server/worldSlice.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldSlice.ts)
- [shared/aurionCagDesignProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCagDesignProtocol.ts)
- [shared/deterministicTerrainPipelineProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/deterministicTerrainPipelineProtocol.ts)
- [shared/worldChunkProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/worldChunkProtocol.ts)
- [shared/worldChunkStreamingProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/worldChunkStreamingProtocol.ts)
- [shared/worldCollisionManifest.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/worldCollisionManifest.json)
- [shared/worldSliceProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/worldSliceProtocol.ts)

</details>



## Purpose and Scope
This page details the deterministic terrain generation pipeline, chunk streaming architecture, delta-only persistence, world slices, exploration memory tracking, and nature collision models in *Echoes of Aurion*. All spatial truths—terrain heights, material assignments, biome distribution, and collision boundaries—are calculated deterministically from world seeds and revisions without client-side provider drift `[shared/worldChunkProtocol.ts:1-45]`, `[shared/deterministicTerrainPipelineProtocol.ts:1-35](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/deterministicTerrainPipelineProtocol.ts#L1-L35)`.

---

## 1. Deterministic Terrain Pipeline

The terrain pipeline builds 64,000 mm × 64,000 mm world chunks divided into a 16 × 16 tile grid `[shared/worldChunkProtocol.ts:1-60](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/worldChunkProtocol.ts#L1-L60)`. Each tile contains millimeter-precise heightmaps (`heightMm`), surface classifications (grass, riverbank, stone, forest floor, ash, ruin path), and material tags `[shared/aurionCagDesignProtocol.ts:80-176](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCagDesignProtocol.ts#L80-L176)`.

Heightmaps and seams are governed by `generateDeterministicTerrainChunk()` and verified via `verifyTerrainSeam()` to ensure zero height discrepancy across 5 × 5 neighborhood boundaries `[shared/deterministicTerrainPipelineProtocol.ts:1-120](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/deterministicTerrainPipelineProtocol.ts#L1-L120)`. Wolfram Computer-Aided Governance (CAG) rules independently audit terrain continuity, slope bounds, and min/max elevation invariants without mutating gameplay or asset bytes `[shared/aurionCagDesignProtocol.ts:74-156](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCagDesignProtocol.ts#L74-L156)`.

```mermaid
graph TD
    subgraph subcode ["Code Entity Space: Terrain & CAG Pipeline"]
        A["generateBaseWorldChunk(input)"] --> B["generateDeterministicTerrainChunk(input)"]
        B --> C["verifyTerrainSeam(current, adjacent, direction)"]
        B --> D["buildWorldChunkTerrainCagProbe(chunk)"]
        D --> E["verifyAurionCagDesignProbe(probe, client)"]
        E --> F["assertCagRulesetPromotionAllowed(supported)"]
    end
```
*Figure 1: Deterministic terrain generation and CAG audit data flow.*

Sources: `[shared/worldChunkProtocol.ts:1-60]`, `[shared/deterministicTerrainPipelineProtocol.ts:1-120]`, `[shared/aurionCagDesignProtocol.ts:74-156]`, `[server/deterministicTerrainPipeline.test.ts:40-145](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/deterministicTerrainPipeline.test.ts#L40-L145)`.

---

## 2. Chunk Streaming, Deltas, and Actions

Clients stream chunks through bounded radius profiles configured by device tier (`phone`, `tablet`, `desktop`) `[shared/worldChunkStreamingProtocol.ts:41-74](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/worldChunkStreamingProtocol.ts#L41-L74)`. The `planWorldChunkCache()` function computes center-first visible windows and evicts background chunks using a monotone LRU access sequence and coordinate tie-break rules `[shared/worldChunkStreamingProtocol.ts:99-132](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/worldChunkStreamingProtocol.ts#L99-L132)`.

Player-driven mutations (harvesting resources, placing structures, or building roads) are validated by `resolveWorldChunkAction()` to enforce reachability thresholds (`WORLD_CHUNK_ACTION_REACH_MM = 3,500`), base revisions, and idempotency keys `[server/worldChunkActionProtocol.ts:11-130](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldChunkActionProtocol.ts#L11-L130)`. Confirmed mutations are persisted strictly as additive deltas in `aurionWorldChunkDeltas` rather than rewriting base tile geometry `[WASD_AURION_GLOBAL_WORLD_LEDGER.md:25-35](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/WASD_AURION_GLOBAL_WORLD_LEDGER.md#L25-L35)`.

Sources: `[shared/worldChunkStreamingProtocol.ts:41-133]`, `[server/worldChunkActionProtocol.ts:11-170]`, `[WASD_AURION_GLOBAL_WORLD_LEDGER.md:25-35](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/WASD_AURION_GLOBAL_WORLD_LEDGER.md#L25-L35)`.

---

## 3. World Slices and Cold-Read Projections

World slices aggregate sector plans, resource densities, and structural evolutions for cold restarts and synchronization. The cold-read pipeline (`scripts/world-slice/cold-read.ts`) reads stored epoch receipts and builds verifiable manifests. 

Projections are verified against the global causal root using `readConfirmedChunkAssetProjection()` to ensure that client caches align with server-side epoch timelines `[server/explorationMemoryPersistence.ts:50-66](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/explorationMemoryPersistence.ts#L50-L66)`.

```mermaid
graph TD
    subgraph subcode ["Code Entity Space: World Slice & Projection"]
        A["worldCausalRootService.read(worldId, epoch)"] --> B["readConfirmedChunkAssetProjection(worldId, epoch, coordinate)"]
        B --> C["verifyExplorationActorObservation(...)"]
        C --> D["recordExplorationDiscovery(userId, input)"]
        D --> E["aurionExplorationMemoryProjections"]
    end
```
*Figure 2: World slice causal verification and exploration memory recording.*

Sources: `[server/explorationMemoryPersistence.ts:50-66]`, `[server/causality/worldChunkProjectionService.ts:1-50]`, `[server/worldSlice.ts:1-40](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldSlice.ts#L1-L40)`.

---

## 4. Exploration Memory and Actor Observation

Exploration memory tracks discovered chunks per user, epoch, and world ID. The `recordExplorationDiscovery()` function validates active socket connections via `requireExplorationActorConnection()` and verifies actor observations against causal tick receipts before writing to `aurionExplorationMemoryProjections` `[server/explorationMemoryPersistence.ts:50-118](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/explorationMemoryPersistence.ts#L50-L118)`.

Records include stable SHA-256 hashes computed by `hashExplorationMemoryRecord()`, ensuring that initial discovery provenance is immutable across updates `[server/explorationMemoryPersistence.test.ts:68-95](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/explorationMemoryPersistence.test.ts#L68-L95)`.

Sources: `[server/explorationMemoryPersistence.ts:1-125]`, `[server/explorationMemoryPersistence.test.ts:68-95]`, `[server/explorationActorObservation.ts:1-60](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/explorationActorObservation.ts#L1-L60)`.

---

## 5. Nature Collision and BVH Performance

Collision with environmental props, trees, and structures is resolved via `WorldNatureCollision` in `server/worldNatureCollision.ts` and specified by `shared/worldCollisionManifest.json` `[e2e/world.nature-collision.spec.ts:1-64](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/world.nature-collision.spec.ts#L1-L64)`. 

To support real-time checks across dense asset packs, bounding volume hierarchies (BVH) accelerate raycasting and geometry queries. According to benchmark metrics (`aim296-bvh-performance-receipt.json`), accelerated BVH raycast median latency drops from 2,773 ms (native) down to 8.9 ms, achieving a ~311x speedup ratio with zero parity failures across 32 test cases `[aim296-bvh-performance-receipt.json:1-46](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/aim296-bvh-performance-receipt.json#L1-L46)`.

Sources: `[server/worldNatureCollision.ts:1-100]`, `[shared/worldCollisionManifest.json:1-50]`, `[e2e/world.nature-collision.spec.ts:1-64]`, `[aim296-bvh-performance-receipt.json:1-46](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/aim296-bvh-performance-receipt.json#L1-L46)`.

---
