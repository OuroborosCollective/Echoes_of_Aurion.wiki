# GLB Import, Classification and Catalog

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aurion-glb-normalization-backfill.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-glb-normalization-backfill.yml)
- [client/src/pages/GlbUpload.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/GlbUpload.test.tsx)
- [client/src/pages/GlbUpload.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/GlbUpload.tsx)
- [client/src/xaurion/components/AdminGlbMenu.test.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/AdminGlbMenu.test.tsx)
- [client/src/xaurion/components/AdminGlbMenu.tsx](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/components/AdminGlbMenu.tsx)
- [client/src/xaurion/core/AdminService.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/AdminService.ts)
- [client/src/xaurion/integration/ax1AuthorityHud.css](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/ax1AuthorityHud.css)
- [client/src/xaurion/integration/ax1MobilePlayabilityContract.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/ax1MobilePlayabilityContract.test.ts)
- [deploy/aurion-glb-normalization-backfill](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/aurion-glb-normalization-backfill)
- [e2e/glbImport.spec.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/glbImport.spec.ts)
- [package-lock.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/package-lock.json)
- [scripts/backfill-glb-normalization.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/backfill-glb-normalization.ts)
- [scripts/glb-import.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/glb-import.mjs)
- [server/glbAssetClassifier.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbAssetClassifier.test.ts)
- [server/glbAssetClassifier.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbAssetClassifier.ts)
- [server/glbCatalogFamilies.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbCatalogFamilies.test.ts)
- [server/glbImportMariaDb.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbImportMariaDb.test.ts)
- [server/glbImportPlan.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbImportPlan.ts)
- [server/glbImportStore.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbImportStore.ts)
- [server/glbNormalizationBackfillContract.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbNormalizationBackfillContract.test.ts)
- [server/glbSharedSkeletonImportPlan.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbSharedSkeletonImportPlan.test.ts)
- [server/glbSmartUpload.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbSmartUpload.test.ts)
- [server/glbSmartUploadIntegrationContract.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbSmartUploadIntegrationContract.test.ts)
- [shared/glbImportContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/glbImportContract.ts)

</details>



## Purpose and Scope
This page documents the GLB Import, Classification and Catalog subsystem of *Echoes of Aurion*. This pipeline provides server-authoritative ingestion, structural validation, automated classification, normalization, content-addressed file storage, and catalog management for 3D assets (characters, enemies, environment, nature, equipment, and arenas). 

The subsystem spans `server/glbImportStore.ts`, `server/glbAssetClassifier.ts`, `server/glbSmartUpload.ts`, `shared/glbImportContract.ts`, normalization backfill scripts, shared skeleton plans, and the administrative React upload UI (`client/src/pages/GlbUpload.tsx`).

---

## 1. Import Store & Database Persistence Architecture

The import persistence engine is implemented in `server/glbImportStore.ts` and interacts with MariaDB using `mysql2/promise`. It ensures that physical bytes are stored securely, hashed with SHA-256 for content addressing, and tracked via relational tables (`glbAssets` and `glbAssignments`).

```mermaid
graph TD
    Client["ClientUploadUI\n(client/src/pages/GlbUpload.tsx)"] -->|POST /api/admin/glb-smart-upload| SmartUpload["GlbSmartUploadRoute\n(server/glbSmartUpload.ts)"]
    SmartUpload --> Classifier["GlbAssetClassifier\n(server/glbAssetClassifier.ts)"]
    SmartUpload --> PlanBuilder["GlbImportPlan\n(server/glbImportPlan.ts)"]
    SmartUpload --> FileStore["GlbFileStore\n(server/glbFileStore.ts)"]
    FileStore --> Disk[("/var/lib/aurion/glb")]
    SmartUpload --> Store["GlbImportStore\n(server/glbImportStore.ts)"]
    Store --> MariaDB[("MariaDB glbAssets / glbAssignments")]

    classDef default stroke:#000,fill:#fff,color:#000;
```
*Figure 1: Natural Language Space to Code Entity Space mapping for the Smart Upload and Ingestion Pipeline.*

