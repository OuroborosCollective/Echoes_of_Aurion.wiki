# Pages, Portal and Community Overlay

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
- [client/src/pages/Account.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Account.tsx)
- [client/src/pages/Community.navigation.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Community.navigation.test.tsx)
- [client/src/pages/Community.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Community.tsx)
- [client/src/pages/Home.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Home.test.tsx)
- [client/src/pages/Home.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Home.tsx)
- [client/src/pages/Operations.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Operations.tsx)
- [docs/AURION_LOCAL_TEST_PACK.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/AURION_LOCAL_TEST_PACK.md)
- [docs/account-first-entry.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/account-first-entry.md)
- [e2e/guest-smoke.spec.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/guest-smoke.spec.ts)
- [playwright.config.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/playwright.config.ts)
- [server/aurionSingleAuthorityArchitecture.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionSingleAuthorityArchitecture.test.ts)
- [server/ax1CombatAuthority.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/ax1CombatAuthority.test.ts)

</details>



## Purpose and Scope

This technical document details the web client portal architecture of *Echoes of Aurion* (`xaurion`). It covers the primary web pages (`Home`, `Community`, `Account`, `Operations`), the local authentication gate (`LocalAuthPanel`), the slide-over social overlay (`CommunityOverlay`), and the window-event wiring that links asynchronous user actions to React component state and tRPC backend mutations. 

The web portal strictly separates social interactions, authentication, community management, and account administration from authoritative zone gameplay. Gameplay simulations and combat run exclusively on the server (`server/`) and project into the 3D WebGPU/Three.js engine; the pages documented here act as the portal gate, account dashboard, and community hub.

---

## 1. Portal Entry Points and Landing Architecture

