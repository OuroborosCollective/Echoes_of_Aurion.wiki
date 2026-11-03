# Replay Oracles and Chaos Testing

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aurion-causal-chaos.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-causal-chaos.yml)
- [docs/aurion-causal-chaos.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/aurion-causal-chaos.md)
- [docs/aurion-headless-causal-oracle-v2.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/aurion-headless-causal-oracle-v2.md)
- [scripts/causal-chaos/attestation.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/causal-chaos/attestation.mjs)
- [scripts/causal-chaos/harness.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/causal-chaos/harness.ts)
- [scripts/oracle-aurion-zone.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/oracle-aurion-zone.ts)
- [scripts/replay-aurion-zone.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/replay-aurion-zone.ts)
- [scripts/run-aurion-causal-chaos.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/run-aurion-causal-chaos.mjs)
- [server/causality/causalFaultInjection.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/causalFaultInjection.test.ts)
- [server/causality/causalReceiptV2.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/causalReceiptV2.test.ts)
- [server/causality/headlessCausalOracle.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/headlessCausalOracle.test.ts)
- [server/causality/headlessCausalOracle.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/headlessCausalOracle.ts)
- [server/causality/headlessCausalOracleMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/headlessCausalOracleMariaDb.test.ts)
- [server/causality/worldGenerationParityHarness.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/worldGenerationParityHarness.test.ts)
- [server/causality/worldGenerationParityMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/worldGenerationParityMariaDb.test.ts)
- [server/causality/zoneCanonicalState.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/zoneCanonicalState.ts)
- [server/wasdCombatDeltaProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/wasdCombatDeltaProtocol.ts)
- [server/wasdCombatProfileProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/wasdCombatProfileProtocol.ts)
- [server/zoneCombatContinuity.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneCombatContinuity.test.ts)
- [server/zoneCombatContinuityMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneCombatContinuityMariaDb.test.ts)

</details>



### Purpose and Scope
This document details the architecture and implementation of the causal replay infrastructure, the headless causal oracle (`AurionHeadlessCausalOracle`), offline zone replay utilities, fault injection harnesses, and CI chaos attestation pipelines within `Echoes of Aurion`. These systems provide mathematically provable determinism, fault detection, and fail-closed state verification across authoritative zone boundaries without requiring active server network listeners or mutations.

Sources: `server/causality/headlessCausalOracle.ts:1-266`, `scripts/replay-aurion-zone.ts:1-124`, `server/causality/causalFaultInjection.test.ts:1-79`

---

## 1. Headless Causal Oracle Architecture and Implementation

The headless causal oracle provides read-only verification of recorded zone state transitions and tick receipts. Defined by `AurionHeadlessCausalOracle` in `server/causality/headlessCausalOracle.ts:94-103`, the oracle queries durable persistence layers for sparse checkpoints and sequential tick entries, replaying transitions stage-by-stage to verify cryptographic hashes without modifying database state (`mutationAuthority: "none"`).

### Core Data Flows and Methods
- `replayRange(input: OracleRange)`: Loads checkpoints and tick ranges, performs warmup, executes deterministic replay steps, and returns a signed `AurionHeadlessCausalOracleResult` (`server/causality/headlessCausalOracle.ts:97-99`).
- `readConfirmedState(input: OracleRange)`: Extends `replayRange` by returning both the verification evidence and the detached, immutable `CanonicalZoneState` at the terminal requested tick (`server/causality/headlessCausalOracle.ts:101-103`).

```mermaid
graph TD
    A["ClientRequest"] --> B["AurionHeadlessCausalOracle.replayRange"]
    B --> C["CausalPersistenceAdapter.getCheckpointAtOrBefore"]
    C --> D["CausalPersistenceAdapter.getTicksInRange"]
    D --> E["replayZoneTick Execution Loop"]
    E --> F{"Verification Match?"}
    F -- "Yes" --> G["Seal MATCH Evidence"]
    F -- "No" --> H["Seal FIRST_DIVERGENCE / UNPROVABLE"]
    G --> I["AurionHeadlessCausalOracleResult"]
    H --> I
```
Sources: `server/causality/headlessCausalOracle.ts:94-103`, `shared/aurionHeadlessCausalOracleContract.ts:1-12`

---

