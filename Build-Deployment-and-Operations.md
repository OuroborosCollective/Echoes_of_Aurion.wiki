# Build, Deployment and Operations

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/deploy-aurion-zone-runtime.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/deploy-aurion-zone-runtime.yml)
- [.jules/sentinel.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.jules/sentinel.md)
- [Dockerfile](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/Dockerfile)
- [client/src/components/ui/chart.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/ui/chart.tsx)
- [deploy/aurion-traefik-runtime.environment.template](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/aurion-traefik-runtime.environment.template)
- [deploy/promote-aurion-zone-runtime.sh](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/promote-aurion-zone-runtime.sh)
- [deploy/verify-aurion-runtime-database.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/verify-aurion-runtime-database.mjs)
- [docker-compose.traefik.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docker-compose.traefik.yml)
- [package.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/package.json)
- [pnpm-lock.yaml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/pnpm-lock.yaml)
- [scripts/build-aurion-promoter-bootstrap-artifact.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/build-aurion-promoter-bootstrap-artifact.mjs)
- [scripts/build-aurion-traefik-runtime-artifact.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/build-aurion-traefik-runtime-artifact.mjs)
- [server/_core/index.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/index.ts)
- [server/aurionTraefikRuntimeDeployment.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionTraefikRuntimeDeployment.test.ts)
- [server/aurionZoneRuntimeSchemaBootstrap.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionZoneRuntimeSchemaBootstrap.test.ts)
- [server/liveDeveloperAuthoring.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/liveDeveloperAuthoring.test.ts)
- [server/liveDeveloperAuthoring.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/liveDeveloperAuthoring.ts)

</details>



This section provides a high-level overview of the CI/CD pipeline, containerized runtime promotion, database schema governance, production health probes, and testing frameworks for *Echoes of Aurion*. As a PARENT page, this document outlines system-wide deployment mechanics and delegates fine-grained operational documentation to its child pages.

For full technical details, consult the following child pages:
- [Container Runtime and Traefik Deployment](Container-Runtime-and-Traefik-Deployment)
- [Database Schema Governance Pipeline](Database-Schema-Governance-Pipeline)
- [Production Probes, Gates and Observability](Production-Probes-Gates-and-Observability)
- [Testing Strategy and CI Workflows](Testing-Strategy-and-CI-Workflows)
- [Agent Memory, Guardian Reports and Provenance](Agent-Memory-Guardian-Reports-and-Provenance)

---

## 9.1 Container Runtime and Traefik Deployment

The container architecture packages the Node.js backend (`server/_core/index.ts`) alongside pre-compiled artifacts into an immutable container image [`Dockerfile:6-7`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`Dockerfile:6-7`). Production hosting relies on Traefik as a reverse proxy managing TLS termination, entrypoints, and routing rules defined in [`docker-compose.traefik.yml:40-54`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`docker-compose.traefik.yml:40-54`).

Artifact builders bundle the compiled distribution, sealed dependency archives (`runtime-node_modules.tgz`), and schema reconciliation tools on GitHub-hosted runners before handoff to the VPS [`scripts/build-aurion-traefik-runtime-artifact.mjs:70-123`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`scripts/build-aurion-traefik-runtime-artifact.mjs:70-123`). The privileged promotion script [`deploy/promote-aurion-zone-runtime.sh:1-35`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`deploy/promote-aurion-zone-runtime.sh:1-35`) validates archive checksums, pulls pinned container images, and executes zero-downtime container swaps.

```mermaid
graph TD
  A["scripts/build-aurion-traefik-runtime-artifact.mjs"] --> B["runtime-node_modules.tgz"]
  B --> C["Dockerfile"]
  C --> D["echoes-of-aurion image"]
  D --> E["docker-compose.traefik.yml"]
  E --> F["deploy/promote-aurion-zone-runtime.sh"]

  classDef default stroke:#000,fill:#fff;
```
*Diagram 1: Container Promotion Pipeline from Artifact Builder to Traefik Deployment.*

