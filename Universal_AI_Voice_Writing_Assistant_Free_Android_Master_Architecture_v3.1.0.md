---
title: "Universal AI Voice & Writing Assistant - Free Android Edition"
subtitle: "Master Product & Engineering Architecture v3.1.0"
date: "17 December 2026"
lang: bn-BD
---

**Document class:** Owner-controlled Product and Engineering Baseline  
**Product:** Free Android Application only  
**Architecture status:** Owner-authorized architecture revision; implementation remains gated by independently approved P00–P07 design ZIPs  
**Delivery structure:** 24 dependency-gated agent prompts (P00–P23) mapped to 19 engineering modules (M01–M19)  
**Reference source:** Universal AI Voice & Writing Assistant v2.2.0 Master Engineering Architecture and Human Product Architecture  
**Platform change:** Windows-first desktop design replaced by Android-native design for this product  
**Date:** 17 December 2026
**Revision:** v3.1.0 — aligned to the owner-authorized 24-prompt quality-assured package v2.2.0

## Table of Contents

0\. Executive Decision Summary  
1\. Product Definition and User Groups  
2\. Product Scope and Complete Feature Inventory  
3\. Service and Data Behaviour  
4\. Android Platform and UX Constraints  
5\. Final System Architecture  
6\. Model Pack and Distribution Architecture  
7\. Keyboard UX and Interaction Specification  
8\. Speech Recognition and Dictation Behaviour  
9\. AI Writing, Providers and Modes  
10\. Local Data, Privacy and Security  
11\. Technology Baseline  
12\. Nineteen Engineering Modules and 24-Agent Ownership Map  
13\. Dependency Graph, ZIP Contracts and Approval Rules  
14\. Cross-Cutting Quality Standards  
15\. Decision Register and Deployment Prerequisites  
16\. Key Risks and Mitigations  
17\. Execution Roadmap  
18\. References, Versioning and Source Alignment

The nineteen detailed module specifications appear in Section 12. Each module includes its purpose, scope, dependencies, deliverables and acceptance criteria.

# 0. Executive Decision Summary

This is the v3.1.0 Master Product & Engineering Architecture for the **Universal AI Voice & Writing Assistant — Free Android Edition**. It is the Free Edition baseline only. The Paid Edition remains a separate product, repository, application identity, release pipeline and commercial programme; it is out of scope.

This revision reconciles the original v3.0.0 architecture with the complete, revised 24-prompt package `Local_Voice_24_Prompt_Quality_Assured_v2.2.0`. Prompt-added and prompt-changed scope is preserved. The 24 revised prompts define the work orders; this architecture defines the product and system model those work orders must implement. The prompt package is not proof that any agent has executed work or that any future application is production-ready.

## 0.1 Locked product and system direction

1. **Native Android application:** Kotlin and Android SDK; Jetpack Compose for the main application UI; Android `InputMethodService` for the custom keyboard. Exact compatible toolchain versions are pinned by P01 and implemented by P08.
2. **Product identity:** Universal AI Voice & Writing Assistant — Free Android Edition. The final Play Store brand assets, reverse-domain application ID, signing identity and owner-controlled repository/account details are deployment prerequisites and must not be invented by an agent.
3. **No mandatory company account:** ordinary typing, local speech after model installation, local LLM use after model installation and public model downloads do not require a company login or company inference account.
4. **Local-first operation:** ordinary keyboard typing works without AI. Whisper and Local LLM inference run on-device after compatible model-data artifacts have been downloaded, verified and registered.
5. **BYOK is direct:** supported cloud-provider requests travel directly from the device to the explicitly selected provider. No company inference proxy receives prompts, transcripts or API credentials.
6. **Three Whisper Speech Packs:** Lite, Balanced and Advanced are three distinct selectable Speech Pack profiles. Exact artifact files, formats, sizes, checksums, licences, runtime compatibility and eligible device profiles are selected in P01, validated by P09/P21 and published by P14 only after approval.
7. **Three Local LLM slots:** `ai_quick`, `ai_balanced` and `ai_advanced` are the three selectable local model slots. A maximum of one Local LLM may be resident in RAM at a time. Downloaded/verified models automatically register; no API key is required to connect a local model.
8. **Model distribution is separate from inference:** the application downloads signed, versioned model data/weights from the P14-owned registry/object-storage/CDN system. Runtime code and native libraries ship inside the signed application; the model CDN must never deliver executable Android code.
9. **In-app model lifecycle:** model selection, explicit download, Wi-Fi-only default, disclosed per-download mobile-data override, resumable transfer, signature/hash/size verification, atomic installation, health-check, activation, update, rollback and deletion are user-visible and recoverable.
10. **Keyboard languages in v1:** English QWERTY and Bengali Phonetic. Bengali Phonetic is a deterministic, versioned mapping specification with test corpus; it is not a machine-learning transliteration guess. Other keyboard layouts are not in v1 unless P01 approves a versioned scope change.
11. **Speech segment cap:** each recording segment has a hard maximum of five minutes. At the limit, capture stops and the user must explicitly choose Continue to start a new segment. There is no silent restart or automatic continuation.
12. **Independent language dimensions:** app UI, keyboard input layout, speech recognition and AI output language are configured independently.
13. **Fourteen built-in Writing Modes:** exactly the fourteen enumerated in Section 9.3. User-created modes are managed separately by Mode Studio; there is no fifteenth built-in mode.
14. **Privacy defaults:** History is OFF by default and retains entries for 30 days when enabled. Telemetry/diagnostics are OFF by default and require explicit consent. Clipboard interaction is manual only; there is no automatic clipboard monitoring/history.
15. **Temporary audio:** raw audio is memory/temporary-file only by default and must be deleted after processing, cancellation or failure according to the approved lifecycle. Audio, transcript, selected/generated text, dictionary entries, snippets and API keys must not appear in telemetry, crash reports or support exports.
16. **AI OFF invariant:** when AI is OFF, no Local LLM runtime and no BYOK API call may be initiated. Dictation must still produce and safely insert the final transcript.
17. **Human confirmation:** every transformation follows Preview → Apply / Cancel → Undo/recovery. No automatic Send, Submit, Purchase, Execute, external irreversible action or silent editor replacement is permitted.
18. **Evidence, not claims:** a submitted agent ZIP is not an approval. Build, test, benchmark, device, security, deployment and publication claims require reproducible evidence. Only the independent reviewer/owner can approve a package.

## 0.2 Release-critical Android constraints

Microphone capture is governed by Android runtime permission, foreground-service type and while-in-use restrictions. Android 14+ applies special restrictions to microphone foreground-service creation when the app is in the background; the current IME exemption from general FGS background-start restrictions does not waive microphone while-in-use restrictions. P09 must test the actual keyboard-originated user action on supported physical devices. If direct initiation is not valid for a supported configuration, the design must use a transparent, user-initiated handoff that satisfies platform rules. Hidden capture, permission bypass and stealth workarounds are prohibited.

Long user-started model transfers should use Android's User-Initiated Data Transfer (UIDT) job on supported API levels when their duration/semantics qualify; short, interruptible transfers may remain on WorkManager. P14/P09 must implement and test the correct path for the chosen `minSdk` and current platform. Do not treat WorkManager as a universal substitute for long user-visible transfers.

As checked on 17 December 2026, Google Play's published requirement for new app submissions and updates from 31 August 2026 is target Android 16 / API 36 or higher. API 37 is not described here as the current minimum requirement. P08/M01 and P22/M19 must re-check the live policy and stable SDK at build freeze and actual submission; target a newer API only when required or when its compatibility and release value are established.

## 0.3 What this architecture does not promise

- It does not guarantee every model can run on every Android device or that all phones can use Advanced packs.
- It does not guarantee universal speech accuracy or support every language without benchmark evidence.
- It does not claim Whisper is inherently token-streaming; live-like progress is produced only through the selected runtime's supported chunking/VAD and interim/stable/final reconciliation strategy.
- It does not force this IME to remain the system default or override Android's keyboard picker.
- It does not use Accessibility Service for general screen scraping or sandbox bypass.
- It does not include Paid Edition subscriptions, billing, cloud STT/LLM inference, or a company admin panel.
- It does not claim zero RAM, CPU, battery, thermal or network impact.
- It does not equate a 10/10 prompt-specification score with a tested, secure, released or production-ready application.

## 0.4 Architecture and agent-delivery relationship

The implementation is divided into 24 prompt work orders, P00–P23, mapped to 19 engineering modules, M01–M19. P00–P07 create design and decision artifacts only; P08–P20 implement uniquely owned components except the two validation-only work orders P09 and P21; P22 owns release engineering; P23 deterministically reconstructs the final repository from exactly 23 approved ZIPs P00–P22. The dependency graph is not a simple one-file-per-module linear sequence. Section 13 is authoritative for exact input packages, package types and gates.

P01 is the sole owner of the product/technical decision register. P02 is the sole owner of final module boundaries, production path ownership and versioned public contracts. P08 is the sole owner of canonical Gradle/root build templates and shared contract SDK. P14 owns both M08 model distribution and M09 Android model-manager paths. P09 and P21 have no production source ownership. P22 owns release/operations paths, not P14's catalogue service implementation. P23 generates final root files and rejects collisions; it may not silently overwrite an approved component.

---

# 1. Product Definition and User Groups

## 1.1 Product vision

Build a reliable Android keyboard that combines standard multilingual typing, voice dictation, selected-text rewriting and professional AI writing. The product must be useful as an ordinary keyboard even when AI is disabled or no LLM is installed. Its differentiation is the combination of:

- a familiar custom keyboard with a centrally placed voice control;
- offline-capable local speech recognition;
- optional local LLM writing;
- optional BYOK API providers;
- task-aware professional writing modes;
- safe, previewable text transformation;
- user-defined modes and workflows;
- personal dictionary and voice snippets;
- local history and privacy controls;
- app-private model storage with automatic runtime integration.

## 1.2 Initial customer groups

1. Sales, business development and revenue users: follow-ups, CRM notes, sales emails and customer communication.
2. AI-first developers and technical users: prompts, bug reports, debugging descriptions and technical documentation. The app writes text; it does not execute code.
3. International freelancers and remote professionals: proposals, client communication, emails, reports and bilingual writing.

Recruiters/HR, agencies, customer support, consultants, legal and finance users are later validation groups. Healthcare is excluded from the general-purpose release; a regulated healthcare product would require a separate programme.

## 1.3 Product principles

- Local-first and user-controlled.
- Visible, user-initiated microphone recording only.
- Meaning-preserving transformation; do not invent facts, prices, commitments, names or promises.
- The currently focused text field is the only intended insertion target.
- Never silently insert into a different field after focus changes.
- No automatic Send, Submit, Purchase, Execute or other external action.
- Keep the base installer small; models are optional downloads.
- Make model size, required storage and compatibility visible before download.
- A model is not Active until signature/hash verification, installation and health test pass.
- Keep source, dependencies and model artifacts license-audited.
- Prefer the smallest maintainable implementation; no speculative abstraction or extra feature.

---

# 2. Product Scope and Complete Feature Inventory

## 2.1 Keyboard features

- Custom Android keyboard/IME.
- English QWERTY as the first/default layout.
- Bengali Phonetic layout in the first release, with deterministic mapping tables and a bilingual expected-output corpus.
- Language switcher available on the keyboard.
- Language and layout management in the main app.
- Standard alphabetic, number and symbol layouts.
- Shift, caps, backspace, enter, space and cursor/editing actions.
- Emoji access and explicit manual clipboard actions only; no automatic clipboard monitoring or clipboard history.
- Keyboard height and theme settings.
- Light/dark themes, haptic feedback and optional key sound.
- Accessible labels and TalkBack support.
- Input-type-aware behaviour for text, number, email, URI and password fields.
- Password/sensitive fields must not be recorded to history, included in AI prompts, or shown in prediction/candidate surfaces.

## 2.2 Voice and speech features

- Microphone button centred in the upper keyboard toolbar.
- Visible Idle, Starting, Recording, Finalizing, Transcribing, Rewriting, Inserting, Completed, Permission Required and Error states.
- Tap to start; tap again to stop.
- Real recording state drives animation; animation must never imply recording if AudioRecord is not active.
- Android microphone permission and compliant microphone foreground-service lifecycle.
- Audio capture and normalization suitable for the selected Whisper runtime.
- Three distinct Whisper Speech Packs.
- Hardware/resource recommendation based on RAM, CPU/ABI, storage, OS/runtime compatibility and measured performance; never screen resolution.
- Model download, pause/resume, retry, cancel, integrity verification, install, update, rollback and removal.
- Offline dictation after a valid Speech Pack is installed.
- Bengali, English and Bengali-English code-switching as primary benchmark cases.
- Language selection, optional language detection, chunking/VAD and interim/stable/final transcript handling.
- Hard five-minute maximum per recording segment; explicit user Continue is required for each next segment; no automatic restart.
- Segment-join/finalization, interruption and recovery semantics are versioned in the P05/P13 audio contract.

## 2.3 LLM and API features

- Three separately downloadable Local LLM packs: Quick, Balanced and Advanced (consumer-facing names are provisional).
- Automatic registration and loading after download/verification.
- Local LLM can be selected independently from Whisper.
- BYOK provider adapters for OpenAI/GPT, Anthropic/Claude, Google Gemini, OpenRouter, DeepSeek, Alibaba Cloud Model Studio/Qwen, Ollama and user-owned compatible/custom endpoints, subject to the accepted P06 provider matrix and current official provider documentation.
- Optional custom local-network endpoint for a user's own local model server.
- API key testing, model selection, endpoint configuration, enable/disable and removal.
- Keys stored only in device-protected storage; they are never sent to the company's Model Catalog service.
- Provider errors, timeouts, rate limits, network loss and usage/cost disclosures.
- The app must clearly explain that ChatGPT/Claude consumer subscriptions do not automatically include API usage. Users need a provider API account/key and provider-side billing as applicable.

## 2.4 AI writing features

- Separate AI ON/OFF control.
- AI Mode selector.
- Fourteen built-in professional modes.
- Mode-specific instructions, tone, language and formatting.
- Streaming response where supported by the chosen provider/runtime.
- Result preview, apply, cancel and safe recovery.
- General Writing fallback must improve clarity, grammar, readability and structure without changing the user's meaning.
- Selected-text rewrite with an explicit instruction and preview.
- Translation and bilingual writing.
- User-defined AI Mode Studio and safe text-only child workflows; user-created modes are schema-bounded and cannot execute code, scripts, plugins or external actions.

## 2.5 Personalization and productivity features

