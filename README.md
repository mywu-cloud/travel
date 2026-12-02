# 旅途 TRAVEL SUITE — 日本自由行工具入口

三個工具站的入口頁（網址 https://travel.tw-mywu.workers.dev ，未來可能改綁 `travel.pinncafe.com`）：

| 站 | 網址 | Repo |
|---|---|---|
| 日本旅遊情報站 | https://jptour.pages.dev | mywu-cloud/jptour |
| 機票雷達 FareRadar | https://flights-276.pages.dev | mywu-cloud/flights |
| 旅宿・住宿比價 | https://jpstay.pages.dev | mywu-cloud/jpstay |

## 結構
- `index.html`：單檔靜態頁（HTML + inline CSS + vanilla JS），無建置流程
- `assets/suite.css`、`assets/suite.js`：三站共用的「旅途工具列」，**與其他三個 repo 的同名檔案保持一致，修改需同步**

## 部署（Cloudflare Workers）
- Worker 名稱 `travel`，連 GitHub 自動建置；`wrangler.jsonc` 以 `assets.directory: "."` 送出靜態檔，`.assetsignore` 排除設定檔與 README

## 設計慣例
- 淺色和紙 `#F7F3EB`（預設）／深色夜藍 `#0C1620`；藍染 `#2B4C6F`、鳥居朱 `#C23B2C`
- 標題 Noto Serif TC、內文 Noto Sans TC、數字 Outfit
- 深淺色存於 localStorage `travel-theme`；跨站連結自動帶 `?theme=dark|light`，各站接收後沿用
- 「當季焦點」依瀏覽當天月份切換（冬 12–2、春 3–5、夏 6–8、秋 9–11）
