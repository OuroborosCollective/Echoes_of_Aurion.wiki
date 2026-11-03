# Admin, Dev Control and MCP Interfaces

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aurion-admin-mcp-oauth.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-admin-mcp-oauth.yml)
- [.github/workflows/os3a-fallback-live-probe.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/os3a-fallback-live-probe.yml)
- [AURION_ADMIN_MCP_CONTRACT.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/AURION_ADMIN_MCP_CONTRACT.md)
- [client/src/components/ArchiveDashboard.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/ArchiveDashboard.test.tsx)
- [client/src/components/ArchiveDashboard.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/ArchiveDashboard.tsx)
- [client/src/components/CausalStudioDashboard.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CausalStudioDashboard.test.tsx)
- [client/src/components/CausalStudioDashboard.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CausalStudioDashboard.tsx)
- [client/src/components/CausalityDashboard.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CausalityDashboard.tsx)
- [client/src/components/GameDevelopmentStudioWorkbench.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/GameDevelopmentStudioWorkbench.tsx)
- [client/src/pages/OperationsAdminMarkup.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/OperationsAdminMarkup.test.ts)
- [docs/aurion-admin-mcp.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/aurion-admin-mcp.md)
- [scripts/os3a-fallback-live-probe.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/os3a-fallback-live-probe.ts)
- [scripts/supabase/aurion-admin-mcp-audience.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/supabase/aurion-admin-mcp-audience.sql)
- [server/adminMcp.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/adminMcp.test.ts)
- [server/adminMcp.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/adminMcp.ts)
- [server/adminMcpAuthenticated.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/adminMcpAuthenticated.test.ts)
- [server/adminMcpProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/adminMcpProtocol.test.ts)
- [server/adminMcpProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/adminMcpProtocol.ts)
- [server/adminMcpReleaseMetadata.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/adminMcpReleaseMetadata.test.ts)
- [server/adminMcpRoute.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/adminMcpRoute.test.ts)
- [server/adminMcpSupabaseJwt.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/adminMcpSupabaseJwt.test.ts)
- [server/chatgptCausalityBridge.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/chatgptCausalityBridge.ts)
- [server/devControlChannel.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/devControlChannel.test.ts)
- [server/devControlChannel.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/devControlChannel.ts)
- [server/devControlGdsBridge.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/devControlGdsBridge.test.ts)
- [server/devControlGdsBridge.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/devControlGdsBridge.ts)
- [server/devControlProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/devControlProtocol.ts)
- [server/gameDevelopmentStudioProduction.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameDevelopmentStudioProduction.ts)
- [server/openSource3dFallback.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/openSource3dFallback.test.ts)
- [server/openSource3dFallback.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/openSource3dFallback.ts)

</details>



This page documents the technical implementation of administrative interfaces, the Model Context Protocol (MCP) servers, local development control channels, the ChatGPT causality bridge, and admin observability dashboards within the *Echoes of Aurion* backend and client packages.

---

## 1. Administrative MCP Architecture and OAuth Protocol

The primary administrative interface is exposed via an isolated MCP protocol route at `/admin-mcp` [server/adminMcpProtocol.ts:8()]. Guided by the architectural contract specified in `AURION_ADMIN_MCP_CONTRACT.md`, this channel operates under a strict **default read-only authority** [AURION_ADMIN_MCP_CONTRACT.md:9()]. All mutation paths are strictly segregated behind independent, scoped OAuth permissions and execute exclusively through deterministic `Plan→Confirm→Apply` workflows.

### OAuth Protected Resource and Token Verification

The server implements standard OAuth 2.0 protected resource metadata at `/.well-known/oauth-protected-resource` [server/adminMcpRoute.test.ts:58()]. Token validation is handled in `server/adminMcp.ts` using the `jose` library [server/adminMcp.ts:3()] to verify remote JSON Web Key Sets (JWKS) retrieved from the configured OpenID Connect issuer [server/adminMcp.ts:122-125()].

The authorization pipeline parses claims, validates audience bindings against `AURION_ADMIN_MCP_RESOURCE_URL`, checks expiration against operational clock utilities, and resolves the actor against database admin records [server/adminMcpProtocol.ts:103-162(), server/adminMcp.ts:121-131()].

