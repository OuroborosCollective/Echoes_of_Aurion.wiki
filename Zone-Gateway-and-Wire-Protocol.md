# Zone Gateway and Wire Protocol

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.jules/bolt.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.jules/bolt.md)
- [client/src/lib/zoneMovement.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/lib/zoneMovement.test.ts)
- [client/src/lib/zoneMovement.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/lib/zoneMovement.ts)
- [client/src/xaurion/integration/combatPresentation.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/combatPresentation.test.ts)
- [godot-client/net/zone_codec.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/zone_codec.gd)
- [godot-client/net/zone_socket.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/zone_socket.gd)
- [godot-client/projection/entity_registry.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/projection/entity_registry.gd)
- [godot-client/projection/entity_registry.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/projection/entity_registry.gd.uid)
- [godot-client/projection/snapshot_interpolator.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/projection/snapshot_interpolator.gd.uid)
- [godot-client/projection/zone_state.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/projection/zone_state.gd)
- [godot-client/projection/zone_state.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/projection/zone_state.gd.uid)
- [godot-client/tests/integration/test_zone_socket.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/integration/test_zone_socket.gd)
- [godot-client/tests/test_zone_entities.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_zone_entities.gd)
- [server/aurionProductionGameplayPersistenceMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionGameplayPersistenceMariaDb.test.ts)
- [server/aurionProductionGameplaySession.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionGameplaySession.test.ts)
- [server/aurionProductionProbeZone.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionProbeZone.test.ts)
- [server/aurionProductionProbeZone.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionProductionProbeZone.ts)
- [server/openWorldTerrainParity.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/openWorldTerrainParity.test.ts)
- [server/zoneGateway.e2e.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneGateway.e2e.test.ts)
- [server/zoneGateway.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneGateway.ts)
- [server/zoneGatewayPresence.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneGatewayPresence.test.ts)
- [server/zoneMobRuntime.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneMobRuntime.ts)
- [server/zoneProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneProtocol.test.ts)
- [server/zoneProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneProtocol.ts)
- [server/zoneRuntime.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneRuntime.test.ts)
- [server/zoneRuntime.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneRuntime.ts)
- [shared/aurionCausalTickContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCausalTickContract.ts)
- [shared/aurionZoneIntentContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionZoneIntentContract.ts)
- [shared/zoneCombatContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/zoneCombatContract.ts)

</details>



## Purpose and Scope
This document specifies the technical architecture of the Aurion zone gateway and real-time wire protocol. It covers the WebSocket upgrade process at `/v1/ws`, connection ticket verification, client intent parsing and ordering, message rate limits, authoritative 10Hz zone snapshots, and presence lease management. All gameplay truth is enforced server-side via deterministic single-authority simulation loops.

