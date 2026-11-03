# App Lifecycle, Session and Reconnect

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [Memory.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/Memory.md)
- [godot-client/app/main.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/main.gd)
- [godot-client/app/main.tscn](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/main.tscn)
- [godot-client/app/session_lifecycle.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/session_lifecycle.gd)
- [godot-client/app/session_lifecycle.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/session_lifecycle.gd.uid)
- [godot-client/app/technical_diagnostics.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/technical_diagnostics.gd)
- [godot-client/app/technical_diagnostics.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/technical_diagnostics.gd.uid)
- [godot-client/net/reconnect_policy.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/reconnect_policy.gd)
- [godot-client/net/reconnect_policy.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/net/reconnect_policy.gd.uid)
- [godot-client/platform/android/native_intent_bridge.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/platform/android/native_intent_bridge.gd)
- [godot-client/platform/android/native_intent_bridge.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/platform/android/native_intent_bridge.gd.uid)
- [godot-client/tests/integration/test_session_recovery.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/integration/test_session_recovery.gd)
- [godot-client/tests/integration/test_session_recovery.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/integration/test_session_recovery.gd.uid)
- [godot-client/tests/test_native_intent_bridge.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_native_intent_bridge.gd)
- [godot-client/tests/test_native_intent_bridge.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_native_intent_bridge.gd.uid)
- [godot-client/tests/test_startup.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_startup.gd)
- [godot-client/tests/test_technical_diagnostics.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_technical_diagnostics.gd)
- [godot-client/tests/test_technical_diagnostics.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_technical_diagnostics.gd.uid)
- [scripts/godot/apk-readback.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/apk-readback.mjs)
- [scripts/godot/apk-readback.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/apk-readback.test.mjs)
- [scripts/godot/export-android.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/export-android.mjs)
- [scripts/godot/login-gradle-export.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/login-gradle-export.mjs)
- [scripts/godot/login-gradle-export.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/login-gradle-export.test.mjs)

</details>



This page details the Godot client runtime architecture, covering the root controller initialization in `AurionLaunch`, the mobile application lifecycle and session suspension model, bounded network reconnection policies, owner-facing technical diagnostics, and automated startup tests.

---

## 1. AurionLaunch Controller (`main.gd`) and Startup Flow