```mermaid
---
title: "Admin MCP Authentication and Scope Resolution Flow"
---
graph TD
    Client["HTTP Client / ChatGPT / n8n"] -->|"POST /admin-mcp (Bearer Token)"| Route["server/adminMcp.ts REGISTERED_ROUTE"]
    Route -->|"bearerToken(request)"| Validator["server/adminMcpProtocol.ts parseAurionAdminMcpTokenClaims"]
    Validator -->|"discoverIssuer(settings.authorizationServerUrl)"| JWKS["jose createRemoteJWKSet"]
    JWKS -->|"jwtVerify()"| Claims["AurionAdminMcpTokenClaims"]
    Claims -->|"db.getUserByOpenId(openId)"| Actor["AdminActor { userId, role: admin, scopes }"]
    Actor -->|"adminMcpCapabilities(scopes)"| ToolExecution["MCP Tool Registry / Readback or Scoped Write"]

    subsource1["Sources: server/adminMcp.ts:95-131, server/adminMcpProtocol.ts:103-162"]
```
Sources: `server/adminMcp.ts:95-131`, `server/adminMcpProtocol.ts:103-162`

### Scoped Write Channels

Administrative mutations are partitioned into dedicated capabilities requiring specific OAuth scopes:
- `aurion.admin.read`: Grants read-only access to causal evidence, tick records, diagnostics, and read models [AURION_ADMIN_MCP_CONTRACT.md:79()].
- `aurion.admin.assets.write`: Permits Game Development Studio (GDS) asset inspection, validation, packaging, and named NPC visual assignments [AURION_ADMIN_MCP_CONTRACT.md:80()].
- `aurion.admin.authoring.write`: Permits world design, dungeon design, and quest draft compilation and publishing workflows [AURION_ADMIN_MCP_CONTRACT.md:81()].

Raw database executions, shell access, VPS mutations, combat stats modifications, and unvalidated world state injections are explicitly excluded and fail-closed [AURION_ADMIN_MCP_CONTRACT.md:27-37(), server/adminMcp.test.ts:98-106()].

Sources: `server/adminMcp.ts:1-154`, `server/adminMcpProtocol.ts:1-162`, `AURION_ADMIN_MCP_CONTRACT.md:1-120`, `server/adminMcp.test.ts:1-143`

---

## 2. Local Pre-Alpha Development Control Channel (`dev/prealpha`)

To facilitate local testing and fixture verification without opening production administrative attack surfaces, the backend provides an isolated development control channel at `/dev/admin-mcp` with metadata published at `/.well-known/aurion-dev-control` [server/devControlProtocol.ts:3-4()].

### Hard Production Invariants

The dev control channel enforces strict security invariants within `server/devControlProtocol.ts`:
1. **Production Lockout**: When `NODE_ENV === "production"`, `isDevControlChannelEnabled()` returns `false`, causing both endpoints to return an immediate `403` status with `{ error: "dev_control_channel_disabled_in_production" }` [server/adminMcpRoute.test.ts:103-127(), server/devControlProtocol.ts:38-44()].
2. **Loopback Restriction**: Host headers and remote IP addresses must resolve to loopback (`127.0.0.1`, `::1`) [server/devControlProtocol.ts:9-36()]. Public or forwarded non-loopback headers (`X-Forwarded-Host`) are rejected [server/devControlProtocol.ts:24-28()].
3. **Explicit Token Authentication**: An explicitly configured token (`AURION_DEV_ADMIN_TOKEN` or `AURION_DEV_ADMIN_SECRET`) of at least 32 characters is required [server/devControlProtocol.ts:7-8(), server/devControlProtocol.ts:46-49()].
4. **Isolated Fixture Boundary**: Dev tools execute exclusively against an isolated instance of `AuthoritativeMovementZone` (`observatory_threshold`), preventing any mutation of the global live `ZoneRegistry` [server/devControlChannel.ts:24-29(), server/devControlProtocol.ts:105()].

