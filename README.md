# 火箭隊桌遊卡牌＆規則查詢網站

## 內容
- `index.html`：原網站，已將 56 張卡牌圖片改為相對路徑，並統一處理縮圖、詳細資料與 Lightbox 的圖片載入失敗。
- `images/`：請放入 56 張 WebP 圖片。

## 圖片檔名
請使用以下檔名，且大小寫需完全一致：
- `EVT-01.webp` ～ `EVT-10.webp`
- `ITM-01.webp` ～ `ITM-11.webp`
- `TOL-01.webp` ～ `TOL-05.webp`
- `P-01.webp` ～ `P-30.webp`

`images/image-not-found.svg` 是圖片缺失時的本機替代圖，請保留。

## 部署 GitHub Pages
1. 將本資料夾內的 `index.html` 與 `images/` 一起上傳到 GitHub Repository 根目錄。
2. 在 Repository 的 Settings → Pages，選擇 Deploy from a branch、`main`、`/(root)`。
3. 發布後先直接開啟 GitHub Pages 網址，確認圖片和互動功能。
4. 在 Google Sites 編輯器選擇「插入」→「嵌入」→「依網址」，貼上 GitHub Pages 網址。

## 重要
目前交付包未包含 56 張實際卡牌圖片，因為本次尚未收到圖片檔。請在發布前將 56 張 WebP 圖片放入 `images/`。若未放入，網站仍可運作，但卡牌圖片會顯示替代圖。
