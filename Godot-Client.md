# Godot Client

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [Memory.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/Memory.md)
- [godot-client/README.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/README.md)
- [godot-client/addons/aurion_knowledge_helper/knowledge_index.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_knowledge_helper/knowledge_index.gd)
- [godot-client/addons/aurion_knowledge_helper/knowledge_index.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_knowledge_helper/knowledge_index.gd.uid)
- [godot-client/addons/aurion_knowledge_helper/plugin.cfg](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_knowledge_helper/plugin.cfg)
- [godot-client/addons/aurion_knowledge_helper/plugin.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_knowledge_helper/plugin.gd)
- [godot-client/addons/aurion_knowledge_helper/plugin.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_knowledge_helper/plugin.gd.uid)
- [godot-client/app/main.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/main.gd)
- [godot-client/app/main.tscn](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/main.tscn)
- [godot-client/app/session_lifecycle.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/session_lifecycle.gd)
- [godot-client/app/session_lifecycle.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/session_lifecycle.gd.uid)
- [godot-client/net/reconnect_policy.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/reconnect_policy.gd)
- [godot-client/net/reconnect_policy.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/reconnect_policy.gd.uid)
- [godot-client/tests/integration/test_session_recovery.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/integration/test_session_recovery.gd)
- [godot-client/tests/integration/test_session_recovery.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/integration/test_session_recovery.gd.uid)
- [godot-client/tests/test_knowledge_index.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_knowledge_index.gd)
- [godot-client/tests/test_knowledge_index.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_knowledge_index.gd.uid)
- [godot-client/tests/test_startup.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_startup.gd)
- [scripts/godot/check.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/check.mjs)
- [scripts/godot/check.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/check.test.mjs)
- [scripts/godot/verify-evidence.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/verify-evidence.mjs)

</details>



## Purpose and Scope