The `GlbImportStore` class orchestrates the persistence of uploaded buffers, verifies expected import plans using SHA-256 digests, and guarantees fail-closed transactional integrity [server/glbImportStore.ts:1-188](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbImportStore.ts#L1-L188). Receipts are validated against Zod schemas defined in `shared/glbImportContract.ts` [shared/glbImportContract.ts:122-139](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/glbImportContract.ts#L122-L139).

Sources: [server/glbImportStore.ts:1-188](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbImportStore.ts#L1-L188), [shared/glbImportContract.ts:122-139](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/glbImportContract.ts#L122-L139)

---

## 2. Asset Classifier & Rig Analysis

The asset classification engine (`server/glbAssetClassifier.ts`) inspects the raw binary structure and JSON chunk of a GLB file without trusting client-supplied metadata [server/glbAssetClassifier.ts:53-74](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbAssetClassifier.ts#L53-L74). It decodes node hierarchies, mesh names, skin counts, and animation clips to determine asset types [server/glbAssetClassifier.ts:125-138](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbAssetClassifier.ts#L125-L138).

| Classification Property | Code Type / Values | Description |
| :--- | :--- | :--- |
| `assetType` | `"character"`, `"enemy"`, `"weapon"`, `"armor"`, `"arena"` | Primary gameplay classification category [server/glbAssetClassifier.ts:9-10](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbAssetClassifier.ts#L9-L10) |
| `worldFamily` | `"environment"`, `"nature"`, `null` | Sub-classification for static world assets [server/glbAssetClassifier.ts:10](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbAssetClassifier.ts#L10) |
| `equipmentSlot` | `GlbEquipmentSlot \| null` | Mapped equipment slot (`weapon`, `shield`, `helmet`, `chest`, etc.) [server/glbAssetClassifier.ts:21](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbAssetClassifier.ts#L21) |
| `lod` | `number \| null` | Detected Level of Detail index (`0` through `3`) [server/glbAssetClassifier.ts:20](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbAssetClassifier.ts#L20) |
| `rigContract` | `SharedHumanoidRigVersion \| null` | Matched shared humanoid skeleton rig version [server/glbAssetClassifier.ts:23](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbAssetClassifier.ts#L23) |

The classifier scans bone names and joint hierarchies to identify standardized humanoids and monster rigs, such as eight-legged spider enemies or standardized player rigs [server/glbAssetClassifier.ts:81-122](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbAssetClassifier.ts#L81-L122).

Sources: [server/glbAssetClassifier.ts:9-138](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbAssetClassifier.ts#L9-L138), [shared/glbImportContract.ts:1-33](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/glbImportContract.ts#L1-L33)

---

## 3. Smart Upload Pipeline & API

The smart upload Express route (`server/glbSmartUpload.ts`) integrates classification, planning, and ingestion. When an administrator uploads a GLB file via `client/src/pages/GlbUpload.tsx`, the file is parsed, validated for magic bytes (`glTF` version 2) [client/src/pages/GlbUpload.tsx:96-112](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/GlbUpload.tsx#L96-L112), structured correctly [client/src/pages/GlbUpload.tsx:122-145](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/GlbUpload.tsx#L122-L145), and transmitted as base64 [client/src/pages/GlbUpload.tsx:76-89](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/GlbUpload.tsx#L76-L89).

```mermaid
graph TD
    BrowserInput["InputFile\n(client/src/pages/GlbUpload.tsx)"] -->|Base64 Payload| ServerRoute["registerGlbSmartUpload\n(server/glbSmartUpload.ts)"]
    ServerRoute --> Decode["decodeValidatedGlbBase64\n(server/adminProtocol.ts)"]
    Decode --> Classify["classifyGlbBase64\n(server/glbAssetClassifier.ts)"]
    Classify --> Plan["buildGlbImportPlan\n(server/glbImportPlan.ts)"]
    Plan --> Ingest["store.ingest\n(server/glbImportStore.ts)"]
    Ingest --> DB[("MariaDB glbAssets")]

    classDef default stroke:#000,fill:#fff,color:#000;
```
*Figure 2: Data flow mapping from client upload input to server-side ingestion and database persistence.*

Sources: [server/glbSmartUpload.ts:1-150](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbSmartUpload.ts#L1-L150), [client/src/pages/GlbUpload.tsx:76-145](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/GlbUpload.tsx#L76-L145)

---

## 4. Normalization Backfill & Migration Governance

To maintain spatial and collision consistency across physical assets, the normalization backfill engine (`scripts/backfill-glb-normalization.ts`) computes bounding envelopes, axis alignments, and scale factors.

```yaml
# Production workflow excerpt for bounded GLB normalization repair
name: Aurion GLB Normalization Backfill
on:
  workflow_dispatch:
    inputs:
      mode:
        description: "Audit first; apply performs the deterministic data repair."
        required: true
        type: choice
        options:
          - audit
          - apply
```
[.github/workflows/aurion-glb-normalization-backfill.yml:1-12](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-glb-normalization-backfill.yml#L1-L12)

The backfill utility operates in two modes (`audit` and `apply`) within the protected production environment, verifying volume mounts at `/var/lib/aurion/glb` [.github/workflows/aurion-glb-normalization-backfill.yml:27-48](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-glb-normalization-backfill.yml#L27-L48).

Sources: [.github/workflows/aurion-glb-normalization-backfill.yml:1-50](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aurion-glb-normalization-backfill.yml#L1-L50), [scripts/backfill-glb-normalization.ts:1-50](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/backfill-glb-normalization.ts#L1-L50)

---

## 5. Shared Skeleton Plans & LOD Catalog Grouping

Assets possessing multiple LOD variants (LOD0 through LOD3) are grouped into logical catalog entries using `server/glbCatalogFamilies.ts`. 

```typescript
export function groupGlbCatalogRows(rows: readonly GlbCatalogRow[]): readonly GlbLogicalCatalogEntry[]
```

The grouping algorithm collapses physical LOD files into a single logical model entry while preserving their individual content-addressed storage URLs and normalization manifests [server/glbCatalogFamilies.test.ts:70-91](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbCatalogFamilies.test.ts#L70-L91). It enforces strict validation: size drift or triangle-count regressions between LOD levels cause the grouper to keep them as standalone entries rather than hiding physical assets [server/glbCatalogFamilies.test.ts:166-184](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbCatalogFamilies.test.ts#L166-L184).

Sources: [server/glbCatalogFamilies.test.ts:1-195](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbCatalogFamilies.test.ts#L1-L195), [shared/glbImportContract.ts:141-178](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/glbImportContract.ts#L141-L178)

---

## 6. Upload UI & Administrative Web Surface

The administrative upload interface is rendered by `client/src/pages/GlbUpload.tsx`. It provides:
- Drag-and-drop and file input handlers for `.glb` binaries up to 24 MiB [client/src/pages/GlbUpload.tsx:24-25](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/GlbUpload.tsx#L24-L25).
- Purpose selection selectors (`auto`, `npc-fallback`, `enemy-fallback`, `world-environment`, `world-nature`, `player-public`, `equipment`) [client/src/pages/GlbUpload.tsx:26-34](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/GlbUpload.tsx#L26-L34).
- Client-side preflight validation of magic bytes and chunk structures [client/src/pages/GlbUpload.tsx:96-145](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/GlbUpload.tsx#L96-L145).
- Responsive mobile and desktop scrolling layout (`glb-upload-scroll-region`) tested via Playwright [e2e/glbImport.spec.ts:28-43](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/glbImport.spec.ts#L28-L43).

Sources: [client/src/pages/GlbUpload.tsx:1-145](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/pages/GlbUpload.tsx#L1-L145), [e2e/glbImport.spec.ts:1-102](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/e2e/glbImport.spec.ts#L1-L102)

---
