# tScanner Change History

## 2026-12-24

- **Version:** 1.0.4
- **Author:** james.jo
- **Commit:** `0ec870b` fix: run tScanner sample on models not named PM

### Fixed
- **The scanner now starts on Point Mobile devices whose model name does not start with "PM"** (e.g. TR54, PS32).
  - Before: `MainActivity` checked `Build.MODEL.startsWith("PM")`. On other models it skipped all scanner setup in `onCreate()`, `onResume()` and `onPause()`, so the screen stayed blank and no barcode could be scanned.
  - Now: the model name check (`isPMModel()`) has been removed, and the scanner is set up on every device.

### Notes
- Phones without the `device.sdk` library still cannot install this app, because the manifest declares the library as required.

### Changed Files
- `app/src/main/java/device/sdk/sample/scanner/MainActivity.java`
