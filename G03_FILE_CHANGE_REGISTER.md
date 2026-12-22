# G03 v1.0.8 File Change Register

- **Baseline:** `Local_Voice_G03_Native_App_Shell_and_Local_Data_v1.0.7.zip` (`6bda09e9035d45e15579461a8dad651e3d7662ac072394350c8887360e0fe8ef`)
- **Status:** `SUBMITTED_FOR_INDEPENDENT_SOURCE_REVIEW — ANDROID_VERIFICATION_DEFERRED_BY_OWNER`
- **Deferred:** `ANDROID_BUILD_TEST_LINT_DEFERRED_BY_OWNER`
- **Scope Audit:** 1 prod + 1 test source modified, 0 source added, 0 source removed, 136/138 baseline source files byte-for-byte unchanged.

## Modified Source Files
| File | v1.0.7 SHA-256 | v1.0.8 SHA-256 | Reason |
|---|---|---|---|
| `production/feature/shell/src/main/kotlin/com/localvoice/feature/shell/state/ShellStateController.kt` | `b29d20c0fa1778b85f9c3dd2260bdbe7a6d6a51df3029da9bfb2371648d2a4b8` | `c374b67259b48658d9366f8d41ba4352fa6d55e626dc33dda0b48b5fe89b7b5e` | Fixed continueFromKeyboard() to return KeyboardContinueResult.PersistenceFailed(errorCode, reason) from actual PersistenceErrorState with safe non-empty fallback. |
| `production/feature/shell/src/test/kotlin/com/localvoice/feature/shell/ShellRemediationRegressionTest.kt` | `44359e5a413d7c2b9c73c569f543ba8ea5b77fc78f1b840a82423d6098a26f51` | `70b8840e5387cf96ae230ce56f4805b0a2edd3c3288c7329da6d49ff3c97c0bf` | Added keyboardContinuePersistenceFailureReturnsPersistenceFailedAndStaysOnKeyboard() regression test using existing ConfigurablePreferencesPort. |

## Updated Documentation & Packaging Files
| File | Reason |
|---|---|
| `README.md` | Updated stale v1.0.2 BLOCKED status to current G03 v1.0.8 submission status. |
| `README_START_HERE.md` | Updated reviewer links to v1.0.8 reports and logs. |
| `checkpoints/README.md` | Added historical point-in-time disclaimer without modifying historical checkpoint files. |
| `evidence/G03_V108_KEYBOARD_CONTINUE_RESULT_REPORT.md` | Added focused report for the KeyboardContinueResult compile-blocker fix and regression test. |
| `evidence/logs/v108_static_verification.log` | Added static source audit, KeyboardContinueResult check, and strict v1.0.7 diff log. |
| `G03_COMPLETION_REPORT.md` | Updated to v1.0.8. |
| `G03_FINAL_SELF_REVIEW_REPORT.md` | Updated to v1.0.8 (selfApproved: false). |
| `G03_FINAL_SELF_REVIEW_REPORT.json` | Updated to v1.0.8 (selfApproved: false). |
| `G03_FILE_CHANGE_REGISTER.md` | Updated to v1.0.8 with SHA-256 diff table. |
| `G03_FILE_CHANGE_REGISTER.json` | Updated to v1.0.8 with SHA-256 diff records. |
| `evidence/STAGE_STATUS.json` | Updated to v1.0.8. |
| `evidence/G03_COMMAND_EXECUTION_LEDGER.md` | Updated to v1.0.8. |
| `evidence/G03_COMMAND_EXECUTION_LEDGER.json` | Updated to v1.0.8. |
| `PACKAGE_MANIFEST.json` | Regenerated manifest for all v1.0.8 package contents. |
| `SHA256SUMS` | Regenerated checksums for all v1.0.8 package contents. |
