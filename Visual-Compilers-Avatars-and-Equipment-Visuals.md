# Visual Compilers, Avatars and Equipment Visuals

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/aim282-visual-item-geometry.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim282-visual-item-geometry.yml)
- [.github/workflows/aim519-equipment-fit.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/aim519-equipment-fit.yml)
- [.github/workflows/canonical-avatar-profile-regression.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/canonical-avatar-profile-regression.yml)
- [client/src/xaurion/core/AnimatedGlbActor.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/AnimatedGlbActor.ts)
- [client/src/xaurion/core/CanonicalAvatarProfile.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/CanonicalAvatarProfile.test.ts)
- [client/src/xaurion/core/CanonicalAvatarProfile.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/CanonicalAvatarProfile.ts)
- [client/src/xaurion/core/EquipmentFitCompiler.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/EquipmentFitCompiler.test.ts)
- [client/src/xaurion/core/EquipmentFitCompiler.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/EquipmentFitCompiler.ts)
- [client/src/xaurion/core/EquipmentSkinningCompiler.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/EquipmentSkinningCompiler.ts)
- [client/src/xaurion/core/VisualItemGeometryCompiler.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/VisualItemGeometryCompiler.test.ts)
- [client/src/xaurion/core/VisualItemGeometryCompiler.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/VisualItemGeometryCompiler.ts)
- [client/src/xaurion/core/VisualItemMorphologyCompiler.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/VisualItemMorphologyCompiler.ts)
- [client/src/xaurion/integration/EquipmentCatalogProjection.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/EquipmentCatalogProjection.ts)
- [client/src/xaurion/integration/RemotePublicAppearanceProjection.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/RemotePublicAppearanceProjection.ts)
- [docs/game-development-studio-visual-production-and-worldbuilding/deterministic-visual-morphology-grammar.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/game-development-studio-visual-production-and-worldbuilding/deterministic-visual-morphology-grammar.md)
- [docs/godot/MCS_PRIVATE_NPC.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/godot/MCS_PRIVATE_NPC.md)
- [godot-client/actors/modular_npc_visual.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/actors/modular_npc_visual.gd)
- [godot-client/actors/private_mcs_pack_pin.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/actors/private_mcs_pack_pin.gd)
- [godot-client/actors/private_mcs_pack_pin.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/actors/private_mcs_pack_pin.gd.uid)
- [godot-client/tests/test_mcs_invalid_pack_fallback.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_mcs_invalid_pack_fallback.gd)
- [godot-client/tests/test_mcs_invalid_pack_fallback.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_mcs_invalid_pack_fallback.gd.uid)
- [scripts/godot/OFFLINE_PACK_USAGE.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/OFFLINE_PACK_USAGE.md)
- [scripts/godot/export-assets.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/export-assets.mjs)
- [scripts/godot/export-assets.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/export-assets.test.mjs)
- [scripts/godot/private_mcs_acceptance.py](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/private_mcs_acceptance.py)
- [scripts/godot/private_mcs_pack_builder.py](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/private_mcs_pack_builder.py)
- [server/glbEquipmentVisualProjection.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/server/glbEquipmentVisualProjection.test.ts)
- [shared/aurionBrowserHash.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionBrowserHash.ts)
- [shared/aurionCanonicalAvatarContract.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCanonicalAvatarContract.test.ts)
- [shared/aurionCanonicalAvatarContract.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionCanonicalAvatarContract.ts)
- [shared/aurionVisualBladeProfile.test.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionVisualBladeProfile.test.ts)
- [shared/aurionVisualBladeProfile.ts](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionVisualBladeProfile.ts)

</details>



This leaf page details the deterministic visual morphology and geometry compilers, canonical avatar profiles, equipment fitting and surface skinning algorithms, animated GLB actor runtimes, and private Modular Character System (MCS) NPC packaging protocols in Echoes of Aurion.

---

## 1. Deterministic Visual Morphology and Geometry Compilers

