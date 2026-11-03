# Balancing, Neural Capability Gates and Analysis Tools

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aim265-balancing-replay.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim265-balancing-replay.yml)
- [aim-599-deterministische-terrain-pipeline.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/aim-599-deterministische-terrain-pipeline.md)
- [aim296-bvh-performance-receipt.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/aim296-bvh-performance-receipt.json)
- [client/src/components/AchievementsGallery.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/AchievementsGallery.test.tsx)
- [client/src/components/AchievementsGallery.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/AchievementsGallery.tsx)
- [docs/aurion-deterministic-terrain-pipeline-aim599.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/aurion-deterministic-terrain-pipeline-aim599.md)
- [drizzle/0022_aurion_world_chunk_deltas.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0022_aurion_world_chunk_deltas.sql)
- [fixtures/neural-capability/quest-intent-cag.v1.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/fixtures/neural-capability/quest-intent-cag.v1.json)
- [scripts/balancing/aurion-cag-design-canary.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/balancing/aurion-cag-design-canary.ts)
- [scripts/balancing/neural-capability-cag-canary.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/balancing/neural-capability-cag-canary.ts)
- [server/_core/corsOrigin.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/corsOrigin.ts)
- [server/aurionCagDesignOracle.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCagDesignOracle.test.ts)
- [server/aurionCagDesignOracle.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCagDesignOracle.ts)
- [server/aurionCagProbeReceiptParity.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCagProbeReceiptParity.test.ts)
- [server/deterministicTerrainPipeline.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/deterministicTerrainPipeline.test.ts)
- [server/globalWorldProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/globalWorldProtocol.test.ts)
- [server/globalWorldProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/globalWorldProtocol.ts)
- [server/neuralCapabilityCagVerifier.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/neuralCapabilityCagVerifier.test.ts)
- [server/neuralCapabilityCagVerifier.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/neuralCapabilityCagVerifier.ts)
- [server/neuralCapabilityDifferentialHarness.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/neuralCapabilityDifferentialHarness.ts)
- [server/neuralCapabilityPromotionGate.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/neuralCapabilityPromotionGate.test.ts)
- [server/neuralCapabilityPromotionGate.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/neuralCapabilityPromotionGate.ts)
- [server/worldChunkProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldChunkProtocol.test.ts)
- [shared/aurionCagDesignProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCagDesignProtocol.ts)
- [shared/deterministicTerrainPipelineProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/deterministicTerrainPipelineProtocol.ts)
- [shared/neuralCapabilityCagProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/neuralCapabilityCagProtocol.ts)
- [shared/worldChunkProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/worldChunkProtocol.ts)
- [tools/wolfram-analysis/README.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/tools/wolfram-analysis/README.md)
- [tools/wolfram-analysis/revisionScopedAnalysis.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/tools/wolfram-analysis/revisionScopedAnalysis.test.ts)
- [tools/wolfram-analysis/revisionScopedAnalysis.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/tools/wolfram-analysis/revisionScopedAnalysis.ts)

</details>



This page details the balancing replay workflows, the Wolfram Computational Analysis Gateway (CAG) design protocol and oracle, the neural capability verifier and promotion gate, and offline analysis tooling under `tools/wolfram-analysis`. 

The core architectural invariant governing this subsystem is the **Aurion Single Authority Principle**: all gameplay truth, persistent world modifications, combat resolution, and state transitions reside exclusively within authoritative Aurion modules. External systems, such as the Wolfram CAG or neural capability verifiers, act strictly as independent cryptographic, mathematical, or differential verification and advisory channels. They never mutate game state, persistence ledgers, or binary assets.

---

## 1. Balancing Replay Workflows and CI Harnesses

