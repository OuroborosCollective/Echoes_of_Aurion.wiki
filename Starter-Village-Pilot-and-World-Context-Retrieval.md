# Starter Village Pilot and World Context Retrieval

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/starter-village-pilot.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/starter-village-pilot.yml)
- [client/src/xaurion/components/PublicCharacterPicker.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/PublicCharacterPicker.test.tsx)
- [client/src/xaurion/components/PublicCharacterPicker.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/PublicCharacterPicker.tsx)
- [e2e/aim292.npcMemory.spec.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/aim292.npcMemory.spec.ts)
- [e2e/starterVillagePilot.spec.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/starterVillagePilot.spec.ts)
- [scripts/seed-starter-village-public-character.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/seed-starter-village-public-character.ts)
- [server/starterVillagePilotHttp.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/starterVillagePilotHttp.test.ts)
- [server/structureObservationRuntime.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/structureObservationRuntime.test.ts)
- [server/structureObservationRuntime.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/structureObservationRuntime.ts)
- [server/wasdNpcCapsule.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/wasdNpcCapsule.ts)

</details>



## Purpose and Scope

This page documents the technical implementation of the Starter Village Pilot content slice, public player character binding, and deterministic world context retrieval within *Echoes of Aurion*. The Starter Village pilot provides an isolated, verified validation boundary—anchored at the `observatory_threshold` zone—combining client-side character selection (`PublicCharacterPicker`), server-authoritative zone progression, structure observation parsing, and NPC semantic memory evaluation.

Sources:
- `.github/workflows/starter-village-pilot.yml:1-140`
- `e2e/starterVillagePilot.spec.ts:1-148`

---

## 1. Starter Village Pilot Infrastructure and Evidence Validation

The Starter Village pilot runs as an isolated CI/CD and E2E validation slice configured in `.github/workflows/starter-village-pilot.yml`. It spins up an isolated MariaDB service, applies schema migrations, ingests canonical GLB assets, and executes Playwright browser journeys alongside HTTP integration tests.

The HTTP test harness (`server/starterVillagePilotHttp.test.ts`) coordinates RPC authentication, zone ticket issuance (`gameplay.issueZoneTicket`), and WebSocket frame processing against the `/v1/ws` gateway.

```mermaid
graph TD
    subgraph "CI Environment"
      Workflow[".github/workflows/starter-village-pilot.yml"] --> MariaDB["MariaDB Isolated DB"]
      MariaDB --> Migrations["pnpm exec drizzle-kit migrate"]
    end
    subgraph "Execution Layer"
      Migrations --> Seed["scripts/seed-starter-village-public-character.ts"]
      Seed --> E2E["e2e/starterVillagePilot.spec.ts"]
      Seed --> HttpTest["server/starterVillagePilotHttp.test.ts"]
    end
    subgraph "Target Components"
      HttpTest --> ZoneTicket["gameplay.issueZoneTicket"]
      ZoneTicket --> WSGateway["/v1/ws Gateway"]
    end

    classDef default stroke:#000,fill:#fff;
```
*Diagram 1: Natural Language Space to Code Entity Space mapping for the Starter Village Pilot workflow and execution pipeline.*

Sources:
- `.github/workflows/starter-village-pilot.yml:83-135`
- `server/starterVillagePilotHttp.test.ts:1-75`
- `scripts/seed-starter-village-public-character.ts:1-48`

---

## 2. Public Character Picker and Server Binding Flow

The public character selection flow guarantees that a newly registered user binds their account to an immutable, server-approved GLB avatar model before entering the 3D open world runtime.

Client-side rendering and state management are handled by `PublicCharacterPicker` (`client/src/xaurion/components/PublicCharacterPicker.tsx`), which fetches available models from `/api/game/public-player-characters` and submits selections via POST to `/api/game/public-player-characters/select`.

```mermaid
sequenceDiagram
    participant UI as "PublicCharacterPicker.tsx"
    participant API as "/api/game/public-player-characters"
    participant Sel as "/api/game/public-player-characters/select"
    participant Store as "GlbImportStore"

    UI->>API: GET catalog request
    API->>Store: catalog()
    Store-->>API: return entries, selected, immutable
    API-->>UI: PublicCharacterCatalogResponse
    Note over UI: User selects candidate assetId
    UI->>Sel: POST { assetId }
    Sel->>Store: bind / verify persistence
    Store-->>Sel: confirmed PublicCharacterSelection
    Sel-->>UI: 200 OK + selection readback
    Note over UI: Gates released#59; Open World entry allowed
```
*Diagram 2: Sequence of RPC and REST calls between the character picker client component and the server-side catalog persistence layer.*

Unit tests for the picker (`client/src/xaurion/components/PublicCharacterPicker.test.tsx`) verify loading states, empty catalog rendering, and server binding response confirmations.

Sources:
- `client/src/xaurion/components/PublicCharacterPicker.tsx:24-91`
- `client/src/xaurion/components/PublicCharacterPicker.test.tsx:27-114`
- `scripts/seed-starter-village-public-character.ts:10-63`

---

## 3. World Context Retrieval and Structure Observation Runtime

World context retrieval combines deterministic terrain compilation, chunk delta streaming, and grammar-based structure observations. Managed by `StructureObservationRuntime` (`server/structureObservationRuntime.ts`), observations guarantee that clients and NPCs perceive world structures through verified causal roots.

The runtime verifies chunk receipts from `worldCausalRootService`, parses confirmed world chunk deltas (`structure_placed` and `structure_removed`), and builds deterministic materialization footprints.

```typescript
// Core interface from server/structureObservationRuntime.ts
export function structureObservationIdentity(input: {
  request: StructureObservationRequest;
  confirmedChunk: ConfirmedChunkReadback;
}): StructureObservationIdentity {
  // Binds observation identity to confirmed causal state hashes and revision proofs
}
```

Tests in `server/structureObservationRuntime.test.ts` validate byte-identical reconstructions across cache evictions and ensure observation identity changes when causal roots or grammar versions update.

Sources:
- `server/structureObservationRuntime.ts:44-63`
- `server/structureObservationRuntime.test.ts:69-128`

---

## 4. NPC Semantic Memory and Verification Harnesses

Within the Starter Village pilot, non-player characters (NPCs) maintain semantic memory graphs and action queues. E2E suites such as `e2e/aim292.npcMemory.spec.ts` verify multi-memory readmodels (`decodeOwnedNpcMultiMemory`), action history readbacks, and semantic graph node projections across multiple viewports (phone, tablet, desktop).

NPC modules are encapsulated in `server/wasdNpcCapsule.ts`, which re-exports native Aurion NPC contracts from `server/aurion/npc/`.

Sources:
- `e2e/aim292.npcMemory.spec.ts:1-68`
- `server/wasdNpcCapsule.ts:1-5`

---
