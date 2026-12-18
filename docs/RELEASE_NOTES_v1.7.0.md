# Gilbert Obfuscator v1.7.0 处理日志

日期：2026-12-18 · 版本：v1.7.0 · 上一版：v1.6.0

## 一、改动

1. 上传入口合并为顶部单一入口（`<input multiple>`）：1 张 → 单图流程，多张 → 自动 `batchPickFiles + batchRun`；移除批量区的「选择图片 / batchFiles / batchDoCrop」，统一用顶部「自动识别并裁剪」。
2. 算法同源说明移出页头，改为页尾 Section `#algoSec`（`.algo-box`）。
3. 默认值：手动次数 N 4 → 1；自动范围 20 → 16（新增 8 选项）。
4. 「单次执行 + 下拉」→ 两个直接按钮 `#btnDecN`「解混淆 N 次」、`#btnEncN`「混淆 N 次」。
5. 状态栏文案「手动次数 N 可自行设置」+ `#modeRule` 规则行；`setMode()` 实现三条规则：初始/重置回首图、非Confused→Confused 基于当前图继续、已 Confused 再次点击视为新情况（`resetWorkingToOrigin()`）。
6. `buildSource()` 载入新图时 `setMode('confused', true)`。

## 二、验证

语法通过；HTML 标签平衡；82 个 id 全命中；0 外链；文件 110,316 字节。

## 三、说明

「默认值改为 1」按「手动次数 N」理解（工作边长上限仍是下拉、默认原图不缩放）。如需改上限默认值请告知。