The client rendering architecture compiles server-confirmed item descriptors (`VisualItemDescriptor`) into renderable Three.js geometries without querying gameplay statistics or item power levels [client/src/xaurion/core/VisualItemGeometryCompiler.ts:1-36](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/VisualItemGeometryCompiler.ts#L1-L36). The compilation pipeline evaluates morphology recipes [client/src/xaurion/core/VisualItemGeometryCompiler.ts:4-8](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/VisualItemGeometryCompiler.ts#L4-L8) and applies rule-based blade profiles [shared/aurionVisualBladeProfile.ts:1-9](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionVisualBladeProfile.ts#L1-L9) to generate multi-LOD mesh hierarchies [client/src/xaurion/core/VisualItemGeometryCompiler.ts:11-27](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/VisualItemGeometryCompiler.ts#L11-L27).

The compilation logic categorizes equipment into supported weapon families and armor slots [client/src/xaurion/core/VisualItemGeometryCompiler.ts:12-15](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/VisualItemGeometryCompiler.ts#L12-L15). Unsupported categories or malformed metadata fail closed with explicit error classifications (`CATEGORY_UNSUPPORTED`, `WEAPON_FAMILY_UNSUPPORTED`, `ARMOR_SLOT_UNSUPPORTED`) [client/src/xaurion/core/VisualItemGeometryCompiler.ts:28-32](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/VisualItemGeometryCompiler.ts#L28-L32).

```mermaid
graph TD
    A["VisualItemDescriptor"] --> B["compileVisualItemGeometry"]
    B --> C{FamilyValid?}
    C -->|Yes| D["compileVisualMorphologyRecipe"]
    C -->|No| E["UnsupportedVisualItemGeometry"]
    D --> F["resolveBladeProfile"]
    F --> G["THREE.ExtrudeGeometry / Primitive"]
    G --> H["GeneratedVisualItemGeometry"]
```
*Sources: [client/src/xaurion/core/VisualItemGeometryCompiler.ts:1-36](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/VisualItemGeometryCompiler.ts#L1-L36), [shared/aurionVisualBladeProfile.ts:1-9](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/shared/aurionVisualBladeProfile.ts#L1-L9)*

---

## 2. Canonical Avatar Profile and Skeleton Contracts

Avatars and actors are standardized through the canonical avatar contract (`CanonicalAvatarProfile`) [client/src/xaurion/core/CanonicalAvatarProfile.ts:1-9](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/CanonicalAvatarProfile.ts#L1-L9). The runtime extracts structural skeletal configurations from GLB models, mapping bone hierarchies to normalized rest positions [client/src/xaurion/core/EquipmentSkinningCompiler.ts:113-126](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/EquipmentSkinningCompiler.ts#L113-L126).

Key structures include bone definitions with parent-child linkage, normalized rest coordinates, and stable fingerprints that guarantee deterministic behavior across different client architectures [client/src/xaurion/core/EquipmentSkinningCompiler.ts:18-30](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/EquipmentSkinningCompiler.ts#L18-L30).

```mermaid
graph TD
    A["THREE.Group (GLB Model)"] --> B["extractCanonicalAvatarProfile"]
    B --> C["CanonicalAvatarProfile"]
    C --> D["verifyCanonicalAvatarProfile"]
    D --> E["CanonicalAvatarBone[]"]
    E --> F["Skeleton Bone Map & Indexing"]
```
*Sources: [client/src/xaurion/core/EquipmentSkinningCompiler.ts:2-4](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/EquipmentSkinningCompiler.ts#L2-L4), [client/src/xaurion/core/EquipmentSkinningCompiler.ts:76-89](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/EquipmentSkinningCompiler.ts#L76-L89)*

---

## 3. Equipment Fit and Surface Skinning Compilers

Equipment attachment and surface skinning are handled by dedicated compilers that project items onto avatar skeletons without altering server-authoritative world positions or item stats [client/src/xaurion/core/EquipmentSkinningCompiler.ts:7-56](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/EquipmentSkinningCompiler.ts#L7-L56).

The skinning engine (`compileEquipmentSkinning`) computes per-vertex bone influences using normalized segment distance calculations [client/src/xaurion/core/EquipmentSkinningCompiler.ts:128-145](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/EquipmentSkinningCompiler.ts#L128-L145). Influences are quantized to `WEIGHT_UNITS` (65,535) with a strict maximum of 4 influences per vertex [client/src/xaurion/core/EquipmentSkinningCompiler.ts:10-12](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/EquipmentSkinningCompiler.ts#L10-L12).

```mermaid
graph TD
    A["HostSkeleton & SkinnedMesh"] --> B["resolveHostSkeleton"]
    B --> C["canonicalBoneIndices"]
    C --> D["pointSegmentDistance"]
    D --> E["quantizeInfluences"]
    E --> F["EquipmentSkinningContract"]
```
*Sources: [client/src/xaurion/core/EquipmentSkinningCompiler.ts:32-56](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/EquipmentSkinningCompiler.ts#L32-L56), [client/src/xaurion/core/EquipmentSkinningCompiler.ts:91-126](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/EquipmentSkinningCompiler.ts#L91-L126)*

---

## 4. Animated GLB Actors and Runtime Projection

The `AnimatedGlbActor` class manages loaded GLB models, animation mixers, and state-driven pose transitions [client/src/xaurion/core/AnimatedGlbActor.ts:47-71](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/AnimatedGlbActor.ts#L47-L71). Presentation actors operate strictly as projection targets; animation states (`idle`, `walk`, `run`, `attack`, `jump`, `death`, `interact`) never modify server state [client/src/xaurion/core/AnimatedGlbActor.ts:8-17](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/AnimatedGlbActor.ts#L8-L17).

Equipment projections (`EquipmentCatalogProjection`) bridge server-confirmed equipment visual descriptors to active character anchor points [client/src/xaurion/integration/EquipmentCatalogProjection.ts:27-44](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/EquipmentCatalogProjection.ts#L27-L44). Remote public appearances (`RemotePublicAppearanceProjection`) track confirmed zone presences and stream corresponding GLB assets based on LOD distance bands [client/src/xaurion/integration/RemotePublicAppearanceProjection.ts:23-38](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/RemotePublicAppearanceProjection.ts#L23-L38).

```mermaid
graph TD
    A["ConfirmedZonePresence"] --> B["RemotePublicAppearanceProjection"]
    B --> C["selectGlbCatalogLod"]
    C --> D["AnimatedGlbActor"]
    D --> E["THREE.AnimationMixer"]
    E --> F["Bone Transforms & Clips"]
```
*Sources: [client/src/xaurion/integration/RemotePublicAppearanceProjection.ts:23-38](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/RemotePublicAppearanceProjection.ts#L23-L38), [client/src/xaurion/core/AnimatedGlbActor.ts:47-71](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/core/AnimatedGlbActor.ts#L47-L71)*, [client/src/xaurion/integration/EquipmentCatalogProjection.ts:27-44](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/client/src/xaurion/integration/EquipmentCatalogProjection.ts#L27-L44)*

---

## 5. Private MCS NPC Packs and Presentation Isolation

The owner-purchased Modular Character System (MCS 1.0) is proprietary and excluded from the public repository [docs/godot/MCS_PRIVATE_NPC.md:1-5](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/godot/MCS_PRIVATE_NPC.md#L1-L5). The client uses an original Aurion-owned adapter (`modular_npc_visual.gd`) to select cosmetic appearances deterministically from validated `npc:<id>` strings using SHA-256 and fixed versioned palettes [godot-client/actors/modular_npc_visual.gd:1-65](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/actors/modular_npc_visual.gd#L1-L65).

Acceptance scripts (`private_mcs_acceptance.py`) verify the integrity of the private PCK archive against a pinned SHA-256 hash in isolated temporary directories before mounting [scripts/godot/private_mcs_acceptance.py:22-54](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/private_mcs_acceptance.py#L22-L54). Public exports apply strict file filters (`publicProjectCopyFilter`) to strip any private vendor paths [scripts/godot/export-assets.mjs:13-18](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/export-assets.mjs#L13-L18).

```mermaid
graph TD
    A["ModularCharacterSystem.zip"] --> B["private_mcs_acceptance.py"]
    B --> C["inspect_pck & Hash Verification"]
    C --> D["modular_npc_visual.gd"]
    D --> E["Deterministic Cosmetic Recipe"]
    E --> F["Node3D Puppet Instantiation"]
```
*Sources: [docs/godot/MCS_PRIVATE_NPC.md:5-30](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docs/godot/MCS_PRIVATE_NPC.md#L5-L30), [godot-client/actors/modular_npc_visual.gd:23-64](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/actors/modular_npc_visual.gd#L23-L64), [scripts/godot/private_mcs_acceptance.py:22-54](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/private_mcs_acceptance.py#L22-L54)*

---