- Personal Dictionary: names, technical terms, domain vocabulary, file paths and protected tokens.
- Voice Snippets: reusable text entries with a user-defined label/trigger phrase and explicit preview/insert action. A Voice Snippet is not a stored voice recording or audio asset.
- Local History OFF by default; when the user enables it, entries are retained for 30 days with user-controlled clear-one/clear-all controls.
- Settings and language preferences.
- Privacy Dashboard showing actual microphone/IME/model/provider/history/telemetry state and which data leave the device for a user-invoked BYOK call.
- Conservative context suggestions using only platform-provided input metadata and explicit user context.
- Android Share Sheet integration as a mobile replacement for the old desktop Browser Extension/Native Messaging workflow.

## 2.6 Explicit Android replacements for Windows-only features

| Windows v2.2.0 feature | Android Free Edition implementation |
|---|---|
| Floating desktop microphone widget | Microphone button centred in the custom keyboard toolbar |
| Global mouse/keyboard hooks | IME key actions, app shortcut and optional Quick Settings/notification actions |
| Foreground window/UI Automation | Current `EditorInfo`, current `InputConnection` and explicit Share Sheet input |
| Clipboard-injection workflow | Primary `InputConnection` insertion; clipboard fallback only when explicitly needed and safely handled |
| Chrome/Edge Native Messaging extension | Android Share Sheet plus system keyboard integration in first release |
| Windows local speech worker and Named Pipe | In-process/native-library or controlled Android worker boundary using JNI; no local TCP listener |
| Windows installer/updater | Google Play AAB, Play App Signing and Play update mechanism |

The above replacements are intentional platform decisions, not omitted features.

---

# 3. Service and Data Behaviour

## 3.1 Free Local mode

- No company account is required for ordinary operation or public model downloads.
- No company Cloud STT or Cloud LLM inference request is made.
- Audio is captured on the device and passed to local Whisper.
- Transcript is kept on-device unless the user explicitly sends text to their selected BYOK provider.
- Local LLM runs on-device.
- Settings, model state, dictionary, snippets and history are local.
- Once a Speech Pack is installed, dictation can work without internet, subject to the Android OS and microphone permission.
- BYOK use requires internet and is billed by the user's provider, not by this app developer.

## 3.2 AI toggle invariant

- AI OFF: transcript is inserted directly; no LLM runtime or API request may be started.
- AI ON + Local LLM selected: transcript/instruction is sent only to the selected local runtime.
- AI ON + BYOK selected: only the minimum required text and instruction are sent directly to the selected provider after a clear disclosure/selection.
- No active provider: show a clear configuration state; do not silently choose a paid API.

## 3.3 Data flow

**Local voice typing:** Microphone → Audio Capture → local audio pipeline → Whisper Runtime → transcript reconciliation → optional Dictionary correction → safe InputConnection insertion.

**Local AI voice writing:** Microphone → Audio Capture → Whisper → transcript → selected AI Mode → selected Local LLM → preview/apply → safe insertion.

**BYOK writing:** Selected text/transcript → mode/instruction builder → provider-specific API adapter → user's provider endpoint → result preview → safe insertion.

**Model download:** Main App Model Store → Catalog/manifest → Object Storage/CDN → temporary app-private file → checksum/signature validation → atomic installation → runtime registration → health test → Active.

No raw audio, transcript, prompt, selected text or API key is sent to the company's Model Catalog/Distribution service.

---

# 4. Android Platform and UX Constraints

## 4.1 Keyboard selection and user control

Android users enable and choose an input method through system settings or the system keyboard picker. The app may guide users to those screens and show setup status. It cannot silently set itself as the default keyboard, block the system picker, or prevent users from switching to another IME.

## 4.2 InputMethodService and InputConnection

- Implement the keyboard using `InputMethodService`.
- Use `onStartInput`/`onStartInputView` to inspect allowed editor metadata.
- Use `EditorInfo.inputType`, options and package context only as limited metadata.
- Use `InputConnection.commitText`, composing APIs, selection APIs and batch edit APIs where appropriate.
- `getSelectedText()` can return null if the connection is invalid or slow. Treat unavailable selection as an expected case.
- Do not assume every third-party editor supports every InputConnection operation.
- Re-check the current connection and selection before applying a rewrite. If the target changed or cannot be verified, cancel replacement and offer Copy/Share/Preview fallback.
- Do not use Accessibility Service as a general screen scraper or as a way to bypass app sandboxing.

## 4.3 Microphone and foreground-service lifecycle

- Request `RECORD_AUDIO` from a visible main-app Activity during onboarding, with clear explanation.
- Declare the microphone foreground-service type and its required permission when the service is used.
- Start microphone capture only in a valid, user-initiated lifecycle.
- Test direct recording initiation from the visible IME on Android 14–17 and major OEM skins.
- If the OS refuses a direct IME-originated microphone FGS start, use a transparent and user-initiated recording handoff that satisfies lifecycle rules; do not attempt stealth/background workarounds.
- Always show a keyboard recording indicator and system notification where required.
- Stop capture on explicit stop, cancellation, fatal permission loss, invalid lifecycle or unrecoverable error.
- Handle phone calls, audio focus interruptions, microphone contention, app process death and device sleep.

## 4.4 Android 17 and Google Play target policy

At the 17 December 2026 source check, Google Play's published submission requirement effective 31 August 2026 is Android 16 / API 36 or higher for new apps and updates. Android 17 / API 37 may become the required target at a later policy milestone; this architecture does not pre-claim API 37 as the current minimum. P08/M01 must pin a mutually compatible stable toolchain and target SDK after checking the policy on implementation start. P22/M19 must re-check the exact current policy and release SDK before submission. [Google Play target API policy](https://developer.android.com/google/play/requirements/target-sdk)

