# Changelog

All notable changes to Gilbert Obfuscator are documented in this file.

## [1.7.2] – 2026-12-18

### Changed
- **去掉「图片状态」栏**（Confused / 非Confused 分段控件及其规则文案整段移除）。
- **手动次数 N 与自动范围并排一行**；「工作边长上限」单独占一行（两列网格，移动端仍为两列并排）。
- **「解混淆 N 次」「混淆 N 次」恢复为两个直接按钮**，不再随状态变向（状态已移除）。

### Removed
- 状态机相关代码与样式（setMode / initMode / MODE_TEXT / resetWorkingToOrigin / .state-bar / .seg / .pill 等）。

[1.7.2]: https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator

## [1.7.1] – 2026-12-18

### Fixed
- 非Confused 状态置顶顺序修正为「混 1/2/3 → 解 1/2/3」（此前直接反转数组得到 3,2,1 的倒序）。
- 状态重置（`resetWorkingToOrigin`）时清空并隐藏旧排行与单次结果，不再残留过期展示。
- 移除因删除复选框而失效的分支（optOneCut → continueChain 单次路径）。

### Changed（界面精简）
- 主操作 5 按钮 → 4 按钮：`解混淆 N 次` / `混淆 N 次` 合并为一个随状态变向的按钮（Confused → 解混淆 N 次，非Confused → 混淆 N 次；改 N 实时更新文案）。
- 「自动截混淆图」复选框移除；「自动识别并裁剪」并入操作行。
- 状态条去掉多余的 pill 与长规则段，只留分段控件 + 一行说明。
- 删除已废弃的已选预览浮层（DOM / CSS / JS 约 40 行）。
- 「多图批量」区块默认隐藏，存在多图任务时才显示；「生成链一览」按钮文案去掉括号说明。
- 文件：110,316 → 约 95 KB 字符（106,xxx 字节）。

## [1.7.0] – 2026-12-18

### Changed
- **上传入口合并**：移除「多图批量」区重复的「选择图片」按钮与第二个文件框；顶部单一上传框支持多选——选 1 张走单图流程，选多张自动进多图任务并立即识别（复用同一「自动识别并裁剪」开关）。
- **算法同源说明下移**：从页头移出，改为页尾独立 Section「算法同源说明」。
- **默认值**：手动次数 N 默认 4 → 1；自动范围默认 20 → 16，新增 8 选项（8 / 16 / 20 / 100）。
- **「单次执行 + 下拉」改为两个直接按钮**「解混淆 N 次」「混淆 N 次」，不再二次展开。
- 状态栏说明改为「手动次数 N 可自行设置」，并补充状态规则一行：基础操作均基于第一版 Confused 状态；下一步标记为 Confused 则基于当前图继续；已 Confused 再次点击 Confused / 非Confused 视为新的情况（基准重置为首次载入图）。
- 新载入图片自动回到 Confused 状态。

[1.7.0]: https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator

## [1.6.0] – 2026-12-18

### Added
- **Confused / 非Confused 状态切换**：顶部新增分段控件（segmented control），点击即时高亮并同步右侧状态胶囊、说明文案、排行区标题与「单次执行」默认方向。Confused → 排行优先解 1/2/3；非Confused → 排行优先混 1/2/3。
- **移动端裁剪可用**：画布改为指针事件（pointer events）+ `setPointerCapture`，触摸命中半径由 11px 提升到 26px；框外按下可直接拖出新框；`touch-action:none` 防止页面跟着滑动；画布分辨率跟随容器宽度。

### Changed
- **版式与层次**：统一 4/8/12/16/24/32 间距刻度与 8/12/16 圆角；区块改为上分隔线 + 标题左侧色条；卡片加内边距与柔和阴影；进度条与表单之间加虚线分隔；标题与说明文案行宽限制在 76ch。
- **响应式**：新增 900px 与 720px 两档断点。手机上主按钮占满整行、其余按钮两列、下拉满行；缩略图网格按 46vw / 40vw 自适应；进度条改为纵向；灯箱与浮层边距收窄；触摸设备按钮最小高度 42px。
- 状态切换会写入处理日志（「状态：Confused / 非Confused」）。

[1.6.0]: https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator

## [1.5.0] – 2026-12-18

### Added
- **手动裁剪（单图 + 多图全覆盖）**：顶部新增「手动裁剪」按钮，随时在原图上拖红框重裁并解码；自动未识别到图块时自动打开手动裁剪；裁剪疑似不到位时给出评估提示。多图每个任务内新增「裁剪」按钮，可在该图原图上拖红框，应用后按原图重切并重新解码排行。
- **多图合并**：批量区新增「合并已选」，把已选定结果的多个任务拼成网格图（自动存入网页历史，点图可看大图/下载）。
- 多图任务候选补齐「混淆 1–R 次」，与单图一致。