This wiki page provides a high-level overview of the Godot mobile and native client located in `godot-client/` [README.md:1](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/README.md#L1), built on Godot 4.7.2 with GDScript [README.md:3](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/README.md#L3). Under the Aurion Single Authority principle, the Godot client functions strictly in a projection-only capacity (`godot-client/app/session_lifecycle.gd:2`): all active gameplay truth, world logic, simulation, and persistence reside exclusively on the server (`Memory.md:13`). The client is responsible solely for rendering confirmed state (`godot-client/app/main.gd:127-129`), handling user input (`godot-client/app/main.gd:28-29`), and maintaining local presentation loops without holding simulation authority.

For deep technical details, refer to the child pages:
- [App Lifecycle, Session and Reconnect](App-Lifecycle-Session-and-Reconnect)
- [Networking: Auth, Zone Socket and APIs](Networking-Auth-Zone-Socket-and-APIs)
- [Godot UI, World Views and Addons](Godot-UI-World-Views-and-Addons)
- [Godot Build, Android Export and Headless CI](Godot-Build-Android-Export-and-Headless-CI)

Sources: [Memory.md:13](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/Memory.md#L13), [godot-client/README.md:1-3](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/README.md#L1-L3), [godot-client/app/session_lifecycle.gd:2](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/session_lifecycle.gd#L2), [godot-client/app/main.gd:28-129](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/main.gd#L28-L129)

---

### Diagram: Godot Client Architectural Mapping

```mermaid
graph TD
    subgraph "Natural Language Space"
      A["Main Launch Controller"]
      B["Session Lifecycle"]
      C["Zone Socket Transport"]
      D["Entity Registry & Interpolation"]
    end

    subgraph "Code Entity Space"
      E["godot-client/app/main.gd"]
      F["godot-client/app/session_lifecycle.gd"]
      G["godot-client/net/zone_socket.gd"]
      H["godot-client/projection/entity_registry.gd"]
    end

    A --> E
    B --> F
    C --> G
    D --> H
```
Sources: [godot-client/app/main.gd:1-12](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/main.gd#L1-L12), [godot-client/app/session_lifecycle.gd:1-41](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/session_lifecycle.gd#L1-L41)

---

## 7.1. App Lifecycle, Session and Reconnect

The Godot application lifecycle is controlled by `main.gd` [godot-client/app/main.gd:1](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/main.gd#L1) and `session_lifecycle.gd` [godot-client/app/session_lifecycle.gd:2](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/session_lifecycle.gd#L2). When the application is suspended by the mobile operating system, the session lifecycle marks the session as suspended and tracks whether an active zone connection was open, requiring a fresh authentication ticket upon restoration (`godot-client/tests/integration/test_session_recovery.gd:142-155`). Coupled with `reconnect_policy.gd` (`godot-client/net/reconnect_policy.gd`), transient connection drops trigger bounded, backoff-managed reconnection attempts rather than unconstrained retry loops (`godot-client/tests/integration/test_session_recovery.gd:101-113`).

For details, see [App Lifecycle, Session and Reconnect](App-Lifecycle-Session-and-Reconnect).

Sources: [godot-client/app/main.gd:1-8](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/main.gd#L1-L8), [godot-client/app/session_lifecycle.gd:1-41](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/session_lifecycle.gd#L1-L41), [godot-client/tests/integration/test_session_recovery.gd:101-155](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/integration/test_session_recovery.gd#L101-L155)

---

## 7.2. Networking: Auth, Zone Socket and APIs

Communication with the authoritative backend is structured into native authentication flows, REST wrappers (`aurion_api.gd`), and low-latency WebSocket zone streaming (`zone_socket.gd`, `zone_codec.gd`) (`godot-client/app/main.gd:4-12`). Once a connection is established, incoming messages are decoded and ingested into client-side projection containers (`zone_state.gd`, `entity_registry.gd`) where `snapshot_interpolator.gd` handles smooth visual interpolation between server ticks without modifying underlying gameplay values (`godot-client/app/main.gd:10-12`).

For details, see [Networking: Auth, Zone Socket and APIs](Networking-Auth-Zone-Socket-and-APIs).

Sources: [godot-client/app/main.gd:4-12](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/main.gd#L4-L12)

---

### Diagram: Projection and Interpolation Flow

```mermaid
graph TD
    subgraph "Natural Language Space"
      I["Zone WebSocket Gateway"]
      J["Binary Zone Codec"]
      K["Confirmed Entity Registry"]
      L["Snapshot Interpolator"]
    end

    subgraph "Code Entity Space"
      M["godot-client/net/zone_socket.gd"]
      N["godot-client/net/zone_codec.gd"]
      O["godot-client/projection/entity_registry.gd"]
      P["godot-client/projection/snapshot_interpolator.gd"]
    end

    I --> M
    J --> N
    K --> O
    L --> P
    M --> N
    N --> O
    O --> P
```
Sources: [godot-client/app/main.gd:6-12](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/main.gd#L6-L12)

---

## 7.3. Godot UI, World Views and Addons

The Godot user interface layer encompasses mobile touch controls (`touch_router.gd`, `input_adapter.gd`), confirmed map renderers, living history projections, and specialized editor extensions like the `aurion_knowledge_helper` addon (`godot-client/app/main.gd:21-29`, `godot-client/README.md:30-37`). These UI components and addons operate strictly on presentation data, rendering HUD elements, virtual joysticks, and documentation helper docks without altering server-authoritative state.

For details, see [Godot UI, World Views and Addons](Godot-UI-World-Views-and-Addons).

Sources: [godot-client/README.md:30-36](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/README.md#L30-L36), [godot-client/app/main.gd:21-29](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/main.gd#L21-L29)

---

## 7.4. Godot Build, Android Export and Headless CI

Build orchestration, Android APK export configuration, and automated quality gates are governed by scripts under `scripts/godot/` (`check.mjs`, `toolchain.mjs`) (`scripts/godot/check.mjs:1-48`). Headless execution under CI environments validates GDScript syntax, runs contract parity suites, and ensures static/headless test coverage before any artifact promotion [scripts/godot/check.mjs:27-48](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/check.mjs#L27-L48).

For details, see [Godot Build, Android Export and Headless CI](Godot-Build-Android-Export-and-Headless-CI).

Sources: [scripts/godot/check.mjs:1-48](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/check.mjs#L1-L48)

---
