# 技藝競賽專區（電腦修護第二站）

全國高級中等學校技藝競賽「電腦修護」第二站的試題資源站。
正式網址：https://fbkstj.github.io/s2/

內容由 https://fbkstj.github.io/stj/ 的「技藝競賽」選單分割出來，兩站各自獨立。

## 結構

- `index.html` — 入口頁（側欄選單＋內容框架），純靜態、無建置流程
- `assets/banner.webp` — 頁首橫幅
- `skills_competition/` — 所有試題內容
  - `past_110…114_pdf.html` ＋ `past_*.pdf` — 歷屆正式試題（公開）
  - `index.html` — **StatiCrypt 加密**的模擬試題目錄頁，入口頁解密後才列出各版本
  - `115_v*`、`112_v*`、`otp6*`、`rush2*`、`analysis_115` — 各版本模擬試題／考前衝刺猜題與解析
  - `pdfview.js` / `pdfview.css` / `pdfjs*.js` — PDF.js 4.10.38 檢視器（Worker 必須同網域）

## 加密頁

`skills_competition/index.html` 是 StatiCrypt 輸出，與 stj 站使用**同一份檔案、同一組密碼**，
請勿直接編輯。原始明文與加密腳本留在 stjweb 專案的 git-ignored `_private/` 底下。
密碼不寫在任何提交的檔案裡。

## 本機測試

    python -m http.server 18477

然後開 http://127.0.0.1:18477/
