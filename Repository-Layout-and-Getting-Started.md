# Repository Layout and Getting Started

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aurion-local-test-pack.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-local-test-pack.yml)
- [AGENTS.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md)
- [client/index.html](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/index.html)
- [client/public/.well-known/assetlinks.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/public/.well-known/assetlinks.json)
- [container_runtime_deployment/android-apk-build.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/container_runtime_deployment/android-apk-build.md)
- [deterministic-socioeconomic-impact-wave-graph.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deterministic-socioeconomic-impact-wave-graph.md)
- [docs/agent-knowledgebase/skill-archive/aurion-evidence-flywheel/SKILL.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/agent-knowledgebase/skill-archive/aurion-evidence-flywheel/SKILL.md)
- [docs/architecture/AURION_EVIDENCE_FLYWHEEL.v1.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/architecture/AURION_EVIDENCE_FLYWHEEL.v1.md)
- [scripts/evidence_flywheel_skill_contract_test.py](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/evidence_flywheel_skill_contract_test.py)
- [scripts/native-auth-browser-origin.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/native-auth-browser-origin.test.mjs)
- [scripts/run-isolated-combat-mariadb-tests.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/run-isolated-combat-mariadb-tests.mjs)
- [server/_core/vite.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/vite.ts)
- [server/androidAssetLinks.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/androidAssetLinks.test.ts)
- [server/androidAssetLinks.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/androidAssetLinks.ts)
- [server/nativeAuthHttp.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/nativeAuthHttp.test.ts)
- [server/nativeAuthHttp.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/nativeAuthHttp.ts)
- [server/nativeAuthPersistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/nativeAuthPersistence.ts)
- [server/nativeAuthPersistenceMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/nativeAuthPersistenceMariaDb.test.ts)
- [server/nativeAuthReleaseGate.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/nativeAuthReleaseGate.ts)
- [server/observability/otelBoundary.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/observability/otelBoundary.test.ts)
- [server/observability/otelBoundary.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/observability/otelBoundary.ts)

</details>



## Purpose and Scope
This page maps the top-level directory structure of the Echoes of Aurion codebase, details local development setup procedures, explains configuration via environment variables, and documents the local test pack and isolated database harnesses used for regression testing and CI verification.

