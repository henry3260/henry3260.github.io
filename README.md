# henry3260.github.io

個人網站，Hugo + PaperMod（自訂首頁與 CSS），由 GitHub Actions 自動部署到 GitHub Pages。

## 本機預覽

```bash
git clone --recurse-submodules https://github.com/henry3260/henry3260.github.io.git
cd henry3260.github.io
hugo server          # http://localhost:1313
```

## 改內容

| 想改的東西 | 檔案 |
|---|---|
| 首頁大標、自我介紹 | `layouts/home.html` |
| 首頁右側 Open Source 卡片 | `data/upstreams.yaml` |
| 專案 | `content/projects/*.md`（`featured: N` 決定首頁順序） |
| 筆記 | `content/notes/*.md`（`hugo new content notes/xxx.md`） |
| About | `content/about.md` |
| 配色、版面 | `assets/css/extended/custom.css` |

## 發布

push 到 `main` 即可，約 1 分鐘後生效。第一次要到 repo **Settings → Pages → Source** 選 **GitHub Actions**。
