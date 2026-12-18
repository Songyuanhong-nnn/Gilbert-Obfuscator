# User Manual (Help)

Gilbert Obfuscator runs from a single file: double-click `index.html` (or open <https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/app.html>).

---

## 1. Layout at a glance

| Area | Purpose |
|---|---|
| Drop zone | Drag an image in / click to pick a file / Ctrl+V to paste a screenshot |
| Max side | Default “Original (no scaling)”; optionally 1024 / 768 / 512 |
| Manual count N | Rounds used by single mode, 1–100 |
| Auto mode | Builds chains 1→100 (obfuscate) and 1→100 (de-obfuscate): 200 thumbnails |
| Auto decode | Ranks 201 candidates by sharpness and shows the clearest |
| Screenshot decode | Finds and crops the scrambled block in a screenshot, then decodes |
| Obfuscate N / De-obfuscate N | One-off operations; result in the “single result” panel |
| Progress bar | Current step and timing |

## 2. Quick start

1. Open the page and drop an image into the dashed box (or paste a screenshot with Ctrl+V).
2. File info appears: original size, working size, `L`.
3. Pick a button:
   - **Auto mode** — browse rounds 1–100 as thumbnail grids.
   - **Auto decode** — you don’t know how many rounds: let it find the answer.
   - **Screenshot decode** — you only have a screenshot with bars / text: crop first, then decode.
   - **Single mode** — you know N: set N and click.

## 3. The four functions

### 3.1 Auto mode

> The range comes from the “自动范围” selector: default 20 (1–20 obfuscate + 1–20 de-obfuscate = 40 thumbnails); 16 or 100 selectable (100 → 200 thumbnails).

- **Obfuscation chain**: rounds 1 → 100 (applied cumulatively).
- **De-obfuscation chain**: starting from the 100-round result, undo one round at a time: de-obfuscate 1 … 100 (the 100th restores the original).
- Each card shows its index and “match with original”; the 100th card shows “Restored ✓ 100%”.
- Click a card for the full-size preview and PNG download.
- “Download sheet” at each group header exports a 4-column PNG overview.
- On large images at original size, 100 rounds takes a while (every thumbnail is generated).

### 3.2 Auto decode

> Candidates = 1 + 2R: default R=20 → 41; 16 → 33; 100 → 201.

- 201 candidates: original (1) + obfuscate 1–100 + de-obfuscate 1–100.
- Score: MAD (mean absolute RGB difference between adjacent pixels, 0–255); sharpness = 100 × (1 − MAD/255).
- Output: best candidate full-size + ranked grid; ties (score gap ≤ 0.01) get a “tied best” badge.
- If the input is an m-round obfuscated image (original size, uncompressed), the “de-obfuscate m” candidate wins and restores 100%.
- If the input is already clean, the best is “Original (untouched)”.

### 3.3 Screenshot decode (auto crop)

Use when a scrambled image was screenshotted with bars, text or buttons around it.

Pipeline:
1. Background colour = per-channel median of border samples
2. Foreground mask = |Δr| + |Δg| + |Δb| > 36
3. Row projection segmentation → column projection → candidate rectangles (top 6 by area + full-image fallback)
4. Each candidate is **cropped at original pixels (no scaling)** → try de-obfuscate 1–100 → lowest MAD wins
5. If nothing succeeds, the top candidate gets ±1/±2 px edge refinement

Result panel (three columns):
- **Screenshot + detection box** (red = crop)
- **Cropped block** (as-is, original pixels)
- **Decoded result**

Info rows: crop rect, rounds used, sharpness (MAD before → after), timing. Buttons: “Download cropped block PNG (no scaling)” and “Download decoded PNG”.

Failure messages:
- “未检测到混淆纹理区域” → no candidate found (busy background / tiny image / text glued to the image)
- “已定位图块，但解混淆 1–100 次均未见清晰化” → the block was rescaled/compressed, or was never obfuscated

### 3.5 Chained flow after cropping (v1.1.0)

Once screenshot decode yields a cropped block, the tool proceeds automatically in order and records every step in the “Processing log (state tracking)” panel:

1. **Crop & replace input** — the original image is replaced by the cropped block (width/height, Gilbert order and L recomputed); all following steps use the crop;
2. **Auto decode** — ranks the 201 candidates on the crop;
3. **Auto mode** — builds the 1→100 obfuscation and de-obfuscation chains on the crop (200 thumbnails).

The log sits right below the screenshot-decode panel, timestamping each result (crop rect, best candidate & sharpness, chain sizes & timings); “复制日志” copies it. If no block is detected (no crop), the chain does not start.

### 3.4 Single mode

- Set “Manual count N” (1–100)
- **Obfuscate N times**: shift +N×L
- **De-obfuscate N times**: if the loaded image was obfuscated N times with the same algorithm, this is the original

### 3.6 Auto-decode display order (v1.3.0)

The result grid is no longer a plain score sort: **position #1 is always the original image**, **#2 is always de-obfuscate once**, and the rest are ordered by match completeness (sharpness score = 100 × (1 − MAD/255)) descending. The actual top-scoring candidate is still shown in the big preview and the “最优 / 并列最优” badge.

### 3.7 Multi-select · preview · in-page history

- Each auto-decode card has a checkbox; “预览已选” opens a multi-image preview overlay, “保存到历史” stores the picked results (full-resolution PNG data) in the **in-page history**.
- History cards open the decoded image in the lightbox with download; “清空历史” clears it.
- History lives in memory only (no localStorage / sessionStorage) and **is cleared when the page closes**.

### 3.8 自动截混淆图 (de-obfuscate once)

- With the “自动截混淆图” checkbox ticked, “自动还原（按当前选项）” performs **one** de-obfuscation pass only (candidates: original + de-obfuscate ×1) — no 1–R sweep, no auto mode; the log records “② 自动截混淆图（仅解 1 次）”.
- Unticked: auto restore = auto decode (1–R) + auto mode, as before.

### 3.9 Rating · training data · manual crop

- The crop result area adds “裁剪预期效果评分”: 1–5 stars, low-score flag (≤2 stars counts as low), correction note. Samples record `{autoRect, finalRect, rating, low, ok, k, mad, dims}` (no pixels).
- “导出训练数据” downloads JSON (`gilbert_training_samples_*.json`); low-score samples are tagged `low:true` for later optimisation.
- “手动裁剪编辑” is a canvas crop editor over the original screenshot: drag to move, drag corners to resize, live x/y/w/h; “用此框裁剪并解码” re-crops, re-decodes and continues the chain.

### 3.10 Batch pipeline (multi-image)

- Pick several images at once in “批量一条龙” (untick “自动识别并裁剪” to decode whole images only).
- “一键处理全部” processes each: recognise → (optional) crop → search de-obfuscation with the auto range → result card; cards show crop size / rounds / match score, independent from the single-image flow.
- Tick cards and “保存勾选到历史”, or click a card to view/download.

### 3.11 One-click decode (v1.4.0)

Three entries only:

| Button | What it does |
|---|---|
| **一键解码** | With “自动识别并裁剪” ticked: detect block → crop at original pixels → replace input → decode & rank. Unticked: decode & rank the whole image |
| **生成链一览** | Build the 1–R obfuscation and 1–R de-obfuscation chains (R = auto range, default 20, max 100) |
| **单次执行** | Run “manual N” rounds in the direction chosen in the dropdown (encrypt / decrypt) |

The chain overview is **no longer generated automatically** after cropping.

### 3.12 Ranking and picking a result

Position #1 is always **de-obfuscate 3 times** (`PRIORITY_K = 3`), the rest sorted by match completeness; the true top scorer is badged “最清晰”, the pinned one “优先”. **Click a thumbnail** to make it the chosen result shown in the big preview; download it or “保存这张到历史”. Double-click for full-size view.

### 3.12.1 Ranking rule (v1.5.0)

Both single-image and per-task rankings pin six candidates first: **de-obfuscate 1, 2, 3 → obfuscate 1, 2, 3**, then the rest sorted by match score descending (ties: larger k first). The top scorer is badged “最清晰”, the pinned head “置顶”.

