# Backend Server Architecture

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.Jules/bolt.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.Jules/bolt.md)
- [client/src/index.css](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/index.css)
- [drizzle/meta/_journal.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/meta/_journal.json)
- [drizzle/schema.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/schema.ts)
- [server/_core/context.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/context.ts)
- [server/_core/nativeAuthHttpError.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/nativeAuthHttpError.test.ts)
- [server/_core/nativeAuthHttpError.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/nativeAuthHttpError.ts)
- [server/_core/sdk.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/sdk.ts)
- [server/_core/sdkNativeAuth.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/sdkNativeAuth.test.ts)
- [server/aim265SpatialCalculation.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim265SpatialCalculation.test.ts)
- [server/confirmedEquipmentVisualRoutes.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/confirmedEquipmentVisualRoutes.ts)
- [server/db.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/db.ts)
- [server/gameDevelopmentStudioRuntime.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameDevelopmentStudioRuntime.ts)
- [server/routers.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routers.ts)
- [server/worldEpochReaction.e2e.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldEpochReaction.e2e.test.ts)

</details>



The **Backend Server Architecture** of *Echoes of Aurion* provides the authoritative foundation for the MMORPG, managing persistence, real-time zone simulation, authentication, API routing via tRPC, and administrative integration channels. Built on Node.js, Express, tRPC, and Drizzle ORM backed by MariaDB, the server enforces the "Aurion Single Authority" principle: all gameplay truth, item manipulations, and causal events reside strictly on the backend, while clients function as projective renderers.

For detailed exploration of specific backend subsystems, refer to the child pages:
- [Server Bootstrap, tRPC Routers and Context](Server-Bootstrap-tRPC-Routers-and-Context)
- [Database Layer: Drizzle Schema and Persistence](Database-Layer-Drizzle-Schema-and-Persistence)
- [Authentication and Sessions](Authentication-and-Sessions)
- [Admin, Dev Control and MCP Interfaces](Admin-Dev-Control-and-MCP-Interfaces)

---

### Backend Topology and Subsystems

The following diagram maps high-level backend architecture domains to their concrete code entities (`server/routers.ts`, `drizzle/schema.ts`, `server/_core/sdk.ts`, `server/db.ts`).

```mermaid
graph TD
    Client["Client Request / WebSocket"] --> Express["Express & tRPC Server\nserver/routers.ts"]
    Express --> SDK["Authentication SDK\nserver/_core/sdk.ts"]
    Express --> DB["Drizzle Persistence Layer\nserver/db.ts"]
    DB --> Schema["Database Schema\ndrizzle/schema.ts"]
    SDK --> Auth["Native & OAuth Auth\nserver/_core/sdk.ts"]
    
    sub: "Code Entity Space"
    classDef code font-family:monospace;
    class Express,SDK,DB,Schema code
```
*Diagram 1: Backend System Topology mapping system responsibilities to code entities.*

**Sources:**
- `server/routers.ts:1-98`
- `server/_core/sdk.ts:1-110`
- `server/db.ts:1-25`
- `drizzle/schema.ts:1-50`

---

## 2.1. Server Bootstrap, tRPC Routers and Context

The backend is initialized via the core server modules located in `server/_core/`. The entry point configures Express middleware, integrates Vite for development HMR, and mounts the unified `appRouter` hierarchy defined in `server/routers.ts`. Client requests pass through tRPC procedure wrappers where request context is established, evaluating session tokens or native authorization headers.

For deep architectural details, see [Server Bootstrap, tRPC Routers and Context](Server-Bootstrap-tRPC-Routers-and-Context).

**Sources:**
- `server/routers.ts:13-18`
- `server/_core/sdk.ts:99-110`

---

## 2.2. Database Layer: Drizzle Schema and Persistence

Persistence is managed using Drizzle ORM communicating with MariaDB. Database definitions are centralized in `drizzle/schema.ts`, covering users, local credentials, gateway sessions, zone tickets, player profiles, and game states. Schema evolution is tracked via a structured migration journal (`drizzle/meta/_journal.json`), ensuring atomic migrations across releases and maintaining referential integrity for transactions and inventory state hashes.

For schema definitions and transaction patterns, see [Database Layer: Drizzle Schema and Persistence](Database-Layer-Drizzle-Schema-and-Persistence).

**Sources:**
- `drizzle/schema.ts:1-51`
- `drizzle/meta/_journal.json:1-12`
- `server/db.ts:1-25`

---

## 2.3. Authentication and Sessions

The server handles multiple authentication pathways, including local password authentication (`localCredentials`), native access tokens (`authenticateNativeAuthAccess`), and external OIDC integrations. Short-lived zone connection tickets (`zoneConnectionTickets`) govern entry into authoritative zone runtimes, while admin MCP surfaces authenticate via dedicated bearer tokens and protocol permissions.

For complete authentication mechanisms and session lifecycles, see [Authentication and Sessions](Authentication-and-Sessions).

**Sources:**
- `drizzle/schema.ts:27-84`
- `server/_core/sdk.ts:80-110`
- `server/routers.ts:26-27`

---

## 2.4. Admin, Dev Control and MCP Interfaces

Administrative control and automated agent integration rely on Model Context Protocol (MCP) endpoints, dev control channels, and the Game Development Studio runtime (`server/gameDevelopmentStudioRuntime.ts`). These interfaces permit secure asset inspection, live developer authoring proposals, and LLM-driven bridge command execution under strict administrative gating.

For authoring tools and MCP protocol specifics, see [Admin, Dev Control and MCP Interfaces](Admin-Dev-Control-and-MCP-Interfaces).

**Sources:**
- `server/gameDevelopmentStudioRuntime.ts:18-42`
- `server/routers.ts:27-30`

---

### Request Authentication and Routing Flow

```mermaid
sequenceDiagram
    participant Client as "Web / Native Client"
    participant Router as "tRPC appRouter\nserver/routers.ts"
    participant SDK as "SDKServer\nserver/_core/sdk.ts"
    participant DB as "Database\ndrizzle/schema.ts"

    Client->>Router: "HTTP / tRPC Procedure Call"
    Router->>SDK: "authenticateRequest(request)"
    SDK->>DB: "Verify User & Session State"
    DB-->>SDK: "User Profile / Credential"
    SDK-->>Router: "Validated User Context"
    Router-->>Client: "Authoritative Response"
```
*Diagram 2: Request authentication and routing execution flow.*

**Sources:**
- `server/routers.ts:13-15`
- `server/_core/sdk.ts:99-110`
- `drizzle/schema.ts:9-38`

---
