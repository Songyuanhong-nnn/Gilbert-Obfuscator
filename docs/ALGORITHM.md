# 算法说明（Gilbert 曲线置换）

本文说明 Gilbert Obfuscator 的核心算法、清晰度指标、截图检测流程、兼容性与边界。
（English abstract at the bottom.）

---

## 1. 总览

| 项 | 值 |
|---|---|
| 置换类型 | 空间填充曲线（Gilbert / 广义 Hilbert 曲线）像素置换 |
| 参数 | 无（无口令、无盐、无随机数） |
| 可逆性 | 逐像素严格可逆（混淆 k 次 ↔ 解混淆 k 次） |
| 最大次数 | 100（上限） |
| 默认范围 | 20（「自动范围」可选 16 / 20 / 100；手动单次 N 仍 1–100） |
| 兼容 | xiaofanqiehunxiao.com 同算法（同尺寸可互解） |
| 实现 | 纯 JS 单文件，Canvas `ImageData` 读写，无依赖 |

## 2. Gilbert 曲线访问序 `u`

`u` 是长度为 `N = W × H` 的数组，`u[s]` 表示曲线第 `s` 步访问到的像素（线性下标 `y·W + x`）。
生成方式为 Gilbert 2D 递归（通用矩形，不要求 2 的幂）：

```js
function gilbertOrder(W, H){
  const N = W * H, order = new Int32Array(N);
  let k = 0;
  function p(x, y, ax, ay, bx, by){
    const w = Math.abs(ax + ay), h = Math.abs(bx + by);
    const dax = Math.sign(ax), day = Math.sign(ay);
    const dbx = Math.sign(bx), dby = Math.sign(by);
    if (h === 1){ for (let i = 0; i < w; i++){ order[k++] = y*W + x; x += dax; y += day; } return; }
    if (w === 1){ for (let i = 0; i < h; i++){ order[k++] = y*W + x; x += dbx; y += dby; } return; }
    let ax2 = Math.floor(ax/2), ay2 = Math.floor(ay/2);
    let bx2 = Math.floor(bx/2), by2 = Math.floor(by/2);
    const w2 = Math.abs(ax2 + ay2), h2 = Math.abs(bx2 + by2);
    if (2*w > 3*h){
      if ((w2 % 2) && w > 2){ ax2 += dax; ay2 += day; }
      p(x, y, ax2, ay2, bx, by);
      p(x + ax2, y + ay2, ax - ax2, ay - ay2, bx, by);
    } else {
      if ((h2 % 2) && h > 2){ bx2 += dbx; by2 += dby; }
      p(x, y, bx2, by2, ax2, ay2);
      p(x + bx2, y + by2, ax, ay, bx - bx2, by - by2);
      p(x + (ax - dax) + (bx2 - dbx), y + (ay - day) + (by2 - dby),
        -bx2, -by2, -(ax - ax2), -(ay - ay2));
    }
  }
  if (W >= H) p(0, 0, W, 0, 0, H);
  else        p(0, 0, 0, H, W, 0);
  return order;
}
```

性质：`u` 是 `0 … N−1` 的一个排列（每个像素恰好访问一次）；曲线相邻点在空间上基本相邻，因此混淆后的图**仍保留局部邻域相关性**（这是"错位图"而非噪声的原因）。

## 3. 黄金分割步长 `L`

```
L = round( (√5 − 1) / 2 × N )        ≈ 0.618 × N
```

`L` 由 `N` 唯一确定，全流程只依赖这一个数。

## 4. 混淆与解混淆

```
混淆（enc）:    dst[ u[ (s + L) mod N ] ] ← src[ u[s] ]        s = 0 … N−1
解混淆（dec）:  dst[ u[s] ] ← src[ u[ (s + L) mod N ] ]        s = 0 … N−1
```

等价表述：enc 是"曲线序序列整体右移 L 位"，dec 是左移 L 位。两者复合为恒等映射。

- 混淆 k 次 = 右移 k·L (mod N)；解混淆 k 次 = 左移 k·L (mod N)；所以"混淆 k 次 → 解混淆 k 次 → 原图"
- 逐像素、整字节（R,G,B,A 四个字节整体搬运），颜色与 alpha 均不变
- 无口令与盐：任何人拿到混淆图与同一算法、同一尺寸，即可解出 —— 这是**可逆混淆**，不是加密

## 5. 与 xiaofanqiehunxiao.com 的对应关系

| 步骤 | 原站 | 本工具 |
|---|---|---|
| 曲线序 | 内联 `z(W,H)` 生成点序 | `gilbertOrder(W,H)`（输出同一排列，已对 11 组尺寸逐项比对一致） |
| 步长 | `L = round((√5−1)/2 × d)` | `goldenStep(N)` 同公式 |
| 混淆 | `l[f] = m[i]`，`i = u[s]`,`f = u[(s+L)%N]` | `dst[b] = src[a]`，`b = u[(s+L)%N]`,`a = u[s]` |
| 解混淆 | `l[i] = m[f]` | 反向 |

逐字节验证：4 组尺寸（240×180、127×91、64×64、33×77）的 enc / dec 输出与原站脚本完全一致。

差异仅在输出编码：原站导出 JPEG（质量 0.95，有损）；本工具导出 PNG（无损）。因此：
- 本工具生成的混淆图 → 原站可解；
- 原站生成（JPEG 有损）→ 本工具解出可能有轻微色差，但基本可辨。

## 6. 清晰度指标 MAD

