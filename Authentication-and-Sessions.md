# Authentication and Sessions

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aurion-admin-mcp-oauth.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-admin-mcp-oauth.yml)
- [.github/workflows/aurion-local-test-pack.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-local-test-pack.yml)
- [client/src/components/ArchiveDashboard.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/ArchiveDashboard.test.tsx)
- [client/src/components/ArchiveDashboard.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/ArchiveDashboard.tsx)
- [client/src/components/CausalityDashboard.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CausalityDashboard.tsx)
- [docs/aurion-admin-mcp.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/aurion-admin-mcp.md)
- [godot-client/net/api/aurion_api.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/api/aurion_api.gd)
- [godot-client/net/auth/native_auth_start.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/auth/native_auth_start.gd)
- [godot-client/net/auth/native_auth_tokens.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/auth/native_auth_tokens.gd)
- [godot-client/net/auth/native_auth_tokens.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/auth/native_auth_tokens.gd.uid)
- [godot-client/tests/test_aurion_api_runtime.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_aurion_api_runtime.gd)
- [godot-client/tests/test_native_auth_start_runtime.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_native_auth_start_runtime.gd)
- [godot-client/tests/test_native_auth_tokens.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_native_auth_tokens.gd)
- [godot-client/tests/test_native_auth_tokens.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_native_auth_tokens.gd.uid)
- [scripts/godot/native-auth-start-runtime.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/native-auth-start-runtime.mjs)
- [scripts/native-auth-browser-origin.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/native-auth-browser-origin.test.mjs)
- [scripts/run-isolated-combat-mariadb-tests.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/run-isolated-combat-mariadb-tests.mjs)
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
- [server/nativeAuthHttp.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/nativeAuthHttp.test.ts)
- [server/nativeAuthHttp.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/nativeAuthHttp.ts)
- [server/nativeAuthPersistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/nativeAuthPersistence.ts)
- [server/nativeAuthPersistenceMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/nativeAuthPersistenceMariaDb.test.ts)
- [server/nativeAuthReleaseGate.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/nativeAuthReleaseGate.ts)
- [server/observability/otelBoundary.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/observability/otelBoundary.test.ts)
- [server/observability/otelBoundary.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/observability/otelBoundary.ts)

</details>



## Purpose and Scope
This page details the authentication and session subsystems in *Echoes of Aurion*, encompassing local identity handlers, native auth HTTP routes and persistence layers (`server/nativeAuthHttp.ts`, `server/nativeAuthPersistence.ts`), client-side token state machines in Godot (`godot-client/net/auth/native_auth_start.gd`, `godot-client/net/auth/native_auth_tokens.gd`), OIDC/FusionAuth integration for administrative roles (`server/adminMcp.ts`), zone connection ticket issuance and admission, and the Model Context Protocol (MCP) admin/dev auth surfaces (`server/adminMcpRoute.test.ts`).

---

## 1. Native Authentication HTTP and Persistence Architecture
The native authentication pipeline provides a secure, token-based session lifecycle for mobile and native clients (such as the Godot runtime) without exposing browser cookies or long-lived credentials to client storage. 

Routes are registered via `registerNativeAuthHttpRoutes` in `server/nativeAuthHttp.ts`, which enforces strict rate limiting, `no-store` cache control headers, and a fail-closed release gate (`server/nativeAuthReleaseGate.ts`). The persistence operations are implemented in `server/nativeAuthPersistence.ts` using MariaDB tables for transactions, active sessions, access tokens, and refresh tokens.

```mermaid
graph TD
    Client["Godot AurionNativeAuthStart"] -->|"/api/native-auth/start"| HTTP["server/nativeAuthHttp.ts"]
    HTTP -->|validate & create| Persistence["server/nativeAuthPersistence.ts"]
    Persistence -->|store transaction| MariaDB[(aurionNativeAuthTransactions)]
    HTTP -->|returns transactionId & browserUrl| Client
    Client -->|browser handoff exchange| Exchange["/api/native-auth/exchange"]
    Exchange -->|verify PKCE & state| Persistence
    Persistence -->|issue token pair| MariaDB
```
*Figure 1: Native Auth HTTP and Persistence Flow*

**Sources:** `server/nativeAuthHttp.ts:100-251`, `server/nativeAuthPersistence.ts:1-50`, `server/nativeAuthReleaseGate.ts:1-20`

---

