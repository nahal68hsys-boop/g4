# Owner Change Request: `CR-G03-P11-PROTO-DATASTORE-001` (Updated v1.0.3)

- **Status:** `OWNER_APPROVED_PARTIAL_PIN — PROTOBUF_NUMERIC_PINS_STILL_REQUIRED`
- **Updated (UTC):** `2026-12-22T06:11:34Z`
- **Applied in v1.0.3 (`production/gradle/libs.versions.toml`):**
  - Added `androidx-datastore = { module = "androidx.datastore:datastore", version.ref = "datastore" }` reusing G02's already-pinned `datastore = "1.2.0"`.
  - Before SHA-256: `9855f4b1ebb997da94bf0146344b8730eea21ae4c114b8d2754e1ce81e4aa48f`
  - After SHA-256: `64efdb5804f1e336926b83306aede8303bce63195348734781ac972aec2a0257`
- **Authored in v1.0.3:**
  - Canonical `.proto` schemas (`localvoice_preferences.proto`, `localvoice_secrets.proto`).
  - Real app-private `androidx.datastore:datastore` (1.2.0) binary Proto3 wire-format backends (`ProtoPreferencesBackend`, `ProtoSecretStorageBackend`) with restart-safe, idempotent migration and quarantine recovery.
- **Still pending Owner numeric version pins (NOT invented):**
  - `protobuf = "<OWNER_TO_PIN>"` (`com.google.protobuf:protobuf-javalite`)
  - `protobufPlugin = "<OWNER_TO_PIN>"` (`com.google.protobuf` Gradle plugin)
  - Neither G01 v1.1.6, G02 v1.0.2, Master Architecture v3.1.0, Prompt Package v2.2.0, nor `CR-G03-P11-PROTO-DATASTORE-001` contained numeric pins for those two entries.
