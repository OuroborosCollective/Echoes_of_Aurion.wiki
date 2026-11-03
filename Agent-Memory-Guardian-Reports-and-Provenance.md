# Agent Memory, Guardian Reports and Provenance

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/agent-memory-supabase-sync.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/agent-memory-supabase-sync.yml)
- [AGENTS.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md)
- [container_runtime_deployment/android-apk-build.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/container_runtime_deployment/android-apk-build.md)
- [deterministic-socioeconomic-impact-wave-graph.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deterministic-socioeconomic-impact-wave-graph.md)
- [docs/agent-knowledgebase/skill-archive/aurion-evidence-flywheel/SKILL.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/agent-knowledgebase/skill-archive/aurion-evidence-flywheel/SKILL.md)
- [docs/agent-memory-supabase-sync.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/agent-memory-supabase-sync.md)
- [docs/architecture/AURION_EVIDENCE_FLYWHEEL.v1.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/architecture/AURION_EVIDENCE_FLYWHEEL.v1.md)
- [docs/migrations/AIM239_AX1_RECONCILIATION_MATRIX_2026-09-05.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/AIM239_AX1_RECONCILIATION_MATRIX_2026-09-05.md)
- [docs/migrations/aim239-ax1-final-delta.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/aim239-ax1-final-delta.json)
- [docs/migrations/aim239-source-baseline.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/aim239-source-baseline.json)
- [scripts/append-post-merge-memory.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/append-post-merge-memory.mjs)
- [scripts/append-post-merge-memory.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/append-post-merge-memory.test.mjs)
- [scripts/evidence_flywheel_skill_contract_test.py](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/evidence_flywheel_skill_contract_test.py)
- [server/aim239SourceRebind.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim239SourceRebind.test.ts)

</details>



## Purpose and Scope

This page documents the auxiliary governance, agent memory synchronization, QA ledgers, guardian run reports, and source provenance architecture of *Echoes of Aurion*. It details how canonical repository memory is maintained via append-only records (`Memory.md`), how agent working memory is safely synchronized to Supabase mirrors without granting runtime authority, how QA ledgers and guardian run reports track build verification, and how source provenance (including WASD rules and AX1 engine lineage) is bound and verified under the single-authority contract.

