# Web Client (xaurion)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.Jules/palette.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.Jules/palette.md)
- [.github/workflows/aurion-home-community-entrypoint.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-home-community-entrypoint.yml)
- [.github/workflows/aurion-pr-runtime-candidate.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-pr-runtime-candidate.yml)
- [.jules/palette.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.jules/palette.md)
- [PLAYCANVAS_EVALUATION.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/PLAYCANVAS_EVALUATION.md)
- [client/src/components/AIChatBox.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/AIChatBox.tsx)
- [client/src/components/CommunityOverlay.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CommunityOverlay.test.tsx)
- [client/src/components/CommunityOverlay.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CommunityOverlay.tsx)
- [client/src/components/DashboardLayoutSkeleton.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/DashboardLayoutSkeleton.tsx)
- [client/src/components/LocalAuthPanel.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/LocalAuthPanel.tsx)
- [client/src/pages/Community.navigation.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Community.navigation.test.tsx)
- [client/src/pages/Community.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Community.tsx)
- [client/src/pages/Home.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Home.test.tsx)
- [client/src/pages/Home.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Home.tsx)
- [client/src/xaurion/components/CraftingModal.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/CraftingModal.tsx)
- [client/src/xaurion/core/MMOEngine.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/MMOEngine.ts)
- [client/src/xaurion/integration/AurionAuthorityHud.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionAuthorityHud.test.tsx)
- [client/src/xaurion/integration/AurionAuthorityHud.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionAuthorityHud.tsx)
- [client/src/xaurion/integration/AurionOpenWorldRuntime.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionOpenWorldRuntime.test.tsx)
- [client/src/xaurion/integration/AurionOpenWorldRuntime.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionOpenWorldRuntime.tsx)
- [client/src/xaurion/integration/aurionAuthorityAdapter.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/aurionAuthorityAdapter.ts)
- [client/src/xaurion/integration/aurionOpenWorldRuntime.css](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/aurionOpenWorldRuntime.css)
- [docs/account-first-entry.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/account-first-entry.md)
- [e2e/aim254.authenticatedMigration.spec.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/aim254.authenticatedMigration.spec.ts)
- [e2e/ax1.ui.spec.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/ax1.ui.spec.ts)
- [e2e/guest-smoke.spec.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/guest-smoke.spec.ts)
- [playwright.config.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/playwright.config.ts)
- [server/aim242AuthorityAdapter.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim242AuthorityAdapter.test.ts)

</details>



The web client (`xaurion`) is a React and Three.js browser application that provides the primary interface for Echoes of Aurion. Built on a strict projection-only architecture, the browser client renders world presentation, handles player input, and manages community overlays while delegating all gameplay, combat, economy, and state truth to the server under the "Aurion Single Authority" principle.

For detailed breakdowns of specific browser client subsystems, refer to the following child pages:
- [Pages, Portal and Community Overlay](Pages-Portal-and-Community-Overlay)
- [MMOEngine and Open World Runtime](MMOEngine-and-Open-World-Runtime)
- [HUD, Input and Modals](HUD-Input-and-Modals)
- [Client Projections of Server State](Client-Projections-of-Server-State)

