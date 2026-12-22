# P12 — M05 + M12 — Android Keyboard, Bengali Phonetic Input & Safe Text Insertion

**Project:** Universal AI Voice & Writing Assistant — Free Android Edition  
**Delivery ID:** `LV-IMPL-12`  
**Prompt Type:** Implementation / self-contained component  
**Sequence:** After P03, P04, P08 and P11 are independently APPROVED.
**Architecture baseline:** Master Architecture v3.0.0 plus only accepted amendments and owner decisions.

## 1. Objective

Implement the custom Android keyboard using `InputMethodService` and the approved View-based keyboard surface, English QWERTY and the approved Bengali Phonetic mapping, toolbar/microphone affordance contract, editor interaction and safe text insertion/rewrite flows. Keep AI/audio invocation behind contracts.

## 2. Required inputs

APPROVED P03, P04, P08 and P11 ZIPs; P02 route/module and interface contracts.

## 3. Exact deliverables

Production keyboard and text-insertion Gradle modules; IME service and manifest contribution; keyboard layouts; Bengali transliteration/mapping engine; editor adapter; composing/selection/batch-edit logic; preview/apply/cancel/undo state machine; standalone test host with mock InputConnection/editor; integration contracts and Android instrumentation test plan/results.

Package form: `<PACKAGE_ID>.zip` using the mandatory implementation ZIP layout in the common contract. `production/` must contain the actual source to integrate; `standalone-test-host/` must compile/test that same source; `integration/` must be deterministic and declarative.

## 4. Scope boundary

M05 and M12 only. Do not implement microphone capture, Whisper, LLM runtime or cloud APIs. Do not silently modify user text. Do not add an unapproved Bengali layout or mapping rule.

## 4A. Mandatory prompt-specific corrections and binding decisions

**Package type:** IMPLEMENTATION.
**Exact upstream inputs:** APPROVED P03, P04, P08 and P11 ZIPs; P02 route/module and interface contracts.
**Approval gate:** All listed upstream agent ZIPs must be independently `APPROVED`. Source reference archives/documents are hash-verified as source inputs, not required to carry an agent approval state. A submitted or agent-claimed-complete upstream ZIP is not approved.
**Binding corrections:**
- P12 exclusively owns the Android `InputMethodService`, English QWERTY/Bengali Phonetic keyboard, `InputConnection` editor adapter, composing text and safe text insertion/rewrite state machine.
- P12 does not request/use microphone or create audio services. It exposes an explicit user-initiated `ImeVoiceAction` contract; P13 owns the actual permission, capture, FGS and audio lifecycle. Consume P04's exact mapping table and tests; do not create a competing transliteration scheme.

## Common execution and delivery contract (mandatory)

You are the assigned delivery agent for **Universal AI Voice & Writing Assistant — Free Android Edition**. This prompt is a complete, standalone work order. Execute only its explicitly assigned work and produce exactly one ZIP. Do not add unrelated features, modules, accounts, telemetry, services, dependencies or scope.

### Authority, scope and decisions
1. **Prompt source of truth:** This revised v2.2.0 P00–P23 prompt set defines the updated task scope, including features deliberately added or changed after Architecture v3.0.0. Architecture v3.0.0 (Markdown/DOCX pair) is the original architecture baseline and must be reconciled, not silently used to erase prompt-added scope. Accepted P00–P07 design packages govern only their declared artifacts; P01 is the sole authority for the product/technical decision register. No later prompt may silently supersede a P01 decision. A proposed change must be submitted as a versioned P01 decision update, independently approved, and then propagated to affected downstream contracts/packages before implementation proceeds.
2. Preserve all existing identifiers where present: `AOD-01–AOD-10`, `D01–D15`, `F01–F50`, `S01–S20`, `TDR-01`, module IDs M01–M19, contract IDs and feature IDs. Never renumber or silently drop an identifier; map it to `LOCKED`, `LOCKED_WITH_VALIDATION_GATE`, `DEPLOYMENT_PREREQUISITE`, `NOT_APPLICABLE` or `SUPERSEDED` with rationale.
3. **Delegated decision authority:** Researchable technical and product-engineering choices are decided in P01 by the lead-architect mandate, supported by current official primary sources. Downstream agents implement the locked decision; do not reopen it or replace it silently. Genuine owner-only data (legal entity/contact, app/package identity where owner-specific, public URLs, account access, credentials, final store submission and live-release authorization) must be marked `DEPLOYMENT_PREREQUISITE` or `OWNER_AUTHORIZATION_REQUIRED`; never invent it. Such prerequisites block only the dependent deployment action, not unrelated design or implementation.
4. A recommendation is not approval. An agent may submit findings and a proposed correction, but cannot self-approve its ZIP or alter another package. Use the package states `SUBMITTED`, `REVIEWING`, `APPROVED`, `CHANGES_REQUIRED`, `BLOCKED`; only the independent reviewer/owner may mark a package `APPROVED`.
5. When source facts conflict, first apply the explicit source precedence above. If a conflict remains, create a conflict record with exact source locators, impact, recommended resolution and affected work. Do not silently change approved product/business rules. A prompt-specific correction in section 4A is binding for this work order.
6. Do not claim code, output, hash, build, test, device behaviour, benchmark, cloud deployment, security validation or publication passed unless it was actually executed and supported by reproducible evidence. Use `PASS`, `FAIL`, `BLOCKED`, `NOT RUN` or `NOT APPLICABLE` precisely.

