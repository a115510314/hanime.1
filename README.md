# 智慧防回籠覺鬧鐘系統 V3.0｜靜態測試版

這是純前端靜態網頁，使用 HTML、CSS、JavaScript。無需伺服器即可在瀏覽器中執行。

## 檔案
- `index.html`：完整測試網頁。
- `.nojekyll`：GitHub Pages 靜態檔案設定。
- `README.md`：本說明文件。

## 放到 GitHub
1. 將 `index.html`、`.nojekyll`、`README.md` 放到 Repository 的根目錄。
2. 開啟 Repository 的 **Settings → Pages**。
3. Source 選擇 **Deploy from a branch**。
4. Branch 選擇 `main`，資料夾選 `/(root)`，按 **Save**。
5. 等 GitHub Pages 部署完成後，使用頁面顯示的網址開啟。

## 功能
- 顯示即時時間與日期。
- 設定、儲存及清除測試鬧鐘時間。
- 測試瀏覽器音效、震動及 localStorage。
- 顯示測試結果。

## 不需要伺服器
不需要 Flask、Python、Node.js、API 或資料庫。所有 JavaScript 都在使用者瀏覽器執行。設定值只保存在目前瀏覽器的 `localStorage`，不會上傳。

## 限制
這是靜態測試網頁，不是手機原生鬧鐘。瀏覽器關閉、裝置休眠、省電模式或背景分頁被系統暫停時，無法保證準時響鈴。震動功能也需瀏覽器與裝置支援。
