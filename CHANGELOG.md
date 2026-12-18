# Changelog

All notable changes to Gilbert Obfuscator are documented in this file.

## [1.0.0] – 2026-12-18

First public release.

### Added

- **Core**: Gilbert space-filling curve pixel permutation (`gilbertOrder`) + golden-ratio shift `L = round((√5−1)/2 × N)`; obfuscate / de-obfuscate are pixel-exact inverses; byte-verified against the algorithm used by xiaofanqiehunxiao.com.
- **1–100 rounds**: `MAX_K = 100`; obfuscate k → de-obfuscate k restores the original byte-for-byte (k = 1…100 verified).
- **Auto mode**: builds the obfuscation chain 1 → 100 and the de-obfuscation chain 1 → 100 (200 thumbnails); the 100th reverse step shows “Restored ✓ 100%”. Per-card preview / PNG download; 4-column overview sheet export.
- **Auto decode**: 201 candidates (original 1 + obfuscate 1–100 + de-obfuscate 1–100), ranked by MAD sharpness, ties within 0.01 marked “tied best”.
- **Screenshot decode**: background estimation → foreground mask → row/column projection segmentation → candidate rectangles → crop at original pixels (no scaling) → try de-obfuscate 1–100 → ±1/±2 px edge refinement. Three-column result view, cropped-block and decoded PNG downloads.
- **Single mode**: manual obfuscate N / de-obfuscate N (N = 1–100).
- **Inputs**: drag & drop, file picker, Ctrl+V paste; PNG / JPG / WebP; working size defaults to original (no scaling), optional 1024 / 768 / 512 cap.
- **Outputs**: lossless PNG (single frame, best result, cropped block, overview sheet).
- **Privacy**: single HTML file, zero dependencies, CSP `default-src 'none'; connect-src 'none'`; 0 external references, no fetch/XHR/WebSocket/sendBeacon.
- **Docs**: multilingual README (简体中文 · English · 日本語 · 한국어 · Deutsch · Français · Español · Português · Русский · العربية), user manual (zh / en), algorithm notes, release notes, project landing page (zh / en / ja / ko).
- **Performance**: fast thumbnail path (nearest-neighbour downsample → small canvas), MAD stride-2 sampling on large blocks, early stop when a candidate becomes “natural”, edge refinement limited to the top candidate.

### Known limitations

- Rescaled, resampled or recompressed images are mathematically irreversible (this includes screenshots of a scaled phone preview).
- Text glued to the image or busy wallpapers may prevent automatic block detection.
- No password: this is reversible obfuscation, not encryption.

[1.0.0]: https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator/releases/tag/v1.0.0