The web client uses `wouter` for lightweight client-side routing. The root landing page is implemented in `client/src/pages/Home.tsx`, which serves as the cinematic entry point for guests and authenticated explorers [client/src/pages/Home.tsx:75](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Home.tsx#L75).

The Home page features a brand bar, a cinematic hero section with aether/vignette overlays [client/src/pages/Home.tsx:93-150](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Home.tsx#L93-L150), and feature cards detailing the living world persistence, self-acting NPCs, memory/rumor propagation, and combat consequence loops [client/src/pages/Home.tsx:36-73](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Home.tsx#L36-L73).

Navigation triggers in `Home.tsx` dispatch window custom events to open overlays without forcing full page transitions:
- Account access dialogs are triggered by dispatching `aurion:open-local-auth` [client/src/pages/Home.tsx:26-28](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Home.tsx#L26-L28).
- Community panels (`chat`, `forum`, `events`, `assets`, `guild`, `issues`, `leaderboard`) are opened by dispatching `aurion:open-community` with a specific panel identifier in the event detail [client/src/pages/Home.tsx:30-34](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Home.tsx#L30-L34).

The dedicated community page (`client/src/pages/Community.tsx`) mirrors these overlay triggers in a static-accessible layout, reinforcing the social boundary: social writes, forums, and public catalogs are hosted here, while gameplay rules and economic systems remain on the authoritative server [client/src/pages/Community.tsx:20-70](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Community.tsx#L20-L70).

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Guest Visits Landing Page"] --> B["User Clicks Account CTA"]
        A --> C["User Clicks Community Event"]
    end

    subgraph "Code Entity Space"
        B --> D["openAccountAccess() client/src/pages/Home.tsx:26"]
        C --> E["openCommunity('events') client/src/pages/Home.tsx:30"]
        D --> F["window.dispatchEvent('aurion:open-local-auth') client/src/pages/Home.tsx:27"]
        E --> G["window.dispatchEvent('aurion:open-community', {detail}) client/src/pages/Home.tsx:31"]
        F --> H["LocalAuthPanel.tsx useEffect listener"]
        G --> I["CommunityOverlay.tsx useEffect listener"]
    end
```

Sources: `client/src/pages/Home.tsx`, `client/src/pages/Community.tsx`

---

## 2. Authentication Boundary and Session Gate

Authentication in the web portal is managed through `client/src/components/LocalAuthPanel.tsx` and the `useAuth` hook [client/src/pages/Home.tsx:17](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Home.tsx#L17). The authentication panel acts as a modal dialog supporting both local user handle/password registration/login and federated OIDC authentication [client/src/components/LocalAuthPanel.tsx:10-54](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/LocalAuthPanel.tsx#L10-L54).

### Local Authentication Data Flow
When a user submits credentials in `LocalAuthPanel.tsx`, the component invokes tRPC mutation procedures (`trpc.auth.loginLocal` or `trpc.auth.registerLocal`) [client/src/components/LocalAuthPanel.tsx:17-18](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/LocalAuthPanel.tsx#L17-L18). Upon successful authentication:
1. The server issues a secure, httpOnly session cookie.
2. The client verifies same-origin navigation bounds and continues native browser transactions via `navigateBrowser(aurionApiUrl("/api/native-auth/continue"))` [client/src/components/LocalAuthPanel.tsx:33-40](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/LocalAuthPanel.tsx#L33-L40).
3. Federated OIDC logins are initiated via a server-managed PKCE flow triggered by navigating to `/api/oauth/start` [client/src/components/LocalAuthPanel.tsx:46-54](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/LocalAuthPanel.tsx#L46-L54).

### Account Portal (`client/src/pages/Account.tsx`)
Once authenticated, users access `/account` to inspect persisted read-only character profiles, progression tracks, skills, inventories, and guild memberships [client/src/pages/Account.tsx:11-53](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Account.tsx#L11-L53). The Account page coordinates multiple tRPC queries (`player.me`, `player.ui`, `groups.read`, `guild.mine`, `crafting.read`) under strict read-options (`retry: false`, `refetchOnWindowFocus: false`) [client/src/pages/Account.tsx:14-19](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Account.tsx#L14-L19). It also embeds the `PublicCharacterPicker` component for immutable public appearance binding [client/src/pages/Account.tsx:7].

```mermaid
sequenceDiagram
    participant User as "User Browser"
    participant LAP as "LocalAuthPanel.tsx"
    participant TRPC as "tRPC Router auth.*"
    participant Srv as "Express Server Session"

    User->>LAP: Submit Handle & Password
    LAP->>TRPC: mutate(loginLocal / registerLocal)
    TRPC->>Srv: Verify hash & issue httpOnly cookie
    Srv-->>LAP: Success response
    LAP->>User: navigateBrowser('/api/native-auth/continue')
    User->>Srv: Reload session state / client boot
```

Sources: `client/src/components/LocalAuthPanel.tsx`, `client/src/pages/Account.tsx`

---

## 3. Community Overlay Architecture and Window-Event Wiring

The `CommunityOverlay` (`client/src/components/CommunityOverlay.tsx`) provides an accessible slide-over drawer that renders social panels (`chat`, `forum`, `events`, `assets`, `guild`, `issues`, `leaderboard`) [client/src/components/CommunityOverlay.tsx:8,19](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CommunityOverlay.tsx:8,19).

### Window Event Wiring and Lifecycle
`CommunityOverlay` mounts globally and listens to two primary custom window events:
- `aurion:open-community`: Extracts the requested `panel` from event details (`event.detail.panel`), validates the target against allowed community categories, and opens the overlay [client/src/components/CommunityOverlay.tsx:50-72](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CommunityOverlay.tsx#L50-L72). If opened from an active 3D world session, it detects the active WebGL/Three runtime context (`[data-testid="xaurion-open-world-runtime"]`) and adjusts styling accordingly [client/src/components/CommunityOverlay.tsx:61](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CommunityOverlay.tsx#L61).
- `aurion:return-to-tower`: Resets panel state and restores keyboard focus to the element that triggered the overlay [client/src/components/CommunityOverlay.tsx:34-38,73](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CommunityOverlay.tsx:34-38,73).

### Social Boundary Enforcement
The community overlay operates under strict domain separation: it handles social writes, forum discussions (`community.forum.*`), announcements, bug reporting (`createIssue`), and public asset catalogs (`assetSubmissions.publicCatalog`), but explicitly rejects gameplay or economic control actions [client/src/components/CommunityOverlay.tsx:18,79-85](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CommunityOverlay.tsx:18,79-85).

```mermaid
graph TD
    subgraph "Window Event Dispatch"
        E1["window.dispatchEvent(aurion:open-community)"] --> O[CommunityOverlay.tsx]
        E2["window.dispatchEvent(aurion:return-to-tower)"] --> O
    end

    subgraph "CommunityOverlay State Machine"
        O --> V["Validate Panel Type (chat, forum, events, assets, guild, issues, leaderboard)"]
        V -->|Valid| S["Set Active Panel & Focus Modal (role='dialog')"]
        V -->|Invalid| ERR["Reject and display error message"]
        S --> TRPC["Execute tRPC Query (trpc.community.*)"]
    end
```

Sources: `client/src/components/CommunityOverlay.tsx`, `client/src/pages/Community.tsx`

---

## 4. Operations and Administration Consoles

Administrators and operators access the `/ops` route (`client/src/pages/Operations.tsx`) for system diagnostics, moderation, asset reviews, and server synchronization dashboards [client/src/pages/Operations.tsx:55](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Operations.tsx#L55).

### Administrative Capabilities
`Operations` aggregates multiple administrative control surfaces and dashboards:
- **Asset Review & Submission**: `GlbSubmissionReview` handles 3D GLB model uploads (`MAX_GLB_BYTES = 24MB`), classification (`character`, `enemy`, `weapon`, `armor`, `arena`), and review states (`draft`, `approved`, `rejected`, `archived`) [client/src/pages/Operations.tsx:1,5,28-53](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Operations.tsx:1,5,28-53).
- **System Status & Causal Studio**: `SystemStatusDashboard` [client/src/pages/Operations.tsx:16], `CausalStudioDashboard` [client/src/pages/Operations.tsx:17], `SessionReplayVisualizer` [client/src/pages/Operations.tsx:18], and `ArchiveDashboard` [client/src/pages/Operations.tsx:19] monitor causal receipts, tick records, and zone recovery.
- **Global Reconciliation**: `GlobalStateReconciliationDashboard` [client/src/pages/Operations.tsx:21] and `CrossZoneSyncDashboard` [client/src/pages/Operations.tsx:20] track epoch roots and cross-zone transaction consistency.
- **Moderation & Guilds**: `GuildOverviewDashboard` [client/src/pages/Operations.tsx:25] and role-management tools allow administrators (`user.role === 'admin'`) to query players, adjust user roles (`trpc.admin.players.setRole`), and oversee monetization placement configurations [client/src/pages/Operations.tsx:88-98](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/Operations.tsx#L88-L98).

```mermaid
graph TD
    subgraph "Code Entity Space: Operations Routing"
        OP["Operations.tsx"] --> AUTH["useAuth() Check user.role === 'admin'"]
        AUTH -->|Authorized| T["Tabs: Readback, Archiving, Cross-Zone, Global State"]
        T --> TSR["SystemStatusDashboard.tsx"]
        T --> TCS["CausalStudioDashboard.tsx"]
        T --> TGS["GlobalStateReconciliationDashboard.tsx"]
        T --> GSB["GlbSubmissionReview.tsx"]
    end
```

Sources: `client/src/pages/Operations.tsx`

---

## 5. Data Flow and Accessibility Contracts

All portal pages, modals, and authentication panels adhere to strict accessibility and web-standard contracts:
- **Focus Management**: Modals like `LocalAuthPanel` and `CommunityOverlay` trap focus, set `role="dialog"`, declare `aria-modal="true"`, and restore focus to the originating button upon closing [client/src/components/LocalAuthPanel.tsx:65-67](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/LocalAuthPanel.tsx#L65-L67), [client/src/components/CommunityOverlay.tsx:34-38](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/CommunityOverlay.tsx#L34-L38).
- **Loading and Busy States**: Asynchronous network operations use `aria-busy="true"` paired with descriptive button titles and disabled styling (`disabled:cursor-not-allowed`) to distinguish network loading from permission gating [client/src/components/LocalAuthPanel.tsx:47-49](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/LocalAuthPanel.tsx#L47-L49).
- **Reduced Motion Support**: Tactile hover translations (`hover:-translate-y-0.5`) and scale animations (`active:scale-95`) are prefixed with `motion-safe:` to respect user operating system preferences for reduced motion [.jules/palette.md:14-16](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.jules/palette.md#L14-L16).

Sources: `client/src/components/LocalAuthPanel.tsx`, `client/src/components/CommunityOverlay.tsx`, `.jules/palette.md`

---