Sources: [client/src/pages/Home.tsx:75-144](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Home.tsx#L75-L144), [client/src/xaurion/integration/AurionOpenWorldRuntime.tsx:74-122](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionOpenWorldRuntime.tsx#L74-L122)

---

## Pages, Portal and Community Overlay

The browser application is structured around static marketing, community interaction, and authenticated game entry points. Unauthenticated visitors land on `Home.tsx` [client/src/pages/Home.tsx:75-106] or `Community.tsx` [client/src/pages/Community.tsx:20-55], which expose entry CTAs and event listeners for local authentication (`aurion:open-local-auth`) and community panels (`aurion:open-community`) [client/src/pages/Home.tsx:26-34]. 

The `CommunityOverlay` component [client/src/components/CommunityOverlay.tsx:19-104] manages social features such as the signal room chat, forums, guild status, leaderboards, and public asset catalogs via window-event wiring. Social overlays strictly separate social communication and administrative issue submission from authoritative gameplay mutation channels.

For full architectural details, see [Pages, Portal and Community Overlay](Pages-Portal-and-Community-Overlay).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        HomeView["Home Page & Cinematic Landing"]
        CommunityView["Community Portal"]
        AuthPanel["Local Auth Panel"]
        SocialOverlay["Community Overlay Panels"]
    end
    subgraph "CodeEntitySpace"
        Home["client/src/pages/Home.tsx"]
        Community["client/src/pages/Community.tsx"]
        LocalAuth["client/src/components/LocalAuthPanel.tsx"]
        CommunityOverlay["client/src/components/CommunityOverlay.tsx"]
        WindowEvents["window.addEventListener('aurion:open-community')"]
    end
    Home -->|Renders| HomeView
    Community -->|Renders| CommunityView
    LocalAuth -->|Managed by| AuthPanel
    CommunityOverlay -->|Listens via| WindowEvents
```
Sources: [client/src/pages/Home.tsx:26-34](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Home.tsx#L26-L34), [client/src/pages/Community.tsx:20-55](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Community.tsx#L20-L55), [client/src/components/CommunityOverlay.tsx:19-77](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CommunityOverlay.tsx#L19-L77)

---

## MMOEngine and Open World Runtime

The 3D gameplay environment is initialized inside `AurionOpenWorldRuntime.tsx` [client/src/xaurion/integration/AurionOpenWorldRuntime.tsx:74-122], which boots the `MMOEngine` [client/src/xaurion/integration/AurionOpenWorldRuntime.tsx:19] scene graph, camera controllers, and fixed-step frame loop. The runtime uses `RendererFactory` [client/src/xaurion/integration/AurionOpenWorldRuntime.tsx:20] to establish WebGPU or WebGL rendering contexts, complete with WebGL context-loss recovery listeners [e2e/aim254.authenticatedMigration.spec.ts:67-74].

The `aurionAuthorityAdapter` binds the local rendering pipeline to authoritative zone events, routing WASD/touch movement intents and combat skill inputs through confirmed action contracts while ignoring local state fabrication [client/src/xaurion/integration/aurionAuthorityAdapter.ts:23-28].

For full architectural details, see [MMOEngine and Open World Runtime](MMOEngine-and-Open-World-Runtime).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        OpenWorldRuntime["Open World Bootstrap & Lifecycle"]
        EngineLoop["Three.js MMOEngine Scene & Frame Loop"]
        RendererFactory["WebGPU/WebGL Renderer Factory"]
        AuthorityAdapter["Authority Adapter & Command Router"]
    end
    subgraph "CodeEntitySpace"
        Runtime["client/src/xaurion/integration/AurionOpenWorldRuntime.tsx"]
        Engine["client/src/xaurion/core/MMOEngine.ts"]
        Renderer["client/src/xaurion/core/RendererFactory.ts"]
        Adapter["client/src/xaurion/integration/aurionAuthorityAdapter.ts"]
    end
    Runtime -->|Initializes| Engine
    Runtime -->|Creates Renderer| Renderer
    Engine -->|Bound by| Adapter
```
Sources: [client/src/xaurion/integration/AurionOpenWorldRuntime.tsx:19-32](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/AurionOpenWorldRuntime.tsx#L19-L32), [client/src/xaurion/integration/aurionAuthorityAdapter.ts:23-28](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/aurionAuthorityAdapter.ts#L23-L28)

---

## HUD, Input and Modals

The in-game user interface is driven by `AurionAuthorityHud` [client/src/xaurion/integration/AurionAuthorityHud.tsx:50-59] and `GameHUD`, providing player health projections, virtual joystick controls for mobile devices [client/src/xaurion/integration/AurionAuthorityHud.tsx:2], sound effects via `SoundSynthesizer` [client/src/xaurion/integration/AurionOpenWorldRuntime.tsx:29], and shortcut-driven modal dialogs. 

Modals for inventory, paperdoll equipment, character progression, crafting professions, investigation journals, and world maps are conditionally mounted via hotkey bindings (`i`, `c`, `m`, `j`, `q`, `g`) [client/src/xaurion/integration/AurionAuthorityHud.tsx:30]. All actions within modals dispatch tRPC mutations or authoritative commands that require server receipt validation.

For full architectural details, see [HUD, Input and Modals](HUD-Input-and-Modals).

Sources: [client/src/xaurion/integration/AurionAuthorityHud.tsx:1-30], [client/src/xaurion/integration/AurionAuthorityHud.tsx:50-59]

---

## Client Projections of Server State

Client world state is entirely projective, derived from authoritative zone snapshots, asset catalogs, and entity readback schemas. `WorldAssetProjection` [client/src/xaurion/integration/AurionOpenWorldRuntime.tsx:1], `RemotePresenceProjection` [client/src/xaurion/integration/AurionOpenWorldRuntime.tsx:23], and service NPC projections transform server payloads into visual scene elements without holding independent game truth.

Loading screens and group finders handle connection synchronization, public character selection gates [client/src/xaurion/integration/AurionOpenWorldRuntime.tsx:21], and spatial asset verification before releasing the player into active simulation zones.

For full architectural details, see [Client Projections of Server State](Client-Projections-of-Server-State).

Sources: [client/src/xaurion/integration/AurionOpenWorldRuntime.tsx:1-26]

---