### 3.13.1 Manual crop (v1.5.0)

- Single image: “手动裁剪” opens a canvas over the original image; drag the red box / corners, then “应用裁剪并解码”. If auto-detection fails the editor opens automatically; if restoration fails or the score is < 70 a “裁剪可能不到位” hint appears.
- Multi image: every task has a “裁剪” button that edits the crop box on that task's original image; applying re-crops and re-ranks.

### 3.14 Merge (v1.5.0)

After picking a result in two or more tasks, click “合并已选”: results are stitched into a grid image and stored in the in-page history; click it to view/download.

### 3.13 Task-based multi-image (v1.4.0)

1. Pick images in “多图批量”, tick/untick “自动识别并裁剪”;
2. “一键处理” only detects and crops (no decoding); each detected block becomes a task (max 4, dropping the whole-image fallback and fragments under 20% of the largest block);
3. Expanding a task decodes it and ranks the candidates;
4. Click a candidate to set it as the task result, then “保存这张到历史” or download;
5. Multiple blocks in one screenshot produce multiple independent tasks.

## 4. Parameters & output

| Parameter | Notes |
|---|---|
| Max side | Original (no scaling, default) / 1024 / 768 / 512; scaling only when you pick a cap |
| Manual N | 1–100 |
| Output | PNG (lossless), file names prefixed `obf_*` |
| Downloads | Per card (in lightbox), best result, cropped block, decoded result, overview sheet |

## 5. FAQ

**Q: I sent the scrambled image through WeChat, why doesn’t it decode?**
A: The platform recompresses / resizes it, destroying the pixel mapping. Send the original PNG file instead.

**Q: It looked fine in my phone gallery, but decoding the screenshot fails?**
A: Phones display images scaled down (e.g. 1024×1365 shown as 960×1280, exactly 15/16). Those pixels are interpolated and irreversible. Use the original file.

**Q: No change after de-obfuscating 1–100 times?**
A: The block is not from this algorithm (or was rescaled/compressed). Auto decode reports the reason.

**Q: What does MAD mean?**
A: Mean absolute RGB difference between adjacent pixels (0–255). Lower = smoother/clearer. Obfuscation raises it; correct de-obfuscation brings it back down.

**Q: Big image is slow?**
A: Original size is kept by default. Pick 1024 / 768 / 512 to speed up (but then it no longer matches the original size for undoing).

**Q: Does it upload my image?**
A: No. Single file + CSP `default-src 'none'; connect-src 'none'` blocks every network request; source has no external links and no fetch/XHR/WebSocket/sendBeacon.

**Q: Interoperable with xiaofanqiehunxiao.com?**
A: Same algorithm. Same-size, uncompressed images are mutually decodable. That site exports JPEG 0.95 (lossy), so slight colour drift is possible.

## 6. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Nothing happens after load | Unsupported browser | Use a modern Chrome / Edge / Firefox / Safari |
| Auto mode very slow | 100 rounds × large original | Pick a smaller cap or use Auto decode |
| Red box covers the whole screenshot | No candidate found, fell back to full image | Make sure the block is complete and the background is not busy |
| “未成功” in screenshot decode | Block rescaled/compressed, or not obfuscated | Retry with the original file |
| Decoded image slightly off colour | Source came from JPEG 0.95 | Expected |
| PNG is 1000+ KB | Original size + lossless | Expected |

## 7. Shortcuts

- Drag / click / Ctrl+V paste
- `Esc` or click the backdrop closes the lightbox
- “Download sheet” = 4-column PNG; each card downloads individually

## 8. Browser requirements

Modern browser with `Canvas 2D`, `ImageData`, `Uint8ClampedArray`, `requestAnimationFrame`; Windows / macOS / Linux / Android / iOS; no server, no build, works from `file://`.

## 9. More

- Algorithm: [ALGORITHM.md](ALGORITHM.md)
- Changelog: [CHANGELOG.md](../CHANGELOG.md)