Android 17 also introduces separate background-audio hardening for audio playback, audio-focus and volume APIs. This is not a blanket statement that microphone capture is a playback feature. The app must audit any audio-focus/playback calls it actually uses and test them against the Android 17 lifecycle rules. Microphone capture remains separately controlled by `RECORD_AUDIO`, the microphone foreground-service type and while-in-use restrictions. [Android 17 background audio hardening](https://developer.android.com/about/versions/17/changes/bg-audio)

The exact supported Android minimum API, ABI matrix and device classes are a P01 decision supported by P09 measurement, not a value to guess in an agent prompt. The currently published Play submission minimum is not the same thing as the app's minimum supported runtime API.

## 4.5 Language support model

Treat these as separate dimensions:

1. **App UI language:** translated menus/settings/help.
2. **Keyboard input layout:** physical/virtual key arrangement and composition rules.
3. **Speech language:** Whisper language code/model support and benchmarked recognition.
4. **AI output language:** language requested from Local LLM or BYOK provider.

Release 1 benchmark baseline: English, Bengali and Bengali-English code-switching. Additional speech benchmarks: Hindi, Urdu and Filipino/Tagalog. Additional keyboard layouts must be phased. Languages requiring complex composition/conversion (for example, Chinese/Japanese/Korean) need dedicated input-engine design and are not completed merely by changing a key map.

---

# 5. Final System Architecture

## 5.1 Logical architecture

```text
ANDROID USER
   |
   +--> Main Android Application (Jetpack Compose)
   |       |-- Onboarding / IME setup / permission education
   |       |-- Model Store / download / installed-model status
   |       |-- BYOK provider settings and local-model selection
   |       |-- Built-in Writing Mode selection
   |       |-- Mode Studio / Dictionary / Voice Snippets
   |       |-- History (disabled by default) / Settings / Privacy Dashboard
   |       `-- Android Share Sheet intake (explicit user action)
   |
   +--> Custom Android Keyboard (`InputMethodService`)
           |-- English QWERTY + Bengali Phonetic
           |-- Standard typing / editor-type handling
           |-- AI ON/OFF + selected Writing Mode
           |-- Central microphone voice-action surface
           `-- Safe InputConnection adapter (M12)
                    |
                    +--> User-initiated ImeVoiceAction contract
                    |       `--> Audio/Capability subsystem (M06/M07)
                    |              |-- Permission + mic FGS lifecycle
                    |              |-- Five-minute segment cap / explicit Continue
                    |              |-- Bounded PCM / temporary audio cleanup
                    |              `--> Versioned completed-audio handoff
                    |                       `--> Whisper Runtime + Speech Pipeline (M10/M11)
                    |
                    +--> Writing Orchestrator (M15)
                    |       |-- Exactly 14 built-in modes
                    |       |-- Meaning / protected-token validation
                    |       |-- Local LLM runtime (M13)
                    |       |     |-- ai_quick
                    |       |     |-- ai_balanced
                    |       |     `-- ai_advanced
                    |       |       (maximum one model resident in RAM)
                    |       `-- BYOK provider adapters (M14)
                    |             |-- OpenAI / GPT
                    |             |-- Anthropic / Claude
                    |             |-- Google Gemini
                    |             |-- OpenRouter / DeepSeek
                    |             |-- Alibaba Cloud Model Studio / Qwen
                    |             `-- Ollama / user-owned compatible endpoint
                    |
                    `--> Preview -> Apply / Cancel -> Undo/recovery

LOCAL DATA & DEVICE SECURITY
   |-- Room / SQLite and feature-owned data models
   |-- DataStore preferences
   |-- Android Keystore-backed secret protection (key lifecycle in P01/P07)
   |-- App-private model files (no model files in public shared storage)
   |-- History OFF by default / 30 days when enabled
   `-- Redacted, opt-in diagnostics only

MODEL DISTRIBUTION (P14 M08/M09; NO INFERENCE)
   |-- Model Registry / signed catalogue API
   |-- Staging + production object storage
   |-- CDN with immutable artifact versions / Range support
   |-- Release publisher / signature / rollback / deprecation / monitoring
   `-- Android catalogue verifier / resumable download / atomic install

RELEASE OPERATIONS (P22 M19)
   |-- CI release workflow / reproducible AAB / SBOM
   |-- Signing integration via external secret/KMS service
   |-- Production promotion and model publish/rollback runbooks
   `-- Owner-authorized Play submission and staged rollout
```

## 5.2 Runtime and ownership boundaries

- **App shell (P10/M03):** Compose navigation, onboarding, design tokens, app-language selection and permission education. It does not own the keyboard, History, Privacy Dashboard, Mode Studio or recording implementation.
- **IME and safe insertion (P12/M05+M12):** owns `InputMethodService`, English QWERTY, Bengali Phonetic, editor metadata, composing text, selection/rewrite state machine and `InputConnection` writes. It exposes only a user-initiated `ImeVoiceAction` contract; it does not own microphone permission or capture.
- **Audio and capability (P13/M06+M07):** owns `AudioRecord`, microphone foreground service, permission/session state, five-minute segment lifecycle, bounded PCM, hardware profiling and temporary-audio deletion.
- **Speech (P15/M10+M11):** owns the selected native/runtime adapter and speech pipeline. It accepts only the versioned completed-audio handoff from P13 and returns transcript state/results.
- **Writing orchestration (P18/M15):** owns provider-neutral transformation contracts, exactly 14 mode definitions, protected-token and meaning-preservation checks, response validation and preview result contract.
- **Local inference (P16/M13):** owns local runtime, three local model slots and single-resident-model lifecycle. It does not own the model catalogue or downloader.
- **BYOK adapters (P17/M14):** own provider capability registry, endpoint/auth/request-response adapters and direct device-to-provider calls. It does not own secret persistence; P11 provides secure storage primitives.
- **Personalization (P19/M16):** owns Mode Studio, dictionary, protected tokens and Voice Snippets. It does not own built-in mode behavior or generic persistence primitives.
- **History/settings/privacy (P20/M17):** owns History domain records, search, retention, Settings and Privacy Dashboard. It does not own generic DB/crypto primitives.
- **Generic data/security (P11/M04):** owns database bootstrap, migration framework, generic persistence and secure storage primitives. Domain entities and feature-specific migrations remain with their unique feature owners (P19/P20).
- **Model management (P14/M08+M09):** owns model registry service, catalogue, publishing/signing/rollback, storage/CDN configuration and Android model downloader/installer. It is not an inference backend.
- **QA (P09/M02 and P21/M18):** validation-only. Neither may own final production paths or silently patch product source.
- **Release operations (P22/M19):** owns release CI/operations contributions and runbooks. It operates the P14 model service but does not own P14's registry/API/IaC implementation.
- **Final root composition (P23):** deterministic reconstruction only. P23 generates root/settings/build configuration from P08 templates and declarative component contributions; no last-ZIP-wins or silent edits.

## 5.3 Repository structure and path ownership

The following is a logical module view, not a pre-assigned file-path contract:

```text
android-free-edition/
├── app-shell/                  # P10 / M03
├── data-security/              # P11 / M04 generic primitives only
├── ime-keyboard/               # P12 / M05 + M12
├── audio-capability/           # P13 / M06 + M07
├── model-distribution/         # P14 / M08 service + M09 Android client
├── speech-runtime-pipeline/    # P15 / M10 + M11
├── local-llm-runtime/          # P16 / M13
├── byok-providers/             # P17 / M14
├── writing-modes/              # P18 / M15
├── personalization/            # P19 / M16
├── history-settings-privacy/   # P20 / M17
├── release-operations/         # P22 / M19
├── validation/                 # P09 / P21 test-only outputs; not production
├── docs/                       # accepted design/decision/contracts/reports
└── root build/settings files   # P08 templates; generated by P23
```

P02 is the sole authority for the canonical module catalogue, namespace/package layout, public contract IDs/versions, final production paths, permitted dependencies and path owner. P08 exclusively owns canonical Gradle root/build logic, wrapper, version catalog baseline and shared contract SDK modules. P10–P20 own only the unique production paths P02 assigns. P09/P21 own no production path. P22 owns only declared release/CI/operations paths. P23 rejects any duplicate path claim and creates the final repository root from P08 templates plus approved declarative contributions. Do not create every directory in advance or let two ZIPs own the same file.

---

# 6. Model Pack and Distribution Architecture

## 6.1 Application bundle versus downloaded model data

The Play-distributed APK/AAB contains the complete application logic, Kotlin/Java code, native runtime libraries, adapters, verification public key, model schemas, and minimum required runtime assets. Large Whisper and Local LLM model weights are not bundled in the base application. They are downloaded as versioned model-data artifacts from the P14-owned distribution service.

The model CDN is a data/weights channel only. It must never serve `.dex`, `.jar`, `.apk`, `.aab`, `.so`, native executable libraries, scripts, plugins or replacement application code. New runtime code is delivered only as a signed app release through the approved Android distribution channel.

The ordinary keyboard remains usable without a speech model. Local voice dictation becomes available after the user downloads and verifies at least one supported Speech Pack. Model selection and download happen inside the app; once a pack passes verification, installation and health checks, it is automatically registered and selectable without manual file paths or API keys.

## 6.2 Distribution topology and ownership

P14 owns the full M08+M09 vertical slice in separate, uniquely assigned paths:

1. **Registry/catalogue:** schema, API/static catalogue endpoint, versioning, cache rules and compatibility metadata.
2. **Storage/CDN:** staging and production object storage, immutable artifact paths, CDN configuration/IaC, cache controls and correct Range/ETag semantics. Provider and region are selected by P01; P14 must not silently substitute a vendor or region.
3. **Release publisher:** model validation, metadata generation, checksum calculation, signature envelope, licence/attribution checks, promotion state, rollback, deprecation and monitoring tools.
4. **Android client:** catalogue retrieval, embedded public-key verification, model selection, network policy, resumable transfer, file verification, atomic install, registry update, health check and model lifecycle UI.

P22 owns the release/operations runbook and owner-authorized production promotion using P14-owned service and infrastructure. P22 must not create a competing catalogue service or duplicate P14 IaC. Model files/weights are not included in agent ZIPs or the reconstructed source repository except small, clearly licensed synthetic test fixtures when strictly necessary.

## 6.3 Type-specific model manifest schema

The catalogue uses discriminated metadata. Common fields may include `modelId`, `packId`, `modelVersion`, `releaseChannel`, model type, runtime ID and supported runtime-version range, artifact format, immutable HTTPS URL or approved signed URL, exact `sizeBytes`, SHA-256 digest, signature reference, ABI/hardware profile, minimum application version, licence identifier/source/attribution, compatibility notes and release status.

**Speech-only metadata** includes validated language identifiers/claims, audio input format/sample rate requirements, supported task/decoder characteristics, artifact/runtime compatibility and benchmark references. Language availability is not claimed solely because the upstream model advertises it; shipped claims require project evaluation.

**LLM-only metadata** includes tokenizer identity/version, chat template/request format, context and input/output limits, memory/profile requirements, runtime format, and quantization only when the chosen runtime/model requires or supports it. Quantization is conditional, not a universal required field/value for every model.

Speech metadata must not be required to contain LLM-only fields, and LLM metadata must not be required to contain speech-only fields. P01/P06 define the exact schema and migration rules; P14 implements the accepted schema. Every schema field must be typed, validated and versioned.

## 6.4 Catalogue signatures and artifact verification

P01 selects the exact signing algorithm, key type, canonicalization and signature-envelope format after checking official platform/library compatibility. The selected envelope must avoid self-referential signing: the signed canonical payload is distinct from the signature bytes and must have an unambiguous serialization. P14 implements the accepted envelope and must not invent or silently change the algorithm. Private signing material remains in an external CI secret manager or KMS; no private key is included in the app, agent ZIPs or source repository. The app contains only the corresponding public verification key(s) and key-rotation/revocation metadata as designed.

Every artifact is rejected unless signature, schema, model type, version, exact size, SHA-256, runtime compatibility, ABI/hardware profile, application minimum and licence/attribution checks pass. A cryptographic verification result does not itself certify model quality or license rights; these are separate release gates.

## 6.5 Android download lifecycle and network policy

Model-download lifecycle:

`NOT_INSTALLED → QUEUED → DOWNLOADING → PAUSED/RETRYING → VERIFYING → INSTALLING → HEALTH_CHECK → ACTIVE`

Failure/cancel states include `INSUFFICIENT_STORAGE`, `NETWORK_ERROR`, `HTTP_ERROR`, `HASH_MISMATCH`, `SIGNATURE_INVALID`, `UNSUPPORTED_RUNTIME`, `LICENCE_REJECTED`, `INSTALL_FAILED`, `HEALTH_CHECK_FAILED` and `CANCELLED`.

Required behaviour:

- Download requires an explicit user action from the Model Store. Before start, show exact artifact size, current free space, update temporary-space needs, device profile, compatibility, language/quality claims and licence notice.
- **Wi-Fi-only is the default.** A mobile-data override is permitted only after a clear, per-download or clearly scoped user confirmation explaining the size/data impact. Do not silently change the network default.
- For long, user-initiated transfers on Android 14/API 34+ where applicable, prefer the platform UIDT job with its required visible notification and JobScheduler contract. Use WorkManager for short/interruptible or deferrable work where that is the correct Android option. P14/P09 must document API-specific compatibility and fallback behaviour. [Android UIDT documentation](https://developer.android.com/develop/background-work/background-tasks/uidt)
- Use HTTP Range only with correct server/CDN Range, ETag and If-Range semantics. Persist a transfer journal and resume only from a validated byte boundary; revalidate final size/hash/signature after completion.
- Download to a temporary private file. Never open a partial artifact as a runtime model.
- Install atomically and keep the prior Active version until the replacement passes health-check. A failed update must not destroy a known-good Active version.
- Check free space before, during and before activation; account for old+new coexistence during update.
- Support explicit pause/resume/cancel/retry/delete; prevent deleting a model in use; coordinate unload before replacement/removal.
- App-private internal storage is the v1 default. No public shared storage. Uninstall removes app-specific model files; communicate that re-download is required after reinstall.

## 6.6 Release activation and status gates

A model may move through `DRAFT → VALIDATED → STAGING → PROMOTION_READY → ACTIVE → DEPRECATED/REVOKED`. P14 cannot mark a real production model Active merely because a catalogue entry exists. For speech artifacts P15 supplies an exact runtime/artifact release record; for LLM artifacts P16 supplies its exact runtime/artifact release record. P21 verifies cross-package integrity, compatibility and security evidence. Only then may P22 execute a production promotion after the owner explicitly authorizes that specific operation. Missing artifact records, licence evidence, tests or owner authorization leave the record non-active.

## 6.7 Whisper Speech Pack profiles

The three user-facing profiles remain Lite, Balanced and Advanced. Exact filenames, artifact formats, hashes, sizes, quantization (where applicable), model licences, language coverage and eligible hardware profiles are P01 decisions supported by P09 measurements. P14 publishes only approved artifact release records; P15 implements the selected Whisper runtime/adapter and speech pipeline. Advanced may be withheld/hidden on unsupported device classes. Selection is based on measured CPU/ABI, RAM, storage, thermal behavior, runtime support and latency—not screen resolution or marketing tier labels.

Initial evaluation baseline: English, Bengali and Bengali-English code-switching. Other language claims require an explicitly documented benchmark protocol, dataset/licence review and P01 approval.

## 6.8 Local LLM slots and pack profiles

The three stable slot IDs are `ai_quick`, `ai_balanced` and `ai_advanced`. Each slot records a configured model selection and a lifecycle state such as configured, downloading, verified, installed, loaded, active, unavailable or failed. The app may store multiple downloaded model files if supported by storage policy, but it must keep **no more than one Local LLM resident in RAM at once**. Model switching unloads/releases the previous resident model before loading the next unless the selected runtime proves another safe behavior and P01 approves it.

Exact model names, parameter sizes, artifact formats, runtime compatibility, tokenizer/template, context limit, quantization, licence and minimum device profile are chosen by P01 with P09 performance evidence and P16 runtime tests. A user-downloaded model auto-registers after verification; it does not require the user to enter an API key. Local LLM inference remains offline and is not proxied through company servers.

---

# 7. Keyboard UX and Interaction Specification

## 7.1 Keyboard surface and language layouts

- Production keyboard is an Android `InputMethodService`; standard app UI is Compose. The keyboard must follow P04's specification and P12's implementation.
- English QWERTY and Bengali Phonetic are the v1 layouts. Layout selection is independent of app UI language and speech recognition language.
- Bengali Phonetic must be deterministic and versioned. P04 defines an explicit mapping table including multi-character sequences, ambiguity/priority, punctuation, digits, conjuncts, vowel signs, backspace, cursor movement and composition. It also supplies bilingual test corpora with expected transliteration and an explicit unsupported-case list. P12 implements the accepted table and tests; it must not create an alternative mapping system.
- Standard alphabetic, numeric and symbol layouts; shift/caps, backspace, enter, space, punctuation and cursor/edit operations. Editor action must respect `EditorInfo` metadata.
- Handle text, number, phone, email, URI, multiline and password/sensitive editor types. Password/sensitive fields must not enter prediction/history/AI or be captured by Voice Snippets.
- Theme, height, haptic/sound preferences, TalkBack semantics and font/layout scaling are defined in P03 and implemented by the relevant owner.

## 7.2 Toolbar and voice action boundary

The microphone control is centered in the upper keyboard toolbar. The keyboard displays a user-initiated voice action, but P12 does not request microphone permission or start capture. It dispatches a versioned `ImeVoiceAction` to P13. The actual audio subsystem owns permission, microphone state, foreground service and recording lifecycle. The UI state must reflect actual capture status, never just a button animation.

## 7.3 Recording visual states

Supported states include Idle, Starting, Recording, SegmentLimitReached, AwaitingContinue, Finalizing, Transcribing, Rewriting, Inserting, Completed, PermissionRequired, Interrupted, Cancelled and Error. Every state has an accessible label and a valid next-action contract. `Recording` may be displayed only when capture is confirmed active. At five minutes, audio capture stops; the user must explicitly choose Continue to start another segment.

## 7.4 Safe text input and rewrite

P12 owns current-editor identity, composing region, selection snapshot, `InputConnection` commit/replace, cursor restoration and safe insertion. Before replacing text it validates the editor/selection; it revalidates immediately before Apply. If the connection is unavailable, focus changed or selected text cannot be verified, cancel automatic replacement and provide Preview/Copy/Share fallback. Undo/recovery is explicit. No Accessibility Service is used to read arbitrary screen content.

---

# 8. Speech Recognition and Dictation Behaviour

## 8.1 Audio capture and segment pipeline

- P13/M06 owns microphone permission, AudioRecord, foreground-service coordination, actual recording state, bounded buffer, interruption handling and temporary-audio cleanup. P15/M10–M11 owns the Whisper runtime adapter and transcription pipeline.
- Use the sample-rate/channel format required by the P01-selected Whisper runtime; the design target may be mono 16 kHz PCM after validated resampling, but runtime requirements govern the exact adapter contract.
- Use bounded PCM buffers, explicit VAD/chunking policy and cancellation-safe native calls. No unbounded audio accumulation.
- One active capture session at a time. Stop/release the microphone on stop, cancel, permission revocation, fatal lifecycle loss, audio interruption or unrecoverable error.
- Each segment has a hard five-minute maximum. At the ceiling capture must stop. The user must explicitly Continue to start the next segment; no silent/automatic restart. P05 defines how multiple segments are joined/finalized and how interruptions, app process death, permission loss, cancellation and temporary file deletion behave.
- Raw audio is memory/temporary-file only by default; delete after processing, cancellation or failure. Do not retain audio for History or telemetry.

## 8.2 Live-like transcript behaviour

- Produce interim hypotheses only where supported by the selected runtime/pipeline. Reconcile overlapping windows to prevent duplication.
- Promote text to stable/final only under the accepted reconciliation policy. Speculative interim output is not silently committed into the editor.
- On Stop, finalize the complete user-approved segment sequence. If finalization fails, show the recoverable state and do not insert incomplete text without confirmation.
- Do not describe the system as true streaming unless the chosen model/runtime explicitly supports it and P09/P15/P21 evidence verifies it.

## 8.3 Recognition profiles, languages and validation

- Speech language is Auto only if evaluated; otherwise provide an explicit language selection. English, Bengali and Bengali-English code-switching are the initial benchmark baseline.
- P01 owns the launch support decision; P09/P15 measure WER/CER or a suitable equivalent, latency, RAM, CPU and thermal behavior. A model's theoretical language support does not equal a product-supported language claim.
- Punctuation, capitalization, number formatting, paragraph segmentation and personal-dictionary correction are versioned behaviours. Dictionary corrections must preserve protected names, URLs, file paths, code identifiers and technical tokens unless explicitly configured.
- Users may cancel before insertion. P12 inserts only final text into the currently verified editor through the safe text contract.

---

# 9. AI Writing, Providers and Modes

## 9.1 Provider selection and routing

The user explicitly chooses one active inference target: Local LLM or a configured BYOK provider. There is no silent fallback between local and remote inference, or between cloud providers. Any change requires a user-visible choice. AI OFF must short-circuit before runtime/provider initialization or request creation.

## 9.2 Supported BYOK provider matrix

The v2.2.0 prompt scope requires adapters for:

- OpenAI / GPT
- Anthropic / Claude
- Google Gemini
- OpenRouter
- DeepSeek
- Alibaba Cloud Model Studio / Qwen
- Ollama local/LAN endpoint
- User-owned compatible/custom endpoints, within the accepted capability and security matrix

P06 defines the supported capability/feature matrix; P17 implements it. Provider names do not imply that every API feature is identical. Authentication, request schema, streaming, model naming, rate limits, response/error handling and regional endpoint rules must be sourced from current official documentation on execution date.

For Alibaba Cloud Model Studio/Qwen, provider model discovery endpoints and generation Base URLs are separate concepts and must be represented as distinct maps. The correct region-specific host for discovery must not be assumed to be the generation request URL. P06/P17 must document tested region-to-host mapping and unsupported combinations.

## 9.3 Endpoint and credential security

- Public remote providers require HTTPS. Redirects must be rejected or strictly constrained to the same trusted origin; credentials must never be forwarded across origins.
- User-owned local/LAN Ollama HTTP is an explicitly configured exception only, with a clear network-scope warning/confirmation and strict endpoint validation. This does not create a general allowance for insecure remote HTTP.
- Normalize and validate URL scheme, host, port and path; enforce response-size/time limits and safe parsing. Apply DNS/IP checks where appropriate. Client-side validation is not server-side SSRF protection.
- API keys are stored only through P11's approved Keystore-backed secure-storage interface. Keys are never added to telemetry, logs, crash reports, backups, model catalogue requests or agent ZIPs. Keystore limitations on a rooted or runtime-compromised device must be disclosed truthfully.
- BYOK requests go directly from the device to the selected provider; no company inference proxy, catalogue service or telemetry system receives prompt/response content.
- Explain provider-side API billing/rate limits. A consumer ChatGPT/Claude/Gemini subscription must not be represented as automatically including API credits unless official provider terms explicitly say so.

## 9.4 Fourteen built-in modes

Exactly these fourteen built-in modes are in v1:

1. Professional Email
2. Chat & Messaging
3. Freelance Proposal & Client Communication
4. LinkedIn & Professional Networking
5. Developer Prompt
6. Bug Report & Debugging
7. Technical Documentation
8. Sales Follow-up & CRM Notes
9. Recruiter & HR Communication
10. Agency & Business Communication
11. Meeting Notes & Action Items
12. Document & Report
13. Translation & Bilingual Writing
14. General Writing fallback

Each mode defines purpose, system instruction, input requirements, output format, tone options, language policy, safe defaults, examples/test fixtures and unsupported behaviours. P18/M15 owns built-in definitions and provider-neutral orchestration. There is no fifteenth built-in mode; user-created modes belong to P19/M16.

## 9.5 Meaning preservation and safe transformations

- Preserve facts and intent. Do not fabricate names, dates, prices, citations, commitments, outcomes or promises.
- Missing information is marked or requested; it is not guessed.
- Developer Prompt writes text prompts only and never executes code or tools.
- Meeting Notes cannot invent attendees, decisions or action owners. Sales/CRM notes cannot fabricate outcomes.
- Translation preserves meaning and flags ambiguity.
- Every transformed output goes through Preview → Apply / Cancel → Undo/recovery; no automatic sending, submission, purchase, code execution or unrelated-field modification.
- P12 owns editor apply/undo. P18 owns provider/runtime-neutral transformation and validation contracts. P16/P17 provide inference implementations.

## 9.6 AI Mode Studio

User-created modes are schema-bounded configuration and text-only workflow definitions. P19 owns create/edit/duplicate/delete/reset, pin/hide/reorder, instructions, language/tone/format, safe child stages, version history and validated import/export. Do not support arbitrary executable plugins, scripts, shell commands, unrestricted network tools or external actions.

---

# 10. Local Data, Privacy and Security

## 10.1 Data ownership and storage defaults

| Data category | Owner | Storage / default behaviour |
|---|---|---|
| Model catalogue metadata and install registry | P14 Android client with P11 generic storage primitives | Cache/Room metadata; no personal writing content |
| Model weights | P14/M09 | App-private internal storage; persistent until user deletes or uninstalls; excluded from unsafe cloud backup |
| API keys | P11/M04; used by P17/M14 | Keystore-backed encrypted storage; never sent to company services |
| App preferences | P11 generic primitives; P20 settings domain | DataStore/local |
| Built-in mode definitions | P18/M15 | App resources/versioned definitions |
| Custom modes, dictionary, protected tokens and Voice Snippets | P19/M16 | Local feature-owned persistence; Voice Snippets store reusable text only, not audio |
| History | P20/M17 | OFF by default; 30-day retention when enabled; user may clear one/all |
| Raw audio | P13/M06 | Memory/temporary file only by default; deleted after processing/cancel/failure |
| Transcript and generated text | P15/P18/P20 feature flow | Memory by default; saved to History only when user enabled it; no company upload except explicit BYOK content sent directly to chosen provider |
| Diagnostics/telemetry | P07/P20/P22 | OFF by default; explicit opt-in only; non-content operational events; no user content or secrets |

P11 owns generic database bootstrap, migrations, encryption primitives, backup exclusions and redaction utilities. P19 and P20 own their feature-specific domain schemas and migrations under P02's unique path ownership. Do not place all feature-owned records in one generic P11 domain module.

## 10.2 Privacy invariants

- Ordinary typing, local speech and local inference remain on-device. Public model catalogue requests carry no user prompts, transcripts, selected text or API keys.
- Raw audio is temporary and must be deleted after process, cancellation or failure. Do not persist audio by default.
- History is disabled by default. When enabled, retention is 30 days. Explicit clear-one/clear-all and purge-failure states must be visible and tested.
- Telemetry and diagnostics are disabled by default and enabled only by explicit user consent. If enabled, they may contain only minimal non-content operational events. No audio, transcript, selected text, generated text, AI prompt, dictionary entry, snippet, API key or authentication secret may be emitted.
- Clipboard use is manual only. No polling, monitoring or automatic clipboard history.
- A BYOK request transmits only the user-selected necessary text/instruction directly to the selected provider after a clear user-controlled invocation/disclosure.
- No data is silently backed up or exported. Secrets and model weights are excluded from unsafe backup; export/import has explicit schema and sensitive-data rules.

## 10.3 Security controls

- TLS for public remote service traffic; explicit and narrow private-LAN Ollama HTTP exception as defined in Section 9.3.
- Signed catalogue/manifest with P01-selected algorithm/envelope and app-embedded public verification key; SHA-256/size verification for each artifact.
- Immutable model artifact versions, key rotation/revocation design and rollback procedure.
- Keystore-backed API-key encryption with clear compromise limitations; no secrets in source, ZIPs, logs, telemetry, crash reports or backups.
- Provider endpoint normalization, redirect/origin control, credential non-forwarding and safe response-size/time limits.
- Least-privilege Android manifest. No `QUERY_ALL_PACKAGES` or broad visibility absent a separately accepted justification. No broad Accessibility Service or arbitrary screen scraping.
- Password/sensitive fields excluded by default from speech, AI, snippets and History.
- P08 pins and audits dependencies; P21 validates vulnerabilities, licences, SBOM inputs, signing/configuration and native binaries.

## 10.4 Privacy Dashboard

Show the actual—not static or aspirational—state of microphone permission, current IME enabled/selected status, downloaded/verified Speech Pack, active LLM slot/runtime, selected BYOK provider and endpoint class (never its secret), what text leaves the device during BYOK, History enablement/retention, telemetry consent, downloaded model storage, deletion actions and open-source/model licence notices.

## 10.5 Telemetry and diagnostics

The Free app must work with telemetry and diagnostics disabled. Enabling operational telemetry requires explicit consent. P01 must define the exact retention limit before any opt-in telemetry service is enabled. Until that value is locked and P21 validates consent, redaction, minimization and deletion, telemetry remains disabled. Diagnostics exports are user-initiated and redact content/secrets by default.

---

# 11. Technology Baseline

The architecture locks the platform and integration boundaries below. Exact versions, libraries, native runtime selection, model format, cryptographic signature algorithm, Android minimum API and model artifacts are not guessed here: P01 must research and lock every researchable engineering choice using execution-date official primary sources; P09 supplies measured feasibility evidence; P08 pins the accepted toolchain; P14/P15/P16/P17 implement their accepted technology selections. A dependent implementation cannot proceed with a missing or unapproved P01 decision.

| Layer | Architecture constraint | Final selection / evidence owner |
|---|---|---|
| Main application | Kotlin, Android SDK, Jetpack Compose | P01 pins stable compatible versions; P08 implements |
| Keyboard | Android `InputMethodService`; native Android keyboard surface | P04 specification; P12 implementation |
| Android minimum API / ABI / device matrix | Must be evidence-based, not guessed | P01 locks; P09 measures; P21 verifies |
| Target API | Must meet live Google Play policy at submission; API 36 is published minimum as of 17 Dec 2026 | P08 and P22 re-check live policy; see Section 4.4 |
| Audio capture | Android `AudioRecord` with compliant microphone FGS/lifecycle | P01/P05 decision; P09 physical feasibility; P13 implementation |
| Speech runtime | A pinned, licence-reviewed on-device Whisper runtime; native code ships in the app if selected | P01/P06 choose; P09 benchmarks; P15 implements |
| Speech models | Three distinct approved Speech Packs | P01 exact artifact selection; P14 distribution; P15 runtime |
| Local LLM runtime | One selected primary runtime; no dual-runtime creep without approved P01 change | P01 selects using official evidence and P09 benchmark; P16 implements |
| Local LLM models | Three slots; one resident model at a time; type-specific manifest fields | P01 exact models/artifacts; P14 distributes; P16 runs |
| BYOK | Provider-specific adapters, direct device-to-provider requests | P06 matrix; P17 implements and validates official endpoints |
| Local persistence | Room/SQLite and DataStore as selected baseline candidates | P01 confirms/pins; P11 implements generic primitives |
| Secret protection | Android Keystore-backed encryption; explicit compromised-device limits | P01/P07 select algorithm/lifecycle; P11 implements; P17 consumes |
| Network | P01-selected current compatible HTTP stack; HTTPS for public providers; explicit LAN exception | P01 selects; P14/P17 implement their own scoped clients |
| Model transfer | UIDT for qualifying long user-initiated transfer on supported API; WorkManager for appropriate short/deferrable tasks | P01/P09 validate; P14 implements |
| Model hosting | Object storage + CDN and catalogue service; specific vendor/region/cost ceiling selected by P01 | P14 implements; P22 operates |
| CI / build | Reproducible Android build, pinned dependencies, lint/tests/SBOM | P01 toolchain decision; P08 implements; P22 release integration |
| App distribution | Android App Bundle and Google Play, subject to owner credentials/approval | P22 prepares; owner authorizes live actions |

Hard rules: no dynamic dependency versions (`+`, `latest.release`), deprecated/abandoned libraries, unverified licences, unrelated runtime additions or cross-platform replacement. Do not introduce Flutter, React Native, Electron, Tauri, .NET MAUI or Windows code into this Free Android repository. Do not add a server inference backend or company API proxy. Do not download executable runtime code through model distribution. P01 records chosen option, rejected alternatives, official source URLs/access dates, version/compatibility, rationale, risks, validation gate, downstream prompts/modules and migration consequence for each decision.

---

# 12. Nineteen Engineering Modules and 24-Agent Ownership Map

The 19 engineering modules remain the product/system decomposition. The 24 prompts P00–P23 are the delivery decomposition. They are not 24 separate applications and do not each own an entire Mxx module independently. One prompt may own multiple related modules (for example P12 owns M05+M12; P14 owns M08+M09). P09/M02 and P21/M18 are validation-only and own no final production paths. P23 is final reconstruction and is not an additional feature module.

## 12.0 Prompt-to-module responsibility map

| Prompt | Type | Module / responsibility | Final production ownership |
|---|---|---|---|
| P00 | DESIGN | Source/architecture understanding audit | None; design documents only |
| P01 | DESIGN | Product foundation and sole decision register | None; decision authority only |
| P02 | DESIGN | M01–M19 domain boundaries, contracts and path ownership catalogue | None; canonical design catalogue |
| P03 | DESIGN | M03 UX, app shell/navigation, Compose design system and onboarding specification | None; screen/route specification |
| P04 | DESIGN | M05/M12 IME keyboard, Bengali Phonetic and safe insertion specification | None; mapping/interface specification |
| P05 | DESIGN | M06/M07 audio capture, hardware capability and M10/M11 speech pipeline specification | None; audio/Whisper specification |
| P06 | DESIGN | M08/M09 model catalogue/download architecture, M13 local LLM and M14 BYOK provider specification | None; model/provider design |
| P07 | DESIGN | Security, privacy, threat model, test strategy and release acceptance | None; security/privacy design |
| P08 | IMPLEMENTATION | M01 repository/build/CI/shared contracts | Canonical Gradle/root templates and shared contract SDK only |
| P09 | VALIDATION_ONLY | M02 Android feasibility, runtime/device benchmark | None; `productionModules=[]` |
| P10 | IMPLEMENTATION | M03 app shell/navigation/design system/onboarding | Unique P02-assigned app-shell paths |
| P11 | IMPLEMENTATION | M04 generic local data/security primitives | Unique generic persistence/security paths; not feature History/Mode records |
| P12 | IMPLEMENTATION | M05 keyboard + M12 safe insertion | Unique IME/keyboard/editor adapter paths |
| P13 | IMPLEMENTATION | M06 audio lifecycle + M07 capability manager | Unique audio/hardware paths |
| P14 | IMPLEMENTATION | M08 registry/backend/storage/CDN/publisher + M09 Android downloader | Unique model-distribution service/IaC/client paths |
| P15 | IMPLEMENTATION | M10 Whisper runtime + M11 speech pipeline | Unique speech runtime/pipeline paths |
| P16 | IMPLEMENTATION | M13 Local LLM runtime and three-slot lifecycle | Unique local inference paths |
| P17 | IMPLEMENTATION | M14 BYOK cloud/LAN provider adapters | Unique provider adapter paths |
| P18 | IMPLEMENTATION | M15 exactly 14 built-in modes and orchestrator | Unique mode engine/prompt resources paths |
| P19 | IMPLEMENTATION | M16 Mode Studio, dictionary, protected tokens and text snippets | Unique personalization paths |
| P20 | IMPLEMENTATION | M17 History, search, settings and Privacy Dashboard | Unique History/settings/privacy paths |
| P21 | VALIDATION_ONLY | M18 integration/security/performance/accessibility QA | None; `productionModules=[]` |
| P22 | RELEASE_ENGINEERING | M19 release engineering and production operations | Declared release/CI/operations paths only |
| P23 | FINAL_RECONSTRUCTION | Deterministic reconstruction of complete Android repository | Complete assembled repository output; no component `production/` ownership |

## 12.1 Module execution and acceptance rules

Each agent executes only its prompt-specific scope, produces exactly one ZIP and submits it for independent review. The dependency graph—not the numeric prompt order alone—controls readiness. Independent branches may proceed only after all exact upstream inputs are approved and only when P02 path ownership prevents overlap. Agents may not self-approve, redefine P01 decisions, change another package's source, or silently expand scope.

## M01 — Project Foundation, Repository Governance and CI Baseline

**Purpose:** Establish a reproducible, minimal Android repository without implementing product features.

**Scope / tasks**
- Verify the GitHub repository is dedicated to the Free Android Edition and inspect all existing files before editing.
- Set repository name, package-ID placeholder and branding placeholders without inventing the final reverse-domain ID.
- Pin stable Kotlin, Android Gradle Plugin, Gradle, Compose BOM, Android SDK/NDK and Java toolchain versions after compatibility check.
- Configure `libs.versions.toml`, dependency locking/verification strategy and reproducible build policy.
- Create minimal `app` bootstrap and only the initial Gradle modules required for dependency boundaries.
- Configure Debug/Release variants, lint, formatting, static analysis, unit test and instrumentation test foundations.
- Add GitHub Actions for clean checkout, dependency resolution, build, unit tests, lint and artifact upload.
- Add CODEOWNERS/review expectations, issue/PR templates, secret scanning, dependency/licence report and branch protection documentation.
- Create Architecture Decision Record (ADR) template, module report template, change-request process and known-limitations register.
- Record current Play target API policy; do not lock a stale SDK patch.

**Explicit exclusions:** no keyboard, microphone, Whisper, LLM, model download, API provider or AI mode implementation.

**Deliverables:** clean repository; pinned toolchain; minimal launchable app; CI workflows; dependency/licence inventory; setup guide; architecture ADRs; M01 audit report.

**Acceptance criteria**
- Clean clone can sync/build without manual undocumented steps.
- Debug and Release build succeed on approved CI environment.
- Automated lint/unit-test baseline passes.
- No secrets or model weights are committed.
- All dependency versions are pinned and license inventory exists.
- P01 has locked the minimum API/ABI/device matrix and target-SDK approach with current official evidence; P08 pins exact compatible versions. No technical OPEN/TBD or dynamic dependency remains at P08 close.
- No later-module feature has been added.

## M02 — Critical Android Feasibility and Integration Proofs

**Purpose:** Prove the highest-risk Android platform integrations before full feature implementation.

**Scope / tasks**
- Build an isolated POC IME that can be enabled and selected by the user.
- Test the central keyboard mic tap against real `InputMethodService` lifecycle.
- Test permission granted/denied/revoked cases.
- Test starting/stopping microphone capture from the visible keyboard on Android 14, 15, 16 and 17 physical devices.
- Validate microphone Foreground Service declaration, type, permission, notification and while-in-use behaviour.
- Record exact failure modes and vendor differences; design the compliant visible handoff fallback if direct IME initiation is blocked.
- Build whisper.cpp Android NDK/JNI POC using at least one multilingual Whisper artifact from app-private storage.
- Run a minimal Bengali, English and code-switch sample and record actual latency/RAM/CPU/temperature on test devices.
- Run an LLM POC using LiteRT-LM Kotlin Android API and a comparison POC using llama.cpp/GGUF only if needed to decide runtime.
- Download a non-executable test artifact from a staging CDN using Range/resume; verify hash and install to app-private storage.
- Verify runtime loads only model data and does not dynamically download `.dex`, `.jar` or `.so` code.

**Dependencies:** Approved P05, P06, P07 and P08 ZIPs; P01 platform/runtime/model constraints embedded in accepted design artifacts.

**Deliverables:** Validation-only POC source/tools under `validation/` and `standalone-test-host/`; reproducible steps; physical-device matrix; microphone/IME lifecycle report; Whisper feasibility report; LLM runtime benchmark evidence; local-fixture model-download proof; NOT_AVAILABLE/BLOCKED evidence register. No production source path is owned, and P09 output is never copied into the final app.

**Acceptance criteria**
- Manifest declares `productionModules=[]` and `ownedProductionPaths=[]`; all POC and measurement assets stay under validation-only paths.
- One-tap mic flow is proven on the supported test matrix or a compliant handoff UX is approved.
- Whisper POC loads a real verified model and transcribes sample audio.
- LLM POC loads a real downloaded model and generates text.
- Model data download completes, resumes and verifies.
- Minimum supported Android level and minimum hardware class are based on measured compatibility, not guesswork.
- If any P0 behaviour cannot be proven, M02 is `BLOCKED`; do not proceed by pretending it works.

## M03 — Main Application Shell, Onboarding and Permission UX

**Purpose:** Build the user-facing app foundation and first-run setup.

**Scope / tasks**
- Compose root navigation graph, app shell, home/dashboard entry surface, responsive design tokens and route registration contracts.
- Declarative destination registrations for Model Store, AI Providers, Writing Modes, Personalization, History, Settings and Privacy Dashboard. Feature content is implemented only by its owning prompt/module (P14, P17, P18, P19 or P20); P10 must not create duplicate placeholder feature screens or domain logic.
- First-run welcome and product explanation.
- Permission education and microphone permission request from a visible Activity.
- Keyboard enable/select setup wizard using system settings/picker; detect and display status without trying to override the user.
- Setup checklist: download speech pack, enable keyboard, select keyboard, test text entry, set language, optionally configure LLM/API.
- Deep links to relevant app settings where supported.
- Error, empty, loading, offline and unsupported-device states.
- Accessibility labels, large text, TalkBack and responsive layouts.

**Dependencies:** Approved P03 and P08 ZIPs; P01 language/default decisions and P02 route/module contracts.

**Ownership boundary:** P10 owns app shell, onboarding, root navigation, design tokens, app-language selector and permission education. P19/P20 provide declarative destinations for their own feature surfaces; P10 must not implement their feature content.

**Deliverables:** functional app shell and home entry; approved route-registration/deep-link contracts; onboarding; permission/setup guide; design tokens; UI tests; screenshots/test evidence. Feature destinations remain owned by their assigned implementation prompts.

**Acceptance criteria**
- User can install, launch and complete onboarding without a forced account.
- App correctly detects whether its IME is enabled/selected.
- Permission denial has a useful recovery path.
- The app shell and P10-owned onboarding screens scale to supported phones and foldable/large layouts; feature owners test their own surfaces.
- P10 registers feature destinations without duplicating the destination owners’ content or state.
- No microphone starts from onboarding automatically.

## M04 — Local Data, Settings, Secure Storage and Migration Foundation

**Purpose:** Establish reliable on-device persistence before model and personalization features depend on it.

**Scope / tasks**
- Room schema and migration policy.
- DataStore preference schema.
- Secure API-key envelope using Android Keystore-backed encryption; key rotation/recovery/error behaviour.
- Entities/contracts for model registry, provider config, AI mode, dictionary, snippets, history, language settings and privacy preferences.
- Database backup policy: exclude large models and secrets from unsafe cloud backup; explicitly define safe backup/export boundaries.
- Transactional write patterns and corruption recovery.
- Data versioning and migration tests.

**Dependencies:** Approved P01, P02, P07 and P08 ZIPs; exact data contracts and cryptographic/key lifecycle decisions.

**Ownership boundary:** P11 owns generic database bootstrap, migrations, secure storage and backup/redaction primitives only. P19 owns personalization records/migrations; P20 owns History records/search/retention records/migrations under their unique paths.

**Deliverables:** Room/database foundation; DataStore; secure secret-store interface; generic migration tests; backup exclusions; security/data documentation.

**Acceptance criteria**
- Database survives process death/restart and upgrades through tested migrations.
- API keys are encrypted and never stored as plaintext in Room/logs/backups.
- App can recover from corrupted preference/database state without losing unrelated data silently.
- Downloaded model files are excluded from cloud backup and are not stored in public shared storage.

## M05 — Custom Android Keyboard / IME Core

**Purpose:** Deliver the normal typing experience that users can choose as their Android keyboard.

**Scope / tasks**
- Production `InputMethodService` registration/metadata and lifecycle.
- Custom key layout and rendering.
- English QWERTY default; Bengali first-release layout.
- Number/symbol pages, shift/caps, backspace, enter, space, punctuation and editing keys.
- Emoji action and clipboard action with explicit scope.
- Toolbar with central microphone placeholder/action; side controls adapt on narrow screens.
- Language selector; remember last selected layout.
- `EditorInfo`-aware input variations: text, number, phone, email, URI, multiline and password.
- IME lifecycle: start input, restart input, hide/show, orientation, configuration change, process death.
- Settings link and keyboard picker shortcut.
- Theme, keyboard height, haptic/sound preference hooks.
- Accessibility labels and TalkBack.

**Dependencies:** Approved P03, P04, P08 and P11 ZIPs; P02 module/interface contracts.

**Ownership boundary:** P12 exclusively owns IME, English QWERTY/Bengali Phonetic, composing text, editor session and safe text insertion/rewrite state machine. Microphone capture belongs to P13.

**Deliverables:** production keyboard; exact P04 Bengali mapping implementation; IME setup verification; keyboard/editor interaction tests.

**Acceptance criteria**
- User can enable and manually select the keyboard.
- Normal typing works in a compatibility matrix of supported apps/fields.
- Enter/IME options behave according to editor metadata.
- Password fields do not expose content in suggestions/history.
- App never blocks the user from selecting another IME.
- No AI/recording implementation is faked in this module.

## M06 — Audio Capture and Recording Lifecycle

**Purpose:** Provide a safe, reliable, user-visible microphone session controlled from the keyboard.

**Scope / tasks**
- `AudioRecord` capture and permission checking.
- Compliant microphone Foreground Service coordination per M02 ADR.
- User-initiated one-tap start/stop from the central keyboard mic control.
- Recording state machine and UI animation binding to actual capture state.
- Foreground notification and persistent status where required.
- Bounded PCM ring buffer and audio normalization interface.
- Audio interruptions: calls, other recorder, route changes, focus changes, permission revocation, battery/thermal constraints.
- Five-minute hard segment ceiling; capture stops at ceiling and requires explicit user Continue for each new segment; no automatic restart. Define segment-join/finalization, cancellation, interruption, permission revocation, process-death and temp-file deletion semantics.
- App/IME/process lifecycle loss recovery.
- No hidden recording and no persistent raw-audio storage by default.

**Dependencies:** Approved P05, P07, P08, P09 and P12 ZIPs; accepted user-initiated IME voice-action contract and P09 feasibility evidence.

**Ownership:** P13 alone owns microphone permission, AudioRecord, microphone FGS, five-minute segment state machine, temporary audio cleanup and hardware capability interface.

**Deliverables:** audio session coordinator; service/notification; keyboard recording states; real-device recording logs with no raw content; lifecycle tests.

**Acceptance criteria**
- Tap starts actual capture and changes UI only after capture is confirmed.
- Second tap stops capture and transitions to finalizing.
- OS permission/FGS restrictions are obeyed on the supported matrix.
- Recording is never hidden; stop/cancel reliably releases microphone.
- Audio buffers are bounded and raw audio is not persisted by default.

## M07 — Hardware and Resource Capability Manager

**Purpose:** Recommend compatible Speech/LLM packs based on real device capability.

**Scope / tasks**
- CPU ABI and supported instruction capability detection.
- Memory class/available RAM assessment with safe heuristics.
- Available app storage and temporary update storage checks.
- GPU/runtime capability detection only where the selected runtime exposes reliable APIs.
- Android API/build and manufacturer/device metadata needed for compatibility.
- Thermal and memory pressure monitoring during inference.
- Device profiles (`compact`, `balanced`, `advanced`) based on measured thresholds.
- Model suitability and warning logic.
- Re-evaluation after OS/device resource changes.
- No screen-resolution-based model selection.

**Dependencies:** Approved P05, P07, P08, P09 and P12 ZIPs, shared with P13/M06.

**Deliverables:** device capability service; model suitability rules; test matrix; explainable recommendation UI contract.

**Acceptance criteria**
- Model recommendation is based on documented/benchmarked attributes.
- Insufficient storage/RAM never results in forced model load.
- Unknown hardware is labelled unknown/conservative rather than guessed.
- Device recommendation tests cover representative lower/mid/high device classes.

## M08 — Model Registry, Signed Catalog and Hosting Infrastructure

**Purpose:** Build the company's model-distribution service, not an AI inference backend.

**Scope / tasks**
- Catalog schema and versioning.
- Registry for exactly three Whisper pack slots and three Local LLM pack slots.
- Model metadata and licensing/attribution registry.
- Staging and production Object Storage bucket/container.
- CDN integration, immutable versioned paths and cache policy.
- Signed manifest publication with a release signing key and app-embedded public verification key.
- SHA-256 calculation during artifact publishing.
- Exact artifact size and HTTP Range/ETag support verification.
- Catalog API/static manifest cache policy and version/ETag.
- Model release approval, rollback/deprecation and status process.
- No user account requirement and no personal text/audio in catalog calls.
- Cost monitoring for storage, egress and CDN hit ratio.

**Dependencies:** Approved P01, P02, P06, P07, P08 and P09 ZIPs.

**Ownership:** P14 owns M08 and M09 in one prompt ZIP but in separate unique paths. It owns the model registry/catalogue service, storage/CDN and IaC, publisher/signature/rollback/deprecation/monitoring tools and Android download/install client. P22 owns live release operations, not this service/IaC implementation.

**Deliverables:** model registry schema; catalogue endpoint; object storage/CDN configuration; signing/publishing tools; type-specific metadata; sample signed metadata; infra docs; signature/Range/load/cost test evidence.

**Acceptance criteria**
- Only reviewed model artifacts can be published.
- Every artifact has verified size/hash/licence/attribution/runtime compatibility.
- CDN supports correct Range semantics for resumable downloads.
- Catalog response is cacheable and contains no user content.
- Simulated concurrency test and cost estimate are documented.

## M09 — Universal Model Download, Install and Lifecycle Manager

**Purpose:** Download, verify and automatically register all Whisper and LLM artifacts through one managed system.

**Scope / tasks**
- Model Store UI with six pack entries and status.
- Pack description, size, free-space estimate, supported device class, language/quality notes and licence notice.
- Download coordinator using Android UIDT for qualifying long user-initiated transfers on supported API levels; WorkManager for suitable short/interruptible/deferrable tasks; compatible fallback for older supported APIs.
- HTTP Range/resume, ETag/If-Range, retry with backoff, pause, resume, cancel and queued jobs.
- Wi-Fi-only default; explicit per-download/scoped mobile-data override disclosure; required visible transfer notifications.
- Temporary files and persistent transfer journal.
- P01-selected signature-envelope verification plus SHA-256/size/schema/runtime/licence validation.
- Do not activate production catalog records until P15/P16 artifact release records exist, P21 verifies them and P22 performs owner-authorized promotion.
- Atomic installation and model registration in Room.
- Active/in-use lock, model switch, unload coordination, update, rollback and delete.
- Failed download cleanup without touching the prior Active model.
- App-private storage paths and missing/unavailable model detection.
- Re-download after reinstall/uninstall warning.

**Dependencies:** Same P14 input set as M08: approved P01, P02, P06, P07, P08 and P09 ZIPs.

**Deliverables:** universal downloader; Model Store; installation registry; lifecycle worker; test artifacts; download fault-injection report.

**Acceptance criteria**
- A user download completes from the in-app button and becomes selectable without manual path/configuration.
- Interrupted transfer resumes from the verified byte boundary.
- Corrupt, truncated, unsigned or wrong-version artifacts are rejected.
- App process death/reboot does not silently mark partial files Active.
- Prior working model remains available when an update fails.
- No downloaded executable code is loaded.

## M10 — Whisper Native Runtime and JNI Integration

**Purpose:** Load and execute a verified Speech Pack on Android.

**Scope / tasks**
- Pin and audit whisper.cpp source version/commit and licence.
- Build required Android ABI binaries from source using NDK/CMake.
- Bundle all native libraries in AAB; no native `.so` downloaded from CDN.
- JNI/Kotlin bridge with versioned, typed operations.
- Native model open/close, warmup, inference, cancellation and error codes.
- CPU-thread limits and runtime configuration.
- ABI split/packaging validation.
- Model path validation and secure file access.
- Memory cleanup and native crash boundary/recovery.
- Model health check after registration.

**Dependencies:** Approved P05, P06, P07, P08, P09, P13 and P14 ZIPs; exact Whisper artifact release records and versioned P13 audio handoff contract.

**Deliverables:** pinned native source/build; JNI adapter; runtime API; model lifecycle; native tests and device evidence.

**Acceptance criteria**
- Each approved Whisper artifact loads through its manifest-declared runtime contract.
- No native memory leak or unbounded allocation is observed in test sessions.
- JNI errors are propagated without crashing the keyboard UI.
- Model load/close and process recovery are proven on target ABIs.

## M11 — Speech Recognition and Live-like Dictation Pipeline

**Purpose:** Convert captured audio into high-quality final text with responsive progress.

**Scope / tasks**
- Audio pipeline adapter and sample-rate normalization.
- VAD/chunking/sliding-window strategy.
- Interim/stable/final transcript reconciliation.
- Duplicate/overlap removal between chunks.
- Language hint, optional auto detection and language confidence policy.
- Bengali, English and code-switch recognition profiles.
- Punctuation, capitalization, numerals and paragraph segmentation.
- Long-session handling and cancellation.
- Personal Dictionary integration contract.
- Final transcript creation and performance counters.
- Benchmark WER/CER or equivalent appropriate metrics using reviewed test sets.

**Dependencies:** Same P15 input set as M10.

**Deliverables:** dictation pipeline; transcript state model; language profiles; evaluation dataset protocol; measured accuracy/latency/resource report.

**Acceptance criteria**
- Short and long speech samples complete without duplicate text or lost final segment.
- Bengali, English and code-switch results are measured and reported separately.
- Interim text is not silently committed as final text.
- Accuracy/latency numbers are actual measurements, not estimates.
- AI OFF dictation inserts the final transcript without any LLM call.

## M12 — Safe Text Insertion, Selection and Rewrite Bridge

**Purpose:** Insert and replace text safely through Android IME contracts.

**Scope / tasks**
- `InputConnection` adapter for commit/composing/batch edit and cursor placement.
- Track current editor session and detect invalidated connections.
- `EditorInfo` input-type protection.
- Validate current selection before rewrite and again before apply.
- Selection capture through `getSelectedText` where supported; gracefully handle null/timeout.
- Preview, Apply, Cancel and Undo/recovery workflow.
- Safe insertion of Bengali/English Unicode and punctuation.
- App-specific compatibility matrix and explicit unsupported-field fallback.
- Copy/Share fallback that does not silently overwrite clipboard contents.
- Prevent insertion into changed focus/field; user must reselect if uncertain.
- No generic Accessibility Service or arbitrary app screen scraping.

**Dependencies:** Included in P12 with M05; uses approved P03, P04, P08 and P11 ZIPs.

**Deliverables:** insertion adapter; selection snapshot policy; preview/apply UI; recovery flow; compatibility test report.

**Acceptance criteria**
- Text is inserted only into the current valid InputConnection.
- If selection/focus changed or cannot be verified, replacement is cancelled.
- Password/sensitive fields are excluded from rewrite/history/AI processing.
- Unicode and Bengali diacritics render/commit correctly.
- Unsupported editors show a clear fallback rather than risking wrong-field insertion.

## M13 — Local LLM Runtime and Three Writing Model Packs

**Purpose:** Provide on-device AI writing and automatic integration for three downloadable LLMs.

**Scope / tasks**
- Implement only the primary local LLM runtime selected and locked by P01 after official-source review and P09 feasibility measurement; no second runtime without approved P01 change.
- Pin runtime version and supported model bundle format.
- Define exactly three slots: `ai_quick`, `ai_balanced`, `ai_advanced`; track configured/downloaded/verified/installed/loaded/active states. Keep at most one local LLM resident in RAM at a time.
- Publish model requirements, context window, tokenizer/template, quantization, licence and supported hardware class in manifest.
- Load model from the registered app-private file path.
- Initialize once and reuse warm session where appropriate.
- Stream token/result updates where supported.
- Cancellation, timeouts and memory-pressure handling.
- Model switching and safe unload; do not keep all three large models loaded simultaneously by default.
- Temperature/top-p/context/token limits with safe defaults; avoid user-facing parameters that break reliability.
- Health test and model-version compatibility.
- Bengali/English/code-switch quality benchmark.

**Dependencies:** Approved P06, P07, P08, P09, P11 and P14 ZIPs; P01-locked runtime decision and exact LLM artifact release records.

**Deliverables:** Local LLM adapter; three pack registrations; model health test; performance/quality report; runtime ADR confirmation.

**Acceptance criteria**
- Each published pack downloads, verifies, loads and generates text on its approved device class.
- Incompatible models are not offered as supported.
- Model switching releases prior model resources before loading another where required.
- UI remains responsive during inference.
- No remote API is called from Local mode.

## M14 — BYOK API and User-Owned Local Endpoint Integration

**Purpose:** Let the user connect external text-generation services without company proxying.

**Scope / tasks**
- Provider-neutral request/response contract.
- Provider adapters for OpenAI/GPT, Anthropic/Claude, Google Gemini, OpenRouter, DeepSeek, Alibaba Cloud Model Studio/Qwen, Ollama and accepted custom/compatible endpoints.
- Separate provider discovery-host map from generation Base URL map, including Alibaba regional Model Studio routing.
- User-owned local/LAN Ollama HTTP only as an explicit, confirmed private-network exception.
- Secure API-key entry, update, delete and test.
- Base URL/model/headers configuration with strict allowlist for sensitive headers.
- HTTPS requirement for remote endpoints and explicit exception/warning for local HTTP endpoints.
- Streaming response when provider supports it.
- Provider timeouts, retries only for safe/idempotent request cases, rate-limit handling and error mapping.
- User disclosure before transmitting selected text/transcript to provider.
- No hidden provider fallback or automatic cloud upload.
- Cost/billing explanation; consumer subscription vs API billing distinction.

**Dependencies:** Approved P06, P07, P08 and P11 ZIPs; accepted provider capability matrix and endpoint/security policy.

**Deliverables:** provider settings UI; encrypted secret store integration; provider adapters; connection tests; error/reliability tests.

**Acceptance criteria**
- API request travels directly from device to user-selected provider.
- API keys never reach the model catalog service or logs.
- Removing a key removes its protected value.
- Failed provider calls do not silently route to another provider.
- Local-only use remains functional with internet disabled.

## M15 — Fourteen Built-in AI Modes and Intelligent Writing Engine

**Purpose:** Implement all approved writing workflows using one safe provider-neutral orchestrator.

**Scope / tasks**
- Built-in Mode definitions and versioning.
- Separate Mode selector and AI ON/OFF control.
- Prompt builder and task-specific input schema.
- Provider-neutral orchestration to selected Local LLM or BYOK adapter.
- Response streaming/display, cancellation and validation.
- Result preview/apply contract with M12.
- Language, tone and formatting controls.
- Meaning-preservation instruction and tests.
- Fourteen modes listed in Section 9.3.
- General Writing fallback.
- Translation and bilingual writing behaviour.
- Mode suggestion can be advisory only; manual selection wins.
- AI OFF invariant test: no Local LLM inference and no API request.

**Dependencies:** Approved P01, P02, P03, P04, P06 and P08 ZIPs; exact 14-mode definitions and approved transformation/safe-insertion contracts.

**Deliverables:** 14 built-in modes; mode registry; prompt/response engine; mode tests; language/meaning-preservation report.

**Acceptance criteria**
- All fourteen modes exist and have positive/negative test fixtures.
- AI OFF produces direct transcription only.
- The output does not invent facts/commitments in approved regression tests.
- User-selected mode is never silently overwritten by a context suggestion.
- No send/submit/external-action feature exists.

## M16 — AI Mode Studio, Personal Dictionary and Voice Snippets

**Purpose:** Allow safe user customization and reusable personal language.

**Scope / tasks**
- Create/edit/duplicate/delete/reset custom modes.
- Pin/hide/reorder modes.
- Custom instruction, language, tone, formatting and task presets.
- Safe text-only child workflows.
- Fixture/testing interface and mode versioning.
- Validated import/export schema with size limits and schema version.
- Personal Dictionary CRUD, priority and protected-token rules.
- Preserve names, file paths, URLs, code tokens and domain terms.
- Voice Snippet CRUD, labels, user-defined trigger phrases and explicit preview/insert behavior. A Voice Snippet stores reusable text only; it is not audio recording storage.
- Explicitly selected snippet expansion; avoid accidental expansion in passwords/sensitive fields.
- No scripts, shell commands, arbitrary plugin execution or unrestricted network functions.

**Dependencies:** Approved P03, P04, P08, P11 and P18 ZIPs; personalization lifecycle and feature contracts.

**Deliverables:** Mode Studio; import/export; dictionary; snippet manager; persistence tests and security validation.

**Acceptance criteria**
- User can create, duplicate, edit, reset, pin, hide, reorder and delete modes.
- Custom definitions cannot execute code or external actions.
- Malformed imports are rejected safely.
- Dictionary protects configured terms without indiscriminately changing text.
- Snippets require explicit/defined trigger behaviour and do not fire in protected fields.

## M17 — History, Search, Context, Share Integration, Settings and Privacy Dashboard

**Purpose:** Complete the supporting user-facing system and data controls.

**Scope / tasks**
- Local History OFF by default; when enabled, 30-day retention; clear-one/clear-all and purge-failure states. No automatic clipboard monitoring/history.
- Search/filter by date, mode, language and text where enabled.
- History detail, copy, reuse, delete single/all and retention purge.
- Settings for keyboard, voice, models, AI provider, language, theme, haptics, download and privacy.
- Privacy Dashboard (Section 10.3).
- Conservative context signals via EditorInfo/input type and user-provided selection only.
- Context suggestion; manual mode always wins.
- Android Share Sheet `ACTION_SEND` intake for user-selected text from other apps.
- Quick Settings Tile/notification action only if user value and platform policy justify it; not a substitute for the keyboard mic workflow.
- App UI localization framework and language expansion metadata.
- Diagnostic export with sensitive-data redaction.

**Dependencies:** Approved P01, P03, P07, P08 and P11 ZIPs; approved History/retention/telemetry/privacy decisions.

**Deliverables:** History/Search; complete settings; Privacy Dashboard; Share integration; context suggestion engine; localization framework; retention controls.

**Acceptance criteria**
- All saved content is local; no private content is sent to company services.
- History retention and deletion work across restart/migration.
- Context engine uses only allowed metadata and never scrapes screen/page content.
- Share Sheet content is processed only after user explicitly shares it.
- Privacy dashboard reflects actual runtime state rather than static claims.

## M18 — Full Integration, Security, Performance, Compatibility and Play Readiness

**Purpose:** Independently validate the integrated app and report whether the evidence supports release readiness. P21 is a validation-only work order; remediation is owned by the responsible implementation prompt.

**Scope / tasks**
- End-to-end feature testing across all modules.
- Supported app/field IME compatibility tests.
- Android 14/15/16/17 lifecycle/permission/recording tests.
- OEM background/battery restrictions and app-kill recovery tests.
- Device class test matrix (low/mid/high) with RAM/CPU/storage/thermal/battery measurements.
- Whisper accuracy/latency benchmarks by language.
- LLM writing-quality, memory, first-token and generation benchmarks.
- Model downloads under network interruption, low storage, hash mismatch, rollback and CDN failure.
- API key/secrets review, TLS, endpoint validation, response limits and logging redaction.
- Data migration, backup/restore and uninstall/reinstall tests.
- Dependency vulnerability/licence scan and native binary audit.
- Privacy/security review and Play policy review.
- AI-generated-content safeguards appropriate to text-writing productivity functionality.
- Accessibility, TalkBack, font scaling, keyboard layout and orientation/foldable checks.
- Load test catalog and CDN using launch traffic model.
- Classify Critical/High findings, assign each to its unique P02 path owner and require a separately versioned correction ZIP; independently retest only after the owner approves that correction. P21 must not patch production source.

**Dependencies:** Exactly 21 individually APPROVED input ZIPs P00–P20, including approval records, manifests and hashes; P22 is not an input.

**Deliverables:** Validation-only integration/security/performance/accessibility harness, test reports and evidence. P21 must declare `productionModules=[]` and `ownedProductionPaths=[]`; it does not create, copy or patch product source. Findings route to the owning prompt for a separately versioned correction ZIP.

**Acceptance criteria**
- All required tests are PASS or explicitly documented BLOCKED/WAIVED by owner.
- No open Critical/High security or data-loss defects.
- No false claim of universal device/language support.
- All model artifacts are licensed, signed and benchmarked.
- Play target API and all current policy declarations are checked at submission time.
- At least one release candidate is tested on physical devices from each supported class and multiple OEM families.

## M19 — Production Publication, Model Operations and Maintenance

**Purpose:** Publish, operate and maintain the Free Android app and its model distribution system.

**Scope / tasks**
- Final application ID, app icon, display name and public support channels after owner approval.
- Release signing and Play App Signing configuration.
- Android App Bundle generation and artifact verification.
- Prepare the Play Console listing, screenshots, descriptions, privacy policy, support page and content declarations from owner-supplied facts; do not invent legal identity or public URLs.
- Prepare internal/closed testing and staged rollout. Actual console submission, production rollout or cloud promotion requires action-specific owner authorization and available owner account access.
- Release notes, versioning and rollback strategy through Play-supported update mechanisms.
- Production deployment/operation of the P14-owned catalog and CDN configuration using the P14-approved infrastructure and runbooks; no ownership or editing of P14 service/IaC source paths.
- Model publishing checklist and release approval.
- Model deprecation/withdrawal/rollback process.
- CDN/Storage cost monitoring, download success, cache hit, errors and service availability.
- App crash monitoring with content redaction and user opt-in rules.
- Support/bug intake, issue triage, hotfix and maintenance release workflow.
- Dependency/runtime/Android API update policy.
- Language/model expansion process using benchmarked release gates.
- Disaster recovery for catalog/registry/signing key; signing-key separation and backup.

**Dependencies:** Exactly 22 individually APPROVED input ZIPs P00–P21, including P21 QA report, manifests, hashes, SBOM inputs and release gates.

**Deliverables:** signed AAB; Play listing; release evidence; model distribution production runbook; monitoring dashboard; rollback/recovery runbook; support and maintenance policy.

**Acceptance criteria**
- Distinguish `RELEASE_PREPARED`, `OWNER_AUTHORIZED_FOR_SUBMISSION`, `SUBMITTED`, `PLAY_APPROVED`, `STAGED_ROLLOUT` and `PUBLISHED`. `PUBLISHED` is valid only with actual Play Console/public availability evidence. A script/runbook or AAB is not publication.
- Model downloads work from production CDN on external networks.
- No executable code is delivered through model distribution.
- Production monitoring and incident ownership exist.
- Model update and rollback can be performed without forcing app reinstall.
- The release is called Published only after Play Console status confirms availability.

---

# 13. Dependency Graph, ZIP Contracts and Approval Rules

## 13.1 Exact upstream ZIP dependency matrix

Every prompt must receive the exact required approved inputs below. The prompt's own `4A` input list and the v2.2.0 `PROMPT_TO_MODULE_MAP.md` are the operational source for exact package IDs/hashes. A dependency is approved only when its ZIP hash and independent approval record are verified. Source documents are hash-verified references; they do not need an agent ZIP approval state.

| Prompt | Required approved agent ZIP inputs | Exact count / special rule |
|---|---|---|
| P00 | Original architecture v3.0.0 MD + DOCX; exact v2.0.0 prompt source ZIP | Source references only; no prior agent ZIP |
| P01 | P00 | P00 must be independently APPROVED; also v3.0.0 MD+DOCX, v2.0.0 prompt ZIP and official references |
| P02 | P00, P01 | Both approved |
| P03 | P00, P01, P02 | All three approved |
| P04 | P00–P03 | All four approved |
| P05 | P00–P04 | All five approved |
| P06 | P00–P05 | Exactly six approved packages |
| P07 | P00–P06 | Exactly seven approved packages |
| P08 | P00–P07 | Exactly eight approved design packages; P02 path/contract catalogue and P01 locked toolchain decisions required |
| P09 | P05, P06, P07, P08 | Validation only; uses P08 deterministic local fixture, never depends on P14 backend |
| P10 | P03, P08 | App shell/route contracts only |
| P11 | P01, P02, P07, P08 | Generic data/security interfaces only |
| P12 | P03, P04, P08, P11 | Owns M05+M12; no microphone capture |
| P13 | P05, P07, P08, P09, P12 | Requires accepted IME voice-action contract and device feasibility evidence |
| P14 | P01, P02, P06, P07, P08, P09 | Owns M08 backend + M09 Android downloader in separate paths |
| P15 | P05, P06, P07, P08, P09, P13, P14 | Requires P13 audio handoff and approved Whisper artifact records |
| P16 | P06, P07, P08, P09, P11, P14 | Requires P01-selected runtime and approved LLM artifact records |
| P17 | P06, P07, P08, P11 | Provider API/key contracts; direct device-to-provider path |
| P18 | P01, P02, P03, P04, P06, P08 | Exactly 14 mode definitions and safe transformation contracts |
| P19 | P03, P04, P08, P11, P18 | Mode Studio/personalization contract |
| P20 | P01, P03, P07, P08, P11 | History, settings, retention and privacy defaults |
| P21 | P00–P20 | Exactly 21 approved ZIPs; P22 is not an input; validation only |
| P22 | P00–P21 | Exactly 22 approved ZIPs; consumes P21 QA evidence |
| P23 | P00–P22 | Exactly 23 approved ZIPs; P23 is never its own input |

## 13.2 Dependency DAG and execution sequence

- **Design chain:** P00 → P01 → P02 → P03 → {P04, P05, P06} → P07. P04/P05/P06 may be separate branches after their exact prerequisites are approved; P07 closes the design readiness gate.
- **Foundation and feasibility:** P08 begins only after P00–P07 are approved. P09 begins after P05/P06/P07/P08 and uses P08's deterministic local test server/fixture, not P14's later service.
- **Feature components:** P10–P20 execute only after their exact input matrix entries are approved. Dependencies are not inferred from numeric prompt order. P13 consumes P12's voice-action contract; P15 consumes P13/P14; P16 consumes P14; P19 consumes P18; P20 consumes P11.
- **QA, release and reconstruction:** P21 consumes exactly P00–P20; P22 consumes exactly P00–P21; P23 consumes exactly P00–P22.
- No backward dependency from P09 to P14, or from P21 to P22, is permitted. Do not submit unapproved dependencies to a downstream prompt.

## 13.3 Package types and exact ZIP content

Every prompt creates exactly one ZIP. The package type governs allowed content:

- **P00–P07 DESIGN:** requested design/decision/specification documents, source/reference register, README, package manifest, inventory and SHA-256 checksums. No application code and no Gradle project.
- **P08, P10–P20 IMPLEMENTATION:** uniquely owned production source, a standalone test host that compiles/tests that exact production source, declarative integration metadata, evidence, README, manifest, file inventory and checksums. Test fixtures are labelled with exact contract ID/version/hash and are not copied as production code.
- **P09 and P21 VALIDATION_ONLY:** validation harness, measurement tools, standalone test host where applicable, test fixtures and evidence only. `productionModules=[]` and `ownedProductionPaths=[]`. These packages cannot own or patch application production paths.
- **P22 RELEASE_ENGINEERING:** declared CI/release/operations scripts and configuration, declarative integration contributions, release/operations runbooks, validation host/evidence, README, manifest and checksums. No private credentials, signing keys or unauthorized live action.
- **P23 FINAL_RECONSTRUCTION:** the P23 ZIP itself is the complete reconstructed Android repository plus reconstruction report; no nested second source ZIP and no component-style `production/` root.

Every ZIP contains `README.md`, valid `PACKAGE_MANIFEST.json`, a complete file inventory, exact prompt/package/version IDs, input ZIP IDs and SHA-256 hashes, produced/consumed contract IDs and hashes, unique path-ownership list, dependencies, limitations, commands actually run, truthful test evidence and `SHA256SUMS`. `SHA256SUMS` lists every package file except itself. ZIP CRC/path traversal/manifest/hash checks must pass.

## 13.4 Single-owner path and reconstruction rules

P02 is the canonical owner of production path and contract ownership. P08 owns canonical root/build templates and shared contract SDK. P10–P20 own only their unique P02-assigned production paths. P09/P21 own none. P22 owns only declared release/CI/operations paths. P23 alone generates final `settings.gradle.kts`, root build files, version catalog/app registration from P08 templates and approved declarative contributions.

Extract each input ZIP into an isolated staging directory. Reject duplicate production path claims, unexpected files, missing required files, contract hash mismatch, or duplicate root-file ownership. No last-ZIP-wins, silent overwrite or unapproved manual merge. Standalone test hosts must compile/test the exact production source. Test fixtures and test hosts are not copied into the final production app. Create a reconstruction manifest mapping every source ZIP hash, source path, final path and final file hash.

## 13.5 Agent submission, review and acceptance states

Use package states exactly as follows:

`SUBMITTED → REVIEWING → APPROVED | CHANGES_REQUIRED | BLOCKED`

Only the independent reviewer/owner may set `APPROVED`. Agent completion reports, passing local build logs or self-declared status do not constitute approval. A downstream prompt must stop on missing, unapproved or hash-mismatched dependencies and submit `BLOCKED`; it must not guess or substitute another ZIP.

For each test/evidence item use `PASS`, `FAIL`, `BLOCKED`, `NOT RUN` or `NOT APPLICABLE` with reason. `PASS` requires an executed, reproducible result. An emulator is not physical-device evidence. A plan is not an executed test. Never fabricate logs, device behavior, benchmark numbers, Play status or a cloud deployment.

## 13.6 P23 deterministic final reconstruction

P23 must (1) verify P00–P22 approval records and exact hashes; (2) validate manifests, path ownership, input and contract hashes; (3) extract packages to isolated staging; (4) copy accepted design docs to the documented `docs/` paths; (5) add only uniquely owned approved production/operations paths; (6) generate root files from P08 templates and declarative contributions; (7) exclude test-only fixtures/hosts and model weights/secrets; (8) run clean build, static checks, tests, dependency/licence/SBOM checks and Android instrumentation when environment permits; and (9) emit an auditable source-to-final path/hash map. If a gate fails, report `BLOCKED`; a useful partial snapshot must be clearly labelled and may not be called complete or production-ready.

---

# 14. Cross-Cutting Quality Standards

## 14.1 Engineering quality

- Kotlin strict null-safety and structured concurrency; no blocking disk/network/inference/native work on the main thread.
- Cancellation propagates UI → orchestrator → provider/runtime/native worker; bounded memory, PCM buffers, response sizes and retry loops.
- Versioned public interfaces at module boundaries; no direct access to another module's internals or circular dependency.
- Clear error models; no swallowed exceptions, speculative generic frameworks or unrelated dependencies.
- Exact dependencies/toolchain are pinned by P01/P08. Check execution-date official documentation for volatile versions/endpoints/policies. No dynamic versions, abandoned libraries or unverified licence terms.
- UI and keyboard support TalkBack, meaningful labels, font scaling, light/dark themes, localization and supported phone/foldable configurations.
- Handle permission denial/revocation, lifecycle loss, process death, low storage, network loss, corrupted models, cancellation, concurrent operations and thermal/memory pressure.

## 14.2 Test and evidence levels

- **Unit:** pure functions, state machines, deterministic Bengali mapping, metadata/signature parser, Writing Mode rules, redaction and endpoint validation.
- **Contract/integration:** Room migrations, secure storage, signed catalogue, downloader, exact model status state machine, audio handoff, JNI/runtime adapter, provider adapters and transformation pipeline.
- **Instrumentation:** IME lifecycle, `InputConnection`, app/Service lifecycle, permissions, notification and Android settings handoff.
- **Physical device:** microphone/FGS behavior, OEM restrictions, Whisper/LLM load/inference, RAM/CPU/thermal/battery and supported device-class profiles.
- **Security/privacy:** signature tampering, hash mismatch, manifest substitution, TLS/redirect errors, endpoint validation, secret scanning, backup exclusion, telemetry redaction, consent/deletion and privacy-default tests.
- **Release/reconstruction:** clean build, lint/static checks, reproducible AAB, dependency/license scan, SBOM, unique-path validation, manifest/hash integrity and Play policy review.
- **Regression:** all 14 modes; Bengali/English/code-switch; segment-boundary and interruption cases; AI OFF; History retention; protected fields; no wrong-field insertion.

Every test report records command, environment, tool/version, input fixture hash, result, log/evidence location and date. Report `NOT RUN`/`BLOCKED` when devices, credentials, official service access or environment are unavailable. P09/P21 must distinguish emulator, physical-device and live-cloud evidence.

## 14.3 Mandatory invariants and release gates

- IME shows `Recording` only when actual capture is active; recording stops at five minutes and only resumes after explicit user Continue.
- P13 owns capture; P15 consumes only the accepted versioned audio handoff; raw audio is deleted after process/cancel/failure.
- Model Manager never activates a partial, unsigned, hash-mismatched, unlicensed or health-check-failing model.
- A model replacement never destroys the previous valid Active model before successful activation of the replacement.
- Three LLM slots exist; at most one local LLM model is resident in RAM.
- AI OFF starts no LLM runtime and sends no provider request.
- BYOK keys are not sent to the catalogue/telemetry and provider requests go directly to the user-selected provider.
- No audio/transcript/prompt/selected/generated text/dictionary/snippet/API key reaches company model service, logs, telemetry or crash reports.
- History OFF by default/30-day retention when enabled; telemetry off by default/explicit consent; clipboard manual only.
- No automatic Send, Submit, Purchase, Execute or unconfirmed editor replacement.
- P21 findings are routed to the owning prompt; P21 does not patch production source.
- P22 release-ready is not equivalent to published. Live submission/rollout/model promotion requires action-specific owner authorization and evidence.
- `PUBLISHED` is valid only with actual Play Console/public availability evidence.

---

# 15. Decision Register and Deployment Prerequisites

## 15.1 Decision authority and status vocabulary

P01 is the only owner of the product/technical decision register. Every researchable product-engineering choice must be selected in P01 using official primary sources and recorded with the selected option, rejected alternatives, source URL/access date, compatibility, rationale, risks, validation gate, affected prompts/modules and migration consequence. No researchable decision may remain OPEN/TBD when P01 is submitted for approval. Later prompts may propose a correction but cannot silently supersede P01; a change requires a versioned P01 decision update, independent approval and propagation to affected contracts/packages.

Use these statuses:

- `LOCKED`: decision is selected and documented.
- `LOCKED_WITH_VALIDATION_GATE`: a defined decision/default is selected, but a named benchmark/security/device/release gate must pass before activation.
- `DEPLOYMENT_PREREQUISITE`: real owner-specific information/account/legal input that cannot be invented; it blocks only the dependent deployment action.
- `OWNER_AUTHORIZATION_REQUIRED`: a specific live action requires the owner's explicit action-specific approval.
- `NOT_APPLICABLE` / `SUPERSEDED`: preserved identifiers are mapped with evidence and reason.

The table below maps original D01–D15 to the updated prompt structure. Values explicitly established by the prompt package are locked here; exact volatile model/runtime/toolchain/vendor/region values are selected by P01 rather than guessed in this architecture.

## 15.2 D01–D15 status and ownership map

| ID | Updated decision / default | Status | Decision owner / validation / affected work |
|---|---|---|---|
| D01 | Product name remains Universal AI Voice & Writing Assistant — Free Android Edition. Final Play display brand assets, reverse-domain application ID and signing identity are owner-specific. | `DEPLOYMENT_PREREQUISITE` | Owner supplies identity/branding; P01 records fields; P08/P22 consume; no fabricated package ID. |
| D02 | Exact minimum supported Android API, ABI and device-class matrix must be evidence-based. | `LOCKED_WITH_VALIDATION_GATE` | P01 selects; P09 measures physical feasibility; P21 verifies supported matrix; P08/P10–P16 comply. |
| D03 | Exact stable Kotlin/AGP/Gradle/Compose/NDK/JDK/SDK and dependency versions must be pinned, mutually compatible and checked against official compatibility sources. | `LOCKED_WITH_VALIDATION_GATE` | P01 selects/pins; P08 implements and build-tests; P22 revalidates release branch. |
| D04 | Three Whisper Speech Packs remain. Exact artifact file/format/size/hash/licence/runtime compatibility is selected; no unverified or guessed artifact may be published. | `LOCKED_WITH_VALIDATION_GATE` | P01 selects; P09 benchmarks; P14 publishes metadata/data; P15 implements; P21 validates. |
| D05 | Advanced Whisper eligibility is restricted to a benchmarked hardware/device profile; if evidence is inadequate, Advanced is unavailable rather than falsely supported. | `LOCKED_WITH_VALIDATION_GATE` | P01 defines criteria; P09/P15 measure; P21 verifies. |
| D06 | One primary Local LLM runtime is selected; do not ship multiple competing runtimes by default. | `LOCKED_WITH_VALIDATION_GATE` | P01 selects using official evidence; P09 compares feasibility; P16 implements; a failed gate returns to P01. |
| D07 | Three Local LLM slots are fixed (`ai_quick`, `ai_balanced`, `ai_advanced`); exact model artifacts, templates, licences, context and device profiles are selected in P01. Quantization is conditional, not universal. | `LOCKED_WITH_VALIDATION_GATE` | P01 selects; P09 measures; P14 distributes; P16 runs; P21 validates. |
| D08 | A model registry, object storage and CDN are required; the exact hosting vendor, region, egress budget and cost ceiling are selected by P01. | `LOCKED_WITH_VALIDATION_GATE` | P01 selects; P14 implements service/IaC; P22 operates, monitors and rolls forward/back under authorization. |
| D09 | History is OFF by default; if enabled, retention is 30 days with explicit clear-one/clear-all. | `LOCKED` | P01 records; P20 implements; P21 verifies. |
| D10 | Model download is Wi-Fi-only by default. A mobile-data override requires explicit user confirmation/disclosure. | `LOCKED` | P01 records; P14 implements; P09/P21 test. |
| D11 | v1 keyboard layouts are English QWERTY and Bengali Phonetic. Additional keyboard layouts are outside v1 scope. | `LOCKED` / additional layouts `NOT_APPLICABLE` to v1 | P01 records; P04 specifies mapping; P12 implements; later language addition requires approved change. |
| D12 | English, Bengali and Bengali-English code-switching are the initial speech benchmark baseline. A language is marketed as Supported only with validated evidence and an accepted P01 claim. | `LOCKED_WITH_VALIDATION_GATE` | P01 sets launch claims; P09/P15 measure; P21 verifies. |
| D13 | Telemetry/diagnostics are OFF by default; explicit consent is mandatory; content and secrets are prohibited. Exact retention limit must be locked by P01 before opt-in telemetry is enabled. | `LOCKED_WITH_VALIDATION_GATE` | P01 locks retention; P07 threat model; P20 implements controls; P21 validates; until then telemetry remains disabled. |
| D14 | Privacy policy, terms, support URL and public legal/contact details must be owner-supplied before store submission. | `DEPLOYMENT_PREREQUISITE` | Owner supplies and approves; P22 integrates; does not block unrelated design/build. |
| D15 | Launch countries, launch sequence and actual staged rollout are owner-specific. P22 prepares a technically sound staged rollout and rollback plan. | `DEPLOYMENT_PREREQUISITE` + live rollout `OWNER_AUTHORIZATION_REQUIRED` | Owner supplies country and approves each live step; P22 executes only when authorized and account access exists. |

## 15.3 Legacy identifier preservation

P01 must inventory and preserve any actual `AOD-01–AOD-10`, `F01–F50`, `S01–S20`, `TDR-01`, contract IDs and feature IDs found in accepted source/legacy artifacts. The supplied Architecture v3.0.0 and v2.0.0 prompt ZIP contain the generic instruction to preserve these identifier ranges but do not define the individual AOD/F/S/TDR records. Do not invent names or meanings. P01 must search the exact accepted legacy inputs; each identifier actually present must be mapped to a status and rationale. An identifier not present in any accepted source must be explicitly mapped `NOT_APPLICABLE` with the searched-source list and evidence. M01–M19 and P00–P23 identities must remain stable and may not be renumbered.

## 15.4 Owner-only deployment prerequisites

These are real inputs, not engineering decisions: application ID/Play account identity; legal entity/contact and policy URLs; public support channels; Cloud account/domain/production credentials; secret-manager/KMS provisioning; signing key access; launch-country selection; final content/listing approvals; and action-specific authorization for cloud promotion, Play submission, rollout or rollback. Never invent or commit credentials/private keys. A missing owner input blocks only the dependent live operation; it does not block architecture, local tests or unrelated implementation.

---

# 16. Key Risks and Mitigations

| Risk | Impact | Mitigation / evidence gate |
|---|---|---|
| Keyboard-originated microphone FGS is rejected on a supported Android/OEM path | Core one-tap voice feature fails | P09 physical-device test and transparent handoff fallback; P13 lifecycle implementation; P21 regression |
| Five-minute boundary or interruption loses segments | Missing/duplicated user text | P05 contract; P13 explicit Continue/merge/recovery state machine; P15 finalization tests |
| Advanced Whisper is too large/hot/slow | Crash, thermal throttling or unusable latency | P09/P15 measured hardware profile; hide unsupported pack; P21 verify actual test evidence |
| Local LLM exceeds RAM/battery budget | Process kill, lag or device instability | Three slots but one resident model; P09 benchmark; P16 unload/switch and memory pressure tests |
| Bengali Phonetic ambiguity/backspace/cursor bugs | Corrupt input or poor user trust | P04 deterministic table and bilingual corpus; P12 implementation; regression tests |
| Signed catalogue/parser mismatch | Malicious or incompatible model could be activated | P01 exact non-self-referential signature envelope; P14 strict type-aware validation; P21 tamper tests |
| Partial/corrupted/resumed download is activated | Runtime failure or model corruption | Range/ETag/If-Range checks, exact size/hash/signature, atomic install and prior-version rollback |
| Model licence/attribution incompatible with redistribution | Legal or store-release blocker | P01/P06 model-by-model licence record; P14 release validator; P22 publication gate |
| CDN egress cost or concentration exceeds budget | Unexpected operating expense | P01 vendor/region/egress decision; P14 cache/load/cost tests; P22 monitoring and budget alerts |
| BYOK key/selected text leaks through endpoint/redirect/log path | Provider-account compromise or privacy breach | P11 Keystore, P17 origin/redirect/endpoint controls, content redaction, P21 security tests |
| History/telemetry defaults drift across modules | Privacy expectations violated | Common invariant; P20 owns defaults; P07 threat model; P21 tests end-to-end |
| Duplicate ZIP path ownership or last-ZIP-wins merge | Source corruption or missing feature code | P02 path registry; P08 root templates; P23 collision rejection and source-to-final manifest |
| A QA agent silently patches product source | Findings lose traceability | P21 validation-only; corrective ZIP must come from actual owning prompt and be independently approved |
| Play target policy or SDK changes before submission | Rejection/delay | P08/P22 re-check live Play policy; API 36 is published minimum on 17 Dec 2026; do not assume future target date |
| Owner credentials/legal URLs/launch country are absent | Live deployment blocked | Track as deployment prerequisites; prepare everything else; no fabricated credentials or publication claims |

---

# 17. Execution Roadmap

## 17.1 Agent execution order

1. Execute P00 with both historical v3.0.0 architecture files, the exact source v2.0.0 prompt ZIP, this owner-authorized v3.1.0 MD/DOCX pair and the quality-assured v2.2.0 prompt ZIP. It must record scope deltas and source precedence; submit one DESIGN ZIP. The v2.2.0 P00/P01 prompt text remains unchanged; this added v3.1.0 input is the approved current amendment.
2. Independently review/approve P00, then execute P01. P01 is the only decision-register authority and must resolve every researchable technical/product decision with official primary sources. Genuine owner-only fields become deployment prerequisites; no researchable OPEN/TBD remains at P01 close.
3. Approve P01, then execute P02 to lock module boundaries, route/data ownership, production paths and versioned contract catalogue.
4. Execute P03, then its P04/P05/P06 design branches when their exact dependencies are approved. P07 closes security/privacy/test/release-acceptance design after P00–P06.
5. Start P08/M01 only after P00–P07 are approved. P08 establishes build root templates and canonical shared contracts.
6. Execute P09/M02 after P05/P06/P07/P08. It is validation-only and uses P08's deterministic local fixture; it cannot create production paths or wait for P14 backend.
7. Execute P10–P20 strictly against their exact package input matrix in Section 13. Do not assume all earlier-numbered ZIPs are required, and do not supply unapproved packages.
8. Execute P21/M18 only after exactly P00–P20 (21 ZIPs) are approved. It validates but does not patch production source.
9. Execute P22/M19 only after exactly P00–P21 (22 ZIPs) are approved. It prepares release operations and performs a live action only when explicitly authorized by the owner.
10. Execute P23 only after exactly P00–P22 (23 ZIPs) are approved and hash-verified. The P23 ZIP itself is the complete reconstructed repository.

## 17.2 Review gate and quality interpretation

Every agent ZIP is `SUBMITTED` until an independent reviewer/owner changes it to `REVIEWING` and then `APPROVED`, `CHANGES_REQUIRED` or `BLOCKED`. Do not let an agent approve its own package. A prompt's 10/10 score refers only to prompt specification completeness and cross-prompt consistency. It is not evidence of implementation quality. Production readiness is established only after P21/P22/P23 evidence, physical-device tests and actual deployment gates.

## 17.3 Deployment sequence

The final reconstructed source is not automatically live. Before production release, provide and verify the owner-specific application ID, Play Console access, signing/KMS arrangements, public listing/legal/support URLs, Cloud account/domain, production region/budget and launch-country choice. Then complete P22's owner-authorized steps: internal/closed testing, Play review/submission, staged rollout, production model activation and monitoring. Rollback/incident actions also require the appropriate owner authorization and recorded evidence.

---

# 18. References, Versioning and Source Alignment

## 18.1 Project source precedence

For the 24-agent workflow, apply this precedence:

1. Current explicit owner-approved rule/decision.
2. Independently approved P01 decision register and approved P00–P07 design packages within their declared authority.
3. Revised v2.2.0 standalone prompt and its prompt-specific binding section.
4. This Master Architecture v3.1.0, reconciled to the revised prompt set.
5. Original Architecture v3.0.0 Markdown/DOCX as the historical architecture baseline to reconcile, not a source that silently removes prompt-added scope.
6. Historical legacy agent reports/packages only as non-authoritative evidence unless explicitly owner-approved.

P01 is sole product/technical decision-register owner; P02 owns final contracts and path ownership. A conflict must be recorded with exact source locator, impact and recommended versioned correction. Do not silently change a decision.

**Prompt input bridge:** The unchanged v2.2.0 P00/P01 work orders name the v3.0.0 architecture pair and v2.0.0 prompt ZIP as historical source inputs. For actual agent execution, attach those exact historical source files as requested, and also attach this owner-authorized v3.1.0 MD/DOCX pair plus the quality-assured v2.2.0 prompt ZIP. P00 must use v3.0.0 for historical delta comparison, v3.1.0 as the current owner-authorized architecture amendment, and v2.2.0 as the operative work-order set. P01 then creates the final locked decision register against the approved P00 result. Do not run P00/P01 with only the old v3.0.0 pair, because that would omit the approved v3.1.0 architecture revision from their input context.

## 18.2 Prompt-scope changes incorporated into v3.1.0

This revision specifically incorporates the updated prompt requirements: deterministic Bengali Phonetic mapping; strict P12/P13 separation between IME voice action and microphone capture; five-minute hard recording segment ceiling with explicit Continue; P13 audio-to-P15 versioned handoff; three local LLM slots with one resident model; type-specific Speech/LLM model metadata and conditional quantization; P14 ownership of M08 backend distribution plus M09 Android downloader; Alibaba Model Studio discovery-vs-generation host separation; endpoint/redirect/key safeguards for BYOK; History OFF/30-day retention; telemetry/diagnostics OFF and consent-gated; manual clipboard only; P09 and P21 validation-only; P22 release engineering and owner-authorized live operations; and P23 deterministic reconstruction of exactly 23 approved upstream ZIPs.

## 18.3 Source file register

| Source | Role | SHA-256 |
|---|---|---|
| `Universal_AI_Voice_Writing_Assistant_Free_Android_Master_Architecture_v3.0.0.md` | Original architecture baseline | `0785be7e85930731f920ebb68dab2b3800a070c895023ae70878fe84d0ce212e` |
| `Universal_AI_Voice_Writing_Assistant_Free_Android_Master_Architecture_v3.0.0 (1).docx` | Original DOCX companion | `be52c70d20377ae9eee23ae7498390fd2da36bb1608acd46b8f5c4e3099797ce` |
| `Local_Voice_Self_Contained_24_Prompt_Master_Package_v2.0.0.zip` | User-supplied revised prompt scope source | `d4027410f1355c74020f78af9245cc384345e38f26b5d710219e4a55e2f32862` |
| `Local_Voice_24_Prompt_Quality_Assured_v2.2.0.zip` | Revised 24-prompt package reconciled into this architecture | `3a9f0043779e15aebe7938d2027324bbb1d39c82ba128be09a0bbc0e4c045f7b` |

The v3.0.0 source files remain unchanged. The v2.2.0 prompt package also remains unchanged. This v3.1.0 Markdown is the canonical text source for the matching DOCX; both formats must contain the same architecture content/version.

## 18.4 Current official technical references checked on 17 December 2026

- Google Play target API level policy: https://developer.android.com/google/play/requirements/target-sdk — published Android 16 / API 36 minimum for new app submissions and updates effective 31 August 2026.
- Android User-Initiated Data Transfer jobs: https://developer.android.com/develop/background-work/background-tasks/uidt — long-duration, user-initiated transfers; introduced in API 34; requires visible notification and appropriate scheduling.
- Android foreground-service background-start restrictions: https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start — while-in-use microphone restrictions apply independently of general FGS exemptions.
- Android 17 background audio hardening: https://developer.android.com/about/versions/17/changes/bg-audio — separate restrictions for background audio playback/focus/volume APIs; test only the APIs the product actually uses.

Provider endpoint/auth details, model availability and licensing, runtime compatibility, cloud-service costs and fast-changing toolchain versions must be checked again by P01/P06/P08/P14/P17/P22 on their actual execution date. The references in this architecture are not a substitute for those current source checks.

---
## 18.5 Revision summary

Architecture v3.1.0 updates the product baseline to the 24-prompt delivery model without changing the Free Android product identity or silently adding a Paid Edition. It changes the former strictly sequential module plan into the exact P00–P23 dependency-gated agent workflow; makes P01/P02/P08/P14/P22/P23 authority boundaries explicit; sets the prompt-defined privacy, Bengali Phonetic, five-minute audio and one-resident-LLM invariants; formalizes the M08/M09 distribution service/client; separates validation-only work from production source; and defines approval, ZIP integrity, release authorization and deterministic reconstruction controls. The original v3.0.0 files and prompt v2.2.0 ZIP are preserved as immutable source baselines.

