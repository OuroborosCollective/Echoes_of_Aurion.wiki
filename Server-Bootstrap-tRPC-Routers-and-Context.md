# Server Bootstrap, tRPC Routers and Context

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.Jules/bolt.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.Jules/bolt.md)
- [client/index.html](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/index.html)
- [client/public/.well-known/assetlinks.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/public/.well-known/assetlinks.json)
- [client/src/index.css](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/index.css)
- [drizzle/meta/_journal.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/meta/_journal.json)
- [drizzle/schema.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/schema.ts)
- [server/_core/context.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/context.ts)
- [server/_core/nativeAuthHttpError.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/nativeAuthHttpError.test.ts)
- [server/_core/nativeAuthHttpError.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/nativeAuthHttpError.ts)
- [server/_core/sdk.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/sdk.ts)
- [server/_core/sdkNativeAuth.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/sdkNativeAuth.test.ts)
- [server/_core/vite.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/vite.ts)
- [server/aim265SpatialCalculation.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim265SpatialCalculation.test.ts)
- [server/androidAssetLinks.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/androidAssetLinks.test.ts)
- [server/androidAssetLinks.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/androidAssetLinks.ts)
- [server/confirmedEquipmentVisualRoutes.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/confirmedEquipmentVisualRoutes.ts)
- [server/db.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/db.ts)
- [server/gameDevelopmentStudioRuntime.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/gameDevelopmentStudioRuntime.ts)
- [server/routers.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routers.ts)
- [server/worldEpochReaction.e2e.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldEpochReaction.e2e.test.ts)

</details>



This page details the backend server bootstrap process, Express middleware configuration, Vite development integration, request context building, SDK authentication mechanisms, and the tRPC `appRouter` hierarchy within the Echoes of Aurion backend architecture.

---

## Core Bootstrap and Express Server (`server/_core`)

The backend service initializes via an Express application instance configured to handle static file serving, Vite hot-module replacement (HMR) middleware in development, security headers, and tRPC API endpoints. 

In development mode, `setupVite` mounts the Vite middleware onto the Express application, injecting HMR clients and handling custom `index.html` transformations [`[server/_core/vite.ts:8-40](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/vite.ts#L8-L40)`]. In production, `serveStatic` serves pre-built client artifacts from the distribution directory [`[server/_core/vite.ts:67-85](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/vite.ts#L67-L85)`].

```mermaid
---
title: "Bootstrap and Request Entry Pipeline"
---
graph TD
    A["Node.js Entry"] --> B["Express App Initialization"]
    B --> C["setupVite(app, server)"]
    B --> D["serveStatic(app)"]
    C --> E["vite.middlewares"]
    D --> F["express.static(distPath)"]
    E --> G["tRPC /api/trpc Endpoint"]
    F --> G
```
*Sources: `[server/_core/vite.ts:1-85](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/vite.ts#L1-L85)`*

---

## Context Creation and SDK Authentication (`server/_core/context.ts` & `server/_core/sdk.ts`)

The request context bridges incoming HTTP requests with tRPC procedures by executing authentication verification via `SDKServer`. 

`SDKServer` manages two distinct bearer token paths:
1. **Native Access Tokens**: Validated against the database via `authenticateNativeAuthAccess` [`[server/_core/sdk.ts:80-90](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/sdk.ts#L80-L90)`, `[server/_core/sdkNativeAuth.test.ts:35-55](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/sdkNativeAuth.test.ts#L35-L55)`].
2. **Preview/Browser JWTs**: Verified using session signing secrets and cookie parsers [`[server/_core/sdk.ts:166-212](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/sdk.ts#L166-L212)`].

```mermaid
---
title: "SDK Request Authentication Flow"
---
graph TD
    Req["Incoming HTTP Request"] --> SDK["SDKServer.authenticateRequest()"]
    SDK --> CheckBearer{"Has Bearer Token?"}
    CheckBearer -->|Native Token| Native["authenticateNativeAccess()"]
    CheckBearer -->|JWT / Cookie| Session["verifySession()"]
    Native --> DBUser["db.getUserById()"]
    Session --> DBUser
    DBUser --> Ctx["Resolved User Object -> tRPC Context"]
```
*Sources: `[server/_core/sdk.ts:103-212](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/sdk.ts#L103-L212)`, `[server/_core/sdkNativeAuth.test.ts:34-105](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/_core/sdkNativeAuth.test.ts#L34-L105)`*

---

## tRPC Router Hierarchy (`server/routers.ts`)

The root `appRouter` is constructed using tRPC procedure builders (`publicProcedure`, `protectedProcedure`, `adminProcedure`) defined in `server/_core/trpc.ts` and aggregated in `server/routers.ts` [`[server/routers.ts:12-98](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routers.ts#L12-L98)`]. 

It merges core game mutations, inventory transactions, and modular domain sub-routers:
- `aurionQuestRouter` [`[server/routers.ts:73-73](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routers.ts#L73-L73)`]
- `aurionAuthoringRouter` [`[server/routers.ts:74-74](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routers.ts#L74-L74)`]
- `aurionContextRouter` [`[server/routers.ts:75-75](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routers.ts#L75-L75)`]
- `causalityRouter` [`[server/routers.ts:76-76](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routers.ts#L76-L76)`]
- `sessionLogRouter` [`[server/routers.ts:77-77](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routers.ts#L77-L77)`]
- `civilizationHistoryRouter` [`[server/routers.ts:60-60](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routers.ts#L60-L60)`]
- `investigationJournalRouter` [`[server/routers.ts:61-61](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routers.ts#L61-L61)`]

```mermaid
---
title: "tRPC appRouter Sub-System Hierarchy"
---
graph TD
    Root["appRouter (routers.ts)"] --> Auth["Auth & Profiles"]
    Root --> Inv["Inventory & Manipulation"]
    Root --> Quests["aurionQuestRouter"]
    Root --> Authoring["aurionAuthoringRouter"]
    Root --> Context["aurionContextRouter"]
    Root --> Causality["causalityRouter"]
    Root --> Civ["civilizationHistoryRouter"]
    Root --> Journal["investigationJournalRouter"]
    Root --> Logs["sessionLogRouter"]
```
*Sources: `[server/routers.ts:1-98](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/routers.ts#L1-L98)`*

---
