# G03 v1.0.8 — KeyboardContinueResult Compile-Blocker Correction Report

- **Status:** `SUBMITTED_FOR_INDEPENDENT_SOURCE_REVIEW — ANDROID_VERIFICATION_DEFERRED_BY_OWNER`
- **Baseline:** `Local_Voice_G03_Native_App_Shell_and_Local_Data_v1.0.7.zip` (`6bda09e9035d45e15579461a8dad651e3d7662ac072394350c8887360e0fe8ef`)
- **Android Verification:** `ANDROID_BUILD_TEST_LINT_DEFERRED_BY_OWNER`
- **Self-Approved:** `false` | **G04 Started:** `false`

## Original Defect (Inherited from Earlier Baseline)
In `production/feature/shell/src/main/kotlin/com/localvoice/feature/shell/state/ShellStateController.kt`, `continueFromKeyboard()` returned `KeyboardContinueResult.BlockedPersistenceFailure` on persistence failure. However, the authoritative sealed interface in `ShellModels.kt` declares:
- `KeyboardContinueResult.Advanced`
- `KeyboardContinueResult.BlockedDisabled`
- `KeyboardContinueResult.BlockedNotSelected`
- `KeyboardContinueResult.PersistenceFailed(errorCode: String, reason: String)`

## Source Correction
Replaced `KeyboardContinueResult.BlockedPersistenceFailure` in `continueFromKeyboard()` with `KeyboardContinueResult.PersistenceFailed`, populated directly from `_persistenceError.value` written by `persistThenApply()`:
- `errorCode`: actual error code (normally `ERR_SHELL_PERSISTENCE_FAILED`), safe non-empty fallback if unexpectedly absent.
- `reason`: actual failure message from the underlying persistence error, safe non-empty fallback if unexpectedly absent.
- `ShellModels.kt`, `persistThenApply()`, and all other onboarding/shell/data code remain unchanged.

## Regression Test Added (`ShellRemediationRegressionTest.kt`)
- Added `keyboardContinuePersistenceFailureReturnsPersistenceFailedAndStaysOnKeyboard()` (reusing existing `ConfigurablePreferencesPort` with `failWrites = true`).
- Verifies result type `KeyboardContinueResult.PersistenceFailed`, matching `errorCode` (`ERR_SHELL_PERSISTENCE_FAILED`), underlying `"Write I/O failure"` message in `reason`, `operation == "continue_from_keyboard"`, recoverable `controller.persistenceError`, onboarding step remaining `KEYBOARD` (both in-memory and `port.savedStep`), and `keyboardSetupState` remaining `NOT_STARTED`.
- Existing `keyboardContinueBlocksWhenDisabledOrNotSelectedAndAdvancesWhenBothTrue()` remains untouched.
- Declared package-wide `@Test` count: **147** (`136` unit + `4` integration + `7` Compose `androidTest`). Runtime execution is `ANDROID_BUILD_TEST_LINT_DEFERRED_BY_OWNER` — declared tests are NOT reported as runtime PASS.

## Strict Baseline Diff vs v1.0.7
| File | v1.0.7 SHA-256 | v1.0.8 SHA-256 |
|---|---|---|
| `production/feature/shell/src/main/kotlin/com/localvoice/feature/shell/state/ShellStateController.kt` | `b29d20c0fa1778b85f9c3dd2260bdbe7a6d6a51df3029da9bfb2371648d2a4b8` | `c374b67259b48658d9366f8d41ba4352fa6d55e626dc33dda0b48b5fe89b7b5e` |
| `production/feature/shell/src/test/kotlin/com/localvoice/feature/shell/ShellRemediationRegressionTest.kt` | `44359e5a413d7c2b9c73c569f543ba8ea5b77fc78f1b840a82423d6098a26f51` | `70b8840e5387cf96ae230ce56f4805b0a2edd3c3288c7329da6d49ff3c97c0bf` |

- Added source files: **0**. Removed source files: **0**.
- All other **136/138** v1.0.7 production/test source files remain byte-for-byte unchanged (including ACK retry in v1.0.7 and `ShellDurableAckOutboxTest.kt`).

## Verification Disclaimer
Static source checks passed **12/12** (`evidence/logs/v108_static_verification.log`), confirming zero `BlockedPersistenceFailure` references in active Kotlin source and all `KeyboardContinueResult` references match `ShellModels.kt`. This static audit is **not** equivalent to Kotlin compiler (`kotlinc`) or Android Gradle execution; Android Build, Gradle Test, Compose UI Runtime Test, and Android Lint remain `ANDROID_BUILD_TEST_LINT_DEFERRED_BY_OWNER`.
