# Investigation Journal and Deduction

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aurion-investigation-journal.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-investigation-journal.yml)
- [.github/workflows/aurion-pr-runtime-container-proof.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-pr-runtime-container-proof.yml)
- [client/src/components/InvestigationJournalModal.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/InvestigationJournalModal.test.tsx)
- [client/src/components/InvestigationJournalModal.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/InvestigationJournalModal.tsx)
- [drizzle/0076_aurion_investigation_deduction_receipts.sql](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0076_aurion_investigation_deduction_receipts.sql)
- [server/investigationJournalMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/investigationJournalMariaDb.test.ts)
- [server/investigationJournalPersistence.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/investigationJournalPersistence.ts)
- [server/investigationJournalRouter.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/investigationJournalRouter.test.ts)
- [server/investigationJournalRouter.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/investigationJournalRouter.ts)
- [server/npcInformationPropagation.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/npcInformationPropagation.ts)
- [server/npcInformationPropagationMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/npcInformationPropagationMariaDb.test.ts)
- [shared/investigationClientContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationClientContract.ts)
- [shared/investigationGraphProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationGraphProtocol.test.ts)
- [shared/investigationGraphProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationGraphProtocol.ts)
- [shared/investigationJournalProtocol.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationJournalProtocol.test.ts)
- [shared/investigationJournalProtocol.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationJournalProtocol.ts)

</details>



## Purpose and Scope

This page documents the technical implementation of section 4.4 of the *Echoes of Aurion* codebase: the Investigation Journal, causal investigation graphs, client presentation modals, and server-authoritative deduction validation workflows. Under the Aurion Single Authority principle, players do not hold local truth regarding world lore, rumors, or investigations. Instead, the server projects verified information ecologies (`[shared/investigationJournalProtocol.ts:1-23](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationJournalProtocol.ts#L1-L23)`), constructs deterministic investigation graphs (`[shared/investigationGraphProtocol.ts:1-28](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationGraphProtocol.ts#L1-L28)`), validates player deduction intents, and persists cryptographically secured deduction receipts (`[drizzle/0076_aurion_investigation_deduction_receipts.sql:1-14](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0076_aurion_investigation_deduction_receipts.sql#L1-L14)`).

---

## 1. Protocol Contracts: Rumor Projections, Graphs, and Journals

The investigation subsystem relies on three stacked protocol layers defined in shared packages:
1. **Rumor Projections**: Filters and structures raw NPC information receipts into viewer-visible claims (`[shared/investigationJournalProtocol.ts:33-40](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationJournalProtocol.ts#L33-L40)`).
2. **Investigation Graphs**: Derives deterministic nodes, source classes, and relation edges (`CORROBORATES`, `CONTRADICTS`, `REQUIRES`) from rumor projections (`[shared/investigationGraphProtocol.ts:67-80](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationGraphProtocol.ts#L67-L80)`).
3. **Investigation Journals**: Packages the graph and projection into a readmodel for presentation, bound to a source projection hash (`[shared/investigationJournalProtocol.ts:90-103](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationJournalProtocol.ts#L90-L103)`).

The core derivation function `buildInvestigationJournal` groups claims by canonical keys, computes confidence bands (`journalConfidenceBandSchema`), and attaches contradiction flags (`[shared/investigationJournalProtocol.ts:128-161](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationJournalProtocol.ts#L128-L161)`).

