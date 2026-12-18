# Gilbert Obfuscator

<div align="center">

<img src="docs/banner.svg" alt="Gilbert Obfuscator" width="100%" />

**画像を見違えるほど撹拌し、ローカルでワンクリック復元。**
Gilbert 空間充填曲線による画素置換 · 単一 HTML · 1–100 回の重ねがけ · 自動デコード · スクショデコード · 通信ゼロ

[![Release](https://img.shields.io/github/v/release/Songyuanhong-nnn/Gilbert-Obfuscator?color=0E7C74&label=release)](https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-FFC53D)](LICENSE)
[![Single file](https://img.shields.io/badge/single--file-HTML-2BC0AE)](index.html)
[![Offline](https://img.shields.io/badge/offline-0%20requests-0E7C74)](docs/ALGORITHM.md)

**言語 / Languages:**
[简体中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) ·
[Deutsch](docs/i18n/de.md) · [Français](docs/i18n/fr.md) · [Español](docs/i18n/es.md) ·
[Português](docs/i18n/pt.md) · [Русский](docs/i18n/ru.md) · [العربية](docs/i18n/ar.md)

[使ってみる](https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/app.html) · [プロジェクトサイト](https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/) · [使い方](docs/USAGE.en.md) · [アルゴリズム](docs/ALGORITHM.md) · [変更履歴](CHANGELOG.md)

</div>

---

## これは何か

Gilbert Obfuscator は **単一ファイル・完全ローカル** の画像難読化 / 復元ツールです。

- **Gilbert 空間充填曲線**で 2D 画素を 1D の並びにし、固定ステップでシフトします。見た目は崩れますが **画素単位で完全に可逆**、パスワード不要・通信不要
- 難読化と復元は厳密な逆操作。**1–100 回**の重ねがけに対応：k 回難読化 → k 回復元 → 元画像とバイト単位で一致
- [xiaofanqiehunxiao.com](https://xiaofanqiehunxiao.com/) と同じアルゴリズム：同サイズ・再圧縮なしの画像なら **バイト単位で一致し、相互に復元可能**
- **自動デコード**：201 個の候補（元のまま 1 + 難読化 1–100 + 復元 1–100）を鮮明度で並べ、最も鮮明なものを提示
- **スクショデコード**：スクリーンショット内の難読化ブロックを自動検出（黒帯・文字・ボタンを無視）し、元の画素のまま切り出して（拡縮なし）復元
- **依存ゼロ・通信ゼロ**：ツール全体が 1 つの HTML ファイル。ダブルクリックで動作

## 機能一覧

| モジュール | 内容 |
|---|---|
| 自動モード | 難読化チェーン 1 → 100 と復元チェーン 1 → 100、サムネイル 200 枚を一覧。100 回目の逆操作で 100% 復元 |
| 自動デコード | 候補 201 個（元のまま 1 + 難読化 1–100 + 復元 1–100）を MAD で順位付け |
| スクショデコード | 難読化ブロック検出 → 元画素のまま切り出し（拡縮なし）→ 1–100 回復元で最良を選択 → ±1 / ±2 px の縁微調整 |
| 単発モード | 手動で N 回難読化 / N 回復元（N = 1–100） |
| 入力 | ドラッグ＆ドロップ、ファイル選択、Ctrl+V 貼り付け。PNG / JPG / WebP |
| 出力 | 可逆 PNG：単枚、最良結果、切り出しブロック、4 列の一覧シート |
| プライバシー | 単一ファイル・依存ゼロ・CSP で全通信を禁止。画像は端末外に出ません |

## クイックスタート

1. <https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/app.html> を開く、またはリポジトリを clone して `index.html` をダブルクリック（サーバー・ビルド・ネット不要）。
2. 画像をドロップ（またはスクショを Ctrl+V）。
3. 操作を選択：**自動モード** / **自動デコード** / **スクショデコード** / **単発モード**。

> 既定は「原画像（拡縮なし）」。512 / 768 / 1024 を選んだときだけ縮小します。

## アルゴリズム（xiaofanqiehunxiao.com と同源）

```
u    = Gilbert 空間充填曲線の訪問順（一般化 Hilbert 曲線、長さ N = W × H）
L    = round((√5 − 1) / 2 × N)          # 黄金比ステップ ≈ 0.618 × N
難読化:   dst[u[(s + L) mod N]] ← src[u[s]]        , s = 0 … N−1
復元:     dst[u[s]] ← src[u[(s + L) mod N]]        # 逆向きシフト
```

- パスワードもパラメータもなし。1 回の難読化 = 曲線列の L シフト
- 画素単位で厳密に逆：k 回避難化 → k 回復元 → 元画像とバイト一致（k = 1…100 を検証）
- Gilbert の難読化ブロックは「ズレた画像」でありノイズではない — 近傍相関が残るため、鮮明度は MAD、検出は復元検証で判断します

詳細と実測値は [docs/ALGORITHM.md](docs/ALGORITHM.md) を参照。

## 鮮明度の指標（MAD）

- MAD = 水平・垂直に隣接する画素の RGB 平均絶対差（0–255）
- 鮮明度スコア = 100 × (1 − MAD / 255)
- 25 万画素を超えるブロックはステップ 2 でサンプリング（比較は同じステップ）
- 自動デコードは 201 候補をスコア降順に並べ、差 ≤ 0.01 を「同率最良」として表示

## スクショデコードの流れ

1. 背景色 = 四辺のサンプル画素のチャンネル中央値
2. 前景マスク = |Δr| + |Δg| + |Δb| > 36
3. 行射影を 0.35 × ピークで区切り → 各行帯の中で列射影 → 候補矩形（面積上位 6 + 全体フォールバック）
4. 各候補を**元画素のまま切り出し（拡縮なし）**、1–100 回復元して MAD 最小を採用
5. 成功条件：k ≥ 1 かつ MAD ≤ 70 かつ切り出し前の 80% 以下
6. 満たさない場合は上位候補の四辺を ±1 / ±2 px 微調整して再試行

## 互換性と限界

| ケース | 結果 |
|---|---|
| 元サイズの難読化画像（可逆 PNG・再圧縮なし） | ✅ 100% 復元 |
| xiaofanqiehunxiao.com の同サイズ出力 | ✅ 同じアルゴリズムで相互復元（同サイトは JPEG 0.95 なので軽微な色ずれの可能性） |
| 微信・プラットフォーム圧縮や拡縮（拡大縮小表示のスクショ含む） | ❌ 画素対応が壊れ、復元不可 |
| 黒帯・文字・ボタン付きのスクショで、ブロックが 1:1 画素 | ✅ 自動切り出し + 復元 |
| 文字が画像に密着、複雑な壁紙 | ⚠️ 位置特定に失敗することがある（理由を画面に表示） |
| 巨大画像（既定では拡縮なし） | ⚠️ 動作するが遅い。1024 などの上限を手動選択可 |

## 性能（実測）

| 項目 | データ |
|---|---|
| 曲線順の生成 | 768×768 約 7 ms；2048×1536 約 38 ms |
| 100 回難読化 → 100 回復元 | バイト単位で 100% 一致 |
| スクショデコード（合成 600×500） | m=1 → 18 ms；m=37 → 53 ms；m=100 → 130 ms |
| スクショデコード（960×1280 ブロック、m=37） | 196 ms で k=37 を特定・復元 |
| 拡縮の負例（0.9375×） | 約 7.8 秒で失敗と判定 |

## プライバシーとオフライン

- **単一ファイル・依存ゼロ**：CDN・外部フォント・解析スクリプトなし
- CSP：`default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data: blob:; connect-src 'none'` —— ブラウザ自身が通信を禁止
- 監査：外部 http(s) 参照 0 件、fetch / XHR / WebSocket / sendBeacon なし

## プロジェクト構成

```
Gilbert-Obfuscator/
├── index.html                 ← ツール本体（単一ファイル）
├── docs/
│   ├── index.html             ← プロジェクトサイト（多言語）
│   ├── app.html               ← オンライン版ツール
│   ├── banner.svg             ← バナー
│   ├── USAGE.md / USAGE.en.md ← 使い方
│   ├── ALGORITHM.md           ← アルゴリズム解説
│   ├── RELEASE_NOTES_v1.0.0.md
│   └── i18n/                  ← de · fr · es · pt · ru · ar の README
├── README.md / .en / .ja / .ko
├── CHANGELOG.md
└── LICENSE
```

## 開発 / デプロイ

ビルド不要。`index.html` を編集したら `docs/app.html` にコピーするだけ。GitHub Pages は `main` ブランチの `/docs` を配信します。

## 変更履歴

[CHANGELOG.md](CHANGELOG.md) と [Releases](https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator/releases) を参照。

## 作者

**Made by Banana（宋沅鸿）**

- GitHub：<https://github.com/Songyuanhong-nnn>
- プロジェクトサイト：<https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/>
- 不具合・要望：Issue へどうぞ

## ライセンス

MIT License、[LICENSE](LICENSE) を参照。
