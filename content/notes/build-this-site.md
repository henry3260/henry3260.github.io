---
title: "用 Hugo + GitHub Pages 架這個網站"
date: 2026-12-02
tags: ["Hugo", "GitHub Pages", "GitHub Actions"]
description: "站點結構、版面覆寫方式，以及推上 main 就自動部署的設定。"
---

這個網站用 [Hugo](https://gohugo.io/) 產生靜態頁面，主題是 [PaperMod](https://github.com/adityatelange/hugo-PaperMod)，再覆寫首頁、專案列表與 CSS 做成自己的樣子。

## 結構

- `content/projects/`：每個專案一個 `.md`，front matter 的 `featured` 決定首頁排序
- `content/notes/`：筆記；若全文放在別的平台，用 `externalUrl` 指過去
- `data/upstreams.yaml`：首頁右側的 Open Source 卡片
- `layouts/`：首頁（`home.html`）、`baseof.html`、專案列表
- `assets/css/extended/custom.css`：整套配色與版面

## 部署

`.github/workflows/hugo.yaml` 在每次 push 到 `main` 時建置並發佈到 GitHub Pages。repo 的 **Settings → Pages → Source** 要選 **GitHub Actions**。

## 新增一篇筆記

```bash
hugo new content notes/my-note.md
hugo server   # http://localhost:1313
```
