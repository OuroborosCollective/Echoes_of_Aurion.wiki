# HUD, Input and Modals

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aim-240-glb-upload-regression.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim-240-glb-upload-regression.yml)
- [.github/workflows/aurion-hud-regression.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-hud-regression.yml)
- [architecture/donor-ledger.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/architecture/donor-ledger.json)
- [client/src/App.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/App.tsx)
- [client/src/components/DashboardLayout.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/DashboardLayout.tsx)
- [client/src/components/ui/dialog.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/ui/dialog.tsx)
- [client/src/hooks/useMobile.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/hooks/useMobile.tsx)
- [client/src/xaurion/adapters/GenkitAdapter.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/adapters/GenkitAdapter.ts)
- [client/src/xaurion/adapters/PythonBridgeAdapter.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/adapters/PythonBridgeAdapter.ts)
- [client/src/xaurion/audio/SoundManager.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/audio/SoundManager.test.tsx)
- [client/src/xaurion/audio/SoundManager.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/audio/SoundManager.tsx)
- [client/src/xaurion/components/Ax1CharacterModal.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/Ax1CharacterModal.tsx)
- [client/src/xaurion/components/Ax1ProjectionModal.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/Ax1ProjectionModal.tsx)
- [client/src/xaurion/components/Ax1WorldSurfaces.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/Ax1WorldSurfaces.tsx)
- [client/src/xaurion/components/CharacterModal.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/CharacterModal.tsx)
- [client/src/xaurion/components/ClassSelectModal.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/ClassSelectModal.tsx)
- [client/src/xaurion/components/GameHUD.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/GameHUD.test.tsx)
- [client/src/xaurion/components/GameHUD.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/GameHUD.tsx)
- [client/src/xaurion/components/InventoryModal.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/InventoryModal.test.tsx)
- [client/src/xaurion/components/MobileGameHUD.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/MobileGameHUD.tsx)
- [client/src/xaurion/components/NPCDialogueModal.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/NPCDialogueModal.tsx)
- [client/src/xaurion/components/PartyModal.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/PartyModal.tsx)
- [client/src/xaurion/components/VirtualJoystick.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/VirtualJoystick.tsx)
- [client/src/xaurion/components/VirtualJoystickMode.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/VirtualJoystickMode.test.tsx)
- [client/src/xaurion/components/WorldMapModal.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/WorldMapModal.tsx)
- [client/src/xaurion/components/hud/HudMenu.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/hud/HudMenu.tsx)
- [client/src/xaurion/components/hud/HudObjectiveTracker.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/hud/HudObjectiveTracker.tsx)
- [client/src/xaurion/components/hud/hudProjection.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/hud/hudProjection.ts)
- [client/src/xaurion/components/hud/hudTypes.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/hud/hudTypes.ts)
- [client/src/xaurion/core/ProceduralEquipmentVisuals.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/ProceduralEquipmentVisuals.ts)
- [client/src/xaurion/core/SyncManager.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/SyncManager.ts)
- [client/src/xaurion/entities/LootDropManager.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/entities/LootDropManager.ts)
- [client/src/xaurion/entities/MobManager.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/entities/MobManager.ts)
- [client/src/xaurion/entities/SimulatedRealmPlayers.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/entities/SimulatedRealmPlayers.ts)
- [client/src/xaurion/integration/AurionCombatAuthorityFeedback.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionCombatAuthorityFeedback.test.ts)
- [client/src/xaurion/integration/AurionCombatHudRegression.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionCombatHudRegression.test.tsx)
- [client/src/xaurion/integration/authoritativeActors.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/authoritativeActors.test.ts)
- [client/src/xaurion/integration/authoritativeHudProjection.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/authoritativeHudProjection.test.ts)
- [client/src/xaurion/integration/authoritativeHudProjection.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/authoritativeHudProjection.ts)
- [client/src/xaurion/integration/ax1FullCutover.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/ax1FullCutover.test.tsx)
- [client/src/xaurion/integration/ax1SourceManifest.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/ax1SourceManifest.ts)
- [client/src/xaurion/integration/confirmedActionRequest.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/confirmedActionRequest.ts)
- [client/src/xaurion/integration/zoneCombatBridge.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/zoneCombatBridge.ts)
- [server/progressionReceiptPersistence.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/progressionReceiptPersistence.test.ts)
- [server/progressionReceiptPersistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/progressionReceiptPersistence.ts)

</details>



