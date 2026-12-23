設計一個靜態網站，作為代理伺服器的偽裝，內容與大阪相關，使用日文，主題為觀光旅遊，可包含但不限於美食、景點、住宿、天氣、日幣換算、新聞、伴手禮、機票、文化、交通資訊、購物

建置在倉庫根目錄執行 `npm run build`（Tailwind 設定與 input.css 都在根目錄），產生的 `osaka_pulse/css/style.css` 需一併提交；推送 main 後 GitHub Actions 會把 `osaka_pulse/` 同步到伺服器，不要把建置檔案放進 `osaka_pulse/`。
