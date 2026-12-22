# G04 Predecessor Handoff — Start Here

**Project:** Universal AI Voice & Writing Assistant — Free Android Edition  
**Handoff kit:** `Universal_AI_Voice_G04_Approved_Predecessor_Handoff_Kit_v1.0.0.zip`  
**Purpose:** supply the exact approved G01, G02 and G03 source packages plus the canonical project authorities for the next sequential group.

## 1. Required approved predecessor packages

The three approved group ZIPs are included directly in this handoff at separate, explicit paths:

| Group | Package | SHA-256 |
|---|---|---|
| G01 | `02_APPROVED_GROUP_PACKAGES/G01/Local_Voice_G01_Design_Foundation_v1.1.6.zip` | `df507c3058a2e7551f92c58110cf756585329391177222d9dce18ca1bd9c7da5` |
| G02 | `02_APPROVED_GROUP_PACKAGES/G02/Local_Voice_G02_Implementation_and_Feasibility_v1.0.2.zip` | `6aba7270ed7daa21f09682d56b1b89053dbe13d4c16e5ab25b8bcf7c8768d23a` |
| G03 | `02_APPROVED_GROUP_PACKAGES/G03/Local_Voice_G03_Native_App_Shell_and_Local_Data_v1.0.8.zip` | `5a97cbd0e75428d94e895d60777f19d56149e89c2297078ca4cf774e0cb132dc` |

Each package includes its `.sha256` sidecar beside the ZIP. Recompute each hash before use. Do not use any historical release as a substitute.

## 2. Canonical authorities

Read the exact files under `01_AUTHORITY/`:

- Master Architecture v3.1.0.
- Original 24-Prompt Package v2.2.0 (the complete ZIP is included).
- Master Operating Prompt v2.0.3.
- Independent approval records for G01, G02 and G03.

The next prompt after G03 is P12. The original Prompt Index identifies P12 as the implementation owner for M05 + M12 (Android Keyboard, Bengali Phonetic Input and Safe Text Insertion). The exact P12 prompt is also surfaced under `03_NEXT_PROMPT/P12_...md` for convenience; the full prompt package remains the controlling source.

Do not infer or redesign group membership, module ownership, project paths or interfaces. Resolve them from the original Architecture/P02 ownership map and the original prompt package.

## 3. Approved sequential state

`G01 APPROVED → G02 APPROVED → G03 APPROVED → G04 MAY START`

This is a sequential approval chain, not permission for parallel implementation. Only the current group's authorized prompt/module scope may be implemented. The independent reviewer/Owner, not the implementation agent, controls approval.

## 4. Important inherited constraints and verification limits

- G02 P09 has 12 hardware-matrix checks recorded `NOT_RUN` due to the absence of physical Android 14–17 devices. Do not relabel them PASS.
- G03 v1.0.8 is independently approved for sequential progression, but Android Build, Gradle Test, Compose UI Runtime Test and Android Lint remain `ANDROID_BUILD_TEST_LINT_DEFERRED_BY_OWNER`. G03's 147 declared tests were not runtime-executed in the final source review.
- G03 owner change request `CR-G03-P11-PROTO-DATASTORE-001` remains `OWNER_APPROVED_PARTIAL_PIN — PROTOBUF_NUMERIC_PINS_STILL_REQUIRED`. The DataStore library reuses the G02-approved `1.2.0`; numeric pins for `protobuf-javalite` and the Protobuf Gradle plugin remain unapproved Owner decisions. Do not invent or apply those pins without authorization.
- Preserve P08/P23 ownership boundaries: P08 owns canonical Gradle foundation/catalogue and P23 assembles the final root. Do not change root Gradle ownership merely because a downstream group needs a dependency.
- Preserve the original 24 prompts, 19 modules and 9-group sequential architecture. The abandoned parallel-development model and superseded prompt versions are not authority.

## 5. Exact path layout

- `00_START_HERE/` — this guide.
- `01_AUTHORITY/` — architecture, prompt package, master operating prompt and approval records.
- `02_APPROVED_GROUP_PACKAGES/G01/` — G01 approved ZIP + sidecar.
- `02_APPROVED_GROUP_PACKAGES/G02/` — G02 approved ZIP + sidecar.
- `02_APPROVED_GROUP_PACKAGES/G03/` — G03 approved ZIP + sidecar.
- `03_NEXT_PROMPT/` — convenience copy of the exact P12 prompt from Prompt Package v2.2.0.
- `04_G03_REVIEW_EVIDENCE/` — concise G03 completion/review records and the inherited Owner change request.
- `05_HANDOFF_METADATA/` — machine-readable chain, package manifest, source provenance and file inventory.
- `90_HISTORICAL/` — the original `g3 (5).zip` input preserved byte-for-byte for audit only. It contains a legacy flattened G03 kit and superseded G03 versions. It is NOT the active input tree; never use its stale manifests/paths or old candidate ZIPs as current authority.

## 6. Preflight before implementation

The next agent must:

1. Read this guide and the three independent approval records.
2. Recompute all three group ZIP hashes and inspect their archive integrity.
3. Verify the architecture, 24-prompt ZIP and master operating prompt hashes against `HANDOFF_MANIFEST.json` / `SHA256SUMS.txt`.
4. Open the original P02 map and exact next prompt in the v2.2.0 prompt bundle.
5. Confirm exact assigned paths and inherited constraints before editing any source.
6. Stop and report a precise blocker if a hash, authority, ownership or required decision is missing or inconsistent.

This handoff package supplies approved predecessor sources and authorities. It does not itself implement G04 or approve a G04 implementation.
