# Container Runtime and Traefik Deployment

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.dockerignore](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.dockerignore)
- [.env.traefik.example](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.env.traefik.example)
- [.github/workflows/deploy-arelogic-aurion.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/deploy-arelogic-aurion.yml)
- [.github/workflows/deploy-aurion-zone-runtime.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/deploy-aurion-zone-runtime.yml)
- [.jules/sentinel.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.jules/sentinel.md)
- [CONTAINER_RUNTIME_DEPLOYMENT.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/CONTAINER_RUNTIME_DEPLOYMENT.md)
- [Dockerfile](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/Dockerfile)
- [TRAEFIK_DEPLOYMENT.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/TRAEFIK_DEPLOYMENT.md)
- [VPS_DEPLOYMENT.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/VPS_DEPLOYMENT.md)
- [client/src/components/ui/chart.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/ui/chart.tsx)
- [deploy/aurion-traefik-runtime.environment.template](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/aurion-traefik-runtime.environment.template)
- [deploy/promote-aurion-zone-runtime.sh](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/promote-aurion-zone-runtime.sh)
- [deploy/verify-aurion-runtime-database.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/verify-aurion-runtime-database.mjs)
- [docker-compose.traefik.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docker-compose.traefik.yml)
- [guardian/container_runtime_cutover_workplan.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/guardian/container_runtime_cutover_workplan.md)
- [package.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/package.json)
- [pnpm-lock.yaml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/pnpm-lock.yaml)
- [scripts/build-aurion-promoter-bootstrap-artifact.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/build-aurion-promoter-bootstrap-artifact.mjs)
- [scripts/build-aurion-traefik-runtime-artifact.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/build-aurion-traefik-runtime-artifact.mjs)
- [scripts/write-runtime-build-manifest.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/write-runtime-build-manifest.mjs)
- [server/_core/index.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/index.ts)
- [server/aurionTraefikRuntimeDeployment.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionTraefikRuntimeDeployment.test.ts)
- [server/aurionZoneRuntimeSchemaBootstrap.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionZoneRuntimeSchemaBootstrap.test.ts)
- [server/liveDeveloperAuthoring.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/liveDeveloperAuthoring.test.ts)
- [server/liveDeveloperAuthoring.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/liveDeveloperAuthoring.ts)

</details>



## Purpose and Scope
This document covers the containerized runtime architecture, Traefik edge reverse proxy deployment, artifact builder scripts, runtime checksum sealing, promotion protocols, and VPS deployment governance for **Echoes of Aurion**. All production instances of the zone simulation backend run inside pinned container images orchestrated via Traefik, using immutable artifacts compiled on trusted hosted runners and promoted through strictly governed shell protocols.