## Purpose and Scope
This document specifies the technical architecture and implementation details for section 6.3 of *Echoes of Aurion* — covering the browser client HUD (`GameHUD` and `MobileGameHUD`), authoritative HUD projections, virtual joystick input mechanics, sound management, core modals (Character, Inventory, Crafting, Party, World Map), and combat feedback loops. In accordance with the Aurion Single Authority principle, all game truth resides on the server; the client HUD is strictly projective and never invents default health, inventory items, or progression values.

---

## 1. GameHUD and MobileGameHUD Shell Architecture
The primary visual presentation layer is structured around `GameHUD` (`[client/src/xaurion/components/GameHUD.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/1-201)`) for desktop views and `MobileGameHUD` for touch form factors. The shell renders server-confirmed player status, unit frames, objective trackers, combat telemetry, hotbars, and quick navigation decks.

Frequent gameplay actions (such as inventory, character sheet, crafting, quests, party view, and map) remain immediately accessible via `HudNav` (`[client/src/xaurion/components/hud/HudMenu.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/35-62)`), while lower-frequency systems (controls, disciplines, companions, dungeons, NPC dialogue, territory, homesteads, research, evidence, chat, contacts, guild, and economy) are organized into the `HudDeck` command menu (`[client/src/xaurion/components/hud/HudMenu.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/90-159)`).

```mermaid
graph TD
    A["UserAction / WindowEvent"] --> B["GameHUDRoot [client/src/xaurion/components/GameHUD.tsx]"]
    B --> C["DesktopHUD [client/src/xaurion/components/GameHUD.tsx]"]
    B --> D["MobileGameHUD [client/src/xaurion/components/MobileGameHUD.tsx]"]
    C --> E["HudNav [client/src/xaurion/components/hud/HudMenu.tsx]"]
    C --> F["HudDeck [client/src/xaurion/components/hud/HudMenu.tsx]"]
    C --> G["HudObjectiveTracker [client/src/xaurion/components/hud/HudObjectiveTracker.tsx]"]
    C --> H["Ax1HpMeter [client/src/xaurion/components/Ax1HpMeter.tsx]"]
    
    classDef code fill:#f5f5f5,stroke:#333,stroke-width:1px;
    class B,C,D,E,F,G,H code;
```
*Diagram 1: HUD Component Hierarchy bridging UI presentation to codebase entities.*

Sources: `[client/src/xaurion/components/GameHUD.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/1-201)`, `[client/src/xaurion/components/hud/HudMenu.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/35-159)`

---

## 2. Authoritative HUD Projection and Readback Pipelines
The client relies on `authoritativeHudProjection.ts` (`[client/src/xaurion/integration/authoritativeHudProjection.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/1-55)`) to parse and validate incoming server state via Zod schemas (`playerReadbackSchema`, `playerResponseSchema`, `questReadbackSchema`, `worldReadbackSchema`).

The core projection function `projectReadback` (`[client/src/xaurion/integration/authoritativeHudProjection.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/44-50)`) evaluates query states and yields explicit projection statuses:
- `waiting`: Query data is undefined and not in error.
- `live`: Data successfully validates against the strict schema.
- `empty`: Valid data meeting emptiness predicates.
- `stale`: Query data is present but marked stale or errored (`[client/src/xaurion/integration/authoritativeHudProjection.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/48-48)`).
- `error`: Schema validation failure or unrecoverable query error (`[client/src/xaurion/integration/authoritativeHudProjection.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/47-47)`).

Missing or malformed payloads never acquire gameplay defaults. Freshness is an explicit query input (`[client/src/xaurion/integration/authoritativeHudProjection.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/43-43)`).

```mermaid
sequenceDiagram
    participant Server as "Server tRPC Endpoint"
    participant Projection as "projectReadback [client/src/xaurion/integration/authoritativeHudProjection.ts]"
    participant HUD as "GameHUD [client/src/xaurion/components/GameHUD.tsx]"

    Server->>Projection: "rawQueryData"
    Projection->>Projection: "schema.safeParse(data)"
    alt Validation Success
        Projection-->>HUD: "Readback{ state: 'live', data }"
    else Validation Failure / Error
        Projection-->>HUD: "Readback{ state: 'error' | 'stale' }"
    end
    HUD->>HUD: "Render Confirmed Readback"
```
*Diagram 2: Authoritative Readback Data Flow.*

Sources: `[client/src/xaurion/integration/authoritativeHudProjection.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/1-55)`, `[client/src/xaurion/components/GameHUD.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/1-201)`

---

## 3. Virtual Joystick and Input Management
Movement and analog vector generation are handled by `VirtualJoystick` (`[client/src/xaurion/components/VirtualJoystick.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/1-69)`). It supports unified pointer events (`onPointerDown`, `onPointerMove`, `onPointerUp`, `onPointerCancel`, `onLostPointerCapture`) across touch devices and desktop form factors (`[client/src/xaurion/components/VirtualJoystick.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/53-63)`).

