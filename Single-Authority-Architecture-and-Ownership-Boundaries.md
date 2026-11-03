# Single Authority Architecture and Ownership Boundaries

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [ARCHITECTURE_OWNERSHIP.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/ARCHITECTURE_OWNERSHIP.md)
- [CONTRIBUTING.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/CONTRIBUTING.md)
- [COPYRIGHT.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/COPYRIGHT.md)
- [LICENSE.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/LICENSE.md)
- [NOTICE.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/NOTICE.md)
- [TRADEMARKS.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/TRADEMARKS.md)
- [client/src/pages/Account.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Account.tsx)
- [client/src/pages/Operations.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Operations.tsx)
- [docs/AURION_LOCAL_TEST_PACK.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/AURION_LOCAL_TEST_PACK.md)
- [docs/migrations/CURRENT_SOURCE_PROVENANCE.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/CURRENT_SOURCE_PROVENANCE.md)
- [drizzle/0026_aurion_faction_questline_state.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0026_aurion_faction_questline_state.sql)
- [server/aurionFactionQuestlineProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionFactionQuestlineProtocol.test.ts)
- [server/aurionFactionQuestlineProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionFactionQuestlineProtocol.ts)
- [server/aurionQuestlineProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionQuestlineProtocol.test.ts)
- [server/aurionQuestlineProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionQuestlineProtocol.ts)
- [server/aurionRegionCatalog.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionRegionCatalog.ts)
- [server/aurionRegionProgressionProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionRegionProgressionProtocol.ts)
- [server/aurionSingleAuthorityArchitecture.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionSingleAuthorityArchitecture.test.ts)
- [server/aurionWebsiteOwnershipBoundary.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionWebsiteOwnershipBoundary.test.ts)
- [server/ax1CombatAuthority.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/ax1CombatAuthority.test.ts)
- [server/blocker3Compliance.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/blocker3Compliance.test.ts)

</details>



## Purpose and Scope