### Execution, dependency and technology rules
7. Required inputs and upstream packages are exact. Verify package ID, prompt ID, version, SHA-256, approval state, contract hashes and dependency edges before work. Do not substitute another version or “latest” package. If a required input is absent/unapproved/hash-mismatched, stop only the dependent work and submit a `BLOCKED` report; do not guess.
8. Check current official documentation on the execution date for Android SDK/Play policies, Kotlin/Gradle/AGP, provider endpoints/auth, cloud services, model runtime/artifact and relevant licences. Record access date, exact URL, version and compatibility evidence. Pin compatible versions; no dynamic dependency versions (`+`, `latest.release`), deprecated/abandoned libraries, unverified licences or unrelated upgrades.
9. Retain native Android architecture: Kotlin, Android SDK, Jetpack Compose for app UI and Android `InputMethodService` with Android View-based keyboard where specified. Do not introduce a cross-platform/web-app replacement or paid-edition code.
10. Free Edition remains local-first: ordinary typing offline; Whisper/local LLM offline after required model data is downloaded; BYOK network access is direct from device to the selected provider. No company inference proxy or mandatory account for core use.
11. No production secrets, signing private keys, access tokens, certificates, personal user data, audio, transcripts or personal writing may enter a ZIP, source control, test fixture, log, telemetry or crash report. Do not deliver executable Android code (`.dex`, `.jar`, `.apk`, `.so`, native libraries, scripts or plugins) through model CDN payloads; runtime code ships inside the signed app, CDN model artifacts are data/weights only.
12. A feature must never autonomously Send, Submit, Purchase, Execute code or perform an external irreversible action. Text transformations require the explicit Preview/Apply/Cancel/Undo flow. Recording is always visible and user-initiated; no hidden microphone/background capture.

### Single-owner paths and package contracts
13. Follow P02 ownership and dependency graph. Every final repository production path has exactly one owning prompt. Cross-package communication uses versioned public contracts; no direct access to another module’s internals, no circular dependencies and no competing root files. Shared app/root configuration is supplied as a declarative contribution and generated only by P23 from the canonical P08 templates.
14. Every ZIP contains `README.md`, valid `PACKAGE_MANIFEST.json`, `SHA256SUMS`, exact file inventory, source/input package IDs and hashes, produced/consumed contract IDs and hashes, dependencies, limitations, commands actually run and completion report. SHA256SUMS covers every package file except itself. ZIP must pass CRC/integrity validation. Do not place another prompt's ZIP inside your package unless this prompt expressly asks for it.
15. Package layout is specific to the work type; never force a production folder onto a documentation or validation task:
   - P00–P07 `DESIGN`: requested design documents, evidence/source register, README, manifest and checksums only; no app code or Gradle build project.
   - P08, P10–P20 `IMPLEMENTATION`: uniquely owned `production/` source, independent `standalone-test-host/` compiling that exact source, declarative `integration/`, `evidence/`, README, manifest and checksums. Include test-only contract fixtures labelled with exact contract ID/version/hash; never copy fixtures into final production.
   - P09 and P21 `VALIDATION_ONLY`: `validation/` test harness/benchmark artefacts, `standalone-test-host/` where applicable, test fixtures, `evidence/`, README, manifest and checksums. `productionModules=[]` and `ownedProductionPaths=[]`; no production component or copied product source.
   - P22 `RELEASE_ENGINEERING`: owned CI/release scripts/configuration under declared release paths, declarative contributions, release/ops runbooks, validation host/evidence, README, manifest and checksums; no private signing key/account credentials and no undeclared app source ownership.
   - P23 `FINAL_RECONSTRUCTION`: one deterministic archive containing the final repository and complete reconstruction evidence; its package root is the reconstructed project, not a normal component `production/` tree.