```mermaid
---
title: "Natural Language to Code Entity Mapping: Dev Control & Fixture Runtime"
---
graph LR
    NL_Dev["Local Developer / Test Script"] -->|"POST /dev/admin-mcp"| Code_Router["server/devControlChannel.ts createDevControlMcpServer"]
    Code_Router -->|"verifyDevControlAuthorization()"| Code_Proto["server/devControlProtocol.ts verifyDevControlAuthorization"]
    Code_Router -->|"executeReset() / executeSeed()"| Code_Zone["server/zoneRuntime.ts AuthoritativeMovementZone"]
    Code_Zone -->|"resetDevelopmentFixture() / seedDevelopmentEncounter()"| Code_State["server/causality/zoneCanonicalState.ts hashCanonicalState"]
    
    subsource2["Sources: server/devControlChannel.ts:24-110, server/devControlProtocol.ts:38-69"]
```
Sources: `server/devControlChannel.ts:24-110`, `server/devControlProtocol.ts:38-69`, `server/devControlChannel.test.ts:1-108`

Sources: `server/devControlChannel.ts:1-237`, `server/devControlProtocol.ts:1-108`, `server/devControlChannel.test.ts:1-108`

---

## 3. ChatGPT Causality Bridge

The ChatGPT causality bridge (`server/chatgptCausalityBridge.ts`) exposes bounded, evidence-only verification functions to external AI agents and reasoning tools. It provides zero mutation authority (`mutationAuthority: "none"`) [server/chatgptCausalityBridge.ts:45()].

### Core Bridge Functions

- `chatGptCausalityStatus(zoneId)`: Evaluates receipt chain integrity via `globalTickRecorder.verifyReceiptChain()`, readback divergence status, and persistence error counts to classify overall evidence truth status (`VERIFIED`, `CONTRADICTED`, `UNPROVABLE`, `UNVERIFIED`) [server/chatgptCausalityBridge.ts:32-59()].
- `chatGptTickReceipt(zoneId, tick)`: Retrieves recorded causal receipt entries and verifies cryptographic hash integrity against `computeReceiptHash()` [server/chatgptCausalityBridge.ts:24-30(), server/chatgptCausalityBridge.ts:61-65()].
- `chatGptTickExplain(zoneId, tick)`: Unpacks recorded intents, pre-states, post-states, and intermediate tick stages for forensic inspection [server/chatgptCausalityBridge.ts:67-85()].
- `chatGptTickReplay(zoneId, tick)`: Replays recorded tick inputs against pre-states using `replayZoneTick()` or fallback evaluators to verify deterministic consensus [server/chatgptCausalityBridge.ts:87-111()].
- `chatGptReplayRange(zoneId, fromTick, toTick)`: Executes bounded sequential tick verification ranges up to 250 ticks [server/chatgptCausalityBridge.ts:113-122()].

Sources: `server/chatgptCausalityBridge.ts:1-163`

---

## 4. Admin Dashboards and Causal Studio UI

Administrative dashboards implemented in the React client bundle provide real-time visualization of world state, checkpoint chains, and causality verification results.

### Causal Studio Dashboard (`CausalStudioDashboard.tsx`)

The `CausalStudioDashboard` component (`client/src/components/CausalStudioDashboard.tsx`) integrates runtime identity metrics with interactive checkpoint exploration [client/src/components/CausalStudioDashboard.tsx:15-77()]:
- **Runtime Identity Inspector**: Fetches revision, ruleset, build input digest, artifact digest, and runtime image digest from `/healthz` [client/src/components/CausalStudioDashboard.tsx:22-29(), client/src/components/CausalStudioDashboard.tsx:97-101()].
- **Tick Explorer**: Queries sparse checkpoints (`trpc.causality.getCheckpoints`) and executes direct single-tick or range oracle verifications (`trpc.causality.oracleRange`) [client/src/components/CausalStudioDashboard.tsx:30-38()].
- **Evidence Export**: Packages runtime identity, zone IDs, tick selectors, and verification verdicts into downloadable diagnostic JSON bundles [client/src/components/CausalStudioDashboard.tsx:62-76()].

Sources: `client/src/components/CausalStudioDashboard.tsx:1-198`

---