```
MAD = ( Σ_horizontal |ΔRGB| + Σ_vertical |ΔRGB| ) / ( 3 × ( (W−1)·H + W·(H−1) ) )
清晰度分 = 100 × (1 − MAD / 255)
```

- 混淆后行序相邻像素来自曲线较远处，MAD 上升（实测平滑合成图 1.11 → 2.95；照片 5.27 → 9.83）；正确解混淆后回落到原图水平
- 大块（> 25 万像素）按 step=2 抽样（`madScore(data,W,H,step)`），比较双方用同一步长
- 自动解码把候选按分数降序；`AUTO_TOL = 0.01` 分以内记「并列最优」

## 7. 自动解码

候选（1 + 2R 个）：默认 R=20 → 41 个（1 + 20 + 20）；上限 R=100 → 201 个（1 + 100 + 100）：

- `none`：载入图原样
- `enc k`：混淆 k 次（k = 1…R）
- `dec k`：解混淆 k 次（k = 1…R）

逐个计算 MAD，排序输出最优与排名网格。若输入是经 m 次混淆的图，则 `dec m` 候选得最高分并 100% 还原（合成图 m = 0…100 验证通过，最小分差 0.6 分以上，无并列）。

## 8. 截图解码

目的：从含黑边、文字、按钮的截图中把混淆块抠出来（**按原始像素裁剪，不缩放**），再解混淆。

1. **背景色**：四边采样像素的三通道中位数 `(br,bg,bb)`
2. **前景掩码**：`|r−br| + |g−bg| + |b−bb| > 36` 记 1
3. **投影分段**：行投影按 0.35×峰值分段 → 每个行带内做列投影分段 → 候选矩形；按面积取前 6，再加整图兜底
4. **候选评估**（`decodeRegion`）：按原始像素裁剪 → 生成该尺寸的曲线序与 `L` → 依次解混淆 1…100 次，取 MAD 最低者；得分达到 `≤ 0.75×cropMad 且 ≤ 70` 时提前停止
5. **成功判据**：`k ≥ 1 && mad ≤ 70 && mad ≤ cropMad×0.8`
6. **边界微调**：候选均不成功时，对首选候选的四边做 ±1 / ±2 像素偏移再评估

为什么不用"高频/噪声"判据：Gilbert 混淆块是错位图，邻域仍保留、MAD 只约为原图的 1.9 倍，不是高频噪声；高频掩码会把普通照片边缘误判为混淆块。

### 失败原因（常见）

| 现象 | 原因 |
|---|---|
| 检测到图块但 `k = 0`（原样更清晰） | 图块本身未被混淆，或已被缩放/压缩到不可还原 |
| 完全未检测到候选 | 背景色复杂（花纹壁纸）、文字紧贴图片无空隙、图块过小（< 16 px） |
| 检测框正确但解不出 | 截图中图块被显示缩放（常见：手机屏上缩放后截屏） → 像素映射破坏，不可逆 |

## 9. 性能与实测

| 项目 | 数据 |
|---|---|
| `gilbertOrder` | 512² 7 ms；768² 7 ms；1024×768 9 ms；2048×1536 38 ms |
| 100 次往返 | enc100→dec100、dec100→enc100 逐字节相等 |
| 截图解码（合成 600×500，m = 1 / 37 / 100） | 18 ms / 53 ms / 130 ms，均逐字节还原、矩形精确 |
| 截图解码（960×1280 块，m = 37） | 196 ms |
| 缩放负例（0.9375×） | 约 7.8 s 判失败（原 21.8 s，优化后） |

## 10. 边界与限制

- **缩放、重采样、有损压缩会破坏可逆性**（平台缩图、微信压缩、显示缩放后的截图等）—— 数学上不可恢复
- 文字紧贴图片、复杂背景时自动定位可能失败（界面会给出原因与裁剪框）
- 默认不缩放原图；超大图（数千万像素）可运行但较慢，可手动选择 512 / 768 / 1024 上限
- 无口令：是"可逆混淆"，不是加密；用于隐私保护时请理解这一点

## 11. 浏览器与离线

- 依赖 `Canvas 2D`、`ImageData`、`Uint8ClampedArray`、`Int32Array`、`requestAnimationFrame`
- 支持现代 Chrome / Edge / Firefox / Safari；`file://` 直接双击可用
- CSP：`default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data: blob:; connect-src 'none'` —— 浏览器禁止一切网络连接
- 审计：全文 0 个 http(s) 外链；无 `fetch` / `XHR` / `WebSocket` / `sendBeacon`

---

## English abstract

- **Gilbert curve permutation**: `u = gilbertOrder(W,H)` is a permutation of pixels along a generalized Hilbert curve; `L = round((√5−1)/2 · N)`.
- **Obfuscate**: `dst[u[(s+L) mod N]] ← src[u[s]]`; **de-obfuscate**: the reverse. Both are pixel-exact inverses; stackable 1–100 times.
- **Same algorithm as xiaofanqiehunxiao.com** (byte-verified for encoding, decoding and curve order). The only difference: this tool writes lossless PNG, the site writes JPEG 0.95.
- **Sharpness**: `MAD` = mean absolute RGB difference between adjacent pixels; score = `100 × (1 − MAD/255)`. Auto decode ranks 201 candidates (original + enc 1–100 + dec 1–100).
- **Screenshot decode**: background median → foreground mask (`Σ|Δ| > 36`) → row/column projection segmentation → candidate rectangles → crop at original pixels (no scaling) → try dec 1–100 → lowest MAD wins; ±1/±2 px edge refinement when needed.
- **Compatibility**: original-size, uncompressed images decode 100 %; rescaled or recompressed images are mathematically irreversible.
