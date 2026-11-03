# Inventory, Items, Equipment and Economy

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/issue-502-inventory-mariadb.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/issue-502-inventory-mariadb.yml)
- [client/src/components/GuildBankPanel.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/GuildBankPanel.tsx)
- [client/src/components/GuildGovernancePanel.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/GuildGovernancePanel.test.tsx)
- [client/src/components/GuildGovernancePanel.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/GuildGovernancePanel.tsx)
- [drizzle/0066_aurion_inventory_transaction_kernel.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0066_aurion_inventory_transaction_kernel.sql)
- [e2e/issue502.inventory.spec.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/issue502.inventory.spec.ts)
- [server/aim268GuildGovernance.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim268GuildGovernance.test.ts)
- [server/aim268GuildGovernanceMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim268GuildGovernanceMariaDb.test.ts)
- [server/aim269GuildBankMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim269GuildBankMariaDb.test.ts)
- [server/aurionInventoryBackendAdapter.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionInventoryBackendAdapter.ts)
- [server/aurionInventoryTransactionProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionInventoryTransactionProtocol.test.ts)
- [server/aurionInventoryTransactionProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionInventoryTransactionProtocol.ts)
- [server/confirmedEquipmentVisualReadback.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/confirmedEquipmentVisualReadback.ts)
- [server/databaseUrlGuard.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/databaseUrlGuard.test.ts)
- [server/economy/economicInvariantService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/economy/economicInvariantService.ts)
- [server/economy/economicLedgerContract.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/economy/economicLedgerContract.test.ts)
- [server/economy/economicLedgerPersistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/economy/economicLedgerPersistence.ts)
- [server/economy/ownershipLedger.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/economy/ownershipLedger.ts)
- [server/guildBankStore.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/guildBankStore.test.ts)
- [server/guildBankStore.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/guildBankStore.ts)
- [server/guildGovernanceStore.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/guildGovernanceStore.ts)
- [server/guildGovernanceView.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/guildGovernanceView.test.ts)
- [shared/aurionCapabilityEquipmentGraph.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCapabilityEquipmentGraph.test.ts)
- [shared/aurionCapabilityEquipmentGraph.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCapabilityEquipmentGraph.ts)
- [shared/guildGovernanceView.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/guildGovernanceView.ts)

</details>



## Purpose and Scope
This document specifies the server-authoritative inventory transaction kernel, the Aurion Capability Equipment Graph (ACEG), economic event derivation, ledger conservation invariants, and guild banking custody. All inventory modifications, equipment equip decisions, and economic transfers execute under strict atomic database transactions and produce verifiable cryptographic receipts.

---

## 1. Inventory Transaction Kernel and State Machine
The inventory engine manages player items across legacy `itemInstances` and modern `aurionItemInstancesV2` records. All state transitions enforce exact quantities, unique provenance hashes, and immutable inventory revision tracking.

### Commands and Transaction Protocol
Inventory modifications are driven by deterministic commands (`merge`, `split`, `consume`) defined in `[server/aurionInventoryTransactionProtocol.ts:29-48](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionInventoryTransactionProtocol.ts#L29-L48)`. Every command is paired with an idempotency key and evaluated against the actor's current canonical inventory state (`[server/aurionInventoryTransactionProtocol.ts:137-171](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionInventoryTransactionProtocol.ts#L137-L171)`).

Database concurrency and atomic state updates are handled by `readCanonicalInventoryState` in `[server/aurionInventoryBackendAdapter.ts:96-119]`, which locks player inventory rows via `FOR UPDATE` queries across `itemInstances` and `aurionItemInstancesV2`. Receipts are persisted in the `aurionInventoryReceipts` table (`[drizzle/0066_aurion_inventory_transaction_kernel.sql:24-46](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0066_aurion_inventory_transaction_kernel.sql#L24-L46)`) to guarantee replay safety and eliminate race conditions during concurrent modifications (validated in `[.github/workflows/issue-502-inventory-mariadb.yml:113-114](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/issue-502-inventory-mariadb.yml#L113-L114)`).

```mermaid
graph TD
    Client["Client Intent"] -->|"/v1/ws or tRPC"| Router["server/routers.ts"]
    Router -->|Invoke| Adapter["server/aurionInventoryBackendAdapter.ts"]
    Adapter -->|Lock & Read| DB["MariaDB itemInstances / aurionItemInstancesV2"]
    Adapter -->|Evaluate Command| Protocol["server/aurionInventoryTransactionProtocol.ts"]
    Protocol -->|Generate Receipt| ReceiptTable["drizzle/aurionInventoryReceipts"]
    ReceiptTable -->|Persist State| DB
```
*Figure 1: Natural language to code-space inventory transaction and receipt persistence pipeline.*

### Sources
- `[server/aurionInventoryTransactionProtocol.ts:29-171](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionInventoryTransactionProtocol.ts#L29-L171)`
- `[server/aurionInventoryBackendAdapter.ts:96-119](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aurionInventoryBackendAdapter.ts#L96-L119)`
- `[drizzle/0066_aurion_inventory_transaction_kernel.sql:24-46](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0066_aurion_inventory_transaction_kernel.sql#L24-L46)`
- `[.github/workflows/issue-502-inventory-mariadb.yml:113-114](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/issue-502-inventory-mariadb.yml#L113-L114)`

---

