# Networking: Auth, Zone Socket and APIs

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [godot-client/net/api/aurion_api.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/api/aurion_api.gd)
- [godot-client/net/auth/native_auth_start.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/auth/native_auth_start.gd)
- [godot-client/net/auth/native_auth_tokens.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/auth/native_auth_tokens.gd)
- [godot-client/net/auth/native_auth_tokens.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/auth/native_auth_tokens.gd.uid)
- [godot-client/net/zone_codec.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/zone_codec.gd)
- [godot-client/net/zone_socket.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/zone_socket.gd)
- [godot-client/projection/entity_registry.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/projection/entity_registry.gd)
- [godot-client/projection/entity_registry.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/projection/entity_registry.gd.uid)
- [godot-client/projection/snapshot_interpolator.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/projection/snapshot_interpolator.gd.uid)
- [godot-client/projection/zone_state.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/projection/zone_state.gd)
- [godot-client/projection/zone_state.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/projection/zone_state.gd.uid)
- [godot-client/tests/integration/test_zone_socket.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/integration/test_zone_socket.gd)
- [godot-client/tests/test_aurion_api_runtime.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_aurion_api_runtime.gd)
- [godot-client/tests/test_native_auth_start_runtime.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_native_auth_start_runtime.gd)
- [godot-client/tests/test_native_auth_tokens.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_native_auth_tokens.gd)
- [godot-client/tests/test_native_auth_tokens.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_native_auth_tokens.gd.uid)
- [godot-client/tests/test_zone_entities.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_zone_entities.gd)
- [scripts/godot/aurion-api-runtime.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/aurion-api-runtime.mjs)
- [scripts/godot/native-auth-start-runtime.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/native-auth-start-runtime.mjs)

</details>



This page details the Godot client networking architecture, covering native authentication state machines, token enforcement, authenticated REST wrappers (`aurion_api`), the authoritative WebSocket zone transport (`zone_socket` and `zone_codec`), and client-side projection registries with visual interpolation.

---

## 1. Native Authentication Flow and Token Management

The Godot mobile and native client manages authentication through an ephemeral, in-process credential flow. The `AurionNativeAuthStart` node handles the browser handoff lifecycle (start, exchange, refresh, revoke, and logout), while `AurionNativeAuthTokens` acts as a local token validation and store enforcing strict TTLs and single in-flight guarantees.

