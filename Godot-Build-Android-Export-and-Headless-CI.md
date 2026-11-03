# Godot Build, Android Export and Headless CI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/godot-android-bridge-smoke.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/godot-android-bridge-smoke.yml)
- [.github/workflows/godot-android-build.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/godot-android-build.yml)
- [config/godot-toolchain.lock.json](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/config/godot-toolchain.lock.json)
- [deploy/aurion-godot-bridge.environment.template](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/aurion-godot-bridge.environment.template)
- [deploy/aurion-godot-bridge.service](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/aurion-godot-bridge.service)
- [deploy/install-aurion-godot-bridge.sh](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/install-aurion-godot-bridge.sh)
- [deploy/load-aurion-runtime-image.py](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/load-aurion-runtime-image.py)
- [deploy/readback-aurion-godot-bridge.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/readback-aurion-godot-bridge.mjs)
- [deploy/verify-aurion-godot-feed.py](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/verify-aurion-godot-feed.py)
- [docker-compose.godot-feed.yml](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/docker-compose.godot-feed.yml)
- [godot-client/README.md](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/README.md)
- [godot-client/addons/aurion_knowledge_helper/knowledge_index.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_knowledge_helper/knowledge_index.gd)
- [godot-client/addons/aurion_knowledge_helper/knowledge_index.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_knowledge_helper/knowledge_index.gd.uid)
- [godot-client/addons/aurion_knowledge_helper/plugin.cfg](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_knowledge_helper/plugin.cfg)
- [godot-client/addons/aurion_knowledge_helper/plugin.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_knowledge_helper/plugin.gd)
- [godot-client/addons/aurion_knowledge_helper/plugin.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/addons/aurion_knowledge_helper/plugin.gd.uid)
- [godot-client/tests/test_knowledge_index.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_knowledge_index.gd)
- [godot-client/tests/test_knowledge_index.gd.uid](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/godot-client/tests/test_knowledge_index.gd.uid)
- [scripts/godot/android-bridge-smoke.py](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/android-bridge-smoke.py)
- [scripts/godot/android-gradle-link.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/android-gradle-link.mjs)
- [scripts/godot/android-gradle-link.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/android-gradle-link.test.mjs)
- [scripts/godot/android-gradle-stage.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/android-gradle-stage.test.mjs)
- [scripts/godot/check.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/check.mjs)
- [scripts/godot/check.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/check.test.mjs)
- [scripts/godot/export-bridge-smoke.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/export-bridge-smoke.mjs)
- [scripts/godot/fixtures/native-intent-smoke.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/fixtures/native-intent-smoke.gd)
- [scripts/godot/fixtures/test-native-intent-smoke-report.gd](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/fixtures/test-native-intent-smoke-report.gd)
- [scripts/godot/gradle-prerequisites.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/gradle-prerequisites.mjs)
- [scripts/godot/gradle-prerequisites.test.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/gradle-prerequisites.test.mjs)
- [scripts/godot/test_android_bridge_smoke.py](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/test_android_bridge_smoke.py)
- [scripts/godot/verify-evidence.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/verify-evidence.mjs)
- [scripts/godot/verify-gradle-template.mjs](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/verify-gradle-template.mjs)
- [scripts/test_aurion_godot_release_handoff.py](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/test_aurion_godot_release_handoff.py)

</details>



This wiki page covers the tooling, export pipelines, verification checks, and continuous integration workflows associated with the Godot mobile client in `godot-client/` and its supporting automation under `scripts/godot/` and `deploy/`. 

---

## 1. Godot Toolchain and Headless Test Orchestration