## 2. Equipment Authority and Capability Graph (ACEG)
The Aurion Capability Equipment Graph (`aurion.capability-equipment-graph.v1`) evaluates entity stats, equipment requirements, and over-equip effectiveness metrics (`[shared/aurionCapabilityEquipmentGraph.ts:3-7](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCapabilityEquipmentGraph.ts#L3-L7)`).

### Capability Calculation and Item Eligibility
Entity capabilities are accumulated in a strict canonical source order: permanent stats, skill ranks, profession modifiers, implants, and confirmed active buffs (`[shared/aurionCapabilityEquipmentGraph.ts:211-235](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCapabilityEquipmentGraph.ts#L211-L235)`). 

Equipment eligibility separates hard attribute requirements from soft over-equip penalties (`[shared/aurionCapabilityEquipmentGraph.ts:81-102]`). If an entity's attribute falls short of an item's requirement, effectiveness decays linearly based on `overEquipPenaltyPerPointBps` measured in basis points (`ACEG_FULL_EFFECTIVENESS_BPS = 10_000`) (`[shared/aurionCapabilityEquipmentGraph.ts:5-6](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCapabilityEquipmentGraph.ts#L5-L6)`). Multi-pass ladder resolution (`resolveAcegEquipment`) iteratively equips items as earlier equipment unlocks required stat thresholds (`[shared/aurionCapabilityEquipmentGraph.ts:183-205](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCapabilityEquipmentGraph.ts#L183-L205)`, tested in `[shared/aurionCapabilityEquipmentGraph.test.ts:165-206](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCapabilityEquipmentGraph.test.ts#L165-L206)`).

```mermaid
graph TD
    Snap["AcegCapabilitySnapshot"] -->|computeAcegCapabilities| Caps["canonical Totals Record"]
    Caps -->|resolveAcegEquipEligibility| Eligibility["AcegEligibility Check"]
    Caps -->|resolveAcegOverEquipEffectiveness| Effectiveness["AcegOverEquipEffectiveness BPS"]
    Eligibility & Effectiveness -->|resolveAcegEquipment| Decisions["AcegEquipDecision Ladder"]
    Decisions -->|Verify Hashes| Verified["verifyAcegResolution"]
```
*Figure 2: Natural language to code-space ACEG capability aggregation and multi-pass equipment resolution.*

### Sources
- `[shared/aurionCapabilityEquipmentGraph.ts:3-235](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCapabilityEquipmentGraph.ts#L3-L235)`
- `[shared/aurionCapabilityEquipmentGraph.test.ts:77-206](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCapabilityEquipmentGraph.test.ts#L77-L206)`

---

## 3. Economic Ledger, Derived Events and Invariants
The economic subsystem tracks resource flows, crafting operations, loot drops, and system transactions to guarantee exact monetary and resource conservation across the economy.

### Economic Event Derivation
Economic events are materialized by deriving canonical resource deltas and asset transitions from source operational receipts (such as crafting receipts, loot drops, and market transactions) (`[server/economy/economicLedgerPersistence.ts:41-77]`). Each derived event includes a cryptographically secure source evidence hash (`[shared/aurionEconomicEventContract.ts]`).

### Ledger Auditing and Conservation Invariants
The audit daemon (`auditEconomicLedger`) validates all recorded economic events against global resource supply balances (`[server/economy/economicInvariantService.ts:17-47](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/economy/economicInvariantService.ts#L17-L47)`). It enforces the strict rule that resource deltas across any economic event must sum to zero per resource (`economicResourceImbalances`), prohibiting cross-resource cancellation or unprovable ledger drift (`[server/economy/economicLedgerContract.test.ts:27-34](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/economy/economicLedgerContract.test.ts#L27-L34)`).

### Sources
- `[server/economy/economicLedgerPersistence.ts:41-120](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/economy/economicLedgerPersistence.ts#L41-L120)`
- `[server/economy/economicInvariantService.ts:17-76](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/economy/economicInvariantService.ts#L17-L76)`
- `[server/economy/economicLedgerContract.test.ts:1-43](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/economy/economicLedgerContract.test.ts#L1-L43)`

---

## 4. Guild Banking, Custody and Treasury
Guilds manage shared wealth, resource storage, and item custody through transactional database operations backed by `GuildBankStore` (`[server/guildBankStore.ts]` ).

### Treasury and Item Custody Transactions
Guild bank interactions operate via a strict planning-and-application cycle. Members request operations such as `deposit_points`, `withdraw_points`, or item custody transfers. `GuildBankStore.plan` validates member roles and explicit capability grants (`aurionGuildCapabilityGrants`), creating a temporary execution plan (`[server/guildBankStore.ts:74-108](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/guildBankStore.ts#L74-L108)`). When applied, atomic MariaDB transactions update guild resource ledgers (`aurionGuildResourceLedger`), treasury accounts (`aurionGuildTreasuryLedger`), and item custody records (`aurionGuildItemCustodyLedger`), generating cryptographically linked receipts (`[server/aim269GuildBankMariaDb.test.ts:74-103](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim269GuildBankMariaDb.test.ts#L74-L103)`).

### Sources
- `[server/guildBankStore.ts:1-429](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/guildBankStore.ts#L1-L429)`
- `[server/aim269GuildBankMariaDb.test.ts:10-206](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/aim269GuildBankMariaDb.test.ts#L10-L206)`

---