### Changed
- **排行置顶规则**改为 6 项：解混淆 1、2、3 次 → 混淆 1、2、3 次（`PINNED`），其余按匹配完整度分数降序；单图排行与任务内排行一致。
- 任务排行徽标：分数最高标「最清晰」，置顶首位标「置顶」。
- 按钮精简：去掉重复的「预览已选」与截图信息区的重复下载按钮。

### Removed
- 移除旧的专用裁剪画布事件代码，统一为 `mountCropEditor()`（单图与多图共用，指针事件 + 指针捕获）。

[1.5.0]: https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator

## [1.4.1] – 2026-12-18

### Changed
- **排行置顶改为「解混淆 3 次」**（`PRIORITY_K = 3`）：解码排行与任务内排行都把「解混淆 3 次」固定放在第 1 位，其后按匹配完整度从高到低（并列时解混淆次数大者在前）。原先的「原图 / 解混淆 1 次固定在前」规则取消。
- 首位项标「优先」徽标；分数真正最高的候选仍标「最清晰」，两者可能不是同一张。
- 初始大图跟随置顶项（解混淆 3 次），状态栏同时给出首位与最高分。

[1.4.1]: https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator

## [1.4.0] – 2026-12-18

### Changed
- **按钮合并**：顶部由 5 个按钮 + 1 个复选框收敛为「一键解码 / 生成链一览 / 单次执行（含混淆·解混淆下拉）」，并新增「自动识别并裁剪」开关。原「自动模式 / 自动解码 / 截图解码 / 仅混淆 N 次 / 仅解混淆 N 次」入口合并到上述三项。
- **一键解码**：勾选「自动识别并裁剪」时 = 识别图块 → 裁剪（不缩放）→ 替换输入 → 解码排行；不勾选时 = 对整图直接解码排行。
- **衔接流程不再自动生成链一览**：裁剪后只做解码排行，避免一次产生上百张图；需要 1–R 全览时单独点「生成链一览」。

### Added
- **多图任务式 section**：多图区改为任务列表，每个检测出的图块生成一个任务（最多 4 块、剔除整图兜底框与碎片）。**点开任务才解码**，按匹配完整度排行，点选一张即作为该任务结果在左侧大图展示，并可「保存这张到历史」/ 下载 PNG。
- 任务候选惰性计算：只缓存分数与缩略图，点选时才按次数重算全尺寸像素，多任务并存不炸内存。
- 解码排行区：点选缩略图即作为「已选结果」在大图展示（双击看原尺寸），可直接「保存这张到历史」；截图裁剪结果区按钮精简为「下载解码结果 PNG / 保存到历史」。

### Removed
- 移除「自动还原（按当前选项）」按钮与 `runAutoRestore()`；移除批量区「保存勾选到历史」按钮（改为任务内逐条保存）。

[1.4.0]: https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator

## [1.3.0] – 2026-12-18

### Added / Changed
- **Auto-decode display order**: the result grid now always puts **#1 = original image**, **#2 = de-obfuscate once**, and the rest sorted by match completeness (sharpness score) descending. The best candidate is still shown in the top preview and the “最优 / 并列最优” badge.
- **候选多选 · 预览 · 网页历史**: every auto-decode card gets a pick checkbox; “预览已选” opens a multi-image overlay; “保存到历史” stores full-resolution decoded images in an in-memory list (`historyStore`, no localStorage/sessionStorage — cleared when the page closes). History cards open the decoded image in the lightbox with download; “清空历史” clears.
- **自动截混淆图**: new checkbox near the progress bar; when checked, the post-crop chain (“自动还原”) only performs **one single de-obfuscation pass** (2 candidates: original + de-obfuscate ×1) and skips the 1–R candidate sweep and auto mode. “自动还原（按当前选项）” button added to the crop result panel.
- **裁剪预期效果评分 + 训练数据**: 1–5 star rating, low-score flag (≤2 or checkbox), correction note; records {autoRect, finalRect, rating, low, ok, k, mad, image dims} in memory; export JSON (`导出训练数据`) for later model/rule optimisation; low-score samples tracked separately.
- **网页内手动裁剪编辑**: canvas crop editor on the original screenshot (drag box / drag corners), live x/y/w/h readout, “用此框裁剪并解码” re-crops, re-decodes and re-runs the chain.
- **批量一条龙（多图）**: multi-file picker, optional auto crop toggle, one-click process all (recognise → crop → decode, or whole-image decode), per-item cards with preview / download, multi-select and “保存勾选到历史”.
- Fixed: `continueChain` was invoked while `state.busy` was still true from manual-crop / auto-restore wrappers (would early-return); busy is now released before the chain starts.

[1.3.0]: https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator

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
