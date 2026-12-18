# Changelog

All notable changes to Gilbert Obfuscator are documented in this file.

## [1.2.0] – 2026-12-18

### Changed
- **Default range is now 20 (upper bound stays 100)**: added `DEFAULT_K = 20` alongside `MAX_K = 100`, plus a new “自动范围（默认 20 · 上限 100）” selector with 16 / 20 / 100.
  - Auto mode: default 1–20 + 1–20 (40 thumbnails); pick 100 for the full 1–100 (200 thumbnails).
  - Auto decode: default 41 candidates (1 + 20 + 20); pick 100 → 201.
  - Screenshot decode: de-obfuscation search follows the range (`scanShot(..., kLimit)`), default 1–20.
  - Manual single mode N stays 1–100. Labels and “restored at round N” checks follow the selected range.
- **Embedded runnable site**: the project landing page (repo `docs/index.html` and the HuiYE personal-site sub-site `gilbert-obfuscator/`) now embeds the full tool in-page via iframe, so visitors can run it directly from the website. Personal main site (HuiYE) project & sub-site cards and the root profile site (Songyuanhong-nnn.github.io) gained entries.
- **Releases**: no new release for 1.2.0 — GitHub Releases stays at `v1.1.0` (with `GilbertObfuscator-v1.1.0.html`); v1.2.0 ships via `main` + websites.
- Docs: `docs/RELEASE_NOTES_v1.2.0.md` (processing log), README / USAGE / ALGORITHM updated.

[1.2.0]: https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator

## [1.1.0] – 2026-12-18

### Added
- **截图解码后的自动衔接流程**：裁剪完成后，输入图片由原图替换为裁剪图（`state.data / W / H / order / L` 全部重算），随后按顺序自动执行 ① 裁剪并替换输入 → ② 自动解码（搜索最清晰，201 候选）→ ③ 自动模式（1–100 混淆链 + 1–100 解混淆链，200 张一览）。
- **处理日志（状态追踪）**：新增带时间戳的步骤日志面板与「复制日志」按钮；每步完成写入一条记录（裁剪框与尺寸 / 最优候选与清晰度 / 链规模与耗时）。
- 结果区不再互相隐藏（截图解码 / 自动解码 / 自动模式同时可见），以配合衔接流程。
- `docs/RELEASE_NOTES_v1.1.0.md`（本轮处理日志）。

### Changed
- `buildSource()` 换图时清空并隐藏处理日志。

[1.1.0]: https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator/releases/tag/v1.1.0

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
