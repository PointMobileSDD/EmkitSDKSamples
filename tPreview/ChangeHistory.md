# tPreview Change History

## 2026-12-24

- **Version:** 2.0.3
- **Author:** james.jo
- **Commit:** `ab8b613` fix: support newer scanner engines in tPreview sample

### Added
- **Preview and capture now work on newer scanner engines.**

  | Scanner engine | Preview size | Image data |
  |---|---|---|
  | EX30, N5703, S0703 | 640 × 400 | Raw (captured at 2×) |
  | N4603 | 320 × 240 | Raw (captured at 2×) |
  | N6803 | 960 × 400 | Raw (captured at 2×) |
  | E3140 | 1280 × 800 | Raw (captured at 1×) |
  | SE4100, SE4720, SE4770, SE5500 | – | JPEG |

### Fixed
- **The app no longer closes right away on Android 13 and later.**
  On Android 13 (API 33) and later, the `WRITE_EXTERNAL_STORAGE` permission is always denied. The app now skips this request, because saving images to Pictures does not need it.

### Changed
- **Captured images are now saved based on the preview size, not a fixed list of scanner models.**
  - If the preview size is 0, the data is decoded as JPEG.
  - Otherwise, the raw data is turned into a bitmap at twice the preview size (the same size on E3140).
  - New engines that follow these rules no longer need their own capture code.
- **On an unsupported scanner, the app now closes after showing the message** "This device does not support 2D decode function."

### Changed Files
- `app/src/main/java/device/sdk/sample/preview/tPreviewActivity.java`