## 2. Godot Native Client Token State Management
The Godot client architecture implements a strict separation of concerns between launching authentication, maintaining ephemeral in-memory tokens, and making authenticated gameplay API calls.

* `AurionNativeAuthStart` (`godot-client/net/auth/native_auth_start.gd`) manages the active browser handoff, PKCE code verifiers, state parameters, and transport calls to `/api/native-auth/start`, `/exchange`, `/refresh`, and `/revoke`.
* `Tokens` (`godot-client/net/auth/native_auth_tokens.gd`) validates token responses locally, tracking access deadlines (`ACCESS_TTL_SECONDS`), idle timeouts, and absolute expiration windows. It guarantees single-flight refresh requests and prevents token replay.
* `AurionApi` (`godot-client/net/api/aurion_api.gd`) handles narrow authenticated boundaries like requesting zone connection tickets (`issue_zone_ticket`).

```mermaid
graph TD
    Start["godot-client/net/auth/native_auth_start.gd"] -->|requests exchange| Tokens["godot-client/net/auth/native_auth_tokens.gd"]
    Tokens -->|accepts token response| Store["In-Memory Token State"]
    Api["godot-client/net/api/aurion_api.gd"] -->|reads access token| Tokens
    Api -->|issues protected request| Gateway["Zone Ticket tRPC Endpoint"]
    Gateway -->|401 Unauthorized| Api
    Api -->|triggers refresh| Tokens
    Tokens -->|rotates pair| Gateway
```
*Figure 2: Godot Client Token Lifecycle and API Integration*

**Sources:** `godot-client/net/auth/native_auth_start.gd:1-68`, `godot-client/net/auth/native_auth_tokens.gd:1-108`, `godot-client/net/api/aurion_api.gd:43-115`

---

## 3. OIDC and FusionAuth Integration
Administrative surfaces and the Admin MCP gateway authenticate actors via OpenID Connect (OIDC) compliant JSON Web Tokens (JWTs). 

The backend discovers the issuer configuration dynamically in `server/adminMcp.ts` using `discoverIssuer`, fetching JWKs sets via `createRemoteJWKSet` from `jose`. Incoming bearer tokens are verified against the configured issuer and audience. `resolveAdminActor` maps verified OIDC subjects to database user records, asserting that `user.role === "admin"`.

```mermaid
graph TD
    Request["Admin MCP Request"] -->|Bearer Token| Auth["server/adminMcp.ts:resolveAdminActor"]
    Auth -->|discover issuer| OIDC[".well-known/openid-configuration"]
    OIDC -->|fetch JWKS| JWKS["Remote JWK Set"]
    Auth -->|jwtVerify| JWT["Verify Signature & Claims"]
    JWT -->|lookup user by openId| DB["server/db.ts:getUserByOpenId"]
    DB -->|verify role == admin| Granted["Admin Actor Context"]
```
*Sources:* `server/adminMcp.ts:110-140`, `server/adminMcpProtocol.ts:1-50`

---

## 4. Zone Connection Tickets
To connect to an authoritative zone runtime, a client must exchange an authenticated session for a one-time connection ticket. 

The client calls `issue_zone_ticket` in `godot-client/net/api/aurion_api.gd`, which targets the tRPC route `gameplay.issueZoneTicket`. The server validates the bearer token, checks player permissions, and records a cryptographically secure, one-time use ticket in MariaDB. When the client upgrades its WebSocket connection at `/v1/ws`, the ticket is consumed exactly once before the simulation loop admits the connection.

**Sources:** `godot-client/net/api/aurion_api.gd:10-58`, `server/nativeAuthPersistenceMariaDb.test.ts:15-17`

---

## 5. Admin MCP and Dev Control Authentication Surfaces
The Admin Model Context Protocol (MCP) and pre-alpha developer control channels expose administrative tooling over HTTP and SSE streams.

* `registerAdminMcp` in `server/adminMcp.ts` publishes RFC 8707 OAuth protected resource metadata at `/.well-known/oauth-protected-resource`, requiring scopes such as `aurion.admin.read`, `aurion.admin.assets.write`, and `aurion.admin.authoring.write`.
* Dev control endpoints (`/dev/admin-mcp`) enforce strict checks in `server/adminMcpRoute.test.ts`, rejecting all requests when `NODE_ENV === "production"` and requiring explicit bearer tokens (`AURION_DEV_ADMIN_TOKEN`) even on loopback interfaces.

**Sources:** `server/adminMcp.ts:1-76`, `server/adminMcpRoute.test.ts:1-127`

---
