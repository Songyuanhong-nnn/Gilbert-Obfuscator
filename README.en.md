# Gilbert Obfuscator

<div align="center">

<img src="docs/banner.svg" alt="Gilbert Obfuscator" width="100%" />

**Scramble an image beyond recognition — and restore it locally with one click.**
Gilbert space-filling curve pixel permutation · single HTML file · 1–100 rounds · auto-decode · screenshot decode · zero network requests

[![Release](https://img.shields.io/github/v/release/Songyuanhong-nnn/Gilbert-Obfuscator?color=0E7C74&label=release)](https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-FFC53D)](LICENSE)
[![Single file](https://img.shields.io/badge/single--file-HTML-2BC0AE)](index.html)
[![Offline](https://img.shields.io/badge/offline-0%20requests-0E7C74)](#privacy--offline)

**Languages:**
[简体中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) ·
[Deutsch](docs/i18n/de.md) · [Français](docs/i18n/fr.md) · [Español](docs/i18n/es.md) · [Português](docs/i18n/pt.md) · [Русский](docs/i18n/ru.md) · [العربية](docs/i18n/ar.md)

[Run in-browser](https://songyuanhong-nnn.github.io/gilbert-obfuscator/) · [Project site](https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/) · [Standalone app](https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/app.html) · [Manual](docs/USAGE.en.md) · [Algorithm](docs/ALGORITHM.md) · [Changelog](CHANGELOG.md)

</div>

---

## What it is

Gilbert Obfuscator is a **single-file, fully local** image obfuscation / de-obfuscation tool:

- It flattens the 2D pixels into a 1D sequence with a **Gilbert space-filling curve** and applies a fixed shift — the picture looks scrambled, yet it is **pixel-exact reversible**, with no password and no network
- Obfuscation and de-obfuscation are strict inverses and can be stacked **1–100 times**: obfuscate k times → de-obfuscate k times → byte-identical original
- Same algorithm as [xiaofanqiehunxiao.com](https://xiaofanqiehunxiao.com/): for images of identical size that were not recompressed, results are **byte-identical and mutually decodable**
- **Auto decode**: ranks 201 candidates (original + obfuscate 1–100 + de-obfuscate 1–100) by sharpness and returns the clearest one
- **Screenshot decode**: finds the scrambled block inside a screenshot (ignoring black bars, text, buttons), crops it at original pixels (no scaling) and decodes it
- **Zero dependencies, zero network requests**: the whole tool is one HTML file you can double-click

## Features

| Module | Capability |
|---|---|
| Auto mode | Obfuscation chain 1 → R and de-obfuscation chain 1 → R (R = auto range: default 20 → 40 thumbnails; 16 / 100 selectable, 100 → 200); the R-th reverse step restores 100% |
| Auto decode | 1 + 2R candidates (default 20 → 41: original 1 + obfuscate 1–20 + de-obfuscate 1–20; R = 100 → 201) ranked by sharpness (MAD) |
| Screenshot decode | Detects the scrambled block in a screenshot → crops at original pixels (no scaling) → tries 1–R de-obfuscation rounds (default 1–20, max 100) → ±1 / ±2 px edge refinement. After cropping it chains automatically: input replaced by the crop → auto decode → auto mode, all recorded in a processing log |
| Single mode | Manual obfuscate N / de-obfuscate N times (N = 1–100) |
| Input | Drag & drop, file picker, Ctrl+V paste; PNG / JPG / WebP |
| Output | Lossless PNG: single frame, best result, cropped block, 4-column overview sheet |
| Privacy | Single file, zero dependencies, CSP blocks every network connection; images never leave your machine |

## Quick start

1. Open <https://songyuanhong-nnn.github.io/gilbert-obfuscator/> (tool embedded in the page) or <https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/app.html>, or clone the repo and double-click `index.html` (no server, no build, no internet).
2. Drop an image (or paste a screenshot with Ctrl+V).
3. Pick an action: **Auto mode** / **Auto decode** / **Screenshot decode** / **Single mode**.

> The default is “Original (no scaling)”; pixels are kept as-is unless you choose 512 / 768 / 1024 as an upper bound.

## Algorithm (same as xiaofanqiehunxiao.com)

```
u    = Gilbert space-filling curve visiting order (generalized Hilbert curve, length N = W × H)
L    = round((√5 − 1) / 2 × N)          # golden-ratio step ≈ 0.618 × N
obfuscate:   dst[u[(s + L) mod N]] ← src[u[s]]        , s = 0 … N−1
de-obfuscate: dst[u[s]] ← src[u[(s + L) mod N]]        # reverse shift
```

- No password, no parameters; each obfuscation = one shift by L on the curve sequence
- Pixel-exact inverse: obfuscate k → de-obfuscate k → byte-identical original (verified for k = 1…100)
- Note: a Gilbert-obfuscated block is a *displaced image*, not noise — local neighbourhoods survive, so sharpness uses MAD and detection uses decode-verification instead of high-frequency heuristics

Full derivation and measurements: [ALGORITHM.md](docs/ALGORITHM.md).

## Sharpness metric (MAD)

- MAD = mean absolute RGB difference between horizontally / vertically adjacent pixels (0–255)
- Sharpness score = 100 × (1 − MAD / 255)
- Blocks larger than 250 000 pixels are sampled with stride 2; both sides always use the same stride
- Auto decode sorts the 201 candidates by score; a gap ≤ 0.01 is marked as “tied best”

## Screenshot decode pipeline

1. Background colour = per-channel median of samples along the four borders
2. Foreground mask = |Δr| + |Δg| + |Δb| > 36
3. Row projection segmented at 0.35 × peak → column projection inside each row band → candidate rectangles (top 6 by area + full image fallback)
4. Each candidate is **cropped at original pixels (no scaling)** and tested with 1–100 de-obfuscation rounds; lowest MAD wins
5. Success: k ≥ 1 and MAD ≤ 70 and ≤ 80% of the pre-decode MAD
6. Otherwise the top candidate gets ±1 / ±2 px edge refinement and is retested

## Compatibility & limits

| Case | Result |
|---|---|
| Original-size obfuscated image (lossless PNG, not recompressed) | ✅ 100% restore |
| xiaofanqiehunxiao.com output at the same size | ✅ mutually decodable (that site saves JPEG 0.95, so slight colour drift is possible) |
| Compressed by WeChat / a platform, or resized (incl. phone screenshots of a scaled preview) | ❌ pixel mapping destroyed, irreversible |
| Screenshot with bars / text / buttons, block kept at 1:1 pixels | ✅ auto crop + decode |
| Text glued to the image, busy wallpaper | ⚠️ may fail to locate (the UI explains why) |
| Very large images (no scaling by default) | ⚠️ works but slower; pick a 1024 cap if needed |

## Performance (measured)

| Item | Data |
|---|---|
| Curve order generation | 768×768 ≈ 7 ms; 2048×1536 ≈ 38 ms |
| Obfuscate 100 → de-obfuscate 100 | byte-identical round trip |
| Screenshot decode (synthetic 600×500 screenshot) | m=1 → 18 ms; m=37 → 53 ms; m=100 → 130 ms |
| Screenshot decode (960×1280 block, m=37) | k=37 found and restored in 196 ms |
| Scaled negative case (0.9375×) | correctly rejected in ≈ 7.8 s |

## Privacy & offline

- **One file, zero dependencies**: no CDN, no web fonts, no analytics
- CSP: `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data: blob:; connect-src 'none'` — the browser itself forbids any request
- Audit: 0 external http(s) references; no fetch / XHR / WebSocket / sendBeacon

## Project layout

```
Gilbert-Obfuscator/
├── index.html                 ← the tool (single file)
├── docs/
│   ├── index.html             ← project site (multilingual)
│   ├── app.html               ← online copy of the tool (GitHub Pages)
│   ├── banner.svg             ← cover
│   ├── USAGE.md / USAGE.en.md ← manual
│   ├── ALGORITHM.md           ← algorithm notes
│   ├── RELEASE_NOTES_v1.0.0.md
│   └── i18n/                  ← de · fr · es · pt · ru · ar READMEs
├── README.md / .en / .ja / .ko
├── CHANGELOG.md
└── LICENSE
```

## Development / deploy

No build step. Edit `index.html`, then copy it to `docs/app.html`; GitHub Pages serves `main` → `/docs`.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) and [Releases](https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator/releases).

## Author

**Made by Banana (宋沅鸿)**

- GitHub: <https://github.com/Songyuanhong-nnn>
- Project site: <https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/>
- Issues & ideas: please open an Issue

## License

MIT License — see [LICENSE](LICENSE).
