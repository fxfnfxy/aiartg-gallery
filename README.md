# AI Art Gallery · 丹青画廊 — 自包含镜像

本仓库是 [aiartg/aiartg.github.io](https://github.com/aiartg/aiartg.github.io) 的全量静态镜像 + 字体自托管改造。

## 与上游的差异
- `index.html`：移除 2 个 `preconnect` 与 `fonts.googleapis.com/css2` 外链，改为本地 `assets/fonts.css`
- `fonts/`：Google Fonts 全量 woff2 分片镜像（294 个文件，13.44 MB，含 unicode-range 分片）
- `assets/fonts.css`：原 CSS 原样落盘，URL 已改写为相对路径（767 KB）
- `assets/fonts-manifest.json`：抓取时间、文件数、字节数
- `index.original.html`：上游原始 index.html 备份（未改动）
- 其余全部文件（`img/` 745 张图片 + `img/prompts.json`）与上游逐字节一致

## 部署
纯静态，任意静态服务器指向本目录即可（站点内全部为相对路径，可放在任意子路径下）。

原样部署上游版本：使用 `main` 分支；自包含（无 Google 依赖）版本：使用本分支。
