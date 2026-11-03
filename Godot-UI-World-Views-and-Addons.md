# Godot UI, World Views and Addons

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/godot-assets.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/godot-assets.yml)
- [.github/workflows/godot-headless.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/godot-headless.yml)
- [.github/workflows/godot-hud-gateway.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/godot-hud-gateway.yml)
- [.gitignore](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.gitignore)
- [godot-client/addons/aurion_bridge/aurion_bridge.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_bridge/aurion_bridge.gd)
- [godot-client/addons/aurion_bridge/aurion_client.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_bridge/aurion_client.gd)
- [godot-client/addons/aurion_bridge/entity_2d.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_bridge/entity_2d.gd)
- [godot-client/addons/aurion_bridge/entity_3d.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_bridge/entity_3d.gd)
- [godot-client/addons/aurion_bridge/plugin.cfg](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_bridge/plugin.cfg)
- [godot-client/addons/aurion_bridge/plugin.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_bridge/plugin.gd)
- [godot-client/addons/aurion_bridge/world_view.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_bridge/world_view.gd)
- [godot-client/addons/virtual_joystick/LICENSE.upstream.txt](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/virtual_joystick/LICENSE.upstream.txt)
- [godot-client/addons/virtual_joystick/VENDOR.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/virtual_joystick/VENDOR.md)
- [godot-client/addons/virtual_joystick/virtual_joystick.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/virtual_joystick/virtual_joystick.gd)
- [godot-client/app/input_adapter.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/app/input_adapter.gd)
- [godot-client/project.godot](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/project.godot)
- [godot-client/tests/capture_mobile_hud.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/capture_mobile_hud.gd)
- [godot-client/tests/capture_mobile_hud.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/capture_mobile_hud.gd.uid)
- [godot-client/tests/fixtures/hud_fixture.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/fixtures/hud_fixture.gd)
- [godot-client/tests/fixtures/hud_fixture.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/fixtures/hud_fixture.gd.uid)
- [godot-client/tests/integration/test_zone_gateway_real.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/integration/test_zone_gateway_real.gd)
- [godot-client/tests/integration/test_zone_gateway_real.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/integration/test_zone_gateway_real.gd.uid)
- [godot-client/tests/test_g21_target_action.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_g21_target_action.gd)
- [godot-client/tests/test_g21_target_action.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_g21_target_action.gd.uid)
- [godot-client/tests/test_hud_projection.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_hud_projection.gd)
- [godot-client/tests/test_live_bridge_contract.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_live_bridge_contract.gd)
- [godot-client/tests/test_live_world_map.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_live_world_map.gd)
- [godot-client/tests/test_live_world_map.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_live_world_map.gd.uid)
- [godot-client/ui/mobile/movement_controls.tscn](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/ui/mobile/movement_controls.tscn)
- [godot-client/ui/screens/hud.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/ui/screens/hud.gd)
- [godot-client/ui/screens/hud.tscn](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/ui/screens/hud.tscn)
- [godot-client/world/confirmed_map.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/world/confirmed_map.gd)
- [godot-client/world/confirmed_map.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/world/confirmed_map.gd.uid)
- [scripts/godot/ci-autobuild-workflow.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/ci-autobuild-workflow.test.mjs)
- [server/godotBridge/bridge/worldState.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/godotBridge/bridge/worldState.ts)
- [server/godotBridge/shared/projectionIdentity.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/godotBridge/shared/projectionIdentity.ts)
- [server/zoneGateway.godot.e2e.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/zoneGateway.godot.e2e.test.ts)

</details>



## Purpose and Scope
This page documents the Godot client's presentation UI subsystems, reactive HUD screens, mobile movement controls, server-confirmed map projections, living history views, and the editor-to-runtime extension packages (`virtual_joystick` and `aurion_bridge`). In accordance with the Aurion Single Authority principle, all components in `godot-client/` act solely as projective consumers of server-validated states. No local UI action or design sketch (such as local planning points) can alter the authoritative world simulation.

Sources: `godot-client/project.godot` [godot-client/project.godot:1-43]

---

## 1. HUD Screens and Reactive Projection Architecture
The Godot heads-up display (HUD) manages active character vitals, target health bars, combat notices, menu overlays, and responsive scaling across desktop and handheld layouts. It binds directly to validated registries (`entity_registry.gd`) and confirmed zone states (`zone_state.gd`).

When welcoming a zone or processing a snapshot, the HUD evaluates player health, stamina, and target states. If server validation fails or data becomes stale, the HUD transitions to a fail-closed presentation state (e.g., displaying `HP: —` or `Stand veraltet`).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["ServerConfirmedState"] --> B["ReactiveHUDProjection"]
        B --> C["VitalsAndTargetDisplay"]
        B --> D["CombatNoticeManager"]
    end
    subgraph "CodeEntitySpace"
        E["godot-client/ui/screens/hud.gd"] --> F["render_projection()"]
        F --> G["godot-client/tests/fixtures/hud_fixture.gd"]
        F --> H["godot-client/tests/test_hud_projection.gd"]
    end
    A -.-> E
    B -.-> F
