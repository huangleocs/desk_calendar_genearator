# 客製桌曆產生器

可自選年份（民國年＋西元年）的桌曆產生器，自動標示國定假日與補假、24 節氣、農曆初一與十五。純靜態網頁，只有一個 `index.html`，不需要建置或伺服器。

## 部署到 GitHub Pages

1. 在 GitHub 建立新的 repository（例如 `desk-calendar`），設為 Public。
2. 把這個資料夾裡的 `index.html`、`.nojekyll`、`README.md` 上傳到 repository 根目錄（網頁上按「Add file → Upload files」即可）。
3. 進入 repository 的 **Settings → Pages**。
4. 「Source」選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
5. 等一兩分鐘，網址會是 `https://你的帳號.github.io/desk-calendar/`。

## 使用說明

- 年份可輸入西元或民國，範圍 1912–2100。
- 列印時建議設定：邊界「無」、勾選背景圖形、縮放 100%、紙張與所選尺寸相同、直向、關閉頁首頁尾。
- 照片只在瀏覽器分頁中處理，不會上傳到任何地方；重新整理後需重新選取。
- 假日依 2025 年修正後的《紀念日及節日實施條例》推算；2027 年已與行政院人事行政總處公告比對一致，其他年份以官方公告為準。不含原住民族歲時祭儀。
- 字體由 Google Fonts 載入，第一次使用需連網。