```mermaid
graph TD
    A["RumorProjection"] -->| "buildInvestigationGraph()" | B["InvestigationGraph"]
    B -->| "buildInvestigationJournal()" | C["InvestigationJournal"]
    C -->| "read()" | D["InvestigationJournalModal"]
```
*Sources: [shared/investigationJournalProtocol.ts:33-161](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationJournalProtocol.ts#L33-L161), [shared/investigationGraphProtocol.ts:67-170](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationGraphProtocol.ts#L67-L170)*.

Source classes for clues are derived deterministically from the underlying claim attributes via `deriveSourceClass`:
- Communicated claims map to `HEARSAY` (`[shared/investigationGraphProtocol.ts:132-133](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationGraphProtocol.ts#L132-L133)`).
- World and NPC action receipts map to `WORLD_EVIDENCE` (`[shared/investigationGraphProtocol.ts:134-137](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationGraphProtocol.ts#L134-L137)`).
- Quest receipts map to `DOCUMENT` (`[shared/investigationGraphProtocol.ts:138-139](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationGraphProtocol.ts#L138-L139)`).
- Decision, memory, and semantic graph receipts map to `WITNESS` (`[shared/investigationGraphProtocol.ts:140-144](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationGraphProtocol.ts#L140-L144)`).

*Sources: [shared/investigationGraphProtocol.ts:128-150](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationGraphProtocol.ts#L128-L150)*.

---

## 2. Client Presentation: The `InvestigationJournalModal`

The React component `InvestigationJournalModal` provides a purely projective interface for players to inspect confirmed rumors, configure guidance presentation levels (`whisper`, `plot`, `conspiracy`), and select claims for deduction (`[client/src/components/InvestigationJournalModal.tsx:33-96](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/InvestigationJournalModal.tsx#L33-L96)`).

Key technical invariants enforced in the client component:
- **No Local Truth**: The modal holds no local solved states, invented clues, or independent timestamps. It renders whatever `InvestigationJournal` readmodel the server provides (`[client/src/components/InvestigationJournalModal.tsx:33-41](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/InvestigationJournalModal.tsx#L33-L41)`).
- **Revision Binding**: Selected claim IDs are packaged alongside the journal's `sourceProjectionHash` into an `InvestigationDeductionRequest` (`[client/src/components/InvestigationJournalModal.tsx:87-96](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/InvestigationJournalModal.tsx#L87-L96)`).
- **Selection Caps**: Selections are strictly bounded by `DEDUCTION_MAX_CLAIMS` to prevent oversized payloads (`[client/src/components/InvestigationJournalModal.tsx:82](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/InvestigationJournalModal.tsx#L82)`, `[shared/investigationClientContract.ts:5](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationClientContract.ts#L5)`).

```mermaid
graph TD
    A["InvestigationJournalModal"] -->| "onGuidanceChange()" | B["JournalGuidance"]
    A -->| "toggle(claimId)" | C["SelectedClaimIds"]
    C -->| "onSubmitDeduction()" | D["investigationDeductionRequestSchema"]
    D -->| "submitDeduction" | E["investigationJournalRouter"]
```
*Sources: [client/src/components/InvestigationJournalModal.tsx:33-96](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/InvestigationJournalModal.tsx#L33-L96), [shared/investigationClientContract.ts:1-11](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/investigationClientContract.ts#L1-L11)*.

*Sources: [client/src/components/InvestigationJournalModal.tsx:1-115](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/components/InvestigationJournalModal.tsx#L1-L115)*.

---

## 3. Backend Router and Persistence

The backend exposes investigation journal operations through the tRPC router `investigationJournalRouter`, which enforces authenticated sessions and viewer alignment (`[server/investigationJournalRouter.ts:11-49](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/investigationJournalRouter.ts#L11-L49)`).

```mermaid
graph TD
    A["ClientRequest"] -->| "trpc:investigationJournal.read" | B["investigationJournalRouter"]
    B -->| "readInvestigationJournalForUser()" | C["MariaDB Storage"]
    A -->| "trpc:investigationJournal.submitDeduction" | D["investigationJournalRouter"]
    D -->| "validateAndRecordInvestigationDeduction()" | E["aurionInvestigationDeductionReceipts"]
```
*Sources: [server/investigationJournalRouter.ts:11-49](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/investigationJournalRouter.ts#L11-L49), [drizzle/0076_aurion_investigation_deduction_receipts.sql:1-14](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0076_aurion_investigation_deduction_receipts.sql#L1-L14)*.

### Router Procedures
- `read`: Requires a authenticated user (`protectedProcedure`), verifies that `viewerUserId` matches `ctx.user.id`, and fetches the journal readmodel (`[server/investigationJournalRouter.ts:12-22](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/investigationJournalRouter.ts#L12-L22)`).
- `submitDeduction`: Parses `investigationDeductionRequestSchema`, delegates to `validateAndRecordInvestigationDeduction`, and maps domain errors to standard tRPC error codes (`FORBIDDEN`, `CONFLICT`, `BAD_REQUEST`) (`[server/investigationJournalRouter.ts:24-48](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/investigationJournalRouter.ts#L24-L48)`).

### Persistence Schema
Validated deduction receipts are durably stored in MariaDB using the table schema defined in `aurionInvestigationDeductionReceipts` (`[drizzle/0076_aurion_investigation_deduction_receipts.sql:1-14](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0076_aurion_investigation_deduction_receipts.sql#L1-L14)`). Each receipt enforces a unique `receiptHash` index and indexes actor selections by creation timestamp (`[drizzle/0076_aurion_investigation_deduction_receipts.sql:12-13](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0076_aurion_investigation_deduction_receipts.sql#L12-L13)`).

*Sources: [server/investigationJournalRouter.ts:1-49](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/investigationJournalRouter.ts#L1-L49), [drizzle/0076_aurion_investigation_deduction_receipts.sql:1-14](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/drizzle/0076_aurion_investigation_deduction_receipts.sql#L1-L14)*.

---