Sources: [AGENTS.md:1-66](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md#L1-L66), [docs/agent-memory-supabase-sync.md:1-39](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/agent-memory-supabase-sync.md#L1-L39)

---

## `Memory.md` Append-Only Records and Merge Workflow

`Memory.md` serves as the canonical repository memory document for agent sessions, architectural decisions, boundaries learned, and merge outcomes [.github/workflows/agent-memory-supabase-sync.yml:8](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/agent-memory-supabase-sync.yml#L8), [AGENTS.md:58-60](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md#L58-L60). 

### Record Structure and Generation
Records are appended monotonically upon verified merges or integration milestones. Each entry encapsulates:
- Date and Pull Request metadata (PR number, title, merge commit SHA, head SHA) [scripts/append-post-merge-memory.mjs:44-78](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/append-post-merge-memory.mjs#L44-L78).
- Status and task description [scripts/append-post-merge-memory.mjs:60-63](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/append-post-merge-memory.mjs#L60-L63).
- Architectural decisions and boundary clarifications [scripts/append-post-merge-memory.mjs:64](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/append-post-merge-memory.mjs#L64).
- Touched file surfaces and evidence references [scripts/append-post-merge-memory.mjs:65-72](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/append-post-merge-memory.mjs#L65-L72).
- Lessons learned, open points, and next safe steps [scripts/append-post-merge-memory.mjs:73-75](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/append-post-merge-memory.mjs#L73-L75).

The helper script `scripts/append-post-merge-memory.mjs` parses PR bodies and formats markdown entries while redacting sensitive token patterns (`sb_secret_*`, Bearer tokens, JWTs) before writing to `Memory.md` [scripts/append-post-merge-memory.mjs:11-16](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/append-post-merge-memory.mjs#L11-L16).

```mermaid
graph TD
    subgraph "PR & Merge Event"
      A["PR Body & Metadata"] -->|Parsed by| B["scripts/append-post-merge-memory.mjs"]
      B -->|Redacts Tokens| C["buildEntry()"]
    end
    subgraph "Canonical Memory"
      C -->|Appends Monotonically| D["Memory.md"]
    end
    
    style A fill:none,stroke:#000,stroke-width:2px
    style B fill:none,stroke:#000,stroke-width:2px
    style C fill:none,stroke:#000,stroke-width:2px
    style D fill:none,stroke:#000,stroke-width:2px
```
*Figure 1: Memory Record Generation and Sanitization Data Flow.*

Sources: [scripts/append-post-merge-memory.mjs:1-118](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/append-post-merge-memory.mjs#L1-L118), [scripts/append-post-merge-memory.test.mjs:1-88](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/append-post-merge-memory.test.mjs#L1-L88)

---

## Agent Memory Supabase Synchronization

To provide agents with working-memory history across sessions without granting external services gameplay or persistence authority, repository changes to `Memory.md` are synchronized to a Supabase project (`Echoes_of_Aurion`) via GitHub Actions [/.github/workflows/agent-memory-supabase-sync.yml:1-93](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main//.github/workflows/agent-memory-supabase-sync.yml#L1-L93), [docs/agent-memory-supabase-sync.md:1-11](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/agent-memory-supabase-sync.md#L1-L11).

### Synchronization Pipeline
1. **Trigger Condition**: When changes to `Memory.md` are pushed to `main`, or via workflow dispatch, the synchronization workflow executes [/.github/workflows/agent-memory-supabase-sync.yml:3-17](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main//.github/workflows/agent-memory-supabase-sync.yml#L3-L17).
2. **Credential Verification**: Ensures `SUPABASE_SECRET_KEY` (or legacy `SUPABASE_SERVICE_ROLE_KEY`) is present as a repository secret [/.github/workflows/agent-memory-supabase-sync.yml:80-87](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main//.github/workflows/agent-memory-supabase-sync.yml#L80-L87).
3. **Sync Execution**: `scripts/sync-agent-memory-to-supabase.mjs` reads `Memory.md` and synchronizes append-only entries into Supabase tables (`memory_entries`, `agent_sessions`, `agent_events`, `agent_readback_history`) [/.github/workflows/agent-memory-supabase-sync.yml:92-93](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main//.github/workflows/agent-memory-supabase-sync.yml#L92-L93), [docs/agent-memory-supabase-sync.md:8-10](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/agent-memory-supabase-sync.md#L8-L10).
4. **Pull Request Validation**: On pull requests affecting memory scripts or `Memory.md`, syntax verification (`node --check`) and regression test suites (`sync-agent-memory-to-supabase.test.mjs`, `append-post-merge-memory.test.mjs`) are run without requiring production credentials [/.github/workflows/agent-memory-supabase-sync.yml:9-54](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main//.github/workflows/agent-memory-supabase-sync.yml#L9-L54).

```mermaid
graph TD
    subgraph "GitHub CI Runner"
      E["Memory.md Push"] -->|Triggers| F[".github/workflows/agent-memory-supabase-sync.yml"]
      F -->|Validates Secret| G["node --check scripts/sync-agent-memory-to-supabase.mjs"]
      G -->|Executes Sync| H["scripts/sync-agent-memory-to-supabase.mjs"]
    end
    subgraph "Supabase Mirror"
      H -->|Upserts Read-only Mirror| I[("Supabase Echoes_of_Aurion\n(memory_entries)")]
    end
    
    style E fill:none,stroke:#000,stroke-width:2px
    style F fill:none,stroke:#000,stroke-width:2px
    style G fill:none,stroke:#000,stroke-width:2px
    style H fill:none,stroke:#000,stroke-width:2px
    style I fill:none,stroke:#000,stroke-width:2px
```
*Figure 2: Agent Memory Synchronization Architecture.*

Sources: [/.github/workflows/agent-memory-supabase-sync.yml:1-93](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main//.github/workflows/agent-memory-supabase-sync.yml#L1-L93), [docs/agent-memory-supabase-sync.md:1-39](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/agent-memory-supabase-sync.md#L1-L39)

---

## Guardian/Run Reports and QA Ledgers

Guardian run reports, test ledgers, and migration evaluation matrices record the verification status of server builds, database schemas, and deterministic gameplay execution.

### Verification and Ledger Artifacts
- **Migration & Reconciliation Matrices**: Documents such as `docs/migrations/AIM239_AX1_RECONCILIATION_MATRIX_2026-09-05.md` record historical source inventories, delta classifications (`direct`, `adapt`, `reject-raw`, `content-only`, `dev-only`), and risk assessments [docs/migrations/AIM239_AX1_RECONCILIATION_MATRIX_2026-09-05.md:5-48](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/AIM239_AX1_RECONCILIATION_MATRIX_2026-09-05.md#L5-L48).
- **Delta Manifests**: `docs/migrations/aim239-ax1-final-delta.json` and `docs/migrations/aim239-source-baseline.json` bind specific file blob SHAs to accountable Linear lanes (e.g. `AIM-251` through `AIM-267`) to ensure no raw legacy server code bypasses Aurion authority [docs/migrations/aim239-source-baseline.json:1-58](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/aim239-source-baseline.json#L1-L58), [docs/migrations/aim239-ax1-final-delta.json:1-191](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/aim239-ax1-final-delta.json#L1-L191).
- **Contract Tests**: Test files like `server/aim239SourceRebind.test.ts` programmatically assert that base baselines, manifest digests, and boundary classifications remain strictly enforced [server/aim239SourceRebind.test.ts:49-106](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim239SourceRebind.test.ts#L49-L106).

Sources: [server/aim239SourceRebind.test.ts:1-106](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim239SourceRebind.test.ts#L1-L106), [docs/migrations/aim239-source-baseline.json:1-58](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/aim239-source-baseline.json#L1-L58), [docs/migrations/AIM239_AX1_RECONCILIATION_MATRIX_2026-09-05.md:1-66](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/AIM239_AX1_RECONCILIATION_MATRIX_2026-09-05.md#L1-L66)

---

## `docs/agent-knowledgebase` Skills and Evidence Flywheel

To maintain rigorous standards when integrating features or resolving failures, agents and developers adhere to the **Aurion Evidence Flywheel** workflow [docs/architecture/AURION_EVIDENCE_FLYWHEEL.v1.md:1-17](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/architecture/AURION_EVIDENCE_FLYWHEEL.v1.md#L1-L17).

### The Evidence Flywheel Lifecycle
1. **Freeze exact revision** and establish a real baseline [docs/architecture/AURION_EVIDENCE_FLYWHEEL.v1.md:9-10](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/architecture/AURION_EVIDENCE_FLYWHEEL.v1.md#L9-L10).
2. **Execute through canonical Aurion authority** (never bypassing server rules or introducing secondary state machines) [AGENTS.md:17-24](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md#L17-L24).
3. **Classify causal failure-family** and patch the smallest canonical Aurion owner [docs/architecture/AURION_EVIDENCE_FLYWHEEL.v1.md:12-13](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/architecture/AURION_EVIDENCE_FLYWHEEL.v1.md#L12-L13).
4. **Rerun regressions** and independently read back the affected boundary [docs/architecture/AURION_EVIDENCE_FLYWHEEL.v1.md:14-15](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/architecture/AURION_EVIDENCE_FLYWHEEL.v1.md#L14-L15).
5. **Append Memory evidence** directly in the reviewed PR [AGENTS.md:56](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md#L56).

```mermaid
graph TD
    J["Freeze Exact Revision"] --> K["Establish Real Baseline"]
    K --> L["Execute via Aurion Authority"]
    L --> M["Classify Causal Failure"]
    M --> N["Patch Canonical Owner"]
    N --> O["Rerun Regressions & Readback"]
    O --> P["Append Memory Evidence"]
    
    style J fill:none,stroke:#000,stroke-width:2px
    style K fill:none,stroke:#000,stroke-width:2px
    style L fill:none,stroke:#000,stroke-width:2px
    style M fill:none,stroke:#000,stroke-width:2px
    style N fill:none,stroke:#000,stroke-width:2px
    style O fill:none,stroke:#000,stroke-width:2px
    style P fill:none,stroke:#000,stroke-width:2px
```
*Figure 3: The Aurion Evidence Flywheel Workflow.*

Sources: [AGENTS.md:28-35](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md#L28-L35), [docs/architecture/AURION_EVIDENCE_FLYWHEEL.v1.md:1-50](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/architecture/AURION_EVIDENCE_FLYWHEEL.v1.md#L1-L50)

---

## Source Provenance Documents

Echoes of Aurion integrates historical codebases (`WASD` for normative deterministic rules, `-ax1` for 3D engine, renderer, and UI presentation) while maintaining strict ownership boundaries [AGENTS.md:17-22](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md#L17-L22), [docs/migrations/aim239-source-baseline.json:6-10](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/aim239-source-baseline.json#L6-L10).

### Authority Hierarchy and Boundaries
- **Aurion**: Sole canonical owner of gameplay, world, NPC, quest, combat, progression, economy, persistence, database transport, receipts, and operations [AGENTS.md:17](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md#L17).
- **WASD**: Legacy normative rule source; integrated as compiled deterministic algorithmic references rather than a separate runtime server [AGENTS.md:19](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md#L19).
- **AX1**: Legacy graphics, client renderer, and UI source; mounted behind Aurion route and session bridges (e.g. `AurionPlayRoute`, `Ax1PlayNavigationBridge`) [server/aim239SourceRebind.test.ts:33-36, 103-106](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim239SourceRebind.test.ts:33-36, 103-106), [docs/migrations/AIM239_AX1_RECONCILIATION_MATRIX_2026-09-05.md:20-25](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/AIM239_AX1_RECONCILIATION_MATRIX_2026-09-05.md#L20-L25).
- **External Analysis Tools (Wolfram, CAG, LLMs)**: Analytical helpers that supply bounded opaque projections and falsification evidence without ever mutating world, item, or persistence state [AGENTS.md:20](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md#L20), [deterministic-socioeconomic-impact-wave-graph.md:27-28](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deterministic-socioeconomic-impact-wave-graph.md#L27-L28).

```mermaid
graph TD
    subgraph "External Donors & Tools"
      Q["OuroborosCollective/Wasd\n(Normative Rules)"] -->|Migrated & Bound| S["Echoes_of_Aurion Server\n(Single Authority)"]
      R["OuroborosCollective/-ax1\n(Engine & UI Source)"] -->|Adapted via Projections| T["Echoes_of_Aurion Client\n(xaurion / Godot)"]
      U["Wolfram / CAG / LLMs"] -->|Bounded Analysis| S
    end
    
    style Q fill:none,stroke:#000,stroke-width:2px
    style R fill:none,stroke:#000,stroke-width:2px
    style S fill:none,stroke:#000,stroke-width:2px
    style T fill:none,stroke:#000,stroke-width:2px
    style U fill:none,stroke:#000,stroke-width:2px
```
*Figure 4: Provenance Mapping and Single-Authority Boundary.*

Sources: [AGENTS.md:11-25](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md#L11-L25), [server/aim239SourceRebind.test.ts:50-58](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim239SourceRebind.test.ts#L50-L58), [docs/migrations/aim239-source-baseline.json:6-10](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/aim239-source-baseline.json#L6-L10)

---