The component clamps offset coordinates to a maximum radius (`rect.width * 0.34`, `[client/src/xaurion/components/VirtualJoystick.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/33-35)`), normalizes directional components (`forward` and `right`, `[client/src/xaurion/components/VirtualJoystick.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/36-37)`), and invokes the `onMove` callback (`[client/src/xaurion/components/VirtualJoystick.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/40-40)`). When presentation switches occur via `usePcHud`, active pointers are released and visual states are cleanly recentred (`[client/src/xaurion/components/VirtualJoystick.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/15-26)`).

Sources: `[client/src/xaurion/components/VirtualJoystick.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/1-69)`

---

## 4. Sound Manager and Audio Cue Protocol
Audio feedback in the client is coordinated by `SoundManager` (`[client/src/App.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/19-32)`). It listens for window-level custom events such as `aurion:audio-cue` (triggered by progression events like quest completion, `[client/src/xaurion/components/GameHUD.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/163-163)`) and `aurion:audio-toggle` (`[client/src/xaurion/components/hud/HudMenu.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/117-117)`).

The Sound Manager manages spatial and UI audio layers without maintaining local gameplay authority, respecting user volume controls and audio suspension policies across page routes.

Sources: `[client/src/App.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/19-32)`, `[client/src/xaurion/components/GameHUD.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/163-163)`, `[client/src/xaurion/components/hud/HudMenu.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/117-117)`

---

## 5. Core Modals: Character, Inventory, Crafting, Party and World Map
Modals act as projective lenses over server-authoritative databases and state stores. 

For instance, `CharacterModal` (`[client/src/xaurion/components/CharacterModal.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/92-116)`) wraps `Ax1CharacterModal` by invoking `projectConfirmedAx1Character` (`[client/src/xaurion/components/CharacterModal.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/22-89)`). This function transforms receipt-confirmed Aurion progression tracks into the data shape expected by the visual AX1 character/mastery surface (`Ax1VisiblePlayerStats`). Unconfirmed gameplay values are represented explicitly as `NaN` or `0` sentinels, which are rendered as placeholder dashes by AX1 rather than guessed locally (`[client/src/xaurion/components/CharacterModal.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/17-21)`).

Similar adapters govern Inventory, Crafting, Party (`PartyModal`), and World Map (`WorldMapModal`) surfaces, ensuring that all mutations require explicit server confirmation and transaction receipts.

Sources: `[client/src/xaurion/components/CharacterModal.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/1-116)`, `[client/src/xaurion/integration/ax1FullCutover.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/22-43)`

---

## 6. Combat HUD Feedback, Bridges, and Regression Testing
Combat actions and zone state synchronizations are orchestrated by `zoneCombatBridge.ts` (`[client/src/xaurion/integration/zoneCombatBridge.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/1-107)`). 

Key functions include:
- `projectConfirmedZoneSnapshot`: Processes authoritative zone updates (`[client/src/xaurion/integration/zoneCombatBridge.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/33-48)`), dispatching `aurion:confirmed-self-health` events (`[client/src/xaurion/integration/zoneCombatBridge.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/38-43)`) and updating mob positions and player health.
- `acceptConfirmedZoneCombat`: Handles confirmed combat hits and critical strikes (`[client/src/xaurion/integration/zoneCombatBridge.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/50-66)`), triggering floating combat text (`[client/src/xaurion/integration/zoneCombatBridge.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/59-63)`) and authoritative action dispatches (`[client/src/xaurion/integration/zoneCombatBridge.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/61-61)`).
- `rejectPendingZoneAttack`: Translates rejection error codes (such as `COMBAT_TARGET_OUT_OF_RANGE` or `COMBAT_SKILL_COOLDOWN`) into user-facing combat HUD feedback (`[client/src/xaurion/integration/zoneCombatBridge.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/68-72)`).

Rigorous integration and regression testing are codified in `AurionCombatHudRegression.test.tsx` (`[client/src/xaurion/integration/AurionCombatHudRegression.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/1-110)`) and executed in CI via `.github/workflows/aurion-hud-regression.yml` (`[.github/workflows/aurion-hud-regression.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/1-72)`).

Sources: `[client/src/xaurion/integration/zoneCombatBridge.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/1-107)`, `[client/src/xaurion/integration/AurionCombatHudRegression.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/1-110)`, `[.github/workflows/aurion-hud-regression.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/1-72)`

---