16. For implementation packages, the standalone test host must compile/test the exact production source, not a demo rewrite. Fixtures are test-only and carry the precise contract identity/hash they emulate. First-time dependency acquisition may require network/Android SDK; document prerequisites rather than claiming the ZIP is fully offline.
17. Use structured concurrency, lifecycle-aware scopes, cancellation, bounded resources and deterministic cleanup where applicable. Handle process death, permission denial, network loss, low storage, corrupted models, cancellation and device variability for affected components. UI respects TalkBack, font scaling, dark/light themes and English/Bengali localization.

### Locked product invariants
18. Unless a later independently APPROVED P01 decision explicitly supersedes them, preserve these updated project invariants: exactly 14 built-in Writing Modes; Bengali Phonetic keyboard alongside English QWERTY; five-minute maximum recording segments with explicit user Continue and no auto-restart; three selectable Local LLM slots but one resident Local LLM at a time; model download from inside the app with automatic verified registration; Wi-Fi-only model downloads by default with explicit mobile-data override disclosure; AI OFF means no LLM runtime/API call; model payloads contain data/weights only; History OFF by default and 30-day retention when enabled; telemetry/diagnostics OFF by default; manual clipboard action only; independent app/keyboard/speech/output language settings; no automatic Send/Submit/Purchase/Execute.
19. Privacy defaults are identical across all prompts: raw audio temporary/memory-only by default and deleted after processing/cancel/failure; no audio/transcript/selected text/generated text/dictionary/snippet/API key sent to telemetry or crash reports; local user data stays local unless the user explicitly invokes BYOK to a selected provider.

### Independent validation and handoff
20. Test happy paths, error paths, cancellation, concurrency and security boundaries relevant to your scope. Run ZIP integrity, required-file, JSON, UTF-8, file-hash and path-ownership checks. Record exact commands, environment, versions and raw logs. If a test cannot run, state `NOT RUN` or `BLOCKED` and why; never create an empty passing test suite or fabricated evidence.
21. Every output is `SUBMITTED FOR INDEPENDENT REVIEW — NOT SELF-APPROVED.` The independent reviewer decides APPROVED/CHANGES_REQUIRED/BLOCKED. Do not continue downstream work unless its required inputs are APPROVED.
22. Exactly one ZIP per prompt. No nested output ZIP, extra alternate ZIP or unrelated source archive unless the prompt-specific binding expressly defines the final reconstruction ZIP as the P23 package itself.


## 5. Acceptance criteria

IME can be enabled and used on supported devices; composing text, selection, cursor, batch edit and fallback behaviours are tested; sensitive fields disable unsafe features; user changes are reversible as specified; English/Bengali switching is independent of app language; actual IME device tests are evidenced or marked BLOCKED.

The exact production source compiles/tests in its declared standalone host against versioned test-only contract fixtures; the integration contribution declares its unique final Gradle path and dependencies; no path conflict, undeclared feature, secret or copied source exists.

## 6. Execution order and stop conditions

Execution gate: After P03, P04, P08 and P11 are independently APPROVED. The exact upstream input list in section 4A is authoritative. Every required upstream ZIP must be independently `APPROVED` and SHA-256 verified before work begins. If a required package is missing, unapproved, or hash-mismatched, stop the dependent work and submit `BLOCKED`; do not substitute an unapproved version or proceed on an agent completion claim.

Do not continue beyond this prompt. Produce exactly one ZIP and submit it for independent review; do not self-approve.