Balancing parameters and spatial calculations are governed by reproducible replay pipelines executed during continuous integration. The AIM-265 exact balancing and spatial replay workflow [`.github/workflows/aim265-balancing-replay.yml:1-134](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`.github/workflows/aim265-balancing-replay.yml#L1-L134)` coordinates candidate validation against independent integer and rational mathematical oracles.

The workflow executes real TypeScript calculations, compares candidates against candidate files such as `docs/balancing/aim265-candidate.json`, runs Python-based integer/rational validation scripts, and executes Vitest test suites spanning balancing models, region progressions, spatial calculations, and CAG design protocols [`.github/workflows/aim265-balancing-replay.yml:96-100](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`.github/workflows/aim265-balancing-replay.yml#L96-L100).

```mermaid
graph TD
    A["Aim265Workflow[.github/workflows/aim265-balancing-replay.yml]"] --> B["TypeScriptReplay[scripts/balancing/replay-aim265.mjs]"]
    A --> C["PythonOracle[scripts/balancing/verify-aim265.py]"]
    B --> D["CandidateValidation[docs/balancing/aim265-candidate.json]"]
    C --> D
    D --> E["VitestSuites[server/aim249BalancingModel.test.ts]"]
    
    subgraph "Verification Pipeline"
        B
        C
        D
    end

```

Sources: [.github/workflows/aim265-balancing-replay.yml:1-133](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim265-balancing-replay.yml#L1-L133)

Sources: [.github/workflows/aim265-balancing-replay.yml:1-133](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim265-balancing-replay.yml#L1-L133)

---

## 2. CAG Design Protocol and Oracle

The CAG design protocol [`shared/aurionCagDesignProtocol.ts:1-176](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`shared/aurionCagDesignProtocol.ts#L1-L176)` and its server-side oracle [`server/aurionCagDesignOracle.ts`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/aurionCagDesignOracle.ts`) provide pure deterministic design and calculation helpers. They allow independent recomputation of bounded formulas, progression thresholds, and geometry invariants without relying on floating-point drift or compromising server authority.

### Progression and Terrain Probes

Progression thresholds are calculated via exact big-integer nth-root flooring to eliminate float drift across runtime environments [`shared/aurionCagDesignProtocol.ts:48-53](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`shared/aurionCagDesignProtocol.ts#L48-L53)`:

```ts
export function cagOracleXpForNextLevelExact(levelExact: string): string {
  const parsed = parseCanonicalUnsigned(levelExact, "levelExact");
  const level = parsed < ONE ? ONE : parsed;
  return nthRootFloor(exactPower(FIFTY, FIVE) * exactPower(level, SEVEN), FIVE).toString(10);
}
```

Terrain invariants and texturization summaries are compiled from canonical `BaseWorldChunk` objects [`shared/worldChunkProtocol.ts:53-64](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`shared/worldChunkProtocol.ts#L53-L64)` without introducing a secondary terrain generator [`shared/aurionCagDesignProtocol.ts:82-131](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`shared/aurionCagDesignProtocol.ts#L82-L131)`, ensuring that Wolfram CAG probes inspect established chunk geometries rather than generating alternative reality states.

### Verification Flow

```mermaid
graph TD
    A["BaseWorldChunk[shared/worldChunkProtocol.ts]"] -->|summarizeWorldChunkTerrain| B["AurionTerrainInvariantSummary[shared/aurionCagDesignProtocol.ts]"]
    B -->|buildWorldChunkTerrainCagProbe| C["AurionCagProbe[shared/aurionCagDesignProtocol.ts]"]
    C -->|verifyAurionCagDesignProbe| D["WolframCagClient[server/wolframCag.ts]"]
    D --> E["WolframCagEvidence[server/wolframCag.ts]"]
    E -->|normalizeWolframComputeResult| F["EvaluationVerdict[SUPPORTED/CONTRADICTED]"]

    subgraph "Natural Language & Code Space Bridge"
        A
        C
        D
        F
    end

```

Sources: [shared/aurionCagDesignProtocol.ts:1-176](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCagDesignProtocol.ts#L1-L176), [server/aurionCagDesignOracle.ts:1-142](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionCagDesignOracle.ts#L1-L142)

Sources: [`shared/aurionCagDesignProtocol.ts:1-176`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`shared/aurionCagDesignProtocol.ts:1-176`), [`server/aurionCagDesignOracle.ts:1-185](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/aurionCagDesignOracle.ts#L1-L185)

---

## 3. Neural Capability Verifier and Promotion Gate

Neural capability models and quest intent policies are validated via offline verification harnesses and strict promotion gates. These modules verify behavioral parity and semantic alignment before code or ruleset changes are promoted to production authority.

### Architecture and Isolation

To prevent non-deterministic neural inference models from executing within the authoritative game tick loop, CI workflows explicitly enforce that neural verifiers and promotion gates never enter the runtime import path [`.github/workflows/aim265-balancing-replay.yml:101-108](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`.github/workflows/aim265-balancing-replay.yml#L101-L108)`:

```bash
unexpected="$(grep -R -n --include='*.ts' -E 'neuralCapabilityCagVerifier|neuralCapabilityPromotionGate|neuralCapabilityDifferentialHarness' client server shared | grep -v 'neuralCapabilityCagVerifier.ts' ...)"
```

### Verification and Promotion Components

* **`server/neuralCapabilityCagVerifier.ts`**: Verifies neural capability semantic fixtures against canonical rulesets.
* **`server/neuralCapabilityPromotionGate.ts`**: Evaluates verification evidence and computes gating decisions (`ELIGIBLE`, `BLOCKED`, `REJECTED`).
* **`server/neuralCapabilityDifferentialHarness.ts`**: Runs differential checks between baseline expectations and candidate neural inferences.
* **`fixtures/neural-capability/quest-intent-cag.v1.json`**: Provides test vectors for intent classification.

```mermaid
graph TD
    A["NeuralCapabilityFixture[fixtures/neural-capability/quest-intent-cag.v1.json]"] -->|verify| B["neuralCapabilityCagVerifier.ts"]
    B -->|differentialCheck| C["neuralCapabilityDifferentialHarness.ts"]
    C -->|evaluateGate| D["neuralCapabilityPromotionGate.ts"]
    D -->|promotionDecision| E["PromotionStatus[ELIGIBLE/BLOCKED]"]

    subgraph "Neural Capability Pipeline"
        B
        C
        D
    end

```

Sources: [server/neuralCapabilityCagVerifier.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/neuralCapabilityCagVerifier.ts), [server/neuralCapabilityPromotionGate.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/neuralCapabilityPromotionGate.ts), [server/neuralCapabilityDifferentialHarness.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/neuralCapabilityDifferentialHarness.ts), [.github/workflows/aim265-balancing-replay.yml:101-108](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim265-balancing-replay.yml#L101-L108)

Sources: [`server/neuralCapabilityCagVerifier.ts`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/neuralCapabilityCagVerifier.ts`), [`server/neuralCapabilityPromotionGate.ts`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/neuralCapabilityPromotionGate.ts`), [`server/neuralCapabilityDifferentialHarness.ts`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/neuralCapabilityDifferentialHarness.ts`), [`.github/workflows/aim265-balancing-replay.yml:101-108](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`.github/workflows/aim265-balancing-replay.yml#L101-L108)

---

## 4. Analysis Tools: Wolfram Analysis and Revision-Scoped Memoization

The `tools/wolfram-analysis` directory contains offline authoring and reference helper modules that do not execute on the live Aurion tick or persistence paths [`tools/wolfram-analysis/revisionScopedAnalysis.ts:1-4](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`tools/wolfram-analysis/revisionScopedAnalysis.ts#L1-L4)`.

### Revision-Scoped Memoization and Scope Guards

To ensure reproducible offline analytical calculations, all inputs must be strictly pinned to an `AnalysisScope` containing cryptographic revision digests and domain identifiers. Unpinned or malformed scopes trigger `AURION_ANALYSIS_UNPINNED_INPUT` [`tools/wolfram-analysis/revisionScopedAnalysis.ts:15-24](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`tools/wolfram-analysis/revisionScopedAnalysis.ts#L15-L24)]:

```ts
export interface AnalysisScope {
  readonly worldSeed: string;
  readonly worldRevision: string;
  readonly rulesRevision: string;
  readonly domain: string;
}
```

### Key Functions and Protocols

* **`cyclicBatches<T>(items, lengths)`**: Performs lossless cyclic partitioning retaining trailing batch elements [`tools/wolfram-analysis/revisionScopedAnalysis.ts:27-39](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`tools/wolfram-analysis/revisionScopedAnalysis.ts#L27-L39)].
* **`padToMinLength<T>(items, minLength, padding)`**: Grows arrays to minimum lengths without truncation, supporting left padding for negative targets [`tools/wolfram-analysis/revisionScopedAnalysis.ts:45-52](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`tools/wolfram-analysis/revisionScopedAnalysis.ts#L45-L52)].
* **`createRevisionScopedMemo(maxEntries)`**: Implements a bounded FIFO cache for pure offline computations, keyed by all mutable dependencies including scope hashes and input digests [`tools/wolfram-analysis/revisionScopedAnalysis.ts:58-82](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`tools/wolfram-analysis/revisionScopedAnalysis.ts#L58-L82)].

```mermaid
graph TD
    A["AnalysisScope[tools/wolfram-analysis/revisionScopedAnalysis.ts]"] -->|checkScope| B["createRevisionScopedMemo.evaluate()"]
    C["InputDigest[SHA-256]"] --> B
    B -->|cacheLookup| D{Cache Hit?}
    D -->|Yes| E["Return Cached Result"]
    D -->|No| F["Execute Pure Compute Function"]
    F --> G["Store in Bounded FIFO Map"]
    G --> E

    subgraph "Offline Analysis Engine"
        A
        B
        D
        F
        G
    end

```

Sources: [tools/wolfram-analysis/revisionScopedAnalysis.ts:1-82](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/tools/wolfram-analysis/revisionScopedAnalysis.ts#L1-L82)

Sources: [`tools/wolfram-analysis/revisionScopedAnalysis.ts:1-82](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`tools/wolfram-analysis/revisionScopedAnalysis.ts#L1-L82)

---