Sources: [.github/workflows/aurion-local-test-pack.yml:1-156](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-local-test-pack.yml#L1-L156), [AGENTS.md:1-10](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md#L1-L10)

---

## Top-Level Directory Mapping
The repository organizes its single-authority architecture, client projections, persistence schema, and operational tools across specific top-level directories:

| Directory | Technical Role & Contents |
| :--- | :--- |
| `client/` | React + Three.js (`xaurion`) single-page browser client (`client/index.html:1-22()`, `server/_core/vite.ts:39-40()`). |
| `server/` | Node.js + Express backend, tRPC routers, authoritative zone loop, and persistence modules (`server/nativeAuthHttp.ts:1-100()`, `server/nativeAuthPersistence.ts:1-70()`). |
| `shared/` | Cross-platform shared contracts, domain types, validators, and operational clock utilities. |
| `godot-client/` | Godot native mobile/desktop projection client workspace. |
| `drizzle/` | Drizzle ORM schema definitions and database migration journals. |
| `scripts/` | Automation tasks, test pack dispatchers, and schema plan deployment scripts (`scripts/run-isolated-combat-mariadb-tests.mjs:1-54()`). |
| `deploy/` | Container runtime configurations, Traefik routes, and VPS deployment documents. |
| `docs/` | Architectural specifications, evidence flywheel documents, and agent knowledge bases. |
| `guardian/` | Guardian run reports, QA ledgers, and automated agent memory synchronization artifacts. |
| `tools/` | Analytical toolchains including Wolfram analysis harnesses and timeloop simulators. |
| `vendor/` | Vendored third-party source packages and historical provenance records. |

Sources: [.github/workflows/aurion-local-test-pack.yml:1-156](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-local-test-pack.yml#L1-L156), [AGENTS.md:1-65](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md#L1-L65), [server/nativeAuthHttp.ts:1-56](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/nativeAuthHttp.ts#L1-L56), [server/_core/vite.ts:38-40](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/vite.ts#L38-L40)

### Directory-to-Entity Mapping Diagram
```mermaid
graph TD
    Root["Repository Root"] --> Srv["server/"]
    Root --> Cln["client/"]
    Root --> Shd["shared/"]
    Root --> Drz["drizzle/"]
    Root --> Scr["scripts/"]

    Srv --> SrvCore["server/_core/vite.ts"]
    Srv --> SrvAuth["server/nativeAuthHttp.ts"]
    Cln --> ClnIdx["client/index.html"]
    Scr --> ScrTest["scripts/run-isolated-combat-mariadb-tests.mjs"]

    sub5["Code Entity Space"]
    SrvCore -.->|"Provides setupVite()"| ClnIdx
    SrvAuth -.->|"Registers /api/native-auth"| Root
```
Sources: [server/_core/vite.ts:1-65](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/vite.ts#L1-L65), [server/nativeAuthHttp.ts:100-116](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/nativeAuthHttp.ts#L100-L116), [scripts/run-isolated-combat-mariadb-tests.mjs:1-21](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/run-isolated-combat-mariadb-tests.mjs#L1-L21)

---

## Local Setup and Environment Variables
Local development runs via `pnpm dev` using a single-origin architecture where Express serves both the tRPC API and Vite development middleware [AGENTS.md:3-5](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md#L3-L5). 

### Bootstrapping the Environment
1. Install dependencies with `pnpm install --frozen-lockfile` [.github/workflows/aurion-local-test-pack.yml:72-73()].
2. Start the local development server. Database, Redis, and external APIs (Gemini, Wolfram, Firebase) are optional; the server boots without them, omitting database-dependent services if `DATABASE_URL` is absent [AGENTS.md:7-9](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md#L7-L9).

### Required and Optional Environment Variables
* `DATABASE_URL`: Connection string for MariaDB/MySQL (e.g., `mysql://root:password@127.0.0.1:3306/aurion`) [.github/workflows/aurion-local-test-pack.yml:38()].
* `JWT_SECRET`: Signing key for local session tokens [.github/workflows/aurion-local-test-pack.yml:41()].
* `VITE_APP_ID`: Application identifier for client isolation [.github/workflows/aurion-local-test-pack.yml:42()].
* `NATIVE_AUTH_RELEASE_ENABLED`: Toggles native device authentication readiness (`true`/`false`) [server/nativeAuthHttp.test.ts:20-28()].
* `NATIVE_AUTH_STATE_SEAL_KEY`: Base64url-encoded 32-byte secret used to cryptographically seal native authentication state [server/nativeAuthHttp.test.ts:17-19()].
* `OTEL_ENABLED`: Toggles OpenTelemetry side-channel metric emission (`true`/`false`) [server/observability/otelBoundary.ts:105-112()].

Sources: [AGENTS.md:1-10](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AGENTS.md#L1-L10), [.github/workflows/aurion-local-test-pack.yml:37-43](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-local-test-pack.yml#L37-L43), [server/nativeAuthHttp.test.ts:17-28](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/nativeAuthHttp.test.ts#L17-L28), [server/observability/otelBoundary.ts:105-112](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/observability/otelBoundary.ts#L105-L112)

### Configuration Flow Diagram
```mermaid
graph TD
    Env["Environment Configuration"] --> DbCheck["server/db.ts canConnectToDatabase()"]
    Env --> Gate["server/nativeAuthReleaseGate.ts nativeAuthProductionReady()"]
    Env --> Otel["server/observability/otelBoundary.ts createOtelHttpMiddleware()"]

    DbCheck -->|Connected| SrvBoot["Boot Server with Database Persistence"]
    DbCheck -->|Absent| SrvFallback["Boot Fail-Closed / No-DB Mode"]
    Gate -->|Valid Seal Key + Enabled| AuthActive["Enable /api/native-auth Endpoints"]
    Gate -->|Missing/Invalid| AuthDisabled["Return 503 Service Unavailable"]

    sub6["Code Entity Space"]
    classDef code fill:#f9f,stroke:#333,stroke-width:2px;
```
Sources: [server/nativeAuthHttp.ts:36-55](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/nativeAuthHttp.ts#L36-L55), [server/observability/otelBoundary.ts:105-112](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/observability/otelBoundary.ts#L105-L112)

---

## Local Test Pack and Isolation Harnesses
The repository provides automated test packs and isolated database runners to validate migration chains, native authentication boundaries, and combat continuity without cross-test pollution.

### Test Pack Execution
The manual workflow defined in `.github/workflows/aurion-local-test-pack.yml` executes the following verification pipeline:
* **Migration Verification**: Executes `pnpm verify:migrations` and applies schema migrations via `drizzle-kit migrate` [.github/workflows/aurion-local-test-pack.yml:81-83()].
* **Native Authentication Isolation**: Runs `server/nativeAuthProtocol.test.ts`, `server/nativeAuthStateSeal.test.ts`, `server/nativeAuthPersistenceMariaDb.test.ts`, and `server/nativeAuthBrowserMariaDb.test.ts` against an isolated MariaDB service [.github/workflows/aurion-local-test-pack.yml:84-92()].
* **Combat and Archive Isolation**: Executes `scripts/run-isolated-combat-mariadb-tests.mjs`, which spins up dedicated test databases (`aurion_archive_test`, `aurion_atomic_test`, `aurion_combat_classless_test`) to verify causal archive packets, atomic outbox operations, and combat equipment continuity [scripts/run-isolated-combat-mariadb-tests.mjs:14-53()].

Sources: [.github/workflows/aurion-local-test-pack.yml:74-132](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-local-test-pack.yml#L74-L132), [scripts/run-isolated-combat-mariadb-tests.mjs:1-53](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/run-isolated-combat-mariadb-tests.mjs#L1-L53)

### Isolated Test Architecture Diagram
```mermaid
graph TD
    Workflow["Github Workflow aurion-local-test-pack.yml"] --> Script["scripts/run-isolated-combat-mariadb-tests.mjs"]
    Script --> Db1["aurion_archive_test"]
    Script --> Db2["aurion_atomic_test"]
    Script --> Db3["aurion_combat_classless_test"]

    Db1 --> Test1["server/causality/archivePacketsMariaDb.test.ts"]
    Db2 --> Test2["server/causality/combatOutboxAtomicMariaDb.test.ts"]
    Db3 --> Test3["server/zoneCombatContinuityMariaDb.test.ts"]

    sub7["Code Entity Space"]
```
Sources: [.github/workflows/aurion-local-test-pack.yml:126-132](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-local-test-pack.yml#L126-L132), [scripts/run-isolated-combat-mariadb-tests.mjs:14-21](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/run-isolated-combat-mariadb-tests.mjs#L14-L21)

---
