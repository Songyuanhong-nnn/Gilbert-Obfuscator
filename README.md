# Gilbert Obfuscator

<div align="center">

<img src="docs/banner.svg" alt="Gilbert Obfuscator" width="100%" />

**把图片打乱到认不出，又能在本地一键还原。**
Gilbert 空间填充曲线像素置换 · 单文件 HTML · 1–100 次叠加 · 自动解码 · 截图解码 · 零网络请求

[![Release](https://img.shields.io/github/v/release/Songyuanhong-nnn/Gilbert-Obfuscator?color=0E7C74&label=release)](https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-FFC53D)](LICENSE)
[![Single file](https://img.shields.io/badge/single--file-HTML-2BC0AE)](index.html)
[![Offline](https://img.shields.io/badge/offline-0%20requests-0E7C74)](docs/ALGORITHM.md)

**语言 / Languages:**
[简体中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) ·
[Deutsch](docs/i18n/de.md) · [Français](docs/i18n/fr.md) · [Español](docs/i18n/es.md) ·
[Português](docs/i18n/pt.md) · [Русский](docs/i18n/ru.md) · [العربية](docs/i18n/ar.md)

[网页内直接运行](https://songyuanhong-nnn.github.io/gilbert-obfuscator/) · [项目主页](https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/) · [独立工具页](https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/app.html) · [使用手册](docs/USAGE.md) · [算法说明](docs/ALGORITHM.md) · [更新日志](CHANGELOG.md)

</div>

---

## 这是什么

Gilbert Obfuscator 是一个**单文件、纯本地**的图片混淆 / 解混淆工具：

- 用 **Gilbert 空间填充曲线**把 2D 像素拉成 1D 序列，再做固定步长移位 —— 图片在视觉上被打乱，但**逐像素可逆**，不需要口令、不需要联网
- 混淆与解混淆严格互逆，支持 **1–100 次**任意叠加：混淆 k 次 → 解混淆 k 次 → 回到原图（逐字节一致）
- 与 [xiaofanqiehunxiao.com](https://xiaofanqiehunxiao.com/) 同算法：同尺寸、未经二次压缩的图片，两边结果**逐字节一致、可互解**
- **自动解码**：把 201 个候选（原样 + 混淆 1–100 + 解混淆 1–100）按清晰度排序，一键给出最清晰的结果
- **截图解码**：自动识别截图里的混淆块（黑边、文字、按钮干扰），按原始像素裁剪（不缩放），再解出原图
- **零依赖、零网络请求**：整个工具就是一个 HTML 文件，双击即用

## 功能一览

| 模块 | 能力 |
|---|---|
| 自动模式 | 混淆链 1 → R 次、解混淆链 1 → R 次（R = 自动范围：默认 20 → 40 张；可选 16 / 100，100 → 200 张）；第 R 次逆解 100% 还原原图 |
| 自动解码 | 候选 1 + 2R 个（默认 20 → 41 个：原样 1 + 混淆 1–20 + 解混淆 1–20；R = 100 → 201 个），按清晰度 MAD 排序，一键给出最清晰结果 |
| 截图解码 | 识别截图中的混淆块 → 原始像素裁剪（不缩放）→ 1–R 次解混淆取最优（默认 1–20，上限 100）；不成立时 ±1 / ±2 边界微调。裁剪后自动接力：输入替换为裁剪图 → 自动解码 → 自动模式，全程写入处理日志 |
| 单次模式 | 手动混淆 N 次 / 解混淆 N 次（N = 1–100） |
| 图像输入 | 拖放、选择文件、Ctrl+V 粘贴；PNG / JPG / WebP |
| 输出 | 无损 PNG：单张、最优结果、裁剪块、4 列拼版一览图 |
| 隐私 | 单文件、零依赖、CSP 禁止一切网络连接；图片不离开本机 |

## 快速开始

1. 打开在线版 <https://songyuanhong-nnn.github.io/gilbert-obfuscator/>（网页内嵌运行）或 <https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/app.html>，或克隆仓库后直接双击 `index.html`（无需服务器、无需构建、无需联网）。
2. 拖入图片（或 Ctrl+V 粘贴截图）。
3. 选择操作：**自动模式**（双向全览）/ **自动解码**（找最清晰）/ **截图解码**（截图裁剪 + 解码）/ **单次**（手动 N 次）。

> 默认「原图（不缩放）」加载，保持原始像素；只有手动选择 512 / 768 / 1024 才会缩放。

## 算法（与 xiaofanqiehunxiao.com 同源）

```
u    = Gilbert 空间填充曲线访问序（广义 Hilbert 曲线，长度 N = W × H）
L    = round((√5 − 1) / 2 × N)          # 黄金分割步长 ≈ 0.618 × N
混淆:     dst[u[(s + L) mod N]] ← src[u[s]]      , s = 0 … N−1
解混淆:   dst[u[s]] ← src[u[(s + L) mod N]]      # 反向移位
```

- 无口令、无参数；每次混淆 = 曲线序列移位 L，可任意叠加
- 逐像素互逆：混淆 k 次 → 解混淆 k 次 → 逐字节等于原图（k = 1…100 已验证）
- 与原站同尺寸、未经二次压缩的结果逐字节一致，可互解
- 注意：Gilbert 混淆块是「错位图」而不是噪声图 —— 邻域仍保留，所以清晰度用 MAD、检测用解码验证，而不是高频判据

更完整的推导、实测数据与边界见 [docs/ALGORITHM.md](docs/ALGORITHM.md)。

## 清晰度口径（MAD）

- MAD = 相邻像素（水平 + 垂直）RGB 平均绝对差，范围 0–255
- 清晰度分 = 100 × (1 − MAD / 255)
- 大块（> 25 万像素）按步长 2 抽样，比较双方用同一步长
- 自动解码把 201 个候选按清晰度降序；分数差 ≤ 0.01 记为「并列最优」

## 截图解码流程

1. 背景色 = 四边采样像素三通道中位数
2. 前景掩码 = |Δr| + |Δg| + |Δb| > 36
3. 行投影按 0.35 × 峰值分段 → 段内列投影分段 → 候选矩形（面积降序前 6 + 整图兜底）
4. 每个候选按**原始像素裁剪（不缩放）**，试 1–100 次解混淆，取 MAD 最低
5. 成功判据：k ≥ 1 且 MAD ≤ 70 且 ≤ 裁剪前 80%
6. 不成立时对首选候选四边做 ±1 / ±2 像素微调再试

## 兼容性与边界

| 场景 | 结论 |
|---|---|
| 原尺寸混淆图（PNG 无损 / 未经平台压缩） | ✅ 100% 还原 |
| 小番茄同尺寸输出 | ✅ 同算法可互解（该站输出为 JPEG 0.95 有损，可能有轻微色差） |
| 经微信 / 平台压缩，或被缩放（含手机缩小显示后截屏） | ❌ 像素映射已破坏，不可逆 |
| 截图带黑边 / 文字 / 按钮，且图块保持 1:1 像素 | ✅ 自动裁剪 + 解码 |
| 文字紧贴图片无空隙、复杂壁纸背景 | ⚠️ 可能定位失败（界面会给出原因） |
| 超大图（默认不缩放） | ⚠️ 可运行但慢；可手动选 1024 等上限 |

## 性能（实测）

| 项目 | 数据 |
|---|---|
| 曲线序生成 | 768×768 约 7 ms；2048×1536 约 38 ms |
| 100 次混淆 → 100 次解混淆 | 逐字节 100% 还原 |
| 截图解码（合成 600×500 截图） | m=1 → 18 ms；m=37 → 53 ms；m=100 → 130 ms |
| 截图解码（960×1280 块，m=37） | 196 ms 找到 k=37 并精确还原 |
| 缩放负例（0.9375×） | 约 7.8 s 判失败 |

## 隐私与离线

- **单文件、零依赖**：没有 CDN、没有外部字体、没有统计脚本
- CSP：`default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data: blob:; connect-src 'none'` —— 浏览器层面禁止任何网络请求
- 源码审计：全文 0 个 http(s) 外链，无 fetch / XHR / WebSocket / sendBeacon

## 项目结构

```
Gilbert-Obfuscator/
├── index.html                 ← 工具本体（单文件）
├── docs/
│   ├── index.html             ← 项目主页（多语言）
│   ├── app.html               ← 在线版工具（GitHub Pages 用）
│   ├── banner.svg             ← 封面
│   ├── USAGE.md / USAGE.en.md ← 使用手册
│   ├── ALGORITHM.md           ← 算法说明
│   ├── RELEASE_NOTES_v1.0.0.md
│   └── i18n/                  ← de · fr · es · pt · ru · ar 多语言 README
├── README.md / .en / .ja / .ko
├── CHANGELOG.md
└── LICENSE
```

## 本地开发 / 部署

无构建步骤。改 `index.html` 后同步到 `docs/app.html` 即可；GitHub Pages 指向 `main` 分支 `/docs` 目录。

```bash
git clone https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator.git
cd Gilbert-Obfuscator
# 直接双击 index.html 即可打开工具
```

## 更新日志

版本历史见 [CHANGELOG.md](CHANGELOG.md)，release 说明见 [Releases](https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator/releases)。

## 作者

**Made by Banana（宋沅鸿）**

- GitHub：<https://github.com/Songyuanhong-nnn>
- 项目主页：<https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/>
- 问题与建议：请开 Issue

## 许可

MIT License，见 [LICENSE](LICENSE)。
