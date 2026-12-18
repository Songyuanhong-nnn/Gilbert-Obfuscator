# Gilbert Obfuscator v1.2.0 — 处理日志

**日期**：2026-12-18
**范围**：默认次数调整（默认 20，上限 100）+ 嵌入个人主站（HuiYE）在线运行
**附件**：`GilbertObfuscator-v1.2.0.html`（单文件工具，无依赖）

---

## 一、需求原文

> 重新做，我说上限是100次，但是你默认的可能只要16次或20次就够了。重新打包上传，然后截微信发给我。

> 而且这个你上传的GitHub的这个项目，你应该是把它嵌入到我的网站里面，而不是发到releases，releases你也发一份吧，就发第一版V1.1就可以了，然后剩下的你就做到那个网页里面，然后可以本地去运行的，就他们可以直接通过网站去运行

## 二、改动：默认 20 次，上限 100 次

| 位置 | 改动前（v1.1.0） | 改动后（v1.2.0） |
|---|---|---|
| 常量 | `MAX_K = 100` 兼作默认 | `MAX_K = 100`（上限）+ `DEFAULT_K = 20`（默认） |
| 控件 | 无 | 新增 `<select id="range">`：**16 / 20（默认） / 100（上限）** |
| 自动模式 | 始终 1–100 ×2（200 张） | 按范围：默认 1–20 ×2（40 张）；选 100 → 200 张 |
| 自动解码 | 始终 201 候选 | 默认 41 候选（1 + 20 + 20）；选 100 → 201 |
| 截图解码 | 解混淆搜索固定 1–100 | 按范围（默认 1–20；选 100 → 1–100） |
| 单次模式 | 手动 N 1–100 | 不变 |

联动：`rangeK()` 读下拉并 clamp 到 `1..MAX_K`；`updateRangeLabels()` 同步按钮、链标题与第 N 次「还原 ✓ 100%」判定（`computeFrame/addCard/openFrame`）；截图解码衔接日志③随范围记录。

## 三、改动：嵌入个人主站（HuiYE）在线运行

按 HuiYE 主站 README 的「主站索引 + 项目子站」规范：

1. **新增子站目录** `HuiYE/gilbert-obfuscator/`：
   - `index.html`：项目介绍页（= Gilbert-Obfuscator 的 landing，v1.2.0），新增「就在本页直接运行（嵌入版）」区块，内嵌 `<iframe src="./app.html">` 完整工具；导航新增「← 主站」返回链接；OG 封面改为 `assets/cover.svg`。
   - `app.html`：工具本体（单文件，v1.2.0）。
   - `assets/banner.svg`、`assets/cover.svg`（16:10，1200×750，由真实 Gilbert 曲线生成）。
2. **主站 `HuiYE/index.html`**：
   - 「项目」区块新增 Gilbert Obfuscator 卡片（链接 `gilbert-obfuscator/`，中英双语 i18n：`p.gilbert` / `tag.new`）；
   - 「子站」区块新增封面卡片（链接 `gilbert-obfuscator/`，`s.gilbert`）；
   - 统计「Sub-sites」2 → 3。
3. **HuiYE/README.md**：子站清单与目录树补充 `gilbert-obfuscator/`。
4. **GitHub 根站 `Songyuanhong-nnn.github.io/index.html`**：项目卡片与子站卡片各加一张，指向 `https://songyuanhong-nnn.github.io/gilbert-obfuscator/`（`p.gilbert` / `site.gilbert.d` 双语）。
5. **Gilbert-Obfuscator 项目主页 `docs/index.html`**：同样加入「就在本页直接运行」嵌入区块（iframe → `./app.html`，中英 i18n 94 键全覆盖），并升级 v1.2.0、把「自动解码候选」统计改为「41（默认）· 201（上限）」。

## 四、Releases 策略（按需求）

- **不新增 Release**：GitHub Releases 保留 `v1.1.0`（首个正式发布，含 `GilbertObfuscator-v1.1.0.html`）；`v1.0.0` 作为初始版本保留。
- 其余更新（v1.2.0 默认值、主站子站嵌入）直接进入 `main` → 个人主站（`www.huiye-biotech.com/gilbert-obfuscator/`）与项目子站，访客打开网页即可在线运行；仓库 `index.html` 也可本地双击运行。

## 五、验证

- 工具脚本语法通过（`new Function`，53,615 字节）；`DEFAULT_K=20`、`range` 下拉、`rangeK` 存在，`MAX_K` 仅保留于上限相关处。
- Node 抽算法段测 `scanShot(..., kLimit)`：
  - m=20，kLimit=20 → `ok=true, k=20`（30 ms）
  - m=37，kLimit=20 → `ok=false`（超范围不误报）
  - m=37，kLimit=100 → `ok=true, k=37`（27 ms）
  - m=16，kLimit=16 → `ok=true, k=16`（13 ms）
- 站点主页 i18n 检查：94 个 `data-i18n` 键，英文词典全覆盖（0 缺失）；HTML 标签平衡、脚本语法通过。

## 六、上线与交付

- **HuiYE 仓库**（`main`）：新增 `gilbert-obfuscator/`（index / app / assets×2），更新 `index.html`、`README.md` → Pages 自动发布（自定义域 `www.huiye-biotech.com`）。
- **Songyuanhong-nnn.github.io**：更新 `index.html`。
- **Gilbert-Obfuscator 仓库**（`main`）：更新 `index.html`、`docs/app.html`、`docs/index.html`、`CHANGELOG.md`、`README*.md`、`docs/USAGE*.md`、`docs/ALGORITHM.md`，新增 `docs/RELEASE_NOTES_v1.2.0.md`；**不新建 Release**。
- **微信**：通过个人微信（优先渠道）发送 `GilbertObfuscator-v1.2.0.html`；若个人微信不可用则回退企业微信单聊。


---

## 七、备注（域名）

`huiye-biotech.com` / `www.huiye-biotech.com` 当前 DNS 查询为 NXDOMAIN（域名不存在），而 HuiYE 仓库的 `CNAME` 仍指向该域：`songyuanhong-nnn.github.io/HuiYE/*` 会 301 跳转到已失效的域名。因此本次把同一子站同时部署到根站 **`https://songyuanhong-nnn.github.io/gilbert-obfuscator/`** 作为可访问入口，并把 README 中的链接指向该地址。HuiYE 仓库中的 `gilbert-obfuscator/` 依然保留，域名恢复后即可直接使用。
