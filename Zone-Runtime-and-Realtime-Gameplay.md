# Zone Runtime and Realtime Gameplay

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.jules/bolt.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.jules/bolt.md)
- [client/src/lib/zoneMovement.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/lib/zoneMovement.test.ts)
- [client/src/lib/zoneMovement.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/lib/zoneMovement.ts)
- [client/src/xaurion/integration/combatPresentation.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/combatPresentation.test.ts)
- [server/openWorldTerrainParity.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/openWorldTerrainParity.test.ts)
- [server/zoneGateway.e2e.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneGateway.e2e.test.ts)
- [server/zoneGateway.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneGateway.ts)
- [server/zoneMobRuntime.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneMobRuntime.ts)
- [server/zoneProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneProtocol.test.ts)
- [server/zoneProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneProtocol.ts)
- [server/zoneRuntime.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneRuntime.test.ts)
- [server/zoneRuntime.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneRuntime.ts)
- [shared/aurionCausalTickContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCausalTickContract.ts)
- [shared/aurionZoneIntentContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionZoneIntentContract.ts)
- [shared/zoneCombatContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/zoneCombatContract.ts)

</details>



The Zone Runtime and Realtime Gameplay subsystem implements the server-authoritative 10Hz simulation loop, the WebSocket gateway for client connections, and the deterministic contracts governing player movement, combat resolution, and spatial collision under the Aurion Single Authority model. All gameplay state transitions occur exclusively on the server; clients act solely as projective renderers of authoritative snapshots (`[client/src/lib/zoneMovement.ts:19-20]`).

For details on individual sub-topics, see the child pages:
- [Zone Gateway and Wire Protocol](Zone-Gateway-and-Wire-Protocol)
- [Combat, Skills and Encounters](Combat-Skills-and-Encounters)
- [World Chunks, Terrain and Collision](World-Chunks-Terrain-and-Collision)
- [Inventory, Items, Equipment and Economy](Inventory-Items-Equipment-and-Economy)

---

## 1. Authoritative Simulation and Tick Architecture

The core simulation engine is hosted within `AuthoritativeMovementZone` (`[server/zoneRuntime.ts:141-148](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneRuntime.ts#L141-L148)`), which executes a deterministic 10Hz tick loop (`[server/zoneGateway.ts:36-43](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneGateway.ts#L36-L43)`). Network handlers receive client inputs and enqueue them as operational intents (`[shared/aurionZoneIntentContract.ts:88-97](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionZoneIntentContract.ts#L88-L97)`). Canonical mutation, physics integration, combat resolution, and evidence recording occur strictly within the synchronous tick boundary.

```mermaid
graph TD
    subgraph subcode ["Code Entity Space"]
    Gateway["registerZoneGateway() \n server/zoneGateway.ts"] --> Zone["AuthoritativeMovementZone \n server/zoneRuntime.ts"]
    Zone --> MobRt["ZoneMobRuntime \n server/zoneMobRuntime.ts"]
    Zone --> ResRt["ZoneResourceRuntime \n server/zoneResourceRuntime.ts"]
    Zone --> Collision["worldNatureCollision \n server/worldNatureCollision.ts"]
    Zone --> Recorder["AurionTickRecorder \n server/causality/tickRecorder.ts"]
    Recorder --> Persistence["globalCausalPersistence \n server/causality/persistence.ts"]
    end
```
*Figure 1: Zone simulation component relationships bridging runtime entry points to persistence modules.*

Sources: `[server/zoneGateway.ts:33-43](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneGateway.ts#L33-L43)`, `[server/zoneRuntime.ts:141-148](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneRuntime.ts#L141-L148)`, `[server/zoneMobRuntime.ts:41-43](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneMobRuntime.ts#L41-L43)`, `[server/zoneRuntime.ts:30-31](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneRuntime.ts#L30-L31)`

---

## 2. Gateway, Wire Protocol and Intent Pipeline

