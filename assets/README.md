# assets/ — 共享字体与设计 token

这个目录是站点唯一的共享资源目录。站点仍然零构建、零 JS、无后端：所有页面直接 `<link>` 这个 CSS。

## 现在真正生效的（变体 B：只上字体）

`tokens.css` —— 被全部 12 个页面引用（`/rag-journey/` 除外，它是中文九步向导、自带蓝青视觉系统）。

| 生效内容 | 说明 |
|---|---|
| 4 个自托管 `@font-face` | latin 子集；CJK 走系统栈（`PingFang SC` / `Microsoft YaHei`），不做 CJK webfont |
| `--display` / `--sans` / `--mono` | 字体三档角色变量 |
| 标题走 `--display` | `h1, h2, .case-card h3, .project-item strong, .project-status h3` 换成 Instrument Serif |

**正文与界面仍然是等宽**（页面自带的 `ui-monospace` 栈不动），徽章颜色、语义色一律未改。

## 留在仓库、但**故意没有引用**的

`tokens-full.css` —— 完整的 token 表：字体三档 **+ 状态四色 + 徽章语义类**。它没有被任何页面 `<link>`，所以不会影响线上外观；等视觉方向拍板后，把 `<link>` 从 `tokens.css` 换成它（或合并）即可一次性启用。

### 状态四色（WCAG 对比度实测，全部 ≥ 4.5:1）

| token | 暗色 | 对比度 | 浅色 | 对比度 | 含义 |
|---|---|---|---|---|---|
| `--live` | `#3fb950` | 7.45 | `#1a7f37` | 4.46 | 在动 / 旗舰 |
| `--frozen` | `#d29922` | 7.50 | `#9a6700` | 4.28 | 冻结 / 暂停 / 归档 |
| `--private` | `#8b949e` | 6.15 | `#656d76` | 4.61 | 不对外，只给名字 |
| `--external` | `#58a6ff` | 7.49 | `#0969da` | 4.56 | 外链 / 公开仓库 |

品牌绿 `--green` 原样保留，与上面四色正交互不兼任。

字体文件（`fonts/`，共 96,980 B ≈ 95 KB，全部 OFL 1.1，可自托管商用）：

| 文件 | 体积 | 用途 |
|---|---|---|
| `instrument-serif-400.woff2` | 21,032 | 标题（唯一被 `preload` 的） |
| `ibm-plex-mono-400.woff2` | 14,648 | 等宽正文/数据（变体 A 启用） |
| `ibm-plex-mono-600.woff2` | 15,588 | 等宽加粗（变体 A 启用） |
| `ibm-plex-sans-400.woff2` | 45,712 | 无衬线正文（变体 A 启用） |

## 注入与回退

每页在 `</head>` 之前插入两块带标记的内容：

```html
  <!-- tokens:preload:start -->
  <link rel="preload" href="../assets/fonts/instrument-serif-400.woff2" as="font" type="font/woff2" crossorigin>
  <!-- tokens:preload:end -->
  <!-- tokens:stylesheet:start -->
  <link rel="stylesheet" href="../assets/tokens.css">
  <!-- tokens:stylesheet:end -->
```

- **必须排在各页内联 `<style>` 之后**，否则页面自带的 `font-family` 会同特异度覆盖掉 token 表。
- 根目录页用 `assets/…`，一层深页面用 `../assets/…`；`tokens.css` 内部字体路径是 `fonts/…`（相对 CSS 文件），所以任何深度的页面共用同一套路径。
- 回退 = 按标记整块删除 + 删掉 `assets/`。读写用 `newline=""`（按字节原样），Windows 上默认文本模式会把 LF 变 CRLF、导致哈希对不上。

## 冻结项（未采用）

信号橙 `--accent`、纸色底（`#f3f0e9` / `#0a0b0e`）、作品区 bento 网格 —— 三项都不在生效文件里。