The native auth lifecycle follows a strict sequence:
1. `begin()` generates a PKCE challenge and requests a browser transaction URL via `/api/native-auth/start` [godot-client/net/auth/native_auth_start.gd:57-67](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/auth/native_auth_start.gd#L57-L67).
2. The user completes authentication in the system browser, triggering an App Link callback containing an authorization code and request state.
3. `complete_callback()` verifies state and PKCE parameters, exchanging the code via `/api/native-auth/exchange` [godot-client/net/auth/native_auth_start.gd:71-84](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/auth/native_auth_start.gd#L71-L84).
4. Tokens are validated via `AurionNativeAuthTokens.accept_token_response()`, checking fixed versions (`aurion.native-auth.v1`), opaque token lengths, and invariant TTL bounds [godot-client/net/auth/native_auth_tokens.gd:46-107](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/auth/native_auth_tokens.gd#L46-L107).

```mermaid
graph TD
    subgraph subcode ["Code Entity Space"]
        Start["AurionNativeAuthStart.begin()"] --> HttpReq["HTTPRequest (/api/native-auth/start)"]
        Callback["AurionNativeAuthStart.complete_callback()"] --> Exchange["HTTPRequest (/api/native-auth/exchange)"]
        Exchange --> Tokens["AurionNativeAuthTokens.accept_token_response()"]
        Tokens --> Storage["In-Memory Token Store"]
        Refresh["AurionNativeAuthTokens.begin_refresh()"] --> RefReq["HTTPRequest (/api/native-auth/refresh)"]
    end
    subgraph subnl ["Natural Language Space"]
        BrowserHandoff["Browser Handoff & PKCE"] --> Start
        AppLink["App Link Callback"] --> Callback
        TokenValidation["Strict TTL & Opaque Check"] --> Tokens
    end
```
*Sources: [godot-client/net/auth/native_auth_start.gd:57-122](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/auth/native_auth_start.gd#L57-L122), [godot-client/net/auth/native_auth_tokens.gd:46-166](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/auth/native_auth_tokens.gd#L46-L166)*

---

## 2. Authenticated REST and tRPC Wrappers (`aurion_api`)

Protected gameplay REST and tRPC operations are routed through `AurionApi`. This class attaches valid bearer tokens from `AurionNativeAuthStart`, enforces timeout and redirect limits, and handles automated 401 token refresh retry cycles.

When a protected endpoint such as `/api/trpc/gameplay.issueZoneTicket?batch=1` returns a `401 Unauthorized`, `AurionApi` initiates a single-flight token refresh via `_begin_refresh()`. If the refresh succeeds, the original request is transparently retried once with the new bearer token. If the refresh fails or a second 401 occurs, authority is cleared and the client fails closed [godot-client/net/api/aurion_api.gd:43-212](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/api/aurion_api.gd#L43-L212).

```mermaid
graph TD
    subgraph subcode ["Code Entity Space"]
        Call["AurionApi.issue_zone_ticket()"] --> CheckAuth["AurionNativeAuthStart.access_token()"]
        CheckAuth --> Send["HTTPRequest.request()"]
        Send --> Response["AurionApi._on_request_completed()"]
        Response -->|Status 401| TryRefresh["AurionApi._begin_refresh()"]
        TryRefresh --> RefreshSuccess["AurionNativeAuthStart.refresh_succeeded"]
        RefreshSuccess --> Retry["AurionApi._send_zone_ticket()"]
        Response -->|Status 200| Success["emit_signal('zone_ticket_succeeded')"]
    end
```
*Sources: [godot-client/net/api/aurion_api.gd:43-174](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/api/aurion_api.gd#L43-L174)*

---

## 3. Real-Time Zone Transport (`zone_socket` and `zone_codec`)

Once a zone ticket is secured via REST, the client connects to the authoritative 10Hz simulation zone using `AurionZoneSocket` over WSS (`/v1/ws`) [godot-client/net/zone_socket.gd:60-74](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/zone_socket.gd#L60-L74). The socket relies on `AurionZoneCodec` for v5 wire serialization, validation, and strict fail-closed parsing.

Key transport and codec safety mechanisms:
- **Hello Handshake**: Immediately upon socket open, the client sends a serialized hello payload containing the zone ticket, zone ID (`observatory_threshold`), and protocol version (`5`) [godot-client/net/zone_socket.gd:101-106](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/zone_socket.gd#L101-L106), [godot-client/net/zone_codec.gd:11-14](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/zone_codec.gd#L11-L14).
- **Integer Check**: `wire_numbers_are_integers()` inspects raw lexical text before `JSON.parse_string()` to prevent IEEE-754 float coercion attacks on sequence numbers and ticks [godot-client/net/zone_codec.gd:69-102](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/zone_codec.gd#L69-L102).
- **Pre-Welcome Isolation**: Any snapshot frames arriving before a verified welcome payload are ignored or rejected to prevent unauthenticated projection [godot-client/net/zone_socket.gd:133-137](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/zone_socket.gd#L133-L137).

```mermaid
graph TD
    subgraph subcode ["Code Entity Space"]
        Connect["AurionZoneSocket.connect_zone()"] --> Peer["WebSocketPeer.connect_to_url()"]
        Peer --> Poll["AurionZoneSocket._process()"]
        Poll --> Read["WebSocketPeer.get_packet()"]
        Read --> Codec["AurionZoneCodec.wire_numbers_are_integers()"]
        Codec --> Parse["JSON.parse_string()"]
        Parse -->|Welcome| EmitWelcome["emit_signal('zone_welcome')"]
        Parse -->|Snapshot| EmitSnap["emit_signal('zone_snapshot')"]
        Parse -->|Combat| EmitCombat["emit_signal('zone_combat')"]
        Parse -->|Reject| EmitReject["emit_signal('zone_rejected')"]
    end
    subgraph subnl ["Natural Language Space"]
        WSSConnect["Secure WebSocket Handshake"] --> Connect
        PacketLoop["10Hz Packet Polling Loop"] --> Poll
        WireValidation["Strict v5 JSON & Integer Guard"] --> Codec
    end
```
*Sources: [godot-client/net/zone_socket.gd:60-179](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/zone_socket.gd#L60-L179), [godot-client/net/zone_codec.gd:11-155](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/zone_codec.gd#L11-L155)*

---

## 4. Projection Registries and Visual Interpolation

The Godot client is strictly projective. World state received from authoritative zone snapshots and welcomes is processed by `ZoneState`, indexed by `EntityRegistry`, and smoothed visually by `SnapshotInterpolator` [godot-client/tests/test_zone_entities.gd:1-125](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_zone_entities.gd#L1-L125).

- **`ZoneState`**: Validates and stores raw authoritative structures (`presences`, `mobs`, `combatants`, `resources`) [godot-client/tests/test_zone_entities.gd:75-83](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_zone_entities.gd#L75-L83).
- **`EntityRegistry`**: Maintains stable entity IDs, tracking newly spawned and despawned entities between snapshots without mutating server authority [godot-client/tests/test_zone_entities.gd:73-112](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_zone_entities.gd#L73-L112).
- **`SnapshotInterpolator`**: Computes visual-only position interpolation between server ticks using timestamp deltas, ensuring rendering never extrapolates past the latest confirmed authoritative state [godot-client/tests/test_zone_entities.gd:74-118](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_zone_entities.gd#L74-L118).

*Sources: [godot-client/tests/test_zone_entities.gd:1-125]*

---