Sources:
- `server/zoneGateway.ts` [server/zoneGateway.ts:1-71](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneGateway.ts#L1-L71)
- `server/zoneProtocol.ts` [server/zoneProtocol.ts:1-36](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneProtocol.ts#L1-L36)
- `server/zoneRuntime.ts` [server/zoneRuntime.ts:1-154](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneRuntime.ts#L1-L154)

---

## 1. WebSocket Upgrade and Connection Handshake (`/v1/ws`)
The entry point for all real-time zone gameplay is the HTTP upgrade handler mounted at `/v1/ws`. When a client initiates a connection, the server validates the request origin against allowed host policies using `isAllowedZoneOrigin`. If the origin validation fails, the connection is immediately destroyed with a `403 Forbidden` response.

Upon successful upgrade via `WebSocketServer`, the connection enters an unauthenticated grace period bounded by `HELLO_TIMEOUT_MS` (5,000ms). The client must transmit a valid `hello` message containing an authenticated zone connection ticket and the correct `ZONE_PROTOCOL_VERSION`. If the protocol version does not match, the server emits a `PROTOCOL_VERSION_UNSUPPORTED` rejection code and schedules a policy violation close frame.

```mermaid
graph TD
    Client["Client WebSocket Client"] -->|HTTPRequest /v1/ws| ServerGateway["registerZoneGateway server/zoneGateway.ts"]
    ServerGateway -->|isAllowedZoneOrigin| OriginCheck{Origin Valid?}
    OriginCheck -->|No| Destroy["socket.destroy() 403"]
    OriginCheck -->|Yes| Upgrade["wss.handleUpgrade()"]
    Upgrade -->|Connection Event| Timer["Start HELLO_TIMEOUT_MS 5000ms"]
    Timer -->|Receive Message| ParseHello{"parseZoneHello()"}
    ParseHello -->|Invalid / Timeout| CloseViolation["closePolicyViolation() 1008"]
    ParseHello -->|Valid Hello| ConsumeTicket["consumeTicket() ZoneTicketConsumer"]
    ConsumeTrust{Ticket Valid?} -->|No| CloseViolation
    ConsumeTrust -->|Yes| GetRecover["registry.getOrRecover()"]
    GetRecover -->|Zone Instance| ZoneJoin["zone.join() AuthoritativeMovementZone"]
    ZoneJoin -->|Welcome Payload| SendWelcome["socket.send(welcome)"]
```
Sources:
- `server/zoneGateway.ts` [server/zoneGateway.ts:33-60](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneGateway.ts#L33-L60)
- `server/zoneProtocol.ts` [server/zoneProtocol.ts:31-36](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneProtocol.ts#L31-L36)

---

## 2. Wire Protocol and Message Framing
Communication between clients and the authoritative zone gateway uses JSON payload serialization over text WebSocket frames. Binary frames are rejected to prevent unvalidated memory allocations. Payload sizes are restricted by `MAX_MESSAGE_BYTES` (2,048 bytes for client inputs) and `ZONE_SNAPSHOT_MAX_CHARACTERS` for snapshots.

### Client-to-Server Message Types
- `hello`: Handshake initialization containing ticket, zone ID, and protocol version.
- `move`: Positional movement intent containing an incrementing `clientSeq` and directional input vector (`x`, `z` between `-1` and `1`).
- `attack`: Melee target submission specifying `clientSeq` and a target mob entity ID.
- `skill`: Combat skill activation specifying `clientSeq`, `skillId`, and an optional target.

### Server-to-Server / Server-to-Client Message Types
- `welcome`: Initial authoritative state payload sent upon successful join, containing `connectionId`, `selfEntityId`, snapshot sequence, tick number, initial presences, mobs, combatants, and resources.
- `snapshot`: Periodic authoritative world state updates containing ordered presence lists and entity states.
- `reject`: Protocol or command rejection notification containing error codes (`INVALID_MESSAGE`, `STALE_CLIENT_SEQUENCE`, `PROTOCOL_VERSION_UNSUPPORTED`, etc.).
- `combat`: Confirmed melee or skill event resolutions.
- `telegraph`: Server-authoritative mob wind-up telegraph events.

Sources:
- `server/zoneProtocol.ts` [server/zoneProtocol.ts:15-28](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneProtocol.ts#L15-L28)
- `client/src/lib/zoneMovement.ts` [client/src/lib/zoneMovement.ts:1-17](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/lib/zoneMovement.ts#L1-L17)

---

## 3. Intent Parsing, Ordering, and Rate Limiting
Network handlers inside `AuthoritativeMovementZone` do not mutate world state immediately upon packet receipt. Instead, client-submitted intents (`move`, `attack`, `skill`) are verified for structural integrity using Zod schemas and enqueued into per-peer intent queues. 

Canonical ordering of intents is enforced prior to simulation tick execution using `orderCanonicalZoneIntents` to ensure absolute determinism across replay runs. Client sequence numbers (`clientSeq`) prevent stale or duplicate command submission. If a client transmits a sequence number lower than or equal to `lastAcceptedClientSeq`, the intent is classified as `stale` and rejected.

```mermaid
graph TD
    Incoming["Raw WebSocket Data server/zoneGateway.ts"] -->|parseMessage| SchemaCheck{Zod Schema Validation server/zoneProtocol.ts}
    SchemaCheck -->|Failure| Reject["rejectZoneInput() INVALID_MESSAGE"]
    SchemaCheck -->|Success| Enqueue["AuthoritativeMovementZone.submitMovement() / submitAttack()"]
    Enqueue -->|Check clientSeq > lastAcceptedClientSeq| SeqCheck{Sequence Valid?}
    SeqCheck -->|Stale / Duplicate| ReturnStale["Return 'stale'"]
    SeqCheck -->|Valid| PushQueue["Enqueue to Peer Intent Buffer"]
    PushQueue -->|Tick Triggered| OrderIntents["orderCanonicalZoneIntents() shared/aurionZoneIntentContract.ts"]
    OrderIntents -->|Canonical Array| TickMutate["AuthoritativeMovementZone.tick()"]
```
Sources:
- `server/zoneProtocol.ts` [server/zoneProtocol.ts:31-34](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneProtocol.ts#L31-L34)
- `server/zoneRuntime.ts` [server/zoneRuntime.ts:136-160](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneRuntime.ts#L136-L160)
- `shared/aurionZoneIntentContract.ts` [shared/aurionZoneIntentContract.ts:1-50](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionZoneIntentContract.ts#L1-L50)

---

## 4. Authoritative Tick Loop and State Snapshotting
The zone simulation runs on a fixed interval defined by `ZONE_TICK_MS` (100ms, yielding a 10Hz simulation rate). The core simulation driver is `AuthoritativeMovementZone`, which manages peer states, mob artificial intelligence via `ZoneMobRuntime`, resource nodes via `ZoneResourceRuntime`, and causal receipt recording.

### Performance Optimizations in the Tick Loop
To eliminate garbage collection latency during high-frequency execution, the tick loop avoids dynamic array allocations and iterator spread syntax. Peer lookups leverage pre-allocated indexed structures and $O(1)$ `Map` lookups (`peersByEntityId`) rather than linear searches. Cached presence arrays are updated in-place.

Sources:
- `server/zoneRuntime.ts` [server/zoneRuntime.ts:100-154](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneRuntime.ts#L100-L154)
- `server/zoneMobRuntime.ts` [server/zoneMobRuntime.ts:41-77](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneMobRuntime.ts#L41-L77)
- `.jules/bolt.md` [.jules/bolt.md:6-36](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.jules/bolt.md#L6-L36)

---

## 5. Presence Leases and Connection Lifecycle
When a client successfully handshakes with a zone, a presence lease is registered through the `WorldPresenceSink` and managed by `ZonePresenceLifecycle`. 

### Reconnection and Identity Collision
If an authenticated user establishes a new connection while an active session exists for the same user ID, the gateway enforces single-session exclusivity:
1. The pre-existing WebSocket socket for that user is terminated.
2. The old connection ID is purged from `peers` and `peersByEntityId`.
3. The new connection is registered, resetting client sequence tracking and establishing a fresh presence state.
4. Clean disconnection triggers lease release, removing the entity from active spatial presence indices.

Sources:
- `server/zoneGateway.ts` [server/zoneGateway.ts:57-65](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneGateway.ts#L57-L65)
- `server/zoneRuntime.ts` [server/zoneRuntime.ts:90-112](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneRuntime.ts#L90-L112)

---
