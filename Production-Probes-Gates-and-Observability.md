# Production Probes,heds and Observability

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aurion-production-probe-approval-proof.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-production-probe-approval-proof.yml)
- [.github/workflows/aurion-wasd-migration-ledger.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-wasd-migration-ledger.yml)
- [client/src/components/ProductionProbeApproval.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/ProductionProbeApproval.test.tsx)
- [client/src/components/ProductionProbeApproval.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/ProductionProbeApproval.tsx)
- [scripts/aurion-probe-bootstrap.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/aurion-probe-bootstrap.mjs)
- [scripts/aurion-probe-bootstrap.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/aurion-probe-bootstrap.test.mjs)
- [scripts/aurion-production-probe-client.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/aurion-production-probe-client.mjs)
- [scripts/aurion-production-probe-client.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/aurion-production-probe-client.test.mjs)
- [scripts/build-aurion-wasd-migration-ledger.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/build-aurion-wasd-migration-ledger.mjs)
- [scripts/build-aurion-wasd-migration-ledger.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/build-aurion-wasd-migration-ledger.test.mjs)
- [scripts/verify-aurion-production-gameplay.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/verify-aurion-production-gameplay.ts)
- [server/aurionFinalProductionGate.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionFinalProductionGate.test.ts)
- [server/aurionProductionGameplaySession.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionGameplaySession.ts)
- [server/aurionProductionProbeApprovalContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionProbeApprovalContract.ts)
- [server/aurionProductionProbeDenialLog.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionProbeDenialLog.test.ts)
- [server/aurionProductionProbeHttp.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionProbeHttp.ts)
- [server/aurionProductionProbeHttpMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionProbeHttpMariaDb.test.ts)
- [server/aurionProductionProbeMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionProbeMariaDb.test.ts)
- [server/aurionProductionProbeStore.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionProbeStore.ts)
- [server/aurionReleaseAttestation.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionReleaseAttestation.test.ts)
- [server/causality/persistedZoneRecovery.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/causality/persistedZoneRecovery.ts)

</details>



This page details the production control plane, security gates, release attestation pipelines, and historical migration ledgers for *Echoes of Aurion*. It covers the end-to-end architecture of one-time administrative approvals, GitHub OIDC-backed probe execution (`scripts/aurion-production-probe-client.mjs`), MariaDB-backed constraint verification (`server/aurionProductionProbeStore.ts`), detached release attestation, the final production gates, and the read-only historical provenance boundary with the `Wasd` codebase (`.github/workflows/aurion-wasd-migration-ledger.yml`).

---

## 1. Production Probe Architecture, HTTP Endpoints, and Store Flow

The production probe subsystem enables zero-downtime, cryptographically bound readback and ephemeral probe sessions during deployment workflows. Approvals are decoupled into pre-authorized, single-use tokens stored in MariaDB (`aurionProductionProbeApprovals`), avoiding long-lived credentials while enforcing strict run identity matching (GitHub revision, run ID, and attempt).