Sources: [`Dockerfile` [Dockerfile:1-61](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/Dockerfile#L1-L61), `docker-compose.traefik.yml` [docker-compose.traefik.yml:1-71](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docker-compose.traefik.yml#L1-L71), `deploy/promote-aurion-zone-runtime.sh` [deploy/promote-aurion-zone-runtime.sh:1-122](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/promote-aurion-zone-runtime.sh#L1-L122), `.github/workflows/deploy-aurion-zone-runtime.yml` [.github/workflows/deploy-aurion-zone-runtime.yml:1-162](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/deploy-aurion-zone-runtime.yml#L1-L162)]

---

## 1. Immutable Runtime Container (`Dockerfile`)
The container image is built from a digest-pinned Node.js base image (`node:22.23.4-bookworm-slim@sha256:de170b39439eb0e5a3444ad7d60b015614a381e10fecae2e30ec9e735122f38d`) [Dockerfile:6()]. The Dockerfile performs no package resolution or frontend compilation at build time; instead, it consumes pre-staged artifacts produced by the release builder pipeline [Dockerfile:3-6()].

### Build Arguments and Environment Variables
* `AURION_RELEASE_SHA`: Binds the container layer and OCI image label `org.opencontainers.image.revision` to the exact 40-character Git commit hash [Dockerfile:9-24()].
* `AURION_GAME_DEV_SOURCE_REVISION`: Binds the Game Development Studio submodule/dependency revision (`96a0b4f34b979279ab983e9547af43133e85f310`) [Dockerfile:10()].
* Runtime environment configurations enforce production settings (`NODE_ENV=production`, `HOST=0.0.0.0`, `PORT=3000`, `STRICT_PORT=true`, `TRUST_PROXY_HOPS=1`) [Dockerfile:12-21()].

### Asset and Dependency Integration
The image layers are assembled by copying the sealed lockfile, extracting the precompiled production node modules (`runtime-node_modules.tgz`), staging the Game Development Studio runtime (`game-dev-runtime.tgz`), and copying the compiled server bundles (`dist`) [Dockerfile:30-41()]. A strict validation `RUN` instruction ensures that all expected binaries, receipts, and revision match conditions are met before committing the image layer [Dockerfile:43-51()]. Container health is monitored by querying the `/healthz` endpoint every 30 seconds [Dockerfile:58-59()].

Sources: [`Dockerfile` [Dockerfile:1-61](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/Dockerfile#L1-L61), `server/_core/index.ts` [server/_core/index.ts:86-100](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/index.ts#L86-L100)]

---

## 2. Edge Routing and Network Isolation (`docker-compose.traefik.yml`)
Production container instances are managed via `docker-compose.traefik.yml`, which binds the application container to an external Traefik reverse proxy and a private database network [docker-compose.traefik.yml:1-71()].

### Traefik Labels and Routing
The service uses Traefik dynamic labels to configure TLS termination, Let's Encrypt certificate resolution, domain routing, and health check integration [docker-compose.traefik.yml:40-51()]:
* `traefik.http.routers.aurion.rule`: Matches incoming traffic on `Host(`${AURION_DOMAIN:-arelogic.space}`)` [docker-compose.traefik.yml:43()].
* `traefik.http.routers.aurion.entrypoints`: Set to `websecure` with `tls=true` [docker-compose.traefik.yml:45-46()].
* `traefik.http.services.aurion.loadbalancer.healthcheck.path`: Probes `/healthz` on a 10-second interval [docker-compose.traefik.yml:49-50()].

### Network and Volume Architecture
* `traefik-proxy`: External network connected to the Traefik ingress controller (`areloria_arelorian-network`) [docker-compose.traefik.yml:52-53(), 65-67()].
* `database-private`: External isolated network connecting the application to MariaDB (`echoes-of-aurion-internal`) [docker-compose.traefik.yml:54(), 68-70()].
* Volumes: Persistent storage for GLB asset uploads (`echoes-of-aurion-glb-assets`), Game Development Studio workspace (`echoes-of-aurion-game-dev-workspace`), and autonomous companion memory (`echoes-of-aurion-companion-memory`) [docker-compose.traefik.yml:36-39(), 56-62()].

Sources: [`docker-compose.traefik.yml` [docker-compose.traefik.yml:1-71](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docker-compose.traefik.yml#L1-L71)]

---

## 3. Artifact Builders and Dependency Sealing
Release candidates are compiled and sealed using `scripts/build-aurion-traefik-runtime-artifact.mjs` [scripts/build-aurion-traefik-runtime-artifact.mjs:1-168()]. This script executes on trusted GitHub Actions runners to produce an immutable deployment archive (`dist-traefik-runtime`).

### Build Pipeline Steps
1. **Studio Installation**: Executes `scripts/install-game-development-studio.mjs` to fetch and verify the `@theisegoria/game-development-studio` package at version `1.0.2` [scripts/build-aurion-traefik-runtime-artifact.mjs:46-67()].
2. **Build Input Manifest**: Generates a cryptographic build input manifest via `writeAurionBuildInputManifest` [scripts/build-aurion-traefik-runtime-artifact.mjs:72-76()].
3. **Archive Packaging**: Compresses the installed `node_modules` directory into `runtime-node_modules.tgz` and the Game Development Studio into `game-dev-runtime.tgz` [scripts/build-aurion-traefik-runtime-artifact.mjs:95-113()].
4. **Image Building**: Invokes `buildAurionRuntimeImage` to build and export the container image tarball (`runtime-image.tar`) [scripts/build-aurion-traefik-runtime-artifact.mjs:122()].
5. **Checksum Generation**: Calculates SHA-256 hashes for all output files, writing a manifest and checksum file (`checksums.sha256`) [scripts/build-aurion-traefik-runtime-artifact.mjs:133-168()].

Sources: [`scripts/build-aurion-traefik-runtime-artifact.mjs` [scripts/build-aurion-traefik-runtime-artifact.mjs:1-168()], `package.json` [package.json:6-12](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/package.json#L6-L12)]

---

## 4. Production Promotion Protocol (`deploy/promote-aurion-zone-runtime.sh`)
Deployments to the production VPS are executed via `deploy/promote-aurion-zone-runtime.sh`, invoked with sudo privileges [deploy/promote-aurion-zone-runtime.sh:1-122()].

### Promotion Workflow
1. **Argument & Checksum Verification**: Validates the artifact directory, expected 40-character Git SHA, release ID, and verifies all SHA-256 checksums (`sha256sum -c`) [deploy/promote-aurion-zone-runtime.sh:6-58()].
2. **Schema Image Integrity**: Pulls and verifies the artifact-pinned read-only schema reconciliation image contract (`aurion-reconcile-runtime-image.conf`) [deploy/promote-aurion-zone-runtime.sh:60-75()].
3. **Extraction & Hardening**: Safely extracts `aurion-traefik-runtime-release.tgz` into `/opt/aurion-traefik-runtime/releases/<release_id>`, setting root ownership and removing write permissions for group and others [deploy/promote-aurion-zone-runtime.sh:79-93()].
4. **Symlink Atomicity**: Updates current release pointers using atomic symlinking (`ln -sTfn`) [deploy/server/aurionZoneRuntimeSchemaBootstrap.test.ts:60()].

```
Title: "Container Runtime Promotion Data Flow"
flowchart TD
    A["GitHub Actions Workflow"] -->|Build Artifacts| B["dist-traefik-runtime Release Tarball"]
    B -->|Transfer to VPS| C["promote-aurion-zone-runtime.sh"]
    C -->|Verify Checksums| D["Extract to /opt/aurion-traefik-runtime/releases"]
    D -->|Pull Pinned Image| E["Docker Container Image"]
    E -->|Start / Health Check| F["Traefik Ingress Edge Proxy"]

    sub5["Sources: deploy/promote-aurion-zone-runtime.sh and Dockerfile"]
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style F fill:#9f9,stroke:#333,stroke-width:2px
```
Sources: [`deploy/promote-aurion-zone-runtime.sh` [deploy/promote-aurion-zone-runtime.sh:1-122()], `server/aurionZoneRuntimeSchemaBootstrap.test.ts` [server/aurionZoneRuntimeSchemaBootstrap.test.ts:35-62](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionZoneRuntimeSchemaBootstrap.test.ts#L35-L62)]

---

## 5. CI/CD Workflows and Regression Testing
Continuous integration and release validation are governed by GitHub Actions workflows located in `.github/workflows/deploy-aurion-zone-runtime.yml` [/.github/workflows/deploy-aurion-zone-runtime.yml:1-162()].

### Workflow Verification & Guards
* **Revision Matching**: Guard steps ensure that manual dispatch revisions match the exact GitHub SHA [/.github/workflows/deploy-aurion-zone-runtime.yml:91-102()].
* **Automated Tests**: Runs comprehensive test suites, including `server/aurionTraefikRuntimeDeployment.test.ts`, which validates embedded script syntax, workflow integrity, Dockerfile pin validity, and promoter contract invariants [server/aurionTraefikRuntimeDeployment.test.ts:1-113()].

```
Title: "Code Entity to System Architecture Mapping"
graph TD
    subgraph "Build System"
        SC["scripts/build-aurion-traefik-runtime-artifact.mjs"] -->|Seals Artifact| TA["aurion-traefik-runtime-release.tgz"]
    end
    subgraph "Deployment & Orchestration"
        TA -->|Promoted By| PR["deploy/promote-aurion-zone-runtime.sh"]
        PR -->|Configured By| DC["docker-compose.traefik.yml"]
        DC -->|Runs Image| DF["Dockerfile"]
    end
    subgraph "Runtime Verification"
        DF -->|Probes Health| IX["server/_core/index.ts"]
    end

    style SC fill:#f9f,stroke:#333,stroke-width:1px
    style PR fill:#f9f,stroke:#333,stroke-width:1px
    style DC fill:#f9f,stroke:#333,stroke-width:1px
    style DF fill:#f9f,stroke:#333,stroke-width:1px
    style IX fill:#f9f,stroke:#333,stroke-width:1px
```
Sources: [`.github/workflows/deploy-aurion-zone-runtime.yml` [/.github/workflows/deploy-aurion-zone-runtime.yml:1-162()], `server/aurionTraefikRuntimeDeployment.test.ts` [server/aurionTraefikRuntimeDeployment.test.ts:1-113](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionTraefikRuntimeDeployment.test.ts#L1-L113)]

---