This page establishes the architectural contract for *Echoes of Aurion*, detailing the **Aurion Single Authority** principle. Under this model, all gameplay truth, rule enforcement, simulation state, and persistence operations reside exclusively on the server runtime backed by MariaDB [ARCHITECTURE_OWNERSHIP.md:5-25](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/ARCHITECTURE_OWNERSHIP.md#L5-L25). Clients (whether the web-based React/Three.js frontend or the Godot mobile client) are strictly projective; they collect inputs, render validated world states, and display read-only projections, but never generate authoritative gameplay truth [ARCHITECTURE_OWNERSHIP.md:77-80](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/ARCHITECTURE_OWNERSHIP.md#L77-L80). Furthermore, this page documents the ownership boundaries, the treatment of legacy repositories as historical provenance, and the automated compliance tests that enforce these constraints [server/aurionSingleAuthorityArchitecture.test.ts:1-117](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionSingleAuthorityArchitecture.test.ts#L1-L117).

---

## The "Aurion Single Authority" Principle

The core architectural invariant of the system is that **Echoes of Aurion** is the sole authority and truth source for all game systems [ARCHITECTURE_OWNERSHIP.md:5-7](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/ARCHITECTURE_OWNERSHIP.md#L5-L7). 

### Key Invariants
1. **Server-Authoritative Simulation**: All state transitions for movement, combat, quests, inventory manipulation, crafting, and NPC life cycles occur within the authoritative server runtime.
2. **Receipt-Driven Persistence**: Every state transition generates a causal receipt or action receipt persisted to MariaDB, ensuring full auditability and determinism [ARCHITECTURE_OWNERSHIP.md:36-40](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/ARCHITECTURE_OWNERSHIP.md#L36-L40).
3. **Fail-Closed Boundaries**: Any unauthorized client action, direct database mutation, or attempt to bypass the server validation pipeline is rejected by the server routers and compliance guards.

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Player Action / Intent"]
        B["Aurion Validation Rules"]
        C["Server State Transition"]
        D["Causal Receipt Generation"]
        E["MariaDB Persistence"]
        F["Client Projection"]
    end

    subgraph "Code Entity Space"
        A1["Client UI / Input Handler"] -->|"trpc mutation / ws intent"| B1["server/routers.ts"]
        B1 --> C1["server/causality/persistence.ts"]
        C1 --> D1["shared/aurionCausalTickContract.ts"]
        D1 --> E1["drizzle/aurionCausalitySchema.ts"]
        E1 --> F1["client/src/xaurion/integration/AurionOpenWorldRuntime.tsx"]
    end

```

Sources: ARCHITECTURE_OWNERSHIP.md:28-44, server/aurionSingleAuthorityArchitecture.test.ts:52-76

Sources: `ARCHITECTURE_OWNERSHIP.md` [28-44](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/28-44), `server/aurionSingleAuthorityArchitecture.test.ts` [52-76](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/52-76)

---

## Ownership Boundaries and Compliance Tests

To prevent architectural drift, the codebase enforces strict boundaries between game authority, account portals, and social overlays. These boundaries are verified programmatically via test suites such as `server/aurionWebsiteOwnershipBoundary.test.ts` [server/aurionWebsiteOwnershipBoundary.test.ts:11-88](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionWebsiteOwnershipBoundary.test.ts#L11-L88).

### Surface Mutation Matrix

| Surface / Route | Permitted Operations | Forbidden Operations | Code Reference |
| :--- | :--- | :--- | :--- |
| **Landing (`/`)** | Static read, marketing display | Gameplay mutations, game runtime loop | `client/src/pages/Home.tsx` [server/aurionWebsiteOwnershipBoundary.test.ts:13-21](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionWebsiteOwnershipBoundary.test.ts#L13-L21) |
| **Game Play (`/play`)** | Full authoritative 3D session, Open World runtime | Direct local gameplay rule calculation | `client/src/App.tsx` [server/aurionWebsiteOwnershipBoundary.test.ts:23-25](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionWebsiteOwnershipBoundary.test.ts#L23-L25) |
| **Community Overlay** | Chat messages, forum posts, thread replies | Gameplay, crafting, market, or guild mutations | `client/src/components/CommunityOverlay.tsx` [server/aurionWebsiteOwnershipBoundary.test.ts:27-42](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionWebsiteOwnershipBoundary.test.ts#L27-L42) |
| **Account (`/account`)** | Read-only player UI projections, public character picker | Inventory equipping, quest completion, combat actions | `client/src/pages/Account.tsx` [server/aurionWebsiteOwnershipBoundary.test.ts:44-78](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionWebsiteOwnershipBoundary.test.ts#L44-L78) |

```mermaid
graph TD
    subgraph "Natural Language Space"
        Router["Client Application Router"]
        Play["Play Runtime Route"]
        Community["Community Overlay"]
        Account["Account Portal"]
    end

    subgraph "Code Entity Space"
        Router -->|"path=/play"| PlayCode["client/src/xaurion/integration/AurionOpenWorldRuntime.tsx"]
        Router -->|"path=/community"| CommCode["client/src/components/CommunityOverlay.tsx"]
        Router -->|"path=/account"| AccCode["client/src/pages/Account.tsx"]

        CommCode -->|"allowed mutations"| CommAPI["community.chat.send / community.forum.*"]
        AccCode -->|"allowed queries only"| AccAPI["trpc.player.ui.useQuery / trpc.crafting.read.useQuery"]
        AccCode -->|"forbidden check"| AccBlock["No gameplay mutations permitted"]
    end

```

Sources: server/aurionWebsiteOwnershipBoundary.test.ts:11-88, client/src/pages/Account.tsx:11-35

Sources: `server/aurionWebsiteOwnershipBoundary.test.ts` [11-88](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/11-88), `client/src/pages/Account.tsx` [11-35](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/11-35)

---

## Legacy Provenance vs. Runtime Authority

Historically, portions of the codebase derive architectural patterns, initial data catalogs, or algorithmic foundations from legacy systems designated as `AX1` and `WASD` [docs/migrations/CURRENT_SOURCE_PROVENANCE.md:5-20](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/migrations/CURRENT_SOURCE_PROVENANCE.md#L5-L20). The architecture explicitly demarcates these sources:

- **Legacy Repositories are Provenance Only**: Modules carrying `ax1` or `wasd` prefixes or provenance tags do not possess live runtime authority [ARCHITECTURE_OWNERSHIP.md:9-10](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/ARCHITECTURE_OWNERSHIP.md#L9-L10). Once code is merged into `Echoes_of_Aurion`, it is governed exclusively by Aurion test suites, schema migrations, and receipt contracts [server/aurionSingleAuthorityArchitecture.test.ts:26-36](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionSingleAuthorityArchitecture.test.ts#L26-L36).
- **No External Reducers**: The server never depends on external legacy services or unmanaged clients to resolve game state [CONTRIBUTING.md:5-8](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/CONTRIBUTING.md#L5-L8).

Sources: `ARCHITECTURE_OWNERSHIP.md` [5-25](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/5-25), `docs/migrations/CURRENT_SOURCE_PROVENANCE.md` [5-36](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/5-36), `server/aurionSingleAuthorityArchitecture.test.ts` [26-36](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/26-36)

---

## Licensing, Compliance, and Local Test Packs

To maintain legal and technical integrity, the project includes strict compliance validators:

1. **Licensing Boundary**: The repository is distributed under strict non-commercial terms (Ouroboros Collective / Thomas Markgraf), explicitly rejecting permissive open-source licenses for commercial hosting without a license [server/aurionSingleAuthorityArchitecture.test.ts:90-101](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionSingleAuthorityArchitecture.test.ts#L90-L101) (`LICENSE.md` [1-35](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/1-35), `NOTICE.md` [1-25](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/1-25)).
2. **Blocker Compliance Tests**: Migration chains (such as migration `0049_aurion_causal_receipt_v2` and subsequent waves up to `0075`) are locked and verified via regression scripts like `server/blocker3Compliance.test.ts` [server/blocker3Compliance.test.ts:8-38](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/blocker3Compliance.test.ts#L8-L38).
3. **Local Test Packs**: The `Aurion Local Test Pack` (`docs/AURION_LOCAL_TEST_PACK.md`) provides an offline-friendly, schema-only MariaDB validation workspace (`aurion_local_classless_test`) containing no production data or credentials [docs/AURION_LOCAL_TEST_PACK.md:1-27](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/AURION_LOCAL_TEST_PACK.md#L1-L27).

Sources: `server/aurionSingleAuthorityArchitecture.test.ts` [90-101](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/90-101), `server/blocker3Compliance.test.ts` [8-38](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/8-38), `docs/AURION_LOCAL_TEST_PACK.md` [1-28](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/1-28)

---