The root control node of the Godot client is `AurionLaunch`, defined in `godot-client/app/main.tscn` [godot-client/app/main.tscn:62-70](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/main.tscn#L62-L70) and driven by `godot-client/app/main.gd` [godot-client/app/main.gd:1-145](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/main.gd#L1-L145). It acts as the central orchestrator for configuration validation, UI panel visibility, network subsystems, and projection pipelines.

Upon execution of `_ready()`, `AurionLaunch` initializes subsystem managers including `TechnicalDiagnostics`, `InputAdapter`, `TouchRouter`, `RemoteActorRegistry`, `ZoneState`, `EntityRegistry`, `SnapshotInterpolator`, `SessionLifecycle`, and `ReconnectPolicy` [godot-client/app/main.gd:72-137](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/main.gd#L72-L137). It enforces strict configuration validation via `_configuration_valid()` ensuring that server URLs match product specs and that compatibility rendering profiles are active [godot-client/app/main.gd:138-145](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/main.gd#L138-L145).

```mermaid
graph TD
    subgraph Natural Language Space: App Initialization
      A["Application Launch"] --> B["Control Root Node"]
      B --> C["Verify Runtime Config"]
      C --> D["Initialize Subsystems & Networking"]
    end

    subgraph Code Entity Space: Godot Implementation
      Launch["godot-client/app/main.tscn"] --> Script["AurionLaunch in godot-client/app/main.gd"]
      Script --> Ready["_ready()"]
      Ready --> Config["_configuration_valid()"]
      Config --> Diag["TechnicalDiagnostics.new()"]
      Config --> Life["SessionLifecycle.new()"]
      Config --> Socket["ZoneSocket.new()"]
    end

    A -.-> Launch
    B -.-> Script
    C -.-> Config
    D -.-> Ready

    style Launch fill:#fff,stroke:#333,stroke-width:2px
    style Script fill:#fff,stroke:#333,stroke-width:2px
    style Ready fill:#fff,stroke:#333,stroke-width:2px
    style Config fill:#fff,stroke:#333,stroke-width:2px
    style Diag fill:#fff,stroke:#333,stroke-width:2px
    style Life fill:#fff,stroke:#333,stroke-width:2px
    style Socket fill:#fff,stroke:#333,stroke-width:2px
```
*Figure 1: AurionLaunch Boot Sequence bridging natural language bootstrap concepts to Godot script and scene classes.*

Sources: `godot-client/app/main.tscn:62-70()`, `godot-client/app/main.gd:1-145()`

---

## 2. Session Lifecycle and Mobile Suspension (`session_lifecycle.gd`)

The Godot mobile client maintains strict state parity with operating system lifecycle events (such as Android pauses, backgrounding, or process suspension). The `SessionLifecycle` class [godot-client/app/session_lifecycle.gd:1-41](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/session_lifecycle.gd#L1-L41) manages these transitions without holding game authority.

When an OS suspension event occurs, `suspend(had_zone)` records whether an active zone session was attached [godot-client/app/session_lifecycle.gd:10-16](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/session_lifecycle.gd#L10-L16). Upon resumption, `resume()` evaluates whether a fresh authorization ticket is required before reconnecting the transport layer [godot-client/app/session_lifecycle.gd:29-37](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/session_lifecycle.gd#L29-L37).

```mermaid
graph TD
    subgraph Natural Language Space: Mobile OS Events
      OSPause["OS App Background / Pause"] --> SuspendEval["Evaluate Active Zone"]
      OSResume["OS App Foreground / Resume"] --> ResumeEval["Evaluate Reconnection Requirements"]
    end

    subgraph Code Entity Space: Session Management Classes
      OSPause --> SuspendCall["SessionLifecycle.suspend(had_zone: bool)"]
      OSResume --> ResumeCall["SessionLifecycle.resume() -> bool"]
      SuspendCall --> StateTrack["Set _suspended = true, _pending_restore = had_zone"]
      ResumeCall --> CheckRestore["Return _pending_restore and reset flags"]
    end

    style SuspendCall fill:#fff,stroke:#333,stroke-width:2px
    style ResumeCall fill:#fff,stroke:#333,stroke-width:2px
    style StateTrack fill:#fff,stroke:#333,stroke-width:2px
    style CheckRestore fill:#fff,stroke:#333,stroke-width:2px
```
*Figure 2: Mobile Suspension and Resumption State Machine mapping OS lifecycle hooks to `SessionLifecycle` methods.*

Sources: `godot-client/app/session_lifecycle.gd:1-42()`

---

## 3. Reconnect Policy and Bounded Backoff (`reconnect_policy.gd`)

Network degradation or socket termination invokes the `ReconnectPolicy` controller (`godot-client/net/reconnect_policy.gd`). This subsystem enforces deterministic backoff intervals, limits maximum retry attempts, and prevents uncontrolled socket spamming against the zone gateway.

Key behaviors include:
- Initializing retry windows upon socket drop [godot-client/tests/integration/test_session_recovery.gd:102-103](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/integration/test_session_recovery.gd#L102-L103)
- Enforcing minimum backoff delays between recovery attempts [godot-client/tests/integration/test_session_recovery.gd:107-108](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/integration/test_session_recovery.gd#L107-L108)
- Failing closed once bounded retry limits are exhausted [godot-client/tests/integration/test_session_recovery.gd:112-113](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/integration/test_session_recovery.gd#L112-L113)

Sources: `godot-client/net/reconnect_policy.gd()`, `godot-client/tests/integration/test_session_recovery.gd:101-114()`

---

## 4. Technical Diagnostics (`technical_diagnostics.gd`)

The `TechnicalDiagnostics` class (`godot-client/app/technical_diagnostics.gd`) generates owner-facing read-only diagnostic reports [godot-client/app/technical_diagnostics.gd:1-4](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/technical_diagnostics.gd#L1-L4). It validates release SHA signatures against strict regex patterns (`^[a-f0-9]{40}$`) and sanitizes server URLs to prevent credential leakage [godot-client/app/technical_diagnostics.gd:3-8](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/technical_diagnostics.gd#L3-L8).

The resulting report summarizes:
- Exact build revision identity [godot-client/app/technical_diagnostics.gd:14()`]
- Server environment validation status [godot-client/app/technical_diagnostics.gd:14()`]
- Socket connection and welcome message confirmation state [godot-client/app/technical_diagnostics.gd:15()`]
- Zone state and partial world projection status [godot-client/app/technical_diagnostics.gd:16-17()`]
- Visual asset loading readbacks (terrain, player avatar, NPC anchors) [godot-client/app/technical_diagnostics.gd:18-20()`]

Sources: `godot-client/app/technical_diagnostics.gd:1-26()`, `godot-client/tests/test_technical_diagnostics.gd:1-40()`

---

## 5. Integration Tests and Startup Validation

Client initialization and lifecycle resilience are verified through automated test scenes executed within isolated Godot SceneTree environments:
- `test_startup.gd`: Validates server URL sanitization, build ID validation, project settings, responsive layout constraints across viewport resolutions, and welcome message parsing into UI meters and entity summaries [godot-client/tests/test_startup.gd:1-143](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_startup.gd#L1-L143).
- `test_session_recovery.gd`: Tests isolated G12 Android lifecycle contracts, ensuring that logged-out apps, invalid configurations, or in-flight authentication requests are correctly handled across suspension and resumption cycles [godot-client/tests/integration/test_session_recovery.gd:1-171](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/integration/test_session_recovery.gd#L1-L171).

Sources: `godot-client/tests/test_startup.gd:1-143()`, `godot-client/tests/integration/test_session_recovery.gd:1-171()`

---
