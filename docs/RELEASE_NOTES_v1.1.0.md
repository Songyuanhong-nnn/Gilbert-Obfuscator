# Gilbert Obfuscator v1.1.0 — 处理日志

**发布日期**：2026-12-18
**Tag**：`v1.1.0`
**附件**：`GilbertObfuscator-v1.1.0.html`（单文件工具，无依赖）

---

## 一、需求原文

> 请完善现有流程：裁剪完成后，将输入图片从原图替换为裁剪后的图片，并以裁剪后的图片作为后续处理对象；随后依次执行一次搜索、自动解码和自动模式处理。处理完成后，更新 GitHub 上的相关内容，整理并写好处理日志，将日志发布到 Releases，并通过企业微信把生成的 HTML 文件发送给我。请确保各步骤按顺序执行且状态可追踪。

## 二、改动内容（工具 `index.html`）

### 1. 截图解码完成后的自动衔接流程（核心改动）

`runShotDecode()` 在完成「检测 → 裁剪 → 解码」并把结果渲染到三栏之后，若已得到裁剪图（`res.crop`），会**同步**执行：

| 顺序 | 步骤 | 具体动作 |
|---|---|---|
| ① | **裁剪并替换输入** | `state.data = res.crop.slice()`；`state.W = rect.w`、`state.H = rect.h`；重算 `state.order = gilbertOrder(W,H)` 与 `state.L = goldenStep(W×H)`；清空 `state.autoCands`；`state.img = null`；把 `#fileInfo` 更新为「输入已替换为截图裁剪块 W×H · L=…（源截图坐标 x,y）」。**原图被替换，后续所有步骤都以裁剪图为对象。** |
| ② | **自动解码（搜索最清晰）** | 调用 `runAutoDecode()`：在原裁剪图上生成 201 个候选（原样 1 + 混淆 1–100 + 解混淆 1–100），按 MAD 清晰度排序取最优。 |
| ③ | **自动模式** | 调用 `runAuto()`：在裁剪图上生成混淆链 1→100 与解混淆链 1→100，共 200 张缩略图一览（第 100 次逆解 100% 还原裁剪图）。 |

衔接逻辑为 `async/await` 顺序执行：`await runAutoDecode()` 完成后才 `await runAuto()`，前一步未结束不会进入下一步。

### 2. 状态可追踪：新增「处理日志」区

- 新增 `#flowSec` 区块：标题「处理日志（状态追踪）」+ 有序列表 `#flowList` + 「复制日志」按钮（`navigator.clipboard` 写入剪贴板）。
- `flowLog(step, msg)` 在每一步完成时追加一条记录：`[HH:MM:SS] 步骤名：内容`，同时累积到 `window.__flowText`。步骤名：
  - `① 裁剪并替换输入`（裁剪框坐标、尺寸、替换说明）
  - `② 自动解码（搜索最清晰）`（候选数、最优候选名、清晰度分、耗时 ms）
  - `③ 自动模式`（生成的链长度、张数、耗时 ms）
- `resetFlow()`：每次截图解码开始 / 载入新图时清空日志并隐藏区块。
- 进度条文案结束时显示「流程完成：① 裁剪替换 → ② 自动解码 → ③ 自动模式（详见「处理日志」）」。

### 3. 配套 UI 行为调整

- `runAuto()` 不再隐藏 `#autoSec` / `#shotSec`；`runAutoDecode()` 不再隐藏 `#shotSec`（此前会互相隐藏，衔接时会把上游结果吞掉）。现在三个区块（截图解码 → 自动解码结果 → 混淆链/解混淆链）同时可见，与处理日志顺序一致。
- `buildSource()` 新增 `resetFlow()`（换图后日志与区块归零）。
- CSS 增加 `.flow` 列表样式；事件绑定新增 `#dlFlow` 复制日志。

> 语义说明：需求中的「一次搜索」与「自动解码」为同一功能（自动解码即「搜索最清晰」），实现为候选排序一次；随后执行自动模式。全流程顺序：截图解码（检测/裁剪/解码）→ 替换输入 → 自动解码 → 自动模式。

## 三、执行顺序与状态追踪对照

1. 截图解码（`scanShot`：背景估计 → 前景掩码 → 投影分段 → 候选矩形 → 裁剪解码 1–100 次 → 需要时 ±1/±2 边界微调）
2. 日志「① 裁剪并替换输入」
3. 自动解码（201 候选排序）→ 日志「② 自动解码（搜索最清晰）」
4. 自动模式（200 张一览）→ 日志「③ 自动模式」
5. 进度条最终状态：流程完成
6. 复制日志 / 下载各结果（原有按钮保留）

## 四、验证

- `node -e "new Function(script)"`：整段脚本语法通过（工具 51,777 字节）。
- 衔接代码路径检查：只有 `res && res.crop` 存在时才执行（未检测到候选时只显示失败提示，不触发后续）；`state.W/H/order/L` 与后续 `runAutoDecode`/`runAuto` 使用的变量一致；`runAutoDecode` 的 `state.busy` 在调用前已复位为 `false`。
- 兼容旧行为：直接点「自动模式 / 自动解码 / 单次」按钮的逻辑与 1.0.0 相同（仅不再互相隐藏结果区）。

## 五、GitHub 更新

- `main` 分支提交：更新 `index.html`、`docs/app.html`、`CHANGELOG.md`、`docs/USAGE.md`、`docs/USAGE.en.md`、`README.md`、`README.en.md`、`docs/index.html`，新增 `docs/RELEASE_NOTES_v1.1.0.md`。
- 新 Tag：`v1.1.0`（annotated）
- 新 Release：`v1.1.0`，附件 `GilbertObfuscator-v1.1.0.html`
- GitHub Pages（`main` → `/docs`）随提交自动重新发布。

## 六、交付（企业微信）

- 企业微信文件消息：`GilbertObfuscator-v1.1.0.html`（发送方：宋沅鸿的机器人 → 本人单聊）。