```
*Figure 1: Bridge from HUD natural language requirements to Godot UI classes.*

Sources: `godot-client/ui/screens/hud.gd` [], `godot-client/tests/test_hud_projection.gd` [godot-client/tests/test_hud_projection.gd:1-128], `godot-client/tests/fixtures/hud_fixture.gd` []

---

## 2. Mobile Movement Controls and Virtual Joystick
Mobile navigation relies on touch-driven input adapters and isolated joystick nodes. The `virtual_joystick` addon provides a continuous directional vector without triggering local movement authority.

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["TouchScreenInput"] --> B["VirtualJoystickOutput"]
        B --> C["InputAdapterTranslation"]
    end
    subgraph "CodeEntitySpace"
        D["godot-client/addons/virtual_joystick/virtual_joystick.gd"] --> E["output Vector2"]
        E --> F["godot-client/app/input_adapter.gd"]
    end
    A -.-> D
    B -.-> E
    C -.-> F
```
*Figure 2: Bridge from touch input concepts to virtual joystick code entities.*

The virtual joystick calculates touch vectors relative to its base rect, enforcing deadzones and passing normalized movement inputs to the input adapter without side-stepping server movement authorization.

Sources: `godot-client/addons/virtual_joystick/virtual_joystick.gd` [], `godot-client/app/input_adapter.gd` []

---

## 3. Confirmed Map (`confirmed_map.gd`)
The confirmed map (`confirmed_map.gd`) renders player presences, allied characters, and mob positions strictly from server-confirmed zone snapshots. 

* **Presentation Only**: Local sketches, annotations, or planning markers (`A`, `B`, `Haus`) are strictly volatile local display metadata. They are never transmitted to the Aurion server as gameplay commands.
* **Coordinate Mapping**: World coordinates ($X, Z$) are projected to screen coordinates relative to the local player's visual origin using a fixed scale factor (`SCALE := 18.0`).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["ServerConfirmedSnapshots"] --> B["ConfirmedMapVisualizer"]
        B --> C["LocalDesignSketches"]
    end
    subgraph "CodeEntitySpace"
        D["godot-client/world/confirmed_map.gd"] --> E["set_confirmed()"]
        D --> F["_position_to_screen()"]
        D --> G["arm_plan()"]
    end
    A -.-> D
    B -.-> E
    C -.-> G
```
*Figure 3: Confirmed map architecture and local design constraints.*

Sources: `godot-client/world/confirmed_map.gd` [godot-client/world/confirmed_map.gd:1-197], `godot-client/tests/test_live_world_map.gd` [godot-client/tests/test_live_world_map.gd:1-147]

---

## 4. Addons: `virtual_joystick` and `aurion_bridge`
The Godot workspace includes custom editor and runtime plugins housed under `godot-client/addons/`.

### `aurion_bridge` Subsystem
The `aurion_bridge` addon connects the Godot editor or runtime client to local or development bridge daemons for real-time projection streaming and inspection.

* **Security & Credentials**: Autoconnection is guarded by strict environment checks and protected systemd credential paths (e.g., `PROTECTED_EDITOR_CREDENTIAL := "/run/credentials/serverin-aurion-godot-editor.service/aurion-editor"`). Synthetic tokens or public endpoints are rejected.
* **Entity Synchronization**: `aurion_client.gd`, `world_view.gd`, `entity_2d.gd`, and `entity_3d.gd` handle snapshot validation, sequence gap checks, and hash verification (`projectionIdentity.ts`).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["EditorBridgeConnection"] --> B["ProtectedCredentialCheck"]
        B --> C["CommittedProjectionStream"]
    end
    subgraph "CodeEntitySpace"
        D["godot-client/addons/aurion_bridge/plugin.gd"] --> E["protected_editor_autoconnect_allowed()"]
        D --> F["godot-client/addons/aurion_bridge/aurion_client.gd"]
        F --> G["_handle() snapshot/delta"]
    end
    A -.-> D
    B -.-> E
    C -.-> G
```
*Figure 4: Bridge configuration and security validation contract.*

Sources: `godot-client/addons/aurion_bridge/plugin.gd` [godot-client/addons/aurion_bridge/plugin.gd:1-62], `godot-client/addons/aurion_bridge/aurion_client.gd` [], `godot-client/tests/test_live_bridge_contract.gd` [godot-client/tests/test_live_bridge_contract.gd:1-101]

---