The validation of the Godot client runs primarily in headless environments without requiring a physical screen or device. The orchestrator script `scripts/godot/check.mjs` initializes test runs, records execution outputs, hashes generated artifacts, and writes an immutable evidence ledger entry [scripts/godot/check.mjs:1-30](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/check.mjs#L1-L30).

The test suite enforces two main verification layers:
*   **Static Layers**: Utilizing Godot’s parser with `--check-only` and `--script` flags to verify syntax across all `.gd` scripts without booting the engine simulation loop [scripts/godot/check.mjs:42-45](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/check.mjs#L42-L45).
*   **Headless Layers**: Running isolated fixture scripts via `godot --headless --path godot-client --script tests/...` to test network protocols, UI projections, and JNI bridges [scripts/godot/check.mjs:31-81](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/check.mjs#L31-L81).

Evidence files generated during test runs are checked for strict schema conformity and toolchain signature integrity using `scripts/godot/verify-evidence.mjs` [scripts/godot/verify-evidence.mjs:1-53](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/verify-evidence.mjs#L1-L53).

### Toolchain Orchestration Architecture

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["TestOrchestration"] --> B["StaticSyntaxChecking"]
        A --> C["HeadlessScriptFixtures"]
        A --> D["EvidenceLedgerVerification"]
    end
    subgraph "CodeEntitySpace"
        B --> E["scripts/godot/check.mjs:42-45"]
        C --> F["scripts/godot/check.mjs:53-81"]
        D --> G["scripts/godot/verify-evidence.mjs:7-33"]
    end
```
*Sources: [scripts/godot/check.mjs:1-92](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/check.mjs#L1-L92), [scripts/godot/verify-evidence.mjs:1-53](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/verify-evidence.mjs#L1-L53)*

---

## 2. Android Export, Gradle Staging and App Link Integration

Building Android deliverables (such as the Preview APKs and Login regression binaries) requires extracting official Godot export templates, patching Android manifests for App Links, and executing Gradle builds under strict signer requirements.

### Gradle Template Staging and Signer Governance
The export workflow stages export templates via `scripts/godot/android-gradle-link.mjs`, which extracts the template archive into a disposable working directory, validates ZIP entry safety, and injects App Link configurations into `AndroidManifest.xml` [scripts/godot/android-gradle-link.mjs:38-77](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/android-gradle-link.mjs#L38-L77).

For signed login exports, `requireLoginSigner()` validates that explicit environment keys are provided rather than generating ephemeral debug certificates for release gates [scripts/godot/android-gradle-link.mjs:10-18](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/android-gradle-link.mjs#L10-L18).

| Parameter / Variable | Purpose | Enforcement Rule |
| :--- | :--- | :--- |
| `AURION_LOGIN_KEYSTORE_PATH` | Absolute path to release keystore | Must be absolute path [scripts/godot/android-gradle-link.mjs:13](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/android-gradle-link.mjs#L13) |
| `AURION_LOGIN_KEY_ALIAS` | Key alias in keystore | Pattern match `/^[A-Za-z0-9_.-]{2,80}$/` [scripts/godot/android-gradle-link.mjs:14](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/android-gradle-link.mjs#L14) |
| `AURION_LOGIN_SIGNER_SHA256` | Expected SHA-256 fingerprint | Strict 32-byte hex pair format [scripts/godot/android-gradle-link.mjs:15](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/android-gradle-link.mjs#L15) |

### CI Workflow Integration
Continuous integration handles Android builds through `.github/workflows/godot-android-build.yml`, which runs APK readback test modules, bootstraps pinned toolchains (`scripts/godot/bootstrap.mjs` and `bootstrap-android.mjs`), compiles the APK, and uploads artifact bundles [.github/workflows/godot-android-build.yml:1-52](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/godot-android-build.yml#L1-L52).

*Sources: [.github/workflows/godot-android-build.yml:1-84](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/.github/workflows/godot-android-build.yml#L1-L84), [scripts/godot/android-gradle-link.mjs:1-77](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/android-gradle-link.mjs#L1-L77)*

---

## 3. Bridge Smoke Tests and Android JNI Bridge Verification

To ensure native-to-Java interactions operate correctly without running into regressions, the codebase includes bridge smoke tests that compile disposable APKs with isolated configurations (`scripts/godot/export-bridge-smoke.mjs`) and execute real emulator JNI validation (`scripts/godot/android-bridge-smoke.py`).

### Export Bridge Smoke Test Flow
`scripts/godot/export-bridge-smoke.mjs` mutates export presets temporarily to target test architectures (`x86_64`), strips production domain filters, injects smoke test autoloads, and builds a debug APK to check for packaging constraints [scripts/godot/export-bridge-smoke.mjs:1-82](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/export-bridge-smoke.mjs#L1-L82).

Key assertions performed on smoke APKs:
*   Verification of `v2` signing schemes via `apksigner` [scripts/godot/export-bridge-smoke.mjs:68-71](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/export-bridge-smoke.mjs#L68-L71).
*   Absence of unauthorized network permissions (`android.permission.INTERNET` forbidden in strict headless smoke modes) [scripts/godot/export-bridge-smoke.mjs:72](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/export-bridge-smoke.mjs#L72).
*   Confirmation that `libgodot_android.so` is correctly positioned under `lib/x86_64/` [scripts/godot/export-bridge-smoke.mjs:77-78](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/export-bridge-smoke.mjs#L77-L78).

### Emulator JNI Smoke Validation
The Python harness `scripts/godot/android-bridge-smoke.py` manages emulator boot sequences, reads back JSON inspection reports from `files/bridge-smoke.json` using `run-as`, and validates runtime health flags through `validate_report()` [scripts/godot/android-bridge-smoke.py:63-114](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/android-bridge-smoke.py#L63-L114).

*Sources: [scripts/godot/export-bridge-smoke.mjs:1-85](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/export-bridge-smoke.mjs#L1-L85), [scripts/godot/android-bridge-smoke.py:1-139](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/scripts/godot/android-bridge-smoke.py#L1-L139)*

---

## 4. Host Bridge Deployment, Feed Preflight and Readback

The Godot bridge service runs as a systemd managed background daemon (`aurion-godot-bridge.service`) that interfaces between server infrastructure and Godot instances.

### Deployment Scripts and Feed Preflight
Deployment of the bridge is handled by `deploy/install-aurion-godot-bridge.sh`, which verifies preflight security parameters, confirms build manifest hashes, and reloads systemd units [deploy/install-aurion-godot-bridge.sh:1-58](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/install-aurion-godot-bridge.sh#L1-L58). 

Security validations are implemented in `deploy/verify-aurion-godot-feed.py`, ensuring that token files (`/etc/aurion-godot/feed.token`) are owned by root, restricted with `0o440` permissions, and isolated from user drift [deploy/verify-aurion-godot-feed.py:1-57](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/verify-aurion-godot-feed.py#L1-L57).

### Container Readback Verification
The readback harness `deploy/readback-aurion-godot-bridge.mjs` validates the active installation state by inspecting active Docker containers, verifying source code revision matching, testing WebSocket handshake protocols against local feed endpoints, and querying HTTP health check routes [deploy/readback-aurion-godot-bridge.mjs:1-116](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/readback-aurion-godot-bridge.mjs#L1-L116).

### Host Deployment and Verification Architecture

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        H["HostBridgeDeployment"] --> I["FeedPreflightChecks"]
        H --> J["ContainerReadbackValidation"]
        H --> K["WebSocketHealthTesting"]
    end
    subgraph "CodeEntitySpace"
        I --> L["deploy/verify-aurion-godot-feed.py:29-57"]
        J --> M["deploy/readback-aurion-godot-bridge.mjs:50-60"]
        K --> N["deploy/readback-aurion-godot-bridge.mjs:78-84"]
    end
```
*Sources: [deploy/verify-aurion-godot-feed.py:1-95](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/verify-aurion-godot-feed.py#L1-L95), [deploy/readback-aurion-godot-bridge.mjs:1-116](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/readback-aurion-godot-bridge.mjs#L1-L116), [deploy/install-aurion-godot-bridge.sh:1-58](https://github.com/OuroborosCollective/Echoes_of_Aurion/blob/main/deploy/install-aurion-godot-bridge.sh#L1-L58)*

---