Sources: `Dockerfile:6-7`, `docker-compose.traefik.yml:40-54`, `scripts/build-aurion-traefik-runtime-artifact.mjs:70-123`, `deploy/promote-aurion-zone-runtime.sh:1-35`

For details, see [Container Runtime and Traefik Deployment](Container-Runtime-and-Traefik-Deployment).

---

## 9.2 Database Schema Governance Pipeline

Database schema modifications are strictly governed by immutable migration waves, reconcile/apply artifacts, and OIDC-gated root runners. Migration verification is enforced prior to promotion using dedicated scripts [`server/aurionZoneRuntimeSchemaBootstrap.test.ts:35-50`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/aurionZoneRuntimeSchemaBootstrap.test.ts:35-50`). The schema pipeline ensures that write permissions are isolated from the public runtime container, delegating schema application exclusively to audited administrator-gated tools (`deploy/install-aurion-production-schema-apply`) referenced in [`deploy/promote-aurion-zone-runtime.sh:26-28`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`deploy/promote-aurion-zone-runtime.sh:26-28`).

Sources: `server/aurionZoneRuntimeSchemaBootstrap.test.ts:35-50`, `deploy/promote-aurion-zone-runtime.sh:26-28`

For details, see [Database Schema Governance Pipeline](Database-Schema-Governance-Pipeline).

---

## 9.3 Production Probes, Gates and Observability

Production readiness and continuous observation are anchored by the `/healthz` HTTP probe endpoint initialized in `server/_core/index.ts` [`server/_core/index.ts:102-102`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`server/_core/index.ts:102-102`). This endpoint returns comprehensive diagnostic metadata including build input digests, active schema versions, artifact hashes, and OpenTelemetry (OTel) boundary statuses. 

```mermaid
graph TD
  A["HTTP Client Request"] --> B["server/_core/index.ts (/healthz)"]
  B --> C["deploy/verify-aurion-runtime-database.mjs"]
  C --> D["Global Readback / OTel Boundary"]

  classDef default stroke:#000,fill:#fff;
```
*Diagram 2: Health Verification and Observability Probes.*

Sources: `server/_core/index.ts:102-102`, `deploy/verify-aurion-runtime-database.mjs:1-10`

For details, see [Production Probes, Gates and Observability](Production-Probes-Gates-and-Observability).

---

## 9.4 Testing Strategy and CI Workflows

Automated testing and CI/CD operations are driven by 113 GitHub workflows and local test harnesses defined in `package.json` [`package.json:20-29`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`package.json:20-29`). Vitest runs unit and integration test suites, while Playwright manages end-to-end user journey validations. The main CI deployment pipeline (`.github/workflows/deploy-aurion-zone-runtime.yml`) enforces strict revision pinning, secret scans, and dependency closure verification before any build artifact is published [`package.json:6-29`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`package.json:6-29`).

Sources: `package.json:6-29`, `.github/workflows/deploy-aurion-zone-runtime.yml:1-30`

For details, see [Testing Strategy and CI Workflows](Testing-Strategy-and-CI-Workflows).

---

## 9.5 Agent Memory, Guardian Reports and Provenance

Operational memory, provenance tracing, and AI guardian reports are maintained via append-only logs and companion memory exports (`deploy/aurion-arelogic-companion-export`) [`.github/workflows/deploy-aurion-zone-runtime.yml:30-31`](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/`.github/workflows/deploy-aurion-zone-runtime.yml:30-31`). These artifacts bind historical WASD provenance to the modern *Echoes of Aurion* architecture, ensuring full traceability of autonomous agent interactions, quality assurance ledgers, and build provenance metadata.

Sources: `.github/workflows/deploy-aurion-zone-runtime.yml:30-31`

For details, see [Agent Memory, Guardian Reports and Provenance](Agent-Memory-Guardian-Reports-and-Provenance).

---
