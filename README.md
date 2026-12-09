# 个人导航页 · 源码说明

把常用站点收在一页：班盘、编程习题、近代史刷题、融合门户、竞赛通知与官方入口。

- 线上地址：https://anthony0815.github.io/nav/
- 往期应用：https://anthony0815.github.io/nav/archive.html

## 交互与特效

- **深色指挥台**：默认深色，右上角按钮切换浅色，选择存进 `localStorage`（键名 `nav-theme`），刷新后保持。
- **粒子/离子背景**：Canvas 粒子网络 + 发光离子，跟随鼠标排斥并连线；失焦/切到后台时自动暂停。
- **快速启动**：首屏右侧 QUICK LAUNCH 面板，按 `1`–`5` 直接打开对应站点（输入框内不触发；窄屏面板隐藏时失效）。
- **搜索**：`/` 或 `Ctrl/⌘ + K` 聚焦搜索框，实时过滤卡片与入口，匹配 `data-key` 里的关键词。
- **动效**：卡片 3D 倾斜 + 光标聚光、滚动进场、数字滚动、实时时钟、顶部滚动进度、光标光晕。
- **降级**：`prefers-reduced-motion` 下关闭粒子、光晕、倾斜等动效；粒子数量按分辨率自适应，DPR 上限 2。

## 文件说明

| 文件 | 作用 |
|---|---|
| `index.html` | 主页面：单文件，HTML + CSS + JS 全在里面，无构建、无外部依赖（字体走系统字体栈） |
| `archive.html` | 「往期应用」子页：琥珀色归档主题，与主页共用同一套视觉和主题记忆，带「← 返回导航」 |
| `.nojekyll` | 空文件，告诉 GitHub Pages 别跑 Jekyll（否则下划线开头的文件会被吞） |
| `README.md` | 仓库首页说明 |
| `dist/` | 整站副本（含预览图），与根目录文件同步后可直接整包部署 |

## 本地预览

直接双击 `index.html` 即可（纯静态，`file://` 也能跑搜索和主题切换）。
想用本地服务器：`py -3 -m http.server 8080`，然后打开 http://127.0.0.1:8080/。

## 部署

推到任意静态托管即可，GitHub Pages 的做法：

```powershell
git clone https://github.com/Anthony0815/nav.git
# 覆盖 index.html / archive.html 后
git add -A; git commit -m "update"; git push
```

Pages 走 main 分支根目录，推送后约 20–30 秒生效。

## 改内容的位置

- **加/删站点卡片**：搜 `data-key=` 找到对应的 `<article class="card" ...>`，整块复制改写。`data-key` 里要写上标题、简称、域名、别名关键词，搜索框靠它匹配。
- **首屏计数**：站点数、入口数由 JS 从 DOM 自动统计（`.card` 与 `.link, .archive-strip`），不用手改；往期页的计数是静态的 `data-count`，两张卡对应数字手动改。
- **快速启动面板**：每个 `.lrow` 的 `href`、图标、文案单独改；键位徽标 `.lkey` 与 `aria-keyshortcuts` 按从上到下 1–5 排列，增删行时两处一起改。
- **卡片图标配色**：CSS 里 `.icon.xxx{background:linear-gradient(...)}`，主色系各一张卡。
- **底部链接区**：`<section class="links-section" id="...">`，里面每条是 `<a class="link">`，`data-key` 同样用于搜索。
- **主题色**：深色在 `:root`，浅色在 `html[data-theme="light"]`；`theme-color` meta 会随主题自动同步。
- **hero 文案**：搜 `<h1>` 与 `.lede`。

## 视觉约定

- 同时包含深色与浅色两套变量：深色底 `#05070f`，电蓝 `#5b8cff` + 青 `#22d3ee` + 紫 `#a78bfa`；往期页用琥珀 `#fbbf24` 作归档色。
- 卡片：`.card`（普通）、`.card.wide`（整行横卡）；网格 `#grid` 桌面两列、窄屏一列。
- 进场显隐用独立的 `translate` 属性，不写 `transform`，避免和卡片倾斜的 `--rx/--ry` 打架。
- 所有装饰性元素 `aria-hidden="true"`，内容变化用 `aria-live` 播报。

## 已知注意点

- 外部链接一律 `target="_blank" rel="noopener"`。
- PocketBay 托管的站点会休眠，首次打开显示 Waking up 属正常，等 30–60 秒；文案写在各卡底部的 `.tip` 里。
- 页脚「制作人：王朝轩 · © 2026」改人改年份都在 `<footer>`。

## 上线后的两处加固（2026-12-09）

- **进场动画兜底**：`.reveal` 元素若在 2 秒内没被滚动触发（或用户/截图工具不滚动），脚本会把它们全部显示，避免整页截图、微信分享预览出现下半屏空白。首次滚动超过 40px 会取消该定时器，动画照常由 `IntersectionObserver` 播放。
- **往期页状态区分**：`archive.html` 里「大数据导论」站点已停机下线，按钮改为不可点的虚线样式「需开通 · 联系班长」；「微积分大模型」站点可正常访问，保留「打开网站」。`ONLINE · 入口` 计数据实为 01。