Client-server communication for live gameplay occurs over WebSocket connections upgraded at `/v1/ws` (`[server/zoneGateway.ts:44-44](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneGateway.ts#L44-L44)`). Connection authorization requires a cryptographically verified ticket consumed via `consumeZoneConnectionTicket` (`[server/zoneGateway.ts:57-57](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneGateway.ts#L57-L57)`). Incoming messages—including movement intents (`[server/zoneProtocol.ts:17-18](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneProtocol.ts#L17-L18)`), basic attacks (`[server/zoneProtocol.ts:19-20](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneProtocol.ts#L19-L20)`), and skill executions (`[server/zoneProtocol.ts:21-22](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneProtocol.ts#L21-L22)`)—are validated, sequenced, and transformed into canonical zone intents (`[shared/aurionZoneIntentContract.ts:88-97](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionZoneIntentContract.ts#L88-L97)`).

```mermaid
graph TD
    Client["ZoneMovementClient \n client/src/lib/zoneMovement.ts"] -->|"WS /v1/ws"| Gateway["registerZoneGateway \n server/zoneGateway.ts"]
    Gateway --> Ticket["consumeZoneConnectionTicket \n server/db.ts"]
    Gateway --> Zone["AuthoritativeMovementZone \n server/zoneRuntime.ts"]
    Zone --> Parse["parseZoneMove() / parseZoneAttack() \n server/zoneProtocol.ts"]
    Parse --> Intent["sanitizeIntentForHash() \n shared/aurionZoneIntentContract.ts"]
```
*Figure 2: Realtime message and intent pipeline mapping WebSocket ingress to canonical intent sanitization.*

Sources: `[client/src/lib/zoneMovement.ts:20-30](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/lib/zoneMovement.ts#L20-L30)`, `[server/zoneGateway.ts:44-57](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneGateway.ts#L44-L57)`, `[server/zoneProtocol.ts:31-34](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneProtocol.ts#L31-L34)`, `[shared/aurionZoneIntentContract.ts:117-119](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionZoneIntentContract.ts#L117-L119)`

For full wire protocol specifications, sequence enforcement, rate limits, and snapshot leases, see [Zone Gateway and Wire Protocol](Zone-Gateway-and-Wire-Protocol).

---

## 3. Combat, Skills and Encounters

Combat execution combines player combat profiles (`[server/zoneRuntime.ts:56-56](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneRuntime.ts#L56-L56)`), weapon tracking, skill cooldown mappings, and autonomous mob finite state machines (`[server/zoneMobRuntime.ts:41-77](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneMobRuntime.ts#L41-L77)`). The server evaluates attack ranges, line-of-sight, and deterministic damage deltas (`[server/wasdCombatDeltaProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/wasdCombatDeltaProtocol.ts)`), broadcasting confirmed combat events (`[shared/zoneCombatContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/zoneCombatContract.ts)`) to all connected peers in the zone.

For combat state machines, skill compilation, encounter seeding, and loot distribution rules, see [Combat, Skills and Encounters](Combat-Skills-and-Encounters).

---

## 4. World Chunks, Terrain and Collision

Spatial placement is constrained by the deterministic terrain pipeline and nature collision engine (`[server/worldNatureCollision.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/worldNatureCollision.ts)`). Movement intents are integrated using conserved fixed-point steps (`[server/zoneRuntime.ts:101-104](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneRuntime.ts#L101-L104)`) that pin entities against valid colliders while allowing autonomous world state progression.

For chunk streaming protocols, spatial exploration memory, and world slice definitions, see [World Chunks, Terrain and Collision](World-Chunks-Terrain-and-Collision).

---

## 5. Inventory, Items, Equipment and Economy

Server-authoritative state also governs the inventory transaction kernel, equipment fit and skinning rules, crafting professions, and the economic ledger. All inventory modifications enforce strict invariants to prevent duplication or unauthorized state drift.

For transaction serialization, capability graphs, and banking protocols, see [Inventory, Items, Equipment and Economy](Inventory-Items-Equipment-and-Economy).

---