## 2. Replay Scripts and Zone Tick Verification

The command-line interface for offline and CI replay inspection is implemented in `scripts/replay-aurion-zone.ts:8-118`. It supports single-tick debugging, range-based headless oracle replay, and file-based receipt payload analysis.

### Execution Modes
1. **Single-Tick Debug Mode (`--zone <id> --tick <num> --debug`)**: Fetches a specific recorded tick entry, extracts pre-states and intents, executes `replayZoneTick`, and prints detailed diffs if a divergence occurs (`scripts/replay-aurion-zone.ts:44-77`).
2. **Oracle Range Replay (`--zone <id> --from-tick <from> --to-tick <to>`)**: Invokes `globalHeadlessCausalOracle.replayRange` against persisted sparse checkpoints (`scripts/replay-aurion-zone.ts:79-92`).
3. **File Replay (`<tick-record.json>`)**: Reads a standalone JSON record containing pre-states, intents, and expected receipts to test parser and determinism boundaries offline (`scripts/replay-aurion-zone.ts:94-117`).

```mermaid
graph TD
    A["CLI Arguments"] --> B{"Mode Selected"}
    B -- "--tick" --> C["globalTickRecorder / CausalPersistence"]
    C --> D["replayZoneTick"]
    B -- "--from-tick & --to-tick" --> E["AurionHeadlessCausalOracle.replayRange"]
    B -- "JSON File Path" --> F["readFileSync & JSON.parse"]
    F --> D
    D --> G{"Verdict"}
    G -- "MATCH" --> H["Exit 0"]
    G -- "FIRST_DIVERGENCE" --> I["Exit 1 (Stderr Diff)"]
    G -- "UNPROVABLE" --> J["Exit 2 (Reason Code)"]
```
Sources: `scripts/replay-aurion-zone.ts:8-118`, `server/causality/replayZoneTick.ts:1-150`

---

## 3. Fault Injection, Chaos Testing Harness, and CI Attestation

To verify that the replay oracle and divergence detectors catch corruption rather than failing silently, the codebase maintains an isolated causal chaos suite under `.github/workflows/aurion-causal-chaos.yml` and `scripts/causal-chaos/harness.ts`.

### Fault Boundaries Tested
The suite injects and detects thirteen distinct fault categories (such as `MOB_COMBAT_DIVERGENCE`, `SOURCE_REVISION_MISMATCH`, and `ATTESTATION_TAMPER`) without mutating underlying reference fixtures. As verified in `server/causality/causalFaultInjection.test.ts:12-25`, each fault type correctly surfaces as `FIRST_DIVERGENCE` or `UNPROVABLE` with explicit failure stages.

```mermaid
graph TD
    A["GitHub Workflow: aurion-causal-chaos.yml"] --> B["runFault(faultName)"]
    B --> C["Inject Mutation into Fixture State"]
    C --> D["AurionHeadlessCausalOracle / replayZoneTick"]
    D --> E["Classify Corrupted Verification Result"]
    E --> F{"Detected == true?"}
    F -- "Yes" --> G["Assert Boundary and Stage Match"]
    F -- "No" --> H["Fail Workflow (Exit Non-Zero)"]
```
Sources: `.github/workflows/aurion-causal-chaos.yml:1-92`, `scripts/causal-chaos/harness.ts:1-100`, `server/causality/causalFaultInjection.test.ts:1-79`

---

## 4. Parity Verification and MariaDB E2E Harnesses

In addition to pure unit-level fixtures, the replay engine and headless oracle are validated against real MariaDB instances when integration environment variables are set (`AURION_WORLD_GENERATION_PARITY_E2E=1` and `AURION_ORACLE_E2E=1`).

- **World Generation Parity MariaDB Test**: Proves the complete round-trip from structure generation and observation to materialization and causal replay over real database connections (`server/causality/worldGenerationParityMariaDb.test.ts:114-173`).
- **Headless Oracle MariaDB Test**: Asserts that replaying sparse checkpoints against durable storage yields identical oracle result hashes without incurring extraneous database writes (`server/causality/headlessCausalOracleMariaDb.test.ts:39-109`).

Sources: `server/causality/worldGenerationParityMariaDb.test.ts:1-173`, `server/causality/headlessCausalOracleMariaDb.test.ts:39-109`

---