The control plane is governed by `AurionProductionProbeStore` [server/aurionProductionProbeStore.ts:32-38](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionProbeStore.ts#L32-L38) and exposed via Express HTTP routes [server/aurionProductionProbeHttp.ts:58-109](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionProbeHttp.ts#L58-L109).

### Probe Flow and State Management

```mermaid
graph TD
    sub5["Client Space"]
    sub6["Server Space"]
    sub7["Database Space"]

    sub5 -->|ClientAction| A["ProductionProbeApproval.tsx"]
    sub6 -->|ExpressRoute| B["registerProductionProbeRoutes server/aurionProductionProbeHttp.ts:58"]
    sub7 -->|StoreLogic| C["AurionProductionProbeStore server/aurionProductionProbeStore.ts:32"]

    A -->|"POST /api/production-probe/approve"| B
    B -->|"approve()"| C
    C -->|"INSERT aurionProductionProbeApprovals"| D[("MariaDB aurion_probe_test")]
    
    sub5 -->|GitHubAction| E["executeProductionProbe scripts/aurion-production-probe-client.mjs:22"]
    E -->|"OIDC Exchange"| F["verifyGithubProbeOidc server/aurionProductionProbeOidc.ts:5"]
    E -->|"POST /api/production-probe/execute"| B
    B -->|"consume()"| C
    C -->|"UPDATE consumedAtMs FOR UPDATE"| D

    style A fill:#fff,stroke:#333,stroke-width:2px
    style B fill:#fff,stroke:#333,stroke-width:2px
    style C fill:#fff,stroke:#333,stroke-width:2px
    style D fill:#fff,stroke:#333,stroke-width:2px
    style E fill:#fff,stroke:#333,stroke-width:2px
    style F fill:#fff,stroke:#333,stroke-width:2px
```
*Figure 1: Natural Language to Code Entity Space mapping the production probe UI, HTTP handlers, store transactions, and OIDC runner client.*

Sources: `scripts/aurion-production-probe-client.mjs:22-52`, `server/aurionProductionProbeHttp.ts:58-109`, `server/aurionProductionProbeStore.ts:32-83`, `client/src/components/ProductionProbeApproval.tsx:41-80`

---

## 2. Release Attestation and Digest Binding

Production releases require cryptographic attestation of compiled artifacts and strict injection of immutable digests (`AURION_BUILD_INPUT_DIGEST`, `AURION_ARTIFACT_DIGEST`, `AURION_RUNTIME_IMAGE_DIGEST`, `AURION_RELEASE_ARCHIVE_DIGEST`) into the deployment environment (`docker-compose.traefik.yml` and `deploy/promote-aurion-zone-runtime.sh`).

```mermaid
graph TD
    A["Build Script scripts/build-aurion-traefik-runtime-artifact.mjs"] -->|Generates| B["BuildInputManifest build-input-manifest.json"]
    B -->|Seals| C["Release Archive aurion-traefik-runtime-release.tgz"]
    C -->|Attests via GitHub Actions| D["Attestation Action actions/attest@1e69f4"]
    D -->|Validates Signer Workflow| E["Workflow deploy-aurion-zone-runtime.yml"]
    E -->|Injects Digests| F["Docker Compose docker-compose.traefik.yml"]

    style A fill:#fff,stroke:#333,stroke-width:2px
    style B fill:#fff,stroke:#333,stroke-width:2px
    style C fill:#fff,stroke:#333,stroke-width:2px
    style D fill:#fff,stroke:#333,stroke-width:2px
    style E fill:#fff,stroke:#333,stroke-width:2px
    style F fill:#fff,stroke:#333,stroke-width:2px
```
*Figure 2: Release Attestation Pipeline & Digest Binding.*

Sources: `server/aurionReleaseAttestation.test.ts:1-79`, `.github/workflows/deploy-aurion-zone-runtime.yml:1-60`

---

## 3. Final Production Gate and Ruleset Validation

Before promotion to production, the deployment pipeline executes the final production gate tests (`server/aurionFinalProductionGate.test.ts`). This phase enforces ruleset conformity via `requireZoneRulesetEvidence`, validating MariaDB schema state, version alignments (`aurion.zone.rules.v3`), and binary authority signatures (`AURION_BINARY_AUTHORITY`).

| Validation Check | Target Component | Failure Code / Response |
| :--- | :--- | :--- |
| Ruleset Version Match | `shared/aurionZoneRulesetContract.mjs` | `GAMEPLAY_RULESET_MISMATCH` |
| Schema State Verification | `drizzle/` migration journal | `SCHEMA_STATE_MISMATCH` |
| Build Input Digest Match | `scripts/aurion-build-input-manifest.mjs` | `DIGEST_VERIFICATION_FAILED` |
| OIDC Runner Trust | GitHub Actions OIDC Issuer | `PROBE_OIDC_REQUEST_UNTRUSTED` |

Sources: `server/aurionFinalProductionGate.test.ts:1-118`, `shared/aurionZoneRulesetContract.mjs:1-50`

---

## 4. Migration Ledger and WASD Provenance

Historical provenance from the foundational `Wasd` repository (`OuroborosCollective/Wasd`) is tracked via a read-only migration ledger workflow (`.github/workflows/aurion-wasd-migration-ledger.yml`). The ledger builder (`scripts/build-aurion-wasd-migration-ledger.mjs`) verifies historical file hashes, ensures zero production writes are scheduled during inventory sync, and asserts that prohibited actions (`schema_apply`, `data_backfill`) remain strictly fail-closed.

Sources: `.github/workflows/aurion-wasd-migration-ledger.yml:1-138`, `scripts/build-aurion-wasd-migration-ledger.test.mjs:1-134`

---
